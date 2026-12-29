---
sprint: 203
slug: ask-once
owner: Maintainer
last_updated: 2026-12-29
status: closed
update_trigger: an Execution Log entry is appended
---

# SPRINT-203 — Execution Log

> Append-only companion to [`../SPRINT-203-ask-once.md`](../SPRINT-203-ask-once.md). Never edit a past entry; correct it with a new one.

### 2026-12-29 | promote | plan locked, 1 member: TASK-759, no epic
Source: owner popup of 2026-12-28 ("Start and close (Recommended)", TASK-773 left out, "Up to US$4") and of 2026-12-29 with four separate answers: plan "Sign it", G1 "Approve scope", G2 "Approve design", cleanup "Delete them".
Promote governance checklist, signed by the owner:
- ☑ L-promotion: none due.
- ☑ TD aging: none high; nothing escalates.
- ☑ doc-aging §11: SPRINT-197 is three closed sprints ago. TASK-751, TASK-752 and TD-321, 324, 325, 327, 337 deleted with the owner's approval in their own commit. Its other task files are still cited.
- ☑ doc-aging §2: CLAUDE.md 82/80 lines, kept by the owner's earlier ruling. CONTEXT.md unchanged.
- ☑ epic rollup and coverage, roadmap coverage: current; R203 is added with this plan. Handoff ledger: none outstanding.
TASK-759 was re-stated from blocked to ready, because TASK-756 is done, and its Done when was reworded before the freeze with the owner's approval.

### 2026-12-29 | progress | batch G1 and G2 signed, design
**Design.** Promote gets § One start round: run the scan and draft the plan, settle any question that changes the members or scope, then one popup with separate questions for the checklist and plan, G1 (only when eligible)
and run mode. A refused plan or scope writes nothing. Close turns its archive and document-refresh questions into one, after listing every change, and asks about removing text separately. Batch G1 honours a recorded
`gates_signed: G1` for that sprint, active or planned, while the approved scope is unchanged. The brief, queue and flow follow. Rejected: dropping the questions, because a predictable answer is still an approval.
**Tests.** Scratch projects and a throwaway driver on the Agent SDK. Old and new text: start until the G2 question, and close until housekeeping is done. New text only: scope refused, checklist refused, headless promote and headless close.
Claude Sonnet, at most US$0.60 for each run, no automatic retry, US$4 in total.
builder-check · T1 · Codex, 8 findings on the draft, all settled: G1 recorded in the field (D2); the whole scope shown is compared (D3); a kept mode answer after a refusal; release left out of the closing round (D4);
flow updated; planned queue sprints included; log and Plan still archived in one commit; refusal and headless cases added.

### 2026-12-29 | scope-change | T1: two readers of `gates_signed` join `Layers:`
The field can now name G1 alone, so its other readers were traced. `skills/lean-doc-generator/templates/SPRINT.md.template` described only the full form, and
`skills/orchestrator/references/night-run.md` must refuse to launch on G1 alone. Both are sprint-start instructions, inside the scope the owner approved ("across the promote, close, orchestrator, queue and flow
instructions"), and no Done when changes.

### 2026-12-29 | progress | T1 text built, tested and reviewed; the popup target is missed
review · T1 · Codex · behaviour:material · governance:high
Review of 87585cc3: four findings, all fixed: a recorded G1 is kept while G2 waits; no-git promotion records only signed gates; the mode advice reads the draft plan; delegated promote raises no second offer.
Nine paid runs, US$2.31 (`docs/work/evidence/TASK-759/results.md`). Separate answers, refusals and headless parking pass. The 50% target is missed: the old text used fewer popups because one answer signed the
checklist, G1 and G2 together and the close asked in chat. No box is ticked until the owner rules on the target.

### 2026-12-29 | scope-change | T1 / TASK-759: design may join the start popup; the popup target is waived
Owner popup, two answers: "Yes, add it (Recommended)" and "Record as missed (Recommended)". What broke: with G2 always a second popup, a prepared sprint still takes two, against a median of three in real starts.
Impact: when the design and its builder check are finished on the draft plan, the start popup carries G2 as its own fourth question. This answer re-confirms G2 for the changed design. TASK-759's first box gains the design
question, and its Negative box now says a refused design builds nothing. Its second box (50% fewer popups) stays unticked and is waived by the owner as missed. `docs/work/evidence/TASK-759/` holds the count.
D1 stands: no answer covers another question.

### 2026-12-29 | progress | T1 done: a prepared design joins the start popup
review · T1 · Codex · behaviour:material · governance:high
Review of 958359ce: two findings, both fixed: governance repairs may come before the round, and G2 is asked only in modes that have it. The two fixes were not reviewed again; the last runs used the text with them.
Four more paid runs, US$1.44, US$3.75 in total. Two ended early through the script's own stop rule and are invalid. The repeats pass: four separate answers in one popup, then a build with nothing asked again; and a
refused design left every source file unchanged. Box 2 stays unticked, waived by the owner on 2026-12-29 ("Record as missed").

### 2026-12-29 | close | 1 member done, 3 of 4 boxes ticked, 1 waived; see the Retro
System check: independent text review per `docs/QA.md`; no repository script was run.
