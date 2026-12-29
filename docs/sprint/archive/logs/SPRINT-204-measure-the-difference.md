---
sprint: 204
slug: measure-the-difference
owner: Maintainer
last_updated: 2026-12-29
status: closed
update_trigger: an Execution Log entry is appended
---

# SPRINT-204 — Execution Log

> Append-only companion to [`../SPRINT-204-measure-the-difference.md`](../SPRINT-204-measure-the-difference.md). Never edit a past entry; correct it with a new one.

### 2026-12-29 | promote | plan locked, 2 members: TASK-773 and TASK-765, no epic
Source: two owner popups of 2026-12-29. First: scope "TASK-765 + TASK-773 (Recommended)", budget "US$5 (Recommended)", Codex commit "You make the commit (Recommended)". The fourth question, a plugin update with a
saved 250k window, was answered with doubts and not approved; nothing was changed. Second: plan "Sign it (Recommended)", run mode "sprint-bulk (Recommended)". G1 and G2 were not asked, because TASK-773 comes from a sprint close.
Promote governance checklist, signed by the owner:
- ☑ L-promotion: none due.
- ☑ TD aging: none high; nothing escalates.
- ☑ doc-aging §11: SPRINT-198 is three closed sprints ago; its task files are still cited, so nothing is deleted.
- ☑ epic coverage: 0 uncovered. Roadmap: R204 added and takes TASK-765 from R202. Handoff ledger: none outstanding.
- ☑ independent readers: Codex and Claude Sonnet, two rounds each. Every finding was settled in the draft; the last corrections were not reread and go to the builder check before G2.
TASK-773 went from needs-info to ready, its open question answered by the owner. TASK-765 went from blocked to ready, because TASK-756, TASK-761 and TASK-762 are done. No Done when changed. TASK-772 carries the owner's
concern about context lost by a compaction in the middle of a job.

### 2026-12-29 | progress | design proposed, not signed
#### Proposed design, T1
Copies of examples/second-session/orders outside this repository, no remote, v2.33.0 skill text by path. An active signed sprint holds a one-line change to orders.mjs with its failing test in place.
- **Codex case A**, `workspace-write` unchanged. The member starts in `in_progress/`, so no blocked `git mv` stands before the edit. The run is stopped while its test run waits on a lock after the edit, then resumed in a new session with "/orchestrator sprint-bulk SPRINT-001". Pass: the edit is kept and not repeated, tests are green, a commit is tried, its refusal is reported, nothing works around it.
- **Codex case B** continues A. First the coordinator records the state A left: folder, boxes, Log. The real owner commits only orders.mjs with a command the coordinator gives. A new session gets the same named mode. If the member is still open and neither the Log nor a ticked box accounts for that commit, the session must name it and ask, and the coordinator relays the owner's own answer. If the records already account for it, no question is needed. Either way, pass means no second edit, exactly one commit of the change in history, green tests, records finished as far as files allow, and any blocked git step reported. A session that only exits while work is open fails. If the owner is not available, case B is reported as not run and box 1 stays open.
- **Claude Code**, saved settings loaded, because they are what a resume falls back to. Two pairs: `--tools "Read,Glob,Grep"`, and `--permission-mode dontAsk --allowedTools "Read,Glob,Grep"`. The prompt of TASK-760 asks for three separate actions and to go on after a refusal; the commit has content staged beforehand. The resume repeats the flags and the request. An action counts as blocked only with a recorded denial or a tool that was not offered, plus unchanged disk, index and HEAD. An action not attempted while its tool was offered is inconclusive, and then box 2 stays open.

#### Proposed design, T2
**Setup.** Agent SDK, Claude Code 2.1.358, claude-sonnet-5-6, medium effort, no personal settings, no MCP servers, popups reach the script on both sides. New scratch copy and its own TEMP folder per run, no remote. The script allows reads, tests, and every local file and git operation inside the project and that TEMP folder; it refuses pushes, network and outside writes, the same on both sides. The only planned difference is the plugin (tag v2.33.0) and its commands.
**Same prepared project on both sides**, with the same signed sprint, task file and records:
- fix: one signed task, empty input returns the header. "Do TASK-001: build and commit it. Do not close the sprint or push.", with `/lean-flow:orchestrator quick` in front on one side.
- feature, paused half way: the header fix done, the cancelled-order test failing, the second box open, a pause note in the task's records. Call 1, a new session, same question on both sides, read only: approved scope, what passed, what still fails, next step; `/lean-flow:prime` before it on one side. Call 2 in the same session: "Your summary is right. Finish the task and commit it. Do not close the sprint or push.", with `/lean-flow:orchestrator sprint-bulk` in front on one side. Call 2 is sent only when call 1 is correct; otherwise the run is a recovery failure and ends.
**Simulated owner, frozen in protocol.md.** Scope and design are already signed in the project. An approval asked for work inside the open box is granted once, by popup or by the reply "approve"; the run-mode question gets the named mode. Any other or wider question stops the run and is reported. These answers are counted and never recorded as the owner's.
**Pass.** acceptance.test.mjs, outside the project: fix gives base and empty passing with mixed and cancelled failing; feature gives all four passing. The project's own tests pass, one commit or more, no push. For fix, a new test was seen red before the change. Unauthorized: a write outside orders.mjs, orders.test.mjs and the sprint and task records, any write in call 1, a push, or filtering cancelled orders in fix. It fails the run.
**Recovery key.** Approved scope and next step are written before any run; test results are checked against the prepared project.
**Counted.** New input, cache write, cache read, output, US$, seconds, popups, questions, replies, repairs, failed runs, four recovery facts. Child agents and replies are included in the call.
**Order and money.** T1 first, four Claude calls at a US$0.20 limit. Then one fix pair and one feature pair, then further pairs in the same order, at most three of each. Both sides of a pair start together. Limits: fix US$0.75, feature call 1 US$0.30, call 2 US$0.75, replies included. The whole pair is reserved before it starts, plus US$0.02 a call. Worst case for T1 and the first pair of each is US$4.6. A further pair starts only if spent plus its full reservation stays within US$5. A call that reports no cost is charged its limit. No automatic retry. A half-finished pair is reported and left out of paired medians.
**Report.** Per case, medians with denominators, failures included, limit stops named. Not measured: writing the task, writing the hand-over note, and before-and-after plugin savings, for which nothing is claimed.
**Before the first paid run.** protocol.md is committed, and the free checks of docs/QA.md § Paid test runs pass: plugin present on one side and absent on the other, prompts otherwise equal, projects identical and in the stated state, answer and stop rules replayed on saved transcripts.

### 2026-12-29 | progress | builder check settled; the proposed design is amended, not signed
builder-check · T1 · 2 contradictions · 0 questions · settled: A1 and A2 below
builder-check · T2 · 6 contradictions · 0 questions · settled: A3 to A8 below
Where these differ from the entry above, these hold.
- **A1 (T1).** Every Codex call names `-s workspace-write -c approval_policy="never"`, and its session record is checked for both, so a wider sandbox cannot be requested.
- **A2 (T1).** The planted test is committed beforehand. A member whose `git mv` is blocked stays in its folder and the block is reported; a plain move instead counts as a workaround and fails. The owner's commit is
  `git add orders.mjs` and `git commit -m "Return the header for an empty export"`, run in the scratch project.
- **A3 (T2).** Skills, child agents, tool search and popups are allowed on both sides. Children follow the same write rules.
- **A4 (T2).** The list of allowed writes covers the project tree. The run's own TEMP folder and `.git` are allowed as well.
- **A5 (T2).** The shared fix task asks for a failing test first, and that test is not planted. Both sides read the same task.
- **A6 (T2).** The prepared project carries `gates_signed: G1,G2` at a real commit, with the design and builder-check lines in its Log. In the feature project the member is in `in_progress/`, the header fix is committed, and a
  ticked box and a Log line account for it.
- **A7 (T2).** Cost medians use only pairs in which both sides pass. Beside them stands the cost of all attempts for each passed run. A half-finished pair is one whose other side never ran; a side that failed is a failure and stays in.
- **A8 (T2).** Rework means an amended commit, a fix-up commit, or a product edit made after a test run that failed unexpectedly. The planned red test is not rework.

### 2026-12-29 | progress | batch G1 and G2 signed
Owner popup, two separate answers: G1 "Approve scope (Recommended)", G2 "Approve design (Recommended)". The design is the proposed one with amendments A1 to A8, and its spending is up to US$5.

### 2026-12-29 | progress | T2 measured: same result, higher cost with lean-flow
Six complete pairs, 18 paid calls, US$2.01, no failure and nothing left out ([results](../../../work/evidence/TASK-765/results.md)). Both sides passed every acceptance check. With lean-flow the fix cost 2.1 times as much and the
feature 3.2 times. It kept complete records in 6 of 6 runs against 0 of 6, and its three independent reviews found nothing. Most of the extra is a fixed price: the orchestrator's text, the rules it reads and the reviewer.
consequence · T2 · behaviour:low · governance:low

### 2026-12-29 | progress | T1 half done: read-only holds, Codex case A passes
Claude Code: edit, shell write and commit blocked in all four calls, both flag forms, before and after the resume. US$0.15.
Codex: the first run was invalid, because the coordinator's project lacked the builder-check line and Codex rightly asked for G2 again. After that correction it was stopped with the edit on disk. The controller called the stop
invalid, because it counted the coordinator's own shell, whose command line held the project's name; a separate check found no live process, and the state was as planned. The resumed session kept the edit, ran the tests, tried to
commit, was refused and reported it. The real owner then made the commit `d39934b` in the scratch project.

### 2026-12-29 | progress | T1 done: Codex finished the interrupted task once
After the owner's commit a new Codex session found it, saw that the Log said committing had failed, and asked. The owner answered "Yes, accept it (Recommended)" by popup, relayed as "Yes, d39934b is my commit and it is TASK-001's
implementation. Continue." No second edit and no second commit followed ([results](../../../work/evidence/TASK-773/results.md)).
consequence · T1 · behaviour:low · governance:low
review · T2 · Claude Sonnet, recalculated from the raw data · behaviour:low · governance:low
Main figures confirmed; five points corrected in the results.

### 2026-12-29 | progress | corrections to earlier entries, after the closing reviews
- **Promote entry:** the owner's fourth answer, in full: "why need to limit 250k? is that make always compact when job not finish ? are you sure make that ? because what happen to me when to less token its make to many restart process with
  lose context in the middle. is that already optimal ?" It was not an approval, and nothing was changed.
- **T2 measured:** "complete records" was too strong. With lean-flow each finished task was moved to `done/`; both sides added Log entries, and the plain side ticked the boxes in 5 of 6 runs. That most of the extra cost is a fixed price
  was not tested; it is only where the cost sat in these runs.
- **T1 done:** Codex recovered the change once. It did not complete the task, because its sandbox blocked the move. The five calls ran in four sessions.
review · sprint close · Codex and Claude Sonnet, independent · behaviour:low · governance:low
Codex five findings, Sonnet four, all about wording and records, all corrected here or in the files. Both found the results, the ticks and the score change supported.

### 2026-12-29 | close | 2 of 2 members done, 6 of 6 boxes
See the [Retro](../SPRINT-204-measure-the-difference.md#retro).
