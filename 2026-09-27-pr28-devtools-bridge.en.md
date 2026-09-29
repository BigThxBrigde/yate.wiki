# yate Code Review — Logging/devtools bridge review (PR #28 Gitee AI review) — 2026-09-27

## Logging/devtools bridge review (fix/logging-tracing-wt) — 2026-09-27

> **Scope**: PR #28 `refactor(logging): mount the devtools bridge on the app lifecycle`
> (`fix/logging-tracing-wt` → `master`), associated with the same-day review round
> registered above in this file. This entry registers the
> **Gitee AI teammate review** ([original comment](https://gitee.com/jermaine/yate/pulls/28#note_51377137_conversation_190973698),
> reviewed 2026-09-27 10:30): verdict ⚠️ **no blockers, 3 improvement suggestions, merge after optimization**; risk level
> **low**. Four-dimension verdict: functionality & logic ⚠️ needs optimization; security ✅ pass; performance ⚠️ needs optimization;
> maintainability ⚠️ needs optimization. The AI verification confirmed that the core bridge lifecycle management (removal by identity, remount leak prevention),
> tracing gate semantics, and the `driver_windows.py` violation cleanup are all correct, with no functional regression risk.
> Disposition: all 3 suggestions adopted and fixed (commit `c13f407`), verified item by item below.

- [x] **Documentation test-case count does not match reality (functionality & logic)** —
  [architecture-boundaries.md §六](../rules/architecture-boundaries.md) claims 16 test cases,
  while `tests/test_architecture.py` actually has 18 `test_` functions (14 originally on master + 4 new in this PR) — a stale
  count would mislead maintainers about the guard's coverage.
  *✅ Fixed (2026-09-27, `c13f407`) — the §六 count changed to 18 (double-verified by running `pytest tests/test_architecture.py`
  → 18 passed and grep `^def test_` = 18).*

- [x] **The UI-free guard's explicit targets lack an existence check (maintainability)** —
  in [test_architecture.py](../../tests/test_architecture.py),
  `test_ui_free_layers_do_not_import_textual_app`, the explicitly assembled targets (including `logs.py`) would, if a file is
  renamed/deleted in the future, make `_module_imports` raise a bare `FileNotFoundError`, with the error not pointing at the real
  cause "the guard list is stale".
  *✅ Fixed (2026-09-27, `c13f407`) — added
  `assert path.exists(), f"stale UI-free guard target: {path}"` before parsing; the failure message points directly at the stale target.*

- [x] **The guard repeats `ast.parse` on the same batch of files (performance)** —
  in [test_architecture.py](../../tests/test_architecture.py),
  `_module_imports` and `_devtools_log_accesses` each parse independently; the whole-repo scan and the L0 scan repeatedly parse
  overlapping files, so the overhead grows linearly as the repository grows.
  *✅ Fixed (2026-09-27, `c13f407`) — extracted `_parsed_tree(path)`, a module-level dict cache of parse trees keyed by
  `(path, mtime)` (this was the AI's original suggestion; an interim mistake of using `ast.parse(cache=True)` —
  a parameter that does not exist — was caught by the guard at runtime and corrected).*

> **Registration note**: no false positives (AI claims contradicting facts) were found when registering this section; all 3
> suggestions are low-cost improvements. Root cause of the test-count error: `036bd2a` added a guard without syncing the number
> 16 in §六 (that number had been carried over since the PR #25 registration); process-wise this is now noted — whenever the
> number of guards changes, the rule document's count must be synced.
