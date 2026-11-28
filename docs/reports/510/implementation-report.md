# Implementation report: issue 510

Re-spell new-root lines by their reader (Ubuntu root where Ubuntu reads them).

## What changed

- 7 lines in 1 file, `docs/runbooks/10001-speedrun-execution-runbook.md` (lines 44, 53, 64, 103, 105, 113, 133): the share spelling `//wsl.localhost/Ubuntu/home/mcwiz/Projects/<name>` became `/home/mcwiz/Projects/<name>`. Each sits in a bash fence in a file that names no Windows shell, so Ubuntu reads it.
- 0 CLAUDE.md lines changed.
- 2 share lines left as written: `CLAUDE.md:8` and `.claude/project.json:4`, both Windows-labelled.
- 87 lines kept (records and regenerated files).

## Restored

None. No `config/old-root-stays.json` entry was needed.

## Command

`old_root_rewrite.py --checkout <worktree> --claude-md --respell --apply`; result `OK: 7 lines in 1 files rewritten; 0 CLAUDE.md lines; 2 share lines left as written`.

## Tests

Data-only: the one changed file is a Markdown runbook. No suite run.
