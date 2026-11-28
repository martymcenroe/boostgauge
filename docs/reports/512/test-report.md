# Test report: issue 512

The two tests of the issue already exist in `tests/unit/test_collector.py`; no new test was written.

Before the change, run on Ubuntu from the worktree's folder (last lines):

```
FAILED tests/unit/test_collector.py::test_all_four_metrics_from_one_sweep
FAILED tests/unit/test_collector.py::test_unleashed_predicate_is_basename_glob
2 failed in 0.06s
```

After the change: `tests/unit/test_collector.py`: `8 passed in 0.05s`. The result moved with the edit, so the package is imported from the worktree.

Full suite: see the PR body for the count and the known failures of #403.
