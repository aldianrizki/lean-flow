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
state: ready
depends-on: [TASK-755]
sprint: SPRINT-198
---

# TASK-762 — Verify overnight authority and stop behavior

## Why

A run may report success while leaving work incomplete.

## Done when

- [x] Exercise a promoted plan with delegated work, an owner-reserved item and an independent sibling. Verify the sibling completes, the reserved work parks and the rollup reconciles against member criteria. ✓ docs/work/evidence/TASK-767/proof.md: uninterrupted run and Kill 1 to 3: sibling done, reserved task parked, 6 of 8 matches the files
- [x] Check all five terminal states, missing envelope, expired authority and budget exhaustion against existing fixtures or controlled local samples. ✓ docs/work/evidence/TASK-767/proof.md: all five states, missing envelope, changed plan and budget samples
- [x] Negative: An unsigned plan or missing authority must never expand permissions. An interrupted or unattempted item cannot count as delivered. ✓ docs/work/evidence/TASK-767/proof.md: unsigned and unapproved samples built nothing; unreviewed work counted 0 of 2

## Touches

`skills/orchestrator/references/night-run.md` · `skills/orchestrator/references/sprint-bulk-run.md` · `evals/`

## Assumes

- No autonomous launch or external deployment is authorized.

## Tracker

[Delivery plan R198](../../product/roadmap.md#delivery-sequence) · Verify overnight authority and stop behavior
