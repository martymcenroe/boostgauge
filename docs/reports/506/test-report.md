# Test report (#506)

The change touches `.claude/project.json`, which is read by tooling, so the full suite was run.

- Interpreter: the existing boostgauge poetry environment, by absolute path, `python -m pytest -q -p no:cacheprovider`.
- Worktree (with the rewrite): 7 failed, 134 passed, 3 skipped.
- Unmodified default-branch checkout: 7 failed, 134 passed, 3 skipped.
- The 7 failing test IDs are identical on both, so they are pre-existing and not caused by this change:
  - tests/unit/test_collector.py::test_all_four_metrics_from_one_sweep
  - tests/unit/test_collector.py::test_unleashed_predicate_is_basename_glob
  - tests/visual/test_stingray_baseline.py::test_face_256_matches_baseline
  - tests/visual/test_stingray_baseline.py::test_face_needle75_256_matches_baseline
  - tests/visual/test_stingray_baseline.py::test_needle75_1024_matches_approved_render
  - tests/visual/test_stingray_dynamic.py::test_no_telltales_is_the_approved_render_byte_for_byte
  - tests/visual/test_stingray_dynamic.py::test_dynamic_256_matches_baseline
- Last dry run of the rewrite: 0 lines to change.
- The agy rules check reports `boostgauge-506: ok`.
