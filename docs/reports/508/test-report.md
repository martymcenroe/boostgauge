# Test report: issue 508

Data-only change; no suite run.

Checks:

- `python3 -m json.tool .claude/project.json`: exit 0.
- `git grep -n wsl.localhost -- .claude/project.json`: prints only the `PROJECT_ROOT_WINDOWS` line (line 4).
- `git grep -n -e '"PROJECT_ROOT_WINDOWS": *"/' -- .claude/project.json`: prints nothing.
- `git diff --stat`: only `.claude/project.json`, 1 insertion, 1 deletion.
- `git grep -l "project.json" -- '*.py' '*.js' '*.mjs' '*.ts' '*.sh'`: no hit, so no code reads this file and no full suite is needed.
