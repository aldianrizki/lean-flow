---
sprint: 200
slug: fix-the-biggest-waste
owner: Maintainer
last_updated: 2026-12-28
status: done
update_trigger: Scope, dependencies or evidence change before promotion
---

# SPRINT-200 — Fix the biggest measured waste

> Long runs, reviews and session starts cost fewer tokens, with the same approvals, findings and recovery.

[Roadmap R200](../roadmap.md#delivery-sequence) · Promoted on 2026-12-28; the live plan is [the sprint file](../../sprint/archive/SPRINT-200-fix-the-biggest-waste.md).

## Goal and measure

| Target | Start | How it is measured |
|---|---|---|
| Tokens per delivered task 30% lower | Unknown for v2.32.0; an older baseline exists for candidate b1447e00. On one computer in December, main-session calls above 200k context were 72% of weighted tokens ([method](../../work/evidence/TASK-771/usage-shares.md)) | Matched runs before and after, same model and effort, two per case, failed runs included |
| Quality: no lost decision, finding or approval | Older baseline: both seeded reviews found the main defect but missed the invalidation rule; all six resumes recovered 4 of 4 facts | A reader compares results with files, commits, action transcripts and an answer key frozen first |

A two-run comparison shows a direction. It cannot prove the 30% target on routine work. At close the Retro records met, missed or
inconclusive, and that result sets the next sprint's order.

Score: judged at about 6.8 of 10 now, with friction and token cost at 4. The aim is a 7 there, which would make about 7.4 ([Score](../roadmap.md#score)). It is a
judgment, not one of the measured outcomes above.

## Scope

**In** — Repeat the older baseline on v2.32.0, then test three changes: an earlier compaction window for long runs, a focused review, and less
rereading at session start. Each is kept only if it costs less with the same quality.

**Out** — TASK-759: the older baseline found no repeated settled question, and its draft conflicts with the current text. Project-l, the owner's saved
settings, worker model and job size, and any release.

## Members

- [TASK-756 — Measure cost and quality for a fix and a resumed change](../../../docs/work/done/TASK-756-measure-real-session-cost.md)
- [TASK-771 — Keep long sessions small without losing work](../../../docs/work/done/TASK-771-keep-long-sessions-small.md)
- [TASK-757 — Reduce repeated review reads without losing findings](../../../docs/work/done/TASK-757-trim-review-context.md)
- [TASK-758 — Reuse valid context without losing resume state](../../../docs/work/done/TASK-758-reuse-fresh-session-context.md)

## Plan

### T1 — Measure cost and quality for a fix and a resumed change `[size: M · risk: med · class: execution · HITL · J2]`
Layers: `docs/work/evidence/TASK-756/`
Depends-on: none
Cites: TASK-756

Take the fix, resume and review cases from branch `sprint/198-workflow-cost` (`b245c296`), leave out the intake cases, and freeze a revised protocol before the first
run: the v2.32.0 review files, this sprint's spending limits and the reader's answer key. The older numbers stay as history.

**Acceptance:** A reviewer can distinguish initial reads, reused context, rework and cost per delivered outcome on both cases.

### T2 — Keep long sessions small without losing work `[size: M · risk: high · class: execution · HITL · J2]`
Layers: `skills/orchestrator/references/sprint-queue.md` · `skills/orchestrator/references/night-run.md` · `docs/work/evidence/TASK-771/`
Depends-on: T1
Cites: TASK-771

**Acceptance:** The same long run costs less with an earlier window and loses nothing, or the instructions stay as they are.

### T3 — Reduce repeated review reads without losing findings `[size: M · risk: high · class: execution · HITL · J2]`
Layers: `skills/orchestrator/references/review-scoping.md` · `skills/orchestrator/references/dispatch.md` · `docs/work/evidence/TASK-757/`
Depends-on: T1
Cites: TASK-757

The older baseline missed one of the two seeded defects, so matching it is not enough.

**Acceptance:** A narrower review finds every seeded defect, clears the clean sibling and uses less input, or the original review stays in use.

### T4 — Reuse valid context without losing resume state `[size: M · risk: med · class: execution · HITL · J2]`
Layers: `skills/prime/SKILL.md` · `skills/orchestrator/SKILL.md` · `examples/second-session/` · `docs/work/evidence/TASK-758/`
Depends-on: T1
Cites: TASK-758

**Acceptance:** A fresh session recovers the same four facts without trusting stale state, or the prior context policy stays in force.

## Owner-action checklist

- [x] Test limit: US$15 of Claude's own cost estimates for the whole sprint. Stop and ask before passing it (owner popup, 2026-12-28).
      Split: T1 US$3 · T2 US$7 · T3 US$1.50 · T4 US$2 · reserve US$1.50. A part that runs out ends as inconclusive.
- [ ] Sign the promote checklist, then G1 and G2.

## Decisions (pre-locked)

- **D1** — Freeze baseline cases before comparing variants. Keep a change only when its quality controls still pass.
- **D2** — No skill text changes while a measured run reads the checkout. Each variant is measured from its own copy.
- **D3** — The older branch reuses ids TASK-767 and TASK-768 and sprint number 198 for other work. Copy only TASK-756's evidence from it. The experiments are
  the diffs from `ac76f21a` to `9600524e` (review, `sprint/198-review`) and `b2a9dc1f` (prime, `sprint/198-context`). Never merge these branches.
- **D4** — The owner's saved compaction settings stay unchanged until this result is known (owner popup, 2026-12-28).

## Assumptions

- **A1** — The same model, tools and comparable inputs must be available. Record unavailable measurements explicitly.
- **A2** — Compare first use and reuse separately. A smaller instruction file can postpone a read without saving any tokens.

## Execution Log

The sprint log starts at promotion. This planning document records no execution or sign-off.
