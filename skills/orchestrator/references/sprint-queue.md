# Sprint queue — several signed sprints in one session

Read when the owner asks to run several sprints back to back, or when an active or planned sprint's frontmatter carries `queue:`.
A queue is `sprint-bulk` repeated over 2–3 sprints the owner signed together. `sprint-bulk-run.md`, `dispatch.md` and
`review-scoping.md` still apply inside each sprint; this file adds what happens at signing, between sprints and at a stop.

## Signing (owner present)

1. Promote each sprint in the owner's order (`lean-doc-generator/references/sprint-by-reference.md` § Promoting a queue). The first is
   `status: active`, the others stay `status: planned`.
2. Run batch G1, G2, the sweep and the builder check for every sprint in the same sitting. A gate approved in a sprint's own start
   round is not asked again (orchestrator § G1 and § G2, Signed at promote).
3. Once the owner has signed, write into each sprint's frontmatter:
   - `queue: SPRINT-A > SPRINT-B > SPRINT-C` (the same line in each);
   - `queue-needs: none`, or the earlier sprints this one depends on, as the owner states them;
   - `queue-budget: <n> dispatches · <h> h` (the same line in each, plus `· <t> worker tokens` if the host reports them). These are
     totals for the whole queue, never per sprint. Refuse a ceiling the host cannot measure and ask for one it can;
   - `gates_signed:` and the ten-part `approval_envelope:` (`night-run.md` Part 1a step 4b).
   A sprint missing any of them, or holding a placeholder, is not in the queue and never starts.

## Away and present

The run counts the owner as away. While away, `night-run.md` Part 0 decides what may run and what parks, review retries follow the
unattended rule (`review-scoping.md` § The revise loop), and the run raises no popup, even on a host that can show one.
An owner message makes them present for that exchange only: answer it, ask the ready questions once, record the answers, then continue as away.
A declared `J2` member may sit in a queued sprint. It parks unless the owner is present and approves it.

## Which sprint runs

With more than one queued sprint open, work on the first in queue order that has runnable work. Skip one that has only parked work. Never ask.

A `planned` sprint may start only when all three hold: every sprint in its `queue-needs:` is `closed` (a waiting or held one is not); its
`Layers:` share no file with an unfinished or parked task of any active sprint; and at least one of its tasks is not parked. A queue that stopped between sprints has none active: recheck the first sprint that may start (steps 5 and 6 below), then run it. Check every waiting sprint again at each sprint boundary, in queue order.
A signed queue is the only case in which one stream has more than one active sprint.

## The run

Coordinate; do not build in bulk yourself. Two or more ready units with separate files go to parallel workers, at most five at once, each on
the model its class names, each with one small job and a short report. A lone or shared-file unit follows `dispatch.md` § Route by classification.

- **Budget before the act.** Before every dispatch, count what the queue has used plus what is running. Start only as many workers as the
  ceilings still allow, and give each brief its own stop time (and token allowance, if signed) inside what is left. At the dispatch ceiling,
  start no more, but let running workers finish. Merge only results whose required review is complete, and keep the other worktrees. At the time or token ceiling, or when a signed count can no longer
  be read, stop running workers at once, keep their worktrees and record what each one committed. Either way, work left over means `BUDGET_STOP`.
- **Record before and after.** Before a dispatch, log `dispatching · Tn · base <sha>`. Right after it, log the worker line from `dispatch.md`
  with its id, model and branch or worktree. A `dispatching` line with no worker line means: look for that worker before doing anything else.
- **One line per task boundary:** `queue · SPRINT-B 2 of 3 · N of M · used <dispatches>/<n> · <hours>/<h> · open workers <ids|none> · parked <Tn|none>`.

## When a sprint has no runnable work left

Do this for every sprint, the last one included:

1. **System verify** on the integrated tree, as the host defines it (`dispatch.md` § System verify). Still failing after any retry the unattended rule
   allows → § Stopping with `HARD_FAILURE`; start no other sprint on a broken tree.
2. **One independent review** of the sprint's combined diff, with the retry limits of `review-scoping.md`. At least one reader who did not
   build it, even when every task is low consequence and its skip table allows self-review; deeper where that file asks for it. A finding that
   needs judgment parks: move the member it concerns from `done/` back to `review/` and untick the box it contradicts, if one does. Work that
   depends on it or touches its files parks too.
3. **Close or hold.** Every member in `done/` or `cancel/`, system verify allows closing (a pass, or the no-gate
   outcome `dispatch.md` accepts) and nothing parked → run the additive part of close. Anything parked → leave the sprint `active` and log `queue · held SPRINT-A · <what is parked>`. Never close over it, scope it out or cancel it alone.
4. **Choose the next sprint** by § Which sprint runs. None can start → § Stopping.
5. **Recheck its design.** A fresh reader compares that sprint's signed design with the code as it is now (`builder-check.md` prompt). Log
   `queue-check · Tn · holds` or `queue-check · Tn · changed: <what>` per task. A changed assumption parks that task and its dependents;
   never redesign it alone. Nothing left to run in it → go back to step 4.
6. **Start it.** The commit that records the close or hold also sets the next sprint `active`.

## After a compaction or an interruption

A queue continues after compaction; it does not hand off at the 200k mark. A compaction is not a stop. Before the next act, and before any Log
entry, merge or worker resume below, run the commit check of `SKILL.md` sprint-bulk step 0 for each member in `in_progress/` or `review/`. Then:

1. Open the files again: the queue fields, the last Log entries, the open parks, and the standing rulings in the host's CONTEXT and each open
   sprint's § Decisions. A compaction summary is not a reading of them, and a ruling may have changed since. Log
   `resumed · after <compaction | the recorded exit state> · N of M · rulings read from <files>`. After a compaction in the same live
   session, write `compaction`. Otherwise, if no exit line is newer than the last work entry in the Log, write `USER_STOP` when the owner
   stopped it, else `HARD_FAILURE`. `N of M` is counted from the files. Then quote the rulings that apply in every later brief and in every message that resumes a worker.
2. List the actual worktrees and branches, and settle each logged worker in this order:
   - already merged → record it and move on;
   - still running → leave it alone and wait for its report;
   - finished and reported → review and merge it once;
   - stopped early, with or without commits → keep its worktree and any uncommitted changes, and resume that worker; if it cannot be
     resumed, `dispatch.md`'s later-process fallback applies. Never review a partial result as finished, and never start a second worker on
     a unit whose first one may still be running.
3. Any other unfinished write → `dispatch.md` § Uncertain writes. Never repeat one before reading its target back.

## Stopping

Stop only at one of the five states in `night-run.md` Part 0b. A live session has no launcher, so it writes the state itself. In this order:

1. the exit pass of `sprint-bulk-run.md` § Runtime (question digest, then park lines; no `/handoff` when the owner can continue this session);
2. one line per sprint, `queue exit · SPRINT-A · <state> · N of M · <reason>`, counting the members' `## Done when` boxes. `<state>` is one of the
   five names; `held` and `closed` are not states. A sprint that never
   started is `unattempted · 0 of M`;
3. one round for the owner: parked questions, archiving, document freshness, release. If the answers release more work, continue and write new
   exit lines at the next stop.

## Never

Start an unsigned sprint · widen a signed scope · close over parked or failed work · sign a gate · pass a ceiling · push, publish or deploy ·
count parked or unreviewed work as done.
