---
sprint: 199
slug: prove-long-runs-on-project-l
owner: Maintainer
last_updated: 2026-12-28
status: planned
update_trigger: Scope, dependencies or evidence change before promotion
---

# SPRINT-199 — Prove long runs on project-l

> The owner can see, on real work, whether the signed queue keeps quality and holds token use steady.

[Roadmap R199](../roadmap.md#delivery-sequence) · Proposed sequence only. The owner reviews scope, file ownership and governance before promotion.

## Goal and measure

| Target | Start | How it is measured |
|---|---|---|
| Tokens per delivered task 30% lower | About 5.3M weighted tokens (565M over 106 tasks, Claude only, run unfinished on 2026-12-28) | The same usage script on the trial run, with failed and parked work included |

At close the Retro records met, missed or inconclusive, and that result sets the next sprint's order.

## Baseline from project-l, 2026-12-28

Self-reported by that session from its own transcript. Weights: cache read 0.1, cache write 1.25, input 1, output 5.

| Part | Weighted tokens | Share | Average context |
|---|---:|---:|---:|
| Main session | 153.0M | 27% | 248k |
| Opus sub-agents | 277.9M | 49% | 216k |
| Sonnet sub-agents | 134.1M | 24% | 185k |

6.0 days, 279 sub-agents, 60 compactions, 9 sprints closed. Rework after done is unknown. The largest share is Opus workers, so worker
model and job size are the first things to test.

## Scope

**In** — Cost measurement from existing traces and one trial on project-l's next sprints.

**Out** — Interrupting project-l's current work, production deploys, and client data leaving that project.

## Members

- [TASK-756 — Measure cost and quality for a fix and a resumed change](../../../docs/work/backlog/TASK-756-measure-real-session-cost.md)
- [TASK-768 — Trial the signed queue on project-l's next sprints](../../../docs/work/backlog/TASK-768-trial-the-queue-on-project-l.md)

## Plan

### T1 — Measure cost and quality for a fix and a resumed change `[size: M · risk: med · class: execution · HITL · J2]`
Layers: `examples/second-session/` · `docs/work/evidence/TASK-756/`
Depends-on: TASK-755
Cites: TASK-756

A smaller instruction file may shift cost into later reads or repairs.

**Acceptance:** A reviewer can distinguish initial reads, reused context, rework and cost per delivered outcome on both cases.

### T2 — Trial the signed queue on project-l's next sprints
Depends-on: T1, TASK-767, TASK-769
Cites: TASK-768

**Acceptance:** The report ends in keep, change or drop, with quality and cost per task compared to the baseline.

## Owner-action checklist

- [ ] Start only after project-l closes its SPRINT-037 and SPRINT-038. Pick and sign the trial sprints there.

## Decisions (pre-locked)

- **D1** — Past and new work differ, so the trial shows a direction, not proof. Thin data is reported as inconclusive.

## Execution Log

The sprint log starts at promotion. This planning document records no execution or sign-off.
