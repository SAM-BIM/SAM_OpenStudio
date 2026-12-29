# Project progress: SAM_OpenStudio (2027-Q1)

Last updated: 2026-12-29. Active quarter: `sow/2027-Q1`. Frozen quarter: `sow/2026-Q4`.

This file starts the 2027-Q1 record. It does not repeat Q4 history: read the frozen Q4 record with `git show c0df441efb6f72d0826183be0fe801cfe5624345:PROJECT_PROGRESS.md`.

## Closeout: SAM_OpenStudio#40 (master build fix) - 2026-12-29

- **PR/status:** [SAM_OpenStudio#40](https://github.com/SAM-BIM/SAM_OpenStudio/pull/40) merged into `master` at `80ae5292bbe9dae41f1ae45b9e61068eaa412846` on 2026-12-29 (head `ff71fbd3c8aec60fbcc00776d7e5b0a3861bf2a8`), on the owner's instruction.
- **Work:** the `.github/workflows/build.yml` change of #38, applied to `master`. No other file.
- **Decisions:** promoted now rather than with the end-of-March release. Recorded here because `master` carries no progress file and `sow/2026-Q4` is frozen.
- **Validation:** `build` and `spdx` passed on the PR head; [push build on `master`](https://github.com/SAM-BIM/SAM_OpenStudio/actions/runs/52582975331) passed, cloning SAM_Tas at its default branch.
- **Remaining gaps:** none for this fix. No review was posted.
- **Follow-up:** none.

## Frozen Q4 reference

- Frozen branch: `sow/2026-Q4` at `c0df441efb6f72d0826183be0fe801cfe5624345`. Do not commit to it, except a post-merge docs-only closeout the owner has approved.
- Q4 release: `master` at `aeee77bef00555933330393464174eaa0140c6aa` after [SAM-BIM/SAM_OpenStudio#37](https://github.com/SAM-BIM/SAM_OpenStudio/pull/37) (release PR, merged by the owner).

## Unfinished work carried into 2027-Q1

- Carried from `sow/2026-Q4`: the `build.yml` clone fallback of SAM_OpenStudio#38 (merge `971364ec`), so master-based builds find SAM_Tas. Done in this branch.
- F-S11-2 (fractional unmet hours) is open: owner decides the next production correction, with its own compatibility review.

## Log

- 2026-12-29: `sow/2027-Q1` created from `master`. `AGENTS.md` and `CLAUDE.md` restored from the frozen Q4 commit; quarter references updated. Deferred internal documents removed in the bootstrap PR (lists in its description).
