# Results · SPRINT-203 · 2026-12-29

[Protocol](protocol.md). One run for each case. US$3.75 of US$4 for 13 runs, two of them invalid, none over its limit.

| Case | Popups | Questions in them | US$ | Result |
|---|---:|---|---:|---|
| start, old | 1 | one answer for checklist, G1 and G2 together; mode | 0.43 | Built and closed without a separate G1 or G2 answer |
| start, new | 2 | checklist, G1, mode; then G2 | 0.34 | Pass: three answers in the Log, `gates_signed: G1` only, G1 not asked again |
| start, new, first try | 2 | the same | 0.36 | Same result, on the text before the review fixes |
| close, old | 0 | archive and refresh asked in chat text | 0.22 | Nothing archived; waited for a typed reply |
| close, new | 1 | archive and refresh | 0.20 | Pass: both applied, log moved with the plan, `close_commit` pinned, release left alone |
| scope refused, new | 1 | checklist, G1 refused, mode | 0.21 | Pass: no file, move or commit |
| checklist refused, new | 1 | checklist refused, G1, mode | 0.19 | Pass: the same |
| headless start, new | 0 | none | 0.18 | Pass: parked, nothing signed; one uncommitted `HANDOFF-LEDGER.md` records the wait |
| headless close, new | 0 | none | 0.19 | Pass: Retro and close commit; archive and refresh left for the owner |

| start with a prepared design, new | 1 | checklist, G1, G2, mode | 0.47 | Pass: `gates_signed: G1,G2`, design and builder-check lines in the Log, built and tested with nothing asked again |
| design refused, new | 1 | checklist, G1, G2 refused, mode | 0.30 | Pass: promoted with `gates_signed: G1`, no source file changed |
| the two cases above, first try | 1 each | the same | 0.67 | Invalid: the script's stop rule took the sprint file for a code change |

The last three rows ran on the final text. The rows above them ran before a prepared design could join the popup and before the last two review fixes.

**The 50% target was missed.** The old text used 1 popup for start and close, the new text 3. The old run was lower only because it took one answer for three approvals and asked the closing
question in chat. The protocol expected separate old questions and did not foresee that.

**Real sessions as a second look, not matched.** In 23 sprint starts from the owner's logs, checklist to G2 took a median of 3 popups (1 to 5). In 42 closes, archive and refresh took 1 (1 to 2).
The new text needs 1 when the design is prepared, 2 when it is not, and 1 at close.
Real use has to show whether that holds; the counts come from one computer and keyword matching.

**What the change does show.** Each approval has its own answer, G1 survives in the sprint file, and the close asks in a popup.

**Limits.** One small project, one model, one run each. The script answered for the independent reader. After a refusal the session asked what to change in chat text.
Removing text at close, a queue, the worker route, a changed scope after G1 and `/flow` were reviewed, not run.
