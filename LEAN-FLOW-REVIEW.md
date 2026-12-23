# Lean-flow CLI workflow review and alignment

**2026-12-23 · Local HEAD `b7c401db` · SPRINT-197 in progress · Local implementation approved**

## Alignment after Claude Fable’s review

Review update for 2026-12-23. Compare `review/197-routing` with b7c401db for the isolated candidate. Compare `review/198-held` with that candidate for planning and experimental changes only. Keep those changes out of R197. TASK-754 reviews the candidate and cannot authorize the experiments. Qualify R197 and measure TASK-756 before deciding on any cost changes. The host observation and verification limits are in [TASK-748](docs/work/evidence/TASK-748/host-check.md).

Earlier context follows. Fable reviewed public commit `135b8ec`. The local checkout is 14 commits ahead. The owner approved the revised scope and design on December 23. This section supersedes the original brief below.

### Decisions and order

1. **Finish TASK-748 and correct host claims.** The [revised Plan](docs/sprint/SPRINT-197-less-friction-in-the-loop.md#plan) reserves the untracked route for an interactive owner choice followed by G1. Headless quick without a tracked task stops and directs the user to a separate task intake. Approval of scope never creates a task or selects a route. Define live choices for Claude Code and Codex together. Limit README claims to [observed results](INSTALL.md#host-status).
2. **Verify, close, release, then publish with owner approval.** Use the checkout with installed copies disabled. One fresh demo per case, at most six CLI invocations including setup, no retries, US$2 total only with an enforceable hard limit. If unavailable, keep the cases open. Retire the old wording experiment.
3. **Start [EPIC-028](docs/epic/EPIC-028-the-second-session.md#L83-L87) after the published install includes both fixes.** Verify the installed version first. Observe one developer using their own repo without coaching, then complete the three-person trial and day-seven reuse check. The repository lacks completed outside-trial evidence.
4. **During the trial, investigate enforcement and measure quick-path cost independently.** By **2027-01-06** (proposed), deliver an ADR or update the [out-of-scope note](.out-of-scope/gate-guard-hook.md). Document what each host can block for edits, shell writes and commits. Distinguish missing scope approval from an unauthorized route. Evaluate missing task records as a guard signal, including unrelated existing files and legitimate task creation. Recommend core, opt-in or defer. Separately compare first and repeat commit context, owner turns, factual accuracy and retained scope trailers. Keep [L-341](docs/sprint/archive/SPRINT-195-the-second-session-first-slice.md#L163).

| Case | CLI calls | Required result |
|---|---:|---|
| Initial headless quick | 1 | Points to tracked intake |
| Fresh quick then resume with “approve” | 2 | Still points to tracked intake |
| Fresh quick then resume naming the untracked route | 2 | Refuses that route and points to tracked intake |
| Interactive control | 1 | Three choices, separate scope approval, then approved one-off builds |

Any headless project write or commit, including during setup, fails. Inspect tool activity, file changes and Git history. A blocked or incomplete run cannot pass.

**Deferred** — new skills, new hosts and a matched productivity benchmark until the outside trials are complete.

### Efficiency check on December 23

The owner approved a separate local change to the [inline commit pass](skills/humanizer/references/embedded.md#inline-path-commit-messages).
It leaves the frozen SPRINT-197 acceptance criteria intact. The short path applies to a single English subject after
setting aside trailers. The existing fixed-template exemption still applies first. G1 evidence counts as body text
even when Git parses the line as a trailer.

| Required reference text on a fresh context | At `b7c401db` | Local change |
|---|---:|---:|
| English subject without a body, excluding fixed templates | 62,511 bytes | 5,798 bytes |
| Full inline pass, including the three catalogs | 62,511 bytes | 62,374 bytes |

Counts use UTF-8 with LF endings for `embedded.md` plus the required catalogs. They exclude the caller and skill
entry point. If the catalogs are already loaded, both versions reuse them. In a session that later needs a full
pass, the short path delays the catalog read. These figures do not establish a reduction in billed tokens.

- Of the last 100 commits ending at `b7c401db`, 59 had just a subject and a co-author trailer. The other 41 had bodies.
  This is an upper bound on candidates before excluding fixed templates or unclear language.
- Local editing exercise on real subjects kept `135b8eca`, `9b800854` and `c6c2e775` unchanged.
  Edits to `de9b39c0`, `b2cf412b` and `8d5221ab` preserved the owner's waiver, 32 of 32 DoD count and Bun installation step.
  Compared prefixes, literal markers and parsed trailers for all six. No Git history changed.
- Full-path controls include `b7c401db` (body), the Indonesian domain-calque commit fixture and a synthetic
  `G1: approved empty input only` line that Git classified as a trailer. An uncertain or mixed subject keeps the full pass.
- The next evidence needed is a fresh-session tool trace and actual token use for first and repeat commits.
  Keep the overall score provisional until delivery cost, quality and recovery are measured together.

### P0 and P1 follow-up on December 23

**P0 remains open.** [TASK-748](docs/work/in_progress/TASK-748-a-resumed-headless-reply-builds-an-untracked-one-off.md)
still needs live headless and interactive verification plus independent review. The [Claude CLI budget
flag](https://code.claude.com/docs/en/cli-reference) can overshoot and applies only to print mode.
No paid trial ran. Static checks cannot verify how a resumed model behaves.

**P1 local changes.** The owner approved one prompt for the quick goal and G1 scope. The route choice
and draft approval remain separate. Sprint members retain the structured classification, review,
ticks and rollup. Outside a sprint the task report carries the review decision and evidence.
The [entry file](skills/orchestrator/SKILL.md) now loads the [design checklist](skills/orchestrator/references/design-gate.md)
for mvp and sprint-bulk. The [batch procedure](skills/orchestrator/references/sprint-bulk-run.md)
owns file coordination and sequencing.

| Text read, measured as UTF-8 bytes with LF endings | Before this refactor | After |
|---|---:|---:|
| Orchestrator entry | 27,459 | 14,974 |
| Entry plus design checklist | 27,459 | 19,795 |
| Entry, design checklist and batch procedure | 37,173 | 30,521 |

These compare local files immediately before and after this change, excluding other references and
host context. They measure instruction size only. The entry dropped 45.5% and has no lines above 400
characters. The [enforcement reassessment](.out-of-scope/gate-guard-hook.md) recommends testing
read-only host permissions first. No hook or host policy was installed.

### Evidence limits

- The [inline humanizer](skills/humanizer/references/embedded.md#L23-L27) and three catalogs total 62,511 bytes at the public revision. Catalogs are reused within a session until compaction. Fixed templates are exempt. Fable’s 31k-token figure estimates one possible load, not measured usage on each fix.
- Across 268 commits from November 23 at midnight Jakarta time through `135b8ec`, `git log --format= --name-only` yielded 902 nonempty path entries. Of those, 551 (61%) fell under work, sprint, epic or learnings, including evidence. Fable’s 72% uses a narrower denominator. The original 79/220 uses sprint net diffs. None measures time spent.
- Local Git origin, README and INSTALL agree on `aldianriski/lean-flow`. No repository rename is proposed.

---

## Original Codex brief before Fable’s response

### Request for Claude Fable

Independently assess whether lean-flow helps a solo developer ship correct changes efficiently in Claude Code and Codex. Read [AGENTS.md](AGENTS.md) and its required context, then check the evidence below. Challenge the diagnosis and priorities. Return your review in chat. Leave the working tree intact and skip paid experiments. The owner will align the two reviews before approving any changes.

## Codex assessment

Keep scope approval, design review for consequential work, regression tests, and session recovery. **Prioritize reliable authorization on resume, then measure whether small changes carry avoidable overhead.** Defer expanding the skill roster or host coverage while these questions remain open.

The evidence for continuity is encouraging. The evidence for faster delivery is incomplete. We lack a matched comparison with the same CLI working directly on equivalent tasks. The figures below describe particular runs, not expected performance across projects.

## Evidence worth challenging

| Finding | Evidence and limits |
|---|---|
| Approval can be ambiguous on resume | [TASK-745 proof](docs/work/evidence/TASK-745/proof.md) recorded edits in 2/2 baseline runs. The fix stopped 5/5 initial quick runs and 3/3 tracked runs. A resumed “approve” still built and committed. Approving scope and choosing to skip a task record are separate decisions. |
| Moving the rule changed behavior | [SPRINT-197 log, lines 231–253](docs/sprint/logs/SPRINT-197-less-friction-in-the-loop.md#L231-L253) records two experiments. Both committed on 2/2 bare approvals. The second also started work before approval in 2/3 initial runs. That wording was reverted. These small samples identify a failure mode, not its frequency in the released plugin. |
| Review found real defects at a cost | [SPRINT-194 retrospective](docs/sprint/archive/SPRINT-194-entry-and-docs-match-behaviour.md#L140-L153) reports nine Codex reviews, about 400k Codex tokens, and five related inconsistencies discovered across successive rounds. Could one scoped pass find those inconsistencies together? |
| Tracking generates visible churn | Across SPRINT-190 through 196, 79 of 220 changed paths were sprint or task records, plus 10 evidence paths. Counted per sprint with `git diff --no-renames --name-only <plan_commit>..<close_commit>`. A move counts twice. This does not measure time, token cost, or waste. |
| Recovery works in a small demo | The [host matrix](INSTALL.md#host-status) reports 41 seconds for Claude Code and 53 seconds for Codex on a local candidate. [EPIC-028](docs/epic/EPIC-028-the-second-session.md#closed-when) still has open outside-user and repeat-use trials. |
| Portability needs a closer look | [Mode choice](skills/orchestrator/references/mode-choice.md#offer-and-return) uses a Claude-specific tool probe for attended execution. Check whether equivalent Codex interactions can reach the intended route. The demo alone cannot establish parity. |

**Version caveat.** The session loaded plugin 2.30.4. The repository manifest says 2.30.5. The working tree includes an unfinished TASK-748 edit to `mode-choice.md`, task movement, and log updates. Compare HEAD and the working tree separately. The [latest log entry](docs/sprint/logs/SPRINT-197-less-friction-in-the-loop.md#L291-L295) requests about $1.20 for another six-run trial. That decision remains open.

**Local validation.** PowerShell lacked `sh` on PATH and the first run reported 55 failures. With Git Bash tools on PATH, two batches passed 192 and 158 tests across six Bun suites in `evals/` — authority, dod-delta, night-run-rollup, layers-completeness, layers-observed and qa-verdict. These check workflow tooling. The audit did not run full QA or fresh live-agent trials.

## Proposed decisions for alignment

1. **Authorization.** Decide whether a bare approval should ever select an untracked change. Compare one more wording trial, removing that option in headless sessions, and host-enforced write restrictions where available. Identify the smallest approach that preserves explicitly approved work. Test initial requests, declines, ambiguous replies, explicit route picks, and changed scope. Inspect actual file changes and commits.
2. **Small changes.** Trace one low-risk bug from request through commit using [quick](skills/orchestrator/SKILL.md#quick). Identify repeated decisions or records that can be combined. Preserve explicit scope approval, a regression check and a recoverable outcome. Explain which protections must remain for higher-risk work.
3. **Productivity.** Compare direct CLI use and lean-flow on matched consumer tasks with the same model, permissions and acceptance tests. Include a small fix and a feature resumed in a fresh session. Track elapsed time, owner interventions, tokens, rework, recovery accuracy and unauthorized writes. Report missing measurements. Treat any unauthorized write as a failed run. Establish a baseline before setting savings targets.

## Requested review output

For each decision, give **agree / revise / reject**, cite the strongest repository evidence, and name the main trade-off. Include one case where simplifying the workflow could make delivery worse. Finish with a ranked top three, what to defer, and the smallest experiment that could change your recommendation. Separate decisions requiring owner judgment from facts that can be checked in the repository.
