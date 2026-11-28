# Implementation report: rewrite old roots (#506)

Moved repositories now live under `/home/mcwiz/Projects/`. Files that still named the old Windows roots were rewritten by the rewrite tool (`--apply --claude-md`).

## What changed

- 4 files, 16 lines changed (16 insertions, 16 deletions), 0 lines held for a person.
- `CLAUDE.md`: 2 lines (project root, Windows and Unix).
- `.claude/project.json`: 4 lines. The tool wrote Windows-share spellings; they are set to the plain Ubuntu path `/home/mcwiz/Projects/...` (PROJECT_ROOT, PROJECT_ROOT_WINDOWS, TOOLS_DIR, inherit_from). The JSON still parses.
- `docs/runbooks/10001-speedrun-execution-runbook.md`: 7 `cd`/`--repo` lines now use the Windows share spelling `//wsl.localhost/Ubuntu/home/...`.
- `.agents/rules/repo-claude-md.md`: regenerated; only the source hash in the header comment changed.
- `.claude/settings.json`: no changes.

## What was restored

Nothing.
