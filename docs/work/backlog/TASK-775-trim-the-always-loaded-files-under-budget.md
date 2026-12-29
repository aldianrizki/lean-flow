---
id: TASK-775
title: "Trim the always-loaded files to fit their token budget"
type: feature
priority: P3
size: S
risk: med
autonomy: HITL
class: execution
tier: P
authority: J2
origin: manual
state: ready
depends-on: []
---

# TASK-775 — Trim the always-loaded files to fit their token budget

## Why

`.claude/CLAUDE.md` and `.claude/CONTEXT.md` load in every session of this repository and are over their token budget. The owner ruled "Record it, trim later" and the trim was never done.

## Done when

- [ ] The two files together are at or under 11,021 estimated tokens: their bytes with LF line endings divided by 2.991, rounded up. The record shows both byte counts.
- [ ] Every rule in the old text still applies and has a findable place in the new text or in a file it points to. Two independent readers compare old and new and report no lost rule.
- [ ] Negative: a trim that drops, weakens or narrows a rule, or moves it where a flow that needs it does not read, is rejected even when the budget is met. The budget figure and ratio are not raised to pass.

## Touches

`.claude/CLAUDE.md` · `.claude/CONTEXT.md` · `docs/LEARNINGS.md`

## Assumes

- On 2026-12-29 the estimate was about 11,199 tokens (12,044 + 21,450 bytes). This is a hand count; the budget's own check is not run in this repository (`docs/QA.md`).
- The budget and ratio are the ones in `scripts/lib/token-budget.txt` (ADR-048).
- `.claude/CLAUDE.md` was also 82 lines against a cap of 80. The owner asked only for the token budget here.

## Tracker

Source: the owner's popup answer of 2026-12-29, "Record it, make a task (Recommended)".
