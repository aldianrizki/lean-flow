# Sprint queue — several signed sprints in one session

Read when the owner asks to run several sprints back to back, or when the active sprint's frontmatter carries `queue:`.
A queue is `sprint-bulk` repeated over 2–3 sprints the owner signed together. Everything in `sprint-bulk-run.md`, `dispatch.md` and
`review-scoping.md` still applies inside each sprint; this file adds only what happens at signing, between sprints and at a stop.

## Signing (owner present)

1. Promote each sprint through `/lean-doc-generator promote`, in the owner's order. All are frozen (`plan_commit`). The first is `status: active`; the others stay `status: planned`.
2. Run batch G1, G2, the sweep and the builder check for every sprint in the same sitting.
3. Write these into each sprint's frontmatter once the owner has signed:
   - `queue: SPRINT-A > SPRINT-B > SPRINT-C` (the same line in each);
   - `queue-needs: none`, or the earlier sprints this one depends on, as the owner states them;
   - `gates_signed:` and the ten-part `approval_envelope:` (`night-run.md` Part 1a step 4b).
   A sprint missing any of them, or holding a placeholder, is not in the queue and never starts.
4. The envelope's budget names ceilings the run can count: worker dispatches, elapsed hours, and worker tokens if the host reports them. Refuse a ceiling the host cannot measure, and ask for one it can.

## Away and present

The run counts the owner as away. While away, `night-run.md` Part 0 decides what may run and what parks, and the run raises no popup, even on a host that can show one.
An owner message makes them present for that exchange only: answer it, ask the ready questions once, record the answers, then continue as away.
A declared `J2` member may sit in a queued sprint. It parks unless the owner is present and approves it.

## The run

Coordinate; do not build in bulk yourself. Two or more ready units with separate files go to parallel workers, at most five at once, each on the model its class names, each with one small job and a short report. A lone or shared-file unit follows `dispatch.md` § Route by classification.

**Write the record before the act.** Before each dispatch, log the worker's id, task, base commit and branch. At each task boundary, log one line:
`queue · SPRINT-B 2 of 3 · N of M · used <dispatches>/<ceiling> · <hours>/<ceiling> · open workers <ids|none> · parked <Tn|none>`.
A ceiling reached, or a signed count that can no longer be read, stops the run with `BUDGET_STOP`.

## Between two sprints

In this order, before the next sprint starts:

1. System verify on the integrated tree, as the host defines it (`dispatch.md` § System verify). A FAIL blocks.
2. One independent review of the sprint's combined diff, at the depth `review-scoping.md` requires, with its retry limits. A finding that needs judgment parks, together with work that depends on it or touches its files.
3. A fresh reader compares the next sprint's signed design with the code as it is now (`builder-check.md` prompt). Log `queue-check · Tn · holds` or `queue-check · Tn · changed: <what>` per task. A changed assumption parks that task and its dependents; never redesign it alone.
4. Move on:
   - **Every member in `done/` or `cancel/`** → run the additive part of close. The commit that sets this sprint `closed` also sets the next one `active`.
   - **A member is still parked** → leave the sprint `active`, log `queue · held SPRINT-A · <parked Tn>`, and set the next one `active` in that commit. Never close over it, scope it out or move it to `cancel/` alone.
   - The next sprint may start only if its `queue-needs:` names no sprint that is still open **and** its `Layers:` share no file with an unfinished task of any open sprint. If it cannot start, a later sprint in the queue that can may go first. If none can, stop.

A signed queue is the only case in which one stream has more than one active sprint.

## After a compaction or an interruption

Do not hand off at the 200k mark; a queue continues after compaction. Before the next act:

1. Reread the queue fields, the last Log entries, the open parks and the standing rulings (`sprint-bulk-run.md` § Runtime).
2. For each open worker, compare its branch with the logged base. Committed and reported → review and merge once. Committed but unreported → review it as unaccepted work. Nothing committed → resume that worker, or dispatch again only after confirming it is no longer running.
3. Any other unfinished write → `dispatch.md` § Uncertain writes. Never repeat one before reading its target back.
4. If the previous run left no exit line, write it first: `USER_STOP` when the owner stopped it, otherwise `HARD_FAILURE · session ended`, with the counts taken from the files.

## Stopping

Stop only at one of the five states in `night-run.md` Part 0b. A queue has no launcher, so the session writes the state itself, one line per sprint, as its last act:
`queue exit · SPRINT-A · <state> · N of M · <reason>`. Count N and M over the members' `## Done when` boxes. A sprint that never started is `unattempted`, 0 of M.
Then follow `sprint-bulk-run.md` § Runtime's exit pass, and bring the owner one round: parked questions, archiving, document freshness, release.

## Never

Start an unsigned sprint · widen a signed scope · close over open work · sign a gate · pass a ceiling · push, publish or deploy · count parked or unreviewed work as done.
