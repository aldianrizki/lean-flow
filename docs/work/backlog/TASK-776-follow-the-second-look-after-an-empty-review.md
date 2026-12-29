---
id: TASK-776
title: "Follow the second look after an empty review, or change the rule"
type: feature
priority: P2
size: S
risk: med
autonomy: HITL
class: decision
tier: P
authority: J2
origin: close-retro
state: needs-info
depends-on: []
---

# TASK-776 — Follow the second look after an empty review, or change the rule

## Why

`review-scoping.md` § Adversarial floor asks for a second look whenever a reviewer finds nothing. In SPRINT-204 it was skipped in 3 of 3 feature runs. A rule that nobody follows gives a false sense of safety.

## Done when

- [ ] The owner has chosen: keep the rule for every review, or limit it to named cases. The choice is recorded.
- [ ] The text the session reads when it sends a reviewer states the chosen rule at that point, and a run whose reviewer finds nothing on a covered change shows the second look in its transcript.
- [ ] Negative: a review with findings, or one outside the chosen cases, does not get a second look, and no other review rule becomes weaker.

## Touches

`skills/orchestrator/SKILL.md` · `skills/orchestrator/references/review-scoping.md`

## Assumes

- The cost of a second look is not measured. A first look cost 19,000 to 44,000 weighted tokens on a small change (SPRINT-204).
- **open:** keep the rule for every review, or only for some changes?

## Tracker

SPRINT-205 design, owner ruling at G2: "Approve, gap separate (Recommended)".
