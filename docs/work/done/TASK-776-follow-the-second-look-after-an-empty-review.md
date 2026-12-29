---
id: TASK-776
title: "Limit the second look after an empty review to high-consequence changes"
type: feature
priority: P2
size: S
risk: med
autonomy: HITL
class: execution
tier: P
authority: J2
origin: close-retro
sprint: SPRINT-207
state: ready
depends-on: []
---

# TASK-776 — Limit the second look after an empty review to high-consequence changes

## Why

`review-scoping.md` § Adversarial floor asks for a second look whenever a reviewer finds nothing. In SPRINT-204 it was skipped in 3 of 3 feature runs. A rule that nobody follows gives a false sense of safety.

## Done when

- [x] The first review of a diff that finds nothing gets one second look when the change is `governance:high`, falls in any named material class except an ordinary behaviour change (auth or permission, input validation, data write or migration, API contract, integration, deployment, security surface, financial or business calculation), touches secrets or data exposure, or gets the full `/code-review`. An unclear case counts as covered. The ruling and the cases are recorded in one place. ✓ judged by reading: both readers on the covered and uncovered cases; the list is in `review-scoping.md` § Adversarial floor
- [x] The text the session reads when it sends a reviewer states the rule at that point, and a run whose reviewer finds nothing on a covered change shows the second look in its transcript. If no review in this sprint is both covered and empty, one is observed on a small scratch change. ✓ text by both readers; live run on a scratch billing change, 2026-12-29: empty first review, then one second look (transcript agent-ad495b31a9872fb15)
- [x] Negative: a review with findings, or an ordinary small behaviour change, gets no second look. The rule adds none to `/security-review`, draft reviews or the re-review after a fix, and removes no review that another rule requires. A test-touching change without a second look still gets the untested-branch and boundary check, in its first review. ✓ judged by reading: both readers; the live run sent no third look

## Touches

`skills/orchestrator/SKILL.md` · `skills/orchestrator/references/review-scoping.md` · `packs/verification.md` · `CHANGELOG.md`

## Assumes

- The cost of a second look is not measured. A first look cost 19,000 to 44,000 weighted tokens on a small change (SPRINT-204).
- Owner ruling, 2026-12-29 popup, "Only high-consequence (Recommended)": "Second look only when the change has high governance or high behaviour consequence, or touches auth, secrets or data. The orchestrator says so at the point where it sends the reviewer. Keeps it where a miss hurts and avoids the extra cost on small work."

## Tracker

SPRINT-205 design, owner ruling at G2: "Approve, gap separate (Recommended)".
