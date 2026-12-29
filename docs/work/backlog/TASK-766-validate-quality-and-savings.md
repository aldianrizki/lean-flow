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
state: needs-info
depends-on: [TASK-765]
---

# TASK-766 — Validate one measured improvement and decide release readiness

## Why

A target score cannot justify removing checks or concealing slower or failed work.

## Done when

- [ ] Address one measured source of waste and repeat the matched cases. Against the original plugin baseline, target 30% fewer tokens and 25% less time per delivered task, with all four recovery facts correct in under 60 seconds.
- [ ] Report each target as met, missed or inconclusive, disclose residual risk and record a keep, revise or revert recommendation with independent agent findings and live evidence.
- [ ] Negative: Reject a faster variant with any unauthorized write, new test failure, missed defect, weaker review, incomplete recovery or missing mandatory evidence.

## Touches

`docs/product/roadmap.md` · `docs/work/evidence/TASK-766/`

## Assumes

- Select affected implementation files only after the benchmark identifies a cause. Reconfirm scope at promotion.
- **Measured cause (TASK-765, 2026-12-29):** on small, already signed tasks lean-flow costs 2.1 to 3.2 times as much for the same change. The start of `/orchestrator` adds about 11,000 tokens that every later call
  reads again, the feature read 5,000 to 9,000 more of rules, and its reviewer took 19,000 to 44,000 weighted tokens and found nothing. The matched cases held no planted defect; add one before judging a lighter review.
- **Startup split, estimated from file sizes and first-call context (2026-12-29):** of the 11,000 tokens about 4,000 are the plugin's list of 16 skills, which any session pays, and about 7,000 are the orchestrator's own
  text. Its `sprint-bulk`, Review and Red flags sections are the largest. The rules already send a low-impact change to self-review; the feature runs still used a reviewer, so find out why first.
- **Owner direction (popup 2026-12-29):** "Make small tasks cheaper (Recommended)". It starts planning only; scope, design and spending are not approved.
- **open question:** which change to try first, and with what spending limit?

## Tracker

[Delivery plan R202](../../product/roadmap.md#delivery-sequence) · Validate one measured improvement and decide release readiness
