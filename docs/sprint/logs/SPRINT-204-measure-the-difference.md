---
sprint: 204
slug: measure-the-difference
owner: Maintainer
last_updated: 2026-12-29
status: active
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
