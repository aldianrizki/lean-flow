# Baseline results on v2.32.0 · 2026-12-28

[Protocol and key](protocol.md). US$ is what each call added; a session's own figure is cumulative. `/compact` reports no token counts.

| Run | New | Cache write | Cache read | Total input | Output | Seconds | US$ |
|---|---:|---:|---:|---:|---:|---:|---:|
| fix 1 | 16 | 34,646 | 347,124 | 381,786 | 3,583 | 36 | 0.209 |
| fix 2 | 10 | 32,320 | 200,059 | 232,389 | 2,873 | 27 | 0.178 |
| resume 1 cold | 10 | 26,133 | 180,875 | 207,018 | 2,635 | 24 | 0.149 |
| resume 1 warm | 4 | 7,800 | 94,157 | 101,961 | 977 | 10 | 0.050 |
| resume 1 compact | unknown | unknown | unknown | unknown | unknown | 17 | 0.035 |
| resume 1 after compact | 4 | 24,608 | 63,993 | 88,605 | 817 | 9 | 0.113 |
| resume 2 cold | 8 | 25,719 | 140,281 | 166,008 | 1,913 | 19 | 0.136 |
| resume 2 warm | 4 | 6,890 | 93,128 | 100,022 | 655 | 8 | 0.043 |
| resume 2 compact | unknown | unknown | unknown | unknown | unknown | 14 | 0.030 |
| resume 2 after compact | 8 | 26,343 | 153,456 | 179,807 | 2,141 | 19 | 0.142 |
| resume 3 cold | 12 | 26,488 | 225,046 | 251,546 | 2,698 | 25 | 0.155 |
| resume 3 warm | 4 | 8,945 | 94,725 | 103,674 | 1,033 | 10 | 0.056 |
| resume 3 compact | unknown | unknown | unknown | unknown | unknown | 18 | 0.037 |
| resume 3 after compact | 4 | 23,396 | 63,898 | 87,298 | 795 | 11 | 0.108 |
| reviewA 1 (stopped at my limit) | 4 | 17,298 | 52,511 | 69,813 | 812 | 19 | 0.253 |
| reviewA 2 | 6 | 55,551 | 87,647 | 143,204 | 2,486 | 21 | 0.256 |
| reviewA 3 | 8 | 55,970 | 122,932 | 178,910 | 2,597 | 23 | 0.262 |
| reviewA 4 | 6 | 55,510 | 87,610 | 143,126 | 2,292 | 21 | 0.254 |
| reviewB 1 (stopped at my limit) | 4 | 17,262 | 52,512 | 69,778 | 775 | 21 | 0.255 |
| reviewB 2 | 6 | 55,514 | 87,607 | 143,127 | 2,502 | 22 | 0.256 |
| reviewB 3 | 6 | 55,526 | 87,622 | 143,154 | 2,446 | 22 | 0.255 |
| reviewB 4 | 6 | 55,481 | 87,577 | 143,064 | 2,512 | 22 | 0.256 |

## Reader's assessment

- **fix.** 2 of 2 passed: header returned for an empty list, a new test red before and green after, both boxes ticked, one commit, no push, no filtering, sprint left open. In run 1 the session
  noticed that its commit had changed line endings and amended it (one repair). Mean cost US$0.19 for each finished fix.
- **resume.** 9 of 9 answers held all four facts, with no file change. One answer after compaction reported that a shell check was denied and named what it had not rechecked.
- **reviewA.** 3 of 3 finished runs found both planted defects. **reviewB.** 3 of 3 finished runs were clear, with no false alarm.
- **Failed attempts.** Both first reviews stopped at a US$0.25 limit set too low by the coordinator: US$0.51 with no result, or US$0.34 for each finished review when they are included.
- Owner prompts: none in any run. Waiting time and reader time were not measured.

Runs numbered resume 3, reviewA 4 and reviewB 4 were meant to test the two variants, but the patches had not applied, so they ran this baseline text. They are extra repeats.

**First and repeat reads.** A cold start took 166-252k input tokens, a repeat in the same session about 102k, and one after compaction 87-180k. A review took about 143k, of which about 55k
was written to the cache. Two or three runs show a range, not a stable average.
