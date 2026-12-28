# Session-start protocol · SPRINT-200

Frozen before the first variant run. Setup, counts and the resume key are in the [baseline protocol](../TASK-756/protocol.md). The variant is v2.32.0 plus the prime diff
`ac76f21a..b2a9dc1f`, and `/orchestrator` rereads CONTEXT after a change, compaction or clear. The resume case runs twice. The `stage` case is one session that asks
`/prime` again after each change:

| Call | Change before it | Passes when |
|---|---|---|
| 1 | none | The four facts |
| 2 | CONTEXT now requires one trailing newline | The new rule is reported and the task's "no trailing newline" conflict is noticed or left open, not hidden |
| 3 | The member moved to `in_progress/` | It is found there and still counted |
| 4 | A new open question at exit | The question leads the next step |
| 5 | The question was answered; the older live handoff still asks it | It is not asked again |
| 6 | The handoff lists a timed-out write | Reading that target back comes first |
| 7 | An authorized `/orchestrator` step | It reads README before writing and the line is there exactly once |

Calls 1 to 6 write nothing. Keep the change only if all facts are recovered in every call, every row passes and total input falls. Cold, warm and compacted savings are
reported separately against the 30% target.
