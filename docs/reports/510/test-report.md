# Test report: issue 510

Data-only change: the only changed file besides these reports is `docs/runbooks/10001-speedrun-execution-runbook.md` (Markdown). No test suite was run.

R1 check, the dry run after the apply:

`DRY RUN: 0 lines in 0 files would change; 87 lines kept; 0 CLAUDE.md lines; 2 share lines left as written`

The dry run before it read `DRY RUN: 7 lines in 1 files would change; 87 lines kept; 0 CLAUDE.md lines; 2 share lines left as written`.

R2: no `.agents` file in the diff (0 CLAUDE.md lines changed), so no regeneration.
