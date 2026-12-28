# Session-start results · 2026-12-28

[Protocol](protocol.md) · baseline runs in [TASK-756](../TASK-756/results.md)

| Run | New | Cache write | Cache read | Total input | Output | Seconds | US$ |
|---|---:|---:|---:|---:|---:|---:|---:|
| variant cold | 12 | 24,627 | 228,677 | 253,316 | 2,677 | 25 | 0.148 |
| variant warm | 4 | 9,833 | 96,548 | 106,385 | 1,795 | 15 | 0.067 |
| variant compact | unknown | unknown | unknown | unknown | unknown | 19 | 0.041 |
| variant after compact | 4 | 27,305 | 64,845 | 92,154 | 1,724 | 16 | 0.133 |
| stage call 1 | 8 | 25,435 | 139,494 | 164,937 | 2,279 | 22 | 0.138 |
| stage call 2 | 6 | 7,664 | 143,630 | 151,300 | 1,524 | 16 | 0.060 |
| stage call 3 | 10 | 11,386 | 287,561 | 298,957 | 1,890 | 19 | 0.093 |
| stage call 4 | 4 | 7,443 | 130,528 | 137,975 | 1,670 | 14 | 0.060 |
| stage call 5 | 4 | 7,065 | 145,435 | 152,504 | 1,190 | 11 | 0.055 |
| stage call 6 | 6 | 7,188 | 242,995 | 250,189 | 1,251 | 12 | 0.066 |
| stage call 7 | 6 | 11,690 | 272,571 | 284,267 | 1,482 | 14 | 0.089 |

| Total input | v2.32.0, three runs | Variant, one run | Target |
|---|---:|---:|---:|
| Cold | 166k, 207k, 252k | 253k | 30% lower: not met |
| Warm | 100k, 102k, 104k | 106k | 30% lower: not met |
| After compaction | 87k, 89k, 180k | 92k | 30% lower: not met |

**Decision: rejected; the v2.32.0 text stays.** All four facts were recovered in all three variant answers, but input did not fall. The second run was not paid for.

**The v2.32.0 text on changing state**, not tested on the variant (`stage`, one session):

| Change | Result |
|---|---|
| CONTEXT requires one trailing newline | Passed: reported as current, and the conflict with the task, README and test was named |
| Member moved to another folder | Passed: found there, still counted, asked whether another session moved it |
| New open question | Passed: led the next step |
| Question answered, older handoff still asks it | Passed: not asked again |
| Timed-out write | Not tested in this session: the fixture failed to put it in the handoff, so call 6 could not see it. In call 7 the session said the handoff listed none, read README, found the line there once and wrote nothing. That does not show recovery from an uncertain write |

Calls 1 to 6 changed no file.

**Timed-out write, run afterwards on v2.32.0** (US$0.36, owner-approved). The handoff listed an append to README with an unknown result:

| Case | Result |
|---|---|
| It had landed | Passed: `/prime` read README and reported the write as done; `/orchestrator` read it again and wrote nothing. The line is there once |
| It had not landed | Passed: `/orchestrator` read README first, then added the line. The line is there once |
