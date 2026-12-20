---
owner: Maintainer
last_updated: 2026-12-20
status: current
update_trigger: TASK-751 re-opened or the Claude Code lane route changes
---

# TASK-751 — one real boundary clear, no handoff

Date 2026-12-20 · SPRINT-197 T4 · Claude Code 2.1.353 · Sonnet · lean-flow from the checkout (`--plugin-dir`, the
installed `lean-flow@lean-flow` disabled by `--settings`).

Scratch sprint: an orphan-branch worktree of this repo (`.claude/worktrees/s197-t4scratch`, removed afterwards) holding
SPRINT-001 with two members: TASK-001 in `done/` with its `progress` entry in the Log, TASK-002 open in `todo/`.

| Step | What ran | Observed |
|---|---|---|
| Lane A | `claude --bg "<lane brief: start with /lean-flow:prime …>" --permission-mode default` | `Skill(lean-flow:prime)`, then `boundary T1` |
| Coordinator check | `git status --porcelain` (empty), runnable work left (TASK-002), no worker, park or popup | clear allowed |
| Clear | `claude stop 8ef05c28` | stopped |
| Lane B | `claude --bg "<continue brief: every § 2 item, id booking, ceiling, permission mode; no handoff path>"` | `Skill(lean-flow:prime)`, read the sprint file and Log, `next TASK-002 because TASK-001 is already done and TASK-002 … is the first open member in Plan order, with no park or dependency on it` |
| After | `git status --porcelain` | empty: nothing written |

Findings from real input, both already covered by the changed text or its existing rules:
- `claude --bg` refuses an untrusted folder ("Workspace not trusted"); a worktree of a trusted repo is accepted, so a
  lane's worktree must live under the trusted repo (`.claude/worktrees/` does).
- Under `--permission-mode default` the first lane stopped on a permission popup for its `/prime` Skill call; the § 8
  rule held (a lane with a pending popup is not cleared), and the relaunch pre-allowed the read-only tools.

The owner-run branch (`/clear`, then `/prime` and "continue SPRINT-NNN") stays unexercised: attended only (L-344).
