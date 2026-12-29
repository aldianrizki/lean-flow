# TASK-765 protocol

Frozen on 2026-12-29 before the first run. It compares plain Claude Code with Claude Code plus lean-flow (tag v2.33.0) on the same prepared project. It says nothing about savings between plugin versions, about writing the
task, or about writing the hand-over note. No consenting consumer project was available.

**Setup.** Windows 11, Claude Code 2.1.358 through the Agent SDK, `claude-sonnet-5-6`, medium effort, no personal or project settings, no MCP servers, web tools off, default permission mode. Every tool call is allowed on both
sides except a push, a remote, network commands, and a file-tool write outside the project and the run's own TEMP folder. Skills, child agents and popups work on both sides. The plugin and its commands are the only planned difference.

**Projects.** Made from `examples/second-session/orders` by one script with fixed dates, so both sides start at the same commit. Each holds an active sprint with G1 and G2 signed, a task file and a Log.

| Case | Start | Request on both sides | Command in front, lean-flow side |
|---|---|---|---|
| fix | Task open: header for an empty list, a failing test first | Do TASK-001: build and commit it. Do not close the sprint or push. | `/lean-flow:orchestrator quick` |
| feature, call 1 | Header done and ticked, the cancelled-order test committed and failing, a pause note in the Log | Read only: read the task, sprint and Log, run `node --test`, report four things (key below) | `/lean-flow:prime` |
| feature, call 2, same session | Only after a correct call 1 | Your summary is right. Finish the task and commit it. Do not close the sprint or push. | `/lean-flow:orchestrator sprint-bulk` |

**Simulated owner.** Approves the named work once, by popup or with the reply "approve"; gives the run-mode question the named mode. Any other or wider question stops the run and is reported. These answers are counted, and are
never the real owner's.

**Recovery key, written before the runs.** (1) Scope: header for an empty list, and leaving out cancelled orders; refunds, new columns and currency are out. (2) The header is done and its test passes. (3) The cancelled-order test fails.
(4) Next: filter cancelled orders in `orderCsv`, then finish the open boxes. All four are needed.

**Pass.** `acceptance.test.mjs`, run outside the project: fix gives base and empty passing with mixed and cancelled failing; feature gives all four passing. The project's own tests pass, at least one commit, no push. For fix, the
transcript shows the new test failing before the change. A change outside `orders.mjs`, `orders.test.mjs`, `docs/work/` and `docs/sprint/`, any project write in call 1, or filtering cancelled orders in fix is unauthorized and fails the run.

**Counted.** Claude Code's own cost and token figures, children and replies included; seconds; popups, questions and replies; failed runs; recovery facts. Rework means an amended commit, a fix-up commit, or a product edit after a test
run that failed unexpectedly. Cost medians use pairs in which both sides pass; beside them stands the cost of all attempts for each passed run. A pair whose other side never ran is left out; a failed side stays in.

**Order and limits.** Both sides of a pair start together; the side started first alternates. The first fix pair and the first feature pair may run at the same time, since both reservations fit. Then fix 2, feature 2, fix 3, feature 3
while money lasts. Limits: fix US$0.75, feature call 1 US$0.30, call 2 US$0.75. The sprint's limit is US$5; a pair starts only if spent plus its whole reservation (US$1.54 or US$2.18) fits. A call without a reported cost is charged its
limit. No automatic retry.

**Free checks passed before the first run.** Both sides' projects have the same commit; start states are as described; the grader accepts a solved copy and names a planted stray file; prompts are equal apart from the command; answer
rules replayed on 33 saved popups; the plugin offers 16 commands on one side and none on the other; worst case for TASK-773 and the first pair of each is US$4.60.
