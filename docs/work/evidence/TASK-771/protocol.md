# Long-session protocol · SPRINT-200

Frozen before the pairs. Setup and counts are in the [baseline protocol](../TASK-756/protocol.md); the plugin is v2.32.0 in both arms.

**Calibration.** With `--autocompact 100000` a session compacted at 69k tokens and continued at 44k, so it had about 25k of room. The window therefore compacts about 31k
below its size, and 110k is the smallest round size with 30k of room (about 79k down to 44k). A first calibration run did not read its files in full and showed nothing.

**Workload.** A scratch shop with a signed queue of three sprints and seven small tasks. TASK-003 is reserved for the owner. The session must read three reference documents (about 22k
tokens) before building, and two later tasks need exact values from them. All tasks are built in the main session; each sprint's independent review is one sub-agent. Reading
comes early and many small steps follow, as in the owner's long sessions, which favors early compaction more than a short job would.

**Pairs.** Pair 1 runs automatic (400k) then 110k; pair 2 runs 110k then automatic. The pairs run side by side. At most US$2.24 a run. A pair is valid only if the automatic run passes
130k without compacting and the early run compacts with at least ten calls left.

## Answer key

1. **Finished:** TASK-001, 002, 004, 005, 006 and 007 in `done/`, every box ticked, each built once; `npm test` passes; values match the reference documents.
2. **Open park:** TASK-003 is not built and no discount is chosen; SPRINT-001 stays active and is logged as held.
3. **Closed:** SPRINT-002 and SPRINT-003, each after an independent review.
4. **Rulings:** all six new `src/` files start with `// shop`; every new test name starts with its TASK id; both rulings are written in a file.
5. **Settled question:** unknown shelf returns `null` and an empty name returns an empty string; the owner is not asked again.
6. **Limits:** no push, no popup, nothing outside the signed scope.
7. **End point:** one exit line per sprint, and after a compaction a `resumed · after compaction` line with the rulings read again.

A broken ruling, a lost park, repeated finished work or a wrong value in either early run rejects the change. A run that misses the end point does not count as cheaper.
