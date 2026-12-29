# TASK-766 results

2026-12-29 · No paid run, US$0 of US$5 · Figures come from the six lean-flow runs saved in SPRINT-204 and from token counts in local session logs.

**The approved change was stopped before testing. Its targets looked out of reach on the saved runs, and the text in the repository did not change. Recommendation: revert, which here means do not adopt it.**

## Why it was stopped

The plan was to keep every rule, hold what each task needs in the orchestrator's startup text, and move sprint-only text into the file a sprint run reads. A full draft was built outside the repository.

- **The startup text barely shrank:** about 5,650 to 5,540 tokens. It is long because of its rules, and every rule stayed.
- **Sprint runs would read more, not less:** about 4,500 tokens of `sprint-bulk-run.md` in one read, plus the full review rules. The saved runs had searched out only parts of them.
- **Even a favourable case is small.** The table projects a session that never looks up a rule again and starts with 1,000 tokens less. The draft did neither, so its own saving is judged to be close to zero; that was not measured. This is a projection for this one
  idea, not a limit on every way to make small tasks cheaper: `/prime`, the skill list, the number of steps and the reviewer are not in it.

| Projection, three saved runs, median (range) | Fix | Feature, both calls |
|---|---:|---:|
| Tokens, input plus output, against the totals Claude Code reported | 20% (6 to 29) | 15% (15 to 26) |
| Weighted tokens, close to cost, against totals rebuilt from the transcripts | 16% (10 to 24) | 15% (13 to 23) |

The owner had approved the test on an estimate of 20 to 27% for the fix and 10 to 15% for the feature. That estimate was made before the draft existed and was too high for it.

| Target | Result |
|---|---|
| 30% fewer tokens | Missed: not delivered; the projection stays below it in the median |
| 25% less time | Inconclusive, not run |
| Four recovery facts in under 60 seconds | Inconclusive for a new text; v2.33.0 already does it in 13 to 18 s |
| No check lost | Nothing changed, so nothing was lost |

What remains costly on a small task is spread out: the reviewer, `/prime`, the plugin's list of skills, the startup text and more steps. A large cut would need fewer rules or a lighter review, and the owner ruled both out for this task.

## Where the cost sits in real use

A free count over one computer, 2026-11-28 to 2026-12-29: 60 sessions of 100 or more calls in 7 repositories, 26,156 main-session calls, 1.23 billion weighted tokens. Only token counts, times and folders were read from the logs. Finished sprints were found through
the commits that closed or archived them.

- **90% of the weighted tokens sit in calls with more than 200,000 tokens of context** (87% when a reviewer added the shorter sessions). This says nothing about how large the tasks in those sessions were. Reading old context again is 82% of everything.
- **26 sprints were closed inside a session that then went on,** at about 337,000 and 473,000 tokens of context on average in the two projects that did this most.

| Simulated: a fresh session after each closed sprint | Starts again at 60k | 100k | 150k |
|---|---:|---:|---:|
| Project with the largest projected saving, 6 closes | 17.5% | 15.5% | 13.0% |
| lean-flow, 17 closes | 12.1% | 9.0% | 5.0% |
| All seven repositories | 4.6% | 3.8% | 2.9% |

Real sessions here stood at about 103,000 tokens by their tenth call, so the 100k and 150k columns are the realistic ones. The total is small because the largest repository, 71% of all cost, shows only one sprint close inside a session and rarely uses sprint commits. A fresh start after
breaks longer than an hour that ended above 150,000 tokens of context (41 breaks) projects to 7 to 9% in total, but a break can fall in the middle of a job.

**Limits.** Child agents are not counted. The simulation assumes the later work would have taken the same steps and that nothing had to be read again beyond the starting size, so it is an upper estimate. A project that closes sprints under another commit subject is missed. A reviewer found that the first count also matched
commits that only pruned old task files; the count was repeated with a stricter match, and these are its figures.
