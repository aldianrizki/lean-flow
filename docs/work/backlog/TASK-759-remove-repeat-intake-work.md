---
id: TASK-759
title: "Remove repeated questions and duplicate summaries"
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
depends-on: [TASK-756]
---

# TASK-759 — Remove repeated questions and duplicate summaries

## Why

Reducing owner effort is useful only if unresolved decisions stay visible.

## Done when

- [ ] Compare clear and ambiguous requests plus a changed scope. Count repeated questions and record-writing time against the baseline. Test the hypotheses of 50% fewer repeat questions and 30% less administrative time after TASK-756.
- [ ] Verify separate route, task and scope decisions, retained approval evidence, required sprint log lines, task ticks and rollup after resume.
- [ ] Negative: A route selection cannot sign scope. A changed scope or unanswered prerequisite must still stop dependent work. Reject fewer prompts if decisions or evidence are lost.

## Touches

`skills/task-decomposer/SKILL.md` · `skills/orchestrator/references/mode-choice.md` · `skills/orchestrator/references/sprint-bulk-run.md`

## Assumes

- Do not remove approval steps or create a second tracking system.

## Tracker

[Delivery plan R198](../../product/roadmap.md#delivery-sequence) · Remove repeated questions and duplicate summaries
