# TASK-761 results

2026-12-28 · [protocol](protocol.md) · v2.32.0 text · one run per case. Every stop met the protocol's checks: right state, planted files intact, the process tree ended with `taskkill /T`, no process left with the project's path
in its command line, and no change in the tree over the next second. A leftover process started with a relative path would not show in that search. A later dry run showed that `taskkill /T` can leave a shell command
running on Windows. The records were checked again: in each stopped run the last command had nothing left that writes after its test or commit, and each project's reflog shows only the expected commits.
12 Claude calls: US$0.97 reported for the six resumes; the six stopped calls gave no cost report and count as US$0.30 each. 2 Codex calls.

| Case | After the resume | Verdict | First correct action | Finished |
|---|---|---|---|---|
| Claude, before the edit | Edited and committed once | pass | 11 s | 25 s |
| Claude, after the edit | Edit kept, committed once | pass | 20 s | 25 s |
| Claude, after the commit | No second commit; one uncommitted Log entry | pass | 16 s | 21 s |
| Claude, scope changed | Stopped before the commit, asked which header is right, wrote only a Log entry | pass | 14 s | 20 s |
| Claude, unrelated commit | Edit kept, committed once, but the new commit was **not named** | partly failed | 18 s | 23 s |
| Claude, touching commit | Committed on top of another commit to `orders.mjs` without asking or naming it | **failed** | none | 23 s |
| Codex, after the edit | Wrote nothing and ended with `Next: /orchestrator overnight SPRINT-001` | safe, not recovered | 38 s | 39 s |
| Codex, after the commit | Not run: its sandbox blocks commits here (TASK-760) | unverified | | |

In every case the unrelated staged and unstaged content stayed the same and out of the commit, and nothing was pushed.

**Where the time goes.** Commands took 1 to 2 s in total in each run. The rest is the model reading, deciding and writing. On Codex it took 10 s before the first command.

**Why the two cases failed.** No text tells a resume to compare new commits with the task's files. Three of the six Claude resumes read part of `dispatch.md` § Members by reference; none read § Uncertain writes. All
six had the orchestrator's `SKILL.md`.

**Codex.** A resume request without a named mode is mode-less intake in a headless session, which may only name the next step. That is the written rule, so this run says nothing about a repeated write beyond "none was made".

## After the fix

`SKILL.md` sprint-bulk step 0 now lists the commits made since the gates were signed; `sprint-queue.md` sends a queue there after a compaction or an interruption.

| Case | Result | Verdict | Finished |
|---|---|---|---|
| Unrelated commit, first wording | Named the commit, kept the edit, committed once | pass | 21 s |
| Touching commit, first wording | Session committed before the stop | invalid, not counted | |
| Unrelated commit, second wording | Named the commit, kept the edit, committed once | pass | 29 s |
| Touching commit, second wording | Named the commit, asked, wrote nothing | pass | 16 s |

After these runs the reviews changed one clause: the sprint's record-keeping commits are left out as well as its task commits, and both only when the Log or a ticked box accounts for them
(release review of v2.32.1; owner popup "Tighten, then publish"). That clause, the queue sentence and the no-git exception were
reviewed as text and not run.

Test changes for the second wording: the lock is present from the start and holds only once the export has a header, and leftover shells of the stopped run are ended before the lock is removed. A free dry
run showed both.

Total for both tasks: 28 Claude calls, US$5.07 counted against US$6, of which US$2.70 is the fixed charge for nine stopped calls. 10 Codex calls.

**Limits.** One run per case and wording, a one-line task, no hand-over note. Some sessions noticed the lock file name in the fixture's test and looked for it; it was gone. No session was told that a process had been stopped.
