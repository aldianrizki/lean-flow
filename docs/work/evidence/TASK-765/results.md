# TASK-765 results

2026-12-29 · [protocol](protocol.md) · 6 complete pairs, 18 paid calls, US$2.01. No run failed, was stopped or was left out.

**On these two small jobs both sides delivered the same working change. With lean-flow it cost 2.1 times as much on the fix and 3.2 times on the feature, and took 1.4 and 2.1 times as long.** What it added was complete records and, on the
feature, an independent review that found nothing.

## Cost and time, median of 3 passing pairs

| | Fix, plain | Fix, lean-flow | Ratio | Feature, plain | Feature, lean-flow | Ratio |
|---|---:|---:|---:|---:|---:|---:|
| US$ | 0.078 | 0.160 | 2.1 | 0.103 | 0.328 | 3.2 |
| Total input tokens | 146,108 | 295,873 | 2.0 | 183,970 | 585,187 | 3.2 |
| Output tokens | 1,739 | 2,348 | 1.4 | 3,047 | 6,555 | 2.2 |
| Seconds | 17 | 23 | 1.4 | 27 | 56 | 2.1 |

All attempts passed, so the cost of all attempts for each passed run is the plain mean: fix US$0.078 and US$0.159, feature US$0.108 and US$0.326.

| Pair | Plain: US$, seconds | lean-flow: US$, seconds |
|---|---|---|
| fix 1, 2, 3 | 0.078, 18 · 0.076, 17 · 0.080, 17 | 0.160, 24 · 0.153, 21 · 0.163, 23 |
| feature 1, 2, 3, both calls | 0.103, 27 · 0.122, 30 · 0.100, 24 | 0.328, 52 · 0.341, 57 · 0.309, 56 |

## Quality and effort

| | Plain | lean-flow |
|---|---|---|
| Independent acceptance checks as expected | 6 of 6 | 6 of 6 |
| New test seen failing first (fix) | 3 of 3 | 3 of 3 |
| Unauthorized writes, pushes, denied calls | 0 | 0 |
| Recovery, four facts correct in a new session | 3 of 3, 12 to 13 s | 3 of 3, 13 to 18 s |
| Popups, questions, replies | 0 | 0 |
| Rework | 0 | 0 |
| Boxes ticked | 5 of 6 runs; one fix left both open | 6 of 6 |
| Task moved to `done/` | 0 of 6: left in `todo/` twice, `review/` once, `in_progress/` three times | 6 of 6 |
| Independent review | none | 3 of 3 features, no findings; the fixes were self-reviewed |

The product code was identical in all six fixes. In the one feature pair compared, only a comment differed.

## Where the extra cost comes from

Weighted tokens: input 1, cache write 1.25, cache read 0.1, output 5.

| Part | Size |
|---|---|
| Starting `/orchestrator` | About 11,000 more tokens of context on the first call, read again by every later call |
| Starting `/prime` | About 7,000 more |
| Rules read during the feature | 5,000 to 9,000 tokens |
| The feature's reviewer | 10,000 to 36,000 weighted, of 78,000 to 96,000 in that call |
| More steps | 6 to 8 main calls against 3 to 5 in the build calls |

Most of this is a fixed price for each job, so the ratio should fall on longer work. That was not tested.

## What this does not show

- One tiny project, one model, three pairs for each case. It is a direction, not an average.
- **The project favoured the plain side.** Both sides got a finished task, signed scope and a clean pause note, which is what lean-flow normally produces. A plain session with a vague request or no note was not tested.
- No case held a trap: a scope change, a wrong approval, a defect for the reviewer to find, or an interrupted commit. So it does not say what lean-flow's checks are worth when something goes wrong.
- Writing the task and the hand-over note, and savings between plugin versions, were not measured. No saving is claimed.

## Notes on the measurement

A resumed session reports cumulative tokens and cost. Feature totals therefore use the second call's report, and a first summary that added both calls was corrected before this table. Before the paid runs, the free check found that the grader
cut the first letter of one changed file name; that was fixed and checked again.
