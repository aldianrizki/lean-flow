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

The local refactor spans more files than the signed routing fix. A review needs a bounded diff and an explicit owner for every changed path.

## Done when

- [ ] Map each local change against b7c401db to approved scope, park unrelated edits, and obtain independent Standards and Spec findings on the exact candidate.
- [ ] Exercise English subjects, bodies, mixed text and G1 evidence on real commits. Verify preserved facts and trailers, the quick approval sequence, G2 reachability and unchanged sprint records.
- [ ] Negative: A missing design reference, altered approval, dropped qualifier or weakened review must block acceptance.

## Touches

`skills/orchestrator/` · `skills/humanizer/` · `README.md` · `CHANGELOG.md` · `scripts/lib/prose-density-baseline.txt`

## Assumes

- Obtain a scope decision before including work outside the frozen sprint.

## Tracker

[Delivery plan R197](../../product/roadmap.md#delivery-sequence) · Review the local workflow changes against the approved behavior
