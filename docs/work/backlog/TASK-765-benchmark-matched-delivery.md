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
origin: decomposer
state: blocked
depends-on: [TASK-757, TASK-758, TASK-759, TASK-761, TASK-762, TASK-763, TASK-764]
---

# TASK-765 — Compare matched delivery with and without lean-flow

## Why

A direct CLI comparison becomes interpretable once real onboarding friction is known.

## Done when

- [ ] Freeze matched small-fix and resumed-feature inputs, model, host, permissions, baseline revision, repeat count, order and independent acceptance tests before measurement. Include a consenting consumer project if available.
- [ ] Report paired tokens, elapsed time, owner effort, rework, failure rate and four-part recovery accuracy. Separate direct CLI comparison from before-and-after plugin savings. Report per-case results and medians including denominators.
- [ ] Negative: Mismatched inputs, missing baselines or excluded failures invalidate a win. Any unauthorized write fails its run.

## Touches

`examples/second-session/` · `docs/work/evidence/TASK-765/`

## Assumes

- Outside trials and day-seven decision must precede this comparison. Obtain a separate budget before paid work.

## Tracker

[Delivery plan R201](../../product/roadmap.md#delivery-sequence) · Compare matched delivery with and without lean-flow
