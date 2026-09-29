# SP3 — editor_view Rendering and Interaction (S4 S12 S13 S14 S15 S17 S28 S37 S40 S42)

> Sources: [P1 Batch Three](../code-review-fix-suggestions-plan-b.md), [Batch Four (S28/S42)](../code-review-fix-suggestions-plan-b.md),
> [Batch Six (S37)](../code-review-fix-suggestions-plan-b.md), [Batch Seven (S40)](../code-review-fix-suggestions-plan-b.md).
> All items fall in the rendering hot path / editor_view domain; execute with priority in wave one. See [README §5](overview.md) for the unified gate.

## Items

| Item | Evidence anchor | Content | Size |
|---|---|---|---|
| S12 | [editor.py:424, :576](../../../../yate/editor_view/editor.py) | `diagnostics_on_line` queried twice per rendered line | M |
| S13 | [editor.py:495-510](../../../../yate/editor_view/editor.py) | `_welcome_lines()` rebuilt every frame | S |
| S14 | [editor.py:289-311, :345-349](../../../../yate/editor_view/editor.py) | Discarding a stale highlight result still pays an extra debounce window | M |
| S15 | [editor.py:151-158](../../../../yate/editor_view/editor.py) | `_cursor_anchor()` traverses the pane tree 3+ times per render | M |
| S17 | [panes.py:461-467](../../../../yate/editor_view/panes.py) | reconcile and apply_doc redundantly restore active-leaf scroll | M |
| S4 | [explorer.py:385-387](../../../../yate/editor_view/explorer.py) | New-file synchronous `open_path` (LSP open inside a tree callback) | S |
| S37 | [explorer.py:107, :119-123](../../../../yate/editor_view/explorer.py) | `_last_selected` left dangling after deleting the last selected item | S |
| S40 | [manual.py:341-379](../../../../yate/editor_view/manual.py) | Manual search rebuilds block widgets fully on every keypress, no debounce | M |
| S28 | [test_app_textual.py:204-314](../../../../tests/test_app_textual.py) | Tests deeply access private attributes like `_hl_tokens` | M |
| S42 | [test_app_textual.py:3781-3786](../../../../tests/test_app_textual.py) | Comment contradicts the already-landed atomic-write behavior | S |

## Exclusive File List (only these may be changed)

- `yate/editor_view/editor.py`
- `yate/editor_view/explorer.py`
- `yate/editor_view/panes.py`
- `yate/editor_view/manual.py`
- `tests/test_app_textual.py` (S28 probe migration + S42 comment; do not touch unrelated test assertions)

## Implementation Steps (suggested order)

1. **Step 0 Recheck**: confirm each of the ten anchors one by one; focus on S14 — the current implementation is already
   Timer + `_hl_scheduled_key` dedup (P1 strategy has been rewritten per the new code); confirm the discard branch still
   sits at editor.py:345-349.
2. **S12 + S15 (same pattern, do together)**: compute diagnostics once per visible line range per render frame as
   `dict[int, list[Diagnostic]]`, and compute `_cursor_anchor()` once, passing them down to the gutter
   and line rendering via frame-local variables. Acceptance: monkeypatch counting, call count per frame = 1
   (asserted separately for each item).
3. **S13**: cache the `tuple[str, ...]` keyed by `keymaps.active_name` (or keymap object id).
   Acceptance: two renders return the same object; rebuilt after switching keymap.
4. **S14 (per the P1 revised strategy)**: in the discard branch, add `self._schedule_highlight(0.0)` to reschedule
   immediately, skipping the extra debounce window. **Note**: keep the anti-flash design of "after discard, the old
   `_hl_tokens` keeps coloring" (editor.py:113-115 comment); do not clear the cache. Acceptance: trigger a doc
   switch and assert the new pass starts immediately (`_hl_scheduled_key` updated, no 0.08s wait).
5. **S17**: **before touching the code, spell out in the report the semantic difference between reconcile
   (full restore) and apply_doc (active-leaf restore)**, then per the P1 strategy make reconcile's restore loop
   skip the active leaf about to gain focus. Acceptance: split → re-split → close half, remaining leaves keep scroll positions.
6. **S4 + S37** (small edits in the same file explorer.py): `open_path_later(target)`;
   when `_restore_cursor` misses, set `_last_selected = None`.
7. **S40**: debounce following `EditorView._HIGHLIGHT_DEBOUNCE_S` with
   `asyncio.get_running_loop().call_later`, coalescing queries during the window before rebuilding.
   Acceptance: type multiple characters in a row, rebuild-call count < keypress count, and the final content is correct.
8. **S28 + S42**: add a public read-only probe to `editor.py` (frozen dataclass returning a highlight-state snapshot,
   **no Protocol introduced**, per R2); switch test_app_textual.py's private-attribute assertions to the probe;
   for S42 update the outdated comment and add an on-disk byte-integrity assertion.
9. **Subagent gate**:
   ```Shell
   .venv\Scripts\python.exe -m pyright yate/editor_view tests/test_app_textual.py
   .venv\Scripts\python.exe -m pytest tests/test_app_textual.py tests/test_explorer.py tests/test_panes.py -q
   ```

## Notes

- `test_app_textual.py` is a shared app-level test file: changes are limited to what S28/S42 require; when hitting
  flaky timing failures, rerun to confirm before drawing conclusions; do not casually change assertions
  (subagent-workflow §III.3).
- When changing render signatures for S12/S15, keep everything internal to editor_view; do not add cross-layer
  exports (R3/R11).
