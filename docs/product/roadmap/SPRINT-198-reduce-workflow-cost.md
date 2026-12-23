---
sprint: 198
slug: reduce-workflow-cost
owner: Maintainer
last_updated: 2026-12-23
status: planned
update_trigger: Scope, dependencies or evidence change before promotion
---

# SPRINT-198 — Reduce workflow cost

> Developers spend less time restating context and past decisions while retaining the same evidence of approval and review.

[Roadmap R198](../roadmap.md#delivery-sequence) · Proposed sequence only. The owner reviews scope, file ownership and governance before promotion.

## Scope

**In** — Session measurements, focused review, context reuse and clear intake.

**Out** — Dropping mandatory evidence or running the direct CLI comparison early.

## Members

Proposed backlog items, with acceptance checklists in the linked task files.

- [TASK-756 — Measure cost and quality for a fix and a resumed change](../../../docs/work/backlog/TASK-756-measure-real-session-cost.md)
- [TASK-757 — Reduce repeated review reads without losing findings](../../../docs/work/backlog/TASK-757-trim-review-context.md)
- [TASK-758 — Reuse valid context without losing resume state](../../../docs/work/backlog/TASK-758-reuse-fresh-session-context.md)
- [TASK-759 — Remove repeated questions and duplicate summaries](../../../docs/work/backlog/TASK-759-remove-repeat-intake-work.md)

## Plan

### T1 — Measure cost and quality for a fix and a resumed change `[size: M · risk: med · class: execution · HITL · J2]`
Layers: `examples/second-session/` · `docs/work/evidence/TASK-756/`
Depends-on: TASK-755
Cites: TASK-756

A smaller instruction file may shift cost into later reads or repairs. Measure the qualified R197 candidate without the held experiments. Use the baseline to confirm or revise the roadmap hypotheses before comparing variants.

**Acceptance:** A reviewer can distinguish initial reads, reused context, rework and cost per delivered outcome on both cases.

### T2 — Reduce repeated review reads without losing findings `[size: M · risk: high · class: execution · HITL · J2]`
Layers: `skills/orchestrator/references/review-scoping.md` · `skills/orchestrator/references/dispatch.md`
Depends-on: T1
Cites: TASK-757

Successive reviews can reread unchanged material, but prior reviews caught real sibling drift.

**Acceptance:** A narrower review catches the same defects with less input, or the original review stays in use.

### T3 — Reuse valid context without losing resume state `[size: M · risk: med · class: execution · HITL · J2]`
Layers: `skills/prime/SKILL.md` · `skills/orchestrator/SKILL.md` · `examples/second-session/`
Depends-on: T1
Cites: TASK-758

Repeated context reads cost time, while stale context can trigger the wrong edit.

**Acceptance:** A fresh session recovers the same four facts without trusting stale state, or the prior context policy stays in force.

### T4 — Remove repeated questions and duplicate summaries `[size: M · risk: med · class: execution · HITL · J2]`
Layers: `skills/task-decomposer/SKILL.md` · `skills/orchestrator/references/mode-choice.md` · `skills/orchestrator/references/sprint-bulk-run.md`
Depends-on: T1
Cites: TASK-759

Reducing owner effort is useful only if unresolved decisions stay visible.

**Acceptance:** Clear intake loses redundant prompts while ambiguous requests still reach the owner and retain the same evidence.

## Owner-action checklist

- [ ] Agree to any billable measurement separately. Approve the baseline, sample sizes and acceptance checks at G2.

## Decisions (pre-locked)

- **D1** — Freeze baseline cases before comparing variants. Sequence edits to shared orchestrator files. Keep an optimization only when its quality controls still pass.

## Assumptions

- **A1** — The same model, tools and comparable inputs must be available. Record unavailable measurements explicitly.
- **A2** — Compare first use and reuse separately. A smaller instruction file can postpone a read without saving any tokens.

## Execution Log

The sprint log starts at promotion. This planning document records no execution or sign-off.

## Files Changed

No file changes are attributed to this proposal.

## Retro

At close, compare delivered outcomes, cost per completed task and missed defects with the [quality criteria](../roadmap.md#gates). Record failures, unavailable data and the owner’s decision.
