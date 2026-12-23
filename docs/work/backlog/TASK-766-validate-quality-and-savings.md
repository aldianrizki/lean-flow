---
id: TASK-766
title: "Validate one measured improvement and decide release readiness"
type: feature
priority: P2
size: M
risk: high
autonomy: HITL
class: decision
tier: P
authority: J2
origin: decomposer
state: blocked
depends-on: [TASK-765]
---

# TASK-766 — Validate one measured improvement and decide release readiness

## Why

A target score cannot justify removing checks or concealing slower or failed work.

## Done when

- [ ] Address one measured source of waste and repeat the matched cases. Against the original plugin baseline, test the hypotheses of 30% fewer tokens and 25% less time per delivered task, subject to TASK-756. Preserve all four recovery facts in under 60 seconds as a regression check.
- [ ] Report each target as met, missed or inconclusive, disclose residual risk and record a keep, revise or revert recommendation with full QA and independent review evidence.
- [ ] Negative: Reject a faster variant with any unauthorized write, new test failure, missed defect, weaker review, incomplete recovery or missing mandatory evidence.

## Touches

`docs/product/roadmap.md` · `docs/work/evidence/TASK-766/`

## Assumes

- Select affected implementation files only after the benchmark identifies a cause. Reconfirm scope at promotion.

## Tracker

[Delivery plan R201](../../product/roadmap.md#delivery-sequence) · Validate one measured improvement and decide release readiness
