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
origin: decomposer
state: blocked
depends-on: [TASK-755]
---

# TASK-756 — Measure cost and quality for a fix and a resumed change

## Why

A smaller instruction file may shift cost into later reads or repairs. Measure the qualified R197 candidate without the held experiments. Use the baseline to confirm or revise the roadmap hypotheses before comparing variants.

## Done when

- [ ] Record same-host, same-model baseline runs on a small fix and a resumed change. Separate first and repeat reads. Capture tokens, time, owner prompts, rework, test outcomes and recovery accuracy for each run.
- [ ] Define denominators and repeat counts before comparing variants. Retain anonymized evidence of failures and incomplete runs. Record the release, task inputs and quality controls so another session can reproduce the comparison.
- [ ] Negative: Missing telemetry stays unknown. A smaller byte count cannot establish token savings.

## Touches

`examples/second-session/` · `docs/work/evidence/TASK-756/`

## Assumes

- Use existing traces first. New billable runs require separate authorization.

## Tracker

[Delivery plan R198](../../product/roadmap.md#delivery-sequence) · Measure cost and quality for a fix and a resumed change
