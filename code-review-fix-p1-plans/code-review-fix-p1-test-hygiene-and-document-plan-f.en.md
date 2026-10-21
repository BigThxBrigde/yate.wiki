# SP6 — Test Hygiene and Documentation Core (S20 + S21 + S29 + S41)

> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: documentation self-statement is consistent with code artifacts.

> ](../code-review-fix-plans/code-review-fix-suggestions-plan-b.md). See [README §5](overview.md) for the unified gate.

## Items

| Item | Evidence Anchor | Content | Size |

|---|---|---|---|

| S20 | [test_lsp.py:847](../../../tests/test_lsp.py) | 30-second sleep subprocess slows down cleanup-path test | S |

| S21 | [test_theme_palettes.py:271](../../../tests/test_theme_palettes.py) | Hardcoded version `"0.2.4"` coupled to release | S |

| S29 | [test_editor_core.py:394-406](../../../tests/test_editor_core.py) | `_FakeApp` does not implement all hooks; any new action raises AttributeError | M |

| S41 | [document.py:86-88](../../../yate/editor_core/document.py) | Under dirty state, every `modified` query allocates an O(N) tuple | M |

## Exclusive File List (only these may be modified)

- `tests/test_lsp.py` (only at the S20 target location)

- `tests/test_theme_palettes.py`

- `tests/test_editor_core.py`

- `yate/editor_core/document.py`

## Implementation Steps

1. **Step 0 Review**: Confirm each of the four anchors one by one (focus on S41: whether the current state still goes through the fallback path's row-tuple comparison).

2. **S20**: Change `time.sleep(30)` in the termination script to `time.sleep(2)`, and tighten the test assertion upper bound.

   Acceptance: that test case takes significantly less time and still covers the cleanup-failure path.

3. **S21**: Change the semver parsing assertion to `re.fullmatch(r"\d+\.\d+\.\d+", ...)` + non-empty validation;

   keep `test_pyproject_keeps_the_single_dynamic_version_source`.

4. **S29**: Add `__getattr__` to `_FakeApp` that returns a no-op recording the call, and note in the docstring

   "new actions default to no-op". Acceptance: adding a new action no longer raises AttributeError, and the test can assert it was called.

5. **S41**: Cache the last determination based on the `content_edits` count (if the count is unchanged, return the cached boolean directly; only recompute and refresh the cache when it changes). Acceptance: existing modified / undo / redo cases all pass; add a new assertion for cross-undo determination correctness.

6. **Subagent Gate**:

   ```Shell

   .venv\Scripts\python.exe -m pyright tests/test_lsp.py tests/test_theme_palettes.py tests/test_editor_core.py yate/editor_core/document.py

   .venv\Scripts\python.exe -m pytest tests/test_editor_core.py tests/test_theme_palettes.py tests/test_lsp.py -q




```



## Notes

- S20 only touches the target case; the remaining 900+ lines of `test_lsp.py` are not modified (that file is where the P0 guard lives).

- S41 is the only product-source change (`document.py`, L0 leaf), explicitly authorized by the task brief.
