---
id: TASK-779
title: "Tidy the rules for a dropped or unsigned queue"
type: feature
priority: P3
size: S
risk: low
autonomy: HITL
class: execution
tier: P
authority: J2
origin: close-retro
state: ready
depends-on: []
---

# TASK-779 — Tidy the rules for a dropped or unsigned queue

## Why

SPRINT-207 gave queues one definition and a way to drop one, without touching `sprint-queue.md`. Its readers left small gaps that never start or close anything wrongly, but can leave the owner guessing. All were found by reading.

## Done when

- [ ] After a queue is dropped, `/prime` still names a sprint that stays `planned` and what the owner can do with it.
- [ ] A sprint emptied by dropping its queue can be closed by a written route that does not send the owner to a check that cannot run on it.
- [ ] A dropped `planned` sprint whose design was already signed gets that design compared with the current code before it starts.
- [ ] `sprint-queue.md` agrees with `mode-choice.md` that an incomplete sprint is an unsigned member of its queue, says that promote writes the `queue:` line, and names the `queue · reviewed` line in the review step.
- [ ] Negative: a fully signed queue and an ordinary sprint behave as before, and nothing starts or closes without the approvals it needs today.

## Touches

`skills/prime/SKILL.md` · `skills/orchestrator/references/sprint-queue.md` · `skills/orchestrator/references/mode-choice.md` · `skills/lean-doc-generator/references/sprint-by-reference.md` · `CHANGELOG.md`

## Assumes

- Each gap is confirmed against the current text before it is changed.

## Tracker

SPRINT-207 system-verify, notes of both readers on `c59f3854` and `3353fd04`.
