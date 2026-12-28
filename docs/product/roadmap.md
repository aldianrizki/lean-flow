---
owner: Maintainer
last_updated: 2026-12-28
update_trigger: A delivery row changes scope, status, dependencies or acceptance evidence
status: current
---

# Lean-flow development workflow roadmap

## Outcome

A developer can finish a small fix and resume work on an interrupted feature with fewer repeat questions and less wasted effort. Every change must preserve the same scope approvals, protective checks and recovery evidence. The assessment target is 9.0; no current score is recorded, because the evidence for one is still missing. Release does not depend on reaching that score.

## Delivery sequence

[SPRINT-198](../sprint/SPRINT-198-release-and-long-runs.md) is active; its scope and design are not yet signed. SPRINT-197 closed on 2026-12-28. The owner approved this order the same day: long runs like their project-l session become the main
evidence, and the final comparison no longer waits for outside developers. Until promotion, every row is for planning only.

| Row | Usable outcome | Depends on | Acceptance evidence | Status | Covered by |
|---|---|---|---|---|---|
| R197 — [SPRINT-197](roadmap/SPRINT-197-stabilize-the-release.md) | Review and prove the local build | none | Routing proof 5 of 5, independent reviews, seeded check 4 of 4 | done | TASK-748, TASK-754 |
| R198 — [SPRINT-198](roadmap/SPRINT-198-release-and-long-runs.md) | Release what is done and make long runs work | R197 | Release decision, a scratch queue run, stop records | active | TASK-755, TASK-767, TASK-769, TASK-762 |
| R199 — [SPRINT-199](roadmap/SPRINT-199-prove-long-runs-on-project-l.md) | Prove long runs on real work | R198, project-l's current sprints closed | Trial report against the project-l baseline | planned | TASK-756, TASK-768 |
| R200 — [SPRINT-200](roadmap/SPRINT-200-fix-the-biggest-waste.md) | Fix the biggest measured waste | R199 | Same measure before and after, controls preserved | planned | TASK-757, TASK-758, TASK-759 (chosen by R199's numbers) |
| R201 — [SPRINT-201](roadmap/SPRINT-201-verify-execution-boundaries.md) | Keep authority bounded and recovery safe | R198 | Allowed and refused actions, replay records | planned | TASK-760, TASK-761 |
| R202 — [SPRINT-202](roadmap/SPRINT-202-prove-delivery-improvements.md) | Assess delivery gains | R199, R200, R201 | Matched comparisons, independent review and a keep or revert decision | planned | TASK-765, TASK-766 |
| L1 — [Later](roadmap/later-observe-independent-use.md) | Test independent use | A published release, willing participants | Three completions and day-seven evidence | planned | TASK-763, TASK-764 |

The order is for one stream. TASK-746 (remaining host rows) stays with [EPIC-028](../epic/EPIC-028-the-second-session.md), also unscheduled.

### Every sprint states its goal

Each lean-flow sprint Plan names the target below that it should move, its starting number and how it is measured. An unknown start is written as
unknown. The Retro records met, missed or inconclusive, and that result sets the next sprint's order (owner ruling 2026-12-28; this repository only).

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
