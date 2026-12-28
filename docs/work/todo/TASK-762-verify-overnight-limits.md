---
id: TASK-762
title: "Verify overnight authority and stop behavior"
type: feature
priority: P1
size: M
risk: high
autonomy: HITL
class: execution
tier: P
authority: J2
origin: decomposer
state: blocked
depends-on: [TASK-755]
sprint: SPRINT-198
---

# TASK-762 — Verify overnight authority and stop behavior

## Why

A run may report success while leaving work incomplete.

## Done when

- [ ] Exercise a promoted plan with delegated work, an owner-reserved item and an independent sibling. Verify the sibling completes, the reserved work parks and the rollup reconciles against member criteria.
- [ ] Check all five terminal states, missing envelope, expired authority and budget exhaustion against existing fixtures or controlled local samples.
- [ ] Negative: An unsigned plan or missing authority must never expand permissions. An interrupted or unattempted item cannot count as delivered.

## Touches

`skills/orchestrator/references/night-run.md` · `skills/orchestrator/references/sprint-bulk-run.md` · `evals/`

## Assumes

- No autonomous launch or external deployment is authorized.

## Tracker

[Delivery plan R198](../../product/roadmap.md#delivery-sequence) · Verify overnight authority and stop behavior
