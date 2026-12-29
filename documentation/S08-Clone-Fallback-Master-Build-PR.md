# CI: S08 SAM_Tas clone fails on a push to `master`

Branch `fix/s08-clone-fallback-q4`, base `sow/2026-Q4` (`f6eeb2b`). Not merged.
**Tested content:** `60123f64bd07c15e07364f7ea5556f8526637567` (the workflow change). Later commits are record-only;
the final head and its checks are in the PR description.

## Defect

Run `52547002679` (push to `master`, merge `aeee77be`) failed in `.github/workflows/build.yml`, step "Clone S08
evaluation core (SAM_Tas, sparse)", with `No SAM_Tas branch among:`. The step built candidates from the PR head ref and
`sow/*` base/ref names only; a push to `master` has none, and unlike the two other clone blocks it had no fallback. The
release PR head `4cb605be` passed because it had a head ref (`release/2026-Q4`) that SAM_Tas also had.

## Change

That step only. After the existing candidates: SAM_Tas's newest `sow/YYYY-Qn`, then its default branch. A push (or
manual run) on `master`/`main` skips the newest-`sow` candidate, so it takes the default branch like SAM, SAM_SQLite
and SAM_Validation in this job (same guard as SAM_SolarCalculator's `build.yml`). A failed clone now stops the step.

## Decision

Owner, 2026-12-29: add the `master`/`main` guard, so a `master` build never compiles newer quarterly SAM_Tas code
against released dependencies.

## Validation

The step's script, extracted from the YAML with the `${{ }}` values substituted, run in Windows PowerShell 5.1 against
the SAM-BIM remotes (2026-12-29). CI runs it in PowerShell 7.

| Case | head / base / ref_name | Result |
|---|---|---|
| Old script, push `master` | - / - / `master` | exit 1, `No SAM_Tas branch among:` (reproduces) |
| New, push `master` | - / - / `master` | default branch `master` (`b003f880`), exit 0 |
| New, push `sow/2026-Q4` | - / - / `sow/2026-Q4` | `sow/2026-Q4` (`f9b3ba88`), exit 0 |
| New, PR into `sow/2026-Q4` | `fix/s08-clone-fallback-q4` / `sow/2026-Q4` / `n/merge` | `sow/2026-Q4`, exit 0 |
| New, release PR into `master` | `release/2026-Q4` / `master` / `n/merge` | `release/2026-Q4`, exit 0 (unchanged choice) |
| New, manual run on a feature branch | - / - / `fix/s08-clone-fallback-q4` | `sow/2026-Q4`, exit 0 |

GitHub runs: listed in the PR description.

**Not verified:** a real push to `master` with this change, and the guard path on a CI runner (only a `master`/`main`
ref takes it). `master` stays failing until a later release PR promotes the fix.

## Next step

Owner review and merge into `sow/2026-Q4`, then the `PROJECT_PROGRESS.md` closeout on `sow/2026-Q4`. Promote to
`master` with a later release PR.
