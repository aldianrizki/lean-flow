---
id: TASK-778
title: "Reach system-verify and queues from prime and a direct close"
type: feature
priority: P3
size: S
risk: med
autonomy: HITL
class: execution
tier: P
authority: J2
origin: close-retro
state: ready
depends-on: []
---

# TASK-778 — Reach system-verify and queues from prime and a direct close

## Why

SPRINT-206 connected `/flow` and left two other ways in as they were. `/prime` counts only active sprints, so it does not see a signed queue that is still planned, and it sends any finished sprint to a direct close. `/lean-doc-generator close` run on its own never mentions system-verify. Both were found by reading, not seen in a run.

## Done when

- [ ] `/prime` with no active sprint names a signed planned queue and its next step, and for a finished sprint in a queue it points to the queue's closing steps, not to a direct close.
- [ ] `/lean-doc-generator close` run on its own finds a system-verify result that still counts, or says it is missing and how to get it, before it writes the close.
- [ ] Negative: `/prime` still writes nothing and starts nothing, a close reached through `/flow`, `sprint-bulk` or a queue does not ask or verify twice, and an ordinary active sprint gets the same advice as before.

## Touches

`skills/prime/SKILL.md` · `skills/lean-doc-generator/references/sprint-by-reference.md`

## Assumes

- Each gap is confirmed against the current text before it is changed.
- What counts as a current result is already written in `skills/flow/SKILL.md` stage 5; this task points there or moves it to one shared place, never copies it.

## Tracker

SPRINT-206 plan review, Claude Sonnet reader, finding 6; left out of that sprint's scope.
