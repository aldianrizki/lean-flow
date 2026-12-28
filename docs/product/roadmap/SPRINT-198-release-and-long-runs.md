---
sprint: 198
slug: release-and-long-runs
owner: Maintainer
last_updated: 2026-12-28
status: planned
update_trigger: Scope, dependencies or evidence change before promotion
---

# SPRINT-198 — Release what is done and make long runs work

> **Promoted 2026-12-28.** [Active Plan](../../sprint/SPRINT-198-release-and-long-runs.md). The text below is the earlier proposal, kept as history.

> The finished fixes reach installed copies, and one approved queue of sprints can run without the owner standing by.

[Roadmap R198](../roadmap.md#delivery-sequence) · Proposed sequence only. The owner reviews scope, file ownership and governance before promotion.

## Goal and measure

| Target | Start | How it is measured |
|---|---|---|
| Repeated questions 50% fewer · quality: no unauthorized writes | Questions: unknown (project-l shows 80 raw popup rows, which may repeat). Unauthorized writes: 0 of 5 in the TASK-748 proof | Questions and writes counted on the scratch queue run |

At close the Retro records met, missed or inconclusive, and that result sets the next sprint's order.

## Scope

**In** — Release check for the finished work, a signed queue of sprints, and proof of the stop rules.

**Out** — Automatic publication, a new skill, mode or script, and any change to project-l.

## Members

- [TASK-755 — Qualify the integrated release candidate](../../../docs/work/in_progress/TASK-755-qualify-release-candidate.md)
- [TASK-767 — Run a signed queue of sprints in one session](../../../docs/work/todo/TASK-767-run-a-signed-queue.md)
- [TASK-769 — Keep the owner's standing rulings through a long run](../../../docs/work/todo/TASK-769-keep-standing-rulings.md)
- [TASK-762 — Verify overnight authority and stop behavior](../../../docs/work/todo/TASK-762-verify-overnight-limits.md)

## Plan

### T1 — Qualify the integrated release candidate `[size: M · risk: high · class: decision · HITL · J2]`
Layers: `docs/deployment/` · `README.md` · `CHANGELOG.md` · `.claude-plugin/` · `.codex-plugin/` · `.antigravity-plugin/` · `scripts/` · `evals/`
Depends-on: none
Cites: TASK-755

The current smoke checks leave live routing and repository-wide quality unproven.

**Acceptance:** The owner has a reproducible release or hold recommendation for the exact candidate, with no unreported failures.

### T2 — Run a signed queue of sprints in one session
Depends-on: T1
Cites: TASK-767

The owner's project-l run finished about nine sprints while they were away. Lean-flow signs and runs one sprint at a time.

**Acceptance:** On a scratch project the second sprint closes, the first stays visibly open with its parked item, and nothing runs twice.

### T4 — Keep the owner's standing rulings through a long run
Depends-on: none
Cites: TASK-769

**Acceptance:** A ruling given before a compaction is followed after it by the session and one worker.

### T3 — Verify overnight authority and stop behavior `[size: M · risk: high · class: execution · HITL · J2]`
Layers: `skills/orchestrator/references/night-run.md` · `skills/orchestrator/references/sprint-bulk-run.md` · `evals/`
Depends-on: T2
Cites: TASK-762

A run may report success while leaving work incomplete.

**Acceptance:** The approved sibling progresses while reserved work stays parked. Every stop reconciles with its final count.

## Owner-action checklist

- [ ] Sign scope and design at promote. Publishing needs its own approval, once after T1 and again if T2 and T3 ship separately.

## Decisions (pre-locked)

- **D1** — The release check comes first, so finished fixes do not wait for the long-run work.
- **D2** — T2 and T3 share the run rules, so they build in order and share one scratch proof.

## Execution Log

The sprint log starts at promotion. This planning document records no execution or sign-off.
