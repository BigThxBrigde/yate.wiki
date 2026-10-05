# SP3 — editor_view Rendering and Interaction (S4 S12 S13 S14 S15 S17 S28 S37 S40 S42)


> **Implementation Status**: ✅ Implemented — 2026-10-05 full review: document self-description is consistent with the code artifacts.

> ](../code-review-fix-plans/code-review-fix-suggestions-plan-b.md)、](../code-review-fix-plans/code-review-fix-suggestions-plan-b.md)。

> All fall within the render hot path / editor_view domain; prioritized for wave one. For the unified gate see [README §五](overview.md).



## Items



| Item | Evidence Anchor | Content | Scale |

|---|---|---|---|

| S12 | [editor.py:424、:576](../../../yate/editor_view/editor.py) | `diagnostics_on_line` queries twice per rendered line | M |

| S13 | [editor.py:495-510](../../../yate/editor_view/editor.py) | `_welcome_lines()` rebuilt every frame | S |

| S14 | [editor.py:289-311、:345-349](../../../yate/editor_view/editor.py) | Still pays an extra debounce window after discarding stale highlight results | M |

| S15 | [editor.py:151-158](../../../yate/editor_view/editor.py) | `_cursor_anchor()` traverses the pane tree 3+ times per render | M |

| S17 | [panes.py:461-467](../../../yate/editor_view/panes.py) | reconcile and apply_doc redundantly restore the active leaf scroll | M |

| S4 | [explorer.py:385-387](../../../yate/editor_view/explorer.py) | New file syncs `open_path` (LSP open inside tree callback) | S |

| S37 | [explorer.py:107、:119-123](../../../yate/editor_view/explorer.py) | `_last_selected` left dangling after deleting the last selected item | S |

| S40 | [manual.py:341-379](../../../yate/editor_view/manual.py) | Manual search fully rebuilds block widgets per keystroke, with no debounce | M |

| S28 | [test_app_textual.py:204-314](../../../tests/test_app_textual.py) | Tests deeply access private attributes such as `_hl_tokens` | M |

| S42 | [test_app_textual.py:3781-3786](../../../tests/test_app_textual.py) | Comment contradicts the already-landed atomic-write behavior | S |



## Exclusive File List (only these may be modified)



- `yate/editor_view/editor.py`

- `yate/editor_view/explorer.py`

- `yate/editor_view/panes.py`

- `yate/editor_view/manual.py`

- `tests/test_app_textual.py` (S28 probe migration + S42 comment; do not touch unrelated test-case assertions)



## Implementation Steps (suggested order)



1. **Step 0 — Review**: Confirm each of the ten anchors one by one; focus on S14 — the current implementation already uses Timer + `_hl_scheduled_key` dedup (P1 already rewrote the strategy per the new code), and confirm the discard branch remains at editor.py:345-349.

2. **S12 + S15 (combine, same pattern)**: At the render-frame entry, compute diagnostics once for the visible row range as a `dict[int, list[Diagnostic]]`, and compute `_cursor_anchor()` once; pass them down to gutter and row rendering via frame-local variables. Acceptance: monkeypatch counting, per-frame call count = 1 (assert separately for each of the two).

3. **S13**: Cache a `tuple[str, ...]` keyed by `keymaps.active_name` (or keymap object id). Acceptance: two renders return the same object; rebuild after switching keymap.

4. **S14 (per P1 revised strategy)**: In the discard branch add `self._schedule_highlight(0.0)` to reschedule immediately, skipping the redundant debounce window. **Note**: Preserve the "discard then old `_hl_tokens` keeps coloring" anti-flicker design (editor.py:113-115 comment) — do not clear the cache. Acceptance: trigger a doc switch, assert the new pass starts immediately (`_hl_scheduled_key` updated, no 0.08s wait).

5. **S17**: **Before touching the code, first write clearly in the report the semantic difference between reconcile (full restore) and apply_doc (active-leaf restore)**, then per P1 strategy make reconcile's restore loop skip the active leaf that is about to gain focus. Acceptance: split screen → split pane → close half, the remaining leaf's scroll position is preserved.

6. **S4 + S37** (explorer.py same-file small changes): `open_path_later(target)`; when `_restore_cursor` misses, set `_last_selected = None`.

7. **S40**: Mimic `EditorView._HIGHLIGHT_DEBOUNCE_S` using `asyncio.get_running_loop().call_later` for debounce, merge queries during the window and then rebuild. Acceptance: continuous multi-character input, rebuild function call count < keystroke count and final content correct.

8. **S28 + S42**: `editor.py` adds a new public read-only probe (frozen dataclass returning a highlight-state snapshot, **no Protocol introduced**, complying with R2); test_app_textual.py private-attribute assertions switch to the probe; S42 updates the stale comment and adds a disk-byte-integrity assertion.

9. **Subagent gate**:

   ```Shell

   .venv\Scripts\python.exe -m pyright yate/editor_view tests/test_app_textual.py

   .venv\Scripts\python.exe -m pytest tests/test_app_textual.py tests/test_explorer.py tests/test_panes.py -q

   ```



## Notes



- `test_app_textual.py` is a public app-level test file: changes are limited to what S28/S42 require; for timing-related flaky failures, rerun to confirm before drawing conclusions — do not casually alter assertions (subagent-workflow §三.3).

- When S12/S15 change the render signature, keep the passing internal to editor_view; do not add new cross-layer exports (R3/R11).
