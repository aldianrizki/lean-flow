---
id: TASK-748
title: "Keep headless quick requests on the tracked route"
type: bug
epic: EPIC-028
priority: P2
size: S
risk: med
autonomy: HITL
class: decision
tier: P
origin: manual
state: ready
depends-on: []
authority: J1
sprint: SPRINT-197
---

# TASK-748 — Keep headless quick requests on the tracked route

## Why

Codex's review of SPRINT-196 T1 (M3): on the demo repo (no task store), headless Claude Code stopped at G1 as fixed, and
after a `claude -p --resume … "approve"` reply it built the request as an untracked quick one-off. mode-choice § Untracked
one-off says the one-off is offered only when the session is attended and never headless. So either a typed reply in a
resumed session counts as attended, and the text should say so, or the headless route must go to `/task-decomposer`
even after a G1 reply. This predates TASK-745 (before the fix the same run built without any reply).

## Done when

- [x] Intake and mode-choice agree on tracked-only headless quick, including resume. Define attended by host
      and match README host claims to INSTALL. ✓ Text review only, SPRINT-197 Log 2026-12-23. Live checks: next box.
- [x] On separate fresh demos, verify initial headless quick, resumed "approve" and a resumed explicit one-off
      request all take the tracked route. Any project write or commit fails, including during setup. ✓ 5 of 5 calls, `docs/work/evidence/TASK-748/proof.md`.
- [x] Negative: the interactive text still offers the untracked one-off with its three options, and an attended pick
      still builds after G1 (independent text review; not observed live, owner waiver 2026-12-28). ✓ Codex and two Claude readers, SPRINT-197 Log 2026-12-28.

## Touches

skills/orchestrator/references/mode-choice.md · skills/orchestrator/SKILL.md · README.md ·
docs/work/evidence/TASK-748/ · CHANGELOG.md

## Assumes


## Tracker

SPRINT-196 T1 Codex review, M3 · `docs/work/evidence/TASK-745/proof.md`
