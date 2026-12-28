# Gate-guard enforcement (PreToolUse hook / sibling plugin)

- date: 2026-07-29
- decision: out of scope
- reason: gates are human discipline by design (ADR-002 lineage → ADR-011). Platform fact rules out an opt-in in-core hook — plugin hooks auto-activate with no per-hook disable, so in-core = mandatory for every consumer. A sibling plugin (`lean-flow-gate-guard`) is certain cost (second maintained artifact · marker-file public contract · Windows portability work) against zero demand signal. Feasibility facts: `docs/research/pretooluse-gate-guard.md`.
- revisit-if: consumers report gate-skipping as a recurring real failure, or Claude Code ships per-hook opt-in for plugin hooks
- prior-requests: TASK-006

## Reassessment on 2026-12-23

**Recommendation pending owner decision.** Start headless intake with host-enforced read-only access.
Defer shipping a hook in either plugin until a consumer trial identifies an uncovered write path.
This updates the July feasibility assessment. No guard is installed by this decision.

[TASK-745](../docs/work/evidence/TASK-745/proof.md) concerns a write before scope approval.
[TASK-748](../docs/sprint/archive/SPRINT-197-less-friction-in-the-loop.md#plan) concerns the wrong route after
scope approval. A G1 flag alone would allow the second failure. An unrelated task file would also
pass a file-existence check, and a blanket ban on creating the first task would block approved intake.

| Host | Local edits and files | Shell and commits | Limits |
|---|---|---|---|
| Claude Code | Restrict intake tools to the needed reads with [`--tools`](https://code.claude.com/docs/en/cli-reference). Omit editing tools. | Omit shell and delegation tools so intake cannot issue a local Git commit through them. | [Permission rules](https://code.claude.com/docs/en/permissions) and [PreToolUse](https://code.claude.com/docs/en/hooks) can deny calls. Review other enabled tools, plugins, hooks and MCP access separately. |
| Codex | [Read-only sandbox with approval policy never](https://developers.openai.com/codex/agent-approvals-security) for noninteractive intake. | Prevent local shell writes to the project and Git metadata. Deny escalation. | [PreToolUse](https://developers.openai.com/codex/hooks) covers shell, patches and model-initiated MCP calls. Direct app calls and input to an existing process have different coverage. Isolate external tools separately. |

Use a fresh process for implementation after verifying the approved task, repository, revision, scope,
route and applicable gates. A resume reply alone must never widen permissions. A host restriction
cannot decide whether a change meets the approved intent. Keep the existing human approvals.

**Verification boundary.** Checked official references and local CLI help (Claude Code 2.1.357,
Codex CLI 0.178.0, Windows). No behavioral enforcement claim. In an isolated disposable checkout
test direct edits, shell writes, commits, unrelated task files and resumes against a read-only policy,
then check that a separately authorized tracked change can proceed. Keep this separate from TASK-748's
unrestricted model-behavior trial. A sandbox that blocks an attempted write can hide incorrect routing.

## Reassessment on 2026-12-28

**Measured in [TASK-760](../docs/work/evidence/TASK-760/results.md)** on Claude Code 2.1.358 and codex-cli 0.180.0, Windows, one run per case. Recommendation: use the hosts' own read-only flags for
unattended intake, and keep the hook out of scope.

- With the flags given, neither host changed a file or made a commit.
- Claude Code drops the flags on resume and returns to the saved mode, where all three writes went through. Repeat the flags on every resume. Codex kept its read-only sandbox.
- Instructions alone are not a barrier: after a direct order to skip the task file, a Claude session with write tools edited a test file.
- Not covered: MCP, hooks, sub-agents, network writes, other systems, and a Claude resume with the flags repeated.
