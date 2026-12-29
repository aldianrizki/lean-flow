# Mode choice — one recommendation at each hand-off

## Entry-point facts

Read facts once at the entry point; pass them with the result, never reconstruct a second chooser in a caller.

- Decomposer: the `state: ready` tasks just written, their count, size/risk, `## Touches`, `depends-on:`, open `needs-info` / `## Assumes`, and declared `autonomy:` / `authority:`. Advice is **provisional — after promote the Plan decides**; there are no frozen `Layers:` yet.
- Promote's start round, before anything is written: read the same facts from the proposed members' files and the draft Plan's `Layers:` and `Depends-on:`, never from another active sprint.
- Orchestrator intake and flow entering Build cold: resolve active members by id (`dispatch.md` § Members by reference); read member size/risk, state, open `## Assumes`, autonomy/authority, and the frozen Plan's `Layers:` overlap + `Depends-on:` chain. Count the members in the proposed run, not completed members.
- Prime: use only the member frontmatter and open-DoD counts it already reads (count, size/risk, autonomy, authority, state); do not load Plan bodies or Assumes for advice. Missing facts remain unknown; say which confirmation execution needs.

An open assumption is marked `**open:**` or asks for confirmation; informational bullets are not open. Absent authority is **J2**, never inferred from AFK. Unknown readiness cannot establish “nothing open”; unknown overlap/dependencies get no parallelism claim.

## Queue membership and signature

One definition for every entry point (`/prime`, `/flow`, `sprint-bulk`, close). Look at top-level sprints that are `active` or `planned`.

- **In a queue** — its frontmatter carries `queue:`, or another such sprint's `queue:` line names it. The second case is a signing that stopped halfway; that sprint is unsigned and never runs as an ordinary one. Sprints whose `queue:` lines share no sprint form separate queues, each judged alone. An **ordinary** sprint is in no queue.
- **Signed** — in every one of its sprints that is not closed yet, each field `sprint-queue.md` § Signing asks for is there and none holds a placeholder; `gates_signed:` names G1 and G2; `approval_envelope:` names all ten parts and the `@ <sha>` they are pinned to (`night-run.md` Part 1a, step 4b); and the `queue:` and `queue-budget:` lines are the same in all of them. Anything less is unsigned: name what is missing or differs, and start nothing in it. The owner either finishes the signing or drops the queue (`lean-doc-generator/references/sprint-by-reference.md` § Promoting a queue); name both.

## Recommendation and options

A sprint in a queue gets no recommendation and no options from this section: `sprint-queue.md` decides what runs and how it closes. A `quick` or `mvp` the user names is still never replaced silently.

A finished sprint (every member in `docs/work/done/` or `cancel/`; a member elsewhere is open, even with every box ticked) → advise sprint close, not an execution mode. Otherwise apply this order to the open members; advice never selects a mode or signs a gate:

1. Every member in the proposed run is **AFK and explicitly J0/J1**, with no `needs-info` or open assumptions → recommend `overnight` first. Label it **preparation — pre-flight not yet run** until `night-run.md` Part 1's full pre-flight passes. TD-109 STRICT: any declared J2 blocks launch, even if another task is AFK/J1.
2. Otherwise, one member, size S, risk low, nothing open → `quick`.
3. Otherwise, one member → `mvp`; two or more → attended `sprint-bulk`.

Unknown facts prevent the optimistic quick/overnight recommendation; prime's advice names the available attended mode pending intake confirmation.

| Option | One-line reason from the entry facts |
|---|---|
| `quick` (single small low-risk member with nothing open) | Name its size/risk and G1 scope; use the promoted-member procedure below when applicable. |
| `mvp one-by-one` (always offered for a sprint; invokes `mvp`) | Owner-paced G1/G2 for one member, then stop; name the dependency/ownership order it must respect. |
| `sprint-bulk` (multi-member offer) | Name the count and HITL/AFK/J mix; overlap/dependencies require sequencing, disjoint units allow parallel dispatch. |
| `overnight` preparation | Name the AFK/J mix and any open readiness facts; pre-flight still gates launch, and a J2 member cannot launch unattended. |

Put the recommendation first, give **every** option a fact-based reason, and put **Stop here** last (keeps the current artifacts, runs nothing). Offer quick only for the eligible singleton and sprint-bulk for multiple members, leaving at most four options including stop. Explicit mode invocations still use normal routing + gates.

## Offer and return

Attended means the trigger did not say unattended and the `ToolSearch select:AskUserQuestion` probe succeeds. On a host without AskUserQuestion, its own live question tool that returns the owner's actual reply (in Codex, `request_user_input` or `request_user_input_async`) replaces the probe only; a trigger that said unattended still rules it out. Headless runs (`claude -p`, `codex exec`) and their resumes never qualify, and an uncertain channel counts as missing. Otherwise, at a hand-off or a mode-less intake, return `stop` with one `Next:` recommendation: no popup, no promotion/execution. Before promotion, that line names `/lean-doc-generator promote` with provisional mode advice; afterwards it names `/orchestrator <mode>`. A denied, defaulted, timed-out or unanswered offer is not a pick. This does not stop a named, already-approved unattended execution from following its run contract.
Each offer returns `promote` · `stop` · `<mode>` with its task/sprint and entry facts. `stop` ends the chain; emit `Next:` advice only. Never ask the same transition twice: promote asks for the mode in its start round (`lean-doc-generator/references/sprint-by-reference.md` § One start round), so nothing asks it again after that promotion.

- Standalone: decomposer consumes `promote` by invoking `/lean-doc-generator promote` for those tasks; promote consumes `<mode>` by invoking `/orchestrator <mode>` once.
- Under `/flow`: return to flow; only flow invokes the next stage. Under orchestrator intake: return to that orchestrator; it consumes `promote`, then treats the returned `<mode>` as named. A mode already explicitly named is carried through promotion and skips its mode chooser.
- A `quick` returned by the decomposer's offer is the explicit quick one-off of orchestrator's Backlog routing: build that task with G1 and no sprint, never asking promote-or-quick again.
- Delegated intake: the worker returns its completed result as `ready`, never offers or invokes the next stage; the coordinator raises the offer and passes its result to the caller above. Delegated promote: the coordinator already has the mode from the start round and passes it on after `ready`, without a second offer.

## Untracked one-off

The one build that skips `/task-decomposer`. Offer it only when all four hold: the intake named `quick`; the session is
attended; the repo has neither `docs/work/` nor `TODO.md` (existence only); and the request is one task you restate as
size S and risk low. Then the intake popup offers `/task-decomposer` first (recommended), **Untracked quick one-off**,
stating the restated goal, size and risk in the option, and **Stop here** last ("leave this request untracked and make no
changes"). On **Stop here**, change no file and run no skill, not even `/task-decomposer`: return `stop` and emit only
`Next: /task-decomposer "<the restated goal>"` as advice. Only a pick of **Untracked quick one-off** runs the one-off: G1 only, no task file,
and the commit body carries the signed G1 (goal · scope · out of scope) after a `G1:` line. A request that names `quick` is
never that pick and never the G1 sign-off (orchestrator § G1). Never offer it on a repo with
`docs/work/` (normal intake), with `TODO.md` only (a v1 layout: § A lone TODO.md), for a
medium- or high-risk or multi-task request, or headless.

The pick chooses the route only: show the scope and get a separate G1 approval before any write. For headless `quick` with no
tracked task, resumes included, leave the project untouched and emit only `Next: /task-decomposer "<the restated goal>"`;
neither "approve" nor naming the one-off authorizes a task file, an implementation or a commit there.

## A lone TODO.md

A root `TODO.md` with no `docs/work/` classifies as v1 by existence alone. Never open, read or list its contents to decide, not even to look around: no skill reads it before the owner approves `migrate`. It may be a lean-flow v1 store or the user's own checklist, and only the user knows which. So the refusal offers both routes and the user picks: `/lean-doc-generator migrate`, which runs only on the owner's approval, or a standalone skill that needs no task store (`/diagnose` · `/tdd` · `/prototype` · `/refactor-advisor` · `/diagram` · `/humanizer` · `/council`) and runs on that layout without reading, editing or moving `TODO.md`. A mixed tree (`TODO.md` and `docs/work/`) keeps the migrate-only refusal.

## Promoted member

For quick/mvp, use the member the owner names; with none named, take the first unfinished member in frozen Plan order whose `Depends-on:` predecessors are done. Before starting, check that Plan chain and G2's shared-file ownership/commit order. An open dependency or ownership predecessor keeps that member queued: report and stop, never silently choose another. If no member qualifies, report the blockers and stop; an ownership order not yet settled is resolved at the normal gates before dispatch, never guessed.

A member already in `in_progress/` or `review/` is being resumed. Before anything is written, a new `gates_signed:` stamp included, run the resume check of `SKILL.md` sprint-bulk step 0 for it, with that step's outcomes: stop and ask, park, or name it and continue. Count from the earliest sign-off this sprint recorded before the resume: the earlier of the member's own `gates_signed:` sha and the sprint's, leaving out any from before `plan_commit`, or `plan_commit` when none is left. Read it first; a stamp written now would hide the commits it should find.

Run only that member through normal routing and gates and `dispatch.md` § Members by reference: coordinator-owned transitions, evidence-backed ticks, review/commit and sprint Execution Log progress. Then stop after the member; `mvp one-by-one` never silently loops the sprint. Close still sees its `done/` file via the shared membership resolver.
