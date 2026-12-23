# TASK-750 migration checks

On 2026-12-23 I checked the T3 instructions from 38e9a4e0 in the candidate.

- In skills/lean-doc-generator/references/init.md lines 90–94, a single answer gets a (default, not asked) citation. Two or more choices still require a popup. Only the owner supplies checks, via a free-text follow-up (line 124).
- In migration-map.md lines 108–112, migration carries the same citation and parks headless runs before writing. Lines 123–127 show git status --short, git add <paths>, git commit and a second status check before continuing. Without Git the backup goes outside the repository.

The SPRINT-197 log for December 20 records a clear scoped review and the owner's G2 waiver for checkbox 3 (L-344). These are source checks. The live popup remains unobserved.
