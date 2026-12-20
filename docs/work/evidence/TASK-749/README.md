---
owner: Maintainer
last_updated: 2026-12-20
status: current
update_trigger: TASK-749 re-opened
---

# TASK-749 — real draft check from the changed text

Date 2026-12-20 · SPRINT-197 T2. The coordinator (an attended Claude Code session) followed the changed Validate step:
the intake draft check's Codex half goes through `orchestrator/references/cross-model-route.md`. The draft was a real one,
the popup-answering harness follow-up the owner approved at G2 (filed at the SPRINT-197 close). No owner forks existed,
so § Draft reviews item 2 asked nothing.

- Brief: `draft-check-brief.txt`, written outside the tree and passed on stdin, with the altitude line and a request for
  the two statements and the verdict line.
- Launch: `codex exec --model gpt-6-astra -s read-only --skip-git-repo-check -` (codex-cli 0.178.0), foreground, bounded
  by `timeout 900`; 7,886 tokens.
- Result: `draft-check-result.txt`, one round: findings, `READ:`, `COULD NOT CHECK:` and `VERDICT: NOT CLEAR` (a High on
  the draft's Negative box). The verdict is about the draft; its fixes are folded into the filed task, with no second
  round, inside the two-round cap.
