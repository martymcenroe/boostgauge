# Implementation report: issue 512

R1: `is_unleashed_cmdline` in `src/boostgauge/collectors/windows.py` takes the basename of each argument with `ntpath.basename` instead of `os.path.basename`, so a Windows path splits on backslashes on every host. The `import os` line, which nothing else used, became `import ntpath`. The change is 2 lines of code and a comment.

No linter was run: ruff is not installed in the environment used (the old-path poetry environment).
