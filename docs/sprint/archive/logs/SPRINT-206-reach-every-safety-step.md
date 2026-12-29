---
sprint: 206
slug: reach-every-safety-step
owner: Maintainer
last_updated: 2026-12-29
status: closed
update_trigger: an Execution Log entry is appended
---

# SPRINT-206 — Execution Log

> Append-only companion to [`../SPRINT-206-reach-every-safety-step.md`](../SPRINT-206-reach-every-safety-step.md). Never edit a past entry; correct it with a new one.

### 2026-12-29 | promote | plan locked, 1 member: TASK-777, no epic
Owner popups of 2026-12-29. L-348 rule: "Add the rule (Recommended)". Checklist and plan, with the tightened Done when: "Sign it (Recommended)". Run mode: "mvp, one task (Recommended)".
G1 and G2 were not asked and are not signed. The task comes from a Retro, so `/orchestrator` runs the full scope checklist first.
Promote governance checklist, signed by the owner:
- ☑ L-promotion: L-348 (count 2) → `docs/QA.md` § Paid test runs, disposition move-to-reference (972b38bf). No other entry is due. The one re-check mark, TASK-725 on L-261, is finished.
- ☑ TD aging: 118 open rows, all at least 3 sprints old, none high; nothing escalates.
- ☑ doc-aging §11: nothing to delete or move. `docs/knowledge-index.md` is stale for L-348, because no script is run.
- ☑ doc-aging §2: CLAUDE.md 82/80 lines, kept by the owner's earlier ruling; always-loaded about 11,199/11,021 tokens by hand, covered by TASK-775.
- ☑ epic rollup and coverage: EPIC-028 is current, three open conditions covered. Roadmap: no active row, and this sprint has none. Handoff ledger: none outstanding.

Plan review: Codex and one Claude Sonnet reader, independent, on the draft. Both confirmed the three gaps at `20b321b2`. Findings and what was done:
- A failed or outdated system-verify result could count as found → Done when 3 and D2.
- The commit check could run after the approval stamp, or count from a new stamp → Done when 1.
- A finished queue sprint could close without its independent review → Done when 3.
- A queue sprint could be offered a single-task mode → Done when 2.
- The measure promised more than reading can show → the goal table and A2.
- `/prime` has no queue handling → out of scope, named in the plan.
Codex reread the corrected text once and raised two points: an active queue sprint, and a pass followed by a failure. Both were fixed, and those two fixes were not reread.

The installed plugin is 2.30.5; this promote followed the repository's own v2.33.0 procedure.

### 2026-12-29 | progress | G1 and G2 signed; the approved design, T1
Owner popups: G1 "Approve scope (Recommended)", with reading as proof instead of a live run. G2 "Approve design (Recommended)".
Owner ruling with G2 on TASK-777's second box: `/flow` run unattended with no named mode still only suggests the next step, even for a signed queue. The box's "instead of stopping" does not cover that case.
builder-check · T1 · 4 contradictions · 1 question · settled: a pass must name the commit it checked; the later of two sign-offs counts; a placeholder means unsigned; an ordinary active sprint goes first; the headless exception by owner ruling. The corrected design was not reread.

#### Approach
Each entry point gets a short pointer to the rule that already exists, with its stop named. Rejected: copying the commit check into `quick` and `mvp` (a second copy that would drift), and sending every finished sprint through `/orchestrator sprint-bulk` step 6 (it always reruns system-verify, so a recorded pass could not count). Text only: no script, no new check, no new gate. `/flow` still calls stages and approves nothing (ADR-005).

#### Exact changes

1. `skills/orchestrator/SKILL.md`, Intake routing, the "Task is in an active sprint" bullet. Replace
   "Named or chosen quick/mvp follows its § Promoted member before dispatch."
   with
   "Named or chosen quick/mvp follows its § Promoted member before G1 and before any write."
   Sprint-bulk step 0 keeps its place, name and text, because `sprint-queue.md` points to it.

2. `skills/orchestrator/references/mode-choice.md` § Promoted member, new paragraph after the first:
   "A member already in `in_progress/` or `review/` is being resumed. Before anything is written, a new `gates_signed:` stamp included, run the resume check of `SKILL.md` sprint-bulk step 0 for it, with that step's outcomes: stop and ask, park, or name it and continue. Count from the latest sign-off recorded before this resume: the later of the member's own `gates_signed:` sha and the sprint's, or `plan_commit` when neither has one. Read it first; a stamp written now would hide the commits it should find."

3. `skills/flow/SKILL.md`
   a. New paragraph after the "Assess from the store" paragraph, before stage 1:
   "**A queue comes before Feed, Plan and any mode offer** — an ordinary active sprint (one without `queue:`) in this stream goes on as usual. With none, after Orient, a top-level sprint in this stream that is `active` or `planned` and carries `queue:` → read `orchestrator/references/sprint-queue.md`. Signed (every field its § Signing asks for is there and none holds a placeholder) → skip Feed and Plan, offer no mode, and invoke `/orchestrator sprint-bulk` once; that file decides which sprint runs. A finished sprint that is still `active` goes through its § When a sprint has no runnable work left before that call, the independent review included. Not signed → never start it: name what is missing and stop. Headless with no named mode → `Next:` only, as in Build."
   b. Stage 4, first sentence: "an active sprint" → "an active sprint outside a queue".
   c. Stage 5 becomes:
   "**Close** — every member of the active sprint (outside a queue) in `docs/work/done/` or `cancel/` → **system-verify first**: look for the latest `system-verify ·` line in the sprint's Execution Log. It counts only if it is a `PASS` that names the commit it checked, nothing is uncommitted, and every commit after that one changed only this sprint's records (its file, its log, its member files). Otherwise, or when git cannot show that, run system-verify as the host defines it (`orchestrator/references/dispatch.md` § System verify) and log its line, ending `on <sha>`. A `FAIL` or `no-gate-discovered(material)` gets that section's owner ruling (unattended → park), never a silent close. Then `/lean-doc-generator close` (Retro → §10 buckets), then **`/release-patch` …** [rest unchanged]"

4. `CHANGELOG.md`: a new `## Unreleased` block above v2.33.0 with a `### Fixed` list, one line for each gap with its root cause, saying the text was reviewed by reading and not run.

#### Steps
1. Pin: the old text of the three entry points is at `92cbb44e`. 2. Edit files 1 to 3. 3. Write the changelog. 4. Two independent readers (`docs/QA.md`) compare old and new text on these cases: resumed quick and mvp with a member sign-off older and newer than the sprint's, with an unaccounted commit to a member file, with an unrelated one, with none, and without git; planned signed queue; queue with its first sprint closed and the rest planned; planned unsigned queue; active queue sprint with one small member; finished queue sprint; ordinary finished sprint with no result, a current pass, a pass then a change, a pass then a failure, a failure, no gate, and an interrupted close; ordinary active sprint; headless `/flow`. 5. One correction round, then affected text is reread.

#### Verification
All four boxes are judgment ticks: no mechanical method reaches agent behaviour from text, and this repository runs no scripts (`docs/QA.md`). Evidence is the two readers' case tables. Reading shows the text leads to the step, not that a session always follows it.

#### Business facts
Humans approve gates and nothing closes silently: every new stop asks or parks, and no approval is assumed. The change adds no question to a normal resume.

consequence · T1 · behaviour:material · governance:high

review · T1 · Codex and Claude Sonnet, independent, one repair round plus one the owner allowed · behaviour:material · governance:high

### 2026-12-29 | progress | T1 done, 4 of 4 boxes ticked by reading
Both readers traced six resume, seven queue and seven closing cases on the old and new text. What they found and what was done, all in `skills/flow/SKILL.md` unless named:
- A recorded failure was rerun before its ruling; a pass from a tree with uncommitted work could be reused; the commit id was impossible without git → fixed.
- The queue call was not counted as Build; a named mode was replaced silently; G1 alone read as signed; the last closed queue sprint still started a run → fixed.
- After the first reread: the line for a named mode comes first, and a failure the owner already accepted is not asked again. Owner, by popup: "Fix and reread once (Recommended)". The second reread found the skill text sound.
- Its two changelog corrections were applied as the reader worded them and not reread.
- Kept as designed: of two sign-offs the later one counts for a resume. One reader noted this can hide a commit made between them; a sprint-level sign-off on a member already in progress runs the same check first.
The wording grew past the approved draft in these places: asking when `quick` or `mvp` is named on a queue, and closing on a failure the owner already accepted. No live run was made.

### 2026-12-29 | progress | T1, last kept finding fixed on the owner's word
Owner message: "fix all findings once the second review lands". Both reviews were already in. This replaces the "Kept as designed" point above and the approved design's "latest recorded sign-off".
- A resume now counts from the earliest sign-off this sprint recorded, never one from before `plan_commit`, so a commit made between two sign-offs is no longer hidden. Codex reread six cases: sound, boxes 1 and 4 still hold.
- `CHANGELOG.md`: Codex reread the two unchecked clauses. One was sound. The other left out a missing check the owner had accepted; it was corrected as reported, and that last wording was not reread.

### 2026-12-29 | close | 1 of 1 members delivered, 4 of 4 boxes
Pre-close: TASK-777 is in `done/`, its Done when is unchanged since `b1ea5b25` apart from ticks, and no handoff entry is open. The integrated text was reviewed as the T1 entries above record. No system-verify command was run: this repository uses independent text review instead (`docs/QA.md`).
Not reread: the last wording change in `CHANGELOG.md` (`9a1fb2d0`).
See the [Retro](../SPRINT-206-reach-every-safety-step.md#retro).
