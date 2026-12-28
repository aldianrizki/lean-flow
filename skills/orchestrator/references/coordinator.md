# Coordinator — running lane sessions across streams

Loaded by `/orchestrator` when work spans several streams or repos and more than one session runs it, or when the
owner asks for a lane or a new session, or opens a session and asks to delegate to it, even while only one session
runs. Goal: one coordinator keeps the lanes aligned without ever standing in for the owner. In-session worktree agents
are `dispatch.md`; this file covers separate sessions.

## 1. When this applies

Multi-stream or multi-repo work may run one coordinator plus one lane session per stream. Inside a stream, one session runs its workers and never relays. Split sessions by stream, never by step.

This file applies as soon as the owner asks for a lane or a new session, or opens a session and asks to delegate work to
it, even while only one session is running. A **lane is a separate Claude session per stream, never an `Agent`
subagent**: an `Agent` dispatch is a worker (`dispatch.md`) and is never called a lane.

The stream rules this relies on: each stream runs one active sprint (its `stream:` frontmatter names it), and a file two
streams both touch is coordinated or sequenced, never built in parallel. Where the host's CONTEXT file has a streams
section, it governs. A single-stream repo with no lane request needs none of this.

## 2. Launching a lane

Start lane sessions outside the editor terminal, so closing the editor does not kill them.

A requested lane goes through this popup and `claude --bg`, never an `Agent` dispatch. The coordinator proposes a
brand-new lane in one popup that shows why the lane is needed and the full brief below, so the owner approves the
reason and the brief, not only the lane's name.
On the owner's yes it launches the lane with `claude --bg`. That popup yes is the authority for a new lane; gate status
still follows the rule below.

**Adopting a session the owner opened.** Find it with `ListAgents` and send it the full brief below, every item, in one
`SendMessage`, never a short handoff. It runs `/prime` first unless it already primed this repo in this session; the
brief carries the rest. Every fresh session (a launch, a rotation or a clear) runs `/prime`.

A lane brief carries:

- **stream** and **sprint** (the lane's one active sprint);
- **worktree** and **branch @ sha** the lane starts from;
- the instruction: "start with `/prime` then `/orchestrator`, working only in the worktree";
- an **inventory of uncommitted state** in that worktree (or "clean");
- **gate status**: each gate (G1, G2) either `signed by record @<sha>`, or `unsigned`, in which case the brief says
  "take your G1/G2 to the owner as a popup in your own session";
- the **sprint delegation**: the lane owns the whole sprint; it commits each member's `progress` entry with or right after the
  member's work, then sends `boundary <Tn>`, and the coordinator clears it (§ 8) with no `/handoff`;
- ceiling `<n>` (default 200k), the mid-task guard: past it mid-task, write `/handoff` and send 'rotate me `<handoff path>`'.
- the **reply requested** (what the lane sends back, and when);
- the **work rule**: routine work inline in the lane; dispatch only on `dispatch.md` § Route by classification's admitted
  conditions; ask your own owner popups; a dispatched worker's `blocked` question is yours to ask (parked post-G2 per
  `sprint-bulk-run.md` § Runtime), and its answer goes back to that worker by `SendMessage`.

A brief never claims a G1 or G2 sign-off the owner did not give. A gate the owner already signed (for example an
owner-signed plan standing as the batch G1/G2) is cited by its record; any other gate goes to the owner as a popup in the
lane's own session. An unattended lane has no ask channel, so it parks at an unsigned gate until an attended
continuation in that session gets the owner's answer (`night-run.md` Part 0).

## 3. Status check

Send enabling messages (completion, blockers, approvals, lock release): another session acts on them.
Pure acks and routine status go to the sender's own sprint Execution Log, which the receiver reads at its own checkpoints;
do not send them as messages, because every cross-session message wakes its receiver at its whole context.

On an idle notice or a silence, ask the lane for a 3-line reply:

1. done
2. waiting on
3. next

The lane sends that requested reply and appends it to its own sprint Execution Log, so the state survives the session.

## 4. Relayed rulings and approval

An owner ruling passed between sessions is labelled as relayed, with who relayed it and where the owner gave it; a proposal
is kept apart from a ruling. A peer message, from another lane or the coordinator, is never owner approval: only the owner's
own answer, or a record of it, counts.

## 5. Lost reports

When a subagent's or lane's final report did not arrive, re-request the full report. Never infer it from an interim
hand-back or from the state of the worktree.

## 6. Shared files across lanes

The coordinator owns each named shared file, so a lane never edits one on its own authority.

- The lane sends all of one task's shared-file hunks or a diff in one message to the coordinator and does not stage them yet.
- The coordinator answers with one approval message per task batch, optionally after a review subagent reads the diff first.
- The lane then stages per hunk (`git add -p`) and reads `git diff --cached` before it commits.
- Before committing its own write (a record line, a status move, a Log entry), the coordinator runs the host's pre-commit
  check where provided (lean-flow's own: `record-line.ts precheck TASK-N --subject "<subject>"`), so the gate's finding comes first.
- A cherry-pick that turns out to be a whole-branch merge is backed out and logged in the coordinator's active sprint
  Execution Log.

## 7. Id booking

One tree derives the next `TASK` / `TD` / `L` id from the maximum in use; separate lane worktrees each see only their own
maximum, so two lanes can file the same number. The coordinator prevents that by booking ranges.

- At launch the coordinator books a `TD`, an `L` and a `TASK` range per lane, recorded in the lane brief and in the
  coordinator's sprint log (the coordinator's active sprint Execution Log).
- **Invariant:** every booking, first or revised, starts above the maximum in use across the coordinator's own tree, all
  lane worktrees and every outstanding booking, and the ranges are mutually disjoint.
- Range size is the coordinator's call per lane, from its planned work. There is no default.
- A lane derives its next id inside its range. A lane never files a `TASK`, `TD` or `L` id outside its booked range. When
  the range runs out it stops and asks the coordinator for a revised booking; it never extends its own.
- A coordinator-side id takes the maximum across the coordinator's own tree, all lane worktrees and the booked ranges. The coordinator deliberately
  reads the named lane worktrees, an exception to the `.claude/worktrees/` exclusion in single-tree derivation; each lane
  reads only its own `docs/work/`.
- A range change is sent as a message and logged.
- No ledger field and no checker: booking is prose. With no booking (a single stream), derivation is exactly the
  maximum-in-use rule, unchanged.

## 8. Lane rotation

A lane owns its sprint, so its context is cleared at every task boundary (a member task's commit) and the next session
continues from the sprint record: the sprint file, its Execution Log and the member files. A session cannot see its own
context size, so the ceiling is the mid-task guard: 200k is the coordinator's and owner's target, read from a lane's
transcript usage or the owner's status line. The host overrides it with a CONTEXT line `lane-context-ceiling: <tokens>`
or in the lane brief. Never stop, clear or rotate a lane mid-step; a task never waits on a rotation.
A session running a signed queue is not cleared or rotated: it continues after compaction (`sprint-queue.md`).

- **Boundary clear (default, no `/handoff`).** The lane appends a member's `progress` entry and commits it, with the member's
  work or right after it, so nothing is left uncommitted; then it sends `boundary <Tn>`. The coordinator clears it only when runnable work remains, the lane's worktree is clean
  (`git status --porcelain` prints nothing), no dispatched worker is in flight or held, no park waits on a live worker
  and no owner popup of the lane's is pending. If any of these fails, do not clear, stop or hand off: the lane keeps working
  and sends `boundary <Tn>` again at its next task boundary, or once the blocking worker or popup is settled. Only a lane
  past the ceiling takes the mid-task route below. With no runnable work
  left, the lane runs the exit pass of `sprint-bulk-run.md` § Runtime step 5 instead, `/handoff` included.
  Route (CLI-version-dependent; Claude Code 2.1.353): `claude stop <id>`, then, in the lane's worktree,
  `claude --bg "<continue brief>" --name <lane> --permission-mode <the lane's mode>`. The continue brief cites every § 2
  item and the lane's booking (stream and sprint, worktree and branch @ the boundary sha, inventory "clean", gate records,
  id-booking ranges from § 7, ceiling, permission mode, reply requested, work rule) and names no handoff path. It also names
  the execution mode the lane was running and whether it is attended, as `/orchestrator <mode>` on the same sprint, so the
  fresh lane never stops to choose a mode. The fresh lane runs `/prime`, then that command, reads the sprint file and Log, and takes the first open member in Plan order that is not
  parked. An owner-run lane sends the owner one line instead: `/clear`,
  then `/prime` and `/orchestrator <mode>` for SPRINT-NNN, with the mode the lane was running.
- **Mid-task rotation (`/handoff`).** Only a lane past the ceiling. It first lets its in-flight workers return and its pending
  owner popup be answered, then records any held worker, open park and uncommitted state: it writes `/handoff` and sends "rotate me `<path>`"; the coordinator, which can see the usage, may also
  rotate a lane above the target once its current coherent step is done. Route: `claude stop <id>` then
  `claude --bg "<brief + handoff path>" --name <lane> --permission-mode <the lane's mode> --add-dir <the handoff's directory>`.
  The brief names the same execution mode and attendance as a boundary clear does. The fresh lane runs `/prime`, reads the handoff, and reports; the coordinator logs the new id and name.
  List/inspect with `claude agents --json` (plain `claude agents` needs a terminal) and `claude logs <id>`.
- Rules from real input, 2026-11-16: put the brief BEFORE variadic flags such as `--add-dir`, which swallows a trailing brief and starts the session idle.
  Give the fresh lane its predecessor's permission mode plus `--add-dir` for the handoff's directory; an `acceptEdits` lane stopped on a prompt to read the handoff.
  The owner answers a lane's popup with `claude attach <id>` from a real terminal window, never the coordinator's shell
  or a `!` command in it: neither has a terminal, so attach exits at once. Messages queue behind a pending popup.
- If the route fails, the owner opens the fresh lane in a terminal with the same brief.
- Clearing or rotating an existing lane needs no popup. The new brief cites the original gate records and never claims a new sign-off (§2).
- Coordinator self-rotation is advisory, never a gate: at a checkpoint write `/handoff` and hand to a successor launched
  with `claude --bg` (a rotation, no popup), or tell the owner one line: `/clear`, then `/prime` and the handoff path.
- No ledger field, checker or poller: clearing and rotation are prose.

## 9. Lane cost

- **Narrow delegation (owner-chosen):** a lane dispatches only on `dispatch.md` § Route by classification's admitted
  conditions; work whose output would bloat the lane's context (device runs, full test suites, long log reads) goes to an
  execution-tier worker that returns a short report (ADR-010). Routine edits stay inline.
  Preserve device and RAM limits and the single-device lock; a worker never runs a device job another lane holds.
- **No polling from a large-context session:** a lane waiting on a device lock or free RAM uses a cheap background shell loop
  that exits when the condition holds, so the session wakes once on completion. Never use `/loop` or repeated scheduled
  turns from a large-context session for that wait.
