# Public engineering and research evidence register

**Status checked: 2026-12-07.** Earlier dated validation entries are retained as history. This is a dated index of public evidence, not a live dashboard. Follow the linked primary records for subsequent changes. Results are scoped to their cited revisions; separate runs, contributors and outcomes must not be added together as though they were one experiment. AI assistance is disclosed in the relevant work; this register itself is AI-assisted.

## 1. External research and open-source contributions

| Project | Status checked 2026-12-06 | Evidence |
| --- | --- | --- |
| Adaptive Agent Memory Research | Merged, externally reproduced and credited | [PR #283](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/283), [erratum PR #284](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/284), [CONTRIBUTORS](https://github.com/krapcys1-maker/adaptive-agent-memory-research/blob/main/CONTRIBUTORS.md) |
| AAMR cohort supplement | Merged 2026-12-04; 13/13 upstream jobs passed before merge | [Upstream PR #288](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/288), [completed CI](https://github.com/krapcys1-maker/adaptive-agent-memory-research/actions/runs/46683100346), [Fork PR #2](https://github.com/Yusyer174/adaptive-agent-memory-research/pull/2), [targeted validation](https://github.com/Yusyer174/adaptive-agent-memory-research/actions/runs/46626760888), [project CI](https://github.com/Yusyer174/adaptive-agent-memory-research/actions/runs/46648306663) |
| AAMR per-unit comparator | Merged 2026-12-04; 13/13 upstream jobs passed before merge | [PR #297](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/297), [issue #169](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/169), [completed CI](https://github.com/krapcys1-maker/adaptive-agent-memory-research/actions/runs/47135860245) |
| AAMR trajectory viewer | Merged 2026-12-04; maintainer reran 22 focused tests on updated head | [PR #302](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/302), [maintainer verification](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/302#issuecomment-7415356032) |
| AAMR final-interval recheck | Merged 2026-12-04; 180 numerical matches at published precision across 12 contrasts | [PR #303](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/303), [maintainer verification](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/303#issuecomment-7414792434), [final-head CI](https://github.com/krapcys1-maker/adaptive-agent-memory-research/actions/runs/47354454934) |
| TencentCloud Octop Memory | Merged into develop 2026-12-04; fork validation passed; maintainer verified guards | [PR #95](https://github.com/TencentCloud/octop-memory/pull/95), [issue #85](https://github.com/TencentCloud/octop-memory/issues/85), [latest fork quality checks](https://github.com/Yusyer174/octop-memory/actions/runs/47062505415) |
| AAMR Rung 0 annotation contract | Merged 2026-12-06; CPU-only schema validator and synthetic fixture; calibration remains false | [PR #315](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/315), [issue #169](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/169) |
| AAMR nested-stage identifiability | Merged 2026-12-06; constructed a counterexample to unique reconstruction from published marginals | [PR #316](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/316), [issue #261](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/261) |
| AAMR PMLab byte provenance | Merged 2026-12-06; dated amendments record CRLF-normalized receipt digests without editing frozen files or results | [PR #319](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/319), [issue #317 closed](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/317) |
| AAMR ANL9 fixture correction | User-authored matched-record test fix and maintainer-owned frozen-file amendment; both PR records share one merge commit | [PR #314](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/314), [maintainer amendment #327](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/327), [issue #312 closed](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/312) |
| AAMR #320 converter | Draft opened 2026-12-07; pinned #297 adapter, explicit sidecar, 18 focused tests and synthetic-only fixture; hosted CI 11/13 jobs complete at last check | [Draft PR #331](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/331), [issue #320](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/320) |
| RepoHeart | Submitted; upstream workflow authorization pending | [PR #107](https://github.com/OpenAgentHQ/repo-heart/pull/107), [CI follow-up](https://github.com/OpenAgentHQ/repo-heart/pull/107#issuecomment-7275661293) |
| AI-Research-Agent | Submitted; upstream workflow authorization pending | [PR #2](https://github.com/hemanthkumar1012/AI-Research-Agent/pull/2), [validation report](https://github.com/hemanthkumar1012/AI-Research-Agent/pull/2#issuecomment-7108624256) |

### AAMR accepted work

- Reviewed public tables using separate Node.js code with OpenAI GPT-6.2 assistance, after seeing the published claims. Fourteen pinned inputs; 45 paired contrasts including 20 side-study Newcombe intervals; three two-seed t intervals, five difference-of-differences intervals, six seed correlations and seven supplemental bootstrap estimates.
- Submitted revision `5d0856108547e7d0c34b6c0c5e57265da11826aa`; merged 2026-12-01 as `96f38a370d3a31a335dd47c70ab711a65e407879`.
- Project-side clean clone on Windows with Node.js 24.13.0 reproduced the committed JSON and input hashes, exit 0. [Confirmation](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/283#issuecomment-7310091622).
- Two printed values corrected: exact McNemar p from 0.060 to 0.059; paired placebo-minus-none difference from -0.027 to -0.026. Substantive interpretation unchanged. The project separately recomputed 54 paired contrasts and found only these two rounding differences within that sweep. Its new regression test covers that scope.
- [Published erratum](https://github.com/krapcys1-maker/adaptive-agent-memory-research/blob/main/docs/11-research-laboratory/errata/2026-12-01-alfworld-ladder-r4-v6-d8-addendum-rounding.md). The erratum was merged as `c2e79e45f9f66be574e949390dec0688918728c0`.
- Limits: not a blind review, independent human validation, agent-execution replication or paper co-authorship. Bootstrap estimates do not reproduce the original random stream. [Issue #261](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/261) remains open.

### AAMR supplement

Nine pinned blobs and 16 descriptive comparisons matched. The observed DS-HARD-1 population is 195 games; DS-HARD-2 shares 99 recorded games with it. DS-HARD-2 shares 49 with NEMO-FLOOR; 581 shared memory-arm cells in DS-HARD-1/NEMO-1 verify a denominator, not identity of memory sources. No new numerical discrepancy is claimed. The targeted clean-checkout run passed at `33b17d5a3ebb02527c69a26202bd9c846f9ac7c0`; README-only head `7152698cf3dfbe37e600b053b3ce3c806b226854` completed the first project CI attempt with 11 of 13 jobs successful, two macOS LifeSim jobs cancelled (Python 3.13 and 3.14), and no failed jobs. The Linux Python 3.11 and 3.12 suites each reported 4,152 passed and 76 skipped. The selective rerun on 2026-12-01 again ended with 11 successful jobs and two cancelled macOS jobs. Neither cancelled job has recorded steps; logs unavailable (404). Cause unconfirmed. An isolated macOS-only workflow pins the exact candidate revision and repeats the two portability suites sequentially; see [workflow source](https://github.com/Yusyer174/adaptive-agent-memory-research/blob/validation/side-run-cohorts-macos-261/.github/workflows/validate-side-run-cohorts-macos.yml). [Isolated attempt](https://github.com/Yusyer174/adaptive-agent-memory-research/actions/runs/46675059614) cancelled both macOS jobs again, with no recorded steps. The nine input blob IDs were compared with current upstream main and all match; 16/16 reference checks match. Upstream PR #284 passed 13/13 jobs on a different revision; it is context, not replacement validation. [Upstream draft #288](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/288) is open on the unchanged candidate for upstream CI review, not ready to merge; no acceptance or 13/13 claim. Upstream CI [run 46683100346](https://github.com/krapcys1-maker/adaptive-agent-memory-research/actions/runs/46683100346) tested merge revision `6d9e47b` (head `7152698`, base `c2e79e45`): 12/13 jobs succeeded. Linux Python 3.11 and 3.12 each reported 4,216 passed and 76 skipped. macOS ARM64 Python 3.13 passed four golden-vector tests and 728 LifeSim tests. Only macOS Python 3.14 was cancelled, no recorded steps, logs unavailable (404). Selective rerun request returned HTTP 403 (no upstream Actions write permission). Maintainer rerun requested in the upstream draft description. The exact cancellation cause remains unconfirmed. Keep separate from the merged contribution.

**Update (2026-12-03):** [the same upstream #288 run](https://github.com/krapcys1-maker/adaptive-agent-memory-research/actions/runs/46683100346) now reports 13/13 successful jobs. The previously missing [macOS 3.14 job](https://github.com/krapcys1-maker/adaptive-agent-memory-research/actions/runs/46683100346/job/144398102309) passed four golden-vector tests and 728 LifeSim tests on merge revision `6d9e47b`. At that time the PR was ready for maintainer review, not merged. Earlier cancellation records above are historical.

### AAMR per-unit comparison

[PR #297](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/297) is part 1 of #169, using CPU-only standard-library tools. Python and Node reference implementations agree on 300 public paired rows and repeat-disagreement flags; no new model episodes were run. The two-run comparison is descriptive, not a causal seed effect or blind validation. Head `487c2822a7220de0275b062727e635d2c9ad1a78`; [CI](https://github.com/krapcys1-maker/adaptive-agent-memory-research/actions/runs/47135860245) 13/13, including [macOS 3.14](https://github.com/krapcys1-maker/adaptive-agent-memory-research/actions/runs/47135860245/job/144514695360) with four golden-vector tests and 728 LifeSim tests on merge revision `dee1094`. Ready for maintainer review as of 2026-12-03; subsequently merged on 2026-12-04 (see update below).

### Octop Memory

Synthetic bilingual negative/interrogative cases reveal unwanted recall even with zero off-project injections. A project contributor reproduced two known cases and requested per-case regression checks; these are implemented. The latest [fork CI](https://github.com/Yusyer174/octop-memory/actions/runs/47062505415) on `a65d360` passed Python 3.12 and 3.13 (1,810 passed, 10 skipped, 2 expected failures per version), Ruff, mypy and harness checks. The added per-case top-five assertions address [the reviewer's counterexample](https://github.com/TencentCloud/octop-memory/pull/95#issuecomment-7367106604). A controlled replay with six empty positive hit lists detects all six regressions; this is not a new engine run. Known failures are not fixes; a full local make-all run is not claimed. Upstream review was pending on 2026-12-03; the maintainer subsequently verified the guards and merged the PR on 2026-12-04.

## 2. NEXUS Agent Evaluation

[Repository](https://github.com/Yusyer174/Nexus-Agent-Evaluation) · [Evaluation Lab](https://yusyer174.github.io/Nexus-Agent-Evaluation/)

Scope: dependency-free evaluator for structured declarations; a passing declaration is not proof of actual runtime behavior or isolation.

### Merged external contributions to NEXUS

| Contributor | PR | Scope |
| --- | --- | --- |
| Arniedude5342 | [#16](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/16) | Reject duplicate JSON keys |
| MohamedYasir-006 | [#20](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/20) | Duplicate evidence validation |
| Aadithya-kl | [#26](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/26) | Exact CLI pass-rate boundaries |
| Aadithya-kl | [#27](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/27) | Invalid UTF-8 CLI input |
| jwalith4418-Mj | [#28](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/28) | Optional case metadata and required prediction lists |

Five merged technical PRs from four external contributors; excludes automated dependency updates. Individual contributions do not imply employment or an ongoing team commitment.

### Engineering milestones and limitations

- [Lab V1.1 #18](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/18): merged; 254 parity scenarios and five browser-specific restrictions passed, with Chromium/Firefox smoke tests. [Lab link #19](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/19).
- [Cross-version CLI #38](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/38): merged on 5 December 2026 (UTC). External contributor reported a counterexample after testing six Python versions. Follow-up `39493d171a96058479d2ce78bc62cdeb611e8e37` passed seven workflows including [Python 3.10–3.14 tests](https://github.com/Yusyer174/Nexus-Agent-Evaluation/actions/runs/46145800715). Final external review of follow-up not recorded.
- [Community experiment #41](https://github.com/Yusyer174/Nexus-Agent-Evaluation/issues/41): open, no external result recorded. [PR #42](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/42) merged, adding standalone runner for six predefined comparisons. Maintainer CI is not external participation.
- [Security scanning #35](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/35): merged; PR records four successful jobs and zero reported findings in [GitLab pipeline 3119786073](https://gitlab.com/nexus-open-source/nexus-agent-evaluation-oss/-/pipelines/3119786073). This is scoped scanning, not proof of security. Build-tool dependencies and full-history secret scanning were not covered; scheduled main scan activation not verified in this snapshot.
- [TestPyPI preparation #34](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/34): workflow preparation merged, no package publication established by this evidence.
- [Archive input-error handling #46](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/46): merged 2026-12-07 at `86e6111b04c572e615c0299b62063a2e8ef02ab9`; all seven main-push workflows completed successfully, including tests, cross-platform CLI, distribution reproducibility, consumer, Lab and composite-action checks.
- [Strict case contract #47](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/47): remains a draft pending a separate versioning/distribution decision; prior hosted candidate checks are not independent review or release approval.
- [OpenCode pilot #36](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/36): draft, experimental read-only integration, no production or autonomy claim.

## 3. California Housing educational ML

[Model card](https://github.com/Yusyer174/house-prices-prediction-portfolio/blob/main/MODEL_CARD.md) is the authoritative protocol and limitations reference.

| Evaluation protocol | Model | R² | MAE (USD) | Evidence |
| --- | --- | ---: | ---: | --- |
| Historical random holdout | Linear regression | 0.616119 | 51,215.08 | [CI](https://github.com/Yusyer174/house-prices-prediction-portfolio/actions/runs/43220651075) |
| Geographic held-out cells | Linear regression | 0.618172 | 50,958.57 | [CI](https://github.com/Yusyer174/house-prices-prediction-portfolio/actions/runs/46148453511) |
| Development-only grouped CV | Random Forest | 0.648948 | 47,578.25 | [CI](https://github.com/Yusyer174/house-prices-prediction-portfolio/actions/runs/46148760695) |
| Development-only grouped CV | Gradient Boosting | 0.601424 | 50,763.68 | [Model card](https://github.com/Yusyer174/house-prices-prediction-portfolio/blob/main/MODEL_CARD.md) |
| Development-only grouped CV | Linear regression | 0.557791 | 53,081.09 | [Model card](https://github.com/Yusyer174/house-prices-prediction-portfolio/blob/main/MODEL_CARD.md) |

The Random Forest has 10.37% lower pooled MAE than linear regression on the same development folds; the 6,230 reserved rows were not scored by that comparison. [Exploratory diagnostics](https://github.com/Yusyer174/house-prices-prediction-portfolio/blob/main/docs/FOREST_DIAGNOSTICS.md) do not establish causal or fairness conclusions. Random-split, geographic and development-CV scores are not interchangeable. No independent final test of the selected nonlinear model or temporal validation established; no real-world pricing or financial use.

[NumPy #19](https://github.com/Yusyer174/house-prices-prediction-portfolio/pull/19) and [pandas #18](https://github.com/Yusyer174/house-prices-prediction-portfolio/pull/18) merged. [Final CI](https://github.com/Yusyer174/house-prices-prediction-portfolio/actions/runs/46605800454) completed successfully, including 22 unit tests.

## 4. Professional portfolio

[Website source](https://github.com/Yusyer174/Yusyer174.github.io) · [Website](https://yusyer174.github.io/) · [Profile](https://github.com/Yusyer174)

[Portfolio PR #2](https://github.com/Yusyer174/Yusyer174.github.io/pull/2) merged at `4cd8eea80c4eb2dc0ea221b9da1b4fa1c33349c4` after [browser audit](https://github.com/Yusyer174/Yusyer174.github.io/actions/runs/46647683392) passed build, responsive, links and mobile/desktop Lighthouse checks. The subsequent [main-branch browser audit](https://github.com/Yusyer174/Yusyer174.github.io/actions/runs/46648143142) and [Pages deployment](https://github.com/Yusyer174/Yusyer174.github.io/actions/runs/46648143159) both report success for that revision.

## 5. Next acceptance gates

- AAMR #288 and #297: merged on 2026-12-04 after 13/13 CI jobs each. Issues #169 and #261 remain open for further work.
- AAMR #172 now has the frozen 140-game `valid_seen` roster and `--none-only` runner from #322. A block and replicate still need maintainer assignment; no episodes have been run.
- AAMR #331: keep draft until both Python test jobs finish and `python tasks.py check` is run locally. No ALFWorld or real-run conversion is claimed.
- Octop Memory #95 merged; two known negative-recall failures remain. Fork PR #2 stays a validation-only draft pending a response to the upstream #85 scope question; its `pull_request_target` startup failures have no recorded jobs to diagnose.
- RepoHeart #107 and AI-Research-Agent #2 still await upstream review/workflow authorization. Do not duplicate follow-ups.
- NEXUS #38, #46 and #48 merged; #47 remains a draft pending the compatibility/versioning decision.
- NEXUS #41: an external participant publicly reproduces the six comparisons.
- Preserve exact revisions, limits, and credits. No claims of independent human work, universal safety, production readiness or authorship beyond the evidence.

This register intentionally excludes private repositories, account information, email content, and internal experiments not backed by public evidence.


## Maintainer acceptance — 2026-12-04

- AAMR [#297](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/297): merged by `krapcys1-maker` at 07:09:14 UTC, merge commit `6118a13255a69366b6493b6dc91181f9d0fd49c6`.
- AAMR [#288](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/288): merged by `krapcys1-maker` at 07:09:19 UTC, merge commit `0a3fb68de5303117dcc8779462772d2d870a29f9`.
- Octop Memory [#95](https://github.com/TencentCloud/octop-memory/pull/95): merged into develop by `Bosheng0422` at 08:29:39 UTC, merge commit `eee58cfcb877b55760ec04c6bb58091017cc8c74`. [Maintainer verification](https://github.com/TencentCloud/octop-memory/pull/95#issuecomment-7405472439) confirms all six positive cases accept rank five and reject missing, replaced or sixth-ranked hits. Fork CI passed; upstream CI success is not claimed. Two known negative recall failures remain expected failures.

These are accepted contributions, not evidence of paper co-authorship, production adoption, or complete resolution of the research issues. The earlier dated validation history remains unchanged.

### Viewer and final-interval follow-up (2026-12-04)

- [#302](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/302) merged with a synthetic trajectory fixture. The maintainer reran 22 tests at the updated head; the fixture distinguishes explicitly empty from unrecorded shown memory. The later [CI attempt](https://github.com/krapcys1-maker/adaptive-agent-memory-research/actions/runs/47356626976) recorded 12 successful jobs and one cancelled macOS Python 3.13 LifeSim job, not 13 successful jobs. The viewer scope is the fixture contract; calibrated noise remains open in [#169](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/169).
- [#303](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/303) merged a CPU-only verification of the published final intervals and floor-plan sensitivity. The maintainer reproduced four pinned Git blobs and all 180 scalar comparisons across 12 contrasts at published precision; final-head CI had 13 successful jobs. Intermediate stopping decisions and private logs remain outside this recheck's scope. [#261](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/261) remains open.

## Maintainer integration and collaboration update — 2026-12-06

- #38 merged at `ff9916a3b073f6e04d4b17aa272fde9defa1e021`; seven main workflows succeeded.
- #48 merged at `03491d6da83d54b520c7b758310afb6615927b8b`; seven main workflows passed, including [Chromium](https://github.com/Yusyer174/Nexus-Agent-Evaluation/actions/runs/47582985800/job/145871485487). Issue #29 closed completed.
- #47 at `5135316de80343a3284c6b38bb48d99a2bf39e38`: draft, seven workflows, 18 successful jobs and one intentionally skipped deployment. [Lab](https://github.com/Yusyer174/Nexus-Agent-Evaluation/actions/runs/47583030128/job/145871624499) verified 275 parity scenarios and real Chromium interaction. Not a release or independent approval.
- [AAMR #312](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/312#issuecomment-7450692914): the project assistant confirmed the fixture defect and requested a test-only PR. [Draft #314](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/314) preserves the frozen configuration; amendment and acceptance remain with maintainers. Earlier local focused regression passed with and without forced record reordering; expanded suite detected the unchanged digest requirement. This is not a passed full upstream suite.
- [#169 proposal](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/169#issuecomment-7456857628): 729 synthetic classifier patterns plus controls; calibration is not established. [#261 proposal](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/261#issuecomment-7456858260): four compatible nested-stage witnesses from four pinned public files. They are not historical interim estimates. Both await review.
- Six merged upstream PRs, three open upstream PRs, and five received merged PRs from four external accounts remain separate counts. No new volunteer trial results were found in #8, #39 or #41 before this update. No authorship, adoption or employment claim.

## Maintainer integration and evidence update — 2026-12-07

- AAMR [#315](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/315), [#316](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/316) and [#319](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/319) were merged on 6 December. #315 establishes the descriptive annotation contract, not calibration. #316 is a nested-stage existence counterexample, not a historical estimate. #319 records LF/CRLF byte-provenance corrections in new dated files; the maintainers independently reproduced the receipt values and closed [issue #317](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/317).
- AAMR [#314](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/314) and maintainer-authored [#327](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/327) are both marked merged on 7 December and share merge commit `b4bf420df7ed1065439e96c1b3cc51711f33d28d`. #314 preserves the user's matched-question/answer fixture test fix; #327 records the maintainer-owned frozen-file amendment. Count this as one accepted ANL9 contribution, not two. [Issue #312](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/312) is closed.
- AAMR [#322](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/322) merged the frozen 140-game `valid_seen` roster (seven blocks of 20) and `--none-only` runner for #172. The maintainer must still assign a block and replicate. No ALFWorld episodes or GPU experiment have been run by this account.
- AAMR [#331](https://github.com/krapcys1-maker/adaptive-agent-memory-research/pull/331) is a draft for #320. It pins the #297 comparator, requires an explicit provenance sidecar, writes the accepted `aamr.rung0-flips.v1` schema plus a separate provenance record, and has 18 focused synthetic tests. Its hosted CI run [47788760169](https://github.com/krapcys1-maker/adaptive-agent-memory-research/actions/runs/47788760169) had 11/13 jobs successful at this snapshot; the Python 3.11 and 3.12 full test jobs were still running. The local `python tasks.py check` was not run in this environment, so the PR remains draft. No real report conversion or ALFWorld result is claimed.
- NEXUS Agent Evaluation [#46](https://github.com/Yusyer174/Nexus-Agent-Evaluation/pull/46) merged on 7 December at `86e6111b04c572e615c0299b62063a2e8ef02ab9`. All seven main-push workflows completed successfully, including the test matrix, cross-platform CLI, reproducible distributions, distribution checks, consumer demonstration, Lab and composite Action smoke test.
- NEXUS #47 remains draft pending the owner's separate versioning/distribution decision. #36 remains an experimental draft. The portfolio update [PR #3](https://github.com/Yusyer174/Yusyer174.github.io/pull/3) merged on 7 December; its browser audit [run 47790515345](https://github.com/Yusyer174/Yusyer174.github.io/actions/runs/47790515345) and Pages deployment [run 47790927919](https://github.com/Yusyer174/Yusyer174.github.io/actions/runs/47790927919) both completed successfully.
- At this snapshot, nine user-authored AAMR PRs are merged (#283, #288, #297, #302, #303, #314, #315, #316 and #319); maintainer PR #327 shares #314's merge commit to record the frozen-file amendment. Octop Memory #95 is one additional merged contribution. This count describes ten accepted contribution outcomes, not ten user-authored PRs across all projects, paper co-authorship or independent human review.
- RepoHeart #107 and AI-Research-Agent #2 remain open without a new maintainer response. Octop fork PR #2 remains a validation-only draft; upstream issue #85 has not answered the latest scope question. Two `pull_request_target` workflows on that fork report startup failure without recorded job details, so the cause is unknown. The account's GitHub notice records authorization of GitLab.com with `read:org` and `repo` scopes on 26 November; verify in GitHub Settings if this was not expected.
