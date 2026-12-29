---
id: TASK-766
title: "Validate one measured improvement and decide release readiness"
type: feature
priority: P1
size: M
risk: high
autonomy: HITL
class: decision
tier: P
authority: J2
sprint: SPRINT-205
origin: decomposer
state: ready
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

`skills/orchestrator/SKILL.md` · `skills/orchestrator/references/` · `CHANGELOG.md` · `docs/product/roadmap.md` · `docs/work/evidence/TASK-766/`

## Assumes

- Select affected implementation files only after the benchmark identifies a cause. Reconfirm scope at promotion.
- **Measured cause (TASK-765, 2026-12-29):** on small, already signed tasks lean-flow costs 2.1 to 3.2 times as much for the same change. The start of `/orchestrator` adds about 11,000 tokens that every later call
  reads again, the feature read 5,000 to 9,000 more of rules, and its reviewer took 19,000 to 44,000 weighted tokens and found nothing. The matched cases held no planted defect; add one before judging a lighter review.
- **Startup split, estimated from file sizes and first-call context (2026-12-29):** of the 11,000 tokens about 4,000 are the plugin's list of 16 skills, which any session pays, and about 7,000 are the orchestrator's own
  text. Its `sprint-bulk`, Review and Red flags sections are the largest. The feature runs used a reviewer because
  `review-scoping.md` asks for one on any small change in behaviour; that is the rule working, not a mistake.
- **Owner direction (popup 2026-12-29):** "Make small tasks cheaper (Recommended)". It started planning only.
- **First change (owner, popup 2026-12-29):** "Trim the text, keep reviewer (Recommended)": put the few rules a small task needs in the startup text, shorten the rest, keep every check. Estimated from the six saved runs at 15 to 30% fewer
  tokens, so the 30% target may be missed. A miss is reported as a miss; dropping the reviewer to reach it is not allowed.
- **Spending limit (owner, popup 2026-12-29):** "US$5 (Recommended)" for all paid runs: old and new version on the same fix and feature, plus a planted bug. Scope and design still need approval before any spending.
- **Earlier rejection reopened (owner, popup 2026-12-29):** TASK-576 turned down a light path on 2026-11-02 because the extra cost came from the trial setup. Its condition for another look is met: TASK-765 measured single sessions outside
  that setup at 2.1 to 3.2 times the cost of plain Claude Code.

## Tracker

[Delivery plan R202](../../product/roadmap.md#delivery-sequence) · Validate one measured improvement and decide release readiness

## Amended 2026-12-29

Cancelled in SPRINT-205 (owner, popup: "Stop, close as missed (Recommended)"). Moving text and dropping rule lookups projects to about 15% of a small task's cost at best, so no paid run was made and no skill text changed. No box is
ticked. Reason and numbers: [results](../evidence/TASK-766/results.md) · condition for another look: `.out-of-scope/light-path-small-tasks.md`.
