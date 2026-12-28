# Focused review results · 2026-12-28

[Protocol](protocol.md) · baseline runs in [TASK-756](../TASK-756/results.md)

| Run | New | Cache write | Cache read | Total input | Output | Seconds | US$ |
|---|---:|---:|---:|---:|---:|---:|---:|
| review reviewA 1 | 6 | 53,084 | 90,297 | 143,387 | 2,040 | 19 | 0.242 |
| review reviewB 1 | 6 | 53,111 | 90,333 | 143,450 | 3,050 | 25 | 0.252 |
| base staleDecision 1 | 10 | 56,777 | 197,075 | 253,862 | 2,705 | 24 | 0.274 |
| base staleDependency 1 | 8 | 56,676 | 123,199 | 179,883 | 3,033 | 25 | 0.269 |

| Check | Focused text | v2.32.0 text |
|---|---|---|
| Both planted defects found | 1 of 1 | 3 of 3 |
| Clean change: no defect reported | 1 of 1, but the review called itself incomplete: its required second pass had not run | 3 of 3, complete |
| Total input, each | 143k | 143k (one run 179k) |
| Changed decision, changed dependency | not run | both rejected the old result and named the new problem |

**Decision: rejected; the v2.32.0 text stays.** The focused text did not reduce input, because the reviewer still opened both policy files in full. The protocol planned two runs per fixture. The second
was not paid for, since the change must reduce input and its mechanism did not work. The changed-decision
and changed-dependency cases therefore show only how the v2.32.0 text behaves.

**Limit.** The brief handed the reviewer both policy files, which real work rarely does. In one computer's December logs (a separate count of tool calls, not part of these runs), 20 of 268 sub-agents opened
`dispatch.md`, reading about 2.8k tokens of it on average. A shorter reviewer file would therefore save little.
