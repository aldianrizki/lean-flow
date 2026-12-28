---
sprint: 200
slug: fix-the-biggest-waste
owner: Maintainer
last_updated: 2026-12-28
status: planned
update_trigger: Scope, dependencies or evidence change before promotion
---

# SPRINT-200 — Fix the biggest measured waste

> Developers spend less time restating context and past decisions while retaining the same evidence of approval and review.

[Roadmap R200](../roadmap.md#delivery-sequence) · Proposed sequence only. The owner reviews scope, file ownership and governance before promotion.

## Goal and measure

| Target | Start | How it is measured |
|---|---|---|
| Tokens per delivered task 30% lower · administrative time 30% lower | Set by SPRINT-199 | The same script and cases as SPRINT-199 |

At close the Retro records met, missed or inconclusive, and that result sets the next sprint's order.

## Scope

**In** — The candidate below that SPRINT-199 shows to be the largest waste, or a new one if the numbers point elsewhere (for example worker model or job size). Also trim the always-loaded files back to the size guide, with independent review (CLAUDE.md 82/80 lines, about 11,173/11,021 tokens).

**Out** — Dropping mandatory evidence or running the direct CLI comparison early.

## Members

Proposed backlog items, with acceptance checklists in the linked task files.

- [TASK-757 — Reduce repeated review reads without losing findings](../../../docs/work/backlog/TASK-757-trim-review-context.md)
- [TASK-758 — Reuse valid context without losing resume state](../../../docs/work/backlog/TASK-758-reuse-fresh-session-context.md)
- [TASK-759 — Remove repeated questions and duplicate summaries](../../../docs/work/backlog/TASK-759-remove-repeat-intake-work.md)

## Plan

### T1 — Reduce repeated review reads without losing findings `[size: M · risk: high · class: execution · HITL · J2]`
Layers: `skills/orchestrator/references/review-scoping.md` · `skills/orchestrator/references/dispatch.md`
Depends-on: TASK-756
Cites: TASK-757

Successive reviews can reread unchanged material, but prior reviews caught real sibling drift.

**Acceptance:** A narrower review catches the same defects with less input, or the original review stays in use.

### T2 — Reuse valid context without losing resume state `[size: M · risk: med · class: execution · HITL · J2]`
Layers: `skills/prime/SKILL.md` · `skills/orchestrator/SKILL.md` · `examples/second-session/`
Depends-on: TASK-756
Cites: TASK-758

Repeated context reads cost time, while stale context can trigger the wrong edit.

**Acceptance:** A fresh session recovers the same four facts without trusting stale state, or the prior context policy stays in force.

### T3 — Remove repeated questions and duplicate summaries `[size: M · risk: med · class: execution · HITL · J2]`
Layers: `skills/task-decomposer/SKILL.md` · `skills/orchestrator/references/mode-choice.md` · `skills/orchestrator/references/sprint-bulk-run.md`
Depends-on: TASK-756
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
