---
id: TASK-753
title: "Remove doc drift in GUIDE.md and the second-session TRY-IT"
type: debt
priority: P3
size: S
risk: low
autonomy: AFK
class: execution
tier: X
authority: J1
origin: decomposer
state: ready
depends-on: []
sprint: SPRINT-197
---

# TASK-753 — Remove doc drift in GUIDE.md and the second-session TRY-IT

## Why

TD-327: GUIDE.md repeats the template count (34 core + 2 non-core = 36) and no count check reads it. TD-337: the
second-session TRY-IT still marks two hosts "unconfirmed pending TASK-744" after TASK-744 closed.

## Done when

- [x] GUIDE.md no longer states the template count (delete over add); the count check is unchanged and gains no new leg. ✓ GUIDE.md template line lists the templates with no figure; grep '36 total|34 canonical' GUIDE.md: 0 (Codex build, coordinator read)
- [x] TRY-IT's wording for both hosts agrees with INSTALL's ("no installable release found", "unverified"); TD-337 closes here. ✓ TRY-IT lines: DeepSeek Harness 'not yet observed: no installable release found', Deep Code CLI 'not installed; unverified', matching INSTALL; grep 'pending TASK-744': 0
- [x] Negative: the count-claims check still passes on CLAUDE.md, overview.md and README.md, and still fails on a seeded ✓ check-count-claims.sh .: 11 PASS 0 FAIL; run-count-claims-fixtures.sh all green; seeded 35 on CLAUDE.md and overview.md each FAIL tmpl-core by name, restored by hash
      wrong count there.

## Touches

The user guide's repo-layout tree · the second-session example's TRY-IT page

## Assumes

- none

## Tracker

TD-327 · TD-337 · SPRINT-197 plan
