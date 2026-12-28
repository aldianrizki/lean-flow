---
sprint: 197
slug: stabilize-the-release
owner: Maintainer
last_updated: 2026-12-23
status: planned
update_trigger: Scope, dependencies or evidence change before promotion
---

# SPRINT-197 — Stabilize the release

> **Closed 2026-12-28.** [Final record](../../sprint/archive/SPRINT-197-less-friction-in-the-loop.md). T7 (TASK-754) was added and delivered; T8 (TASK-755) moved to SPRINT-198.
> The text below is the earlier proposal, kept as history.

> A developer can install a reviewed build and recover the approved scope.

[Roadmap R197](../roadmap.md#delivery-sequence) · [The active Plan](../../sprint/archive/SPRINT-197-less-friction-in-the-loop.md) retains T1–T6. T7 and T8 below are proposed additions only. An owner-approved scope change and renewed G2 are required before adding them.

## Scope

**In** — TASK-748 routing proof, independent review of the unmerged work and release qualification.

**Out** — Unapproved sprint expansion, automatic publication and unrelated cleanup.

## Members

Proposed backlog items, with acceptance checklists in the linked task files.

- [TASK-754 — Review the local workflow changes against the approved behavior](../../../docs/work/done/TASK-754-review-local-workflow-changes.md)
- [TASK-755 — Qualify the integrated release candidate](../../../docs/work/in_progress/TASK-755-qualify-release-candidate.md)

## Plan

### T7 — Review the local workflow changes against the approved behavior `[size: M · risk: high · class: decision · HITL · J2]`
Layers: `skills/orchestrator/` · `skills/humanizer/` · `README.md` · `CHANGELOG.md` · `scripts/lib/prose-density-baseline.txt`
Depends-on: none
Cites: TASK-754

The local refactor spans more files than the signed routing fix. A review needs a bounded diff and an explicit owner for every changed path.

**Acceptance:** An independent reviewer can trace every proposed change to authorized scope, an exercised case and a recorded disposition.

### T8 — Qualify the integrated release candidate `[size: M · risk: high · class: decision · HITL · J2]`
Layers: `docs/deployment/` · `README.md` · `CHANGELOG.md` · `.claude-plugin/` · `.codex-plugin/` · `.antigravity-plugin/` · `scripts/` · `evals/`
Depends-on: T1, T7
Cites: TASK-755

The current smoke checks leave live routing and repository-wide quality unproven.

**Acceptance:** The owner has a reproducible release or hold recommendation for the exact candidate, with no unreported failures.

## Owner-action checklist

- [ ] Approve a scope change and reconfirm G2 before adding members. Resolve the EPIC-028 D1 release freeze and the sprint D6 minor decision before publishing.

## Decisions (pre-locked)

- **D1** — The active plan remains authoritative. Resolve ownership of any extra changes before integration. If additions are declined, isolate them from this candidate and schedule them later.

## Assumptions

- **A1** — The four-case live trial requires an enforceable US$2 total cap. A tool that merely estimates spend is insufficient.
- **A2** — TASK-748 covers three headless cases and the interactive control. The two proposed items cover review and release readiness.

## Execution Log

The [existing execution log](../../sprint/archive/logs/SPRINT-197-less-friction-in-the-loop.md) remains authoritative.

## Files Changed

No file changes are attributed to this proposal.

## Retro

At close, compare delivered outcomes, cost per completed task and missed defects with the [quality criteria](../roadmap.md#gates). Record failures, unavailable data and the owner’s decision.
