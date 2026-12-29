---
sprint: 207
slug: same-checks-from-every-way-in
owner: Maintainer
last_updated: 2026-12-29
status: closed
gates_signed: G1,G2 @ 579c3977
plan_commit: 9a9a09d1
close_commit: 64aaafa0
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
| `skills/prime/SKILL.md` | T1 | Name queues and their next step | med | Two independent readers |
| `skills/lean-doc-generator/references/sprint-by-reference.md` | T1 | Close needs a result that counts; queue line written at promote; how to drop a queue | med | Two independent readers |
| `skills/orchestrator/references/dispatch.md` | T1 | The one rule for when a system-verify result counts | med | Two independent readers |
| `skills/orchestrator/references/mode-choice.md` | T1 | The one definition of a queue and its signature | med | Two independent readers |
| `skills/orchestrator/references/night-run.md` | T1 | The result line may name its commit | low | Two readers; the launcher's parser checked on a sample line |
| `skills/flow/SKILL.md` | T1 | Use both shared rules instead of its own copies | med | Two independent readers |
| `skills/orchestrator/SKILL.md` | T2 | Say the second-look rule where the reviewer is sent; use the queue definition | med | Two readers and one live run |
| `skills/orchestrator/references/review-scoping.md` | T2 | Limit the second look; ask for untested branches first; log a queue's combined review | med | Two readers and one live run |
| `packs/verification.md` | T2 | Same review rule for people who use the pack alone | low | Two independent readers |
| `CHANGELOG.md` | T1, T2 | Tell users what changed, under Unreleased | low | Same readers |

## Retro

**Goal: met, as far as reading can show.** 0 of 4 gaps are left, from 4 of 4. The second look was also seen in one live run on a small billing change. The queue and close changes were not run live.

**Score:** 7.4 of 10, unchanged. One live run on a scratch change is not enough to raise an area. This is the coordinator's judgment.

**Cost:** US$0 of paid API runs. Nine Claude Sonnet agents used about 941,000 tokens. Codex ran 14 times; its use was not recorded. For two small tasks that is high: SPRINT-206 used about 289,000 Sonnet tokens.

**Worked**
- Two readers of different makes: in four of the five system-verify rounds one passed and the other failed, or each found a different fault. Every fault held against the source.
- Telling the live agent nothing about the second look. It found the rule by itself, and showed that the sentence was unclear on its own.

**Friction**
- System-verify failed four times. Three of those failures were about the same thing, which sprints belong to a queue and whether it is signed. Each entry point had its own test, and two repairs passed before there was one definition.
- The approved design said no script reads the new part of the result line. One checker had been looked at, not every reader; the overnight launcher would have misread it.
- The session ran plugin 2.30.5 against a repository at 2.33.1, so the procedure was read by hand again.

**Retrieval check:** yes. L-188 already says that when review rounds keep finding faults in the same small area, the design is the fault. It was not applied until the second failure.

**Buckets routed:** Shipped → `CHANGELOG.md` Unreleased (3 fixes with root causes, 1 change). Tech debt → none. Follow-ups → TASK-779. Learnings → L-188 seen again, `failed`; no new entry.
