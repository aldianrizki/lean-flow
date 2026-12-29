---
sprint: 207
slug: same-checks-from-every-way-in
owner: Maintainer
last_updated: 2026-12-29
status: closed
update_trigger: an Execution Log entry is appended
---

# SPRINT-207 — Execution Log

> Append-only companion to [`../SPRINT-207-same-checks-from-every-way-in.md`](../SPRINT-207-same-checks-from-every-way-in.md). Never edit a past entry; correct it with a new one.

### 2026-12-29 | promote | plan locked, 2 members: TASK-778, TASK-776, no epic
Owner popups of 2026-12-29. Second-look rule: "Only high-consequence (Recommended)". Members: "778 + 776 (Recommended)". Checklist and plan: "Sign it (Recommended)". Run mode: "sprint-bulk (Recommended)".
G1 and G2 were not asked and are not signed. Both tasks come from a Retro, so `/orchestrator` runs the full scope checklist first.
Promote governance checklist, signed by the owner:
- ☑ L-promotion: none due. The one re-check mark, TASK-725 on L-261, is finished.
- ☑ TD aging: 118 open rows, none high; nothing escalates.
- ☑ doc-aging §11: nothing to delete or move.
- ☑ doc-aging §2: CLAUDE.md 82/80 lines, kept by the owner's earlier ruling; always-loaded about 11,199/11,021 tokens by hand, covered by TASK-775.
- ☑ epic rollup and coverage: EPIC-028 is current, three open conditions covered. Roadmap: no active row, and this sprint has none. Handoff ledger: none outstanding.

Plan review: Codex and one Claude Sonnet reader, independent, on the draft at `593c8e1d`. Both confirmed the four gaps. What they found and what was done:
- A direct close could skip the queue's independent review or close over parked work → TASK-778 box 2.
- Close could say a result is missing and then close anyway → it now stops or parks.
- Only `/flow` writes the commit id a reusable pass needs, so a `sprint-bulk` pass would be run twice → one shared place, `dispatch.md`; `mode-choice.md` and `night-run.md` added to T1.
- Active and unsigned queue sprints were missing from the `/prime` box → added.
- The covered cases missed financial, API contract and integration changes, and did not say which reviews count → TASK-776 boxes 1 and 3.
- The draft had loosened the live evidence for the second look → restored.
- The test-boundary check would have been lost on ordinary changes → it moves to their first review.
Codex reread the corrected draft and found one hole left: a failed queue sprint could close on an owner ruling. It was fixed as the reader said; that last sentence was not reread.

The session loaded plugin 2.30.5; this promote followed the repository's own v2.33.1 procedure.

### 2026-12-29 | scope-change | T2: `packs/verification.md` joins its Layers
What broke: the plan listed two skill files, but `packs/verification.md` states the same second-look rule in two places and would contradict the new one. Impact: two short passages and one brief item; no Done when changes. Owner popup: "Add it to T2 (Recommended)". G2 was signed with this in the design.

### 2026-12-29 | progress | G1 and G2 signed; the approved design, T1 and T2
Owner popups: G1 "Approve scope (Recommended)", with reading as proof for T1 (A2) and one observed run for T2. G2 "Approve design (Recommended)".
builder-check · T1 · 4 contradictions · 4 questions · settled: a result without a commit counts in its own session; every caller applies the rule before running the pass; a queue sprint never meets the ordinary `/prime` rungs; records are left out on both sides of the commit test; the combined review is shown by its own Log entry; a ruled FAIL never closes a queue sprint
builder-check · T2 · 1 contradiction · 1 question · settled: the full list of cases stays in `review-scoping.md`; owner ruling on the pack file
The corrected design was not reread; the two final readers check the built text.

#### T1 — Reach system-verify and queues from prime and a direct close

##### Approach
Move the "does this result still count" rule out of `/flow` stage 5 into `dispatch.md` § System verify, which every caller already points to, and let the callers point there. Rejected: a pointer from close to `/flow`, because a stage skill should not read the conductor (ADR-005), and a second copy, which would drift.

##### Exact changes
1. `skills/orchestrator/references/dispatch.md` § System verify, new paragraphs after "Recording the ruling":

   "**When a recorded result still counts — the one rule, for every caller** (`/flow`, `sprint-bulk`, a queue, a direct close). Apply it before running the pass at the end of a sprint, wherever a caller's own step says to run it, and again before the close is written.
   The sprint's records are its file, its log and its member files. Whoever runs the pass ends its line with ` · on <sha>`, the `HEAD` it checked, when nothing outside those records was uncommitted during the run.
   Read the latest `system-verify ·` line in the sprint's Execution Log, and any ruling under it:
   - `FAIL` or `no-gate-discovered(material)` with no ruling under it → the ruling comes before any rerun (unattended → park).
   - `PASS`, `no-gate-discovered(low)`, or a result the owner accepted (`overridden`) → it counts while it names its commit, nothing outside the records is uncommitted, and every later commit changed only the records.
   - The same results with no commit named (uncommitted work, or no git) → they count only in the session that ran them, for this close, while no file outside the records has changed since.
   - Anything else does not count: run the pass. An older `PASS` above a newer line never counts.
   A result that counts is neither run nor asked about again. The owner may also rule to close with a missing or outdated result: `owner-ruling: system-verify — overridden: no current result at <sha>, <reason>`, appended to the Log; it counts by the same test, on the commit it names. In a queue, no ruling lets a sprint close over a `FAIL` (`sprint-queue.md`)."

   In the same section, the sentence "`<ruling>` is `overridden` (close proceeds despite the FAIL)" gains "or despite a missing result".

2. `skills/orchestrator/references/night-run.md` Part 4: the line format gains the optional ending ` [· on <sha>]`, with one sentence: "The ending says which commit was checked; when it is written and when a result still counts → `dispatch.md` § System verify." The retained checker reads only the start of the line, so it is unaffected.

3. `skills/flow/SKILL.md` stage 5: the four sub-lines that hold the rule are replaced by "apply that section's **When a recorded result still counts**: a result that counts is used as it is; otherwise get the ruling it asks for, or run the check as the host defines it and log its line, with the same ruling or park on a bad result." The condition before it and "Never close silently over a bad result. Then `/lean-doc-generator close` …" stay.

4. `skills/lean-doc-generator/references/sprint-by-reference.md` § Close by reference, new paragraph before the numbered steps:

   "**System-verify comes first, whoever called close.** Apply `orchestrator/references/dispatch.md` § System verify, **When a recorded result still counts**. A result that counts → go on, without asking. None that counts → write nothing. Say what is missing and that `/orchestrator sprint-bulk` runs it for a finished sprint, or that the owner may rule to close without it; then stop until one of the two exists (unattended → park).
   **A sprint that carries `queue:`** closes only when `orchestrator/references/sprint-queue.md` § When a sprint has no runnable work left allows it: system verify as that section accepts it (a pass, or an accepted no-gate outcome, never a ruled `FAIL` or a ruled missing result), a Log entry showing the independent review of the sprint's **combined** diff (`review · Tn` lines for single tasks do not show it), and nothing parked. When the queue itself calls close, those steps have just run and are not repeated. A ruling never stands in for one of these. Any of them missing → write nothing, name it, point to that section and stop."

   Step 1's "After your pre-close verification" becomes "After that and the folder and freeze checks above".

5. `skills/orchestrator/references/mode-choice.md` § Recommendation and options, before "A finished sprint": "A sprint that carries `queue:` gets no recommendation and no options from this table: `sprint-queue.md` decides what runs and how it closes. An explicitly named `quick` or `mvp` is still never replaced silently."

6. `skills/prime/SKILL.md`
   a. § Resolution, after the active-sprint sentence: "A **queue** = every top-level sprint file, `active` or `planned`, whose frontmatter carries `queue:`; read the same two parts. Signed or not → `orchestrator/references/sprint-queue.md` § Signing: every field it asks for is there, none holds a placeholder, and `gates_signed:` names G1 and G2. With no such sprint, skip the queue rules."
   b. Step 6, a first rung, before the finished-sprint rung: "a **queue** → this rung alone for every sprint in it; the active-sprint rungs below are for sprints without `queue:`. An ordinary active sprint in the same stream goes first, and the `Queue:` row then names the step that continues the queue after it. A signed one → `/flow`, naming the queue and what `/flow` does next: go on with the active sprint (open members), take it through the queue's closing steps (finished but still `active`), or, with none active, choose the next planned one by the queue's own rules. Prime never works out which one may start. Never a single-task mode, never a direct close. An unsigned one → name each missing field; no start is offered."
   c. The report gains a `Queue:` row, `SPRINT-A > SPRINT-B · signed · /flow goes on with SPRINT-A (2 open)` or `· unsigned: <missing>`, shown only when a queue exists, also beside an ordinary active sprint. The allowed-reads red flag names `sprint-queue.md` § Signing for that row.

7. `CHANGELOG.md`: a new `## Unreleased` block above v2.33.1 with a `### Fixed` list: one line for prime, one for close, each with its root cause, saying the text was reviewed by reading and not run.

##### Verification
All four boxes are judgment ticks: no mechanical method reaches agent behaviour from text, and this repository runs no scripts (`docs/QA.md`). Two independent readers trace old and new text on: a signed queue all planned; one closed and one planned; active with open members; finished but active; unsigned; a queue beside an ordinary active sprint; ordinary active and finished sprints; a direct close with no result, a current pass, a pass followed by a work commit, a pass followed by a failure, an accepted failure, no gate low and material, no git; a direct close of a queue sprint missing its review; and a clean pass from `/flow`, `sprint-bulk` and a queue reaching close.

##### Business facts
Humans approve gates and nothing closes silently. Every new stop asks or parks. `/prime` stays read-only.

#### T2 — Limit the second look to high-consequence changes

##### Approach
Keep the section and its heading's first words, so existing pointers still resolve. Narrow its trigger with the classes `dispatch.md` § System verify already defines, and add one sentence to the review step itself. Rejected: a new recorded field for "covered", because the consequence line plus the diff already show it and a new field would be new machinery.

##### Exact changes
1. `skills/orchestrator/references/review-scoping.md`, last-but-one section becomes:

   "## Adversarial floor — an empty first review of a high-consequence change

   When the first review of a diff finds nothing and the change is covered, send **one** scoped reviewer a second look with an assume-guilty framing, *"a flaw exists in this diff; find it"*, before accepting the clean pass. LLM reviewers under-report. (bmad-method K5.)

   Covered, by owner ruling of 2026-12-29 (lean-flow SPRINT-207):
   - `governance:high`;
   - any material class named in `dispatch.md` § System verify other than an ordinary behaviour change;
   - secrets or data exposure;
   - a diff that got the full `/code-review`;
   - any case where this is unclear.

   Not covered: a review with findings, an ordinary small behaviour change, `/security-review`, a draft review, and the re-review after a fix. When several reviewers form the first review, it is empty only if all of them found nothing, and there is still one second look. What the second look finds enters the revise loop like any first finding. This section removes no review another rule requires. Say in the review report that the second look ran and what it found."

2. Same file, § Scope every pass to the diff, one more brief item: "on a **test-touching** diff, the request to list the untested branches and boundary cases, in the first review and in any second look;".

3. `skills/orchestrator/SKILL.md` § Review, after the routing paragraph: "**A first review that finds nothing on a high-consequence change is not accepted yet**: send one second look first. Covered are `governance:high` and the sensitive classes listed in `references/review-scoping.md` § Adversarial floor; unclear counts as covered, an ordinary small behaviour change does not."
   The full list stays in that one section.

4. `packs/verification.md` (added by the scope-change above): step 5 and the risk-policy sentence "Never accept a zero-finding pass unrepeated" take the same trigger in the pack's own words, and the test-boundary request moves to step 3's brief. `packs/` is a second statement of the rule for people who use the pack without the skills; left alone, it would contradict the new rule.

5. `CHANGELOG.md`: a `### Changed` line in the same Unreleased block.

##### Verification
Boxes 1 and 3: judgment ticks by the same two readers, on: a rule change, a one-line billing change, an API contract change, an unclear change, an ordinary small behaviour change with and without tests, a review with findings, a `/security-review`, a re-review after a fix, two reviewers with one empty.
Box 2: the reviews of T1 and T2 are themselves covered (`governance:high`). If one comes back empty, its second look is run and is the evidence. If none does, a fresh agent that is told only to review a small, correct, covered change in a scratch folder by following § Review is the evidence; the coordinator launches it, it costs normal session use and no paid API run, and its transcript is read for the second look.

##### Business facts
The ruling trades some protection on ordinary changes for cost. The design names what is no longer covered and keeps the test-boundary check for everything.

#### Shared files and order
`CHANGELOG.md` is written by T1, then T2. T1 commits first. Everything else has one owner. Both tasks are built inline in this session; the two readers are Codex and one Claude Sonnet agent.

### 2026-12-29 | progress | T1 and T2 built and reviewed; first system-verify failed, findings fixed
consequence · T1 · behaviour:material · governance:high
consequence · T2 · behaviour:material · governance:high
Codex and Claude Sonnet, independent, on `de8a6400`, then four narrow Codex rereads. Owner message: "fix all findings once both reviews land". What changed after the first build:
- A pass names a commit only from a clean tree, and counts only while that commit is `HEAD` or its ancestor; it is logged as soon as the check ends.
- An outdated ruling, or `fixed-and-rerun` without a new result, no longer lets a close through; a ruling for a missing result also works without git.
- A queue's combined review had no log line, although close asked for one → `queue · reviewed`, defined in `review-scoping.md` (a T2 file) because the queue rules were out of scope.
- `/prime` checks the ten envelope parts and matching queue lines, and never says which queue sprint runs.
- An empty `/security-review` does not cancel the second look: one ordinary reviewer still looks at the change; the security pass is not repeated. This is the coordinator's reading of TASK-776 box 3.
- The approved design put ` · on <sha>` in its own field and claimed no script was affected. That was wrong: `scripts/night-run.sh` strips only the last field. The commit now sits inside that field; no script changed.
- The orchestrator sentence names the sensitive classes, after the live run showed it was unclear on its own.

T2 live proof: a fresh Sonnet agent, told only to follow the review step, on a one-constant shipping-fee change in a scratch project. First reviewer 05:01:48Z, "no findings on either axis"; one second look 05:02:11Z, "A flaw exists in this diff; find it"; no third. Read from the session transcript (agent ad495b31a9872fb15).

system-verify · FAIL(three-material-text-findings) · independent text review, docs/QA.md on e32985a7
Codex FAIL, Sonnet PASS. All three Codex findings held against the source: a queue sprint could close on a combined review with an open finding; a test-only change with self-review missed the boundary check; the changelog gave a wrong root cause. Fixed under the same owner message, which was given for the earlier reviews; no result was accepted and the check runs again.

### 2026-12-29 | progress | second system-verify failed on two findings, both fixed
system-verify · FAIL(queue-membership-differs, pack-misses-boundary-check) · independent text review, docs/QA.md on c7edbc2c
owner-ruling: system-verify — fixed-and-rerun: owner message of 2026-12-29, "fix any new findings, then close the sprint"
- Codex: a queue whose signing stopped halfway was unsigned for `/prime` and ordinary for `/flow` and `sprint-bulk`. One definition now sits in `mode-choice.md` § Queue membership and signature, and every entry point reads it. The queue rules in `sprint-queue.md` are unchanged.
- Sonnet: the pack's self-review did not ask for untested branches. It does now.

### 2026-12-29 | progress | third system-verify failed on one finding, fixed
system-verify · FAIL(queue-line-written-too-late) · independent text review, docs/QA.md on 30218d36
owner-ruling: system-verify — fixed-and-rerun: owner message of 2026-12-29, "fix any new findings, then close the sprint"
Sonnet PASS, Codex FAIL. A session that stops before any queue field is written left no sign of the queue. Promote now writes the `queue:` line in each sprint's own `plan locked` commit (`sprint-by-reference.md` § Promoting a queue).

### 2026-12-29 | progress | fourth system-verify failed on one finding, fixed on the owner's word
system-verify · FAIL(no-way-to-drop-a-queue) · independent text review, docs/QA.md on c59f3854
owner-ruling: system-verify — fixed-and-rerun: owner popup of 2026-12-29, "Fix now, then close (Recommended)", told that this adds to how queues are promoted
Sonnet PASS, Codex FAIL. An owner who drops a half-signed queue had no written way back to ordinary sprints. `sprint-by-reference.md` § Promoting a queue now has one, and `mode-choice.md` and `/prime` name it.

### 2026-12-29 | progress | system-verify passed; T1 and T2 done, 7 of 7 boxes
system-verify · PASS · independent text review, docs/QA.md on 3353fd04
Codex and Claude Sonnet both PASS on the last difference; both had read the full text at 30218d36, and QA.md lets findings stand for unchanged text.
review · T1 · scoped-reviewer · behaviour:material · governance:high
review · T2 · scoped-reviewer · behaviour:material · governance:high
The build went past the approved design in three places: `/flow` and `sprint-bulk` use the new shared queue definition, promote writes the queue line earlier, and there is a way to drop a queue (owner popup).

### 2026-12-29 | close | 2 of 2 members delivered, 7 of 7 boxes
Pre-close: both members are in `done/`, their Done when is unchanged since `9a9a09d1` apart from ticks, no handoff entry is open, and the system-verify result on `3353fd04` still counts: only sprint records changed since. Owner message: "fix any new findings, then close the sprint".
See the [Retro](../SPRINT-207-same-checks-from-every-way-in.md#retro).
