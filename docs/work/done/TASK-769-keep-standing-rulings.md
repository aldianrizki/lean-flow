---
id: TASK-769
title: "Keep the owner's standing rulings through a long run"
type: feature
priority: P1
size: S
risk: med
autonomy: HITL
class: execution
tier: P
authority: J1
origin: decomposer
state: ready
depends-on: []
sprint: SPRINT-198
---

# TASK-769 — Keep the owner's standing rulings through a long run

## Why

A long run compacts many times (project-l: 60 in 6 days). A ruling that lives only in the conversation can be lost or remembered wrongly.
ADR-053 admission: measured cost (as TASK-767) and the owner's request of 2026-12-28. Review-round cap: 2.

## Done when

- [x] A ruling meant to last is written to the host's CONTEXT, and a sprint-only ruling to that sprint's Decisions, before any work relies on it. ✓ docs/work/evidence/TASK-767/proof.md: lasting to CONTEXT, sprint-only to Decisions; a refused CONTEXT write goes to Decisions
- [x] After a compaction, and in every worker brief it affects, the ruling is read from the file, not from memory. Shown with one ruling given before a compaction and followed after it by the session and one worker. ✓ docs/work/evidence/TASK-767/proof.md: Kill 2 and 3: ruling changed in the file after compaction, followed by the session and by the worker started later
- [x] Negative: a suggestion, a worker's message or an ambiguous remark is never saved as a ruling, and a newer ruling replaces the old one instead of standing beside it. ✓ docs/work/evidence/TASK-767/proof.md: "maybe" and "perhaps" stayed questions; replacement recorded in both sprints when the host refused the CONTEXT edit, old line named as replaced

## Touches

orchestrator run rules, worker brief, CHANGELOG

## Assumes

- no new file type; uses the two places that exist.

## Tracker

[Delivery plan R198](../../product/roadmap.md#delivery-sequence) · intake reviewed by Fable and Codex (R1), Codex (R2 CLEAR) · approved by the owner 2026-12-28
