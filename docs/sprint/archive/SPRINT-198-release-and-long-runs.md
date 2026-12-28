---
sprint: 198
slug: release-and-long-runs
owner: Maintainer
last_updated: 2026-12-28
status: closed
gates_signed: G1,G2 @ b3ee4618
plan_commit: e84fca32
close_commit: 05ab54c6
update_trigger: sprint execute/close events
---

# SPRINT-198 — Release what is done and make long runs work

> **Theme:** the finished fixes have not reached installed copies, and the owner wants several sprints to finish while
> they are away. Release first, then let one approved queue of sprints run, without losing rulings or stop rules.

## Goal and measure

[Roadmap R198](../../product/roadmap.md#delivery-sequence)

| Target | Start | How it is measured |
|---|---|---|
| Repeated questions 50% fewer | Unknown (project-l shows 80 raw popup rows, which may include repeats) | Settled questions asked again on the scratch queue run |
| Quality: zero unauthorized writes | 0 in the TASK-748 proof (5 calls) | Project changes compared with the signed scope on the scratch queue run |

At close the Retro records met, missed or inconclusive, and that result sets the next sprint's order. With no start
figure, the question target can only be inconclusive unless a baseline is found.

## Scope

**In:** release check for the finished work · standing rulings kept through a long run · a signed queue of sprints ·
proof of the stop rules.
**Out (deferred):** automatic publication · a new skill, mode name, script or ledger · any change to project-l
(SPRINT-199) · TASK-746, TASK-756.

## Members

- docs/work/todo/TASK-755-qualify-release-candidate.md
- docs/work/todo/TASK-769-keep-standing-rulings.md
- docs/work/todo/TASK-767-run-a-signed-queue.md
- docs/work/todo/TASK-762-verify-overnight-limits.md
- docs/work/in_progress/TASK-770-use-the-new-repository-address.md

## Plan

### T1 — Qualify the integrated release candidate `[size: M · risk: high · class: decision · HITL · J2]`
Layers: `docs/deployment/` · `README.md` · `CHANGELOG.md` · `.claude-plugin/` · `.codex-plugin/` · `.antigravity-plugin/` · `docs/work/evidence/TASK-755/`
Depends-on: none
Cites: TASK-755 · D1 · D3 · `docs/QA.md` · EPIC-028 D1
The current smoke checks leave live routing and repository-wide quality unproven.

**Acceptance:** the owner has a reproducible release or hold recommendation for one exact candidate, with no
unreported failures.

### T2 — Keep the owner's standing rulings through a long run `[size: S · risk: med · class: execution · HITL · J1]`
Layers: `skills/orchestrator/references/sprint-bulk-run.md` · `skills/orchestrator/references/dispatch.md` · `CHANGELOG.md` · `docs/work/evidence/TASK-769/`
Depends-on: none
Cites: TASK-769 · D2
A long run compacts many times, and a ruling held only in conversation can be lost.

**Acceptance:** a ruling given before a compaction is followed after it by the session and one worker.

### T3 — Run a signed queue of sprints in one session `[size: M · risk: high · class: decision · HITL · J2]`
Layers: `skills/orchestrator/SKILL.md` · `skills/orchestrator/references/sprint-bulk-run.md` · `skills/orchestrator/references/night-run.md` · `skills/orchestrator/references/coordinator.md` · `skills/orchestrator/references/sprint-queue.md` · `skills/flow/SKILL.md` · `skills/lean-doc-generator/SKILL.md` · `skills/lean-doc-generator/references/sprint-by-reference.md` · `.claude/CONTEXT.md` · `CHANGELOG.md` · `docs/work/evidence/TASK-767/`
Depends-on: T1
Cites: TASK-767 · D2 · D4 · D5
Lean-flow signs, runs and closes one sprint at a time, so each boundary waits for the owner.

**Acceptance:** on a scratch project the second sprint closes, the first stays visibly open with its parked item, and
nothing runs twice.

### T4 — Verify overnight authority and stop behavior `[size: M · risk: high · class: execution · HITL · J2]`
Layers: `skills/orchestrator/references/night-run.md` · `skills/orchestrator/references/sprint-bulk-run.md` · `evals/` · `docs/work/evidence/TASK-762/`
Depends-on: T1, T3
Cites: TASK-762 · D4
A run may report success while leaving work incomplete.

**Acceptance:** the approved sibling progresses while reserved work stays parked, and every stop reconciles with its
final count.

### T5 — use the new repository address `[size: S · risk: medium · class: execution · AFK · J1]`
Layers: `.claude-plugin/marketplace.json` · `.codex-plugin/plugin.json` · `.antigravity-plugin/plugin.json` · `README.md` · `INSTALL.md` · `GUIDE.md` · `examples/second-session/TRY-IT.md` · `docs/development/setup.md` · `CHANGELOG.md`
Depends-on: none
Cites: TASK-770

**Acceptance:** the member file's boxes hold.

## Owner-action checklist

- [ ] Sign scope and design (G1, G2) before any building.
- [ ] Approve the paid proof runs when G2 sizes them.
- [ ] Publishing needs its own approval: after T1, and again if T2 to T4 ship separately.

## Decisions (pre-locked)

- **D1** — The release check comes first and pins its candidate before T2 to T4 change shipped text, so finished
  fixes do not wait for the long-run work.
- **D2** — Shared files have one order, T1 → T2 → T3 → T4 (`CHANGELOG.md`, `sprint-bulk-run.md`, `night-run.md`).
  A later task stages with `git add -p` and reads `git diff --cached` (L-042).
- **D3** — Review follows `docs/QA.md`; no repository scripts run. A recommendation grants no publish permission.
- **D4** — T2 to T4 share one scratch project: two signed sprints, a delegated worker, a reserved item, an independent
  sibling, a compaction and an interrupted worker. Each box is ticked on its own evidence.
- **D5** — Owner ruling 2026-12-28: a signed queue may start the next independent sprint while an earlier one stays
  open with a parked decision.

## Assumptions

- **A1** — The installed 2.30.5 predates SPRINT-197's text, so proofs load the checkout with `--plugin-dir` and disable
  the installed copy. *Confirm: each tick names the loaded copy.*
- **A2** — A compaction can be triggered in a proof run. *Confirm: T2's G2; otherwise reword or waive (L-344).*
- **A3** — `CONTEXT.md` is at 150 of 150 lines, so T3 adds no net line there. *Confirm: line count at T3's G2.*

## Execution Log

> Lives in [`logs/SPRINT-198-release-and-long-runs.md`](logs/SPRINT-198-release-and-long-runs.md).

## Files Changed

| File | Task | Change (WHY) | Risk | Test |
|------|------|--------------|------|------|
| `skills/orchestrator/references/sprint-queue.md` | T3 | new on-demand reference: signing, order, budget, recovery and stops for a signed queue | High | four live runs, six samples, three review rounds |
| `skills/orchestrator/references/sprint-bulk-run.md` · `dispatch.md` | T2, T3 | standing rulings; worker briefs quote them; queue order replaces the "which sprint" question | Med | ruling changed in the file after compaction, followed |
| `skills/orchestrator/` (SKILL, coordinator, night-run) · `skills/flow/SKILL.md` · `skills/lean-doc-generator/` (SKILL, sprint-by-reference) · `.claude/CONTEXT.md` | T3 | pointers to the queue and its named exceptions | Med | reviews; the queue fired from the ordinary command |
| Four manifests · `README.md` · `INSTALL.md` · `CHANGELOG.md` · `coordinator.md` · `TRY-IT.md` | T1 | v2.31.0 and its review fixes | High | installed runs on Claude Code and Codex |
| Manifests · `README.md` · `INSTALL.md` · `GUIDE.md` · `TRY-IT.md` · `docs/development/setup.md` | T5 | the repository's new address, published as v2.31.1 | Med | clean install from the new address |

## Retro

**Goal:** repeated questions, **inconclusive**: no settled question was asked again in the live runs, but there was no start figure. Zero
unauthorized writes, **met** on the scratch project: in all eleven runs every changed file was in the signed scope or was sprint bookkeeping.
Next sprint's order stays: SPRINT-199 measures both on real work.

**Retrieval check:** L-346 kept T3 to additions and pointers, with no moved rules. L-344 kept the proofs automatic. No contradiction found.

**Cost:** about US$11.0 of 15 reported for Claude runs, plus roughly US$1.2 for four killed starts. T3 took three review rounds, one past the
cap, approved by the owner. 5 of 5 members delivered.

**Worked**
- Reading the sessions' tool calls, not their reports, showed rulings followed from memory and a missing exit line.
- Changing the ruling in the file after compaction told reading from remembering in one run.
- The patch was built from the published tag, so unfinished queue text could not ship with it.

**Friction**
- A separate exit line for a dead session was skipped twice; merged into a line sessions already wrote, it appeared at once (L-347).
- The first full Codex release review timed out and had to be split in two.
- The repository's rename was noticed only through a push message, after v2.31.0 had shipped with the old address.

**Limits:** three late wording edits were not reviewed; they go to the v2.32.0 review. Runs lasted minutes on one small project with one model.
The old GitHub account name was still unregistered at close; the owner said they would reserve it.

**Pattern candidate:** L-347, count 1.

**Buckets routed:** Shipped → CHANGELOG v2.31.0, v2.31.1 and `## Unreleased`. Tech debt → none new. Follow-ups → none new: hours-long proof is
TASK-768 in SPRINT-199. Learnings → L-347.
