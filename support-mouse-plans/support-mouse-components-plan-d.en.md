# support-mouse plan-d: Mouse coverage for remaining components (wave-2)

Input: overview.md research findings §Existing mouse surface; issue IKJRFK requirement 3

("all UI elements must have a corresponding mouse response").

This plan adds terminal click-to-focus, and verifies/pins down the current mouse state of the remaining components.

## I. Component surface status and disposition

| Component | Current state (line numbers) | Disposition |
|---|---|---|
| TabBar | Click-to-switch-tab already exists (`yate/editor_view/chrome.py:119-128`) | No change; plan-e gate covers the disabled state |
| explorer | Textual Tree built-in click-to-select (`textual/widgets/_tree.py:1453`) → `NodeSelected` → open file (`yate/editor_view/explorer.py:290-302`) | No code change; add verification case to pin the chain |
| terminal | Scroll wheel only (`yate/editor_view/terminal.py:268-276`), `TerminalView can_focus=True` (lines 72-75) but click does not focus | **Add click-to-focus** (the only code change in this plan) |
| Command line (PromptBar/Input) | Textual Input built-in click-to-position cursor | No change; manual verification |
| statusbar / breadcrumbs / sidebar-head | Display only (`yate/editor_view/statusbar.py:55`, chrome.py:131/235) | Confirmed no mouse action (see §II) |
| Scrollbar | Textual built-in drag + slim render preserves meta (`yate/editor_view/scrollbars.py:60-74`) | No change |
| Screensaver | MouseMove response already exists (`yate/editor_view/screensaver.py:323-335`) | No change |

**Reason statusbar/breadcrumbs have no mouse action**: Both are passive information displays (mode chip, position, path breadcrumbs) with no clickable semantics; the issue's "corresponding mouse response" for display elements is reasonably interpreted as "click falls through and does not steal focus" — the current state already satisfies this (Static does not consume mouse events, and event bubbling has no side effects). Inventing click actions for them (e.g., clicking the LSP segment to open a diagnostics popover) would be new feature design, beyond the scope of this issue, and is listed as a non-goal in the overview.

**No mouse-capture conflict in the terminal emulator**: `yate/editor_term/` does not support DECSET 1000/1002/1006 (per overview research), in-terminal programs never request mouse events, and yate-side click-to-focus / scroll-wheel history paging has no contention. If the emulator supports mouse forwarding in the future, the arbitration between focus and forwarding needs to be redesigned (noted here for the record).

## II. Exclusive file list

| File | Operation |
|---|---|
| `yate/editor_view/terminal.py` | Modify |
| `tests/test_app_terminal.py` | Add cases |
| `tests/test_app_explorer.py` | Add cases |

## III. Specific changes

### `yate/editor_view/terminal.py`: `TerminalView` click-to-focus

imports (check the `textual.events` import line at the top of the file, append `MouseDown`; existing MouseScrollUp/MouseScrollDown are used at lines 268-276). Add before `on_key` (line 215):

```python

def on_mouse_down(self, event: MouseDown) -> None:

    """Focus the terminal so typed keys reach the shell (click-to-focus).



    The panel accepts the click (R10 analogue: the event is stopped) but

    does not write to the shell -- a stray click must never send input.

    """

    if event.button == 1:

        self.focus()

        event.stop()

        event.prevent_default()

```

Note: `TerminalView` is already the key sink (on_key line 215); once focused the keyboard path is reached. The scroll-wheel handler (lines 268-276) has its own `event.stop()` and is unaffected.

## IV. New tests (detailed cases)

### `tests/test_app_terminal.py`

1. `test_terminal_click_focuses_view`

   - Setup: `app.run_test()`; `pilot.press("ctrl+`")` to open the terminal panel and wait for the shell to be ready (follow the readiness-wait pattern of existing cases in this file).

   - Action: First return focus to the editor (`pilot.press("ctrl+1")`), then `pilot.click(TerminalView, offset=(5, 0))`.

   - Assertion: `app.focused` is this `TerminalView` instance.

2. `test_terminal_click_does_not_write_shell`

   - Setup: same as above.

   - Action: after clicking, assert the process input is unchanged — assert via `view.emulator` line content / process write path (this file already has emulation assertion means; at minimum: after clicking, `emulator.view_lines(0)` is line-by-line equal to before clicking).

   - Assertion: no new output line (click sends no input).

### `tests/test_app_explorer.py`

1. `test_explorer_click_opens_file` (verify the built-in chain, guard against upstream behavior drift)

   - Setup: `app.run_test()` with a temp directory as target (containing `a.txt`), explorer visible (shown immediately on directory-target startup, per existing cases in this file).

   - Action: from `app.editor.explorer_tree` locate the visible line of the `a.txt` node (`ExplorerTree._line_of`, explorer.py:156-176), and `pilot.click(ExplorerTree, offset=(2, line))` on that line.

   - Assertion: `app.editor.session.doc.path is not None` and the name is `a.txt` (`NodeSelected` → `open_path` chain is connected).

### Manual verification (Textual Input built-in, not automated)

- Run yate, press `:` to open the command line, click different positions within the input line: the cursor (Input cursor) follows the click; focus falls back after `esc`. Expected behavior is recorded in the execution回填.

## V. Verification plan

| Item | Command | Pass criterion |
|---|---|---|
| Unit test | `.venv\Scripts\python.exe -m pytest tests/test_app_terminal.py tests/test_app_explorer.py -q` | Exit code 0, including the 3 new cases above |
| Regression | `.venv\Scripts\python.exe -m pytest tests/test_terminal.py tests/test_terminal_emulator.py -q` | Exit code 0 |
| Type | `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | Zero diagnostics |
| Manual | Command-line click-to-position cursor (steps above) | Behavior matches expectation |

## VI. Risk and rollback

- Risk: clicking before the terminal is ready (`started=False`) — `on_mouse_down` only focuses and does not write to the process, behavior is safe; the revive semantics of a dead shell belong to `on_key` (lines 241-245) and remain unchanged.

- Risk: node hit for Tree's built-in click depends on upstream (Textual version pinned `>=8.0`); case 3 is exactly the drift sentinel; when upstream behavior changes this case fails and prompts to switch to an explicit `on_click` adaptation (a separate small change at that time).

- Rollback: single commit reverts `yate/editor_view/terminal.py`; the explorer case can be kept independently (pure verification).
