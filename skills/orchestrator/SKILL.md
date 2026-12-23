---
name: orchestrator
description: Use to start, resume or complete a development task or sprint. Quick needs scope approval (G1). MVP and sprint-bulk also need design approval (G2). Overnight consumes a pre-approved Plan. For debugging use /diagnose. For raw intent use /task-decomposer.
argument-hint: "[quick | mvp | sprint-bulk | overnight] [task-or-description]"
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, Agent, Task
user-invocable: true
version: "0.2.0"
---

# orchestrator

Restate the goal once. Humans approve gates. Never self-approve. Reject unknown mode names.
Check layout by listing names before opening repo files. `TODO.md` present and no `docs/work/` → v1 · both present → mixed · only `docs/work/` → v2 (existence only, never content). Refuse v1 or mixed queue operations and point to `/lean-doc-generator migrate`.
Explain that it may be a personal checklist. Offer owner-approved `/lean-doc-generator migrate` or a standalone skill
per `references/mode-choice.md` § A lone TODO.md. In either layout never open the checklist before approval.
For mixed layouts offer migration only.
Before routing/dispatch, read `.claude/CONTEXT.md` (else `CONTEXT.md`, or the host equivalent) in full unless `/prime` loaded it this session: its gates, sprint rules and model tiers bind every commit; missing file → report and use this skill's defaults.
Before recon/design, read only the affected area's section of `docs/architecture/overview.md` (else `docs/ARCHITECTURE.md`, `ARCHITECTURE.md`, or the host equivalent); if absent, report it and locate the area from code and existing docs.

## Mode dispatch
| Mode | Gates | Use when |
|---|---|---|
| `quick` | G1 | single task, small, low risk |
| `mvp` | G1 + G2 | feature work, medium+, multi-step |
| `sprint-bulk` | G1+G2 once | auto-loop the active sprint's members |
| `overnight` | G1+G2 pre-signed | **canonical name** for the unattended headless run of a promoted Plan — `sprint-bulk` under the Part 0 authority contract and the Part 0b continuation contract. **Aliases, all still accepted:** `night-run` · `unattended` · `sprint-bulk unattended` |

**Intake routing — a mode keyword selects the mode, it never bypasses these routing checks.** Run them on every invocation, named mode or not:
- No tracked task → `quick` without a live choice channel or headless `quick` (even resumed or explicitly requesting a one-off) stops without writes or commits. Give `Next: /task-decomposer "<goal>"`. Otherwise run `/task-decomposer` and follow `references/mode-choice.md` § Offer and return. Only an attended owner pick can use § Untracked one-off.
- Intent too **foggy to slice** (decisions unknown — no acceptance criteria writable yet) → `/task-decomposer` **fog-mode** (`--fog`): map the decisions before forcing tasks.
- Task is in an **active sprint** → no mode named: popup per `references/mode-choice.md`, recommended first; a named mode (including one picked at a hand-off) skips it. Named or chosen quick/mvp follows its § Promoted member before dispatch. Headless/unattended mode-less intake → `Next:` only, runs nothing.
- **Backlog only** → headless gives `Next:` only, never builds. Attended: honour an explicit quick pick at hand-off once. Otherwise offer promotion or a quick one-off via the live question tool. A mode keyword alone does not pick a route.
- Asked to **start a night run** on anything that isn't already a promoted Plan → you are the *interactive launcher*, not the run: do feed → promote → pre-flight here, gates and all, and fire the trigger only once pre-flight is green. Never spawn first (→ `${CLAUDE_SKILL_DIR}/references/night-run.md` Part 1a).

## G1 — Scope gate (all modes, always runs)

The request is never the sign-off. Headless `quick` without a tracked task stops without writes at `Next: /task-decomposer`, even on resume. G1 requires explicit owner approval of the shown scope only (popup, approved plan exit or later reply). `overnight` only reads the owner's batch `gates_signed:`. Missing approval or unknown answer → stop with scope and question, write nothing.
- [ ] Goal restated as one verifiable sentence ("done when …")
- [ ] Size estimated S / M / L — an **L splits before proceeding**
- [ ] Files likely touched listed; blast radius understood — a small lookup stays inline; for unfamiliar / mature code whose recon would read many files, **recon via the `Explore` agent** (condition (a), bulky output: impl + tests + deps read in its own context)
- [ ] Out-of-scope explicitly named (what this task will NOT do)
- [ ] Assumptions surfaced and confirmed where they affect behavior

**Fast-path:** for `origin: decomposer`, show the approved scope and ask once whether it still holds. Changed or uncertain → full checklist.
**Every other origin gets the full checklist**, including `close-retro`, `/triage` bugs and `manual` tasks. They never passed the intake grill. Missing `origin:` means ungrilled. Never infer prior scope approval from `tracker:` or the task wording.

## G2 — Design gate (mvp + sprint-bulk)

Before drafting or approving a design, read `references/design-gate.md` in full and complete its checklist.
Missing checklist, unresolved assumptions or missing human approval block implementation.
Check EXISTS, RUNS, REACHES and PROVES for each mechanical verification. Run the fresh builder check before sign-off.
Record G1 and G2 on the mvp task or sprint as applicable. Overnight needs a separate approval envelope.

## Continuation contract — when an unattended run may stop

Follow `references/night-run.md` Parts 0 and 0b. Continue approved tasks without re-confirming between them.
The launcher records exactly one terminal state in the rollup (ADR-016) even if the turn reports success:
`PLAN_EXHAUSTED`, `AUTHORITY_BOUNDARY`, `HARD_FAILURE`, `BUDGET_STOP` or `USER_STOP`.

## Phases

Build routine work inline. Never open secrets, keys, credential files, `.env` or `.env.*`.
Pin existing behaviour inside declared layers first. Route new behaviour to `/tdd`, bugs to `/diagnose`,
hard-to-change code to `/refactor-advisor`, docs/config/spikes directly. Drive `/goal` from acceptance criteria
and clear it at task end. The session owns gates, questions, design, synthesis and merge. Escalate major forks to Fable or `/council`.

Dispatch only for bulky output, disjoint parallel work, isolated review/verification/builder check,
cross-model work, compaction or a worker request. Before dispatch read `references/dispatch.md`
§ Route by classification and the applicable preflight. Name the condition and class model, hand the procedure skill
to the general-purpose worker and paste `references/worker-brief.md` verbatim for builds.
Track the worker per task. Run gates and return fixes or answers to that worker via `SendMessage`.
Do not redo its work or investigate its blocker. For a later process or no resume see `dispatch.md`.
After sprint G2 park worker questions until exit per `sprint-bulk-run.md` § Runtime. Otherwise use the live
question tool or unattended rules. For lanes, new sessions or delegation to an owner-opened session, read
`references/coordinator.md`. A lane is a session.

### quick
1. **Parse** — put the verifiable goal in the scope prompt. Skip a separate restatement confirmation.
2. **G1** — use one G1 approval for the shown scope. A route pick or task draft approval never signs G1.
   Stop on any failed check. Record once in the tracked task (`gates_signed: G1 @ <sha>`, date `YYYY-MM-DD` without git)
   or in the attended one-off commit body per `references/mode-choice.md` § Untracked one-off.
3. **Implement** — execute per Implement routing (new behaviour → `/tdd` by default); flag scope creep the moment it appears.
4. **Self-review** — apply § Review. Low impact on both axes needs only the checklist. Escalate material changes.
5. **Commit** — structured message: `type(scope): summary`; pass it through `/humanizer` embedded mode (format `plain`) unless a fixed template (also mvp step 7 and the sprint-bulk Commit) → `${CLAUDE_SKILL_DIR}/references/dispatch.md` § Commit messages.

### mvp
1. **Parse** → 2. **G1** (record approval immediately per `references/design-gate.md`) → 3. **Grill** if unclear → 4. **G2 Design**
→ 5. **Implement** micro-tasks in order (route by type — new behaviour → `/tdd`), ticking each as its check passes → 6. **Self-review** → 7. **Commit**.

### sprint-bulk
Operates on the active sprint file `docs/sprint/SPRINT-NNN-<slug>.md` and its **members by reference** (ADR-047): the `## Members` paths ∪ every `docs/work/*/TASK-*.md` stamped `sprint: SPRINT-NNN`, each resolved by id in whatever status folder it sits.
A member's DoD is its own `## Done when`; § Plan carries only sprint-scoped meta (`Layers:` · `Depends-on:` · `Cites:`), never DoD. Resolution · tick · transitions · close → `${CLAUDE_SKILL_DIR}/references/dispatch.md` § Members by reference.
0. **Guard** — verify an active sprint (a top-level `docs/sprint/SPRINT-*.md` with `status: active`, never `logs/` or `archive/`) with a member still open — an open `## Done when` `[ ]`, or not yet in `done/`/`cancel/`. No active sprint → halt, redirect to `/lean-doc-generator promote`; every member closed → step 6. More than one active (parallel streams) → ask which sprint to run.
   Resuming from a `/handoff` that lists an uncertain write → read its target back before any retry; a timeout is not a failure (`${CLAUDE_SKILL_DIR}/references/dispatch.md` § Uncertain writes).
1. **Batch G1** — one combined scope pass over the Plan — the pre-run sweep opens here (`references/sprint-bulk-run.md` § Sweep).
2. **Batch G2** — complete § G2 above and `references/sprint-bulk-run.md` § Ownership and sequencing.
   Finish the sweep before dispatch. Settle shared ownership and commit order across tasks and streams.
3. **Sequence** — follow the same section's mandatory preflight before each wave. Halt on failure.
   Parallelize only independent disjoint work in isolated worktrees. The coordinator owns shared records.
4. **Loop** — run each Plan task's implement, review, tick, move and commit sequence in `references/dispatch.md` § Members by reference. From the release containing ADR-045's 2026-11-12 amendment, all of its moves and ticks ride in the task's own work commits; earlier sprints' bare move commits stand;
   with no git (`git rev-parse --git-dir` fails) every move is a plain file move and a tick is checked against the promote entry's snapshot, not `plan_commit` (`/lean-doc-generator` § Without git);
   **append to the sprint Execution Log** (never edit § Plan). Overnight requires `references/night-run.md`
   Part 0, pre-flight and trigger. Follow the Continuation contract above. Always emit the Part 4 rollup
   headed by `run · N of M DoD ticked`, counted over the members' `## Done when` boxes. Include every
   non-green member, even `unattempted`.
5. **Park, continue, ask at the end** — post-G2, attended and overnight follow `references/sprint-bulk-run.md` § Runtime (parks, readiness, task-boundary re-checks and exit frontier). Explicit user stops, budget stops, hard failures and pre-execution gates still halt at once; the exit rollup remains `night-run.md` Part 4.
6. **Close** — every member in `docs/work/done/` or `cancel/` (the host's `check-sprint-by-reference.ts <sprint> --close` gate where it has one, else the plain-git check in dispatch.md § Members by reference)
   → Run system-verify once on the integrated tree after final merge-back (`references/dispatch.md` § System verify). FAIL blocks close (ADR-021). Then `/lean-doc-generator close`. Fixes only → `/release-patch` (PATCH, scans `plan_commit..HEAD`). Features → MINOR by hand.

## Review

Scope each review to the diff and blast radius. Use a fresh isolated context for independent passes.
Consult `references/review-scoping.md` for the skip table, checklist, review axes and retry rules. Classify by
consequence, regardless of file type. Only low behaviour and low governance together qualify for self-review alone. Unclear → material (`dispatch.md` § System verify).

Send each pass’s worst finding per axis for one bounded builder retry, then re-review once and surface unresolved findings.
Automatic when attended. Unattended retries require ADR-022’s named mechanical failure and declared policy. Park judgment calls.

For sprint work, record each lookup immediately in the Execution Log, including self-review decisions:
`consequence · Tn · behaviour:… · governance:…` (TD-092). Keep required review and verification entries.
Outside a sprint, give the review decision and evidence in the task report. Do not create a sprint log.
Cite existing evidence in summaries instead of copying it. Preserve required ticks, signatures and rollups.

Beyond self-review, use one scoped `sonnet` reviewer for governance changes and for small/medium work. Large/high-risk → `/code-review`, behaviour → `/run` + `/verify`, auth/input/secrets → `/security-review`, bug → `/diagnose`.

**Report shape** — open each gate, task or sprint report and confirmation popup with the verdict and next step on one line. Follow with `Progress:`, concise evidence and exactly one `Next:` line. Keep explicit stop-only responses to their prescribed single line.
The sprint-bulk exit rollup is a machine-read contract (night-run.md Part 4) and keeps its own shape, `run · N of M DoD ticked` first; the rule governs the prose around it (TASK-321). `Progress:` gives sprint members done and epic conditions ticked, each N of M with %; a running job adds done/total, % and an ETA (TASK-583).
In every mode, before the report: anything a check created in the working tree (a probe script, a database directory, a cache, a log), gitignored or not, is removed unless the task's declared files include it; what the repo's own tests leave outside the working tree is named in the report, never deleted (deleting it needs a permission an unattended run does not have).

## Red flags

❌ Skipping G1, leaving size L unsplit, expanding scope or ignoring ambiguous requirements.
❌ **Committing through a failing check** — surface the failure, don't bury it.
❌ Changing frozen sprint scope silently. Append `scope-change` to the Execution Log and reconfirm G2 before editing the Plan or a member’s DoD.
❌ **Stale criterion** — log a scope change and get the owner's ruling before ticking. Never round up or reinterpret a measurement to fit (L-088).
❌ **Changing a shipped contract** — read its ADR and name it in the option before offering the change (L-220).
❌ **Inferring authority** — keep safety defaults off. Park unanswered questions, denials and missing channels. Never change scope to avoid a gate.
❌ **Auto-building backlog work** — require the explicit promote or quick choice. An already selected hand-off counts once.
❌ **Launching before readiness** — the interactive launcher verifies promotion and full pre-flight before spawning.
