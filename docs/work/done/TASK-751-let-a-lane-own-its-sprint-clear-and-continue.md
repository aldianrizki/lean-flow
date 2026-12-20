---
id: TASK-751
title: "Let a lane own its sprint: clear and continue at task boundaries, prime only a fresh session"
type: feature
priority: P1
size: M
risk: med
autonomy: HITL
class: decision
tier: P
authority: J2
origin: decomposer
state: ready
depends-on: []
sprint: SPRINT-197
---

# TASK-751 — Let a lane own its sprint: clear and continue at task boundaries, prime only a fresh session

## Why

Owner rulings (2026-12-19): a lane is delegated a whole sprint, not single tasks; at a task boundary its context is
cleared and it continues with the next member from the sprint record (sprint file, Execution Log, task files) instead of
writing a /handoff each time; only a fresh session runs /prime, and an adopted session that already primed skips it.
Lanes ran ~480k-token sessions, and today's rotation needs a /handoff even where the sprint record already holds the state.

## Done when

- [x] The lane brief delegates the whole sprint. At a task boundary with no dispatched worker in flight or held and no ✓ coordinator § 2 sprint delegation + § 8 boundary clear (runnable work left, clean worktree, no worker, live-worker park or pending popup), relaunch brief cites every § 2 item + id booking + permission mode, no handoff; Codex review CLEAR after one retry
      park waiting on a live worker, the lane's context is cleared (coordinator: stop + relaunch; owner-run: /clear) and
      the next session picks the next open member from the sprint record, with no /handoff. The relaunch brief carries or
      cites every lane-brief item (gate records, id-booking ranges, permission mode, work rule).
- [x] /handoff stays the route for a mid-task stop, uncommitted state or a held worker; the token ceiling stays as the ✓ § 8 mid-task rotation keeps /handoff for mid-task, uncommitted state or a held worker; ceiling stays the mid-task guard; with no runnable work the Runtime step 5 exit pass applies, /handoff included
      mid-task guard; the sprint-bulk runtime's exit pass and a boundary clear agree.
- [x] /prime runs in every fresh session (launch, rotation, clear); an adopted session that already primed this repo skips it. ✓ coordinator § 2: every fresh session (launch, rotation, clear) runs /prime; an adopted session that already primed skips it
- [x] Every shipped text that states the old rule agrees (coordinator brief and rotation, /flow continuity, /handoff intro ✓ census (two selectors) found coordinator, flow, handoff, CONTEXT; all updated plus sprint-bulk-run step 4; CONTEXT Streams line one-for-one, 150 lines
      and when-to-use, sprint-bulk runtime), so an installer gets the rule from the skills alone; this repo's CONTEXT
      Streams line follows, net-zero in lines (CONTEXT is at its cap).
- [x] Exercised on one real coordinator rotation in a scratch repo: a `claude --bg` relaunch with no handoff path; the ✓ evidence/TASK-751/rotation-proof.md: claude --bg lane A primed + boundary T1, clean check, claude stop, lane B relaunched with no handoff path primed and named TASK-002; owner-run /clear branch unexercised (L-344)
      fresh lane primes and reports the correct next member. The owner-run /clear branch stays unexercised (attended-only, L-344).
- [x] Negative: a lane mid-task, with uncommitted work or a held worker, is never cleared without a /handoff, and a ✓ § 8 eligibility excludes mid-task, uncommitted state, held worker and pending popup (those take /handoff); new brief cites original gate records, never a new sign-off; Codex round 2 CLEAR
      relaunched brief never claims a new gate sign-off.

## Touches

skills/orchestrator/references/coordinator.md · skills/orchestrator/references/sprint-bulk-run.md § Runtime ·
skills/flow/SKILL.md · skills/handoff/SKILL.md · .claude/CONTEXT.md · docs/work/evidence/TASK-751/ · CHANGELOG.md

## Assumes

- **settled (G2 2026-12-20):** Claude Code 2.1.353 still supports `claude stop` / `claude --bg` as coordinator § 8 records (`claude --help` lists `--bg`, `attach`, `logs`, `stop`, `agents`).

## Tracker

Owner rulings R2 + R3 (2026-12-19) · SPRINT-197 plan
