---
owner: Maintainer
last_updated: 2026-12-28
update_trigger: Sprint completed and changes reflected in docs
status: current
---

# lean-flow — Changelog

<!-- Prepend new sprints — newest first. Append-only; never edit past blocks. -->

> **Older than the two minors below** → [`docs/changelog/`](docs/changelog/) — rotated verbatim at
> each new MINOR and reachable only from here (STANDARD §11).

---

## Unreleased

Built in SPRINT-203. Tried with Claude Code on one small scratch project, one run for each case; queues, the promote worker, `/flow` and removing text at close were reviewed, not run.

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

---

## v2.31.1 — the repository's new address (2026-12-28)

**PATCH**: no skill or workflow change.

### Fixed
- The plugin files, README and install guides use the repository's new address, `aldianrizki/lean-flow` (TASK-770). Root cause: the GitHub account was renamed and only GitHub's redirect kept installs working. If you installed from the old address, remove the marketplace, add it again from the new address and reinstall.

---

## v2.31.0 — approvals and reviews that follow the work (2026-12-28)

**MINOR**: workflow behavior changes; no new skill, the roster stays at 16, and the standard stays spec 0.22.0. A lane keeps its
whole sprint, `quick` asks for scope with the goal in view, and the design and batch rules load only when a mode needs them.
SPRINT-197, prepared on independent agent reviews of the shipped text and installed runs on Claude Code and Codex.

### Changed
- `quick` includes the goal in the scope prompt. Choosing a route still requires separate scope approval. Work outside a sprint records review evidence in the task report. Design and batch instructions load when those modes need them.
- The inline commit editor skips the pattern catalogs for a single English subject with no body. It still checks facts and preserves prefixes and trailers. Messages with a body, mixed or Indonesian text, or unclear boundaries keep the full pass.
- A lane now owns its whole sprint: at each task boundary, with a clean worktree and no held worker, park on a live worker or pending popup, the coordinator clears it and relaunches it from the sprint record, with no `/handoff`; `/handoff` stays for a stop mid-task. Only a fresh session runs `/prime`; an adopted session that already primed skips it (coordinator § 8, `/flow`, `/handoff`).

### Fixed
- Headless `quick` without a tracked task now directs you to `/task-decomposer` even on resume. An untracked change requires a live choice in Claude Code or Codex and separate scope approval. The README links to the tested host results.
- `/task-decomposer`'s intake draft check now names the cross-model procedure (brief, `VERDICT:` line, launch rule) itself, so a Codex check no longer improvises its own debate; past the two-round cap a further round needs the owner's explicit ruling, recorded with the round count (TD-321).
- `/lean-doc-generator` init and migrate no longer build a popup with a single option, which the host rejects before the owner sees it: such a question is stated as a note and its value cited `(default, not asked)`, never as an owner answer; `checks:` is never defaulted and its re-ask is a free-text question. The backup check now shows the git commands to inspect, commit and re-check before it asks (TD-324, TD-325).
