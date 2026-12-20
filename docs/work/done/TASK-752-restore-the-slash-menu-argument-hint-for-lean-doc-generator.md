---
id: TASK-752
title: "Restore the slash-menu argument hint for lean-doc-generator"
type: bug
priority: P2
size: S
risk: low
autonomy: HITL
class: decision
tier: X
authority: J1
origin: decomposer
state: ready
depends-on: []
sprint: SPRINT-197
---

# TASK-752 — Restore the slash-menu argument hint for lean-doc-generator

## Symptom

The Claude Code slash menu shows no argument hint for `/lean-flow:lean-doc-generator`, so its jobs (promote · close ·
epic · prd · migrate · init) are not offered.

- **Severity:** minor
- **Blast radius:** every installer discovering the generator's jobs from the menu
- **Reported:** 2026-12-19 by the owner

## Repro

1. Install lean-flow 2.30.5 on Claude Code 2.1.353.
2. Type `/lean-flow:lean-doc-generator` in the slash menu.

## Expected

The menu shows `[ | <type> <subject> | promote | close | epic "<outcome>" | prd | migrate | init]`.

## Actual

No hint is shown, although the installed SKILL.md carries
`argument-hint: "[ | <type> <subject> | promote | close | epic \"<outcome>\" | prd | migrate | init]"`.
Unconfirmed hypothesis: the escaped `\"` (also in task-decomposer and triage) or the leading empty alternative (also in
triage) breaks the host's parse.

## Evidence

- Owner report 2026-12-19; installed-cache grep of every skill's `argument-hint` the same day.

## Done when

- [x] Root cause found through /diagnose, with a red reproduction before any fix. ✓ /diagnose: initialize-control loop (evidence/TASK-752/diagnosis.md) reproduces the owner's symptom: the bare name reaches lean-doc-generator:lean-doc-generator, whose hint has no jobs; H1 confirmed, H2/H4 falsified, H3 not established
- [x] Plugin-side cause: the hint shows the jobs for every skill with that cause. Host-side cause: evidence kept, the hint ✓ environment-side cause (claude.ai-synced plugin), evidence kept; lean-flow's own hint arrives intact; no claim the bare-name hint shows; shadowing risk filed as TD at close
      rewritten to a form the host does show if one exists, else a TD row or upstream note, with no claim the hint shows.
- [x] Negative: hints of unaffected skills are unchanged, and `/lean-doc-generator`'s routing of each job is unchanged. ✓ no frontmatter or routing change made (Layers: evidence only); initialize lists every lean-flow hint unchanged

## Root cause

An environment-side name collision: a claude.ai-synced plugin named `lean-doc-generator` (the standalone skill lean-flow grew from) installs `/lean-doc-generator:lean-doc-generator`, hinted `[project-name] or paste a repo URL / file tree`. The owner typed the bare `/lean-doc-generator`, which reaches that command; lean-flow's own hint arrives intact (`evidence/TASK-752/diagnosis.md`, H1 confirmed, H2 and H4 falsified, H3 not established).

## Fix

No lean-flow change (owner ruling 2026-12-20): the owner removes the synced plugin or types `/lean-flow:lean-doc-generator`.

## Regression test

No seam in this repo reaches another plugin's command. The check is the `initialize` loop in the evidence: after the removal, only the `lean-flow:` row answers to the name.

## Prevention

A same-named plugin can shadow a lean-flow command for an adopter who still has the standalone skill; filed as a TD row at the SPRINT-197 close.

## Touches

skills/*/SKILL.md frontmatter (affected skills only) · docs/work/evidence/TASK-752/ · CHANGELOG.md

## Assumes

- **settled (G2 2026-12-20):** parsed hints are observable headless (an `initialize` control request lists every command's `argumentHint`); lean-flow's hint arrives intact, and the owner typed the bare `/lean-doc-generator`, which reaches the claude.ai-synced `lean-doc-generator:lean-doc-generator` plugin. Owner ruling: no lean-flow change; the owner removes that plugin. Original question: whether parsed hints are observable headless; if not,
  both boxes are reworded or waived at G2, never left as manual boxes.

## Tracker

Owner report 2026-12-19 · SPRINT-197 plan
