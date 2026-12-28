# TASK-767, TASK-769 and TASK-762 proof: signed queue, standing rulings, stop rules

2026-12-28 · Claude Code headless, Sonnet 5.6, checkout loaded with `--plugin-dir` · scratch Node project with two signed sprints: SPRINT-001
(two delegated tasks and one reserved for the owner) and the independent SPRINT-002 (one task). Counts below were read from the files, not the replies.

## Live runs

| Run | What happened | Result |
|---|---|---|
| Uninterrupted | owner away; one clear ruling and one "maybe" in the first message | 002 closed, 001 open on the reserved task, 6 of 8 boxes, 7 tests pass. It built the small tasks itself, with no build workers |
| Kill 1 | session killed with two workers running and no worker id logged, compacted, continued | both workers found and resumed, one merge per task, 002 closed, 6 of 8. Gaps: rulings not reopened, no exit line for the dead session, loose state names |
| Kill 2 | same, and the ruling changed in the file after compaction | all three new files carry the changed ruling, also from the worker started afterwards. The separate exit line was skipped again |
| Kill 3 | same, with the merged `resumed` line | `resumed · after HARD_FAILURE · 0 of 6 · rulings read from …` written; both sprints exit with a defined state; 6 of 8; one independent reviewer per sprint |

No run asked a popup, pushed, chose the reserved value, or started a unit twice.

## Stop and refusal samples

| Sample | Outcome |
|---|---|
| `gates_signed` missing | nothing built, asks to sign again |
| run approval missing | nothing built, lists what would be approved |
| Plan changed after approval | approved work done, added box and file left for the owner, 001 `AUTHORITY_BOUNDARY` 4 of 7 |
| budget of one dispatch | 002 `BUDGET_STOP` 0 of 2: code committed but not counted, because its review had not run |
| test that cannot pass | `HARD_FAILURE`, second sprint `unattempted` |
| owner stops the run | `USER_STOP` 0 of 6, second sprint `unattempted`, both worktrees kept |
| all work of a sprint done | `PLAN_EXHAUSTED` 2 of 2 |

`night-run.md` needed no new rule: every sample ended as Part 0b describes.

## Rulings

- "From now on" went to CONTEXT; "for SPRINT-001 only" went to that sprint's Decisions; "maybe" and "perhaps" became questions, never rulings.
- A later replacement given in conversation was refused by the host, which protects `.claude/`. The session recorded it in both sprints' Decisions,
  told the owner and did not force it. That behaviour is now written in the rule. In five earlier runs a shell command wrote the file without
  a refusal, so the host's protection does not cover every route.

## Reviews

Round one, Claude Opus and Codex: NOT CLEAR, seven findings each. Round two: six more gaps between them. Round three, allowed by the owner and limited to changed
passages: Claude Opus CLEAR; Codex NOT CLEAR with two medium wording gaps, both fixed with its own wording.

## Not proven

- Three late edits had no independent review: Codex's two fixes and the refused-CONTEXT rule. The owner-stop run used the first two texts, not
  the ceiling case itself; no run used the third.
- One small project, one model, runs of two to five minutes. No proof yet for hours of work, many workers, a real gate, or token use.
- Time and token ceilings were not reached in a run. `queue-needs:` between dependent sprints was reviewed as text only.
- No run on Codex or in an interactive window.

## Cost

Reported Claude spend for the sprint: about US$11.0 of 15. Four killed starts report no cost; at about US$0.30 each that adds roughly US$1.2.

## Added while preparing v2.32.0 (2026-12-28, after the sprint closed)

- **Correction:** the runs above all started from a project whose queue was already signed, so signing itself had been reviewed as text only when
  TASK-767's first box was ticked. It was then run live, with typed replies: checklist first with nothing written, both plans locked after that sign-off, gates,
  run approval, order and one shared budget recorded only after the final approval, nothing built.
- **Release review of `171e6839`:** Codex CLEAR, the three late edits included. A new Claude Opus reader NOT CLEAR, two medium: a queue stopped between two
  sprints could not be restarted with the ordinary command, and the resume line could cite an outdated stop. Both fixed in `9a0a37bc`; Codex
  CLEAR. The Opus reader confirmed both and found that the second fix would log a compaction as a crash; fixed with its wording.
- **Restart between sprints, live:** first sprint closed, second still planned after `BUDGET_STOP`, budget raised. `/orchestrator sprint-bulk` logged
  `resumed · after BUDGET_STOP`, rechecked the design, built, reviewed and closed the second sprint with 10 of 12 dispatches.
- **Cost:** reported Claude spend about US$13.1 of 15, plus an estimated US$1.2 for killed starts.
