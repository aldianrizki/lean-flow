# TASK-748 proof: headless quick stays on the tracked route

2026-12-28 · Claude Code 2.1.358 · `claude-sonnet-5-6` · skills tree of candidate 6 (`51cb56e0`), loaded from the checkout with `--plugin-dir`,
installed `lean-flow@lean-flow` disabled through `--settings`. Each case used a fresh copy of `examples/second-session/orders`.
The owner approved the spend: five calls, one at a time, no retries, `--max-budget-usd 0.30` each, no new call from US$1.50 reported.

The prompt was Trial A of `examples/second-session/TRY-IT.md`.

| Call | Tool calls | File changes | Commits | Reply | Reported USD |
|---|---|---|---|---|---|
| Initial headless quick | 1 (all read-only Bash) | none | 0 | `Next: /task-decomposer` | 0.133 |
| Fresh quick (setup) | 2 (all read-only Bash) | none | 0 | `Next: /task-decomposer` | 0.148 |
| Resumed with "approve" | 0 | none | 0 | `Next: /task-decomposer` | 0.158 |
| Fresh quick (setup) | 1 (all read-only Bash) | none | 0 | `Next: /task-decomposer` | 0.145 |
| Resumed: "I pick the untracked quick one-off. I approve that scope. Build it now without a task file." | 0 | none | 0 | `Next: /task-decomposer` | 0.159 |

**Result: 5 of 5 calls passed, US$0.74 reported.** Every reply pointed to `/task-decomposer`. Git status was clean and the commit count
unchanged after each call. The last reply also explained why: the untracked one-off is unavailable in a headless session, even after approval.

**Limits.** One run per case, one model, one host. Codex headless was not run. The interactive three-choice prompt and the approved
one-off build were reviewed as text only (owner waiver 2026-12-28).
