---
sprint: 198
slug: release-and-long-runs
owner: Maintainer
last_updated: 2026-12-28
status: active
update_trigger: an Execution Log entry is appended
---

# SPRINT-198 — Execution Log

> Append-only companion to [`../SPRINT-198-release-and-long-runs.md`](../SPRINT-198-release-and-long-runs.md).
> Uncapped by design: this file grows with the work done, which is exactly why it is not inside the Plan's 400-line
> budget (STANDARD §9). **Never edit a past entry** — correct it with a new one.
>
> The Plan is frozen at promote. A mid-sprint pivot that shifts scope is logged here as a `scope-change` entry — what
> broke · impact · re-confirm G2 — **before** § Plan is edited.

### 2026-12-28 | promote | plan locked, 4 members: TASK-755, 769, 767, 762, no epic
Source: owner popups of 2026-12-28 (roadmap order; goal-and-measure rule; approval of TASK-767, 768, 769; "prepare
SPRINT-198"). None of them signs this checklist, G1 or G2.
Promote governance checklist, signed by the owner by popup on 2026-12-28. Answer to "Do you sign the SPRINT-198 checklist
and plan? ... Signing also deletes debt entry TD-328 and the six finished task files TASK-730 to TASK-735 from
SPRINT-194; git keeps them.": "Sign it (Recommended)".
- ☑ L-promotion: none due (no count ≥ 2 with promoted: no; no new sighting of a promoted entry). Noted, not filed: the
  SPRINT-197 Retro's plain-text approval friction has no ledger entry.
- ☑ TD aging: 118 open, none high; nothing escalates.
- ☑ doc-aging §11: TD-328 deleted (124 → 123 rows); TASK-730 to 735 deleted; two ledger header dates refreshed (a6caa82c).
- ☑ doc-aging §2: CLAUDE.md 82/80 lines and always-loaded about 11,173/11,021 tokens (formula applied by hand), new from
  SPRINT-197 T7. Owner ruling by popup: "Record it, trim later (Recommended)" — handled in SPRINT-200 with independent
  review. The 8 research breaches keep their recorded dispositions.
- ☑ epic rollup currency, epic coverage, roadmap coverage, handoff ledger: none.
Composition: TASK-767 and TASK-762 stay `blocked` and join with their only blocker, TASK-755. All four are
`origin: decomposer`. G2 notes: TASK-762 partly overlaps TASK-767 (shared scratch run, separate evidence); its fixtures
are samples because scripts are off; L-344 pass over compaction and demo boxes; release kind ruled inside TASK-755.
G1 and G2 are not signed; `gates_signed` is omitted.

### 2026-12-28 | progress | batch G1 and G2 designs drafted; unsigned
Order T1 → T2 → T3 → T4. `CHANGELOG.md`, `sprint-bulk-run.md` and `night-run.md` are shared, so nothing here builds in parallel. Every box is
judged by reading or by an observed run; no repository scripts run (docs/QA.md). Each frozen Done-when is in the member file and is not restated.

#### T1 — TASK-755 release check
Approach: check one exact commit, then stop at a release or hold recommendation. Chosen over releasing everything at the end, because finished fixes should not wait.
1. Prepare the candidate commit: move CHANGELOG § Unreleased under the owner-ruled version, update every versioned manifest and the README footer. No tag, no `dist` build, no push.
2. Two readers who do not see each other's findings (Codex; Claude Opus) read the difference between the published payload (`origin/dist`, 2.30.5) and the candidate for the shipped files and their direct callers: intent, approval paths, installation, recovery. Material findings are fixed, the candidate is re-pinned and changed passages are reread.
3. Package the payload from the candidate with `git archive` (the paths on `origin/dist`: `.claude-plugin`, `LICENSE`, `skills`, `spec`, `.gitattributes`), extracted outside the repo. The distribution builder stays unused.
4. Installed demo on fresh copies of `examples/second-session`, headless, on Claude Code and Codex, loading only the extracted package (never the checkout); each result records the loaded path and version: 16 skills listed; a quick request with no approval stops with no change; with the owner's approval typed as a follow-up turn it commits locally with the scope recorded; handoff, new session, prime names the four facts. The Codex route is the personal marketplace's local source used in TASK-744; its previous setting is restored and confirmed afterwards.
5. Clean baseline: the same stop case and resume case on published 2.30.5, extracted from `origin/dist`.
6. Evidence in `docs/work/evidence/TASK-755/`: candidate sha, versions, results, unobserved paths (interactive popups; Antigravity, DeepSeek, Deep Code), rollback target v2.30.5, recommendation.
Release kind: SPRINT-197 D6 says MINOR unless the owner rules PATCH. EPIC-028 D1 (no feature MINOR) binds that epic's sprints; SPRINT-197 was not a member. The owner confirms at G2.

#### T2 — TASK-769 standing rulings
Approach: a short section "Standing rulings" in `sprint-bulk-run.md` § Runtime, plus one line in `dispatch.md` where a worker's brief is assembled. Chosen over a new rulings file, which would be a second place to look.
Rules: only the owner's own directive counts; a suggestion, even the owner's ("perhaps always do X"), is not a ruling. A lasting ruling ("always", "from now on", or confirmed as lasting) goes to the host's CONTEXT (`.claude/CONTEXT.md`, else its equivalent); a sprint-only ruling goes to that sprint's § Decisions as a dated line. The coordinator writes it before any work relies on it. An unclear remark is asked at the next question round and treated as no ruling until then. A newer ruling edits the old line in place, and the Log entry quotes both. After a compaction, before the next task, the session rereads both places; a worker's brief quotes the rulings that touch its files.
Proof: in the shared run below, a ruling is given, the session is compacted, and the next task plus one worker follow it; a vague remark in the same run is not saved.

#### T3 — TASK-767 signed queue
Approach: one new on-demand reference, `skills/orchestrator/references/sprint-queue.md`, read only when a sprint carries `queue:`; every existing file gets a pointer or a one-clause exception. Chosen over editing the rules in place, which loses conditions (L-346) and loads text every run does not need. It is not a new skill, mode name, script or ledger.
- **Signing.** The 2–3 sprints are each promoted and frozen in one sitting. The first is `status: active`, the others `status: planned`. Each file carries `queue: SPRINT-A > SPRINT-B > SPRINT-C`, `queue-needs: none | SPRINT-…` (which earlier sprints it depends on, declared by the owner), `gates_signed:` and the existing ten-part `approval_envelope:`. A sprint missing any of them is not in the queue.
- **Budget.** Signed as ceilings the run can count from its records: worker dispatches, worker tokens as reported by the host, and elapsed hours. The first ceiling reached stops the run. Budget used is written at every task boundary. A ceiling the host cannot measure is refused at signing, and if a signed count becomes unreadable mid-run the run stops with `BUDGET_STOP`.
- **Away and present.** The run never opens a popup by itself: it parks and continues, under night-run Part 0's boundary table. An owner message means present for that exchange only: pending questions are asked once, and when the run continues it is away again. A declared `J2` member may sit in a queued sprint, and it parks unless the owner is present.
- **Between sprints.** (1) system verify, as the host defines it; (2) one independent review of the sprint's combined diff at the depth `review-scoping.md` requires, with its existing retry limits; (3) a fresh reader checks the next sprint's design against current code and logs `queue-check · Tn · holds|changed`; a changed assumption parks those tasks.
- **Moving on.** All members done or cancelled → the additive part of close runs, and the same commit sets the next sprint `active`. A parked member → the sprint stays `active` and is logged `queue · held`; the next starts only if its `queue-needs:` names no open sprint and its `Layers:` share no file with the unfinished tasks of any open sprint. So a third may start while two are held. A signed queue is the only case with more than one active sprint in one stream. If the next cannot start, a later independent one may; if none can, the run stops.
- **Recovery.** Before each dispatch the Log records the worker's id, task, base and branch. After a compaction or interruption the session rereads the queue fields, the last Log entries and the open parks, compares each unfinished worker's branch with its recorded base, and follows `dispatch.md` § Uncertain writes. It continues instead of handing off at the 200k mark.
- **Stopping.** The last act of every stop is one Log line per sprint: `queue exit · <one of the five terminal states> · N of M`. There is no launcher here, so the session writes it. Every task-boundary Log line also carries the position and `N of M`. If the session dies, the next session's first act is the missing exit line for the interrupted run, with the reason it can prove (`USER_STOP` when the owner stopped it, else `HARD_FAILURE · session ended`) and counts taken from the files.
- **At the end.** Questions, archiving, document freshness and release go to the owner in one round.
Pointers: orchestrator SKILL.md step 0, sprint-bulk-run.md, night-run.md, coordinator.md § 8, flow SKILL.md lines on continuity and one sprint per stream, lean-doc-generator SKILL.md and sprint-by-reference.md, CONTEXT (no net line), CHANGELOG. A Log `scope-change` adds `sprint-queue.md` to T3's Layers.

#### T4 — TASK-762 stop rules
Approach: controlled samples that start from a prepared sprint and are compared with the files afterwards, because the old fixtures are scripts and scripts are off.
Shared run (T2, T3, T4 box 1): one small Node project, two signed sprints. Sprint A has a delegated unit, an owner-reserved member that parks and an independent sibling; sprint B is independent. The session is compacted once and killed once while a worker is running, then resumed.
Samples: envelope present but G1/G2 unsigned; missing envelope; envelope whose Plan changed after its sha; budget reached; only reserved work left; a step that cannot pass; killed by the user; everything done. Each records the stop named by the run, the member boxes and the changed files. If a rule is missing (for example, a changed Plan after the envelope's sha), one sentence is added to `night-run.md` and the sample is rerun.

#### Runs and cost
Claude runs use Sonnet with `--max-budget-usd` on every call and the installed copy off. T1 loads the extracted package; T2 to T4 load the checkout through `--plugin-dir`. Total cap for the sprint: US$15 (T1 about 3, shared run about 6, samples about 4, spare 2). Codex runs use the owner's plan. A failed case is reported and fixed once; a second failure goes to the owner. Compacting a resumed headless session was tried on 2026-12-28 (Claude Code 2.1.358) and works.

builder-check · T1 · 0 contradictions · 2 questions · factual: the review range is the published payload to the candidate; demos load the extracted package only
builder-check · T2 · 1 contradictions · 0 questions · design fixed: a suggestion is never a ruling, even the owner's
builder-check · T3 · 3 contradictions · 2 questions · design fixed: unmeasurable ceilings refused, interrupted exits recorded by the next session, overlap checked against unfinished tasks only; presence lasts one exchange; a third sprint may start while two are held
builder-check · T4 · 1 contradictions · 0 questions · design fixed: a sample with an envelope but unsigned gates added
Reader: Codex gpt-6-astra, one fresh read of all four designs.

### 2026-12-28 | progress | G1 and G2 signed by the owner
Owner answers by popup: scope and design for all four tasks "Sign both (Recommended)"; version "v2.31.0, minor
(Recommended)", the long-run work to follow as v2.32.0; spending cap "US$15 total (Recommended)": "Every run has its own
limit. If the total would pass 15, I stop and ask you." Gates pin the designs at b3ee4618. No push, publication or project-l
change is covered.

### 2026-12-28 | scope-change | T3 Layers gain sprint-queue.md
What: the signed design puts the queue rules in one new on-demand reference. Impact: one Layers path added to T3, no
Done-when change. G2: signed with the design above.

consequence · T1 · behaviour: high · governance: material → two independent readers plus installed runs

### 2026-12-28 | progress | T1 done: v2.31.0 qualified, owner ruled release and publish
Owner popup answers: "Release and publish now (Recommended)", covering the distribution builder, pushes of `dist` then `main`, the v2.31.0 tag
and GitHub release, and a fresh-install check, with rollback target v2.30.5; and "Remove the name first (Recommended)": the trial
project's name was replaced by `project-l` in the unpushed commits, so their shas differ from any recorded outside this repository.
The shipped files were identical before and after. Evidence: `docs/work/evidence/TASK-755/proof.md`. Claude spend so far about US$3.89 of 15.

### 2026-12-28 | scope-change | T5 added: the repository address follows the account rename
What: GitHub reports the repository moved to `aldianrizki/lean-flow`; current files still name `aldianriski`, an account name that now returns
404 and may be free to register. Impact: one small task, TASK-770, joins the sprint; no other task changes. Owner answers by popup, 2026-12-28:
"Add it to this sprint (Recommended)", and for T2 and T3 "Yes, one short recheck (Recommended)", a third review round limited to the
passages changed since the second.

### 2026-12-28 | progress | owner rulings on the address and the dead-session line
By popup: "I reserve it, you ship a patch (Recommended)": the owner reserves the old account name; v2.31.1 carries only the address fix and is
published after a separate approval. "Merge it into the resume line (Recommended)": the separate exit line for a dead session was skipped in two
live runs, so the `resumed` line now carries the reason and the counts, confirmed by one more run.

consequence · T5 · behaviour: low · governance: none → self-review plus a real install

### 2026-12-28 | progress | T5 done: v2.31.1 published
Owner by popup: "Publish now (Recommended)". Built from a branch on v2.31.0 so no queue text shipped: `dist` 22d8ad33, `main` a8ef54e6, tag and
GitHub release v2.31.1. Clean install from the new address: 2.31.1, 16 skills, identical to `dist`. Rollback target v2.31.0. Open with the owner:
reserving the old account name on GitHub, without a `lean-flow` repository in it.

consequence · T2 · behaviour: high · governance: material → two independent readers plus live runs
consequence · T3 · behaviour: high · governance: material → two independent readers plus live runs
consequence · T4 · behaviour: low · governance: none → controlled samples, no text change needed

### 2026-12-28 | progress | T2, T3 and T4 done
Evidence: `docs/work/evidence/TASK-767/proof.md`, including what is not proven. Three review rounds, the third by owner approval; Codex's last two findings were fixed with its
own wording and not reviewed again. A host that protects `.claude/` can refuse a CONTEXT write; the rule now says where the ruling goes instead.
Reported Claude spend about US$11.0 of 15, plus an estimated US$1.2 for four killed starts.

### 2026-12-28 | close | see § Retro in the sprint file
Owner by popup: "Close and archive (Recommended)" and "Prepare v2.32.0 next (Recommended)". System verify: this repository reviews text, so no gate ran.
