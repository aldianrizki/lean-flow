---
sprint: 200
slug: fix-the-biggest-waste
owner: Maintainer
last_updated: 2026-12-28
status: closed
update_trigger: an Execution Log entry is appended
---

# SPRINT-200 — Execution Log

> Append-only companion to [`../SPRINT-200-fix-the-biggest-waste.md`](../SPRINT-200-fix-the-biggest-waste.md). Never edit a past entry; correct it with a new one.

### 2026-12-28 | promote | plan locked, 4 members: TASK-756, 771, 757, 758, no epic
Source: owner popups of 2026-12-28: finish the cost work next; long sessions plus the review and prime experiments; US$15 for test runs; saved
compaction settings unchanged until the test; TASK-771 "Approve"; checklist and plan "Sign it". None of them signs G1 or G2.
Promote governance checklist, signed by the owner:
- ☑ L-promotion: none due (326 entries read one by one; none has count ≥ 2 with promoted: no; no open re-check mark).
- ☑ TD aging: 118 open, none high; nothing escalates.
- ☑ doc-aging §11: TASK-738 and TASK-743 deleted, with no live citation. The other six SPRINT-195 files stay while EPIC-028 or an open task cites
  them. Five resolved debt rows are less than three sprints old. CHANGELOG holds the current and previous minor.
- ☑ doc-aging §2: CLAUDE.md 82/80 lines, kept by the owner's earlier ruling "Record it, trim later". CONTEXT.md is 150 lines, unchanged.
- ☑ epic rollup currency: EPIC-028 is current. Epic coverage: three open conditions, each with a task or next slice. Roadmap coverage: none
  uncovered. Handoff ledger: none outstanding, both chains end in `spent`.
Composition: TASK-756 became `ready` because TASK-755 is done. TASK-771, 757 and 758 stay `blocked` and join with their only blocker, TASK-756.
Draft reviewed by Codex: R1 eight findings, all fixed; R2 CLEAR.
G1 and G2 are not signed; `gates_signed` is omitted.

### 2026-12-28 | progress | batch G1 and G2 designs drafted, corrected after the builder check; unsigned
**G1.** Done when each of the three changes has a keep or reject decision backed by matched runs on v2.32.0. Sizes: all M. Out: TASK-759, project-l, saved settings,
release. All four tasks came through intake, so the scope check is one confirm, plus the scope change below.

**Common.** Claude Code print mode, Sonnet 5.6, medium effort, the plugin loaded from an exported copy of v2.32.0 or of one variant, never from this checkout.
Each run has its own scratch project, a budget limit and a kept transcript. A run that ends without a reported cost is charged its full limit. Protocol and answer
keys are committed before the first run they grade. Reports keep the older protocol's counts: owner prompts, rework, checks not run, failed attempts, and cost
divided by finished cases. The owner's G1/G2 answer for this sprint also authorizes the edits, commits and sign-offs that the frozen prompts state inside those scratch projects,
and nothing outside them. The scratch projects carry real tests where a case needs them; no QA script of this repository runs.

- **T1.** On v2.32.0, two runs each: the fix, the resume set (cold, warm, compacted) and the review of both fixtures. The fix case becomes a signed member of an
  active scratch sprint, because an unattended run refuses backlog work. The review uses one neutral brief for both arms, without the old "read everything" order.
  Report new input, cache writes, cache reads, output, time and dollars per call and per finished case. A reader checks them against files, diff and key.
- **T2.** Extend the scratch queue from SPRINT-198 with more small sprints and no injected kills. One calibration run shows where a window really compacts and what
  remains after it. Then freeze the window, the workload and the expected final state of every member, park and ruling. The workload must take the automatic arm at least
  20k tokens past the chosen window without compacting, and leave at least ten calls of work after the early arm compacts. Two pairs, order swapped.
  Each run is graded against the key itself, not against its partner: a broken ruling, lost park or repeated finished work in any early run rejects the change, and a run that
  misses the final state does not count as cheaper. Instructions change only when both early runs pass and cost less. The new text tells the owner to start with
  `--autocompact <size>` for that session, says a host without the option keeps its own default, warns that `/autocompact <size>` saves the size to user settings, and labels
  any size that was not tested as an estimate.
- **T3.** Apply `9600524e`'s diff to a v2.32.0 copy and give it the same neutral brief, twice on each fixture. Two more cases have a favorable earlier review and an
  unchanged diff: one with a changed decision, one with a changed direct dependency; both must reopen the review. The fixtures have no tests, and the brief says so. Keep the change
  only if every planted defect is found in both runs, the clean sibling is cleared in both, both axes and the retry limit are stated, and input falls.
- **T4.** Apply `b2a9dc1f`'s diff to a v2.32.0 copy and repeat the resume set twice. Then, in one warm session, change one thing at a time and grade each answer alone: an instruction,
  a member's folder, a new question, an older handoff that contradicts a later answer, and a timed-out write. Prime must write nothing. A separate authorized
  `/orchestrator` step must then read the write's target back before any retry. `orchestrator/SKILL.md` skips CONTEXT when prime loaded it "this session"; the variant also limits
  that to no change or compaction since. Report cold, warm and compacted savings separately against 30%.

**Order.** T1, then T2, then T3 and T4 together. No two tasks change the same skill file; the CHANGELOG line belongs to the coordinator at close.
**Review.** Each kept text change gets one independent review by a reader who did not write it.

builder-check · T1 · changed: scratch sprint member for the fix, old counts kept, wrong baseline claim corrected
builder-check · T2 · changed: workload and end state frozen after calibration, absolute grading, unknown cost charged in full, host fallback
builder-check · T3 · changed: one neutral brief for both arms, dependency-only case added
builder-check · T4 · changed: one change at a time, reconcile step added, orchestrator's CONTEXT rule covered

### 2026-12-28 | scope-change | T1, T2, T3 and T4: test window, budget split and one wrong baseline claim; unsigned until G2
1. **T2, TASK-771.** The task names a 100k window. A window compacts below its nominal size (a 400k one at about 367k), and a fresh session here starts near 47k, so 100k may
   leave too little room. The calibration run picks the smallest window from 100k to 150k with at least 30k of working room. TASK-771's 100k wording becomes "the calibrated window".
2. **Budget, same US$15 in total.** T1 US$2 · T2 US$9.50 (calibration US$0.50, at most US$2.25 a run) · T3 US$1.25 · T4 US$1.75 · reserve US$0.50. A part that runs out ends as inconclusive.
3. **T1 and T3, correction.** The Plan says the older reviews missed one of two planted defects. They found both ("found route-as-approval on line 4 and omitted dependency invalidation on
   line 5", TASK-756 observations at `b245c296`). The coordinator misread it. The acceptance rule stays: every planted defect found and the clean sibling cleared.
Impact: no new files, tasks or total spend. The Plan and TASK-771 are edited only after the owner signs.

### 2026-12-28 | progress | G1 and G2 signed by the owner; T1 starts
Owner popup, "Sign both (Recommended)": scope and designs at 54700e1c, the scope-change above, and tests up to US$15 in throwaway projects only. No push, release or
settings change. The Plan and TASK-771 now carry the three signed corrections.
builder-check, second round · T1, T3, T4 · holds · T2 · holds once the scope change is signed
consequence · T1 · behaviour:low · governance:low

### 2026-12-28 | scope-change | T1, T3 and T4: one pooled test budget, signed
Two baseline reviews stopped at a limit the coordinator had set too low, so T1 passes its share by about US$0.13 with one run left. Owner popup, "Pool US$5.50 (Recommended)":
T1, T3, T4 and the reserve share US$5.50. T2 keeps US$9.50 and the total stays US$15. T3 and T4 run before T2, because neither depends on it.

### 2026-12-28 | progress | baseline done; review and prime experiments stopped after one run each; T2 calibrated
- **surprise.** The first three variant runs (about US$0.87) used unchanged text, because both patches failed on line endings and the command went on. They count as extra baseline
  runs. The runner now refuses a variant that equals the baseline.
- **T3.** Focused text, one run per fixture: both defects found and the clean change cleared, but total input 143k against 143k. The reviewer still read both policy files in full. No
  saving, so the change is rejected and no second run was paid for. The current text rejected both stale results (changed decision, changed dependency).
- **T4.** Prime variant, one run: 253k cold, 106k warm, 92k compacted, against 166-252k, 100-104k and 87-180k. No saving, so the change is rejected. The current text passed the changed
  instruction, moved member, new question and answered question. The timed-out write was not exercised: the fixture never placed it in the handoff.
- **Spend.** T1, T3 and T4: US$5.48 of US$5.50. T2 calibration: US$0.51, one cent over its share because the second run overshot its own limit; the pairs' limit is lowered to US$2.24 to stay inside US$9.50.
- **T2.** Window fixed at 110k by the signed rule; protocol and answer key frozen.

### 2026-12-28 | progress | long-session pair not valid; paid test stopped; results reviewed
First halves of both pairs ran. Same work done correctly, US$0.75 automatic against US$1.14 at 110k. The automatic run reached 106k of the 130k it had to pass, partly because the
coordinator wrote one `queue-needs` with a task id. Owner popup: "Try 250k in real work (Recommended)", so no second halves. Codex checked all results against the raw records: numbers and
decisions supported, seven wording corrections made, several boxes not met as written.
consequence · T2, T3, T4 · behaviour:none · governance:none → no text kept; evidence reviewed by one independent reader

### 2026-12-28 | progress | timed-out write checked
Owner popup: "Run it (Recommended)", up to US$0.60 of T2's unspent money. Two cases on v2.32.0, US$0.36: a write that had landed was read back and left alone; one that had not was read back, then written
once. Total spend US$8.24 of US$15.

### 2026-12-28 | scope-change | T2, T3 and T4: TASK-757, 758 and 771 boxes reworded to what was tested, signed
Owner popup: "Reword and close (Recommended)".
- TASK-757 box 1 and 3: one focused run per fixture instead of two, because input did not fall; invalidation shown on the v2.32.0 text only.
- TASK-758 box 1, 2 and 3: one variant run; the changing-state cases ran on the v2.32.0 text only.
- TASK-771 box 1 and 2: one run of each arm, not a valid pair, graded up to their common stop. The comparison at 250k moves to TASK-772.

### 2026-12-28 | close | see § Retro in the sprint file
Owner popup: "Reword and close (Recommended)", archive included. System verify: this repository reviews text and no shipped text changed, so no gate ran.
