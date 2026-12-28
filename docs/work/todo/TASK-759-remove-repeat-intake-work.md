---
id: TASK-759
title: "Ask routine sprint questions once at the start and once at the end"
type: feature
priority: P1
size: M
risk: med
autonomy: HITL
class: execution
tier: P
authority: J2
origin: decomposer
state: ready
depends-on: [TASK-756]
sprint: SPRINT-203
---

# TASK-759 — Ask routine sprint questions once at the start and once at the end

## Why

Reducing owner effort is useful only if unresolved decisions stay visible. On one computer, 888 question popups over 45 days in five real projects
included 212 with routine questions only, and the suggested answer was taken for 27 of 29 archive questions, 25 of 25 checklists, 17 of 18 run modes
and 47 of 51 scope confirmations ([counts](../evidence/TASK-759/question-counts.md)). Real work decisions took it about 70% of the time.

## Done when

- [ ] Attended promote asks the checklist and plan, G1 scope (when eligible), G2 design (when already prepared and checked) and run mode in one popup, each as its own question. A signed G1 is recorded in the sprint file, and batch G1 asks again only if something in the approved scope changed. Close asks for archiving and document refresh together, after listing every change.
- [ ] In matched scratch runs of v2.32.1 and the new text, starting plus closing a sprint uses at least 50% fewer popups, counted from the transcript, and every approval the old text asked for still has its own recorded answer.
- [ ] After those runs, `gates_signed` names only the gates that were signed, the promote entry holds each answer, and the archive, pin and refreshed documents match what was approved.
- [ ] Negative: an unsigned checklist or scope writes nothing, and an unsigned design builds nothing. A run mode or checklist answer never signs G1 or G2. Removing text is never covered by the housekeeping answer, and release and push keep their own approvals. Headless promote and close still park. The results name which of these were run and which only reviewed.

## Touches

`skills/lean-doc-generator/` · `skills/orchestrator/` · `skills/flow/SKILL.md` · `docs/work/evidence/TASK-759/`

## Assumes

- No approval step is removed, and there is no second tracking system.
- Paid runs stay within US$4 (owner popup 2026-12-28).

## Tracker

[Delivery plan R203](../../product/roadmap.md#delivery-sequence) · owner popups 2026-12-28 ("Start and close") and 2026-12-29 (plan, G1, G2)
