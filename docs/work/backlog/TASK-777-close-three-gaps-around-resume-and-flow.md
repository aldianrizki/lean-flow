---
id: TASK-777
title: "Close three gaps around resume, planned queues and system-verify"
type: feature
priority: P2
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

# TASK-777 — Close three gaps around resume, planned queues and system-verify

## Why

Two readers of the SPRINT-205 design found three places in v2.33.0 where a safety step is not reached. They were found by reading, not seen in a run.

## Done when

- [ ] A resumed `quick` or `mvp` member already in `in_progress/` or `review/` gets the check for unaccounted commits that `sprint-bulk` step 0 has, before any edit.
- [ ] `/flow` started with no active sprint and a signed queue whose sprints are only `planned` reaches the queue rules instead of stopping or promoting.
- [ ] `/flow` that finds every member in `done/` or `cancel/` runs system-verify, or finds its recorded result, before it closes the sprint.
- [ ] Negative: a normal resume with every commit accounted for asks nothing new, and `/flow` on an ordinary active sprint behaves as before.

## Touches

`skills/orchestrator/SKILL.md` · `skills/orchestrator/references/mode-choice.md` · `skills/flow/SKILL.md`

## Assumes

- Each gap is confirmed against the current text before it is changed; a gap that is already covered elsewhere is dropped with its source named.

## Tracker

SPRINT-205 design review by Codex, second round.
