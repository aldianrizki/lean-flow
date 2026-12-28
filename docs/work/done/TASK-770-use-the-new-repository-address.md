---
id: TASK-770
title: "Use the new repository address"
type: bug
priority: P1
size: S
risk: medium
autonomy: AFK
class: execution
tier: P
authority: J1
origin: manual
state: ready
depends-on: []
sprint: SPRINT-198
---

# TASK-770 — Use the new repository address

## Why

The GitHub account was renamed. Installs and links reach the repository only through GitHub's redirect from the old name. If someone else
registers that name and creates the same repository, an install could fetch their code.

## Done when

- [x] Manifests, README, INSTALL, GUIDE, the demo and the setup guide name `aldianrizki/lean-flow`, and a fresh marketplace add and install from that address works. ✓ v2.31.1 published at a8ef54e6; clean install from the new address gave 2.31.1, 16 skills, identical to dist 22d8ad33
- [x] Negative: history (old changelog entries, closed evidence, archives) stays as written, and no version number changes here. ✓ archives, old changelog entries and evidence untouched; the version moved only in the separate v2.31.1 patch commit the owner approved

## Touches

`.claude-plugin/marketplace.json`, `.codex-plugin/plugin.json`, `.antigravity-plugin/plugin.json`, README.md, INSTALL.md, GUIDE.md,
examples/second-session/TRY-IT.md, docs/development/setup.md, CHANGELOG.md

## Assumes

- none
