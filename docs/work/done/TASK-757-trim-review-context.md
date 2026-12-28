---
id: TASK-757
title: "Reduce repeated review reads without losing findings"
type: feature
priority: P1
size: M
risk: high
autonomy: HITL
class: execution
tier: P
authority: J2
sprint: SPRINT-200
origin: decomposer
state: blocked
depends-on: [TASK-756]
---

# TASK-757 — Reduce repeated review reads without losing findings

## Why

Successive reviews can reread unchanged material, but prior reviews caught real sibling drift.

## Done when

- [x] Compare focused and original review on the same change with known defects and a clean sibling, stopping after one focused run each if input does not fall. Keep the governing decision, direct callers, tests and both review axes. ✓ evidence/TASK-757/results.md; the fixtures have no tests
- [x] Record input tokens and detection results. Keep the change only if reads fall and all baseline findings remain detectable. ✓ 143k against 143k: rejected, v2.32.0 text stays
- [x] Negative: On the text that stays in use, a changed dependency or governing decision must invalidate prior evidence. A missed seeded defect rejects the change. ✓ both stale results rejected and reviewed again

## Touches

`skills/orchestrator/references/review-scoping.md` · `skills/orchestrator/references/dispatch.md`

## Assumes

- Use existing review mechanisms and preserve the retry limit.

## Tracker

[Delivery plan R200](../../product/roadmap.md#delivery-sequence) · Reduce repeated review reads without losing findings
