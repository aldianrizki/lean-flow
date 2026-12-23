---
id: TASK-755
title: "Qualify the integrated release candidate"
type: feature
priority: P0
size: M
risk: high
autonomy: HITL
class: decision
tier: P
authority: J2
origin: decomposer
state: blocked
depends-on: [TASK-748, TASK-754]
---

# TASK-755 — Qualify the integrated release candidate

## Why

The current smoke checks leave live routing and repository-wide quality unproven.

## Done when

- [ ] Record the exact revision, independent review, QA_FULL, unit and package verdicts, and installed demo results. Resolve or isolate every finding, including the reported prose-density failures.
- [ ] Compare a clean baseline with the candidate. Confirm the release kind against EPIC-028 D1 and sprint D6, align manifests and README, and give the owner a release or hold decision with rollback target.
- [ ] Negative: Missing live evidence, a new regression, a truncated gate or an unresolved mandatory failure blocks release. Never turn a skipped check green.

## Touches

`docs/deployment/` · `README.md` · `CHANGELOG.md` · `.claude-plugin/` · `.codex-plugin/` · `.antigravity-plugin/` · `scripts/` · `evals/`

## Assumes

- A release recommendation grants no publish permission.

## Tracker

[Delivery plan R197](../../product/roadmap.md#delivery-sequence) · Qualify the integrated release candidate
