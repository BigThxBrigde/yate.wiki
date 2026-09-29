# SP4 — Keymaps and Completion Semantics (S30 + S31 + S35 + S38)

> Source: [P1 batch six](../code-review-fix-suggestions-plan-b.md). For the unified gate, see [README §5](overview.md).

## Items

| Item | Evidence anchor | Content | Size |
|---|---|---|---|
| S30 | [completion.py:128, :202-219](../../../../yate/completion.py) | After the popup is closed with Esc, an in-flight worker landing still re-displays it | M |
| S31 | [vim.py:477-490](../../../../yate/keymaps/vim.py) | vim operator deletes (`dw`/`d$`) do not write the register | S |
| S35 | [vim.py:303-321](../../../../yate/keymaps/vim.py) | `dg`/`yg` with empty motion still report "deleted"/"yanked" | S |
| S38 | [registry.py:19-21](../../../../yate/keymaps/registry.py) | `KeymapSet` empty dict raises a bare `StopIteration` | S |

## Exclusive file list (only these may be changed)

- `yate/completion.py`
- `yate/keymaps/vim.py`
- `yate/keymaps/registry.py`
- `tests/test_completion_popup.py`, `tests/test_vim_keymap.py`, `tests/test_registries.py` (new test cases)

## Implementation steps

1. **Step 0 review**: confirm the four anchors one by one (focus on S30: whether `popup.close()` still does not cancel in-flight requests,
   and whether `_stale()` still does not check for "user has explicitly closed").
2. **S30**: on close, record a "user has dismissed" flag (or increment generation / cancel in-flight workers),
   checked by both `_worker` and `_stale()`; clear it when the user actively triggers again (`Ctrl+Space` or a prefix change).
   **Note**: `after_editor_key`'s `schedule()` is a guarded re-query on the active input path;
   **keep it** and do not break it. Acceptance: a pilot case — popup opens → Esc → advance the debounce and the worker lands →
   `is_open` stays False; press `Ctrl+Space` again → popup reopens.
3. **S31**: consistent with the visual path (vim.py:217-219), capture the return value of `buf.delete_selection()`
   and write it to `buf.register`. Acceptance: `yy` → move → `dw` → `p` pastes the deleted text; `dw` → `p` pastes the deleted word.
4. **S35**: exclude `"g"` from the operator-pending state (`gg` is a position jump, not an operator range).
   Acceptance: after `dg` / `yg`, no deleted/yanked message and the buffer is unchanged.
5. **S38**: change `next(...)` to explicitly `raise ValueError("no keymaps registered")`.
   Acceptance: calling with an empty registry raises `pytest.raises(ValueError)`.
6. **Subagent gate**:
   ```Shell
   .venv\Scripts\python.exe -m pyright yate/completion.py yate/keymaps tests/test_completion_popup.py tests/test_vim_keymap.py tests/test_registries.py
   .venv\Scripts\python.exe -m pytest tests/test_completion_popup.py tests/test_vim_keymap.py tests/test_registries.py -q
   ```

## Notes

- S30's state flag goes inside `completion.py` (the L3 flow module); do not change editor.py's popup key branches
  (those are SP3's files), and do not add cross-layer dependencies (R11).
