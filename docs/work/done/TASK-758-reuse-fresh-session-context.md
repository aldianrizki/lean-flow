---
id: TASK-758
title: "Reuse valid context without losing resume state"
type: feature
priority: P1
size: M
risk: med
autonomy: HITL
class: execution
tier: P
authority: J2
sprint: SPRINT-200
origin: decomposer
state: blocked
depends-on: [TASK-756]
---

# TASK-758 — Reuse valid context without losing resume state

## Why

Repeated context reads cost time, while stale context can trigger the wrong edit.

## Done when

- [x] Compare cold, warm and compacted sessions, stopping after one variant run if input does not fall. Recover approved scope, passed checks, failing check and next edit. Record context tokens against the same baseline, targeting 30% less for prime. ✓ evidence/TASK-758/results.md: no saving, variant rejected
- [x] On the text that stays in use, exercise a changed instruction, a moved member, a new question and a timed-out write. Reconcile the write before retry and retain the full context requirement. ✓ all cases passed, the timed-out write in both forms
- [x] Negative: On that text, an older handoff cannot revive an answered question, suppress a blocker or cause a write during prime. Reject any loss of baseline recovery accuracy. ✓ seven read-only prime answers after changes, no file written

## Touches

`skills/prime/SKILL.md` · `skills/orchestrator/SKILL.md` · `examples/second-session/`

## Assumes

- Reuse only under verified freshness. No new persistent cache.

## Tracker

[Delivery plan R200](../../product/roadmap.md#delivery-sequence) · Reuse valid context without losing resume state
