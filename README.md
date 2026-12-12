# safeatomic

[![PyPI version](https://img.shields.io/pypi/v/safeatomic.svg)](https://pypi.org/project/safeatomic/)
[![Python versions](https://img.shields.io/pypi/pyversions/safeatomic.svg)](https://pypi.org/project/safeatomic/)
[![CI](https://github.com/deepcausa/safeatomic/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/deepcausa/safeatomic/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/deepcausa/safeatomic/branch/main/graph/badge.svg)](https://codecov.io/gh/deepcausa/safeatomic)
[![Formal models (TLA+)](https://github.com/deepcausa/safeatomic/actions/workflows/formal.yml/badge.svg?branch=main)](https://github.com/deepcausa/safeatomic/actions/workflows/formal.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/deepcausa/safeatomic/blob/main/LICENSE)

> Plain-file persistence for Python with explicit, composable, runtime-inspectable guarantees.

## The problem

```python
# What this looks like:
config_path.write_text(json.dumps(state))

# What can actually happen:
# - process crashes after truncate, before write completes -> empty file
# - power loss after write returns -> data not yet on disk
# - two processes write concurrently -> interleaved result
# - cosmic ray / bad sector -> silent byte drift on read
```

`Path.write_text()` is a single syscall sequence. It is not a persistence
protocol. For configuration, state, checkpoints, and any file you would be
sad to lose, the application has to handle four separate concerns:
**atomic visibility, crash durability, cooperative writer exclusion, and
integrity detection**.

Hand-rolling that protocol at every call site is how production code
ends up with truncated config files and corrupted state.

## The solution

```python
from safeatomic import write_atomic, read_atomic, atomic_yaml_dump

# Atomic write: a reader observes either the old or new content, never partial.
# Cooperative writer lock and parent-directory fsync are on by default.
write_atomic("config.json", '{"key": "value"}')

# Atomic read with integrity check: raises ChecksumMismatchError if the
# on-disk file diverges from its sidecar.
data = read_atomic("config.json", check_checksum=True)

# Format helpers compose atomic write with JSON / YAML / TOML.
atomic_yaml_dump("settings.yaml", {"theme": "dark"})
```

`safeatomic` packages the full atomic-write protocol — temp file, fsync,
`os.replace`, parent-directory fsync, cooperative lock, optional checksum
sidecar — behind one API. Each guarantee is opt-in, composable per call,
and reported at runtime against your actual filesystem.

## What it is, what it is not

| | |
|---|---|
| **Scope** | one plain file at a time, on a local POSIX filesystem |
| **Sits between** | `Path.write_text()` and SQLite / DuckDB / LMDB |
| **Not** | a database, a query engine, a distributed lock, a WAL, an append log |
| **Targets** | Linux + ext4/xfs/btrfs/tmpfs, macOS + APFS |
| **NonTarget** | Windows, NFS, SMB, object stores |

See [Alternatives](https://github.com/deepcausa/safeatomic/blob/main/docs/alternatives.md) for when to use `safeatomic`
versus `Path.write_text()`, lock libraries, SQLite, DuckDB,
LMDB/RocksDB, or JSONL.

## The four guarantees

| # | Guarantee | What it answers |
|---|---|---|
| 1 | **AtomicVisibility** | "Will a concurrent reader ever see a half-written file?" |
| 2 | **CrashDurability** | "If the process or machine dies after my write returned, will the data survive?" |
| 3 | **WriterExclusion** | "Can two writers race and produce a logically interleaved result?" |
| 4 | **IntegrityDetection** | "Will I notice if the bytes on disk silently differ from what I wrote?" |

Each guarantee is opt-in, with safe defaults. `safeatomic` is not a lock
library, not a fsync wrapper, not a checksum tool — it is **one library
where these four concerns are composable with a single API**.

```python
# Atomic visibility only (no lock, no checksum)
write_atomic("cache.json", data, concurrency="none")

# Add cooperative writer exclusion (default)
write_atomic("config.json", data)

# Add integrity detection via sidecar checksum
write_atomic("state.json", data, write_checksum=True)

# Combine all four
write_atomic("critical.json", data, concurrency="lock", write_checksum=True)
```

`CrashDurability` is always on for `write_atomic` (file + parent-directory
fsync); opting out would defeat the library's core promise.

## Inspect guarantees at runtime

Every guarantee has a documented level per environment
(`Guaranteed | BestEffort | NonTarget | Unsupported`) and is queryable:

```python
from safeatomic import inspect_guarantees

report = inspect_guarantees("/data/state.json")
print(report.environment.filesystem_class)        # "local_posix_persistent"
print(report.guarantees["AtomicVisibility"])      # "Guaranteed"
print(report.guarantees["CrashDurability"])       # "Guaranteed"
print(report.guarantees["WriterExclusion"])       # "Guaranteed"
print(report.guarantees["IntegrityDetection"])    # "Guaranteed"
```

`inspect_guarantees` returns the **normative** view: given the detected
filesystem class, which guarantees does the matrix promise? It is cheap
enough to call before every operation.

For an **empirical** view that actually exercises the syscalls — useful
at application startup or for diagnostics — use `doctor`:

```python
from safeatomic import doctor

report = doctor(
    "/data/state.json",
    destructive=True,                                  # run write probes
    require={"AtomicVisibility", "CrashDurability"},   # required guarantees
)
if not report.ok:
    raise RuntimeError(report.summary())
```

`doctor` probes the parent directory (existence, writability, exclusive
create with `0o600`, `fsync` on file and directory, `os.replace`, JSON
sidecar round-trip, checksum sidecar round-trip). Probe files use the
`.safeatomic-doctor-` prefix and are cleaned up in `finally`. Without
`destructive=True`, probe-only checks are skipped and reported as
`unknown` — the report still gives you the matrix view.

## Safety policy

Every operation accepts a `safety` keyword to control how the library
reacts when the environment cannot provide the requested guarantees:

```python
write_atomic(path, data, safety="strict")       # default: raise UnsupportedEnvironmentError
write_atomic(path, data, safety="warn")         # execute, emit UnsupportedEnvironmentWarning
write_atomic(path, data, safety="best_effort")  # execute silently (caller takes responsibility)
```

`move_atomic` always refuses cross-device moves
(`CrossDeviceAtomicityError`), regardless of `safety` — the function name
promises atomicity, and silent fallback would break that. If the kernel
returns `EXDEV` only at the final `os.replace` step (after a successful
pre-check), the raw `OSError` is normalised into
`CrossDeviceAtomicityError` with `__cause__` set to the original
`OSError` for diagnostics. See ADR-0008.

### Parent-directory fsync after replace

After `write_atomic` and `move_atomic` have made the new file visible
(`os.replace`), the library fsyncs the parent directory to confirm the
directory-entry change has hit stable storage. If that final fsync
fails:

- `safety="strict"` — the underlying `OSError` is re-raised. The file
  is already visible; no rollback is attempted (the replace already
  committed the new content). The contract is "content may be new,
  CrashDurability is **not** confirmed".
- `safety="warn"` — `UnsupportedEnvironmentWarning` is emitted and the
  operation completes normally.
- `safety="best_effort"` — silent.

See ADR-0011.

### Checksum sidecars

`write_atomic(..., checksum=True)` writes a `.sha256` sidecar next to
the target. On the read side:

- `verify_checksum(path)` — returns `True` on match, `False` on
  genuine digest mismatch, and raises `FileNotFoundError` when the
  sidecar is absent.
- `read_atomic(path, check_checksum=True)` — returns the payload on
  match, raises `ChecksumMismatchError` on genuine digest mismatch,
  and raises `FileNotFoundError` when the sidecar is absent.

Absence and mismatch are distinct failure modes and are reported with
distinct exception types. See ADR-0009.

### Symbolic links

v2.0 declares `SymlinkPolicy = Unspecified`. The behaviour of
`write_atomic`, `move_atomic`, `read_atomic`, and the format helpers
when *target* (or any path component) is a symlink is **not part of
the public contract** and may change in a future minor release.

Callers with symlink-sensitive workloads must resolve or reject
symlinks themselves *before* calling into safeatomic — for example
with `Path.resolve(strict=True)` followed by an explicit
`Path.is_symlink()` check on the original argument. See ADR-0010.

## Supported environments

- **Tier 1** (tested, full guarantees): Linux + ext4/xfs/btrfs/tmpfs;
  macOS + apfs
- **Tier 2** (expected to work, untested): FreeBSD, OpenBSD, NetBSD
- **Tier 3** (`NonTarget`): Windows / NTFS / ReFS, NFS, SMB

Under `safety="strict"` (default), unrecognised or `NonTarget`
filesystems raise `UnsupportedEnvironmentError` before any I/O happens.

## Requirements

- Python ≥ 3.12
- POSIX-like operating system

## Installation

```bash
pip install safeatomic
```

To enable the ruamel YAML helpers (`atomic_yaml_dump_ruamel`,
`atomic_yaml_load_ruamel`) for comment-and-order preservation:

```bash
pip install safeatomic[ruamel]
```

## API surface

The full public API is 43 names exported from `safeatomic`. Internal
modules are underscore-prefixed and are **not** part of the public
contract.

- **IO core (7):** `AtomicWriter`, `AtomicReader`, `write_atomic`, `write_atomic_bytes`, `read_atomic`, `read_atomic_bytes`, `move_atomic`
- **Locks (9):** `try_acquire_lock`, `release_lock`, `force_release_lock`, `is_locked`, `inspect_lock`, `get_lock_age`, `is_stale_lock`, `release_stale_lock`, `LockInfo`
- **Checksum (6):** `compute_hash_file`, `compute_hash_data`, `verify_checksum`, `write_checksum_file`, `get_checksum_info`, `ChecksumInfo`
- **Formats (8):** `atomic_json_dump`/`atomic_json_load`, `atomic_yaml_dump`/`atomic_yaml_load`, `atomic_yaml_dump_ruamel`/`atomic_yaml_load_ruamel` (require `[ruamel]` extra), `atomic_toml_dump`/`atomic_toml_load`
- **Guarantees (3):** `inspect_guarantees`, `GuaranteeReport`, `Environment`
- **Doctor (3):** `doctor`, `DoctorReport`, `DoctorCheck`
- **Config (1):** `safeatomic_config` — `ContextVar`-backed defaults for `encoding`, `checksum_algo`, `retries`, `delay`. Guarantee-affecting kwargs (`safety`, `concurrency`, `preserve_metadata`, `write_checksum`) cannot be set via config and must remain explicit at call sites.
- **Exceptions + warnings (6):** `SafeAtomicError`, `UnsupportedEnvironmentError`, `UnsupportedEnvironmentWarning`, `ChecksumMismatchError`, `CrossDeviceAtomicityError`, `LockError`

See [`docs/index.md`](https://github.com/deepcausa/safeatomic/blob/main/docs/index.md) for the full reference.

## Formal protocol models

safeatomic includes small TLA+ models for its abstract core protocol:

- atomic replacement visibility (`SafeAtomicSmoke`);
- cooperative lock lifecycle (`SafeAtomicLock`);
- checksum sidecar verification (`SafeAtomicChecksum`).

These models are checked with TLC under documented assumptions. They
do **not** verify the Python implementation, operating systems,
filesystems, serializers, hardware, or deployment environments.
`os.replace` atomicity, `fsync` durability, and PID semantics are
assumptions of the model, not theorems about your machine.

The models, their configurations, the runner script, and the raw TLC
output from the canonical run live in [`formal/`](formal/) and
[`formal/reports/`](formal/reports/). A summary is in
[`docs/formal-models.md`](https://github.com/deepcausa/safeatomic/blob/main/docs/formal-models.md).

In practice this means a three-layer evidence stack: TLA+ fixes the
contract; the test suite exercises the implementation against that
contract; `doctor()` and `inspect_guarantees()` report the actual
capabilities of the specific path you are using.

The `formal/` directory is included in the source distribution but
excluded from the installed wheel, so `pip install safeatomic` stays
code-only.

## Coming from `atomicwrites`?

[`atomicwrites`](https://github.com/untitaker/python-atomicwrites) is a
fine library that has been **unmaintained since 2022**. Its author's
parting suggestion is that `os.replace` "probably does well enough of a
job" — but `os.replace` does not fsync the file or its parent directory,
does not control file modes, and promises nothing about crash
durability. That gap is exactly why `safeatomic` exists.

| `atomicwrites` | `safeatomic` |
|---|---|
| `with atomic_write(path, overwrite=True) as f: f.write(data)` | `write_atomic(path, data)` |
| fsync: yes, but undocumented as a contract | file + parent-directory fsync, **always on, no opt-out** |
| file modes: may silently change on replace | `write_atomic_with_mode(path, data, 0o600)` and `write_atomic_preserving(path, data)` |
| crash durability: implied | guarantee #2 in the [matrix](https://github.com/deepcausa/safeatomic/blob/main/docs/guarantees.md), runtime-inspectable via `doctor()` |
| integrity: none | optional checksum sidecar; `ChecksumMismatchError` on silent drift |
| writer exclusion: none | cooperative lock, default on |
| status | unmaintained since 2022 → **maintained, Python 3.12+, TLA+-modelled, CI on every push** |

## Related projects

`safeatomic` is part of a small family of local persistence primitives:

- [`safeatomic-rs`](https://github.com/deepcausa/safeatomic-rs) — Rust
  sibling crate with low-level filesystem primitives: atomic replace,
  write-once, append+fsync, rename+fsync-dir. It is not a Python
  binding and not a 1:1 port of this API.
- [`datawal`](https://github.com/deepcausa/datawal) — experimental
  Rust record store built on framed append-only records, valid-prefix
  recovery, tombstone deletes, compaction, clean export, and small
  TLA+ models.

Use `safeatomic` when the durable artefact is a whole plain file.
Use `datawal` when the durable artefact is a sequence of records.

## What it is not

- **Not a database.** No queries, no schema, no multi-record transactions.
- **Not a drop-in replacement for `python-atomicwrites`.** Different API
  surface, different scope, different guarantees.
- **Not a distributed coordination primitive.** Locks are cooperative
  whole-file locks on a single host.

The scope of the lock model is summarised as:

> safeatomic provides cooperative whole-file coordination,
> not database concurrency control.

For cross-host coordination, use a database or a distributed lock manager
(etcd, consul, redis). For multi-record transactions, use sqlite.

## Versioning

[Semantic Versioning](https://semver.org/) with one extension: **weakening
any documented guarantee is a major version bump**, even when no
signatures change. See [`CHANGELOG.md`](https://github.com/deepcausa/safeatomic/blob/main/CHANGELOG.md).

Deprecated symbols live for at least one major version cycle before
removal.

## Logging

The library uses `logging.getLogger("safeatomic")` for diagnostics. It
does not configure a handler; consumers configure logging as they wish.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Security

See [`SECURITY.md`](SECURITY.md) for the vulnerability reporting policy.

## License

[MIT](https://github.com/deepcausa/safeatomic/blob/main/LICENSE)
