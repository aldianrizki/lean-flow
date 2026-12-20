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

- [x] A question with one option becomes a note, not a popup. The profile line and migrate's Report mark it as an unasked ✓ init.md Question rules + migration-map Rounds/Report: one-option question becomes a note cited (default, not asked), Report label default (not asked), checks: never defaulted (free-text re-ask); Codex review T3 CLEAR
      default, distinct from an owner answer: no "asked" label and no `(owner, …)` citation for a question never asked;
      `checks:` stays owner-only. init's matching rule agrees.
- [x] The backup check shows the exact git commands (inspect, commit, re-check) in the message before it asks. ✓ migration-map Backup point first shows git status --short, git add <paths> + git commit, git status --short before asking; Codex review CLEAR
- [x] Exercised on a fixture repo (no adopted checks, dirty tree) through resumed turns after plan approval; if the skill ✓ waived by owner ruling 2026-12-20 (L-344): headless migrate parks at the plan before the rounds and the backup check; follow-up harness task filed at close
      cannot be driven there, the box is reworded to a transcript check or waived at G2 (L-344).
- [x] Negative: a question with two or more real options still goes to a popup, and an owner-chosen `checks:` still cites ✓ two-option questions still go to a popup and owner-chosen checks: still cites (owner, migrate) per the diff; Codex review T3 Spec axis confirmed
      `(owner, migrate)`.

## Root cause

The `checks:` re-ask (init step 3, reused by migrate) could only offer "Not decided yet", since a suggestion may never name a check, so the agent built a one-option popup that the host rejects before the owner sees it, then wrote the owner citation for an answer never given. The backup rule said "ask the owner to commit first" with no commands.

## Fix

SPRINT-197 T3: a question with one possible answer is a note cited `(default, not asked)` (Report label `default (not asked)`); `checks:` is never defaulted and its re-ask is a free-text question; the backup check shows the git commands before it asks.

## Regression test

No seam: the defect lives in skill prose an agent reads, and a headless migrate parks before the rounds (box 3 waived, L-344). Codex review of the diff against TD-324/325 stands in; the follow-up stream-json harness would give it a seam.

## Prevention

The one-option rule in init's Question rules, reused by migrate; the follow-up popup-answering harness (filed at close) would let such boxes be proven headless.

## Touches

skills/lean-doc-generator/references/migration-map.md · skills/lean-doc-generator/references/init.md ·
docs/work/evidence/TASK-750/ · CHANGELOG.md

## Assumes

- Fact: a first headless migrate turn parks at the plan and writes nothing (migration-map, "Headless is unchanged"), so
  the proof runs in resumed turns after plan approval.

## Tracker

TD-324 · TD-325 · SPRINT-197 plan (2026-12-19)
