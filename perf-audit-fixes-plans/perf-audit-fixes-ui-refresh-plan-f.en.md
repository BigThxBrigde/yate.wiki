# perf-audit-fixes-ui-refresh-plan-f (Member B3: P3 + P21 + P10b)

Overview: [overview.md](overview.md). Evidence sources: [review notes](../../reviews/2026-10-26-perf-audit.md) §Major P3, §Minor P10/P21.

## I. Objectives

1. **P3 (major)**: `refresh_ui` (editor.py:713-741) unconditionally triggers the full
   application-wide refresh chain on every key/mouse event; `handle_raw_key`
   (editor.py:856-869) at line 867 does not check `handled` and unconditionally calls
   `self.refresh_ui()` — every unbound key pays the full cost. Chrome reconstruction
   (the entire status bar Rich Text, tab bar re-layout, breadcrumbs) has no
   "unchanged short-circuit";

2. **P21 (minor)**: `whichkey.clear()` (whichkey.py:148-154) still `update("")` marks
   dirty on every key while in hidden state;

3. **P10b (minor)**: breadcrumbs `chrome.py:191` calls `resolve()` on `doc.path`
   (Windows syscall) on every keystroke via `refresh_crumbs`.

## II. Exclusive Files (only these may be changed; anything outside the list — stop and report)

Product code:

- `yate/editor.py`

- `yate/editor_view/chrome.py`

- `yate/editor_view/statusbar.py`

- `yate/editor_view/tabbar.py` (only touch if short-circuit requires it)

- `yate/editor_view/whichkey.py`

Related tests (may modify / may add cases):

- `tests/test_chrome.py`, `tests/test_whichkey_panel.py`,
  `tests/test_whichkey_flows.py`, `tests/test_mode_chip.py`,
  `tests/test_app_render.py`, `tests/test_app_panes.py`

## III. Implementation Notes

### P3

1. `handle_raw_key`: change `self.refresh_ui()` to `if handled: self.refresh_ui()`;
   keep the `BufferReadOnlyError` branch as-is (it already refreshes and consumes the
   key separately); note that `completion.after_editor_key(raw)` stays after the
   refresh and is not gated by `handled` (the completion panel needs every key fed in —
   confirm current behavior and keep it);

2. Chrome short-circuit (precedent `terminal.py:562-576`: skip if text unchanged):

   - `statusbar.refresh_status` (statusbar.py:118-204): before building the Rich Text,
     first generate a "content fingerprint" from the input factors (mode/doc name/dirty/
     LSP segments, etc., keyed by the current factor groups), and if identical to last
     time, return directly (store the last fingerprint in an instance field);

   - `tabbar.refresh_tabs` (chrome.py:53-127): same approach (tab sequence fingerprint);

   - `breadcrumbs.refresh_crumbs` (around chrome.py:191): same approach;

3. **Do not change** the full `content_changed()` in `_refresh_views` (overview
   non-goal 3);

4. Keep `_refresh_lsp` unconditional (it has internal debouncing and short-circuit).

### P21 (whichkey.py)

- Add a guard clause at the start of `clear()`: if the panel is not shown and has no
  content, return directly — do not `update("")` and do not mark dirty. Note that the
  flow side (whichkey_flows.py) is not this member's responsibility; only change the
  component internals.

### P10b (chrome.py)

- Cache the resolved result of `doc.path` for breadcrumbs on the Document side
  (component-side `dict`/WeakKeyDictionary keyed by doc.path or doc instance);
  invalidate on retarget/save-as — observe the Document lifecycle hooks; if there is no
  ready-made signal, use a lightweight key of "recompute only on path change" (cache key
  = str(doc.path); reuse while path is unchanged; save that does not change path hit
  naturally).

## IV. Acceptance Commands (within worktree)

```powershell

Set-Location d:\Programming\yate-perf-audit

.\.venv\Scripts\python.exe -m pyright yate/

.\.venv\Scripts\python.exe -m pytest tests/test_chrome.py tests/test_whichkey_panel.py tests/test_whichkey_flows.py tests/test_mode_chip.py tests/test_app_render.py tests/test_app_panes.py -q

```

Add cases: unconsumed keys do not trigger refresh_ui (monkeypatch counter);
chrome with identical fingerprint does not rebuild, only rebuilds on factor change;
which-key clear in hidden state produces zero dirty marks.

## V. Report Format

Change list → command and result summary → deviations and unresolved items.

## VI. Risks and Rollback

Missing fingerprint factors will cause the status bar/tab display to go stale — the
fingerprint factors must cover all output-determining factors of that component; verify
the current rendering inputs per component. Rollback: this member's deliverables are
committed separately and can be reverted independently.
