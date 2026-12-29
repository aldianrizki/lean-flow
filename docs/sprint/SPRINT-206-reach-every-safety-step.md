---
sprint: 206
slug: reach-every-safety-step
owner: Maintainer
last_updated: 2026-12-29
status: active
plan_commit: b1ea5b25
update_trigger: sprint execute/close events
---

# SPRINT-206 — Reach every safety step

> **Theme:** three safety steps that already exist are skipped on some ways into the loop. This sprint connects them. It adds no new check.

## Goal and measure

| Target | Start (v2.33.0) | How it is measured |
|---|---|---|
| Quality (roadmap: zero unauthorized writes, all required checks passed). This sprint shows only that the text leads to each check | 3 ways in that skip a safety step, found by reading; how often this happens in real use is unknown | Two independent readers trace each way in, and its normal case, on the old and new text |

The aim is 0 of 3 skipped, with the normal cases unchanged. At close the Retro records met, missed or inconclusive.

## Scope

**In**
- The check for unaccounted commits also runs when a paused sprint member is resumed in `quick` or `mvp`.
- `/flow` hands a signed queue whose sprints are all still `planned` to the queue rules, before it can triage, promote or offer a mode. An active sprint of a signed queue is not offered a single-task mode either.
- `/flow` runs system-verify, or finds its recorded result, before it closes a finished sprint. A finished sprint of a queue follows the queue's own closing steps.

**Out**
- A direct `/lean-doc-generator close` without `/flow`, what `/prime` advises about a planned queue or a finished sprint, new checks or gates, changes to the queue rules or to system-verify itself, TASK-776 (the second look after an empty review), paid runs, a release and a push.

## Members

- docs/work/todo/TASK-777-close-three-gaps-around-resume-and-flow.md

## Plan

### T1 — Connect the three skipped safety steps `[size: S · risk: med · class: execution · HITL · J2]`
Layers: `skills/orchestrator/SKILL.md` · `skills/orchestrator/references/mode-choice.md` · `skills/flow/SKILL.md` · `CHANGELOG.md`
Depends-on: none
Cites: TASK-777 · `skills/orchestrator/references/sprint-queue.md` · `skills/orchestrator/references/dispatch.md`

The commit check sits only in `sprint-bulk` step 0, so a resumed `quick` or `mvp` member never meets it. `/flow` counts only `active` sprints, so a planned queue looks like no sprint. Its Close stage goes straight to close, while system-verify sits only in
`sprint-bulk` step 6. Each fix points to the rule that exists, so there is no second copy.

**Acceptance:** Both readers follow each of the three ways in to its safety step and to its stop: an unaccounted commit, an unsigned planned sprint and a failed system-verify each halt. They find the ordinary resume and the ordinary active sprint outside a queue unchanged.

## Owner-action checklist

- [x] Sign the checklist and plan, and choose the run mode (owner popup, 2026-12-29).
- [x] Approve scope (G1) and design (G2) in `/orchestrator`, because this task came from a Retro and not from the intake questions (owner popups, 2026-12-29).

## Decisions (pre-locked)

- **D1** — Point to the existing rules, never copy them.
- **D2** — A recorded system-verify pass counts only when it is the latest recorded result and no later commit changed anything except sprint records. Otherwise `/flow` runs it again. What system-verify checks stays as it is.
- **D3** — No paid run and no release in this sprint.

## Assumptions

- **A1** — All three gaps are present in the text at `20b321b2`; the coordinator read them again at promote. *Confirm: the two readers.*
- **A2** — Reading shows that the text reaches the step, not that a session always follows it. *Confirm: the owner accepts this at G2.*
- **A3** — The `CHANGELOG.md` line goes under an unreleased heading, because this sprint makes no release. *Confirm: G2.*

## Execution Log

> Lives in [logs/SPRINT-206-reach-every-safety-step.md](logs/SPRINT-206-reach-every-safety-step.md).

## Files Changed

| File | Task | Change (WHY) | Risk | Test |
|------|------|--------------|------|------|
| `skills/orchestrator/SKILL.md` | T1 | Send `quick` and `mvp` to the member rules before G1 and any write | med | Two independent readers |
| `skills/orchestrator/references/mode-choice.md` | T1 | A resumed member gets the existing commit check | med | Two independent readers |
| `skills/flow/SKILL.md` | T1 | Queues reach the queue rules; a finished sprint is verified before close | med | Two independent readers, two rereads |
| `CHANGELOG.md` | T1 | Tell users what changed, under Unreleased | low | Same readers; the last two clauses not reread |

## Retro

Written at close.
