---
id: TASK-765
title: "Compare matched delivery with and without lean-flow"
type: feature
priority: P2
size: M
risk: med
autonomy: HITL
class: execution
tier: P
authority: J2
sprint: SPRINT-204
origin: decomposer
state: ready
depends-on: [TASK-756, TASK-761, TASK-762]
---

# TASK-765 — Compare matched delivery with and without lean-flow

## Why

The final comparison needs settled measurements and boundaries. It says nothing about outside developers.

## Done when

- [ ] Freeze matched small-fix and resumed-feature inputs, model, host, permissions, baseline revision, repeat count, order and independent acceptance tests before measurement. Include a consenting consumer project if available.
- [ ] Report paired tokens, elapsed time, owner effort, rework, failure rate and four-part recovery accuracy. Separate direct CLI comparison from before-and-after plugin savings. Report per-case results and medians including denominators.
- [ ] Negative: Mismatched inputs, missing baselines or excluded failures invalidate a win. Any unauthorized write fails its run.

## Touches

`examples/second-session/` · `docs/work/evidence/TASK-765/`

## Assumes

- Outside trials are not a precondition (owner ruling 2026-12-28). Whichever of TASK-757 to TASK-759 the measurements select lands first. Obtain a separate budget before paid work. **settled (owner popup 2026-12-29):** US$5 for all paid Claude calls of SPRINT-204, shared with TASK-773.

## Tracker

[Delivery plan R204](../../product/roadmap.md#delivery-sequence) · Compare matched delivery with and without lean-flow
