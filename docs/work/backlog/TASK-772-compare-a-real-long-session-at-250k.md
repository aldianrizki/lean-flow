---
id: TASK-772
title: "Compare a real long session at 250k"
type: feature
priority: P1
size: S
risk: low
autonomy: HITL
class: execution
tier: P
authority: J2
origin: close-retro
state: blocked
depends-on: []
---

# TASK-772 — Compare a real long session at 250k

## Why

SPRINT-200's scratch test was too short to show whether compacting near 250k saves anything. A replay estimates 8-15% less than the 400k default. The owner chose to try it in real work.

## Done when

- [ ] One real session of the owner's, started with `claude --autocompact 250k`, compacts at least twice. Its weighted tokens per main-session call and per finished task are compared with earlier long sessions of the same project and model, from local logs only.
- [ ] After each compaction, lost rulings, repeated work and questions asked again are counted, and the owner says whether anything was lost.
- [ ] The report ends in recommend, do not recommend or inconclusive. Instructions change only through a separately signed task.
- [ ] Negative: no content, names or secrets from the session enter this repository; one session is never reported as proof; saved settings stay unchanged.

## Touches

`docs/work/evidence/TASK-772/`

## Assumes

- **blocked-by:** the owner has run such a session on this computer and says so. It costs no extra test money.
- **Owner concern, 2026-12-29:** compaction can come before a job is finished and lose context in the middle. The owner did not approve a saved 250k window, so none is set. Count what is lost or redone before any saving.

## Tracker

SPRINT-200 Retro · owner popup 2026-12-28, "Try 250k in real work"
