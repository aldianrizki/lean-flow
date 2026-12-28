---
id: TASK-756
title: "Measure cost and quality for a fix and a resumed change"
type: feature
priority: P1
size: M
risk: med
autonomy: HITL
class: execution
tier: P
authority: J2
sprint: SPRINT-200
origin: decomposer
state: ready
depends-on: [TASK-755]
---

# TASK-756 — Measure cost and quality for a fix and a resumed change

## Why

A smaller instruction file may shift cost into later reads or repairs.

## Done when

- [x] Record same-host, same-model baseline runs on a small fix and a resumed change. Separate first and repeat reads. Capture tokens, time, owner prompts, rework, test outcomes and recovery accuracy for each run. ✓ evidence/TASK-756/results.md: fix 2 of 2, resume 9 of 9 answers with all four facts
- [x] Define denominators and repeat counts before comparing variants. Retain anonymized evidence of failures and incomplete runs. Record the release, task inputs and quality controls so another session can reproduce the comparison. ✓ evidence/TASK-756/protocol.md, committed before the runs; two failed reviews kept
- [x] Negative: Missing telemetry stays unknown. A smaller byte count cannot establish token savings. ✓ compaction token counts shown as unknown

## Touches

`examples/second-session/` · `docs/work/evidence/TASK-756/`

## Assumes

- Use existing traces first. New billable runs require separate authorization.
- Effort levels do not mean the same amount of thinking on Opus 5.6 as on Opus 5.5 (https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6). Keep current settings, record the model and effort of every measured run, and never compare costs across the two models as if effort matched.

## Tracker

[Delivery plan R200](../../product/roadmap.md#delivery-sequence) · Measure cost and quality for a fix and a resumed change
