---
owner: Maintainer
last_updated: 2026-12-29
status: current
update_trigger: rotated out of the root CHANGELOG at a new MINOR (STANDARD §11)
---

# lean-flow — Changelog v2.31.x (rotated)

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
