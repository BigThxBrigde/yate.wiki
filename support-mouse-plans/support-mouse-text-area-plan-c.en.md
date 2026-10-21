# support-mouse plan-c: text-area mouse + keymap collaboration (wave-2)

Inputs: overview.md research findings §text-area coordinates and selection mapping factors, §Textual runtime facts;

plan-a artifact `config.support_mouse`; plan-b artifacts `pane-sep-h/v` border contract and

`PaneHost` separator dragging. issue IKJRFK requirement 1 (vsc/vim dual keymap, vim

normal/visual/insert collaboration) and the text-area portion of requirement 3.

## I. Event path selection (decision and rejection rationale)

**Selected: EditorView forwarding + new L3 flow module `flows/mouse_flows.py` for dispatch.**

EditorView keeps its docstring-declared role ("pure renderer … forwards every

key to the editor", `yate/editor_view/editor.py:124-131`): it provides geometry

conversion and forwards mouse events; cross-collaborator operations (vim mode

migration, selection semantics, full-UI refresh) belong to `MouseFlows` (`*Flows`

naming, §III.8 access checklist satisfied item by item).

Rejected alternatives:

1. **Implement all behavior directly inside EditorView**: click→cursor is a single

   collaborator, but visual exit and status-bar refresh span keymap + chrome, stuffing

   them into an L2 component violates the layering responsibility table

   ("Editor only adds operations that span multiple collaborators"). Rejected.

2. **Reuse the `handle_key` path by faking the mouse as keys**: the mouse has no

   keychord (the keyproto keychord model excludes the mouse); faking key names would

   pollute the keymap table and the R10 dispatch semantics. Rejected.

3. **No flow module, just piling methods onto Editor**: editor.py is already 907 lines

   (exemption list), and §III.8 explicitly lists "single flow already split into its own

   module" as a self-check item. Rejected.

Selection writes **reuse `TextBuffer.set_cursor(pos, select=...)`**

(`yate/editor_core/buffer.py:327-342`): same path as shift+arrow / vim motion,

no separate selection state (overview §research already proved anchor is the selection).

### Event ↔ semantic mapping (decided)

| Event (Textual) | Condition | Behavior |
|---|---|---|
| `MouseDown` button=1 | — | Focus this view (activate pane); vim visual → exit; move cursor to hit position (`select=event.shift` supports shift-extending the selection); `capture_mouse()` |
| `MouseMove` button=1 | dragging | `set_cursor(pos, select=True)` (after press, anchor=press position → character selection) |
| `MouseUp` | dragging | End drag, refresh |
| `Click.chain==2` | double click | Select word (`word_span`) |
| `Click.chain>=3` | triple click | Select line (0..len(line)) |
| `MouseDown` other button | — | Do not consume, bubble (scrollbar/future use) |

insert-mode click: `mode` unchanged, only move cursor (no keymap call);

vsc keymap has no modal state, click just moves the cursor — both keymaps are

naturally "both open" (requirement 1).

### Architecture boundary annotations (R clauses and guards)

- **R11**: `flows/mouse_flows.py` imports `yate.editor_view.editor` →

  register in `tests/test_architecture.py`'s `UI_FROZEN_FILES` (this plan §II.6).

- **§III.8 access checklist**: name `MouseFlows`; editor.py declares a class attribute;

  `_build_pane_stack` factory constructor injects it; does not hold an App handle (the

  `test_flow_modules_hold_no_app_handle` guard covers it automatically); update the

  assembly-order comment.

- **R2/R6/naming guard**: no new Protocol, no TYPE_CHECKING, `*Flows` compound name.

- **R10 same-source constraint**: consumed events get `event.stop() +

  prevent_default()` on the EditorView side; unconsumed ones pass through (no

  unconditional swallowing).

## II. Concrete changes (located by line number)

### 1. `yate/editor_core/buffer.py`: `word_span` pure function (placed after `word_end`, line 79)

```python

def word_span(line: str, col: int) -> tuple[int, int]:

    """The (start, end) char span of the word at *col*.



    A non-word character or an out-of-range column yields an empty span

    ``(col, col)`` -- double-clicking whitespace moves the cursor without

    inventing a selection.  Word membership follows :func:`_is_word`.

    """

    if not 0 <= col < len(line) or not _is_word(line[col]):

        return (col, col)

    return (prev_word_start(line, col), word_end(line, col))

```

(buffer.py is in the 800-line exemption list, adding ~10 lines; when implementing,

first verify the semantics of `_is_word` at lines 46-48 before writing the docstring.)

### 2. `yate/keymaps/vim.py`: `drop_visual` (placed near the existing mode-migration helpers, roughly lines 350-370)

```python

def drop_visual(self) -> None:

    """Leave visual mode back to NORMAL (a mouse click ends the selection).



    The anchor itself is cleared by the caller's following cursor move

    (:meth:`~yate.editor_core.buffer.TextBuffer.set_cursor` with

    ``select=False``), keeping this method free of buffer knowledge.

    """

    if self.mode in (VimMode.VISUAL, VimMode.VISUAL_LINE):

        self.mode = VimMode.NORMAL

```

### 3. `yate/flows/mouse_flows.py` (new file, ~130 lines)

```python

"""Mouse flows: text-area cursor moves, drag & click-chain selection.



Dispatches the mouse events forwarded by :class:`~yate.editor_view.editor.EditorView`

(mouse analogue of the key dispatch): single click positions the cursor,

left-button drag makes a characterwise selection, double/triple click

selects the word/line under the pointer, and a click ends vim visual

mode.  Selection state stays in the buffer (``set_cursor``), exactly like

the keyboard paths.  Constructed by the editor; never imports upward.

"""





from __future__ import annotations





from collections.abc import Callable





from textual.events import Click, MouseDown, MouseMove, MouseUp, MouseEvent





from yate.config import YateConfig

from yate.editor_core.buffer import word_span

from yate.editor_view.editor import EditorView

from yate.keymaps.registry import KeymapSet

from yate.keymaps.vim import VimKeymap

from yate.logs import tracing

from yate.flows import MessageFn

from yate.session import EditorSession





log = tracing.get_logger(__name__)





class MouseFlows:

    """Mouse dispatch for editor views (one shared pointer, so the drag

    state lives here rather than per view)."""



    def __init__(

        self,

        session: EditorSession,

        keymaps: KeymapSet,

        config: YateConfig,

        refresh: Callable[[], None],

        message: MessageFn,

    ) -> None:

        self.session = session

        self.keymaps = keymaps

        self.config = config

        self._refresh = refresh

        self._message = message

        self._dragging: bool = False



    def handle_view_mouse(self, view: EditorView, event: MouseEvent) -> bool:

        """Dispatch one mouse event over *view*; ``True`` when consumed."""

        if not self.config.support_mouse:

            return False

        if isinstance(event, MouseDown):

            return self._on_down(view, event)

        if isinstance(event, MouseMove):

            return self._on_move(view, event)

        if isinstance(event, MouseUp):

            return self._on_up(view, event)

        if isinstance(event, Click):

            return self._on_click(view, event)

        return False



    def _on_down(self, view: EditorView, event: MouseDown) -> bool:

        if event.button != 1:

            return False

        keymap = self.keymaps.active

        if isinstance(keymap, VimKeymap):

            keymap.drop_visual()

        pos = view.buffer_pos_from_mouse(event)

        if pos is None:

            return False

        view.buffer.set_cursor(pos, select=event.shift)

        view.content_changed()

        self._refresh()

        self._dragging = True

        return True



    def _on_move(self, view: EditorView, event: MouseMove) -> bool:

        if not self._dragging or event.button != 1:

            return False

        pos = view.buffer_pos_from_mouse(event)

        if pos is not None:  # outside the text area: keep the drag alive

            view.buffer.set_cursor(pos, select=True)

            view.content_changed()

            self._refresh()

        return True



    def _on_up(self, view: EditorView, event: MouseUp) -> bool:

        if not self._dragging:

            return False

        self._dragging = False

        self._refresh()

        return True



    def _on_click(self, view: EditorView, event: Click) -> bool:

        if event.chain < 2:

            return False  # single click handled at mouse-down

        pos = view.buffer_pos_from_mouse(event)

        if pos is None:

            return False

        row, col = pos

        line = view.buffer.lines[row]

        start, end = word_span(line, col) if event.chain == 2 else (0, len(line))

        if end <= start:

            view.buffer.set_cursor(pos)

        else:

            view.buffer.set_cursor((row, start))

            view.buffer.set_cursor((row, end), select=True)

        view.content_changed()

        self._refresh()

        return True

```

(`session`/`message` currently only used for state recording; if pyright reports

unused attributes, remove `message` from the signature and backfill this document —

prefer fewer constructor-injected dependencies over more. Adjust the `EditorSession`

import accordingly.)

### 4. `yate/editor_view/editor.py`

1. imports (line 12): `from textual.events import Click, Focus, Key,

   MouseDown, MouseMove, MouseEvent, MouseUp, Resize`.

2. `__init__` (lines 146-156): after `handle_key`, add the parameter

   `handle_mouse: Callable[[MouseEvent], bool] | None = None`

   (keyword-only section), store `self.handle_mouse = handle_mouse`,

   comment: mouse analogue of `dispatch_key` (`None` = no mouse, headless/legacy-test compatible).

3. after `on_key` (lines 289-298), add geometry and forwarding:

```python

def buffer_pos_from_mouse(self, event: MouseEvent) -> Pos | None:

    """Map a mouse event over this view to a clamped buffer position.



    Same geometry the renderer uses in reverse: the widget-relative y is

    translated by the scroll offset, the x by the gutter width and the

    manual horizontal scroll, then ``cell_to_char`` resolves the character

    column (tab / wide-glyph aware).  Gutter clicks clamp to column 0.

    ``None`` for an empty buffer.

    """

    buf = self.buffer

    if buf.line_count == 0:

        return None

    row = max(0, min(event.y + self.scroll_offset.y, buf.line_count - 1))

    cell = event.x - self._gutter_w() + self.scroll_col

    col = theme.cell_to_char(buf.lines[row], max(0, cell), buf.tab_width)

    return (row, col)



def _is_pane_border(self, event: MouseEvent) -> bool:

    """True when the press lands on this view's pane-separator border

    (plan-b contract: the border cell belongs to PaneHost's drag)."""

    return (

        ("pane-sep-v" in self.classes and event.x >= self.size.width - 1)

        or ("pane-sep-h" in self.classes and event.y >= self.size.height - 1)

    )



def _forward_mouse(self, event: MouseEvent) -> None:

    """R10 analogue: stop only the events the dispatcher consumed."""

    if self.handle_mouse is not None and self.handle_mouse(event):

        event.stop()

        event.prevent_default()



def on_mouse_down(self, event: MouseDown) -> None:

    if self._is_pane_border(event):

        return  # bubbles to PaneHost: separator drag owns this cell

    if event.button == 1:

        self.focus()           # on_focus -> notify_focus activates the pane

        self.capture_mouse()   # drags continue outside the widget bounds

    self._forward_mouse(event)



def on_mouse_move(self, event: MouseMove) -> None:

    self._forward_mouse(event)



def on_mouse_up(self, event: MouseUp) -> None:

    self.release_mouse()

    self._forward_mouse(event)



def on_click(self, event: Click) -> None:

    """Double/triple click arrive as Click events with chain >= 2."""

    self._forward_mouse(event)

```

Note: `release_mouse()` is a safe no-op when no capture is held (textual/widget.py:4624).

### 5. `yate/editor.py` (L3 wiring, §III.8 checklist)

1. imports: line 27 expands to `from textual.events import Key, MouseEvent`;

   flows import section (lines 48-56) adds

   `from yate.flows.mouse_flows import MouseFlows`.

2. class attribute declaration section (lines 317-346): add `mouse_flows: MouseFlows`.

3. `_build_pane_stack` (lines 191-291): after `ed.pane_host = PaneHost(...)`

   (line 209) construct:

```python

ed.mouse_flows = MouseFlows(

    session=ed.session,

    keymaps=ed.keymaps,

    config=ed.config,

    refresh=ed.refresh_ui,

)

```

and sync the controller list in `_build_pane_stack`'s docstring (where lines

202-199 mention LspSync/OverlayFlows/ShellFlows/CompletionFlows, append MouseFlows).

1. `make_view` (lines 397-406): after `handle_key=self.handle_key` add

   `handle_mouse=partial(self._on_view_mouse, leaf_id)`

   (`partial` already imported, line 21).

2. new method (near `handle_raw_key`):

```python

def _on_view_mouse(self, leaf_id: int, event: MouseEvent) -> bool:

    """Dispatch one mouse event for the view of *leaf_id*."""

    view = self.panes.views.get(leaf_id)

    if view is None:

        return False

    return self.mouse_flows.handle_view_mouse(view, event)

```

### 6. `tests/test_architecture.py`: `UI_FROZEN_FILES` registration (dict starting line 124)

```python

"flows/mouse_flows.py": {

    "yate.editor_view",

    "yate.editor_view.editor",

},

```

(R11: a flows module's new editor_view import must be registered first; registering

is the guard surface update for `test_collaborators_keep_widget_coupling_frozen`.)

## III. New tests (detailed cases)

### `tests/test_vim_keymap.py`

1. `test_drop_visual_from_visual_returns_to_normal`: follow this file's existing

   keymap fixture; enter VISUAL with `v` (or directly set `keymap.mode = VimMode.VISUAL`);

   after `drop_visual()` assert `keymap.mode is VimMode.NORMAL`.

2. `test_drop_visual_from_visual_line_returns_to_normal`: same as above, `V` /

   `VimMode.VISUAL_LINE` → NORMAL.

3. `test_drop_visual_from_normal_is_noop`: called in NORMAL state,

   `mode is VimMode.NORMAL`.

4. `test_drop_visual_from_insert_is_noop`: enter INSERT with `i` then call,

   `mode is VimMode.INSERT` (a mouse click does not kick out of insert mode).

### `tests/test_editor_core.py`

1. `test_word_span_returns_word_bounds`:

   `word_span("hello world", 0) == (0, 5)`, `word_span("hello world", 8) == (6, 11)`.

2. `test_word_span_non_word_char_returns_empty`:

   `word_span("a b", 2) == (2, 2)` (double-click on space makes no selection).

3. `test_word_span_out_of_range_returns_empty`:

   `word_span("abc", 10) == (10, 10)`.

### `tests/test_app_mouse.py` (new file; harness references `tests/test_app_textual.py`'s

run_test pattern / textual-pilot-smoke skill; target file written via tmp_path with

known content such as `"hello world\nsecond line\n"`)

1. `test_mouse_click_moves_cursor`:

   - Action: `pilot.click(EditorView, offset=(gutter+5, 0))` (gutter=6:

     `gutter_width() = max(3, 2)+3 = 6`, two-line doc; x=11 lands on

     cell 5 of "hello world").

   - Assert: `buf.cursor == (0, 5)`; `app.editor.panes.active_view is that view`.

2. `test_mouse_gutter_click_clamps_column_zero`:

   `pilot.click(EditorView, offset=(2, 0))` → `buf.cursor == (0, 0)`.

3. `test_mouse_drag_selects_range`:

   `pilot.mouse_down(EditorView, offset=(6, 0))` →

   `pilot._post_mouse_events([MouseMove, MouseUp], widget=EditorView,

   offset=(9, 0))` → `buf.selected_text() == "hel"`.

4. `test_mouse_double_click_selects_word`:

   `pilot.double_click(EditorView, offset=(8, 0))` →

   `buf.selected_text() == "world"` ("world" at cells 6..11).

5. `test_mouse_triple_click_selects_line`:

   triple-click (`pilot.click(..., times=3)`) → selection covers the whole line

   `buf.selected_text() == "hello world"`.

6. `test_visual_mode_click_exits_to_normal`: vim keymap (construct with

   `keymap="vim"` or switch via `:set`); after `pilot.press("v")` click elsewhere →

   `VimKeymap.mode is VimMode.NORMAL` and `buf.has_selection() is False`.

7. `test_insert_mode_click_moves_cursor_keeps_insert`: after `pilot.press("i")`

   click → cursor moves and `mode is VimMode.INSERT`.

8. `test_click_activates_clicked_pane`: after `:vsplit` click the lower pane →

   `panes.active.id` changes to the lower leaf id.

9. `test_shift_click_extends_selection`: first click position A, then

   `pilot.click(EditorView, offset=..., shift=True)` →

   `buf.selection()` covers A..B.

10. `test_separator_border_press_bubbles_to_pane_host` (plan-b contract pin):

    in a split pane, click the `pane-sep-v` border cell → `buf.cursor` unchanged

    (wave-2 side recheck of plan-b case 6).

## IV. Verification plan

| Item | Command | Pass criterion |
|---|---|---|
| Unit | `.venv\Scripts\python.exe -m pytest tests/test_app_mouse.py tests/test_vim_keymap.py tests/test_editor_core.py -q` | Exit code 0, including the 17 cases above |
| Arch | `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | All 25+ guards green (incl. new UI_FROZEN_FILES surface and `test_flow_modules_hold_no_app_handle` coverage of the new module) |
| Regression | `.venv\Scripts\python.exe -m pytest tests/test_app_render.py tests/test_app_textual.py tests/test_dispatch_guards.py -q` | Exit code 0 (no render/dispatch regression) |
| Types | `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | Zero diagnostics |
| Manual | Run yate: single/double/triple click / drag; repeat for vim mode | Status-bar mode chip and selection behavior match §I mapping table |

## V. Risks and rollback

- Risk: coordinate-mapping drift (gutter/`scroll_col`/wide chars/Chinese) — mapping

  shares the same source as rendering (same `_gutter_w`/`scroll_col`/`cell_to_char`),

  covered by cases 9-12; a second-cell click of a wide char lands on the glyph's

  first column (`cell_to_char`'s `cells >= cell` semantics), acceptable.

- Risk: per-`_refresh()` overhead in `_on_move` — `lsp.notify_edit` version guard

  (`yate/editor_lsp/manager.py:379-385`), `doc_shown_later` early return

  (`yate/flows/lsp_sync.py:66-74`), cost is the same order as keyboard movement; if

  large-file drag is observed to stutter in practice, fallback downgrade: change

  `_on_move` to `view.content_changed()` + no `self._message` change, status-bar

  refreshes on MouseUp (implement after backfilling this doc).

- Risk: the first MouseDown of a double-click already moved the cursor and cleared the

  anchor, then Click(chain=2) selects the word — net effect is correct; pilot's

  `double_click` relies on a synthesized chain (app.py 4086-4117), case 11 verifies

  this link.

- Risk: architecture-guard regression — `MouseFlows` holds no App handle, `*Flows`

  naming, UI_FROZEN_FILES registration committed together with the code.

- Rollback: revert `editor_view/editor.py` + delete `flows/mouse_flows.py` +

  the three small edits in editor.py/vim.py/buffer.py; the `handle_mouse=None`

  default guarantees zero behavior when unwired (forward compatible, no need to

  roll back test files).
