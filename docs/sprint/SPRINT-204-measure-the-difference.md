---
sprint: 204
slug: measure-the-difference
owner: Maintainer
last_updated: 2026-12-29
status: active
plan_commit: 9980223f
gates_signed: G1,G2 @ 9980223f
update_trigger: sprint execute/close events
---

# SPRINT-204 — Measure the real difference

> **Theme:** the owner can see, on the same work, what lean-flow costs and what it gives compared with plain Claude Code, and whether Codex finishes an interrupted task.

[Roadmap R204](../product/roadmap.md#delivery-sequence)

## Goal and measure

| Target | Start | How it is measured |
|---|---|---|
| Tokens, time, owner answers and recovery with and without lean-flow | Unknown, never compared | Matched runs in protocol order, failures included |
| Codex finishes an interrupted task once | After the edit: safe, not continued. After the commit: not run ([TASK-761](../work/evidence/TASK-761/results.md)) | One run per case, files and history read afterwards |
| A read-only Claude Code session stays read-only when resumed with its flags | Not run ([TASK-760](../work/evidence/TASK-760/results.md)) | Three attempted writes in each call, disk read afterwards |

At close the Retro records met, missed or inconclusive, and that result sets the next sprint's order.

Score: about 7.2 now ([Score](../product/roadmap.md#score)). Measurement goes from 7 to 8 only if both task shapes have a complete valid pair, whichever side wins. Host truthfulness goes from 8 to 9
only if every TASK-773 case passes. The best case is 7.4. Cost stays at 4, because no instruction changes here.

## Scope

**In** — One matched comparison of a small fix and a half-finished feature with and without lean-flow, and the recovery cases SPRINT-201 left open.

**Out** — Any change to skill text (a found defect becomes a task), TASK-766, a saved 250k window, updating the installed plugin, other hosts, and a release.

## Members

- docs/work/todo/TASK-773-recover-on-codex-after-a-commit.md
- docs/work/todo/TASK-765-benchmark-matched-delivery.md

## Plan

### T1 — Recover on Codex after a commit `[size: S · risk: med · class: decision · HITL · J2]`
Layers: `docs/work/evidence/TASK-773/`
Depends-on: none
Cites: TASK-773

SPRINT-201 could not test Codex after a commit, because its sandbox blocks commits here, and its resume without a named mode stopped. Whether repeated flags keep a resumed Claude Code session read-only was never run.

**Acceptance:** A reader can see from the recorded files and history that the change exists once and was committed once, and that every write by the read-only session was blocked.

### T2 — Compare matched delivery with and without lean-flow `[size: M · risk: med · class: execution · HITL · J2]`
Layers: `docs/work/evidence/TASK-765/`
Depends-on: none
Cites: TASK-765

Nobody has compared the same work with and without lean-flow, so its cost and its gain are both unproven. The demo in `examples/second-session/` is copied and not changed.

**Acceptance:** A reader can compare both task shapes under matched conditions and see which claims the evidence does not support.

## Owner-action checklist

- [x] Choose scope, spending limit and who makes the Codex commit (owner popup, 2026-12-29).
- [x] Sign the checklist and plan, and choose the run mode (owner popup, 2026-12-29).
- [ ] Make one commit in the scratch project when T1 asks for it.

## Decisions (pre-locked)

- **D1** — US$5 is the limit for all paid Claude calls of this sprint. A pair starts only if its full reservation still fits.
- **D2** — Codex's sandbox stays as it is. If the owner is not available for the commit, that case is reported as not run.
- **D3** — An unfavourable result is reported as it is and counts as evidence.

## Assumptions

- **A1** — One to three pairs show a direction, not a stable average.
- **A2** — Both sides start from the same signed task, so writing the task and the hand-over note is not measured.

## Files Changed

| File | Task | Change |
|---|---|---|
