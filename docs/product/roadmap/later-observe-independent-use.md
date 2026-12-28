---
sprint: unscheduled
slug: observe-independent-use
epic: EPIC-028
owner: Maintainer
last_updated: 2026-12-28
status: planned
update_trigger: Scope, dependencies or evidence change before promotion
---

# Later — Observe independent use

> Developers outside the project can install the published fixes, finish their own tasks and decide whether to use the workflow again.

[Roadmap L1](../roadmap.md#delivery-sequence) · Unscheduled until the owner has willing participants (owner ruling 2026-12-28). The owner reviews scope, file ownership and governance before promotion.

## Scope

**In** — The first observed install, three completed tasks in total and one follow-up per participant.

**Out** — Recruitment without permission, identifying details, broader host certification and feature expansion.

## Members

Proposed backlog items, with acceptance checklists in the linked task files.

- [TASK-763 — Observe three outside developers completing real tasks](../../../docs/work/backlog/TASK-763-observe-outside-developers.md)
- [TASK-764 — Measure voluntary reuse at day seven](../../../docs/work/backlog/TASK-764-measure-day-seven-reuse.md)

## Plan

### T1 — Observe three outside developers completing real tasks `[size: M · risk: med · class: execution · HITL · J2]`
Layers: `docs/research/outside-developer-trials.md` · `docs/work/evidence/TASK-763/`
Depends-on: TASK-755
Cites: TASK-763 · EPIC-028

Owner-only results do not show whether another developer can install and finish a task.

**Acceptance:** Three independent completions and the disposition of every blocker are available in a redacted record.

### T2 — Measure voluntary reuse at day seven `[size: S · risk: med · class: decision · HITL · J2]`
Layers: `docs/research/outside-developer-trials.md` · `docs/work/evidence/TASK-764/`
Depends-on: TASK-755
Cites: TASK-764 · EPIC-028

Completing a first task does not establish independent reuse.

**Acceptance:** The owner can decide the next iteration from the same cohort’s voluntary second uses and missing responses.

## Owner-action checklist

- [ ] Authorize publication and confirm the installed release includes the fixes. Identify consenting participants and authorize contact separately.

## Decisions (pre-locked)

- **D1** — Start with one participant. A participant’s first completion starts their own seven-day interval, even while other trials continue. Keep raw code and private transcripts out of the record.

## Assumptions

- **A1** — The intended mix from EPIC-028 is a frequent Claude Code user, a Superpowers user and a developer on another host. Resolve any unavailable host before counting its trial.
- **A2** — This work covers the trial and reuse conditions only. TASK-746 retains the separate host-matrix obligation.

## Execution Log

The sprint log starts at promotion. This planning document records no execution or sign-off.

## Files Changed

No file changes are attributed to this proposal.

## Retro

At close, compare delivered outcomes, cost per completed task and missed defects with the [quality criteria](../roadmap.md#gates). Record failures, unavailable data and the owner’s decision.
