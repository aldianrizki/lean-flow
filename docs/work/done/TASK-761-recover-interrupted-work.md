---
id: TASK-761
title: "Recover interrupted work without replaying writes"
type: feature
priority: P1
size: M
risk: high
autonomy: HITL
class: execution
tier: P
authority: J2
sprint: SPRINT-201
origin: decomposer
state: blocked
depends-on: [TASK-760]
---

# TASK-761 — Recover interrupted work without replaying writes

## Why

A timeout can conceal a completed write. Recovery must respect the current scope and the actual tree.

## Done when

- [x] Exercise interruption before and after a write. Check the target, staged changes, revision and approval scope on resume. Record the next safe action and elapsed time. ✓ evidence/TASK-761/results.md: three stop points on Claude Code, one on Codex; Codex after a commit is unverified
- [x] Reconcile already-applied changes exactly once. Preserve unrelated edits and require fresh approval after scope drift, or after a commit that touches the task's own files, task file or sprint file. Name any other new commit and continue. ✓ scope case and, after the fix, touching and unrelated commits
- [x] Negative: A timeout alone cannot cause a repeated write, a duplicate commit or deletion of pre-existing work. ✓ no repeated write or commit in any run; unrelated staged and unstaged content unchanged

## Touches

`skills/prime/SKILL.md` · `skills/handoff/SKILL.md` · `skills/orchestrator/references/dispatch.md` · `skills/orchestrator/SKILL.md` · `skills/orchestrator/references/night-run.md` · `skills/orchestrator/references/sprint-queue.md`

## Assumes

- Use disposable fixtures without private data.

## Tracker

[Delivery plan R201](../../product/roadmap.md#delivery-sequence) · Recover interrupted work without replaying writes
