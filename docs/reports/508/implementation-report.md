# Implementation report: issue 508

Set `.claude/project.json` to the Ubuntu root, with `PROJECT_ROOT_WINDOWS` on the WSL share.

Rule: `PROJECT_ROOT_WINDOWS` holds the WSL share spelling; every other key holds the plain Ubuntu path.

Line changed (`.claude/project.json:4`):

- Old: `"PROJECT_ROOT_WINDOWS": "/home/mcwiz/Projects/boostgauge",`
- New: `"PROJECT_ROOT_WINDOWS": "\\\\wsl.localhost\\Ubuntu\\home\\mcwiz\\Projects\\boostgauge",`

No other file changed apart from these reports.
