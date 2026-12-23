# TASK-748 host checks

| Session | Observation on 2026-12-23 | Decision |
| --- | --- | --- |
| Codex CLI 0.178.0, Default | codex features list reported default_mode_request_user_input under development false | Treat a missing or uncertain tool as unattended. Live CLI choice remains unverified. |
| Codex app, this session | The owner replied through request_user_input_async to the branch question | A reply channel was available here. The quick control remains open. |
| Claude Code print mode | No capped run launched | Initial, bare resume and explicit resume remain open. |

The CLI flag check only describes this installation. Require a returned live choice and separate scope approval for an interactive one-off. No model trials or spend in this check.
