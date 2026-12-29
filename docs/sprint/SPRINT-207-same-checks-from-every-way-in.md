---
sprint: 207
slug: same-checks-from-every-way-in
owner: Maintainer
last_updated: 2026-12-29
status: active
gates_signed: G1,G2 @ 579c3977
plan_commit: 9a9a09d1
update_trigger: sprint execute/close events
---

# SPRINT-207 — Same checks from every way in

> **Theme:** close the two safety gaps SPRINT-206 left out, and turn a review rule nobody followed into one that applies where a miss hurts.

## Goal and measure

| Target | Start (v2.33.1) | How it is measured |
|---|---|---|
| Quality (roadmap: zero unauthorized writes, all required checks passed) | 4 gaps found by reading: `/prime` misses queued sprints; it sends a finished queue sprint to a direct close; a direct close never mentions system-verify; the second-look rule is not stated where the reviewer is sent (skipped in 3 of 3 feature runs, SPRINT-204) | Two independent readers trace each case and its normal case on the old and new text. Aim: 0 of 4 |

## Scope

**In:** `/prime` advice for queues; system-verify and the queue's closing steps in a direct `/lean-doc-generator close`; the narrowed second-look rule, stated where the reviewer is sent.
**Out:** TASK-775; new checks, scripts or gates; what system-verify checks; the queue rules themselves; paid API runs; a release and a push.

## Members

- docs/work/todo/TASK-778-reach-system-verify-and-queues-from-prime-and-a-direct-close.md
- docs/work/todo/TASK-776-follow-the-second-look-after-an-empty-review.md

## Plan

### T1 — Reach system-verify and queues from prime and a direct close `[size: M · risk: med · class: execution · HITL · J2]`
Layers: `skills/prime/SKILL.md` · `skills/lean-doc-generator/references/sprint-by-reference.md` · `skills/orchestrator/references/dispatch.md` · `skills/orchestrator/references/mode-choice.md` · `skills/orchestrator/references/night-run.md` · `skills/flow/SKILL.md` · `CHANGELOG.md`
Depends-on: none
Cites: TASK-778 · `skills/orchestrator/references/sprint-queue.md` · `skills/orchestrator/SKILL.md`
What counts as a current result sits in `/flow` stage 5, and only `/flow` writes the commit it needs. It moves to `dispatch.md` § System verify, which every caller already reads, together with the line that records it. `/prime` gets queue advice only.
**Acceptance:** Both readers reach the right next step from `/prime` for each kind of queued sprint, and a result, a ruling or a stop from a direct close. A clean pass from each caller is reused once at close.

### T2 — Limit the second look to high-consequence changes `[size: S · risk: med · class: execution · HITL · J2]`
Layers: `skills/orchestrator/SKILL.md` · `skills/orchestrator/references/review-scoping.md` · `packs/verification.md` · `CHANGELOG.md`
Depends-on: T1
Cites: TASK-776 · `skills/orchestrator/references/dispatch.md`
The rule sits at the end of a reference file and fires on every empty review. It gets a trigger built from classes the review step already uses, and one line where the reviewer is sent.
**Acceptance:** Both readers find the second look from the review step on each covered case and none on the excluded ones, and one transcript shows it happening.

## Owner-action checklist

- [x] Sign the checklist and plan, and choose the run mode (owner popup, 2026-12-29).
- [x] Approve scope (G1) and design (G2) in `/orchestrator`, because both tasks came from a Retro and not from the intake questions (owner popup, 2026-12-29).

## Decisions (pre-locked)
- **D1** — `dispatch.md` § System verify is the one place for recording a result and for when it still counts.
- **D2** — An ordinary small behaviour change outside the named classes gets no second look. Including it would cover nearly every review.
- **D3** — T1 commits before T2, because both write `CHANGELOG.md`.
- **D4** — No paid API run and no release in this sprint.

## Assumptions
- **A1** — All four gaps are in the text at 593c8e1d. Confirmed by both plan readers.
- **A2** — For T1, reading shows that the text leads to the step, not that a session always follows it. Confirmed by the owner at G1.

## Execution Log

> Lives in [logs/SPRINT-207-same-checks-from-every-way-in.md](logs/SPRINT-207-same-checks-from-every-way-in.md).

## Files Changed

| File | Task | Change (WHY) | Risk | Test |
|------|------|--------------|------|------|

## Retro

Written at close.
