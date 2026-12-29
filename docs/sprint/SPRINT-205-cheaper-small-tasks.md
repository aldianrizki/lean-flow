---
sprint: 205
slug: cheaper-small-tasks
owner: Maintainer
last_updated: 2026-12-29
status: active
plan_commit: 749302cf
gates_signed: G1,G2 @ 749302cf
update_trigger: sprint execute/close events
---

# SPRINT-205 — Make small tasks cheaper

> **Theme:** a small signed task costs less with lean-flow, and every check still runs. SPRINT-204 measured 2.1 and 3.2 times the cost of plain Claude Code, so this comes before other work.

[Roadmap R202](../product/roadmap.md#delivery-sequence)

## Goal and measure

| Target | Start (v2.33.0, SPRINT-204 medians) | How it is measured |
|---|---|---|
| 30% fewer tokens (input plus output) for each delivered task | Fix 298,031 (US$0.160), feature 591,742 (US$0.328) | Old and new text on the same prepared projects, failures included |
| 25% less time for each delivered task | Fix 23 s, feature 56 s | Same runs |
| Four recovery facts correct in under 60 s | 3 of 3, 13 to 18 s | The feature's read-only call |
| No check lost | Reviewer ran on 3 of 3 features; a planted bug was never tested | A planted-bug case on both versions |

The old version runs again beside the new one. At close the Retro records met, missed or inconclusive for each target, and that result sets the next sprint's order.

Score: about 7.4 now ([Score](../product/roadmap.md#score)). Cost moves from 4 to 5 only if the new text is kept and median US$ falls at least 15% in both the fix and the feature. The total would then be 7.6.

## Scope

**In** — Shorten the orchestrator's startup text by moving sprint-only text into `references/sprint-bulk-run.md`, compare old and new text on a fix, a feature and a planted bug, then recommend keep, revise or revert.

**Out** — Dropping the reviewer or any rule, the plugin's list of 16 skills, new skills or guards, a release, a push, updating the installed plugin, and other hosts.

## Members

- docs/work/todo/TASK-766-validate-quality-and-savings.md

## Plan

### T1 — Make a small signed task cheaper and decide whether to keep the change `[size: M · risk: high · class: decision · HITL · J2]`
Layers: `skills/orchestrator/SKILL.md` · `skills/orchestrator/references/` · `CHANGELOG.md` · `docs/product/roadmap.md` · `docs/work/evidence/TASK-766/`
Depends-on: none
Cites: TASK-766

The start of `/orchestrator` adds about 7,000 tokens of its own text that every later call reads again, and a small task then reads more rule files. A target score cannot justify removing checks or hiding slower or failed work.

**Acceptance:** A reader can see, for the same fix, feature and planted bug, what the old and new text cost, what each check still did, and why the change is kept, revised or reverted.

## Owner-action checklist

- [x] Sign the checklist and plan, approve scope and design with up to US$5 of paid runs, and choose the run mode (owner popup, 2026-12-29).
- [ ] Decide keep, revise or revert after the results and reviews.

## Decisions (pre-locked)

- **D1** — US$5 is the limit for all paid runs of this sprint. A comparison pair starts only if spent, plus what is reserved for calls still running, plus its own reservation stays within it.
- **D2** — The reviewer and every check stay. Missing the 30% target is reported as a miss.
- **D3** — Every rule in the old text keeps a place in the new text. Readers compare the two before any paid run.
- **D4** — No release in this sprint.

## Assumptions

- **A1** — Up to three pairs show a direction, not a stable average. *Confirm: the results note.*
- **A2** — The result covers small, already signed tasks in the owner's setting, not longer work or outside developers. *Confirm: the results note.*
- **A3** — Expected before the run: the fix uses 20 to 27% and the feature 10 to 15% fewer tokens, so the 30% and 25% targets will probably be missed. *Confirm: the matched runs.*

## Execution Log

> Lives in [logs/SPRINT-205-cheaper-small-tasks.md](logs/SPRINT-205-cheaper-small-tasks.md).

## Files Changed

| File | Task | Change (WHY) | Risk | Test |
|------|------|--------------|------|------|

## Retro

<!-- Written at close. -->
