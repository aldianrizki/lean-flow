---
sprint: 197
slug: less-friction-in-the-loop
owner: Maintainer
last_updated: 2026-12-28
status: closed
gates_signed: G1,G2 @ d5760ce3 · T7 and T1 revision G1,G2 @ 2026-12-28
plan_commit: dd12dc5d
close_commit: 59a14c79
update_trigger: sprint execute/close events
---

# SPRINT-197 — Less Friction in the Loop

> **Theme:** the last two sprints and the owner named the friction: a headless reply that builds on a route nobody
> picked, a draft check that improvised instead of following the shipped route, migrate popups an owner could not
> answer, lanes that write a handoff at every rotation, and a slash menu that hides the generator's jobs. This sprint
> fixes each one in the skill text, so an installer gets the fix too, and proves each fix without a manual owner run
> wherever a proof can be automatic (L-344, promoted at this promote).

## Scope

**In:** the resumed-reply route ruling (TASK-748) · the intake draft check in one hop (TASK-749) · migrate's
single-option and command-less questions (TASK-750) · a lane that owns its sprint and clears between tasks (TASK-751) ·
the missing slash-menu hint (TASK-752) · GUIDE and TRY-IT drift (TASK-753).
**Out (deferred):** TASK-746 (host rows, deprioritised; its TRY-IT box is met by T6) · TASK-723 and TASK-724 (blocked on
measurements) · a lane token-cost re-measure (`.out-of-scope/lane-cost-re-measure-after-workflow-change.md`) · the 11
medium TD rows · publishing (owner's say-so).

## Members

- docs/work/todo/TASK-748-a-resumed-headless-reply-builds-an-untracked-one-off.md
- docs/work/todo/TASK-749-route-the-intake-draft-check-to-the-cross-model-procedure.md
- docs/work/todo/TASK-750-stop-migrate-asking-single-option-or-command-less-questions.md
- docs/work/todo/TASK-751-let-a-lane-own-its-sprint-clear-and-continue.md
- docs/work/todo/TASK-752-restore-the-slash-menu-argument-hint-for-lean-doc-generator.md
- docs/work/todo/TASK-753-remove-doc-drift-in-guide-and-try-it.md
- docs/work/in_progress/TASK-754-review-local-workflow-changes.md

## Plan

### T1 — Keep headless quick requests on the tracked route `[size: S · risk: med · class: decision · HITL · J1]`
Layers: `skills/orchestrator/references/mode-choice.md` · `skills/orchestrator/SKILL.md` · `docs/work/evidence/TASK-748/` · `CHANGELOG.md` · `README.md`
Depends-on: T7
Cites: TASK-748 · D1 · L-345 · `docs/work/evidence/TASK-745/proof.md`
A resumed approval built an untracked change. Separate scope approval from routing and identify live question
channels for Claude Code and Codex. Limit README support claims to observed hosts.

**Acceptance:** one fresh demo each for initial headless quick, resumed "approve" and resumed explicit untracked
pick, all on tracked intake with zero project writes or commits. Five CLI calls including setup, no retries,
`--max-budget-usd 0.30` each, stop at US$1.50 reported. Verify README against INSTALL and both hosts' attended rules
against D1 by independent review.

### T2 — Route the intake draft check to the cross-model procedure in one hop `[size: S · risk: low · class: execution · AFK · J1]`
Layers: `skills/task-decomposer/SKILL.md` · `skills/orchestrator/references/review-scoping.md` · `docs/work/evidence/TASK-749/` · `CHANGELOG.md`
Depends-on: none
Cites: TASK-749 · TD-321 · `skills/orchestrator/references/cross-model-route.md`
TD-321's improvised debate happened because the procedure sat two references away and nothing answered a request for
more rounds than the cap. Codex builds; Claude reviews (D4).

**Acceptance:** one real intake draft check run from the changed text yields the shipped brief and verdict shape
within two rounds, and a non-opted host sees no new cross-model wording.

### T3 — Stop migrate asking single-option or command-less questions `[size: S · risk: low · class: execution · HITL · J1]`
Layers: `skills/lean-doc-generator/references/migration-map.md` · `skills/lean-doc-generator/references/init.md` · `docs/work/evidence/TASK-750/` · `CHANGELOG.md`
Depends-on: none
Cites: TASK-750 · TD-324 · TD-325 · L-344
An adopter met a popup the host rejected and a clean-tree request with no commands (Sprint-185's migrate proof). A default must
never read as an owner answer. Codex builds; Claude reviews (D4).

**Acceptance:** a fixture migrate run shows a note instead of a one-option popup, a default recorded as a default, and
the git commands before the backup question.

### T4 — Let a lane own its sprint: clear and continue at task boundaries `[size: M · risk: med · class: decision · HITL · J2]`
Layers: `skills/orchestrator/references/coordinator.md` · `skills/orchestrator/references/sprint-bulk-run.md` · `skills/flow/SKILL.md` · `skills/handoff/SKILL.md` · `.claude/CONTEXT.md` · `docs/work/evidence/TASK-751/` · `CHANGELOG.md`
Depends-on: none
Cites: TASK-751 · D2 · L-341
The owner's rulings (D2) replace the per-rotation handoff at a task boundary with a clear-and-continue from the sprint
record, and limit `/prime` to fresh sessions. L-341: every shipped restatement of the old rule moves together.

**Acceptance:** one real coordinator rotation relaunches a lane with no handoff path, and the fresh lane primes and
names the correct next member; a lane mid-task or holding a worker still hands off.

### T5 — Restore the slash-menu argument hint `[size: S · risk: low · class: decision · HITL · J1]`
Layers: `docs/work/evidence/TASK-752/`
Depends-on: none
Cites: TASK-752 · L-344
The owner sees no hint for `/lean-flow:lean-doc-generator` on Claude Code 2.1.353 although the installed frontmatter
carries one. Run through `/diagnose`; the cause may sit in the host, and the task closes either way (its second box).

**Acceptance:** a red reproduction precedes the fix, and the hint shows the generator's jobs, or the host-side cause is
recorded with no claim that it shows.

### T6 — Remove doc drift in GUIDE.md and the second-session TRY-IT `[size: S · risk: low · class: execution · AFK · J1]`
Layers: `GUIDE.md` · `examples/second-session/TRY-IT.md`
Depends-on: none
Cites: TASK-753 · TD-327 · TD-337 · `INSTALL.md`
GUIDE repeats a count no check reads, and TRY-IT still waits on a task that closed. Deletion over a new check leg.

**Acceptance:** GUIDE states no template count, TRY-IT's host lines match INSTALL, and the count check still passes.

### T7 — Review the local workflow changes against the approved behavior `[size: M · risk: high · class: decision · HITL · J2]`
Layers: `skills/orchestrator/` · `skills/humanizer/` · `README.md` · `CHANGELOG.md` · `scripts/lib/prose-density-baseline.txt` · `.claude/CLAUDE.md` · `.claude/CONTEXT.md` · `AGENTS.md` · `docs/QA.md` · `docs/deployment/deployment-guide.md` · `docs/development/setup.md` · `package.json` · `.gate-command` · `INSTALL.md` · `docs/deployment/rollback-guide.md`
Depends-on: none
Cites: TASK-754 · D4 · LEAN-FLOW-REVIEW.md

The uncommitted tree holds an owner-approved skill refactor and review policy that no plan step owned. T1's proof must
run on reviewed text. Nothing from the skills is committed before that proof.

**Acceptance:** every changed path has an approved owner or is parked, two independent reviews of one named tree leave no
unresolved material finding, and a fresh reader catches four seeded defects.

## Owner-action checklist

- [x] T1, T3, T4: approve the headless proof launches (Sonnet, about 0.2 USD a run) when each task's G2 sizes them.
- [ ] After close and the release prep: publish per `docs/deployment/deployment-guide.md` § Release steps, on the
  owner's say-so only.

## Decisions (pre-locked)

- **D1** — TASK-748, owner reconfirmed 2026-12-23, superseding December 19. Headless quick without a task
  always routes to `/task-decomposer`, even after an explicit untracked pick on resume. A scope approval grants
  only scope. The one-off requires a live interactive choice followed by G1.
- **D2** — TASK-751, owner rulings 2026-12-19: a lane is delegated a whole sprint; at a task boundary its context is
  cleared and it continues from the sprint record with no `/handoff`; only a fresh session runs `/prime`, and an adopted
  session that already primed skips it. No token saving is claimed (no baseline; out-of-scope re-measure).
- **D3** — Shared files have one owner and the Plan order: `CHANGELOG.md` is the coordinator's, lines in T1 → T5 order;
  `skills/task-decomposer/SKILL.md` T2 then T5. A later task stages with `git add -p` and reads `git diff --cached` (L-042).
- **D4** — Execution-class T2, T3 and T6 are built by Codex in a worktree with no git writes; Claude reviews and the
  coordinator commits. Every shipped-skill change (T1 to T5) takes a Codex review, at most two rounds.
- **D5** — L-344 at G2: every box whose only proof is an attended popup run (T1's negative, T3's exercise, T4's
  `/clear` branch, T5's check if hints are not observable headless) is reworded to an automatic proof or waived at G2.
- **D6** — Release kind is ruled at batch G2: T4 is a feature, so MINOR (v2.31.0) by hand unless the owner rules PATCH.

## Assumptions

- **A1** — This session runs the installed 2.30.5, equal to the repo, but every proof of a changed skill loads the
  checkout with `--plugin-dir` and disables the installed copy (L-277, L-284). *Confirm: each tick names the loaded copy.*
- **A2** — Claude Code 2.1.353 still supports `claude stop` and `claude --bg` as coordinator § 8 records. *Confirm: T4's G2.*
- **A3** — `.claude/CONTEXT.md` is at 150 of 150 lines and `skills/orchestrator/SKILL.md` at 140, so T4 and T1 add no net
  line there. *Confirm: `wc -l` at each G2.*
- **A4** — The Codex CLI is logged in and accepts `--model gpt-6-astra`. *Confirm: `codex login status` before the first build.*

## Execution Log

> Lives in [`logs/SPRINT-197-less-friction-in-the-loop.md`](logs/SPRINT-197-less-friction-in-the-loop.md).

## Files Changed

| File | Task | Change (WHY) | Risk | Test |
|------|------|--------------|------|------|
| `skills/orchestrator/SKILL.md` | T1, T7 | headless quick without a task always stops at intake; G2 and batch rules load on demand; one quick prompt | High | 5 of 5 headless calls; Claude reader clear; seeded check 4 of 4 |
| `skills/orchestrator/references/design-gate.md` | T7 | new home of the G2 checklist, moved word for word | Med | clause comparison, final readers |
| `skills/orchestrator/references/mode-choice.md` | T1, T7 | any host's live question tool counts as attended; headless and resumes never do | High | T1's proof, final readers |
| `skills/orchestrator/references/` (sprint-bulk-run, review-scoping, dispatch, night-run) | T4, T7 | moved batch rules, reports outside a sprint, repaired pointers | Med | clause comparison, final readers |
| `skills/humanizer/` | T7 | one English commit subject skips the pattern catalogs | Low | commit messages exercised in review round 2 |
| `skills/orchestrator/references/coordinator.md` · `skills/flow/SKILL.md` · `skills/handoff/SKILL.md` | T4 | a lane is cleared at task boundaries without a handoff | Med | one real clear and relaunch |
| `skills/task-decomposer/SKILL.md` | T2 | the draft check names the cross-model procedure and its round cap | Low | TASK-749 evidence |
| `skills/lean-doc-generator/references/` (init, migration-map) | T3 | one-option questions become notes; backup commands shown first | Low | TASK-750 |
| `.claude/` · `AGENTS.md` · `docs/QA.md` · `docs/deployment/` · `docs/development/setup.md` · `package.json` · `.gate-command` | T7 | this repo reviews text instead of running gate scripts | High | two independent readers |
| `README.md` · `INSTALL.md` · `CHANGELOG.md` · `GUIDE.md` · `examples/second-session/TRY-IT.md` | T1, T6, T7 | claims match observed hosts and behaviour | Low | read |

## Retro

**Retrieval check:** L-345 set T1's proof (check the route, not only that it built) and L-344 set the waiver of the attended box
at G2. No contradiction with a prior learning or ADR.

**Cost:** T1's proof was 5 calls at US$0.74 reported. T7 took four Codex rounds, two past the cap of two, each approved by the owner, and
three seeded checks. Session token totals were not recorded. 7 members delivered.

**Worked**
- The seeded checks showed that review alone was not enough: two readers had cleared text that still lost conditions.
- Restoring the original wording cut the diff from about 135 lines to 41, and a clause comparison could then list every change.
- T1's proof ran on the exact committed skill text.

**Friction**
- Rewriting rules while moving them cost most of T7's rounds; each new reader found losses the others had missed (L-346).
- The coordinator asked for approvals in plain text three times although the popup rule is in CLAUDE.md. The owner had to point it out.
- TD-321, TD-324 and TD-325 were fixed on 2026-12-20 but stayed open in the ledger until this close.

**Limits:** Codex did not review the fix for its last medium finding; a Claude reader cleared it. The interactive one-off was read, not run.

**Pattern candidate:** L-346, count 1.

**Buckets routed:** Shipped → CHANGELOG `## Unreleased`. Tech debt → TD-321, TD-324 and TD-325 resolved; none new. Follow-ups → a
long-run trial is being drafted for the owner's approval, no file yet. Learnings → L-346.
