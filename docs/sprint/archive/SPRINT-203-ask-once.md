---
sprint: 203
slug: ask-once
owner: Maintainer
last_updated: 2026-12-29
status: closed
plan_commit: ee4f276a
close_commit: 784810a8
gates_signed: G1,G2 @ ee4f276a
update_trigger: sprint execute/close events
---

# SPRINT-203 — Ask once at the start, once at the end

> **Theme:** a developer who starts and closes a sprint answers its routine questions in two popups instead of a chain of them, and still gives every approval separately.

[Roadmap R203](../../product/roadmap.md#delivery-sequence)

## Goal and measure

| Target | Start | How it is measured |
|---|---|---|
| At least 50% fewer popups to start and close a sprint | v2.32.1: unknown until the matched run. In real use 24% of popups held only routine questions ([counts](../../work/evidence/TASK-759/question-counts.md)) | The same scratch project and scripted answers with the old and the new text, popups counted from the transcript |
| No approval lost | Checklist, G1, run mode, G2, archive and document refresh each have an answer today | Each has its own recorded answer after the new runs, and a refused one stops the writing it covers |

At close the Retro records met, missed or inconclusive, and that result sets the next sprint's order.

Score: about 7.2 now, with friction and token cost at 4. The aim is a 5 there, which would make about 7.4 ([Score](../../product/roadmap.md#score)). An area rises only if its evidence does.

## Scope

**In** — How lean-flow asks when a sprint starts and closes: the promote, close, orchestrator, queue and flow instructions.

**Out** — Real work decisions, push, release and deploy approvals, unattended behaviour, intake questions, new scripts or guards, and the Codex commit test (TASK-773).

## Members

- docs/work/todo/TASK-759-remove-repeat-intake-work.md

## Plan

### T1 — Ask routine sprint questions once at the start and once at the end `[size: M · risk: med · class: execution · HITL · J2]`
Layers: `skills/lean-doc-generator/SKILL.md` · `skills/lean-doc-generator/references/sprint-by-reference.md` · `skills/lean-doc-generator/references/promote-brief.md` · `skills/orchestrator/SKILL.md` · `skills/orchestrator/references/mode-choice.md` · `skills/orchestrator/references/sprint-bulk-run.md` · `skills/orchestrator/references/sprint-queue.md` · `skills/flow/SKILL.md` · `skills/lean-doc-generator/templates/SPRINT.md.template` · `skills/orchestrator/references/night-run.md` · `docs/work/evidence/TASK-759/`
Depends-on: none
Cites: TASK-759

These questions are independent of each other but arrive one by one, so the owner is called back several times for answers they nearly always give. They can share a popup without sharing an answer.

**Acceptance:** The owner starts a sprint with one routine popup plus G2 and closes it with one, and can point to a separate recorded answer for each approval.

## Owner-action checklist

- [x] Choose the scope and the test limit (owner popup, 2026-12-28: "Start and close", US$4).
- [x] Sign the checklist and plan, G1 and G2, and approve the cleanup (owner popup, 2026-12-29, four separate questions).

## Decisions (pre-locked)

- **D1** — Sharing a popup never means sharing an answer. Each approval keeps its own question.
- **D2** — A G1 signed at promote is recorded as `gates_signed: G1 @ <sha>`, because STANDARD § 9 reads an absent field as not signed. G2 extends it.
- **D3** — The approved scope is everything shown for it: members, `## Done when`, what is out, and each block's `Layers:` and `Depends-on:`. If any of it changes, G1 is asked again.
- **D4** — Release preparation stays its own step after close and does not join the closing popup.
- **D5** — Owner ruling 2026-12-29: a design that is prepared and checked may join the start popup as its own question. The 50% popup target is recorded as missed and waived.

## Assumptions

- **A1** — The Agent SDK's documented `canUseTool` callback lets a script answer popups. If it does not work, the run boxes stay open and go to the owner.
- **A2** — One run per case shows a direction, not a stable average.

## Files Changed

| File | Task | Change |
|---|---|---|
| `docs/work/evidence/TASK-759/` | T1 | Counts, protocol and results |
| `skills/lean-doc-generator/references/sprint-by-reference.md` | T1 | § One start round; one closing round |
| `skills/lean-doc-generator/SKILL.md`, `references/promote-brief.md`, `templates/SPRINT.md.template` | T1 | Point to the start round; record each gate by itself |
| `skills/orchestrator/SKILL.md`, `references/mode-choice.md`, `sprint-bulk-run.md`, `sprint-queue.md`, `night-run.md` | T1 | Honour a gate signed at promote; G1 alone never launches a run |
| `skills/flow/SKILL.md` | T1 | The same |

## Retro

**Goal:** at least 50% fewer popups, **missed** and waived by the owner. The old text used 1 in the matched test because one answer signed the checklist, G1 and G2, and the close asked in chat. The new text
used 3, then 2 once a prepared design could join. No approval lost, **met**: every one has its own recorded answer, and a refused one stopped what it covers.

**Score:** 7.2 of 10, unchanged, against an aim of 7.4. Real sprint starts took a median of 3 popups; fewer in real use would raise friction from 4 to 5 (TASK-774). This is the coordinator's judgment, not independently reviewed.

**Cost:** US$3.75 of US$4 for 13 Claude runs, US$0.67 of it lost to a mistake in the test script. Three Codex reviews.

**Worked**
- Real logs showed a problem that the short tests of SPRINT-198 had missed.
- The matched run showed something nobody was looking for: the old text could sign three approvals with one answer.
- This sprint was itself started with one popup of four separate questions.

**Friction**
- The target compared popup counts without checking first that the old text asked separate questions.
- A stop rule in the test script was not replayed on a saved run (L-350).

**Limits:** one small project, one model, one run each. Queues, the promote worker, `/flow`, a changed scope after G1 and removing text at close were reviewed, not run.

**Buckets routed:** Shipped → CHANGELOG `Unreleased`. Tech debt → none. Follow-ups → TASK-774. Learnings → L-350.
