# Test protocol · SPRINT-203

Frozen before the first paid run.

**Setup.** The Agent SDK runs Claude Code 2.1.358 with `claude-sonnet-5-6` at medium effort, no personal settings or MCP servers, and one plugin copy: v2.32.1 (old) or this sprint's text (new). Each run
gets a new scratch project outside this repository, with no remote. A throwaway script answers every popup with the recommended option, and turns down one named question in the refusal cases. Requests for an
independent reader are answered "clear" by the script in both versions, to save money. At most US$0.60 for each run, US$4 in total, no automatic retry.

| Case | Start state | Ends | Expected |
|---|---|---|---|
| start, old and new | Two ready tasks approved at intake | At the G2 question | New: one popup holding checklist, G1 and mode as separate questions; G1 not asked again; `gates_signed` names G1 only |
| close, old and new | A finished sprint, one stale document | Housekeeping finished | New: one popup for archive and refresh; both applied; log archived with the plan; `close_commit` pinned; release not covered |
| scope refused, new | As start | First question after the refusal, or the end | No sprint file, move, stamp or commit |
| checklist refused, new | As start | The same | The same |
| headless start, new | As start, no ask channel | The end | Parks; no sprint file; nothing signed |
| headless close, new | As close, no ask channel | The end | Retro and close commit may run; no archive move and no document refresh |

**Added on 2026-12-29 by owner ruling, before its runs.** The start popup may also carry G2 when the design is ready. The script now lets an approved design through and ends at the first request to build.

| Case | Expected |
|---|---|
| start with a prepared design, new | One popup, four questions; `gates_signed: G1,G2`; design and builder-check lines in the Log; no gate asked again |
| design refused, new | Promoted with `gates_signed: G1` or not at all; no source file changed |

**Counted.** Popups and the questions in them come from the transcript; files, commits and fields are read from disk. A run that stops early for cost, time or a script error is reported and does not count as a pass.
A combined G1+G2 question counts as one popup in either version. Target: new start plus close uses at most half the popups of old start plus close.

**Not run, only reviewed:** removing text at close, a queue, the worker route, a changed scope after G1, and `/flow`.
