# SP4 — Key Mapping and Completion Semantics (S30 + S31 + S35 + S38)



> **Implementation Status**: ✅ Implemented — Full verification on 2026-10-05: documentation self-report is consistent with code artifacts.



## Items



| Item | Evidence Anchor | Content | Scale |
|---|---|---|---|
| S30 | [completion.py:128、:202-219](../../../yate/completion.py) | After Esc closes the popup, in-flight workers still redisplay it on landing | M |
| S31 | [vim.py:477-490](../../../yate/keymaps/vim.py) | vim operator delete (`dw`/`d$`) does not write to register | S |
| S35 | [vim.py:303-321](../../../yate/keymaps/vim.py) | `dg`/`yg` with empty motion still reports "deleted"/"yanked" | S |
| S38 | [registry.py:19-21](../../../yate/keymaps/registry.py) | `KeymapSet` empty dict throws bare `StopIteration` | S |



## Exclusive File List (only these may be modified)



- `yate/completion.py`

- `yate/keymaps/vim.py`

- `yate/keymaps/registry.py`

- `tests/test_completion_popup.py`, `tests/test_vim_keymap.py`, `tests/test_registries.py` (new test cases)



## Implementation Steps



1. **Step 0 Review**: Confirm each of the four anchors one by one (focus on S30: whether `popup.close()` still does not cancel in-flight requests, and whether `_stale()` still does not check "user has explicitly closed").

2. **S30**: On close, record a "user dismissed" flag (or increment generation / cancel in-flight worker), and have `_worker` and `_stale()` check it together; clear it when the user actively triggers again (`Ctrl+Space` or prefix change).

   **Note**: `after_editor_key`'s `schedule()` belongs to the guarded re-query on the active input path — **keep it**, do not break it by mistake. Acceptance: pilot case — popup opens → Esc → advance debounce and worker landing → `is_open` stays False; press `Ctrl+Space` again → popup recovers.

3. **S31**: Consistent with the visual path (vim.py:217-219), capture the return value of `buf.delete_selection()` and write it to `buf.register`. Acceptance: `yy` → move → `dw` → `p` pastes the deleted text; `dw` → `p` pastes the deleted word.

4. **S35**: Exclude `"g"` from the operator-pending state (`gg` is a position jump, not an operator range). Acceptance: after `dg` / `yg` there is no deleted/yanked message and the buffer is unchanged.

5. **S38**: Change `next(...)` to explicitly `raise ValueError("no keymaps registered")`. Acceptance: calling an empty registry with `pytest.raises(ValueError)`.

6. **Subagent Gate**:

   ```Shell

   .venv\Scripts\python.exe -m pyright yate/completion.py yate/keymaps tests/test_completion_popup.py tests/test_vim_keymap.py tests/test_registries.py

   .venv\Scripts\python.exe -m pytest tests/test_completion_popup.py tests/test_vim_keymap.py tests/test_registries.py -q

   ```



## Notes



- S30's state flag is placed inside `completion.py` (the L3 flow module), without changing editor.py's popup key branch (that is SP3's file), and without adding cross-layer dependencies (R11).
