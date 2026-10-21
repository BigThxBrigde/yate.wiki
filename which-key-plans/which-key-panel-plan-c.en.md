# which-key sub-plan c: L2 panel component (WhichKeyPanel + which-key.tcss resource)

wave-1 (parallel with plan-a and plan-b; files do not overlap). Self-contained task brief.

## Input (investigation facts)

- Existing reference for L2 components owning their own styling and theme: [statusbar.py](../../../yate/editor_view/statusbar.py)

  `DEFAULT_CSS = load_tcss("status-bar.tcss")` (:75),

  `theme.attach(self, self.refresh_status)` (:101-104) + `on_unmount` detach (:106-108);

  Rich `Text` segmented coloring (:156-196). tcss resources are uniformly placed in `yate/resources/`

  (16 existing ones such as status-bar.tcss / editor-view.tcss, see the resources directory).

- `Static` is non-focusable and does not handle key presses (panel R10 safety: does not stop any key event).

- Theme API: [theme.py](../../../yate/editor_view/theme.py)'s `theme.active()`

  / `theme.subscribe` (the only channel for R13 component-owned theme).

- The layout mounting point is decided by plan-e: the panel will be composed into L3 `Editor.compose`'s `#bottom`

  Vertical ([editor.py](../../../yate/editor.py) :466-470), located above the statusbar;

  this sub-plan only guarantees the component renders correctly at any width / height.

## Goal

Create a pure-rendering component `WhichKeyPanel`: it receives ``(header, entries)`` data and renders

a which-key style grid; supports three states: display / clear / truncate; owns its own theme; consumes no key events.

## Non-goals

- Does not hold KeymapSet, does not compute candidate sets (data flow belongs to plan-d's WhichKeyFlows);

- Does not handle mouse / keyboard events; does not add yaterc config options.

## Exclusive file list

| File | Action |
|---|---|
| `yate/editor_view/whichkey.py` | New (estimated ~150 lines) |
| `yate/resources/which-key.tcss` | New |
| `tests/test_whichkey_panel.py` | New |

## Specific changes

### 1. [whichkey.py](../../../yate/editor_view/whichkey.py) — New

Module docstring (English) declares: the panel is the pure rendering end of which-key; data is pushed by the L3 flow module;

theme is self-owned (R13); does not consume key events (R10).

```python

#: One row of the which-key grid: a display key label and its description.

@dataclass(frozen=True)

class ChordEntry:

    key: str          # display label, e.g. "dd" or "<ctrl-d>"

    desc: str         # short description

    category: str = ""  # group header in pinned-sheet mode



#: Maximum rendered rows before the overflow hint line.

MAX_ROWS: int = 12



class WhichKeyPanel(Static):

    """The which-key popup: pending chord header plus next-key grid.



    Pure renderer: :meth:`show_entries` receives precomputed entries from

    the L3 flow module and paints a compact grid; :meth:`clear` hides it.

    The widget never takes focus and never consumes key events (R10).

    """



    DEFAULT_CSS = load_tcss("which-key.tcss")



    _theme_unsubscribe: theme.Unsubscribe | None = None



    def __init__(self, **kwargs: Any) -> None: ...

    def on_mount(self) -> None:      # theme.attach + initial hide

    def on_unmount(self) -> None:    # theme.detach

    def show_entries(self, header: str, entries: Sequence[ChordEntry]) -> None

    def clear(self) -> None          # clear content and display: False

```

Rendering rules (inside `show_entries`, Rich `Text`):

1. First line header: the human-readable sequence of the pending chord (e.g. `"2d`), styled

   `bold {t.accent2}`; when header is empty, this line is not rendered.

2. Entries are grouped by `category` (empty category skips the group header); each group first renders a group-name line

   (`bold {t.accent2}`), within the line `key.ljust(GRID_KEY_WIDTH=12)` + desc;

   key uses `{t.green}`, desc uses `{t.fg_bright}` (aligned with HelpScreen coloring,

   [modals.py:76-77](../../../yate/editor_view/modals.py)).

3. When exceeding `MAX_ROWS` entries, truncate and append a line `… N more — F1 for the full map`

   (`t.fg_muted`).

4. `entries` is empty but header is non-empty: only render the header (pure count-hint state).

5. Throughout, `self.display = True`; `clear()` sets `display = False`.

### 2. [which-key.tcss](../../../yate/resources/which-key.tcss) — New

Align with the file-header comment convention of [status-bar.tcss](../../../yate/resources/status-bar.tcss)

(English, noting that the component owns itself and the R9 id is passed in by Editor):

```tcss

/* WhichKeyPanel self-owned styles; the #which-key id is assigned by the

   Editor at compose time (R9). Display defaults to off: the flow module

   toggles visibility through show_entries/clear. */

WhichKeyPanel {

    display: none;

    height: auto;

    max-height: 14;

    padding: 0 1;

    background: $panel;

    border-top: solid $accent;

}

```

Coloring follows R13: CSS only provides structure (height / padding / border); colors are still written

into Rich style at render time via `theme.active()` (same strategy as statusbar, avoiding

dual sources of CSS variables and broadcasts).

## New tests

### tests/test_whichkey_panel.py (new; Textual component tests follow the repo's existing

`run_test()` pilot form)

| Case | Precondition | Action | Assertion |
|---|---|---|---|
| `test_show_entries_renders_header_and_grid` | Mount `WhichKeyPanel()` | `show_entries("2d", [ChordEntry("dd", "Delete line"), ChordEntry("{motion}", "Delete over motion")])` | Panel `display` is `True`; rendered text contains `"2d"`, `dd`, `Delete line`, `{motion}` |
| `test_clear_hides_panel` | Already shown panel | `clear()` | `display` is `False`, text is empty |
| `test_entries_over_max_rows_truncate_with_hint` | Build 20 entries | `show_entries("", entries)` | Visible lines ≤ MAX_ROWS; text contains `more` and `F1` |
| `test_empty_entries_with_header_keeps_header` | — | `show_entries('"', [])` | `display` is `True` and text contains `"`, contains no key column |
| `test_theme_change_repaints_panel` | After show | Change `theme.set_theme(...)` broadcast | Panel still displays and text contains header (no exception means the self-owned repaint path works) |
| `test_panel_never_consumes_key_events` | After mount, focus editor widget | pilot presses `x` | Event not stopped by panel (`event.is_stopped` is `False` / key reaches target widget) — R10 guard |

## Acceptance commands

```text

.venv\Scripts\python.exe -m pytest tests/test_whichkey_panel.py -q --cov-fail-under=0

.venv\Scripts\python.exe -m pyright yate/editor_view/whichkey.py

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q --cov-fail-under=0

```

Pass criteria: exit code 0; R13 guards (T1/T2 cases) and R10-related existing cases remain green.

## Risks and rollback

- Panel height squeezes the editor area: CSS `max-height: 14` + default `display: none`; worst case,

  adjust the threshold after manual testing discovery; does not affect the rest of the layout.

- Rich truncation / wide-character alignment: reuse `theme.cell_len` (existing surface in statusbar), do not reinvent.

- Rollback: the component is not imported by any existing module (before plan-e wires it up), deleting the two files fully rolls back;

  no state migration.
