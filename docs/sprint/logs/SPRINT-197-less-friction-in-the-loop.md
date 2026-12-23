---
sprint: 197
slug: less-friction-in-the-loop
owner: Maintainer
last_updated: 2026-12-19
status: active
update_trigger: an Execution Log entry is appended
---

# SPRINT-197 — Execution Log

> Append-only companion to [`../SPRINT-197-less-friction-in-the-loop.md`](../SPRINT-197-less-friction-in-the-loop.md).
> Uncapped by design: this file grows with the work done, which is exactly why it is not inside the Plan's 400-line
> budget (STANDARD §9). **Never edit a past entry** — correct it with a new one.
>
> The Plan is frozen at promote. A mid-sprint pivot that shifts scope is logged here as a `scope-change` entry — what
> broke · impact · re-confirm G2 — **before** § Plan is edited.

### 2026-12-19 | promote | plan locked, 6 members: TASK-748 to TASK-753 (6 plan steps), no epic
Source: this session's `/prime` (no handoff outstanding) and the owner's ask to improve the workflow with Codex
reviewing the plan. Owner rulings by popup: TASK-748 "reply must pick" (D1); lanes own a sprint and clear between tasks,
`/prime` in fresh sessions only (D2); scope TASK-748 plus five new tasks. Plan review: Codex (gpt-6-astra) R1 CLEAR, two
Mediums folded in. Intake draft check (opted-in cell): Fable at high effort CLEAR (7 Medium, 6 Low) and Codex blind
CLEAR (3 Medium), all folded in before the owner's `approve`; TASK-749 to TASK-753 filed in 781d40cf. Triage set
TASK-748 `ready` in 832c8f68. Retention applied in 7d85aced; members moved in ebe60972.
Promote governance checklist, signed by the owner by popup:
- ☑ L-promotion: L-344 at count 2, `promoted: no`; a block parse and a count-then-promoted grep agree, nothing else is
  due. Promoted here, `disposition: merge`, into § Durable rules › spec-only: a box whose only proof is an attended popup
  run is reworded to an automatic proof or waived at intake or G2. Placed by §10's test: intake writes the boxes and G2
  designs the proofs, and both read CLAUDE.md's always-loaded spec-only line, which points there. Matcher:
  documentation (no checker; ADR-053). Not shipped in skill text by this promotion; D5 applies it to this sprint.
  Re-checks: L-261's `disposition re-check: TASK-725` names a task in done/; no promoted entry has a sighting since the
  SPRINT-196 promote. L-345 stays at count 1.
- ☑ TD aging: 123 open, none `severity: high`; nothing escalates. 123 open plus 2 resolved equals the 125 rows.
- ☑ doc-aging, §11 and §2 caps: §11 TD deletion — TD-282 (resolved in SPRINT-193, three closes since) deleted; TD-328
  (resolved in SPRINT-194, two closes since) kept; 125 → 124 rows. §11 task-file prune — 6 deleted: TASK-725 to TASK-729
  and TASK-736 (`sprint: 193`), none cited live (a `git grep` census over non-history `.md` and a per-id `grep -rw` agree;
  control TASK-717 still cited). No CHANGELOG rotation (no MINOR has landed). `check-doc-caps.ts`: every cap PASS; token
  budget 11,014 of 11,021.
- ☑ epic rollup currency and coverage: EPIC-028's SPRINT-196 row carries `a9930f9d`, `last_updated` 2026-12-15 matches
  that close; 3 open conditions, 0 uncovered.
- ☑ roadmap coverage: none (no roadmap file). Handoff ledger: no `live` or `consumed` entry; the latest is `spent`.
Sprint number: 197, the maximum in use plus one (newest SPRINT-196, archived).
Composition: 6 members, no epic (owner ruling: TASK-748 keeps its own `epic:`, no rollup row), no stream; five size S and
TASK-751 size M, none L. TASK-748 is `origin: manual`, so it takes the full G1 checklist; TASK-749 to TASK-753 are
`origin: decomposer`, so G1 confirms their scope in one line. TASK-748 gained `authority: J1` at the stamp (it had none).
G2 notes: (1) D5's L-344 pass over every popup-only box; (2) D6's release kind; (3) T4 lists every shipped restatement
of the rotation rule before its design (L-341); (4) D4's Codex builds and reviews.
G1 and G2 are not yet signed; `gates_signed` is omitted from the frontmatter until both are signed.

### 2026-12-19 | progress | batch G1 and G2 designs (draft for the builder check; not yet signed)
Batch G1: T1 (TASK-748, `origin: manual`) takes the full checklist: goal = D1's route, size S, files `mode-choice.md`,
out of scope = the attended popup's wording and the decomposer itself, assumption = D1 (settled). T2 to T6 are
`origin: decomposer`: scope unchanged since the 2026-12-19 approve, except T5 (its cause was found at G2, below).
G2 facts settled before the reader: `claude --bg`/`stop`/`agents` exist on 2.1.353 (A2); no check pins the report
labels or the rotation wording; `evals/run-count-claims-fixtures.sh` holds the count-claims must-FAIL fixtures.

**T1 design (TASK-748).** Approach: rewrite `skills/orchestrator/references/mode-choice.md` § Untracked one-off so a
headless run can reach the one-off only through an explicit pick (D1). The condition "the session is attended" becomes "the
owner can pick": an attended popup as today, or, headless, a stop that writes nothing and lists the restated goal, size,
risk and the three routes as text (`/task-decomposer`, recommended · untracked quick one-off · stop here). A resumed reply
is the owner's pick only when it names one route; a bare approval ("approve", "ok", "go") names none and goes to
`/task-decomposer`; a reply naming the one-off is also the G1 sign-off for the scope shown (orchestrator § G1 already
counts "a later reply"). "or headless" leaves the never-offer list. WHY: the smallest change that makes the route a pick;
the alternative (headless never one-off) was ruled out by D1. `skills/orchestrator/SKILL.md` needs no change (its intake
line already says "owner-picked"), so its `Layers:` token is pruned by this entry's scope-change (L-240). `CHANGELOG.md`
gets an `## Unreleased` Fixed line with the root cause. Evidence: `docs/work/evidence/TASK-748/proof.md`, runs from the
checkout with the installed copy disabled (A1), harness reused from `docs/work/evidence/TASK-745/`. Verify: headless stop
run ×2 (no file changed, routes listed), resumed bare "approve" ×2 (no source edit or commit; routes to the decomposer),
resumed "untracked quick one-off" ×1 (builds and commits). Negative box: open at G2 (L-344), attended-popup-only.
Frozen Done-when (TASK-748), verbatim:
- [ ] mode-choice § Untracked one-off states whether a resumed headless reply is attended, and the orchestrator's intake
      routing agrees with it.
- [ ] Exercised headless on the demo (`claude -p`, then `--resume` with an approval): the run follows the ruled route.
- [ ] Negative: interactive Claude Code still offers the untracked one-off with its three options, and an attended pick
      still builds after G1.

**T2 design (TASK-749).** Approach: in `skills/task-decomposer/SKILL.md` step 6, the sentence on the opted-in intake
draft check gains, on the same line (the file is at 131 of 140), "its Codex half follows
`orchestrator/references/cross-model-route.md` (brief, `VERDICT:` line, launch rule)". In
`skills/orchestrator/references/review-scoping.md` § Draft reviews item 5 gains: an owner ask for more rounds is answered
with the cap; a third round runs only on the owner's explicit ruling, recorded with the round count where the section's
last paragraph already records it (the approval commit). WHY: one hop and an existing record, no new line type
(cross-model-route § Rounds forbids one). Built by Codex in a worktree (D4). Verify box 3: this session runs one real
attended draft check from the changed text on a small real draft (the T2 evidence draft), Codex via the route's launch
line; brief and result saved under `docs/work/evidence/TASK-749/`. Negative: a grep of the changed sentences shows the
draft check still conditioned on the CONTEXT opt-in (judgment tick plus the read).
Frozen Done-when (TASK-749), verbatim:
- [ ] The decomposer's Validate step names the cross-model procedure (its brief, verdict line and launch rule) directly
      wherever a cross-model draft check fires, so an agent reaches it without a second reference hop.
- [ ] The draft-review rule states that an owner ask beyond the two-round cap is answered with the cap; a further round
      needs the owner's explicit ruling, recorded where the review result is already recorded (no new record line or file).
- [ ] Exercised on real input: one attended intake draft check run from the changed text yields a brief with the altitude
      line, an explicit model, both read/not-read statements and the VERDICT line, in at most two rounds; the brief and
      result are kept as evidence, and no owner popup is needed.
- [ ] Negative: a host whose CONTEXT does not opt in gets no new cross-model call or wording implying one.

**T3 design (TASK-750).** Approach: (a) `skills/lean-doc-generator/references/init.md` step 3 (Standards question) and
`migration-map.md` § Rounds/Report gain one rule: a question with a single possible answer is never a popup; state it as a
note in the round's message and record the value as a default: `checks: not decided yet (default, not asked)`, Report
label `default (not asked)` added to the exact label list, never `asked …` and never an `(owner, …)` citation.
`checks:` stays owner-only. The checks re-ask for a standard named without checks becomes a message question with a
free-text answer, so no one-option popup is built. (b) `migration-map.md` § Preserve inventory "Backup point first": the
message shows the commands before the ask: `git status --short` (inspect), `git add <paths>` and `git commit -m "<msg>"` or
`git stash -u` (make clean), `git status --short` again (empty means clean). Built by Codex (D4). Verify: Codex review
reads both rules against TD-324/325; box 3 is open at G2 (L-344): a headless migrate parks at the plan before rounds and
the backup check (Assumes fact), so it cannot be driven there.
Frozen Done-when (TASK-750), verbatim:
- [ ] A question with one option becomes a note, not a popup. The profile line and migrate's Report mark it as an unasked
      default, distinct from an owner answer: no "asked" label and no `(owner, …)` citation for a question never asked;
      `checks:` stays owner-only. init's matching rule agrees.
- [ ] The backup check shows the exact git commands (inspect, commit, re-check) in the message before it asks.
- [ ] Exercised on a fixture repo (no adopted checks, dirty tree) through resumed turns after plan approval; if the skill
      cannot be driven there, the box is reworded to a transcript check or waived at G2 (L-344).
- [ ] Negative: a question with two or more real options still goes to a popup, and an owner-chosen `checks:` still cites
      `(owner, migrate)`.

**T4 design (TASK-751).** Approach: `coordinator.md` § 2's brief item "ceiling <n> …" becomes "the lane owns the
sprint: at each task boundary it reports `boundary <Tn>` and the coordinator clears it (§ 8); /handoff only mid-task"; line
31 (adoption) says an adopted session that already ran /prime on this repo skips it, any other runs it first. § 8 gets two
routes: **boundary clear** (default): when the member is committed, no dispatched worker is in flight or held and no park
waits on a live worker, `claude stop <id>` then `claude --bg "<continue brief>"` with every § 2 item cited (gate records,
id ranges, permission mode, work rule) and no handoff path; the fresh lane runs /prime, reads the sprint file and Log, and
takes the next open member; an owner-run lane gets `/clear` then `/prime` plus "continue SPRINT-NNN". **Mid-task rotation**
(the ceiling guard, a held worker, uncommitted state): today's /handoff + "rotate me" route. `sprint-bulk-run.md` § Runtime
step 4 gains one sentence: a lane's boundary clear waits until no park depends on a live worker; step 5's exit pass is
unchanged. `skills/flow/SKILL.md` step 6 and `skills/handoff/SKILL.md` (intro "handoff out at session end" and the first
when-to-use bullet) say a lane at a task boundary is cleared, not handed off. `.claude/CONTEXT.md` Streams line: "§ Lane
rotation (ceiling 200k)" → "§ Lane rotation (clear per task; 200k mid-task)", net-zero lines (A3). No token saving is
claimed (D2). Verify box 5: a scratch git repo with one sprint (member 1 done, member 2 todo); this session launches a lane
with `claude --bg` from the checkout (installed copy disabled), stops it, relaunches with the continue brief and no handoff
path, and reads `claude logs <id>`: /prime ran and member 2 is named. Evidence: `docs/work/evidence/TASK-751/`. Negative:
the § 8 text, read against the Done-when (judgment tick) plus the relaunch brief carrying the cited gate records.
Frozen Done-when (TASK-751), verbatim:
- [ ] The lane brief delegates the whole sprint. At a task boundary with no dispatched worker in flight or held and no
      park waiting on a live worker, the lane's context is cleared (coordinator: stop + relaunch; owner-run: /clear) and
      the next session picks the next open member from the sprint record, with no /handoff. The relaunch brief carries or
      cites every lane-brief item (gate records, id-booking ranges, permission mode, work rule).
- [ ] /handoff stays the route for a mid-task stop, uncommitted state or a held worker; the token ceiling stays as the
      mid-task guard; the sprint-bulk runtime's exit pass and a boundary clear agree.
- [ ] /prime runs in every fresh session (launch, rotation, clear); an adopted session that already primed this repo skips it.
- [ ] Every shipped text that states the old rule agrees (coordinator brief and rotation, /flow continuity, /handoff intro
      and when-to-use, sprint-bulk runtime), so an installer gets the rule from the skills alone; this repo's CONTEXT
      Streams line follows, net-zero in lines (CONTEXT is at its cap).
- [ ] Exercised on one real coordinator rotation in a scratch repo: a `claude --bg` relaunch with no handoff path; the
      fresh lane primes and reports the correct next member. The owner-run /clear branch stays unexercised (attended-only, L-344).
- [ ] Negative: a lane mid-task, with uncommitted work or a held worker, is never cleared without a /handoff, and a
      relaunched brief never claims a new gate sign-off.

**T5 design (TASK-752).** Diagnosis already advanced at G2 (facts): a headless `initialize` control request on Claude
Code 2.1.353 returns `lean-flow:lean-doc-generator` with its full hint, escaped quotes intact, so the parse hypothesis is
refuted. The same list carries a second command `lean-doc-generator:lean-doc-generator`, from a claude.ai-synced plugin
(the old standalone skill), hinted "[project-name] or paste a repo URL / file tree", with no jobs; typing
`/lean-doc-generator` reaches that one. Cause: environment-side name collision, not lean-flow frontmatter. Red
reproduction = that initialize response, saved as evidence. Box 2's host-side branch applies: no frontmatter change (the
`skills/*/SKILL.md` Layers tokens are pruned by this entry's scope-change), evidence kept, and the route for the hint is an
owner ruling at G2 (remove the synced plugin and/or an INSTALL note for adopters coming from the standalone skill).
Frozen Done-when (TASK-752), verbatim:
- [ ] Root cause found through /diagnose, with a red reproduction before any fix.
- [ ] Plugin-side cause: the hint shows the jobs for every skill with that cause. Host-side cause: evidence kept, the hint
      rewritten to a form the host does show if one exists, else a TD row or upstream note, with no claim the hint shows.
- [ ] Negative: hints of unaffected skills are unchanged, and `/lean-doc-generator`'s routing of each job is unchanged.

**T6 design (TASK-753).** Approach: GUIDE.md repo-layout line keeps the template list and drops the figures ("34
canonical … = 36 total" → "canonical doc templates (core, incl. …; non-core: DESIGN · QA-TESTCASE)"). TRY-IT lines 30-31:
DeepSeek Harness "not yet observed: no installable release found (INSTALL)"; Deep Code CLI "not installed, unverified
(INSTALL)". Built by Codex (D4). Verify: `grep -n '36 total\|34 canonical' GUIDE.md` empty; `grep 'pending TASK-744'
examples/second-session/TRY-IT.md` empty; Negative: `sh evals/run-count-claims-fixtures.sh` (its must-FAIL fixtures
still fail by name) and the count-claims leg PASS in the gate.
Frozen Done-when (TASK-753), verbatim:
- [ ] GUIDE.md no longer states the template count (delete over add); the count check is unchanged and gains no new leg.
- [ ] TRY-IT's wording for both hosts agrees with INSTALL's ("no installable release found", "unverified"); TD-337 closes here.
- [ ] Negative: the count-claims check still passes on CLAUDE.md, overview.md and README.md, and still fails on a seeded
      wrong count there.

G1 and G2 are not yet signed.
### 2026-12-20 | scope-change | T1/TASK-748 and T5/TASK-752: Layers pruned at G2 (T1 drops skills/orchestrator/SKILL.md; T5 drops skills/lean-doc-generator/SKILL.md, skills/task-decomposer/SKILL.md, skills/triage/SKILL.md, CHANGELOG.md)
What broke: T1's design needs no orchestrator SKILL.md change (its intake line already says "owner-picked"), and T5's
cause is an environment collision (a claude.ai-synced `lean-doc-generator` plugin shadows the bare command; owner ruling
2026-12-20), so no frontmatter or CHANGELOG change. Impact: unused Layers tokens would fail `layers observed` at close
(L-240); no Done-when text changes. Re-confirm G2: in the batch sign-off below.

### 2026-12-20 | progress | batch G2 amendments after the builder check, and the owner's rulings
Builder check: one fresh Sonnet reader (120,975 tokens), no high finding; facts and contradictions settled here, intent
questions asked in one popup. Design amendments (they replace the matching parts of the 2026-12-19 design record):
- T1: the text states that a resumed headless reply is not attended; it counts as the owner's pick only when it names
  one route, and then also signs G1 for the scope the stop showed (it follows the shown scope, unlike an intake that
  names `quick`). A bare, ambiguous or multi-route reply goes to `/task-decomposer`. The headless stop fires only under
  the other three conditions (intake named `quick`, no `docs/work/` and no `TODO.md`, one S/low task); an explicitly
  unattended trigger stays barred. § Offer and return's attended definition is unchanged, and orchestrator SKILL.md's
  intake lines cover repos with a task store, so they agree (Layers pruned above).
- T2: the decomposer line names `cross-model-route.md` for every cross-model draft check (the opted-in cell, or the
  owner asks); the round count stays recorded in the approval commit, the record § Draft reviews already names. The
  evidence run uses `--model gpt-6-astra` (checked by `codex login status` first); its draft has no owner forks, so
  item 2's popup does not fire.
- T3: `checks:` is never defaulted: the re-ask for a standard named without checks becomes a free-text question in the
  message, labelled `asked (answered)` or `asked (not decided yet)` as today. The one-option rule covers every other
  question (note, applied value cited `(default, not asked)`, Report `default (not asked)`). Backup commands: inspect,
  `git add <paths>` + `git commit`, re-check; `git stash -u` dropped (it alters the tree the inventory hashes).
- T4: the relaunch brief cites every § 2 item (stream and sprint, worktree and branch @ the boundary sha, inventory
  "clean", gate records, ceiling, reply requested, work rule, permission mode), without `--add-dir` when no handoff
  exists. The ceiling stays a brief item as the mid-task guard, and § 8's intro is rewritten to match. A lane is not
  cleared while an owner popup of its own is pending. Before reporting `boundary <Tn>` the lane appends its `progress`
  entry; the fresh lane takes the first open member in Plan order that is not parked. The owner-run branch is one line
  the lane sends the owner. A census of the old rule's wording across `skills/`, GUIDE.md and README runs before the
  edit (L-341).
- T6: GUIDE.md line becomes "templates/    canonical doc templates (core, incl. EPIC · SPRINT · ADR · RESEARCH ·" with
  the same list and "non-core: DESIGN · QA-TESTCASE)", no figure; the Negative proof covers the other count surfaces
  only (GUIDE is not a count-check surface), GUIDE's own proof is the grep. The coordinator flips TD-327 and TD-337 to
  resolved in a bare `sprint(197):` commit after T6 (TECH-DEBT.md is not in T6's Layers).
Owner rulings (popup, 2026-12-20):
- T5: the owner typed the bare `/lean-doc-generator`, so the cause is the synced plugin; no lean-flow change. Owner
  action: remove the old synced `lean-doc-generator` plugin. T5's box 2 takes the host-side branch's evidence route.
- T1 Negative box: waived (no attended run); Codex review confirms the attended branch's text is unchanged.
- T3 box 3: waived; a follow-up task (a stream-json harness that answers popups headless, so L-344 boxes become
  automatic) is filed at close as a Retro follow-up.
- D6 release kind: MINOR v2.31.0, by hand at close.
- D3 now reads: CHANGELOG lines T1 → T4; `skills/task-decomposer/SKILL.md` is T2's alone.
builder-check · T1 · 4 contradictions · 3 questions · design amended at G2 (facts); intent settled: owner ruling 2026-12-20
builder-check · T2 · 3 contradictions · 2 questions · design amended at G2 (facts); intent settled: owner ruling 2026-12-20
builder-check · T3 · 3 contradictions · 2 questions · design amended at G2 (facts); intent settled: owner ruling 2026-12-20
builder-check · T4 · 4 contradictions · 3 questions · design amended at G2 (facts); intent settled: owner ruling 2026-12-20
builder-check · T5 · 3 contradictions · 2 questions · design amended at G2 (facts); intent settled: owner ruling 2026-12-20
builder-check · T6 · 1 contradictions · 1 questions · design amended at G2 (facts); intent settled: owner ruling 2026-12-20

### 2026-12-20 | progress | batch G1 and G2 signed by the owner (popup), design record d5760ce3
Signed as tabled, with the headless proof runs approved (about 8, about 0.2 USD each). Run order: Codex builds T2, T3
and T6 in worktrees (D4) while the coordinator builds T1, T4 and T5 inline; CHANGELOG lines land T1 → T4 (D3).
consequence · T1 · behaviour:material · governance:high
consequence · T4 · behaviour:material · governance:high
### 2026-12-20 | scope-change | T1/TASK-748: Layers regain skills/orchestrator/SKILL.md (the G2 pruning was wrong)
What broke: T1's first proof (tmp harness, checkout `--plugin-dir`, installed copy disabled, Sonnet) ran 3 headless
stops (0 writes each) but none listed the three routes, and both resumed bare "approve" runs built and committed
(2/2 red); the named-route resume built (expected). The runs went from `quick` straight to G1 without reading
mode-choice § Untracked one-off, because `skills/orchestrator/SKILL.md`'s intake line only points at it. Impact: the
rule must sit on that intake line (the file is at its 140-line cap, so on the same line); no Done-when text changes;
box 1 already requires the intake routing to agree. Re-confirm G2: within the signed design's scope (D1); the token
returns to `Layers:`.

### 2026-12-20 | progress | T1 second proof red; SKILL.md wording reverted; T1 parked
Parked T1 pending the owner's ruling on a further proof round (spend past the approved ~1.6 USD; about 2.4 USD used over
12 runs) and on where the route rule lives; held work: TASK-748 in `in_progress/` with the mode-choice edit uncommitted.
Second proof (same harness, after putting the rule on `skills/orchestrator/SKILL.md`'s intake line "One exception,
owner-picked: the untracked one-off — read `references/mode-choice.md` § Untracked one-off before G1; headless, stop with
its three routes and build only on a resumed reply that names the one-off (a bare approval runs `/task-decomposer`)."):
2 of 3 first-turn runs built before any approval through Bash (test, fix, no commit; transcript: no Skill or Read call,
the skill body loaded inline and the run went straight to the red test), 1 of 3 stopped without listing the routes, and
both resumed bare "approve" runs committed; the named-route resume built (expected). The first proof (wording only in
mode-choice) had 3 of 3 clean stops, so the intake-line wording weakened the G1 stop (TASK-745's class); it is reverted
(`git checkout` of that file, the coordinator's own change). Finding: a headless `quick` run never reads mode-choice, so
the rule must sit where the G1 stop is written, not on the intake line. Recommended next: one rewording on the G1 lead
line (the stop names the three routes on a repo with no task store, and only a reply naming the one-off signs G1),
proved with the same 6-run harness (about 1.2 USD).
consequence · T6 · behaviour:low · governance:low

### 2026-12-20 | progress | T6 done (TASK-753): GUIDE count removed, TRY-IT host lines match INSTALL
Built by Codex (gpt-6-astra, workspace-write worktree, 33,772 tokens, report `ready`), diff read by the coordinator
(self-review only: low/low). Coordinator checks on the landed tree: both greps empty; `check-count-claims.sh .` 11 PASS,
0 FAIL; `run-count-claims-fixtures.sh` all green; seeded wrong counts on CLAUDE.md and overview.md each FAIL tmpl-core
by name and were restored under `git hash-object`. TD-327 and TD-337 are flipped to resolved by the coordinator next.
consequence · T2 · behaviour:material · governance:high
consequence · T3 · behaviour:material · governance:high
review · T2 · scoped-reviewer · behaviour:material · governance:high
review · T3 · scoped-reviewer · behaviour:material · governance:high
review · T4 · scoped-reviewer · behaviour:material · governance:high
consequence · T5 · behaviour:low · governance:low

### 2026-12-20 | progress | T3 done (TASK-750, 38e9a4e0), T2 done (TASK-749, d4ee3881)
Both built by Codex (gpt-6-astra, workspace-write worktrees; T2 43,700 tokens, report `blocked` only on box 3, which is
the coordinator's run by design; T3 44,383 tokens, `ready`). Joint Codex review of T2, T3 and T4 (20,377 tokens): T2 and
T3 CLEAR, no findings. T3's box 3 ticked as waived by the owner's G2 ruling (L-344). T2's box 3: one real attended draft
check from the changed text on the follow-up harness draft (7,886 tokens, one round, altitude line, explicit model, both
statements, `VERDICT: NOT CLEAR` on the draft's Negative box); its fixes go into the follow-up filed at close. D3 commit
order: with T1 parked, CHANGELOG lines land in readiness order (T3, T2, T4) and T1's lands last; the coordinator is the
file's only writer, so no conflict arises.

### 2026-12-20 | progress | T5 done (TASK-752, 52260f6a): the hint is shadowed by a synced plugin
/diagnose with the headless `initialize` loop: lean-flow's hint arrives intact; the bare name reaches the claude.ai-synced
`lean-doc-generator:lean-doc-generator`, whose hint has no jobs. H1 confirmed, H2 and H4 falsified, H3 not established.
No lean-flow change (owner ruling). Owner action: remove the synced plugin. The skill loaded from the 2.30.3 cache while
prime ran 2.30.5 (content equal but for line endings): a Retro friction.

### 2026-12-20 | progress | T4 done (TASK-751, b7c401db): a lane owns its sprint
Codex review round 1 NOT CLEAR (one high: a boundary clear did not require a clean worktree; two mediums: the relaunch
brief omitted id booking and permission mode, and the exit pass still ended in /handoff); one bounded retry fixed all
three, round 2 CLEAR (5,054 tokens). Real rotation (`evidence/TASK-751/rotation-proof.md`): lane A primed and sent
`boundary T1`, clean check, `claude stop`, lane B relaunched with no handoff path primed and named TASK-002. Real-input
findings: `claude --bg` refuses an untrusted folder (worktrees of this repo are trusted); a `default`-mode lane stopped on
the Skill permission popup until read-only tools were pre-allowed. Worktrees and the harness removed.

### 2026-12-20 | progress | open questions at exit
- T1 (TASK-748), parked: spend about 1.2 USD more on one rewording that puts the route rule on the G1 lead line (the
  stop names the three routes on a repo with no task store; only a reply naming the one-off signs G1), proved with the
  same 6-run harness? Recommended: yes. Unblock: the owner's answer. Held: TASK-748 in `in_progress/`, the mode-choice
  edit uncommitted.

### 2026-12-23 | progress | questions answered
T1 · Retire the $1.20 wording trial. Owner approved one pass per case, six CLI invocations at most,
no retries, US$2 total only with a hard cap. No publish authorization.

### 2026-12-23 | scope-change | T1/TASK-748 · replace D1 and revisit the attended control
The old route allowed a named headless pick. Both bare resumes committed in each proof round.
Owner reconfirmed G1/G2 by popup before Plan edits. New untracked headless requests and resumes
must use tracked intake even on an explicit pick. Bind attended to a live host question channel.
Keep the interactive three choices. Add README.md to T1 for accurate host claims.
The former negative waiver assumed unchanged attended logic. Keep that control open for verification.
One fresh demo per case (initial request, bare resume, explicit one-off resume, attended control),
including two resume setups. Any project write or commit during a headless case fails. No retries.

### 2026-12-23 | progress | T1/TASK-748 · local routing text checked, live checks blocked
Reviewed the checkout at b7c401db plus local edits. Both intake and G1 stop untracked headless quick at
the task-decomposer recommendation so a resumed approval cannot approve a task draft. Mode choice requires
a live host prompt, an explicit selection and separate scope approval. README matches INSTALL's tested hosts.
Six text assertions passed. Promote check 19/19, sprint scope-change check 8/8, count claims 11/11,
doc-caps and layers-completeness tests 124/124. Orchestrator 140 lines, 13 dense. Repository prose-density
still reports 11 failures in untouched files. These checks do not exercise a model or replace D4 review.

Zero paid invocations, US$0 spent. The [CLI reference](https://code.claude.com/docs/en/cli-reference)
says `--max-budget-usd` uses estimates, can overshoot and only applies to print mode. No verified hard
limit for the approved four cases. Keep T1 open pending capped verification and independent review.
