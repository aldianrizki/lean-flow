---
id: TASK-778
title: "Reach system-verify and queues from prime and a direct close"
type: feature
priority: P3
size: M
risk: med
autonomy: HITL
class: execution
tier: P
authority: J2
origin: close-retro
sprint: SPRINT-207
state: ready
depends-on: []
---

# TASK-778 — Reach system-verify and queues from prime and a direct close

## Why

SPRINT-206 connected `/flow` and left two other ways in as they were. `/prime` counts only active sprints, so it does not see a signed queue that is still planned, and it sends any finished sprint to a direct close. `/lean-doc-generator close` run on its own never mentions system-verify. Both were found by reading, not seen in a run.

## Done when

- [x] `/prime` handles every sprint that carries `queue:`. Signed and planned, active with open members, or finished: it names the queue and the step that continues it, never a single-task mode or a direct close. Unsigned: it names what is missing and offers no start. ✓ judged by reading: Codex and Claude Sonnet on all queue states; one shared definition after two repairs
- [x] `/lean-doc-generator close` run on its own writes no close until the sprint has a system-verify result that still counts, or an owner ruling on a failed or missing one. Without either it says what is missing and how to get it, then stops (unattended: parks). A sprint in a queue closes only when all of the queue's own closing conditions hold, and a ruling never replaces them; otherwise it stops and is pointed to the queue's closing steps. ✓ judged by reading: both readers on nine closing cases and the queue's closing conditions
- [x] One place says how a system-verify result is recorded and when it still counts, with and without git. `/flow`, `sprint-bulk`, a queue and a direct close all use it, so a clean pass recorded by any of them is not asked for or run again at close, and an outdated one or a later failure is never reused. ✓ judged by reading: both readers traced a pass from each caller to close; night-run.sh still reads the line
- [x] Negative: `/prime` still writes nothing and starts nothing, and an ordinary active or finished sprint gets the same advice as before. ✓ judged by reading: both readers, ordinary active and finished sprints unchanged

## Touches

`skills/prime/SKILL.md` · `skills/lean-doc-generator/references/sprint-by-reference.md` · `skills/orchestrator/references/dispatch.md` · `skills/orchestrator/references/mode-choice.md` · `skills/orchestrator/references/night-run.md` · `skills/flow/SKILL.md` · `CHANGELOG.md`

## Assumes

- Each gap is confirmed against the current text before it is changed.
- What counts as a current result is already written in `skills/flow/SKILL.md` stage 5; this task moves it to `dispatch.md` § System verify, never copies it.

## Tracker

SPRINT-206 plan review, Claude Sonnet reader, finding 6; left out of that sprint's scope.
