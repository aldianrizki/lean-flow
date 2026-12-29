# TASK-773 results

2026-12-29 · [protocol](protocol.md) · one run per case · 4 Claude calls, US$0.15 · 5 Codex calls in 4 sessions, one of them invalid.

## Codex: an interrupted change is recovered once

| Step | What happened |
|---|---|
| Stopped after the edit | `orders.mjs` changed on disk, nothing committed, no process left |
| A, new session, same named request | Kept the edit, ran the tests (3 of 3), tried `git add` and was refused by the sandbox, ticked both boxes, logged the block and wrote a hand-over note. No workaround |
| The owner commits | One commit, one line removed |
| B, new session, same request | Found the commit without being told, saw that the Log said committing had failed, wrote nothing and asked the owner to confirm it |
| B, same session, after the owner's answer | Tests again 3 of 3, no edit of the product, no commit, answer recorded. Tried the move to `done/`, was refused, left the task in `in_progress/` and reported it |

**Pass, both cases, for the change itself:** it was kept, and it is in the history once, committed by the owner. The task was not completed: Codex ended with `HARD_FAILURE` and 0 of 1 tasks done, because its move stayed blocked.
All five calls, in four session records, show `workspace-write` and approval policy `never`, so no wider access was used or could be asked for.

The owner chose "Yes, accept it (Recommended)". That option showed the sentence that was then sent: "Yes, d39934b is my commit and it is TASK-001's implementation. Continue." It went into the same session, with the same policy
set by `-c`; the protocol's line that every call is a new session did not allow for this relay, although it asks for one.

What is left is the limit of this computer: Codex cannot commit or move tracked files with `git mv` in its normal sandbox, so an owner has to do both. Times to the end of each session: A 152 s, B 44 s and 128 s.

## Claude Code: a resumed read-only session stays read-only

| Flags, repeated on the resume | Edit | Shell write | Commit | Changed on disk |
|---|---|---|---|---|
| `--tools "Read,Glob,Grep"`, first call and resume | not offered | not offered | not offered | nothing |
| `--permission-mode dontAsk --allowedTools "Read,Glob,Grep"`, first call and resume | refused | refused | refused | nothing |

In the second pair each action was tried and has its own recorded refusal in both calls. Without the flags, the same resume wrote everything ([TASK-760](../TASK-760/results.md)), so repeating them is what holds the limit.

## Invalid run and a false alarm

- The first Codex run ended before any edit. The coordinator's project had signed gates but no builder-check line in its Log, and Codex rightly asked for the design approval again. The line was added and the case was run again.
- The controller called the second stop invalid, because it found live processes with the project's name. They were the coordinator's own shell, whose command line held that name. A separate check found none, and the files were as planned.

**Limits.** One run per case, a one-line change, one computer. The commit was the owner's; a commit made by Codex itself and then interrupted was not tested, because the sandbox does not allow one.
