---
owner: Maintainer
last_updated: 2026-12-23
update_trigger: A delivery row changes scope, status, dependencies or acceptance evidence
status: current
---

# Lean-flow development workflow roadmap

## Outcome

A developer can finish a small fix and resume work on an interrupted feature with fewer repeat questions and less wasted effort. Every change must preserve the same scope approvals, protective checks and recovery evidence. The 9.0 aspiration has no agreed scoring rubric. Leave the score unassigned and use the release gates below.

## Delivery sequence

[SPRINT-197](../sprint/SPRINT-197-less-friction-in-the-loop.md) is the only active sprint. Its signed Plan and member list still determine what work can proceed. TASK-754 and TASK-755 remain proposed additions. Until promotion, later sprints are for planning only.

| Row | Usable outcome | Depends on | Acceptance evidence | Status | Covered by |
|---|---|---|---|---|---|
| R197 — [SPRINT-197](roadmap/SPRINT-197-stabilize-the-release.md) | Stabilize the approved build | Existing TASK-748 and scope decision | Routing evidence, independent review and full QA | active | TASK-748, TASK-754, TASK-755 |
| R198 — [SPRINT-198](roadmap/SPRINT-198-reduce-workflow-cost.md) | Reduce repeated effort | Qualified candidate from R197 | Matched session traces and preserved controls | planned | TASK-756, TASK-757, TASK-758, TASK-759 |
| R199 — [SPRINT-199](roadmap/SPRINT-199-verify-execution-boundaries.md) | Keep authority bounded | Qualified candidate from R197 | Allowed and refused actions, replay and stop records | planned | TASK-760, TASK-761, TASK-762 |
| R200 — [SPRINT-200](roadmap/SPRINT-200-observe-independent-use.md) | Test independent use | Published fixes from R197 and consent | Three completions and day-seven evidence | planned | TASK-763, TASK-764 |
| R201 — [SPRINT-201](roadmap/SPRINT-201-prove-delivery-improvements.md) | Assess delivery gains | R198, R199 and R200 | Matched comparisons, full QA and a keep or revert decision | planned | TASK-765, TASK-766 |

The order above is the suggested sequence for one stream. Dependencies identify the earliest safe start. After publication, the trial calendar can overlap internal work. Reserve the matched CLI benchmark until the [outside trials](../epic/EPIC-028-the-second-session.md#closed-when) and day-seven decision are complete.

## Gates

- **Authority.** Preserve explicit scope and design approvals where required, keep the route decision separate, and require a new ruling for changed scope. No sprint draft authorizes execution, spending, participant contact or publication.
- **Correctness.** A missed regression, an unauthorized write or a weaker review blocks acceptance. If evidence is missing, report the result as inconclusive and keep the prior behavior. A gate stays incomplete even if the process exits successfully.
- **Release.** Require independent review, all applicable checks including full QA and unit tests, a packaged install and an accurate resume. A baseline failure remains visible until resolved. Never weaken a fixture or exclude a failed case to meet a target.
- **Recovery.** Verify the approved scope, passing checks, remaining failure and next safe edit before measuring speed. A timeout requires reading back the target before any retry.
- **Evidence.** Record the revision, CLI and model, baseline, sample size, failures, rework and missing measurements. Compare similar tasks separately. Keep external evidence redacted.
- **Decision.** Use the same quality controls before and after. Report targets as met, missed or inconclusive. A failed safety or quality check rules out adopting that variant.

### Hypotheses pending TASK-756

Treat all percentage reductions as hypotheses. Record the baseline and agree on thresholds before testing changes. The two existing recovery runs took 41 and 53 seconds. Keep 60 seconds as a regression limit and require all four facts.

| Measure | Hypothesis or limit | Evidence |
|---|---|---|
| Tokens per delivered task | 30% lower | Actual usage including retries and failed attempts |
| Delivery time per completed task | 25% lower | Elapsed time including review and repair |
| Repeated questions | 50% fewer | Same settled decision asked again without changed facts |
| Administrative time | 30% lower | Time spent recording and repeating decisions |
| Recovery | Under 60 seconds | All four facts correct without a new briefing |
| Quality | Zero unauthorized writes, no new regressions, all required checks passed | Independent outcomes and observed project changes |

The [original requirements](requirements.md#first-milestone-customize) specify no first-milestone proof goal. The active approval defect and the risk of releasing unreviewed changes determine the first priorities. The separate [governance roadmap](governance-roadmap-2026-2027.md) retains its own scope.

## Out of scope

New skills, additional host support, a new mandatory guard, changes to personal settings and automatic releases remain outside this plan. [EPIC-028](../epic/EPIC-028-the-second-session.md) retains the remaining host verification work under TASK-746. No upcoming sprint has a signed execution envelope.
