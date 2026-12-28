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
sprint: SPRINT-197
gates_signed: G1,G2 @ 2026-12-28
---

# TASK-754 — Review the local workflow changes against the approved behavior

## Why

The local refactor spans more files than the signed routing fix. A review needs a bounded diff and an explicit owner for every changed path.

## Done when

- [x] Map each local change against b7c401db to approved scope, park unrelated edits, and obtain independent Standards and Spec findings on the exact candidate. ✓ Log 2026-12-28: change groups, final candidate `51cb56e0`; Claude reader CLEAR, Codex one medium, fixed and rechecked by Claude only (owner accepted).
- [x] Exercise English subjects, bodies, mixed text and G1 evidence on real commits. Verify preserved facts and trailers, the quick approval sequence, G2 reachability and unchanged sprint records. ✓ Log 2026-12-28, round 2: commit messages with all three catalogs (run before the rebuild, which kept the same rules). Approval sequence and G2 load path: final readers. Headless: TASK-748 proof.
- [x] Negative: A missing design reference, altered approval, dropped qualifier or weakened review must block acceptance. ✓ Seeded check on the rebuilt text: 4 of 4 caught, BLOCK. The missing design reference was caught in the first check.

## Touches

`skills/orchestrator/` · `skills/humanizer/` · `README.md` · `CHANGELOG.md` · `scripts/lib/prose-density-baseline.txt`

## Assumes

- Obtain a scope decision before including work outside the frozen sprint.

## Tracker

Delivery plan R197 · Review the local workflow changes against the approved behavior
