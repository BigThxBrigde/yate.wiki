# SP6 — Test Hygiene and Documentation Kernel (S20 + S21 + S29 + S41)

> **Implementation Status**: ✅ Implemented — Full verification on 2026-10-05: the documentation's self-description is consistent with the code artifacts.

> ](../code-review-fix-plans/code-review-fix-suggestions-plan-b.md). Unified gates see [README §五](overview.md).

## Items

| Item | Evidence Anchor | Content | Scale |
|---|---|---|---|
| S20 | [test_lsp.py:847](../../../tests/test_lsp.py) | 30-second sleep subprocess slows down the cleanup-path test | S |
| S21 | [test_theme_palettes.py:271](../../../tests/test_theme_palettes.py) | Hardcoded version `"0.2.4"` coupled to the release | S |
| S29 | [test_editor_core.py:394-406](../../../tests/test_editor_core.py) | `_FakeApp` does not implement all hooks; any new action raises AttributeError | M |
| S41 | [document.py:86-88](../../../yate/editor_core/document.py) | Under the dirty state, every `modified` query incurs an O(N) tuple allocation | M |

## Exclusive File List (only these may be changed)

- `tests/test_lsp.py` (only at the S20 target)
- `tests/test_theme_palettes.py`
- `tests/test_editor_core.py`
- `yate/editor_core/document.py`

## Implementation Steps

1. **Step 0 Review**: Confirm each of the four anchors one by one (focus on S41: whether the current behavior still goes through the fallback path of row-tuple comparison).

2. **S20**: Change `time.sleep(30)` to `time.sleep(2)` from the termination script, and tighten the test assertion upper bound.

   Acceptance: the case takes significantly less time while still covering the cleanup-failure path.

3. **S21**: Change the semver parsing assertion to `re.fullmatch(r"\d+\.\d+\.\d+", ...)` + non-empty validation;

   keep `test_pyproject_keeps_the_single_dynamic_version_source`.

4. **S29**: Add `__getattr__` to `_FakeApp` that returns a no-op recording the call, with a docstring noting

   "new actions are no-op by default". Acceptance: newly added actions no longer raise AttributeError, and tests can assert they were called.

5. **S41**: Cache the last decision based on the `content_edits` count (return the cached boolean directly when the count is unchanged; recompute and refresh the cache only when it changes).

   Acceptance: existing modified / undo / redo cases all pass green; add a new assertion for cross-undo decision correctness.

6. **Subagent Gates**:

   ```Shell

   .venv\Scripts\python.exe -m pyright tests/test_lsp.py tests/test_theme_palettes.py tests/test_editor_core.py yate/editor_core/document.py

   .venv\Scripts\python.exe -m pytest tests/test_editor_core.py tests/test_theme_palettes.py tests/test_lsp.py -q

   ```

## Notes

- For S20, only touch the target case; the remaining 900+ lines of `test_lsp.py` are unchanged (that file is where the P0 guard lives).

- S41 is the only product-source change (`document.py`, an L0 leaf), explicitly authorized by the task charter.
