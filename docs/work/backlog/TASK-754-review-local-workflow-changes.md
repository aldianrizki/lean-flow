---
id: TASK-754
title: "Review the local workflow changes against the approved behavior"
type: feature
priority: P0
size: M
risk: high
autonomy: HITL
class: decision
tier: P
authority: J2
origin: decomposer
state: ready
depends-on: []
---

# TASK-754 — Review the local workflow changes against the approved behavior

## Why

Review the routing candidate alone. Hold compression, design extraction, the combined quick prompt and the subject shortcut for R198 after TASK-756. A review needs a bounded diff and an explicit owner for every changed path.

## Done when

- [ ] Map each local change against b7c401db to approved scope, park unrelated edits, and obtain independent Standards and Spec findings on the exact candidate.
- [ ] Verify the original commit editing rules remain intact and check G1 evidence on real commits. Verify preserved facts and trailers, the quick approval sequence, G2 reachability and unchanged sprint records.
- [ ] Negative: A missing design reference, altered approval, dropped qualifier or weakened review must block acceptance.

## Touches

`skills/orchestrator/SKILL.md` · `skills/orchestrator/references/mode-choice.md` · `README.md` · `CHANGELOG.md` · `docs/work/evidence/TASK-754/`

## Assumes

- Obtain a scope decision before including work outside the frozen sprint.

## Tracker

[Delivery plan R197](../../product/roadmap.md#delivery-sequence) · Review the local workflow changes against the approved behavior
