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
state: ready
depends-on: [TASK-748, TASK-754]
sprint: SPRINT-198
---

# TASK-755 — Qualify the integrated release candidate

## Why

The current smoke checks leave live routing and repository-wide quality unproven.

## Done when

- [x] Record the exact candidate and two independent agent reviews of intent, approval paths, installation and recovery. Resolve material findings and recheck changed passages. Record installed demo results for Claude Code and Codex, host versions and any unobserved paths. ✓ docs/work/evidence/TASK-755/proof.md: candidate e26da689, two readers CLEAR after fixes, installed runs on Claude Code 2.1.358 and Codex 0.180.0, unobserved paths listed
- [x] Compare a clean baseline with the candidate. Confirm the release kind against EPIC-028 D1 and sprint D6, align manifests and README, and give the owner a release or hold decision with rollback target. ✓ proof.md: baseline 2.30.5 run; MINOR per D6 and the owner; manifests and footer 2.31.0; owner popup 2026-12-28 "Release and publish now", rollback v2.30.5
- [x] Negative: Missing live evidence, a new regression, an incomplete independent review or an unresolved material finding blocks release. Never claim a review proves live behavior. ✓ proof.md § Not proven: missing live evidence named, no review counted as live proof, no material finding open

## Touches

`docs/deployment/` · `README.md` · `CHANGELOG.md` · `.claude-plugin/` · `.codex-plugin/` · `.antigravity-plugin/`

## Assumes

- A release recommendation grants no publish permission.

## Tracker

[Delivery plan R198](../../product/roadmap.md#delivery-sequence) · Qualify the integrated release candidate
