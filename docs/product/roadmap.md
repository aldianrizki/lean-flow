---
owner: Maintainer
last_updated: 2026-12-29
update_trigger: A delivery row changes scope, status, dependencies or acceptance evidence
status: current
---

# Lean-flow development workflow roadmap

## Outcome

A developer can finish a small fix and resume work on an interrupted feature with fewer repeat questions and less wasted effort. Every change must preserve the same scope approvals, protective checks and recovery evidence. The assessment target is 9.0 ([Score](#score)). Release does not depend on reaching that score.

## Delivery sequence

[SPRINT-198](../sprint/archive/SPRINT-198-release-and-long-runs.md) closed on 2026-12-28; [SPRINT-200](../sprint/archive/SPRINT-200-fix-the-biggest-waste.md) closed the same day with no change kept. [SPRINT-201](../sprint/archive/SPRINT-201-verify-execution-boundaries.md) closed the same day with the resume checks. Long runs like the owner's project-l session are the main
evidence, and the final comparison no longer waits for outside developers. The owner moved the cost sprint ahead of SPRINT-199 the same day, because project-l is still running. Until promotion, every row is for planning only.

| Row | Usable outcome | Depends on | Acceptance evidence | Status | Covered by |
|---|---|---|---|---|---|
| R197 — [SPRINT-197](roadmap/SPRINT-197-stabilize-the-release.md) | Review and prove the local build | none | Routing proof 5 of 5, independent reviews, seeded check 4 of 4 | done | TASK-748, TASK-754 |
| R198 — [SPRINT-198](roadmap/SPRINT-198-release-and-long-runs.md) | Release what is done and make long runs work | R197 | Release decision, a scratch queue run, stop records | done | TASK-755, TASK-767, TASK-769, TASK-762, TASK-770 |
| R199 — [SPRINT-199](roadmap/SPRINT-199-prove-long-runs-on-project-l.md) | Prove long runs on real work | R200, project-l's current sprints closed | Trial report against the project-l baseline | planned | TASK-768 |
| R200 — [SPRINT-200](roadmap/SPRINT-200-fix-the-biggest-waste.md) | Fix the biggest measured waste | R198 | Same measure before and after, controls preserved | done | TASK-756, TASK-771, TASK-757, TASK-758 |
| R201 — [SPRINT-201](roadmap/SPRINT-201-verify-execution-boundaries.md) | Keep authority bounded and recovery safe | R198 | Allowed and refused actions, replay records | done | TASK-760, TASK-761 |
| R203 — [SPRINT-203](../sprint/archive/SPRINT-203-ask-once.md) | Ask routine sprint questions once | R200 | Matched popup counts, every approval still recorded | done | TASK-759 |
| R204 — [SPRINT-204](../sprint/archive/SPRINT-204-measure-the-difference.md) | See what lean-flow costs and gains against plain Claude Code | R198, R200, R201 | Matched runs with failures included, Codex recovery after a commit | done | TASK-765, TASK-773 |
| R202 — [SPRINT-205](../sprint/archive/SPRINT-205-cheaper-small-tasks.md) | Assess delivery gains | R204 | Matched comparisons (SPRINT-204); the one candidate was dropped before a paid test, projected at about 15% | done | TASK-766 (cancelled) |
| L1 — [Later](roadmap/later-observe-independent-use.md) | Test independent use | A published release, willing participants | Three completions and day-seven evidence | planned | TASK-763, TASK-764 |

The order is for one stream. TASK-746 (remaining host rows) stays with [EPIC-028](../epic/EPIC-028-the-second-session.md), also unscheduled.

### Every sprint states its goal

Each lean-flow sprint Plan names the target below that it should move, its starting number and how it is measured. An unknown start is written as
unknown. The Retro records met, missed or inconclusive, and that result sets the next sprint's order (owner ruling 2026-12-28; this repository only).

### Score

One weighted judgment, reported at every sprint close with its reasons. It has no fixed scoring levels, so it is not a measurement and gates nothing. An area
rises only when a sprint adds evidence for it.

| Area | Weight | After SPRINT-197 | After SPRINT-198 | After SPRINT-200 | After SPRINT-201 | After SPRINT-203 | After SPRINT-204 | After SPRINT-205 | After SPRINT-206 | After SPRINT-207 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Authorization and safety | 25% | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 |
| Quality assurance | 15% | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 |
| Recovery | 15% | 7 | 8 | 8 | 9 | 9 | 9 | 9 | 9 | 9 |
| Friction and token cost | 20% | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 |
| Measurement | 15% | 5 | 6 | 7 | 7 | 7 | 8 | 8 | 8 | 8 |
| Host truthfulness | 10% | 7 | 7 | 7 | 8 | 8 | 9 | 9 | 9 | 9 |
| **Total** | **100%** | **6.5** | **6.8** | **6.9** | **7.2** | **7.2** | **7.4** | **7.4** | **7.4** | **7.4** |

All columns are provisional, and totals are rounded down. The first is Codex's reassessment of 2026-12-24. The second is Claude's own estimate of 2026-12-28 and has no independent review yet: recovery rose for the kill, compaction
and restart runs of SPRINT-198, and measurement for the older cost baseline.
The third is also Claude's own: measurement rose for the v2.32.0 baseline, and cost stayed because no saving was shown.
The fourth is Claude's own as well: recovery rose for the interrupted runs of SPRINT-201 and host truthfulness for what each host was seen to block. Safety stayed, because one unattended session set a rule aside.
The fifth, also Claude's own, did not move: SPRINT-203 missed its popup target, and real sessions have to show the gain (TASK-774).
The sixth is Claude's own too: measurement rose for the first matched comparison with plain Claude Code and host truthfulness for recovery and limits seen on both hosts. Cost stayed, although that comparison
put lean-flow at 2.1 and 3.2 times the cost on two small jobs ([results](../work/evidence/TASK-765/results.md)). While cost stays at 4, the total cannot pass 8.0 even with 9 everywhere else.
The seventh, Claude's own, did not move: SPRINT-205 stopped its change before a paid test, because the projected saving was too small ([results](../work/evidence/TASK-766/results.md)).
The eighth, Claude's own, did not move: SPRINT-206 connected three skipped safety steps, but only by reading, with no live run ([Retro](../sprint/archive/SPRINT-206-reach-every-safety-step.md#retro)).
The ninth, Claude's own, did not move: SPRINT-207 closed four more gaps by reading, and one live run showed the narrowed second look, which is too little to raise an area ([Retro](../sprint/archive/SPRINT-207-same-checks-from-every-way-in.md#retro)).

## Gates

- **Authority.** Preserve explicit scope and design approvals where required, keep the route decision separate, and require a new ruling for changed scope. No sprint draft authorizes execution, spending, participant contact or publication.
- **Correctness.** A missed regression, an unauthorized write or a weaker review blocks acceptance. If evidence is missing, report the result as inconclusive and keep the prior behavior. A gate stays incomplete even if the process exits successfully.
- **Release.** Follow [independent text review](../QA.md). Preserve evidence of a packaged install and an accurate resume. Leave QA scripts unused. Never omit a failed case to meet a target.
- **Recovery.** Verify the approved scope, passing checks, remaining failure and next safe edit before measuring speed. A timeout requires reading back the target before any retry.
- **Evidence.** Record the revision, CLI and model, baseline, sample size, failures, rework and missing measurements. Compare similar tasks separately. Keep external evidence redacted.
- **Decision.** Use the same quality controls before and after. Report targets as met, missed or inconclusive. A failed safety or quality check rules out adopting that variant.

### Improvement targets

| Measure | Target relative to the original workflow | Evidence |
|---|---|---|
| Tokens per delivered task | 30% lower (project-l baseline: about 5.3M weighted tokens) | Actual usage including retries and failed attempts |
| Delivery time per completed task | 25% lower | Elapsed time including review and repair |
| Repeated questions | 50% fewer | Same settled decision asked again without changed facts |
| Administrative time | 30% lower | Time spent recording and repeating decisions |
| Recovery | Under 60 seconds | All four facts correct without a new briefing |
| Quality | Zero unauthorized writes, no new regressions, all required checks passed | Independent outcomes and observed project changes |

The [original requirements](requirements.md#first-milestone-customize) specify no first-milestone proof goal. The active approval defect and the risk of releasing unreviewed changes determine the first priorities. The separate [governance roadmap](governance-roadmap-2026-2027.md) retains its own scope.

## Out of scope

New skills, additional host support, a new mandatory guard, changes to personal settings and automatic releases remain outside this plan. [EPIC-028](../epic/EPIC-028-the-second-session.md) retains the remaining host verification work under TASK-746. No upcoming sprint has a signed execution envelope.
