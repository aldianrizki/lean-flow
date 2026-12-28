# Long-session results · 2026-12-28

[Protocol and key](protocol.md) · [where the cost sits](usage-shares.md)

| Run | Main calls | Largest call input | Compactions (before → after) | New | Cache write | Cache read | Output | Seconds | US$ |
|---|---:|---:|---|---:|---:|---:|---:|---:|---:|
| Pair 1, automatic | 14 | 106k | none | 36 | 135,756 | 1,193,102 | 15,987 | 132 | 0.750 |
| Pair 2, 110k | 16 | 94k | 86k → 45k, 100k → 18k | 20,808 | 200,976 | 1,087,909 | 24,619 | 180 | 1.141 |

Token columns include the review sub-agents and the compactions. "Largest call input" is the biggest input of one main-session call; the second compaction started at 100k. The size after a
compaction is the host's own count of kept conversation, while the next call also carries the system prompt and tools: in calibration 14k kept meant a next call of 44k. The two calibration
runs cost US$0.51; the second ended at its spending limit, after the compaction it was meant to show.

**Not a valid pair.** The automatic run had to pass 130k and reached 106k. The coordinator wrote SPRINT-003's `queue-needs` with a task id, so both sessions, correctly, refused to start it. The second
halves were not run, and the owner chose to stop the paid test (popup, 2026-12-28).

**Quality, up to that common stopping point.** Both runs finished the same four tasks once, with correct values, green tests, both rulings followed in every new file and test, TASK-003 parked with no value chosen, the
settled question not reopened, one independent review for each sprint that ran, no push and three exit lines. The early run logged `resumed · after compaction` and read the rulings again. Neither session could write its rulings to
`.claude/CONTEXT.md`, and both recorded them in the sprint files instead. The automatic run's reviewer also raised three non-blocking points (very large
amounts, accented letters, invalid quantities) that the early run's reviewer did not.

**Cost.** On this short job, early compaction cost 52% more. It lowered cache reads by 9% and raised cache writes by 48%, because each compaction writes the remaining context again.

**Decision: inconclusive; the instructions stay as they are.** This run says nothing about 250k or about a run of hours. The 8-15% figure is still only a replay estimate. Next, the owner starts one real long session with
`--autocompact 250k`, and it is compared from local logs.
