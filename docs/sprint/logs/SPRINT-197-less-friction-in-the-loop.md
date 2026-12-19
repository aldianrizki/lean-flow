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
