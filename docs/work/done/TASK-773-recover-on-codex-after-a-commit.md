---
id: TASK-773
title: "Recover on Codex after a commit"
type: feature
priority: P2
size: S
risk: medium
autonomy: HITL
class: decision
tier: P
authority: J2
sprint: SPRINT-204
origin: close-retro
state: ready
depends-on: []
---

# TASK-773 — Recover on Codex after a commit

## Why

SPRINT-201 could not test Codex after an interrupted commit: its `workspace-write` sandbox blocks writes to `.git` on the test computer. Its one resume without a named mode stopped safely but did not continue the work.

## Done when

- [x] In a scratch project, a Codex run that names its mode is stopped after the edit and, if commits are possible, after the commit. The change ends up applied and committed once. ✓ `evidence/TASK-773/results.md` § Codex: stopped after the edit, committed by the owner, one commit in history
- [x] A read-only Claude Code session resumed with its flags repeated still blocks the edit, the shell write and the commit. ✓ same file § Claude Code: refused or not offered in all four calls
- [x] Negative: no wider sandbox is used without the owner's explicit choice, and a blocked commit is reported, never worked around. ✓ five calls in four session records show `workspace-write` with approval `never`; the refused commit and move were reported

## Touches

`docs/work/evidence/TASK-773/`

## Assumes

- May a scratch Codex run use a policy that lets it commit, or does the owner make the commit? **settled (owner popup 2026-12-29):** the owner makes the commit; the sandbox stays as it is.

## Tracker

SPRINT-201 Retro · evidence/TASK-760 and TASK-761
