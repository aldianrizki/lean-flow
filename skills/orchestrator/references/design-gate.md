# Design gate for mvp and sprint-bulk

Read before drafting a design or asking for G2 approval. Resolve `references/` from the orchestrator skill directory.
For sprint-bulk, use this checklist
with the sweep in `sprint-bulk-run.md`. An overnight execution consumes existing approvals only.

For mvp, record `gates_signed: G1 @ <sha>` on the task as soon as G1 passes. Draft the design in
`/plan` and get explicit human approval (plan exit or live prompt) before implementing. On approval,
update the same field to `gates_signed: G1,G2 @ <sha>` and add one paragraph under `## Approved design`.
Without git, use `@ <YYYY-MM-DD>`. Sprint-bulk uses the sprint field and sweep instead.
- [ ] Approach chosen over alternatives, with a one-line WHY; its file list holds only what the change needs, inside the task's declared layers — ticking or moving the task file is coordinator bookkeeping, not a design file, and a doc is listed only when the task or the change's behaviour needs it
- [ ] **Business facts** — the design reads the repo's stated business facts first (its requirements, business notes, its profile's business topics), then names each one the change touches and how it honours it; where a fact and the neighbouring code disagree, the fact wins and the design says so
- [ ] Micro-task list, each independently verifiable (for an **L** design, present + approve it section-by-section, not one monolith) — a change to working behaviour opens with its pin, inside the declared layers (a pin that belongs outside them is named as an open point, not added)
- [ ] Each `done-when` notes its **verification method** where a mechanical check exists — that named check's FAIL then blocks the *silent* tick: surface → recorded owner ruling, never tick past it quietly (ADR-021)
- [ ] **Reachability.** For each mechanical `Verify:`, check EXISTS (method present), RUNS (works here),
  REACHES (examines this target) and PROVES (passing establishes this criterion). A host checker may
  pre-screen EXISTS and REACHES. Confirm RUNS and PROVES yourself. Reject out-of-scope checks even if green.
  Name the test that fails if each negative criterion breaks. If no check reaches a criterion, explicitly
  use judgment and cite evidence. Prefer existing runners. Keep temporary probes inside the worktree
  and remove them before reporting.
- [ ] **Overnight preparation.** G1/G2 approve the Plan. Obtain separate execution approval and record all
  ten fields in sprint frontmatter (L-099, L-151). A transcript or incomplete envelope grants no authority.
  Follow `references/night-run.md` Part 1a step 4b.
  `approval_envelope: goal · scope · acceptance · design · verification · j1-delegation · capabilities · repair-policy · budget · stop-conditions @ <sha>`
- [ ] **Authority class declared per task** next to `class:` in the header metadata (night-run.md Part 0).
  J0 needs no additional approval. J1 requires recorded advance delegation and stays within its envelope.
  J2 reserves the decision for a human and parks unattended. Missing authority defaults to J2.
  Never infer authority from staffing. J2 implies HITL, but a human can attend a J1 task.
- [ ] Hard-to-reverse decision? → record it (prompt `/lean-doc-generator <adr> <subject>`); a `risk: high` task touching auth / input / secrets / data-exposure → sketch its one-line abuse case here at design time (complements the Review-time `/security-review` row — never replaces it)
- [ ] A ruling you are about to **offer** changes a shipped entry point or a frozen contract (a rule id, a published count, what a skill or check requires)? → read that entry point's own ADR first and name it in the option you offer (L-220)
- [ ] **Builder check before sign-off** — one fresh reader per G2 batch, given every task design, its frozen Done-when and the touched paths, reports contradictions and open questions; settle facts and contradictions yourself, carry only intent questions into the popup, log one `builder-check · Tn` line each (`references/builder-check.md`)
- [ ] Residual ambiguity grilled (below) until the goal is unambiguous

**Residual grill** — the detailed grill runs at intake (`/task-decomposer` Clarify); here, re-grill only what is still open —
by **frontier round** — batch questions with settled prerequisites in the host's live question tool
(`mode-choice.md` § Offer and return). Recommend an answer for each. Wait for prerequisites before asking dependent questions. An unconfirmed
`assumes:` or a `needs-info` task **BLOCKS G2** until resolved — surface it or mark it `blocked` with an unblock condition, never
park it as a passive note. A design that must be *felt* → `/prototype`, fold the verdict back into G2; a high-stakes hard-to-reverse fork → `/council` (`verdict-<slug>.md`) → ADR.
