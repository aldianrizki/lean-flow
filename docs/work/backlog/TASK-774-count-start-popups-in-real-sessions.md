---
id: TASK-774
title: "Count sprint popups in real sessions after the one-round change"
type: feature
priority: P2
size: S
risk: low
autonomy: HITL
class: execution
tier: P
authority: J1
origin: close-retro
state: blocked
depends-on: [TASK-759]
---

# TASK-774 — Count sprint popups in real sessions after the one-round change

## Why

SPRINT-203 missed its popup target in a small test whose old run merged three approvals into one answer. In real sessions a sprint start took a median of 3 popups. Only real use can show whether that falls.

## Done when

- [ ] Five sprint starts and closes on the released text, from local logs, are counted with the same keywords as `docs/work/evidence/TASK-759/question-counts.md` and compared with the median of 3 at start and 1 at close.
- [ ] For each, the checklist, G1 and G2 have separate recorded answers, or the merged one is named.
- [ ] Negative: fewer than five starts is reported as inconclusive. No session text or project name enters this repository.

## Touches

`docs/work/evidence/TASK-774/`

## Assumes

- **blocked-by:** the change is released, installed on this computer and used for five sprint starts.

## Tracker

SPRINT-203 Retro
