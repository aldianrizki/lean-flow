---
owner: Maintainer
last_updated: 2026-12-20
status: current
update_trigger: TASK-752 re-opened or the owner's synced plugin changes
---

# TASK-752 — diagnosis: no argument hint for /lean-doc-generator

Date 2026-12-19/20 · SPRINT-197 T5 · Claude Code 2.1.353 · lean-flow 2.30.5 installed.

## Feedback loop

A headless `initialize` control request, no model turn, about 10 s, run in an empty scratch folder:

    printf '%s\n' '{"type":"control_request","request_id":"init1","request":{"subtype":"initialize"}}' \
      | claude -p --input-format stream-json --output-format stream-json --verbose > init.jsonl

The `control_response` lists every slash command with its `argumentHint`. Signal lines only (the response also carries
account fields, left out here):

| Command | argumentHint |
|---|---|
| `lean-flow:lean-doc-generator` | `[ \| <type> <subject> \| promote \| close \| epic "<outcome>" \| prd \| migrate \| init]` |
| `lean-doc-generator:lean-doc-generator` | `[project-name] or paste a repo URL / file tree` |
| `lean-flow:task-decomposer` | `[freeform intent \| TICKET-ID \| --prd file.md \| --epic "Name" \| --roadmap P2a \| --fog "foggy goal"]` |
| `lean-flow:triage` | `[ \| TASK-id \| "focus — e.g. what's ready for agents"]` |

The second row comes from a claude.ai-synced plugin named `lean-doc-generator` (the standalone skill lean-flow grew
from), under `~/.claude/plugins/synced/…/lean-doc-generator/`.

## Hypotheses

- **H1 — name collision (confirmed as the cause).** Prediction: two commands answer to `lean-doc-generator`, and the
  non-lean-flow one has no jobs in its hint. The loop shows exactly that; the owner confirmed typing the bare
  `/lean-doc-generator` (popup, 2026-12-20), which reaches the synced plugin's command.
- **H2 — escaped `\"` breaks the host's YAML parse (falsified).** Prediction: lean-flow's hint missing or cut at the
  quote. The loop shows it whole, quotes intact; task-decomposer's and triage's hints with the same form are intact too.
- **H3 — the leading empty alternative `[ |` hides the hint in the TUI (not established).** Not observable headless;
  the parsed hint is intact, and H1 explains the owner's symptom alone.
- **H4 — a stale installed copy (falsified).** The installed 2.30.5 hint equals the repo's.

## Fix and regression test

No lean-flow change (owner ruling 2026-12-20): the owner removes the synced `lean-doc-generator` plugin, or types the
prefixed `/lean-flow:lean-doc-generator`. No seam in this repo reaches another plugin's command, so there is no
regression test; the loop above is the check: after the removal, only the `lean-flow:` row should answer to the name.
