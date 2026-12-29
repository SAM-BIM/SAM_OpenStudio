# Project Progress - SAM_OpenStudio (2026-Q4)

## Q4 closeout: SAM_OpenStudio#38 (S08 clone fallback for master builds) - 2026-12-29

- **PR/status:** [SAM_OpenStudio#38](https://github.com/SAM-BIM/SAM_OpenStudio/pull/38) merged into `sow/2026-Q4` at `971364ec181b95ee49c1faf2bb2c754aa90377c5` on 2026-12-29 (head `3c48ceca8292d4dc58d39119715aafd8b9cd191a`).
- **Work:** the "Clone S08 evaluation core" step in `.github/workflows/build.yml` no longer fails when no branch name matches. A push to `master`/`main` takes SAM_Tas's default branch; other unmatched refs take its newest `sow/YYYY-Qn`, then the default branch.
- **Decisions:** owner: a `master` build takes SAM_Tas from `master`.
- **Validation:** `build` and `spdx` passed on the PR head; [post-merge build on `sow/2026-Q4`](https://github.com/SAM-BIM/SAM_OpenStudio/actions/runs/52572694297) passed. The `master` case was checked by running the step's script locally (`documentation/S08-Clone-Fallback-Master-Build-PR.md`). No Codex review was posted.
- **Remaining gaps:** not verified on a real push to `master`. `master` still has the old step and its build stays failing until a later release PR promotes this fix.
- **Follow-up:** promote the fix to `master` (owner decision). The fix also has to be carried into `sow/2027-Q1`.

## Q4 release merged into master (SAM_OpenStudio#37) - 2026-12-29

- **PR/status:** [SAM_OpenStudio#37](https://github.com/SAM-BIM/SAM_OpenStudio/pull/37) merged into `master` at `aeee77bef00555933330393464174eaa0140c6aa` on 2026-12-29.
- **Work:** promoted `release/2026-Q4` (`4cb605beb144c0dee787f6e440129998119c730f`) into `master` with a merge commit. The merge tree equals the release tree.
- **Decisions:** the release branch is `sow/2026-Q4` without the internal agent and continuity files; other internal-looking documentation is retained, and non-essential documentation housekeeping is deferred to Q1 (owner, 2026-12-29).
- **Validation:** push-to-`master` runs on the merge commit: [Build (Windows) failure](https://github.com/SAM-BIM/SAM_OpenStudio/actions/runs/52547002679).
- **Remaining gaps:** **the build on `master` fails** in the step "Clone S08 evaluation core (SAM_Tas, sparse)" of `.github/workflows/build.yml`, before compilation. The step tries the PR head ref and Q4 base/ref names only, so a push to `master` finds no SAM_Tas branch. The same tree passed on the release PR head. Not done, as instructed: installer, tags, publication, deployment, quarter freeze, Q1 bootstrap. `sow/2026-Q4` and `release/2026-Q4` are kept.
- **Follow-up:** open: give that step a fallback (default branch or newest `sow/*-Q4`), through a feature PR.

## S11 OpenStudio results round-trip validation closeout - 2026-11-23

> Phase B remains subject to S10's declared validation limitation (`SAM|FixB|Heating|designDayPeak.hourOfDay` BLOCKED);
> an S11 PASS is not a Phase B PASS.

- **PR**: SAM-BIM/SAM_OpenStudio#34 (`feature/s11-openstudio-results-roundtrip`) -> `sow/2026-Q4`. **Merged 2026-11-23** as merge commit `dea33bcd1080bb2864b454ae069b5e19f147ef1f`, whose parents are base `194ee1e67a809a8f93f50553429a67693b76a14a` and approved head `d234faf9b9706dc05a356d4d2aa63e9b77461bea`; the merge tree equals the approved head. Merged with `gh pr ready` then `gh pr merge 34 --repo SAM-BIM/SAM_OpenStudio --merge --match-head-commit d234faf9...`, with explicit owner approval of that SHA in chat, no auto-merge and no bypass. Immediately before: OPEN, MERGEABLE/CLEAN, Build (Windows) [45172690508](https://github.com/SAM-BIM/SAM_OpenStudio/actions/runs/45172690508) and SPDX [45172690504](https://github.com/SAM-BIM/SAM_OpenStudio/actions/runs/45172690504) SUCCESS on `d234faf9` (producer 58/58, S09 + S11 read-back 260/260), no reviews, `sow/2026-Q4` unprotected with no rulesets.
- **Status**: S11 **accepted (local real-run PASS) on both signed-off fixtures** `s08-fix-box` and `s08-fix-two`. Not a Phase B PASS (limitation above). Hosted CI runs only the offline tests.
- **Work**: independent SQL/ESO results reference (`benchmark/SAM.Analytical.OpenStudio.ResultsReadBack` + `os-results-readback` CLI) judged against the captured producer objects (SAM-P), the SAM_UI/GH import (SAM-I) and B1a; producer split with `--sam-results` and the Total-basis F3 note; behaviour-neutral S09 identity extraction; acceptance driver, receipt build and evidence packer; F-S11-1 (#35) and F-S11-2 (SAM#219) integrated with positive regressions; driver Git correction (`d4052941`, completed `bb74882`: receipt invalidated before git discovery, git exits checked, effective test-process timeouts with tree kill). Record: `documentation/S11-OpenStudio-ResultsRoundTrip-PR.md`. No importer, writer, schema, SAM core, SAM_UI, SAM_Tas, fixture, tolerance or gate change.
- **Validation**: tested content `bb74882161af1a477e6941e0d58be07e836dd53f`, pins SAM `f8f8eb64`, SAM_Validation `2a3acfaf`, SAM_Tas `922044fa`, SAM_SQLite `ec2eb86d`, in an isolated short workspace with APPDATA redirected. Offline: read-back 260/260, producer 58/58, importer 488 passed / 2 skipped; both S09 saved-run replays byte-identical. Real runs (fresh receipt `72593067…`, Budapest EPW `472ffb4e…`, portable OpenStudio `3.10.0+86d7e215a1`; **2 of 2 engine attempts**, no retry): readback PASS box 54/54, two-zone 85/85, 0 FAIL/BLOCKED; complete 8760-hour SQL and ESO coverage for every required series; closure PASS; OD-7 Total-vs-Sensible met on both (margins >= 1.46e8 x tolerance); controls PASS, deleted/duplicated hour BLOCKED, Sensible substitution FAIL as required. Evidence: `documentation/S11-OpenStudio-ResultsRoundTrip-evidence/revision-2-2026-11-23/` (stored byte for byte, `SHA256SUMS.txt` 86/86); SQL/ESO machine-local under `C:\TasOut\s11\r2-20261123\`, workspace `SAM-BIM\.s11r3-20261123\`.
- **Unresolved**: S10's FixB heating design-day-hour limitation is outstanding (S11 adds no analogous row: no design days or sizing on these fixtures; design load unavailable, OD-4). Real not-met totals are 0 h on both fixtures, so the **fractional unmet-hours (F-S11-2) and shared-prefix not-met (F-S11-1) behaviour is covered offline only**. Separately tracked: `Modify.AddResults` suffix-only design-day/surface lookups; generated-name identity for same name + same Guid prefix; SAM#219 Revit compatibility (deferred by the owner).
- **Cleanup**: remote `feature/s11-openstudio-results-roundtrip` deleted with `--force-with-lease=...:d234faf9` after confirming it was the approved head, an ancestor of `sow/2026-Q4`, and used by no open PR; the ref is absent. The session worktree `.claude/worktrees/awesome-cartwright-bcd372` was detached at `dea33bcd` (kept, not removed) and the local branch deleted with `git branch -d`.
- **Next step**: per plan section 11, each needing its own owner start: SAM roadmap S11 row and handoff (narrow exception), OD-5 SAM_Validation METRICS.md docs PR, and the listed follow-ups. Phase B gate treatment of the S10 limitation remains an owner decision. S12 not authorised.

## F-S11-1 OpenStudio zone result identity closeout - 2026-10-24

- **PR**: SAM-BIM/SAM_OpenStudio#35 (`fix/s11-zone-result-identity`) -> `sow/2026-Q4`. **Merged 2026-10-24** as merge commit `4b020585c361eca88c259c0fb902995709bbb1fa`, whose parents are base `ec204cbb0dbfedbcd5ea18428d24382fd0429b87` and approved head `54026386b34a8e9d6e317d16b5c2087dedd08ec6`; the merge tree equals the approved head. Merged with `gh pr ready` then `gh pr merge 35 --repo SAM-BIM/SAM_OpenStudio --merge --match-head-commit 54026386...`, with explicit owner authorisation in chat, no auto-merge and no bypass. Immediately before: OPEN, MERGEABLE/CLEAN, build and spdx SUCCESS on `54026386`, no review comments, no Q4 branch rules.
- **Status**: complete for F-S11-1 only (annual result normalisation in `OpenStudioSimulationRunner.ExtractResultSet`). Not an S11 acceptance, not Phase B; S11 PR #34 remains Draft and its pinned `Finding_SharedGuidPrefix_...` test is not yet reconciled.
- **Work**: zone-level/enclosure report keys are remapped onto Ideal Loads keys by the generated-name identity `<SanitizedName>_<GuidFirst8>`, not the 8-character Guid suffix, and only when the SQL `Zones.ZoneName` inventory proves the identity unique (one unnumbered zone, no numbered key read). Missing/empty/unmatched inventory, OpenStudio ` <n>` numbered names, ambiguous identities and two keys on one room stay unmapped, never guessed or overwritten. Three revisions after two independent REVISE reviews. Files: `SAM_OpenStudio/SAM.Analytical.OpenStudio/Classes/OpenStudioSimulationRunner.cs`, `tests/SAM.Analytical.OpenStudio.Tests/C5/ZoneResultIdentityTests.cs`, record `documentation/F-S11-1-Zone-Result-Identity-PR.md`. No writer name, Guid format, schema, public API, fixture or tolerance change.
- **Validation**: tested content `b8b38e6ed4a622ffacd914a22b027ad245d3af7b`. Local Release x64 (APPDATA redirected, no Grasshopper deployment, sibling SAM/SAM_SQLite builds via machine-local junctions): fresh rebuild 0 errors; 17/17 identity tests (new cases fail on the previous revision); full offline suite `TestCategory!=Simulation` 488 passed / 0 failed / 2 skipped. Independent review (parent-local `.review-s11-zone-identity-r3-20261024/REVIEW.md`) rebuilt, passed 17/17 and reran the hidden-collision probe with the safe unmapped outcome. Hosted Build and SPDX green, but hosted CI does not run these main-project tests. No EnergyPlus or other engine run.
- **Unresolved**: F-S11-2 (SAM integer `UnmetHours` truncates fractional not-met time); `Modify/AddResults.cs` suffix-only design-day/surface lookups can misassociate whenever Guid prefixes collide, even for different names; `ToSAM_SpaceSimulationResults` exact-name lookup cannot separate two rooms with the same name and prefix. Each needs its own owner-authorised scope. S10's declared FixB heating design-day hour limitation is unchanged.
- **Cleanup**: remote `fix/s11-zone-result-identity` deleted with `--force-with-lease=...:54026386` after confirming it is an ancestor of `sow/2026-Q4` and no open PR used it. The local branch is kept because the preserved worktree `.worktrees/SAM_OpenStudio-zone-identity` still uses it (fully merged; delete it after removing that worktree). The machine-local junctions `.worktrees/SAM` and `.worktrees/SAM_SQLite` are not in Git.
- **Next step**: owner decision on the next production correction (recommended: F-S11-2 fractional unmet hours, with its own compatibility review), then integrate this fix into S11 #34 and reconcile its finding test as a separately reviewed step. No S11 acceptance run, Phase B or S12 is authorised.

## S09 OpenStudio independent native-input read-back closeout - 2026-10-23

- **PR**: SAM-BIM/SAM_OpenStudio#33 (`feature/s09-openstudio-input-readback`) -> `sow/2026-Q4`. **Merged 2026-10-23** as merge commit `81acb8e794efa0f05f973e27f226b4d64c02c2e2`, whose parents are base `7f216657bd03b740644ae12d6ff099396ee997e0` and approved head `39a6c90c24b31e82d26f44ed9fefaf0037d41726`. The merge used `gh pr merge 33 --repo SAM-BIM/SAM_OpenStudio --merge --match-head-commit 39a6c90c...`, with explicit owner approval in chat, no auto-merge and no bypass. Immediately before: OPEN, MERGEABLE/CLEAN, build and spdx SUCCESS on `39a6c90`.
- **Status**: complete for S09 scope: scoped native-input conformance under S07 section 5.2 (amendment U1). Not simulation equivalence and not a Phase B PASS (S08-S11 PASS is needed). S10 not started.
- **Work**: independent OSM/IDF native-input read-back comparator and report, writer ventilation alignment, opaque multi-layer layer order on import (revision 11), and OUT-OF-ENGINE-SCOPE reporting for opaque optics on faces EnergyPlus 25.1 does not use (revision 12). Details: `documentation/S09-OpenStudio-InputReadBack-PR.md`.
- **Validation**: independent review accepted the code (tested content `8edf793a`) and final evidence. Local acceptance at `d26665bd`, pack `documentation/S09-OpenStudio-InputReadBack-evidence/acceptance-2026-10-23/`: both fixtures PASS, 21/21 negatives FAIL by intended mechanism, 24 packed reports match raw reports. Local Release x64: S09 120/120, benchmark 51/51. Hosted: Build and SPDX green at final head `39a6c90`. The acceptance run is local only; hosted CI does not run it.
- **Unresolved**: acceptance scripts under Windows PowerShell 5.1 (`$PSScriptRoot` in parameter defaults; ANSI read in `Pack-S09-Evidence.ps1`) are unchanged, with workarounds in the pack README. Writer effect on results is unmeasured (no engine run). The used-faces-only EnergyPlus premise is S07's and was not re-verified. See the record's "Unresolved, risks, limits".
- **Cleanup**: remote `feature/s09-openstudio-input-readback` deleted with `--force-with-lease=...:39a6c90c` after confirming it is an ancestor of `sow/2026-Q4` and no open PR used it; local branch deleted (`git branch -d`). No worktree touched.
- **Next step**: SAM roadmap S09 row reconciled in SAM `sow/2026-Q4`. S10 needs its own owner start. Phase B gates and the Phase C freeze are unchanged.

## S06 OpenStudio CLI selection closeout - 2026-10-20

- **PR**: SAM-BIM/SAM_OpenStudio#32 (`fix/s06-openstudio-cli-sdk-match`) -> `sow/2026-Q4`. **Merged 2026-10-20** as merge commit `a9429f7cea975a8f660bac4407779c3828e86627`, whose parents are base `d4216f35` and approved head `3082dc6acebd38778d0e81b1e9b491ac4a759273`. The merge used `gh pr merge 32 --merge --match-head-commit 3082dc6a...`, with explicit owner approval in chat, and no auto-merge or bypass. Immediately before the merge: not draft, MERGEABLE/CLEAN, build and spdx green on `3082dc6`, no reviews or review comments, `sow/2026-Q4` unprotected.
- **Status**: complete. This PR supports roadmap S06 (SAM_Deploy#66, the installed smoke candidate).
- **Work**: when more than one OpenStudio CLI is found and no explicit path is given, `Query.OpenStudioCliPath()` now prefers the first CLI whose `--version` equals the loaded SDK version. Otherwise it keeps the first one found, as before (prefer, not refuse). An explicit path is never version-checked (unchanged). New helpers: the pure selection rule `OpenStudioCliPath(candidates, sdkVersion, cliVersion)`, and `OpenStudioCliVersion(cliPath)`, which is cached.
- **Files changed**:
  - `SAM_OpenStudio/SAM.Core.OpenStudio/Query/OpenStudioCliPath.cs`;
  - `benchmark/SAM.Analytical.OpenStudio.Benchmark.Tests/OpenStudioCliSelectionTests.cs` (9 tests, new);
  - `documentation/S06-OpenStudio-Cli-Selection-PR.md` (the record).

  Tested content `1f4bf60c`. `1f4bf60c..a9429f7c` adds only the record document.
- **Validation**:
  - Local: 51/51 benchmark tests, rerun on 2026-10-20: `dotnet test benchmark/SAM.Analytical.OpenStudio.Benchmark.Tests/SAM.Analytical.OpenStudio.Benchmark.Tests.csproj -c Release -p:Platform=x64 --filter "TestCategory!=Simulation"`. A mutation check fails 4 of the 9 new tests.
  - Hosted: build and spdx on `3082dc6`; post-merge Q4 Build (Windows) [39409026705](https://github.com/SAM-BIM/SAM_OpenStudio/actions/runs/39409026705) PASS on `a9429f7c`.
  - End to end, licensed (SAM_Deploy#66 evidence): a genuine install of the hosted SAM_Deploy installer run #227, which pins `1f4bf60c`, with ladybug OpenStudio 3.11.0 first on `PATH`. The OpenStudio run used the SDK-matching 3.10.0 CLI.
- **Decisions**:
  - Prefer, not refuse: refusing a non-matching CLI would be an owner decision.
  - Match on the full core version (`3.10.0`).
  - The S06 provenance check is "Not PASS: accepted limitation" (owner, 2026-10-20; documented in SAM_Validation#16). It does not concern this change.
- **Cleanup**: the remote `fix/s06-openstudio-cli-sdk-match` was deleted with `--force-with-lease=...:3082dc6a`, after confirming it was fully merged into `sow/2026-Q4` and that no open PR used it. The ref is now absent. The local branch was deleted after the checkout was fast-forwarded to `a9429f7c`. No worktree was touched.
- **Unresolved**: none for this repository. SAM_Deploy#66 repins its SAM_OpenStudio gitlink to `a9429f7c` (the exact merge commit, not this closeout).
- **Next step**: none here. S06 continues in SAM_Deploy#66 and the SAM roadmap closeout.

## Q4 engineering standards references closeout - 2026-10-16

- **PR**: SAM-BIM/SAM_OpenStudio#29 -> `sow/2026-Q4`, **merged 2026-10-16**, merge commit `adb703f6d70eecb29137113f56857457e8893ff4` pinned to approved head `0be6e762a14a8396af60377199586433f127a249` (`--match-head-commit`). Part of a five-repository rollout (SAM_OCCT#79, SAM_OpenStudio#29, SAM_Tas#102, SAM_Tas_Grasshopper#15, SAM_Psychrometrics#13).
- **Status**: complete. PR-head build and spdx green on `0be6e762`; post-merge Build (Windows) run `38886648466` succeeded on `adb703f6`. `sow/2026-Q4` has no branch protection or required reviews; none bypassed. No review findings were posted.
- **Work**: added a concise "Engineering Standards" section to `AGENTS.md` (+10 lines) linking SAM's canonical `docs/DIAGNOSTICS_STANDARD.md` and `docs/GH_COMPONENT_STANDARDS.md` on `sow/2026-Q4` (SAM PR #205) by stable GitHub URL; standards not copied. Diagnostics changes follow the first; Grasshopper changes follow the second where applicable. Existing rules unchanged.
- **Files changed**: `AGENTS.md` only. No source, tests, GH definitions or build files.
- **Validation**: both links return HTTP 200 and both files exist on SAM `sow/2026-Q4` (GitHub API). Diff scope checked as AGENTS.md only; CRLF preserved. Hosted checks as above.
- **Attribution**: owner-approved wording "Generated by Michal Dengusiak and CodeClaude" used in the PR description.
- **Cleanup**: remote and local `docs/sam-openstudio-engineering-standards-refs` deleted after confirming it was fully merged into `sow/2026-Q4` and no open PR used it.
- **Unresolved**: none.
- **Next step**: none required.

## Q4 agent instructions rollout closeout - 2026-10-12

- SAM-BIM/SAM_OpenStudio#27 merged as `3e6a60cbd1ea4f7218fcc4f2955b2f7da2c13933` (merge commit pinned to approved head `4c24edf81ce9c8b65eca34290f021b7b5db4347c`; base `sow/2026-Q4` `3f5940e50983589b138c391b0d25a20cafea359a`; validated content `edb3021510d68475177c27b75be3994e7c96e885`). Owner-authorized 2026-10-12 after an independent review (`AGENT_ROLLOUT_REVIEW_2026-10-12.md`, local to the owner's workspace, not committed).
- Docs only: AGENTS.md, CLAUDE.md, plus the rollout record `documentation/Agent-Continuity-Rollout-Q4.md`. No product code, build, workflow, dependency pin or tool changed; this closeout is the only `PROJECT_PROGRESS.md` change.
- Validation: local documentation checks and commands are in `documentation/Agent-Continuity-Rollout-Q4.md` (`git diff --check`, file scope, UTF-8/LF/no BOM, import). Hosted checks at the approved head: build success (run 38258005225); spdx success (run 38258005258). Dependency selection: dependency clones in the build log: SAM @ sow/2026-Q4, SAM_SQLite @ sow/2026-Q4, SAM_Validation @ sow/2026-Q4.
- Cleanup: remote docs/agent-instructions-rollout-q4 deleted with an expected-SHA lease on 4c24edf81ce9c8b65eca34290f021b7b5db4347c after confirming it is contained in sow/2026-Q4 and no open PR uses it as head or base; the local branch and its worktree are preserved (worktree in use). Other branches, worktrees and the frozen quarters were not touched.
- Remaining gaps: no agent-client behaviour or token benchmark has been run.
- Exact next step: Continue from the shared `AGENTS.md`. Open item carried from the pilots: verify on each installed agent client, in a fresh Q4 session, that it follows the instructions without loading the full progress history, and record the result.

## Q4 Tas result units correction closeout - 2026-10-12

- SAM-BIM/SAM_OpenStudio#26 merged as `e0f9d17cc392a7217694d3ed8805c187c9d4a58b`, approved head `310bcffc0bcf151d7d65f7ffdf8989f61b9e120a` (record-only commits after the tested content). Owner-approved. The OpenStudio result writer now stamps `ResultUnitsVersion = 1`; its values were already kWh/kW, so they are unchanged.
- Coordinated set (option A of SAM_Tas#92, owner-approved 2026-10-12): SAM#192 -> `be9c00cadb237cdc5a64351dce90dd7731be438c` (head `9268ccb7`), SAM_Tas_Grasshopper#13 -> `8054867fc317135e30792defe9796addfd12cef2` (head `d57b150c`), SAM_OpenStudio#26 -> `e0f9d17cc392a7217694d3ed8805c187c9d4a58b` (head `310bcffc`), SAM_Tas#98 -> `92bfad33c9812d0be4190fc18dfc1bb18d63adaa` (head `72c4f3fe`). Merge commits, each pinned to its approved full head SHA, in the approved order SAM -> Grasshopper/OpenStudio -> SAM_Tas the same day.
- Validation (recorded in the PR record): benchmark 42/42; main offline suite passes with the portable OpenStudio CLI on PATH, with the two documented optional SQL-fixture skips. Merged-Q4 CI: Build `38250215382` success at `e0f9d17c`. PR checks build/spdx green on the exact head; no review findings.
- Dependency CI: each downstream PR CI was rerun after SAM#192 merged and its task branch was deleted; the logs show `Cloning SAM-BIM/SAM @ sow/2026-Q4` (Grasshopper run `38247874467` attempt 2, OpenStudio run `38247876785` attempt 2, SAM_Tas run `38247884982` attempt 3, all success on the unchanged approved heads).
- Compatibility: results carry `ResultUnitsVersion = 1` (consumption kWh, peaks kW). Unmarked results are read by exact recorded `Source` (`SAM.Analytical.Tas` = legacy Wh/W, divided once; `SAM.Analytical.OpenStudio` = kWh/kW); any other producer or marker gives unknown units, which DesignExplorer shows as empty cells. Persisted results are not migrated. Limitation: generic parameter views and external scripts reading the raw parameter see Wh/W on old unmarked Tas results and kWh/kW on new ones; scripts that applied their own /1000 to Tas values must stop doing so for newly corrected results. Details: SAM `documentation/TasResultUnits-PR.md`.
- Cleanup: remote task branch `fix/tas-result-units-kwh` deleted with a lease on the approved head after confirming it was in `sow/2026-Q4` and no open PR used it; local branch deleted and the checkout returned to `sow/2026-Q4` (clean, equal to origin). No other branch touched.
- Remaining: none. Next: PR10 packaging and installed-build validation; not started.

## Q4 Grasshopper icon migration closeout — 2026-10-11

- SAM-BIM/SAM_OpenStudio#24 merged as `f9e16d29715cc3734eafb1cf9fcf0ae48c391be9`, reviewed final head `745be552f4d96931948f8eab643fd03a495d545a`. Merge commit; branches preserved. Approved frozen design applies to 6 concrete objects; component GUIDs/APIs/namespaces/behaviour preserved.
- Approved non-icon fix25 already merged as `68acc6a74aafb8f097e74e9795d91a2f05fda80f` and incorporated through normal Q4 merges. Matching official portable OpenStudio 3.10.0/EnergyPlus CLI resolves environment failures; process-local PATH only. No system installation, ACL change or existing test/skip weakening.
- Full Release x64 solution Restore,Build PASS; complete functional suite **352 passed / 0 failed / 2 existing optional SQL-fixture skips**, total354; complete benchmark **41 passed / 0 failed / 0 skipped**. Tested production/test tree `8f602f90`; final evidence commit docs only. Local evidence `.icon-migration/SAM_OpenStudio/environment/icon-final-*` in parent; reproducible configuration recorded in `documentation/Current-SAM-Coverage-Q4.md` and icon validation record.
- Skips: `RealSqlFixture_SpaceAndSurfaceResults_NoThrow`, `CreateDesignDays_RealSqlReproductionFixture_NoThrow`; real SQL fixture absent. Supply `SAM_OPENSTUDIO_TEST_SQL` or `tests/resources/sql/eplusout.sql` to run them. Existing skip conditions unchanged.
- Icon source/resource/embedded guards PASS: 6 token swaps, zero unrelated production C# changes against Q4, 6 manifest resource references, zero errors, all required embedded PNGs present; GUIDs unchanged. `git diff --check` PASS. Fresh hosted Rhino smoke not claimed.
- Final-head CI: build `38149155742`, SPDX `38149155581`, both SUCCESS before merge. Files: icon getters/resources/design assets and validation record; separate coverage fix files documented above.
- Remaining blockers: none for this authorised icon merge. Next: owner visual review in installed Rhino/Grasshopper; provision optional SQL fixture when available. No installer/submodule repin included. This is the docs-only Q4 `[skip ci]` closeout after the known merge SHA.
## Current SAM analytical coverage closeout — 2026-10-11

- Owner-approved SAM-BIM/SAM_OpenStudio#25 merged as `68acc6a74aafb8f097e74e9795d91a2f05fda80f`, reviewed head `fb63d33f8ce365f3f48ea45d479786e7c78d0ace`; exact-head build/SPDX PASS. Merge commit; branch preserved.
- Audited 16 current SAM enum members: 7 unapplied Part F/Part O design inputs now emit `SAM-OS-SET-002` warnings with source identity; 9 semantic/commissioning/run-audit fields have explicit NA reasons. Manifest/Markdown stay aligned at 293 entries. Physical mappings, existing tests/APIs/GUIDs/icons unchanged. Files: compliance-report helper/call, additive diagnostic constant, coverage JSON/Markdown, two regression tests and `documentation/Current-SAM-Coverage-Q4.md`.
- Full Release x64 solution build PASS; full functional suite **352 passed / 0 failed / 2 existing optional SQL-fixture skips**; benchmark **41/41** with matching official portable CLI 3.10.0. Focused 22/22; reporting-call removal caught (1 fail/1 pass), exact source restored and regression 2/2 PASS. `git diff --check` PASS. CLI checksum/configuration and skip names recorded in the PR document.
- Remaining: existing icon PR24 requires Q4 incorporation and its own complete full-suite/build/icon-guard/final-head CI validation before authorised merge. Next: finish that validation; preserve approved icons, branches and frozen Q3. This docs-only Q4 `[skip ci]` closeout follows the known fix merge SHA.

## Branch

`sow/2026-Q4` - bootstrapped 2026-10-06 from `master` `5522dd80`. Frozen Q3 record: `sow/2026-Q3` @ `68a428f4` (not modified).

## Last updated

2026-10-11 (coverage fix and icon merge closeouts).

## Current status

Q4 coverage fix25 and icon PR24 are merged with passing validation; see the dated closeouts above. Frozen Q3 remains preserved.

## Q4 priorities

Not yet set by the owner. Record them here at the first Q4 planning pass. Known carry-over work is listed below.

## Known carry-over work

- **SAM Grasshopper icon redesign - PR #22** (`feature/sam-gh-icon-redesign` @ `a99a4338`, open, base `sow/2026-Q3`, not merged). Analysed 2026-10-06: the branch carries only its own 4 icon-only commits (`3a5bf51`, `421f988`, `ff591db`, `a99a433`) on top of Q3 commit `6972b3e7`. Those commits are not reachable from `sow/2026-Q4` (Q4 is built on the promoted `master` line), so a plain retarget would list 88 commits. Replaying exactly those commits onto `sow/2026-Q4` @ `f9b03939` is conflict-free (verified commit-by-commit with `git merge-tree`; identical to the net-diff merge). Planned action: rebase-onto Q4 as a new branch + PR, then close this one; owner-approved controlled task, not yet executed. **Update:** migrated; replacement Q4 PR SAM_OpenStudio#24 (see the icon-redesign migration section); this old PR stays open for now.

## Repository-specific next steps

- Await Q4 planning. Open PRs for Q4 work against `sow/2026-Q4`.
- Follow the continuity convention in `AGENTS.md` for every PR and closeout.

## Decisions / assumptions

- Q4 base is `master` `5522dd80`; the internal files were recovered from `sow/2026-Q3` into this branch only, never onto `master`.
- Q4 history intentionally does not contain the Q3 branch history (the maintained `master` is the promoted Q3 line, which is not a descendant of `sow/2026-Q3`); the frozen `sow/2026-Q3` branch is the permanent record.
- Historical Q2/Q3 content below is kept as evidence; its branch names, SHAs and next steps describe Q3 and are not current instructions.

## Validation

- Bootstrap verified 2026-10-06: `sow/2026-Q4` was created at exactly `5522dd80` and the push was a normal (non-forced) branch creation.

## Issues / blockers

- None at bootstrap.

## Next step

- Owner to set Q4 priorities; then start the first Q4 task from this branch.

## Q4 operational cleanup (2026-10-06)

- Reviewed every active Q2/Q3 reference in this repository on `sow/2026-Q4` (workflow branch filters, dependency-branch resolution, `.gitmodules`/validation, docs). Historical Q2/Q3 mentions (feature documentation records, the frozen Q3 section below) are intentionally unchanged.
- Changed (`f9b0393`): removed the dead `$candidates += 'sow/2026-Q2'` fallback from the dependency-branch resolution in `.github/workflows/build.yml`. No dependency repository has a `sow/2026-Q2` branch, so the entry never matched and resolution already fell through to the default branch; behaviour is unchanged (PR head ref, current sow ref, then the dependency's default branch) and no per-quarter edit is needed.
- Checked, no action: the `github.repository_owner == 'SAM-BIM'` build guard (intentional; its comment names HoareLea only to explain why the guard exists), CODEOWNERS (SAM-BIM owners), and workflow secrets (no HoareLea-named secret). The local `upstream` (HoareLea) remote is preserved.
- Carry-over: **SAM Grasshopper icon redesign - PR #22** (`feature/sam-gh-icon-redesign` @ `a99a4338`, open, base `sow/2026-Q3`, not merged). Analysed 2026-10-06: the branch carries only its own 4 icon-only commits (`3a5bf51`, `421f988`, `ff591db`, `a99a433`) on top of Q3 commit `6972b3e7`. Those commits are not reachable from `sow/2026-Q4` (Q4 is built on the promoted `master` line), so a plain retarget would list 88 commits. Replaying exactly those commits onto `sow/2026-Q4` @ `f9b03939` is conflict-free (verified commit-by-commit with `git merge-tree`; identical to the net-diff merge). Planned action: rebase-onto Q4 as a new branch + PR, then close this one; owner-approved controlled task, not yet executed.
- Full cross-repository record, migration table and owner decisions: `SAM_Deploy:sow/2026-Q4` `PROJECT_PROGRESS.md`.

## Q4 icon-redesign migration (2026-10-06)

- Old PR: SAM-BIM/SAM_OpenStudio#22 (`feature/sam-gh-icon-redesign` @ `a99a4338`, base `sow/2026-Q3`) - **preserved, open, untouched**.
- New branch `feature/sam-gh-icon-redesign-q4` cut from `sow/2026-Q4` @ `cba0b9a4`; new PR **SAM-BIM/SAM_OpenStudio#24** (base `sow/2026-Q4`), feature head `c8b5d86d`. **Not merged.**
- Replayed (old -> new, `cherry-pick -x`; commit set taken from the GitHub PR metadata): `3a5bf51`->`9300aae`, `421f988`->`1d1f967`, `ff591db`->`a212860`, `a99a433`->`6283df5`; replay-only tip `6283df5d`; plus one new docs commit `c8b5d86` pointing the PR record at the new PR. No Q3 history imported.
- Verified at the replay-only tip, before the record commit: result tree identical to the net-diff merge of the old feature onto Q4 (`e46085cfe9`); same aggregate and per-commit `git patch-id`, file set (51 files), numstat and blobs as the old PR; no workflow/`.gitmodules`/`AGENTS.md`/`PROJECT_PROGRESS.md`/solution changes. The final PR head is not tree-identical to the old feature by design (extra documentation-only commit).
- Validation: `check_source.py origin/sow/2026-Q4` OK, `check_assemblies.py` OK, local build 0 errors, relevant tests green (see the PR body); PR CI `build` success, `spdx` success; mergeable: mergeable.
- Next: owner decides whether/when to close the old PR; merge remains the maintainer's call.

---

# Historical record - 2026-Q3 (frozen)

Source: last revision of the file on `sow/2026-Q3`, commit `109441a` (the file was removed from the Q3 tip by `930bccd`; `sow/2026-Q3` tip is `68a428f4`). Preserved verbatim except that heading levels are shifted down one. Everything below describes Q3 and is not a current instruction.

## Project Progress

### Branch
`sow/2026-Q3`

### Last updated
2026-09-22 - app.config cleanup closeout

### Current status
Part of the repo-family .NET Framework `app.config` cleanup: base [SAM#126](https://github.com/SAM-BIM/SAM/pull/126) plus 17 sibling PRs, all merged into `sow/2026-Q3` on 2026-09-22 (SAM first), with their branches deleted.

### Completed
- Closeout (branch `build/netfx-cleanup-closeout`): deleted `Grasshopper/SAM.Analytical.Grasshopper.OpenStudio/app.config`. The project is a net8.0-windows Library; the file held only a `System.Runtime.CompilerServices.Unsafe` binding redirect and was still emitting `build/SAM.Analytical.Grasshopper.OpenStudio.dll.config`. The first round of sibling PRs missed it.

### Decisions / assumptions
- Every project here targets `netstandard2.0` or `net8.0(-windows)` and is an `OutputType Library`. Library `.dll.config` files are never read at runtime (only the host `Rhino.exe`/`Revit.exe` config is), so the net472-era binding redirects, `<supportedRuntime>` and `loadFromRemoteSources` were inert. They only emitted stale `.dll.config` files into `build/` and `%APPDATA%\SAM`.
- No `ConfigurationManager`/`AppSettings` use in the repo; deleted files held binding/runtime config only.

### Files changed
- `Grasshopper/SAM.Analytical.Grasshopper.OpenStudio/app.config` (deleted)

### Validation
- Full `BuildAlls_v4.bat` clean rebuild with all closeout branches checked out - exit 0, 0 errors, no `.dll.config` emitted.

### Issues / blockers
- None known for this cleanup.

### Next step
- None for this cleanup. Continue with the next planned task on `sow/2026-Q3`.
