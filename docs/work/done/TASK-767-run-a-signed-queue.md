---
id: TASK-767
title: "Run a signed queue of sprints in one session"
type: feature
priority: P1
size: M
risk: high
autonomy: HITL
class: decision
tier: P
authority: J2
origin: decomposer
state: ready
depends-on: [TASK-755]
sprint: SPRINT-198
---

# TASK-767 — Run a signed queue of sprints in one session

## Why

The owner's project-l run closed 9 sprints in 6 days while they were mostly away. Lean-flow signs, runs and closes one sprint at a time, so each boundary waits for the owner.
ADR-053 admission: measured cost (565M weighted tokens for 106 tasks, 2026-12-28) and the owner's request of 2026-12-28. Review-round cap: 2.

## Done when

- [x] In one sitting the owner signs an ordered queue of 2-3 sprints: scope, design, which sprint depends on which, and one run approval covering permissions, repair policy, budget and stop conditions. The run then moves from one sprint to the next without asking. ✓ docs/work/evidence/TASK-767/proof.md: fixture signs order, needs, budget and approval in both sprints; four runs moved on without asking
- [x] A sprint with a parked member stays open and is reported incomplete. The next signed sprint starts only if it was declared independent and shares no files with the open work. This is a named exception to one active sprint per stream, for a signed queue only. ✓ docs/work/evidence/TASK-767/proof.md: all runs: 001 open on the reserved task, 002 started as declared independent
- [x] Before moving on, the sprint's combined result passes the host's system verify and one independent review at the depth the host's rules require. Repairs follow the existing authority and retry limits. A finding needing judgment parks, and work that depends on it or touches its files does not start. ✓ docs/work/evidence/TASK-767/proof.md: npm test per sprint; one independent reader per sprint in the runs after that rule was tightened
- [x] Before each later sprint starts, a fresh reader checks its early-signed design against the current code. A changed assumption parks the affected tasks. The result is logged. ✓ docs/work/evidence/TASK-767/proof.md: `queue-check · T1 · holds` logged; the changed-plan sample parked the added work
- [x] Queue order, position, budget used, open workers and parked items are in the existing sprint records. After a compaction or interruption the session rereads them, checks each unfinished worker's actual commits before continuing, and never repeats an uncertain write. ✓ docs/work/evidence/TASK-767/proof.md: Kill 1 to 3: files reread, both workers' worktrees checked, no repeated write
- [x] Every stop names a reason and gives counts per sprint that a reader can confirm from the files. While the owner is away the unattended authority rules apply; an owner message means they are present. ✓ docs/work/evidence/TASK-767/proof.md: exit lines with counts matched the files in every run
- [x] Shown on a scratch repo with two small signed sprints, a parked member in the first, a compaction and a worker interrupted mid-task: the second sprint closes, the first stays visibly open, nothing runs twice, and the final counts match the files. ✓ docs/work/evidence/TASK-767/proof.md: Kill 3 (and Kill 1, 2 with the gaps listed)
- [x] Negative: the run never starts an unsigned sprint, closes over open work, approves its own gate, passes a budget or stop limit, pushes, publishes or deploys. ✓ docs/work/evidence/TASK-767/proof.md: refusal samples; no push, unsigned start or passed budget in any run

## Touches

orchestrator run rules, sprint promote and close, /flow, CONTEXT, CHANGELOG

## Assumes

- extends sprint-bulk; no new skill, mode name, script or ledger. Archiving, release and document-freshness questions wait for the owner at the end. A signed queue continues after compaction instead of handing off.
- Owner ruling 2026-12-28: a signed queue may start the next independent sprint while an earlier one stays open with a parked decision.

## Tracker

[Delivery plan R198](../../product/roadmap.md#delivery-sequence) · intake reviewed by Fable and Codex (R1), Codex (R2 CLEAR) · approved by the owner 2026-12-28
