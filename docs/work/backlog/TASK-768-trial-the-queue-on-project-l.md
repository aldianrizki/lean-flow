---
id: TASK-768
title: "Trial the signed queue on project-l's next sprints"
type: feature
priority: P1
size: M
risk: med
autonomy: HITL
class: decision
tier: P
authority: J2
origin: decomposer
state: blocked
depends-on: [TASK-756, TASK-767, TASK-769]
---

# TASK-768 — Trial the signed queue on project-l's next sprints

## Why

The scratch proof cannot show whether the queue holds quality and token use on real work. Project-l's past run is the baseline: about 5.3M weighted tokens per task,
73% of it in sub-agents (roadmap SPRINT-199 § Baseline). Its rework after done is unknown.

## Done when

- [ ] The owner picks and signs 2-3 real project-l sprints. Current project-l work is finished first and is never interrupted or changed for the trial.
- [ ] The trial tests one thing: the signed queue with the existing worker rules (cheaper model for routine building, small jobs, at most 5 at once). Project-l's compaction setting stays as it was.
- [ ] Using TASK-756's definitions, the report gives weighted tokens per finished task by main session and worker model, cost at the start, middle and end of the run, failed and parked work included, owner answers, and model and effort settings.
- [ ] Quality is counted the same way on both sides over an equal period after done: defects fixed later and review findings. If the baseline cannot be rebuilt from project-l's records, quality is reported as unknown.
- [ ] It ends in keep, change or drop for the queue. Past and new work differ, so it states a direction, not proof, and thin data is inconclusive.
- [ ] Negative: no client data, code or secrets leave project-l; lower tokens with more rework or a missed review is not a success; no production deploy or push happens without the owner.

## Touches

evidence folder for TASK-768 (numbers only)

## Assumes

- project-l's own release and deploy rules stay in force. The owner approves spend when signing.
- **blocked-by:** project-l closes its SPRINT-037 and SPRINT-038, and the needed text is available there.

## Tracker

[Delivery plan R199](../../product/roadmap.md#delivery-sequence) · intake reviewed by Fable and Codex (R1), Codex (R2 CLEAR) · approved by the owner 2026-12-28
