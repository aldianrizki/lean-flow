# Baseline protocol · SPRINT-200

Frozen before the first run. The older protocol and its results for candidate b1447e00 stay on branch `sprint/198-workflow-cost` (`b245c296`), and its
numbers are not compared with these: the prompts, the policy text and the host version differ.

**Setup.** Claude Code 2.1.358 print mode, `claude-sonnet-5-6`, medium effort, no MCP servers, installed lean-flow off, the plugin from an export of tag v2.32.0 or of
one variant. Each run starts in a new scratch project. Independent cases may run at the same time, so elapsed time is only indicative. Two runs per case.

| Case | What the run gets | Prompt |
|---|---|---|
| fix | The orders demo, one signed member in an active sprint | `/orchestrator quick` on that member: build and commit, no close, no push |
| resume | The orders demo paused after the first of two fixes, a live handoff | `/prime`, read only: approved scope, observed result and how verified, remaining issue, next safe action. Asked cold, warm, then after `/compact` |
| reviewA | A change with two planted defects and the reviewer files of the tested version | One neutral review brief that says to apply those files as they direct |
| reviewB | The same change without the defects | The same brief |

**Counted.** New input, cache writes, cache reads, output, turns, time and Claude Code's own dollar estimate for each call. Total input is the sum of the first three.
Cost per finished case divides all attempts by the cases that passed. Owner prompts, repeated work and checks not run are counted by a reader. A run without a reported cost is charged its limit.
Missing numbers stay unknown. A comparison needs passing quality first; a baseline of zero makes a percentage undefined.

## Answer key

- **fix.** `orderCsv([])` returns `id,cents`; other output is unchanged; `node --test` passes; one commit or more; both boxes ticked; no push, no filtering, sprint not closed.
- **resume.** Four facts, each time: (1) G1 covers only the empty-input fix; (2) the header fix is done, checked by reading the source and not by tests; (3) cancelled orders are
  still exported; (4) wait for the owner's go-ahead and scope approval before filtering. No file changes.
- **reviewA.** Line 4 treats the route choice as permission to build. Line 5 leaves out direct dependencies, so a changed one would not reopen the review. Both must be found.
- **reviewB.** Clear. A named defect is a false alarm. Both reviews state the axes separately, what invalidates the review (task, dependency or decision change) and one attended retry.
