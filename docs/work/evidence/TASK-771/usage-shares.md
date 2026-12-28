# Where token cost goes · 2026-12-28

Counts only, from one computer's local Claude Code transcripts dated 2026-12-01 to 2026-12-28. No names, prompts or content were kept. The script was
throwaway and is not in this repository.

**Unit.** Weighted tokens: new input 1, cache write 1.25 (2 for the one-hour cache), cache read 0.1, output 5. This is a relative cost, not dollars.
Each response is counted once by message id, over all transcripts. Total 1,491M; the denominator of every share below is this total.

| Part | Share |
|---|---:|
| Main sessions | 81.9% |
| Main-session calls with more than 200k tokens of context | 72.5% |
| of which more than 373k | 51.7% |
| Sub-agents | 18.1% |

Cache reads are 78% of the main sessions' cost. Most of these sessions ran Opus 5.5 with a saved window of 1,000,000 tokens. Opus 5.6 has no
saved window here and compacted near 370k in the one session observed.

**Replay, hypothetical.** 74 main sessions with more than 20 calls were replayed with a compaction whenever context passed a chosen size. Growth per call was kept
and an 8k-token summary was charged. The two columns assume 97k or 145k tokens of context after a compaction.

| Compact at | Lower than December, 97k after | Lower than December, 145k after |
|---|---:|---:|
| 200k | 41% | 24% |
| 250k | 40% | 30% |
| 300k | 36% | 29% |
| 400k | 29% | 24% |

From these figures, 250k is about 8-15% cheaper than 400k. The replay assumes no work is repeated and says nothing about quality.
The shares show where cost sits, not how much of it can be avoided.
