---
id: TASK-771
title: "Keep long sessions small without losing work"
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

# TASK-771 — Keep long sessions small without losing work

## Why

Every step rereads the whole conversation. On one computer in December 2026, main-session calls with more than 200k tokens of context were 72% of all
weighted token cost. A hypothetical replay puts compaction near 250k at 8-15% below the current automatic window of 400k, assuming no work is
repeated ([method and figures](../evidence/TASK-771/usage-shares.md)).
The signed queue runs through compactions, but nothing tells the owner which window to start it with.

## Done when

- [ ] Run two pairs on the same scratch workload, with the order swapped in the second pair and the same model and effort: automatic window against the calibrated window (100k to 150k). The workload passes that window and then continues with real work, so only the early arm compacts. Report new input, cache writes, cache reads, output, time and compactions, with compaction, rework and failed runs included.
- [ ] Before the first run, freeze an answer key outside the workspace: a finished member, a settled question, an open park, a standing ruling, and a fixed end point. A reader grades each run's files, commits, Log and full action transcript against it up to that end point, so work repeated after a compaction is counted.
- [ ] If the earlier window costs less with no loss, the queue and unattended-run instructions tell the owner how to start a run with it, for that session only, and what to do on a host without the option. If it loses work or the result is unclear, the instructions stay as they are and the report says so.
- [ ] The report separates what was measured from the replay estimate. It says that this test does not validate the savings at 250k and that a small scratch run does not prove a run of hours. Running out of budget is inconclusive.
- [ ] Negative: no skill changes the owner's saved settings, stops a run because of its size, or skips rereading the rulings after a compaction. A cheaper run that breaks a ruling, repeats merged work or loses a park rejects the change.

## Touches

`skills/orchestrator/references/sprint-queue.md` · `skills/orchestrator/references/night-run.md` · `docs/work/evidence/TASK-771/`

## Assumes

- `--autocompact <tokens>` sets the window for one session and accepts 100k or more (Claude Code 2.1.358 help and command reference). The test uses a small window to keep it affordable; any other size recommended from it is stated as an estimate.
- Test runs stay inside US$9.50, at most US$2.25 each after a US$0.50 calibration, within the sprint's US$15 limit (owner ruling 2026-12-28).

## Tracker

[Delivery plan R200](../../product/roadmap.md#delivery-sequence) · reviewed by Codex (R1, R2 CLEAR) · approved by the owner 2026-12-28
