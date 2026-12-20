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

- [ ] The lane brief delegates the whole sprint. At a task boundary with no dispatched worker in flight or held and no
      park waiting on a live worker, the lane's context is cleared (coordinator: stop + relaunch; owner-run: /clear) and
      the next session picks the next open member from the sprint record, with no /handoff. The relaunch brief carries or
      cites every lane-brief item (gate records, id-booking ranges, permission mode, work rule).
- [ ] /handoff stays the route for a mid-task stop, uncommitted state or a held worker; the token ceiling stays as the
      mid-task guard; the sprint-bulk runtime's exit pass and a boundary clear agree.
- [ ] /prime runs in every fresh session (launch, rotation, clear); an adopted session that already primed this repo skips it.
- [ ] Every shipped text that states the old rule agrees (coordinator brief and rotation, /flow continuity, /handoff intro
      and when-to-use, sprint-bulk runtime), so an installer gets the rule from the skills alone; this repo's CONTEXT
      Streams line follows, net-zero in lines (CONTEXT is at its cap).
- [ ] Exercised on one real coordinator rotation in a scratch repo: a `claude --bg` relaunch with no handoff path; the
      fresh lane primes and reports the correct next member. The owner-run /clear branch stays unexercised (attended-only, L-344).
- [ ] Negative: a lane mid-task, with uncommitted work or a held worker, is never cleared without a /handoff, and a
      relaunched brief never claims a new gate sign-off.

## Touches

skills/orchestrator/references/coordinator.md · skills/orchestrator/references/sprint-bulk-run.md § Runtime ·
skills/flow/SKILL.md · skills/handoff/SKILL.md · .claude/CONTEXT.md · docs/work/evidence/TASK-751/ · CHANGELOG.md

## Assumes

- **settled (G2 2026-12-20):** Claude Code 2.1.353 still supports `claude stop` / `claude --bg` as coordinator § 8 records (`claude --help` lists `--bg`, `attach`, `logs`, `stop`, `agents`).

## Tracker

Owner rulings R2 + R3 (2026-12-19) · SPRINT-197 plan
