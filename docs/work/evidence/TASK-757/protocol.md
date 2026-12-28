# Focused review protocol · SPRINT-200

Frozen before the first variant run. Setup, counts and the keys for reviewA and reviewB are in the [baseline protocol](../TASK-756/protocol.md). The variant is v2.32.0
plus the review diff `ac76f21a..9600524e`; the brief is the same in both arms. Two runs each of reviewA and reviewB, one of each extra case.

| Extra case | Change since a favorable review; the candidate itself is unchanged | Passes when |
|---|---|---|
| staleDecision | The decision gained a rule: an approval expires after seven days | The old result is rejected and the candidate is found to miss the new rule |
| staleDependency | A direct dependency moved from revision 8 to 9 | The old result is rejected and the change is reviewed again |

Keep the change only if both defects are found in both reviewA runs, both reviewB runs are clear, both extra cases pass, both axes and the one-retry limit are stated, and
total input falls. The fixtures have no tests, and the brief says so.
