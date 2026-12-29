---
id: TASK-777
title: "Close three gaps around resume, planned queues and system-verify"
type: feature
sprint: SPRINT-206
gates_signed: G1,G2 @ 92cbb44e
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

- [x] A resumed `quick` or `mvp` sprint member already in `in_progress/` or `review/` gets the check for unaccounted commits that `sprint-bulk` step 0 has, before any write, the approval stamp included. It counts from the sign-off recorded before the resume. An unaccounted commit that touches the member stops and asks; unattended, it parks. ✓ judged by reading: Codex and Claude Sonnet, six resume cases each
- [x] `/flow` started with no active sprint and a signed queue whose sprints are only `planned` reaches the queue rules instead of stopping, triaging, promoting or offering a mode. An active sprint of a signed queue follows the same rules and is not offered a single-task mode. A planned sprint that is not signed is never started. ✓ judged by reading: both readers on seven queue cases, Codex reread of the corrections; headless case by the owner ruling of 2026-12-29
- [x] `/flow` that finds every member in `done/` or `cancel/` runs system-verify, or finds that the latest recorded result is a pass with no later change to the project, before it closes the sprint. A failure or a missing gate follows the existing system-verify rules and never closes silently. A finished sprint of a queue follows the queue's closing steps, its independent review included. ✓ judged by reading: both readers on seven closing cases, Codex reread of the corrections
- [x] Negative: a normal resume with every commit accounted for asks nothing new, and `/flow` on an ordinary active sprint outside a queue behaves as before. ✓ judged by reading: both readers, resume with no new commit and an ordinary active sprint

## Approved design

Point each entry to the rule that exists, with its stop named; the full wording is in the SPRINT-206 log, G2 entry of 2026-12-29. A resumed `quick` or `mvp` member runs the step 0 commit check before G1 and any write, counted from the latest recorded sign-off. `/flow` sends a signed queue to the queue rules and never starts an unsigned one. `/flow` reuses a system-verify pass only when it names its commit and only sprint records changed since; otherwise it runs again.
builder-check · T1 · 4 contradictions · 1 question · settled: all in the design; the headless exception by owner ruling

## Touches

`skills/orchestrator/SKILL.md` · `skills/orchestrator/references/mode-choice.md` · `skills/flow/SKILL.md` · `CHANGELOG.md`

## Assumes

- Each gap is confirmed against the current text before it is changed; a gap that is already covered elsewhere is dropped with its source named.

## Tracker

SPRINT-205 design review by Codex, second round.
