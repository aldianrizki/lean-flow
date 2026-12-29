---
owner: Maintainer
last_updated: 2026-12-29
update_trigger: Sprint completed and changes reflected in docs
status: current
---

# lean-flow — Changelog

<!-- Prepend new sprints — newest first. Append-only; never edit past blocks. -->

> **Older than the two minors below** → [`docs/changelog/`](docs/changelog/) — rotated verbatim at
> each new MINOR and reachable only from here (STANDARD §11).

---

## v2.33.2 — the same checks from every way in (2026-12-29)

**PATCH**: three fixes to queues and closing, and a narrower review rule; no new skill. Built in SPRINT-207. Independent readers compared the old and new text. The review rule was also seen working in one live run; the fixes were not run live. A few small gaps around dropped queues remain, planned as TASK-779.

### Fixed
- `/prime` now recognises sprints signed as a queue. It names the queue and points to `/flow`, or lists what an unsigned one is missing; it no longer suggests a single-task mode or a direct close for them. Root cause: it looked only for active sprints and knew nothing about queues.
- A queue whose signing stopped halfway is now recognised by `/prime`, `/flow`, `sprint-bulk` and close. A sprint of it that did not have its queue line yet could be treated as an ordinary one and started without the queue's limits. Root cause: each entry point had its own test for what belongs to a queue and what counts as signed, and the line was written only at the end of signing. There is now one test, and the line is written when each sprint is promoted. If you drop a queue before it is fully signed, there is now a written way to turn its sprints back into ordinary ones.
- `/lean-doc-generator close` run on its own now stops when the sprint has no system-verify result that still counts and no owner ruling. A sprint in a queue is stricter: your ruling cannot stand in for a failed or missing result, and it also needs a clear combined review and nothing parked. Root cause: `/flow`, `sprint-bulk` and the queue rules asked for the check, the close procedure itself did not, and only `/flow` said when an earlier result may be reused. That rule now sits in one place, and all of them follow it.

### Changed
- A review that finds nothing gets a second look only when the change is high-consequence: a rule or contract change, a sensitive area such as permissions, data, money or deployment, secrets, or a change large or risky enough for the full `/code-review`. An ordinary small change no longer needs one. The orchestrator now says this where it sends the reviewer; before, the rule asked for a second look every time and was skipped. Untested branches and boundary cases are now asked for in the first review of any change that touches tests.

---

## v2.33.1 — three skipped safety steps connected (2026-12-29)

**PATCH**: three fixes to safety steps that some ways into the loop skipped; no new skill. Built in SPRINT-206. Independent readers compared the old and new text on 20 cases; no live session was run. `/prime` does not see a planned queue yet, and a close run on its own does not check system-verify; both are planned as TASK-778.

### Fixed
- Resuming a sprint task in `quick` or `mvp` now looks for commits nobody accounted for before it writes anything, as `sprint-bulk` already did. Root cause: the check was written only into `sprint-bulk`'s own steps (TASK-777).
- `/flow` now recognises a signed queue whose sprints are all still planned and follows the queue rules. It names what an unsigned queue is missing and never starts it, and it no longer offers a single-task mode for a queue on its own; if you name one, it asks which you want, or only suggests the next step when run unattended. Root cause: `/flow` counted only active sprints.
- `/flow` now runs system-verify before it closes a finished sprint outside a queue. It skips the run only when the latest result is a pass, or a failure or missing check you already accepted, that names the commit it checked, nothing is uncommitted, and only that sprint's own records changed since. A failure, or a risky change with no check to run, needs your ruling before any rerun; a queue keeps its own retry rules. Root cause: that step was written only into `sprint-bulk`.

---

## v2.33.0 — routine questions once, approvals still separate (2026-12-29)

**MINOR**: how a sprint asks its questions changes; no new skill, the roster stays at 16, and the standard stays spec 0.22.0. Built in SPRINT-203. Tried with Claude Code on one small scratch project, one run for each case; a scope changed after G1, launching unattended on G1 alone, queues, the promote worker, `/flow` and removing text at close were reviewed, not run.

### Changed
- Starting a sprint asks its routine questions in one popup: the checklist and plan, the scope (G1), the design (G2) when it is already prepared and checked, and the run mode. Each stays its own question, so no answer signs another. A refused plan or scope creates nothing, and a refused design builds nothing (TASK-759).
- An approval given there is saved in the sprint file and not asked again unless what you approved changes. `gates_signed` can now name G1 alone, and an unattended run does not start on it.
- Closing a sprint asks about archiving and document refresh in one popup that lists every change. Deleting or compacting text is always a separate question, and release keeps its own step.

---

## v2.32.1 — safer resumes (2026-12-28)

**PATCH**: two fixes to resuming work; no new skill. The commit check was tried in Claude Code on a small scratch project, one run each for a commit to the task's code file and an unrelated commit. A commit to the task or sprint file was not tried; the wording for signed queues was reviewed, not run, and Codex was not tried with it.

### Fixed
- Resuming a sprint task now looks at the commits made since the gates were signed. If someone else's commit touched the task's own files, its task file or the sprint file, the session stops and asks. It names any other commit and continues (TASK-761). The sprint's own commits count as known only when its log or a ticked box accounts for them, so a run cut off between a commit and its record may ask about that commit. That last part was reviewed, not run. Root cause: no instruction compared new commits with the task, so a resumed session built on top of them without a word.
- The overnight guide repeats the permission flags whenever a session is resumed. Root cause: Claude Code does not keep `--tools`, `--permission-mode` or `--allowedTools` on resume and returns to your saved default mode, so a read-only session could edit and commit (TASK-760). The loss was reproduced; a resume with the flags repeated was not tested.

---

## v2.32.0 — signed sprints run back to back (2026-12-28)

**MINOR**: new workflow behavior; no new skill, the roster stays at 16, and the standard stays spec 0.22.0. Built in SPRINT-198 and tried on a
small scratch project with Claude Code: killed mid-task, compacted, continued, and stopped for each named reason. Runs of several hours are not
proven yet, and other hosts were not tried.

### Added
- Sign 2 or 3 sprints together and one session runs them back to back. Between sprints it verifies, gets an independent review and rechecks the next design. A sprint with a parked decision stays open while an independent one continues. While you are away it asks nothing; questions wait for the end or your next message. It never pushes, publishes or signs a gate (`orchestrator/references/sprint-queue.md`).
- A ruling you give during a run is written to the host's CONTEXT (lasting) or the sprint's Decisions (this sprint) before work relies on it, read again after a compaction, and quoted to the workers it affects. Suggestions are never saved as rulings, and a newer ruling replaces the old one.
