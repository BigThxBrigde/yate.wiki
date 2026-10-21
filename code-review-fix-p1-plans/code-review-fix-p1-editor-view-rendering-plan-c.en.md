# SP3 — editor_view rendering and interaction (S4 S12 S13 S14 S15 S17 S28 S37 S40 S42)

> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: documentation claims are consistent with code artifacts.

> ](../code-review-fix-plans/code-review-fix-suggestions-plan-b.md)、](../code-review-fix-plans/code-review-fix-suggestions-plan-b.md)。

> All fall within the rendering hot path / editor_view domain; wave one is prioritized. See unified gate at [README §五](overview.md).

## Items

| Item | Evidence anchor | Content | Size |

|---|---|---|---|

| S12 | [editor.py:424、:576](../../../yate/editor_view/editor.py) | `diagnostics_on_line` queries twice per rendered line | M |

| S13 | [editor.py:495-510](../../../yate/editor_view/editor.py) | `_welcome_lines()` rebuilt every frame | S |

| S14 | [editor.py:289-311、:345-349](../../../yate/editor_view/editor.py) | still pays an extra debounce window after discarding stale highlight results | M |

| S15 | [editor.py:151-158](../../../yate/editor_view/editor.py) | `_cursor_anchor()` traverses the pane tree 3+ times per render | M |

| S17 | [panes.py:461-467](../../../yate/editor_view/panes.py) | reconcile and apply_doc redundantly restore the active leaf's scroll | M |

| S4 | [explorer.py:385-387](../../../yate/editor_view/explorer.py) | new file synchronously calls `open_path` (LSP open done inside the tree callback) | S |

| S37 | [explorer.py:107、:119-123](../../../yate/editor_view/explorer.py) | `_last_selected` dangles after deleting the last selected item | S |

| S40 | [manual.py:341-379](../../../yate/editor_view/manual.py) | manual search fully rebuilds block widgets on every keystroke, no debounce | M |

| S28 | [test_app_textual.py:204-314](../../../tests/test_app_textual.py) | tests deeply access private attributes such as `_hl_tokens` | M |

| S42 | [test_app_textual.py:3781-3786](../../../tests/test_app_textual.py) | comments contradict the already-landed atomic-write behavior | S |

## Exclusive file list (only these may be modified)

- `yate/editor_view/editor.py`

- `yate/editor_view/explorer.py`

- `yate/editor_view/panes.py`

- `yate/editor_view/manual.py`

- `tests/test_app_textual.py` (S28 probe migration + S42 comments; do not touch unrelated test case assertions)

## Implementation steps (suggested order)

1. **Step 0 Review**: confirm each of the ten anchors one by one; focus on S14 — the current implementation is already Timer +

   `_hl_scheduled_key` dedup guard (P1 already rewrote the strategy per the new code); confirm the discard branch is still in

   editor.py:345-349.

2. **S12 + S15 (merge as one, same pattern)**: at the render frame entry, compute diagnostics once for the visible line range

   `dict[int, list[Diagnostic]]`, compute `_cursor_anchor()` once, and pass down via frame-local variables

   to the gutter and line rendering. Acceptance: monkeypatch counting, per-frame call count = 1 (assert each of the two items separately).

3. **S13**: cache keyed by `keymaps.active_name` (or the keymap object id) a

   `tuple[str, ...]`. Acceptance: two renders return the same object; rebuilt after switching keymap.

4. **S14 (per P1 revised strategy)**: add `self._schedule_highlight(0.0)` to the discard branch to reschedule immediately,

   skipping the redundant debounce window. **Note**: preserve the anti-flash-white design where "old `_hl_tokens` keep coloring after discard"

   (editor.py:113-115 comment); do not clear the cache. Acceptance: trigger a doc switch and assert the new pass starts immediately

   (`_hl_scheduled_key` updated, no 0.08s wait).

5. **S17**: **before touching code, first write clearly in the report the semantic difference between reconcile (full restore) and apply_doc (active leaf restore)**

   , then per P1 strategy make reconcile's restore loop skip the active leaf that is about to gain focus.

   Acceptance: split → split-pane → close half; the remaining leaf's scroll position is preserved.

6. **S4 + S37** (minor changes in the same file, explorer.py): `open_path_later(target)`;

   when `_restore_cursor` misses, set `_last_selected = None`.

7. **S40**: mimic `EditorView._HIGHLIGHT_DEBOUNCE_S` using

   `asyncio.get_running_loop().call_later` for debounce, merge queries within the window and rebuild afterward.

   Acceptance: enter multiple characters in a row; rebuild call count < keystroke count and final content is correct.

8. **S28 + S42**: add a public read-only probe to `editor.py` (a frozen dataclass returning a highlight-state snapshot,

   **without introducing Protocol**, compliant with R2); change the private-attribute assertions in test_app_textual.py to go through the probe;

   S42 updates the outdated comment and adds a disk-byte-intact assertion.

9. **Subagent gate**:

   ```Shell

   .venv\Scripts\python.exe -m pyright yate/editor_view tests/test_app_textual.py

   .venv\Scripts\python.exe -m pytest tests/test_app_textual.py tests/test_explorer.py tests/test_panes.py -q



   ```

## Notes

- `test_app_textual.py` is a public app-level test file: changes are limited to what S28/S42 require; for timing-type

  flaky failures, re-run to confirm before drawing conclusions; do not casually change assertions (subagent-workflow §三.3).

- When changing the render signature in S12/S15, keep passing within editor_view; do not add cross-layer exports (R3/R11).
