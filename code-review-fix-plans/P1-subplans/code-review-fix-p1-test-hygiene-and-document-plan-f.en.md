# SP6 — Test Hygiene and Documentation Kernel (S20 + S21 + S29 + S41)

> Source: [P1 batch 4 (S20/S21/S29)](../code-review-fix-suggestions-plan-b.md),
> [batch 7 (S41)](../code-review-fix-suggestions-plan-b.md). For the unified gate, see [README §5](overview.md).

## Items

| Item | Evidence Anchor | Content | Size |
|---|---|---|---|
| S20 | [test_lsp.py:847](../../../../tests/test_lsp.py) | 30-second sleep subprocess slows down the cleanup-path test | S |
| S21 | [test_theme_palettes.py:271](../../../../tests/test_theme_palettes.py) | Hardcoded version `"0.2.4"` is coupled to releases | S |
| S29 | [test_editor_core.py:394-406](../../../../tests/test_editor_core.py) | `_FakeApp` does not implement all hooks; any new action raises AttributeError | M |
| S41 | [document.py:86-88](../../../../yate/editor_core/document.py) | Each `modified` query in the dirty state performs O(N) tuple allocation | M |

## Exclusive File List (only these may be changed)

- `tests/test_lsp.py` (only at the S20 target)
- `tests/test_theme_palettes.py`
- `tests/test_editor_core.py`
- `yate/editor_core/document.py`

## Implementation Steps

1. **Step 0 Re-check**: confirm all four anchors one by one (focus on S41: whether the status quo still goes through the fallback path's line-tuple comparison).
2. **S20**: change `time.sleep(30)` to a self-terminating script `time.sleep(2)`, and tighten the test assertion upper bound.
   Acceptance: the case's runtime drops significantly while still covering the cleanup-failure path.
3. **S21**: switch to a semver-parsing assertion `re.fullmatch(r"\d+\.\d+\.\d+", ...)` plus a non-empty check;
   keep `test_pyproject_keeps_the_single_dynamic_version_source`.
4. **S29**: add `__getattr__` to `_FakeApp` returning a no-op that records calls, with a docstring noting
   "new actions default to no-op". Acceptance: adding a new action no longer raises AttributeError, and tests can assert it was called.
5. **S41**: cache the last verdict keyed by the `content_edits` count (if the count is unchanged, return the cached boolean directly; only recompute
   and refresh the cache when it changes). Acceptance: all existing modified / undo / redo cases stay green; add cross-undo verdict-correctness assertions.
6. **Sub-agent gate**:
   ```Shell
   .venv\Scripts\python.exe -m pyright tests/test_lsp.py tests/test_theme_palettes.py tests/test_editor_core.py yate/editor_core/document.py
   .venv\Scripts\python.exe -m pytest tests/test_editor_core.py tests/test_theme_palettes.py tests/test_lsp.py -q
   ```

## Notes

- S20 touches only the target case; the remaining 900+ lines of `test_lsp.py` must not be changed (that file hosts the P0 guards).
- S41 is the only product-source change (`document.py`, an L0 leaf), explicitly authorized by the task brief.
