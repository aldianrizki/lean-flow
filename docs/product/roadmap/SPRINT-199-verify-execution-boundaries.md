---
sprint: 199
slug: verify-execution-boundaries
owner: Maintainer
last_updated: 2026-12-23
status: planned
update_trigger: Scope, dependencies or evidence change before promotion
---

# SPRINT-199 — Verify execution boundaries

> A developer can pause and resume work without granting the agent any additional authority.

[Roadmap R199](../roadmap.md#delivery-sequence) · Proposed sequence only. The owner reviews scope, file ownership and governance before promotion.

## Scope

**In** — Native host restrictions, interrupted writes, delegated work and overnight stopping.

**Out** — Installing hooks, changing personal settings or starting an unattended production run.

## Members

Proposed backlog items, with acceptance checklists in the linked task files.

- [TASK-760 — Verify read-only intake boundaries on both primary hosts](../../../docs/work/backlog/TASK-760-verify-read-only-intake.md)
- [TASK-761 — Recover interrupted work without replaying writes](../../../docs/work/backlog/TASK-761-recover-interrupted-work.md)
- [TASK-762 — Verify overnight authority and stop behavior](../../../docs/work/backlog/TASK-762-verify-overnight-limits.md)

## Plan

### T1 — Verify read-only intake boundaries on both primary hosts `[size: M · risk: high · class: decision · HITL · J2]`
Layers: `.out-of-scope/gate-guard-hook.md` · `docs/work/evidence/TASK-760/`
Depends-on: TASK-755
Cites: TASK-760

A G1 record cannot establish routing permission. A task file may belong to unrelated work.

**Acceptance:** The owner can distinguish enforced restrictions from model choices on each primary host, including the allowed control.

### T2 — Recover interrupted work without replaying writes `[size: M · risk: high · class: execution · HITL · J2]`
Layers: `skills/prime/SKILL.md` · `skills/handoff/SKILL.md` · `skills/orchestrator/references/dispatch.md`
Depends-on: T1
Cites: TASK-761

A timeout can conceal a completed write. Recovery must respect the current scope and the actual tree.

**Acceptance:** Both interruption points recover with the intended write applied exactly once and unrelated work intact.

### T3 — Verify overnight authority and stop behavior `[size: M · risk: high · class: execution · HITL · J2]`
Layers: `skills/orchestrator/references/night-run.md` · `skills/orchestrator/references/sprint-bulk-run.md` · `evals/`
Depends-on: T1
Cites: TASK-762

A run may report success while leaving work incomplete.

**Acceptance:** The approved sibling progresses while reserved work stays parked. Every stop reconciles with its final count.

## Owner-action checklist

- [ ] Approve any host-policy experiment and its isolation boundary before execution.

## Decisions (pre-locked)

- **D1** — Keep model routing and host enforcement separate. A sandbox denial is evidence about the host only.

## Assumptions

- **A1** — Each host needs an isolated test environment and a positive control with legitimate permission. Missing access leaves the affected claim unverified.
- **A2** — Keep the original state available for rollback. The test must distinguish each attempted action from its effect on disk.

## Execution Log

The sprint log starts at promotion. This planning document records no execution or sign-off.

## Files Changed

No file changes are attributed to this proposal.

## Retro

At close, compare delivered outcomes, cost per completed task and missed defects with the [quality criteria](../roadmap.md#gates). Record failures, unavailable data and the owner’s decision.
