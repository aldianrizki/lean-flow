---
sprint: 201
slug: prove-delivery-improvements
owner: Maintainer
last_updated: 2026-12-23
status: planned
update_trigger: Scope, dependencies or evidence change before promotion
---

# SPRINT-201 — Prove delivery improvements

> The owner can compare delivery costs and evidence of correctness to decide whether to keep an optimization.

[Roadmap R201](../roadmap.md#delivery-sequence) · Proposed sequence only. The owner reviews scope, file ownership and governance before promotion.

## Scope

**In** — Matched small fixes, resumed features, one measured improvement and a release decision.

**Out** — Adding a permanent benchmark service, expanding host support or assigning a score from file sizes.

## Members

Proposed backlog items, with acceptance checklists in the linked task files.

- [TASK-765 — Compare matched delivery with and without lean-flow](../../../docs/work/backlog/TASK-765-benchmark-matched-delivery.md)
- [TASK-766 — Validate one measured improvement and decide release readiness](../../../docs/work/backlog/TASK-766-validate-quality-and-savings.md)

## Plan

### T1 — Compare matched delivery with and without lean-flow `[size: M · risk: med · class: execution · HITL · J2]`
Layers: `examples/second-session/` · `docs/work/evidence/TASK-765/`
Depends-on: TASK-757, TASK-758, TASK-759, TASK-761, TASK-762, TASK-763, TASK-764
Cites: TASK-765

A direct CLI comparison becomes interpretable once real onboarding friction is known.

**Acceptance:** A reviewer can compare both task shapes under matched conditions and identify unsupported claims.

### T2 — Validate one measured improvement and decide release readiness `[size: M · risk: high · class: decision · HITL · J2]`
Layers: `docs/product/roadmap.md` · `docs/work/evidence/TASK-766/`
Depends-on: T1
Cites: TASK-766

A target score cannot justify removing checks or concealing slower or failed work.

**Acceptance:** The final recommendation separates observed gains, unresolved risks and regressions for each task shape.

## Owner-action checklist

- [ ] Approve the comparison inputs, evaluation rules and spending limit before measurement. Decide whether to retain the candidate after review.

## Decisions (pre-locked)

- **D1** — The baseline for a savings claim is the original workflow on comparable tasks. Direct CLI performance is a separate comparator. Report failed runs and uncertainty alongside successful ones.

## Assumptions

- **A1** — Independent trials are complete. If the comparison exposes no safe improvement, report a hold and return to the owner before changing the task.
- **A2** — A 9.0 assessment needs evidence across the original quality areas. Keep the current assessment provisional when results are missing.

## Execution Log

The sprint log starts at promotion. This planning document records no execution or sign-off.

## Files Changed

No file changes are attributed to this proposal.

## Retro

At close, compare delivered outcomes, cost per completed task and missed defects with the [quality criteria](../roadmap.md#gates). Record failures, unavailable data and the owner’s decision.
