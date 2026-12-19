---
id: TASK-750
title: "Stop migrate asking single-option or command-less questions"
type: bug
priority: P2
size: S
risk: low
autonomy: HITL
class: execution
tier: P
authority: J1
origin: decomposer
state: ready
depends-on: []
sprint: SPRINT-197
---

# TASK-750 — Stop migrate asking single-option or command-less questions

## Symptom

`/lean-doc-generator migrate` built a profile popup with one option, and its backup check asked for a clean tree without
giving the git commands (TD-324 + TD-325).

- **Severity:** minor
- **Blast radius:** every adopter who runs `migrate` (consumer-facing skill prose)
- **Reported:** 2026-11-21 by the maintainer (Sprint-185 close retro)

## Repro

1. Run `/lean-doc-generator migrate` attended on a repo that adopts a standard with no decided checks, with a dirty tree.
2. Reach the backup check, then the profile round's `checks:` question.

## Expected

The backup check shows the exact git commands to inspect, commit and re-check. A question with one possible answer is
stated as a note, and the profile records it as an unasked default.

## Actual

The owner had to ask twice for the commands ("where the syntax give me", "where ? i dont see"). The `checks:` popup
offered only "Not decided yet", the host rejected it before the owner saw it, and the session wrote
`checks: not decided yet (owner, migrate)` with no owner pick.

## Evidence

- Sprint-185 · T2 proof session 1 in workdoo (TECH-DEBT TD-324, TD-325)

## Done when

- [ ] A question with one option becomes a note, not a popup. The profile line and migrate's Report mark it as an unasked
      default, distinct from an owner answer: no "asked" label and no `(owner, …)` citation for a question never asked;
      `checks:` stays owner-only. init's matching rule agrees.
- [ ] The backup check shows the exact git commands (inspect, commit, re-check) in the message before it asks.
- [ ] Exercised on a fixture repo (no adopted checks, dirty tree) through resumed turns after plan approval; if the skill
      cannot be driven there, the box is reworded to a transcript check or waived at G2 (L-344).
- [ ] Negative: a question with two or more real options still goes to a popup, and an owner-chosen `checks:` still cites
      `(owner, migrate)`.

## Root cause

[written by /diagnose]

## Fix

[written by /diagnose]

## Regression test

[written by /diagnose]

## Prevention

[written by /diagnose]

## Touches

skills/lean-doc-generator/references/migration-map.md · skills/lean-doc-generator/references/init.md ·
docs/work/evidence/TASK-750/ · CHANGELOG.md

## Assumes

- Fact: a first headless migrate turn parks at the plan and writes nothing (migration-map, "Headless is unchanged"), so
  the proof runs in resumed turns after plan approval.

## Tracker

TD-324 · TD-325 · SPRINT-197 plan (2026-12-19)
