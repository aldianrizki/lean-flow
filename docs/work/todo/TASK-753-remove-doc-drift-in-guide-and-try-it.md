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

- [ ] GUIDE.md no longer states the template count (delete over add); the count check is unchanged and gains no new leg.
- [ ] TRY-IT's wording for both hosts agrees with INSTALL's ("no installable release found", "unverified"); TD-337 closes here.
- [ ] Negative: the count-claims check still passes on CLAUDE.md, overview.md and README.md, and still fails on a seeded
      wrong count there.

## Touches

The user guide's repo-layout tree · the second-session example's TRY-IT page

## Assumes

- none

## Tracker

TD-327 · TD-337 · SPRINT-197 plan
