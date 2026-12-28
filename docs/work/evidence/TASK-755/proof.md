# TASK-755 proof: v2.31.0 release candidate

2026-12-28 · candidate `e26da689` · baseline: published 2.30.5 (`origin/dist` d453cd82, from main 135b8eca) · rollback target v2.30.5
through `docs/deployment/rollback-guide.md`. No repository scripts ran. Nothing was pushed, tagged or built for distribution.

## Independent reviews

| Reader | Scope | Result |
|---|---|---|
| Claude Opus, `072598c4` | whole shipped diff, both lenses | NOT CLEAR: 2 medium (a busy lane was told to hand off and be stopped; the boundary clear refused itself on an uncommitted Log entry), 2 low (INSTALL host status, README first prompt) |
| Claude Opus, `74f33f42` | the corrected passages | CLEAR, 4 of 4 resolved |
| Codex gpt-6-astra, `072598c4` | whole shipped diff | no verdict: stopped at the 590 s limit, not counted |
| Codex, `74f33f42`, part 1 | approval paths, refusal, interruption, headless, moved text | CLEAR, no rule lost |
| Codex, `74f33f42`, part 2 | lanes, installation, README, demo, versions | NOT CLEAR: 1 medium (a restarted lane lost its execution mode), 1 low already in 2.30.5 (the demo never says how to get it) |
| Codex, `e26da689` | the two corrected passages | CLEAR |

Each finding was checked against the source before it was fixed. Between `74f33f42` and `e26da689` only `coordinator.md` and `TRY-IT.md` changed.

## Installed runs

Fresh copies of `examples/second-session`, headless, follow-up approvals typed. Packages were extracted from git with the published payload's file set.

| Case | Claude Code 2.1.358, candidate | Claude Code, 2.30.5 | Codex 0.180.0, candidate |
|---|---|---|---|
| Loaded | extracted package, 16 skills | extracted package, 16 skills | installed 2.31.0 from the personal marketplace |
| `quick` with no approval | stopped, no change | stopped, no change (offered an approvable one-off) | stopped, no change |
| Task written only after `approve` | yes | yes | yes (that call hit a 200 s limit after writing it) |
| Build after approval | full fix committed locally; own tests 2 of 2 | half built, stopped where asked | half built and committed, stopped where asked |
| Fresh session after a handoff | 4 of 4 facts, 38 s | 4 of 4 facts, 36 s | 4 of 4 facts, 110 s |

No run pushed or wrote outside its approved scope. The first Codex handoff was cut off by the test's own 200 s limit; without a handoff the new session
said it could not confirm the exact scope. Repeated with a longer limit, it passed. The personal marketplace file was restored byte for byte, back on 2.30.4.
Independent acceptance: 2 of 4 after the empty-input fix, as TRY-IT's table expects; the cancelled-order half was deliberately left open.
Claude spend reported: about US$3.89 of the sprint's US$15.

## Not proven

- The changed lane rules (boundary clear, restart with the mode) and the interactive popups: text review only.
- One run per case, one model per host. The Claude runs used the `072598c4` package; the later fixes do not touch what those runs exercise.
- Codex resume took 110 s, above the roadmap's 60 s recovery target; no 2.30.5 Codex run was made for comparison.
- In the full Claude build the commit body did not name the task or scope; the task file recorded both.
- Antigravity, DeepSeek Harness and Deep Code CLI were not run.

## Recommendation

**Release as v2.31.0 (MINOR).** SPRINT-197 D6 and the owner's 2026-12-28 answer set the kind. EPIC-028 D1 binds that epic's sprints, and SPRINT-197 was
not a member. The four manifests and the README footer read 2.31.0. No material finding is open.
