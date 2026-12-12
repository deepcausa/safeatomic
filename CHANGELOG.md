# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with one extension: weakening any documented guarantee is a major version
bump, even if no signatures change.

Sections used:

- `Added` — new features
- `Changed` — changes in existing functionality
- `Deprecated` — features marked for removal in a future version
- `Removed` — features removed in this version
- `Fixed` — bug fixes
- `Security` — vulnerabilities addressed
- `Guarantees` — *safeatomic-specific*; documents any change to the
  documented guarantee matrix, even if no other change accompanies it

## [Unreleased]

### Changed

- Pinned the development type-checker: `mypy == 2.4.1` in the `[dev]`
  extra (was `>= 1.13`), verified clean against the full tree — the
  same anti-rot rationale as the ruff pin.
- **Publishing migrated to PyPI Trusted Publishing (OIDC).** The
  publish workflow no longer uses the `PYPI_API_TOKEN` secret: the
  upload authenticates via GitHub Actions OIDC against the trusted
  publisher registered on PyPI (owner `deepcausa`, repo `safeatomic`,
  workflow `publish.yml`, environment `pypi`). This also enables PEP
  740 attestations, which the token flow silently ignored.

### Added

- README § "Coming from `atomicwrites`?": positions `safeatomic` as
  the maintained successor to the unmaintained-since-2022
  [`atomicwrites`](https://github.com/untitaker/python-atomicwrites),
  with a migration table (API mapping, fsync/mode/durability/integrity
  comparison) and a rebuttal of the "just use os.replace" advice.

## [2.0.4] - 2026-12-12

### Changed

- Pinned the development linter: `ruff == 0.15.13` in the `[dev]`
  extra (was `>= 0.8`). A floated linter lets stale CI runs rot
  against different ruff releases — a dependabot PR sat failed for
  months on an RUF100 that current ruff no longer emits. Linter
  bumps now arrive as explicit, CI-tested PRs. No runtime
  dependency changed.

### Fixed

- README links to `docs/`, `CHANGELOG.md`, and `LICENSE` are now
  absolute URLs. As relative links they resolved to 404 in the PyPI
  project-page rendering of the long description (GitHub rendered
  them fine; PyPI does not).

### Added

- `docs/development.md`: a contributor-facing guide covering how to
  reproduce CI checks locally — `pytest --cov` invocations matching the
  CI configuration, how to obtain and pin `tla2tools.jar` for running
  `scripts/check-formal.sh`, expected TLC state counts for each model,
  and a per-badge explanation of what the README badges report.
- `docs/index.md`: new "For contributors" section linking the
  development guide.
- `AGENTS.md` at the repository root: a focused orientation file for
  any agent or human opening the repository for the first time. It
  collects, in one place, the seven hard invariants (frozen
  `__all__`, eight guarantees, always-on `CrashDurability`,
  cross-device errors, unspecified symlinks, no `fsync_policy`, the
  four `safeatomic_config` keys), the six observed API surprises
  (`concurrency='lock'` default, `try_acquire_lock` returns `bool`,
  `check_checksum` kwarg name, bytes-only `AtomicWriter.write`,
  `safeatomic_config` as context manager, explicit kwargs winning
  over scope), the release flow, the branch-protection rules on
  `main`, the family of related repositories, and the "don'ts".
- `docs/release-process.md`: the canonical end-to-end release
  procedure for maintainers — versioning policy, pre-flight, opening
  the release PR, the GitHub Release, the manual PyPI deploy
  approval, the post-publish smoke test, and rollback options
  (yank vs. fix release). Linked from `CONTRIBUTING.md` and
  `docs/index.md`.
- `CONTRIBUTING.md`: a header pointer to `AGENTS.md` for first-time
  contributors, a note on the Python 3.12 vs 3.13 CI matrix
  (specifically the `pathlib.Path.resolve()` rewrite in 3.13 and the
  monkeypatch-recursion pitfall it created), and a short
  "Releasing" section linking to `docs/release-process.md`.

## [2.0.3] - 2026-05-19

Quality-of-release bump. Fixes a stale `__version__` attribute and
formalises the CI infrastructure assembled on top of 2.0.2 (coverage
reporting, TLA+ model-checking on push, dependency automation, PyPI
presence). No change to the public API: `__all__` remains frozen at the
same 43 exported names asserted at import time by
`_EXPECTED_PUBLIC_NAMES = 43`. No change to the guarantee matrix.

### Fixed

- `safeatomic.__version__` now reflects the installed distribution's
  metadata via `importlib.metadata.version("safeatomic")`. Up to and
  including 2.0.2, `__version__` was hard-coded in
  `src/safeatomic/__init__.py` and had drifted to `"2.0.0"` while
  PyPI metadata advanced to 2.0.2. A regression test
  (`tests/test_package_metadata.py::test_version_matches_installed_distribution_metadata`)
  pins the new contract. When the package is imported from a source
  tree without an installed dist-info, `__version__` falls back to the
  sentinel `"0.0.0+unknown"` rather than guessing.

### Added

- CI: TLA+ model-checking of the three protocol specs.
  - New workflow `.github/workflows/formal.yml`. Triggers on pushes to
    `main` whose diff touches `formal/**`, `scripts/check-formal.sh` or
    the workflow itself, and on `workflow_dispatch`. Per-PR runs are
    intentionally not included to keep PR feedback fast.
  - The job downloads `tla2tools.jar` v1.7.4 from the official TLA+
    release, **verifies its SHA-256** against the value pinned in
    `formal/README.md`, caches it (cache key includes the SHA-256 so a
    version bump invalidates the cache), and runs
    `scripts/check-formal.sh` end to end.
  - TLC output is uploaded as the `tlc-output` artifact (30-day
    retention) and inlined into `$GITHUB_STEP_SUMMARY`.
  - The job times out at 10 minutes (TLC currently finishes in
    well under a minute for all three specs on GitHub-hosted runners).
- CI: code coverage measurement and reporting.
  - `pytest` now runs with `--cov --cov-report=term-missing:skip-covered
    --cov-report=xml --cov-report=json` on both Python 3.12 and 3.13.
  - Each matrix job writes a coverage summary to `$GITHUB_STEP_SUMMARY`
    showing percentage, covered/total statements, covered/total
    branches, missing lines, and partial branches.
  - The Python 3.12 job uploads `coverage.xml` as a workflow artifact
    (`coverage-xml`, 30-day retention, via `actions/upload-artifact`
    v7.0.1) and posts it to Codecov.
  - The Codecov upload uses `fail_ci_if_error: false` so a Codecov
    outage does not block CI.
- CI: dependency automation via Dependabot.
  - New `.github/dependabot.yml` watching the `github-actions`
    ecosystem weekly (Monday 09:00 UTC), grouping all eligible bumps
    into a single PR, labelled `dependencies` and `github-actions`,
    with commit prefix `chore(ci)` and a 5-PR concurrency cap.
- `README.md` badges across the top:
  - PyPI version, Python versions, CI status, Codecov coverage,
    "Formal models (TLA+)" status, MIT licence.
- Documentation sweep:
  - `docs/` reorganised for first-time visitors (positioning,
    troubleshooting, issue templates, link audit).
- `tests/test_package_metadata.py` (new): pins `__version__` matches
  `importlib.metadata` and `__all__` size remains 43.
- Issue #3 (`good first issue`): "Document destructive=True doctor()
  usage in CI" — recipe and GHA snippet so users can exercise the
  destructive probes (`create_excl_0600`, `fsync_file`, `fsync_dir`,
  `atomic_replace`, `lock_sidecar`, `checksum_sidecar`) on their own
  storage and post a summary to `$GITHUB_STEP_SUMMARY`.

### Changed

- `actions/upload-artifact` and `actions/download-artifact` bumped via
  Dependabot to v7.0.1 / v8.0.1 respectively (publish workflow), and
  v7.0.1 (ci workflow coverage artifact). All references stay
  SHA-pinned.

### Guarantees

No change to the guarantee matrix. `__all__` still 43 names. No new
exception classes. No behaviour change in `src/safeatomic/` beyond the
`__version__` source.

## [2.0.2] - 2026-05-19

First public release reaching PyPI. Documentation- and packaging-only
bump on top of 2.0.1 (which lived as a GitHub release only and was never
published to PyPI; that tag and release have been removed). No
source-code changes vs. 2.0.1; the public surface remains frozen at the
same 43 exported names asserted at import time by
`_EXPECTED_PUBLIC_NAMES = 43`.

### Added

- `docs/` user-facing guide:
  - `docs/index.md` — index linking every document and external resource
  - `docs/getting-started.md` — installation and first write/read
  - `docs/guarantees.md` — four primary and four supporting guarantees,
    composability and limits
  - `docs/supported-environments.md` — Tier 1/2/3 (NonTarget) matrix,
    safety policy, symlinks
  - `docs/doctor.md` — `inspect_guarantees` vs `doctor`, destructive
    probes, usage patterns
  - `docs/api-reference.md` — the 43 public names grouped by category,
    one sentence each, with cross-links to examples
- `examples/` runnable scripts (shipped in the sdist, excluded from the
  wheel): eight progressive scripts (`01_write_read_basic` through
  `08_config_safety_policy`) plus `examples/README.md` with the index
  table and an "honest surprises" section.
- Per-file ruff ignores for `examples/**` (`T20`, `D`, `S101`,
  `PLR2004`, `TRY003`, `TRY301`, `BLE001`) so example code can use
  `print` and `assert` without lint noise without relaxing rules
  elsewhere.

### Changed

- `[tool.hatch.build.targets.sdist]` now also includes `examples/**`.
  The wheel build target remains `src/safeatomic` only.
- `.github/workflows/publish.yml` verify step extended:
  - asserts the sdist contains `examples/README.md` and representative
    example scripts in addition to `formal/`, `docs/formal-models.md`
    and `scripts/check-formal.sh`;
  - asserts the wheel ships none of `formal/`, `examples/`, `tests/`,
    `scripts/` (previously only `formal/` was checked).
- `README.md` "Docs" link now points directly at `docs/index.md`.

### Guarantees

No change to the guarantee matrix. `__all__` remains frozen at 43 names.
No new exception classes. No behaviour change in `src/safeatomic/`.

## [2.0.1] - 2026-05-19 [withdrawn]

> **Not published to PyPI.** This version existed as a GitHub release
> only; the release and tag were deleted before publication when a
> packaging-verification bug was discovered. The fixes and additions
> below are included in 2.0.2.

No source code changes vs. 2.0.0. This bump shipped the TLA+ models,
model-checking runner, and supporting documentation alongside the
package, and re-pointed project URLs at the canonical public
repository.

### Added

- `formal/` directory shipped in the source distribution (excluded from
  the wheel): three TLA+ models (`SafeAtomicSmoke.tla`,
  `SafeAtomicLock.tla`, `SafeAtomicChecksum.tla`) with their `.cfg`
  files, a `formal/README.md` orientation note, and
  `formal/reports/MANIFEST.json` plus raw TLC stdout reports from the
  canonical run (TLC 2.19, tla2tools v1.7.4
  sha256 `936a262061c914694dfd669a543be24573c45d5aa0ff20a8b96b23d01e050e88`,
  OpenJDK 21.0.11). The MANIFEST records what each model proves and
  explicitly lists what model-checking does **not** verify.
- `scripts/check-formal.sh` — POSIX shell runner for the three models.
  Honours `TLC_JAR` env var or `~/.local/bin/tlc` wrapper; writes to a
  temp directory by default; `--update-reports` overwrites the committed
  reports for canonical refresh. Documented exit codes.
- `docs/formal-models.md` — overview of the three-layer evidence stack
  (models fix the protocol contract; tests exercise the implementation;
  runtime probes inspect the environment). Explicit "not formally
  verified" framing.
- `docs/fsync-policy-not-adopted.md` — pointer document explaining why
  safeatomic does not expose a Redis-style `fsync_policy` knob, and where
  that decision is recorded (ADR-0012 in the private design corpus).

### Changed

- `[project.urls]` re-pointed at `https://github.com/deepcausa/safeatomic`
  (Homepage, Repository, Issues, Changelog).
- `[tool.hatch.build.targets.sdist]` now also includes `formal/**` and
  `scripts/**`. The wheel build target remains `src/safeatomic` only; a
  comment in `pyproject.toml` documents this asymmetry.
- README §"Formal model" replaced by §"Formal protocol models" that
  points at the local `formal/` directory and `docs/formal-models.md`,
  and explicitly states the wheel does not ship these models.
- `tests/test_tla.py` reads the local `formal/` directory under the repo
  root (no longer a sibling design corpus path), accepts a `TLC_JAR` env
  var as an alternative to the `~/.local/bin/tlc` wrapper, and skips
  cleanly when TLC or Java are unavailable.

### Guarantees

No change to the guarantee matrix. `__all__` remains frozen at 43 names
(asserted at import time by `_EXPECTED_PUBLIC_NAMES = 43`). No new
exception classes. No behaviour change in `src/safeatomic/`.

## [2.0.0] - 2026-05-18

First stable v2 release. Public API frozen at 43 explicitly exported names.
All guarantees documented in `design/guarantees-formalization.md` and the
ADR series under `safeatomic-project/adr/`.

### Added

- ADR-0008: late-EXDEV normalisation. `move_atomic` wraps the final
  `os.replace` and translates any `OSError(errno.EXDEV)` into
  `CrossDeviceAtomicityError(src, dst)` with `__cause__` set to the
  original `OSError` for diagnostics. Uniform across `safety="strict"`,
  `"warn"`, and `"best_effort"`. No copy/delete fallback.
- ADR-0009: missing checksum sidecar is `FileNotFoundError`. Both
  `verify_checksum(path)` and `read_atomic(path, check_checksum=True)`
  raise `FileNotFoundError` when the `.sha256` sidecar is absent.
  `ChecksumMismatchError` is reserved for genuine mismatches with real
  hex digests on both sides. No new exception class.
- ADR-0010: `SymlinkPolicy = Unspecified` recorded as a binding public
  contract. Callers with symlink-sensitive workloads must resolve
  (`Path.resolve(strict=True)`) or reject (`Path.is_symlink()`) before
  invoking write/read/move APIs. Adopting any policy in the future is a
  major-version change.
- ADR-0011: parent-directory `fsync` failure dispatch. `_fsync_dir` now
  routes failures through `safety`:
  - `strict` re-raises the raw `OSError`.
  - `warn` emits `UnsupportedEnvironmentWarning` and continues.
  - `best_effort` is silent (DEBUG-level log only).

  No rollback under any branch (the `os.replace` already succeeded; the
  previous content is gone). No new exception class.
- Regression test module `tests/test_regressions_v2_0_bugfixes.py`
  pinning the four pre-release bugfixes and the three new parent-fsync
  dispatch branches (+3 tests vs. pre-closure).

### Changed

- `_fsync_dir` (private) split into `_fsync_dir` + internal
  `_fsync_dir_handle_failure(directory, exc, safety, *, stage)`. Three
  call sites (`_write_core` step 12, `move_atomic` step 6,
  `AtomicWriter.commit`) now forward the effective `safety` policy.
- `atomic_json_dump`, `atomic_yaml_dump`, and `atomic_yaml_dump_ruamel`
  now accept an explicit `encoding=` keyword and honour
  `safeatomic_config(encoding=...)` symmetrically with the loader
  counterparts. Previously the dumpers ignored `safeatomic_config`.
- README §Safety policy extended with four subsections (late-EXDEV,
  parent-dir fsync, checksum sidecars, symbolic links) cross-referencing
  ADRs 0008–0011.
- `decisions-from-review.md`, `failure-model.md`,
  `guarantees-formalization.md`, and `api-v2-proposal.md` annotated
  with the four new ADR cross-references.

### Fixed

- `AtomicWriter.__exit__` no longer commits after explicit
  `.abort()` / `.commit()`. New `_aborted` flag short-circuits the
  context-manager exit when the user already finalised the writer
  explicitly (no double-commit, no commit-after-abort).
- `move_atomic` no longer leaks raw `OSError(EXDEV)` from the final
  `os.replace` step. See ADR-0008.
- `atomic_*_dump` helpers no longer ignore the `encoding` set via
  `safeatomic_config(...)`. Loader/dumper symmetry restored.
- `verify_checksum(path)` with absent sidecar now raises
  `FileNotFoundError` (previously surfaced inconsistently).
  `read_atomic(check_checksum=True)` with absent sidecar likewise raises
  `FileNotFoundError`. See ADR-0009.

### Guarantees

- `CrossDeviceSafety`: uniform across all `safety` levels — raises
  `CrossDeviceAtomicityError`, never silently copies (ADR-0008).
- `IntegrityDetection`: `FileNotFoundError` (absence) and
  `ChecksumMismatchError` (genuine mismatch) are disjoint and aligned
  across `verify_checksum` and `read_atomic` (ADR-0009).
- `CrashDurability`: parent-directory fsync failure dispatched via
  `safety`. No silent durability-loss under `safety="strict"`
  (ADR-0011).
- `SymlinkPolicy`: explicitly `Unspecified`. Callers MUST pre-resolve or
  reject (ADR-0010).
- `__all__` frozen at 43 names. No new exception classes were added in
  this release.

### Migration notes (vs. pre-release behaviour, not vs. v1.x)

- Callers under `safety="strict"` may now observe `OSError` propagating
  from parent-directory fsync that was previously silently swallowed.
- Callers catching `ChecksumMismatchError` for absent sidecars must add
  `FileNotFoundError` to their except clauses.
- Callers relying on raw `EXDEV` from `move_atomic` must catch
  `CrossDeviceAtomicityError` (or its parent `AtomicityError`).

---

## v1.x → v2.0 migration

v2.0 is a clean rewrite of v1 and is **not API-compatible**. v1.x consumers
should pin to the `v1.0.0` tag on the legacy repository until they choose
to migrate.

Highlights of the differences (full migration guide in `docs/migration-v1-to-v2.md`
when v2.0 ships):

- No more `safeatomic.atomic` module. Import everything from `safeatomic`.
- Public API restricted to 43 explicitly listed names. Internal symbols
  (constants, helpers) are no longer accessible.
- New `safety` keyword on every write/read/move operation, defaulting to
  `"strict"` (fail-closed on unsupported filesystems).
- New public exception hierarchy under `SafeAtomicError`.
- New inspection API: `inspect_guarantees(path) -> GuaranteeReport`.
- `read_atomic` parameter renamed from `verify_checksum` to
  `check_checksum`. No deprecation alias.
- `atomic_write` alias removed (use `write_atomic`).
- `move_atomic_force` removed (use `move_atomic(force=True)`).
- `lock_info_pretty` removed (use `str(LockInfo)`).
- `try_acquire_lock(force=...)` removed (use `force_release_lock` then
  `try_acquire_lock`).
- XML and Pickle helpers removed; deferred to v2.1 with security review.
- Minimum Python version raised to 3.12.

[Unreleased]: https://github.com/deepcausa/safeatomic/compare/v2.0.4...HEAD
[2.0.4]: https://github.com/deepcausa/safeatomic/releases/tag/v2.0.4
[2.0.3]: https://github.com/deepcausa/safeatomic/releases/tag/v2.0.3
[2.0.2]: https://github.com/deepcausa/safeatomic/releases/tag/v2.0.2
[2.0.1]: https://github.com/deepcausa/safeatomic/compare/v2.0.0...v2.0.2
[2.0.0]: https://github.com/deepcausa/safeatomic/releases/tag/v2.0.0
