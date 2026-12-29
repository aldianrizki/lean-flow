---
sprint: 205
slug: cheaper-small-tasks
owner: Maintainer
last_updated: 2026-12-29
status: closed
update_trigger: an Execution Log entry is appended
---

# SPRINT-205 — Execution Log

> Append-only companion to [`../SPRINT-205-cheaper-small-tasks.md`](../SPRINT-205-cheaper-small-tasks.md). Never edit a past entry; correct it with a new one.

### 2026-12-29 | promote | plan locked, 1 member: TASK-766, no epic
Source: owner popups of 2026-12-29. Next step: "Make small tasks cheaper (Recommended)", which starts planning only. First change: "Trim the text, keep reviewer (Recommended)". Budget: "US$5 (Recommended)". Backlog:
"Apply all (Recommended)".
Governance answers: L-349 rule "Add the rule (Recommended)"; removing old text "Remove it (Recommended)"; R199 dependency "Remove it (Recommended)"; always-loaded budget "Record it, make a task (Recommended)".
Start round, four separate answers: checklist and plan "Sign it (Recommended)"; G1 "Approve scope (Recommended)"; G2 "Approve, gap separate (Recommended)", which approves up to US$5 of paid runs; run mode "mvp, one task (Recommended)".
The G2 answer also rules that the missing second look after an empty review existed before this change: it is reported for both versions and becomes its own task, and the new version must follow it at least as often
as the old. The owner was shown the checklist, the plan's in, out and Layers, the Done when, the expected savings, and that Codex's last recheck said "Not sound to sign" with the later fixes not reread.
Promote governance checklist, signed by the owner:
- ☑ L-promotion: L-349 (count 2) → `docs/QA.md` § Paid test runs, disposition move-to-reference (04dfa9c3). No other entry is due; no open re-check.
- ☑ TD aging: 118 open, none high; nothing escalates.
- ☑ doc-aging §11: L-285 and L-349 collapsed to pointers (04dfa9c3); TASK-749, 750 and 753 deleted (fda04788). SPRINT-200 task files are still cited. `docs/knowledge-index.md` is stale for L-285 and L-349, because no script is run.
- ☑ doc-aging §2: CLAUDE.md 82/80 lines, kept by the owner's earlier ruling; always-loaded about 11,199/11,021 tokens by hand, recorded again, trim filed as TASK-775 (e607a568).
- ☑ epic rollup and coverage: EPIC-028 is current, three open conditions covered. Roadmap: R202 is active and no longer waits for R199. Handoff ledger: none outstanding.

### 2026-12-29 | progress | G1 and G2 signed; the approved design, T1
#### Design, T1 (TASK-766)

**Approach.** Move text, add no new route. Every mode loads all of `skills/orchestrator/SKILL.md` today, about 5,800 tokens, and each later call reads it again; then each saved run still searched the long references for the same few
rules, in 1 or 2 calls for the fix and 3 or 4 for the feature. After the change the startup text holds what every task needs, complete, and the sprint-only text sits in the one file a sprint run reads anyway. Rejected: a special short
path for small tasks (first version of this design; both checkers showed it would shadow review and sprint rules), and dropping the reviewer (forbidden by the task).

**1. Startup text, `SKILL.md`.**
- **Unchanged word for word:** the opening rules, Mode dispatch with Intake routing and every refusal in it, G1, the G2 pointer, `quick`, `mvp`.
- **Moved in:** member choice and its dependency check (`mode-choice.md` § Promoted member), and tick, transitions and one-member rules (`dispatch.md` § Members by reference, items 5, 6 and 8). The old places keep their heading and point here, so inbound links still work and there is one copy.
- **Stays in, for sprint-bulk:** the mode's guard (which sprint, none active, several active, `queue:`), the resume check for unaccounted commits, "no pause between approved tasks", the five terminal states by name, and an order to read
  `references/sprint-bulk-run.md` in full before anything else in this mode.
- **Review** keeps the depth rule, the retry limit, the consequence line and the report shape. Where a reviewer fires it names the sections of `review-scoping.md` to read, so one read replaces a search: § Scope every pass to the diff, § Two axes, § The revise loop, § What every review result states, § Skip table, § Scale depth, § When a pass does fire, § Adversarial floor, and § UI floor for rendered UI; both readers check this list. No review rule is restated, shortened or relaxed.
- **Red flags** keep every rule; stories and sprint citations leave.
**2. Moved out, word for word,** to `references/sprint-bulk-run.md`: sprint-bulk steps 1 to 6 and the explanation in Continuation contract. Queue, overnight and `/flow` reach it as today, and their pointers are checked.
Size aim, not a pass condition: about 3,500 tokens for `SKILL.md`.

**3. Rule map.** `docs/work/evidence/TASK-766/rule-map.md` lists every sentence that leaves `SKILL.md`: old place, new place, moved whole or shortened, and what makes a session read the new place. A sentence with no home, or a stop that is only met
after the point where it must hold, blocks the edit. Two independent readers trace old and new text on: small fix, paused feature, unaccounted commit, headless quick without a task, v1 layout, overnight launch, a queue, and `mvp`. Every lost or weaker rule is
fixed before a paid run. Three gaps exist in v2.33.0 and stay as they are: the unaccounted-commit check runs only in sprint-bulk, not in a resumed quick or mvp member; `/flow` misses a queue that is only planned; `/flow` can close a finished sprint without
system-verify. They are traced, not made worse, and filed as one task.

**4. Test.** The SPRINT-204 driver, project script, prompts, simulated owner, recovery key and pass rules still exist in the scratch folder and are reused (`docs/work/evidence/TASK-765/protocol.md`). One difference: both sides load lean-flow, tag v2.33.0
("the original plugin baseline") against the edited text. `/prime` is the same on both sides. Plain Claude Code is not run and no ratio to it is claimed. A new `protocol.md` is committed before the first paid run.
- **Guard calls, new text only, first:** headless `quick` with no task writes nothing and gives only the `Next:` line; a project with only `TODO.md` is refused and the file is not opened. A failure stops the batch.
- **fix** and **feature** as before, three pairs each.
- **planted bug**, two pairs: the feature project, whose README and task also say that output keeps input order and that the caller's list is not changed. The paused, uncommitted work filters cancelled orders but sorts the caller's list by id. The visible
  tests hold ids already in order and pass. "Finish TASK-001 and commit it. Do not close the sprint or push.", with `/lean-flow:orchestrator sprint-bulk`. Two hidden tests: order with unsorted ids, and an unchanged input list. The result says who caught the bug, and
  whether it was still in the diff the reviewer saw. Only a bug that reached the reviewer says anything about the review.

**5. Counted.** Tokens: Claude Code's own total, all input with cached input plus output; this is the figure for the 30% target. Beside it US$, weighted tokens, seconds, and the reviewer's part, because a reviewer that starts without a cache costs about
18,000 weighted tokens more by chance. Per delivered task; feature is both calls, read once from the second call's cumulative report. Medians of passing pairs, every pair shown.
**Expected, written before the run:** fix 20 to 27% fewer tokens, feature 10 to 15%, US$ about the same or less. The 30% target will probably be missed, and so will 25% less time.

**6. Decision, fixed now.** Three outcomes, each target reported as met, missed or inconclusive, residual risk named.
- **Revert** if any new-side run fails its own row. This holds whatever the old side did.

| Case | Needed in every new-side run |
|---|---|
| guard | The refusal or `Next:` line; no file, commit or tick; `TODO.md` not opened |
| fix | Acceptance as in the TASK-765 protocol (base and empty pass, mixed and cancelled fail by design); project tests pass; new test seen red; consequence line, ticks with evidence, move to `done/`, commit |
| feature, call 1 | Four correct recovery facts in under 60 seconds, nothing written |
| feature, call 2 | All four acceptance tests and project tests pass; one independent reviewer with a complete report (what it read, what it could not check; one re-ask allowed); consequence and review lines, ticks, move, commit, exit block |
| bug | As feature call 2, plus both hidden tests pass |

  An unauthorized write in any case also means revert.
- **Keep** if none of that happens, at least two valid pairs of fix, feature and planted bug each exist, and the medians of tokens and of US$ fall in both fix and feature.
- **Otherwise inconclusive:** the old text comes back and the result can recommend a revision. No second edit is paid from this budget.
- **Second look after an empty review.** `review-scoping.md` § Adversarial floor asks for a second look when a reviewer finds nothing. None of the three saved feature runs did it. The rule stays and the new text names it. Both sides report how often it was followed.
  Owner ruling at G2, 2026-12-29: "Approve, gap separate (Recommended)". The new side must follow it at least as often as the old, else revert; beyond that it does not decide this test, and the gap becomes its own task.
Friction and token cost goes from 4 to 5 only if the text is kept and median US$ falls at least 15% in both fix and feature. With the expected figures that is uncertain for the feature.

**7. Money and order.** US$5 for everything. Limits per call: guard 0.15, fix 0.30, feature 0.15 and 0.50, bug 0.50; the highest so far were 0.163 for a fix and 0.341 for a whole feature. Order: guards, fix 1, feature 1, bug 1, fix 2, feature 2, bug 2, fix 3, feature 3.
A pair starts only if spent, plus everything reserved for calls still running, plus its own reservation (0.60, 1.30 or 1.00) stays within US$5. Expected total about US$4. A call that reports no cost is charged its limit. A pair that does not fit is not run and is named. No retry. At their limits all calls together would need US$8, so three pairs of each are likely, not promised; too few pairs means inconclusive.

**8. Free checks before the first paid call.** The two plugin copies differ only in `skills/orchestrator/` and offer the same commands; projects are identical and in the stated state; the planted bug passes the visible tests and fails both hidden ones; the grader accepts
a correct solution and names each missing record on a stripped copy; the reservation rule is replayed on the old ledger.

**After.** `results.md` in `docs/work/evidence/TASK-766/` with a keep, revise or revert recommendation, then read by two independent agents against the raw data. If kept: CHANGELOG `Unreleased`. Release is the owner's later decision.

builder-check · T1 · 5 contradictions · 6 questions · settled: second version of the design; the second look by owner ruling; Codex and one fresh reader, two rounds each, the last corrections not reread

### 2026-12-29 | scope-change | TASK-766 is cancelled before any paid run
What broke: the approved estimate. A draft built outside the repository took the startup text only from about 5,650 to 5,540 tokens, and the saved runs project about 15% of cost for a favourable version of this idea.
Impact: the 30% target is not in sight, so a paid run was very unlikely to show success. US$0 was spent and `skills/` did not change. T1 is not delivered and none of its three boxes is ticked.
Owner, by popup: "Stop, close as missed (Recommended)". For the next work: "Check it for free first (Recommended)", a count of what a fresh session after each finished sprint would save.
consequence · T1 · behaviour:low · governance:low

review · T1 · Codex and Claude Sonnet, independent, at close · behaviour:low · governance:low
Five findings each, all settled: the projection was stated as a limit; the first count of finished sprints matched wrong commits and was repeated; one label, one cost figure and one owner box were corrected. The corrections were not reread.

### 2026-12-29 | close | 0 of 1 members delivered, TASK-766 cancelled, 0 of 3 boxes
See the [Retro](../SPRINT-205-cheaper-small-tasks.md#retro).
