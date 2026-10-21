# editor_view: Scrollbar Theming + Tab Click-to-Switch Implementation Plan

> **Status**: ✅ Implemented —— 2026-10-05 full audit: documented description and code artifacts are consistent.

>

> - **Scrollbar theming**: `EditorView.apply_scrollbar_theme()`

>   (`yate/editor_view/editor.py`, called in `on_mount`) writes 5

>   `scrollbar_*` styles (track=border / thumb=fg_dim / hover / active=accent);

>   `YateApp.apply_theme()` writes the same colors to `explorer_tree`.

> - **Tab click-to-switch**: `yate/app.py` adds `TabBar(Static)` (hit region +

>   `on_mouse_down`), `render_content()` calls `YateApp.build_tabbar(width)`

>   to get `(Text, regions)`; `compose` does `yield TabBar(self, id="tabbar")`,

>   `on_mount` / `update_tabbar` are wired up.

> - Naming differences vs. this document: the planned `_apply_scrollbar_theme` is in fact the public method

>   `apply_scrollbar_theme`; `render_tabbar` is in fact the public method `build_tabbar`

>   (returns `(Text, regions)`), `TabBar.render_content` being its caller.

## Differences from Current Implementation (write-back, 2026-09-22)

- **Method naming**: the planned `EditorView._apply_scrollbar_theme()` is in fact the public method

  `EditorView.apply_scrollbar_theme()` (`yate/editor_view/editor.py`);

  it is called within `YateApp.apply_theme()` which also writes the same scrollbar colors to `explorer_tree`.

- **TabBar wiring**: `render_tabbar` is in fact

  `YateApp.build_tabbar(width) -> tuple[Text, list[tuple[int, int, int]]]`;

  `TabBar`'s (`yate/app.py`) `render_content()` calls it and stores the hit regions,

  `on_mouse_down` completes the click-to-switch.

- **Line numbers in Repository Research have drifted** (e.g. `editor.py:48`,

  `app.py:1647/1662`, etc.); rely on the current code as source of truth.

- The rest of the design (color choices, reusing `cell_len` width for hit regions, `event.stop()`) is consistent with the implementation.

## Requirements

1. **Scrollbar style diverges from theme**: `EditorView` (`ScrollView`)'s vertical scrollbar uses Textual's default colors and does not follow Catppuccin theme switching, creating a visual disconnect.

2. **Tabs cannot be clicked to switch**: currently mouse (wheel) is supported, but `#tabbar` is a plain-text `Static` with no click hit-handling, so documents cannot be switched by clicking.

## Repository Research (current-state findings)

- The only runtime dependency is `textual>=8.0`. `EditorView(ScrollView)` is at `yate/editor_view/editor.py:48`; the scrollbar is drawn automatically by the Textual framework, and there is **no `scrollbar-color` / `scrollbar-background` style** anywhere in the project.

- The theme is a process-global state: `theme.active()` returns a `Theme` dataclass (`yate/editor_view/theme.py:30`), containing `border` (separator lines), `surface`, `fg_dim`/`fg_muted`/`fg_bright`, `accent`/`accent2` and other colors suitable for scrollbars. Theme colors are written **programmatically** into `styles` within `app.apply_theme()` (`app.py:536`) and in each widget's `on_mount`, rather than via static CSS.

- `#tabbar` is a `Static` (produced at `app.py:1647`, bound at `1662`), `render_tabbar()` (`app.py:1523`) concatenates a flat Rich Text; each tab's cell width `seg_cells` is already computed but the **boundaries are discarded**, so there is no hit table.

- The document-switch entry point already exists: `_activate_doc(doc)` (`app.py:283`), called by `cycle_tab`/`close_tab` etc.

- The only mouse handling in the project is `terminal.py`'s `on_mouse_scroll_up/down`; there is **no prior `on_mouse_down` example**, but Textual's `MouseDown` event is dispatched to the widget under the cursor (no `can_focus` needed), and `event.stop()` after a hit prevents bubbling.

- Tab bar style: active tab background `t.bg` (blends with the editor), inactive tab background `t.panel`. The scrollbar appears on the right side of the editor and should share the `EditorView` color family.

## Design

### I. Scrollbar Theming

**Strategy**: follow the project's "programmatically write styles" convention — in `apply_theme()` write scrollbar colors to all `EditorView`s; at the same time `EditorView.on_mount` writes them once as a fallback (in case `apply_theme` is skipped before the widget is mounted).

**Color choices** (Catppuccin semantics):

| Scrollbar part | CSS property | Theme color | Description |
|---|---|---|---|
| Track | `scrollbar_background` | `t.border` | Very faint separator color, nearly invisible |
| Thumb | `scrollbar_color` | `t.fg_dim` | Comment gray, subtle but distinguishable |
| Thumb hover | `scrollbar_color_hover` | `t.fg_muted` | Slightly brighter |
| Thumb active | `scrollbar_color_active` | `t.accent` | Highlighted with accent color while dragging |
| Track hover | `scrollbar_background_hover` | `t.surface` | Track brightens slightly on hover |

- Keep Textual's default size (1 cell), do not set `scrollbar_size`, to avoid squeezing content in narrow terminals.

- `ExplorerTree` (`Tree`, also a `ScrollView`)'s scrollbar is themed as well, to keep the sidebar consistent with the editor; in `apply_theme` write the same to `self.explorer_tree`.

**Code locations**:

`editor_view/editor.py` — append to `EditorView.on_mount`:

```python

def on_mount(self) -> None:

    self.styles.background = theme.active().bg

    self._apply_scrollbar_theme()



def _apply_scrollbar_theme(self) -> None:

    t = theme.active()

    s = self.styles

    s.scrollbar_background = t.border

    s.scrollbar_background_hover = t.surface

    s.scrollbar_color = t.fg_dim

    s.scrollbar_color_hover = t.fg_muted

    s.scrollbar_color_active = t.accent

```

`app.py` — `apply_theme()` calls `view._apply_scrollbar_theme()` while iterating views; and writes the same colors to `self.explorer_tree` (`Tree`'s styles also support scrollbar properties).

### II. Tab Click-to-Switch

**Strategy**: do not refactor into `Button` containers (this would change the VS Code-style flat appearance), keep the `Static` rendering, and add a **hit table** + `on_mouse_down` hit detection.

**New `TabBar(Static)` class** (placed in `app.py`, at the same level as `StatusBar`, to avoid a new module):

```python

class TabBar(Static):

    """Flat VS Code-style tab bar with click-to-switch support."""



    def __init__(self, yate: YateApp, **kwargs: Any) -> None:

        super().__init__(**kwargs)

        self.yate = yate

        # [(start_cell, end_cell, doc_index), ...] for the last render

        self._regions: list[tuple[int, int, int]] = []



    def render_content(self, width: int) -> None:

        """Rebuild text and hit-test regions; called by app.update_tabbar."""

        text, regions = self.yate._build_tabbar(width)

        self._regions = regions

        self.update(text)



    def on_mouse_down(self, event: MouseDown) -> None:

        x = event.x  # cell column relative to this widget

        for start, end, doc_idx in self._regions:

            if start <= x < end:

                if doc_idx != self.yate.doc_index:

                    self.yate._activate_doc(self.yate.docs[doc_idx])

                    self.yate.ui_refresh()

                event.stop()

                return

```

**Refactor `render_tabbar` → `_build_tabbar`**: return `tuple[Text, list[tuple[int, int, int]]]`. Inside the existing loop, record each tab's `[used, used+seg_cells)` range with its `doc_index` (i.e. the loop variable `i`). Trailing padding spaces are not counted into regions.

**Wiring**:

- `compose`: `yield TabBar(self, id="tabbar")`.

- `on_mount`: `self.tabbar = self.query_one("#tabbar", TabBar)`.

- `update_tabbar`: change to `self.tabbar.render_content(self.tabbar.size.width or 80)`, background still set to `t.panel`.

- The `update_tabbar()` call in `apply_theme` stays unchanged (internally uses the new method).

**Note**: `event.x` is the cell coordinate relative to the widget's top-left; `#tabbar` is 1 cell tall, `y` is always 0, so no need to check y. `MouseDown` requires `from textual.events import MouseDown` at the top of `app.py`.

## File List

**Modified**

- `yate/app.py`: add `TabBar` class + `MouseDown` import; wire `compose`/`on_mount`/`update_tabbar`/`apply_theme`; refactor `render_tabbar` into `_build_tabbar` returning `(text, regions)`.

- `yate/editor_view/editor.py`: `EditorView` gains `_apply_scrollbar_theme`, called by `on_mount`.

- `tests/test_app_textual.py`: add pilot tests asserting tab click and scrollbar theming (optional — if pilot cannot assert styles, at least assert `doc_index` changes after a click).

## Implementation Steps

1. **Scrollbar theming** (low risk, independent)

   - `editor.py`: add `_apply_scrollbar_theme` + `on_mount` call.

   - `app.apply_theme`: while iterating views call `_apply_scrollbar_theme`, and write scrollbar colors to `explorer_tree`.

   - Manual test: switch among 4 themes, scrollbar color follows.

2. **Tab click-to-switch**

   - `app.py`: import `MouseDown`, add `TabBar` class.

   - Rename `render_tabbar` to `_build_tabbar` and return regions; `update_tabbar` calls `tabbar.render_content`.

   - `compose`/`on_mount` switch to `TabBar`.

   - Manual test: under multiple documents, click any tab to switch; clicking blank area has no effect.

3. **Tests + wrap-up**: add pilot tests; run `pyright` and `pytest` all green.

## Verification

- `.venv\Scripts\python.exe -m pyright` → 0 errors.

- `$env:PYTHONDONTWRITEBYTECODE='1'; .venv\Scripts\python.exe -m pytest tests -q` → all green.

- Manual test: under the four themes mocha / latte / frappe / macchiato, the editor and explorer scrollbar colors are coordinated; in a multi-tab environment clicking an inactive tab switches immediately, clicking the active tab has no side effect, and clicking the blank space between tabs does not trigger.

## Risks and Mitigations

- **`MouseDown` not dispatched to `Static`**: if Textual requires the widget to be focusable to receive mouse events, keep `TabBar.can_focus = False` unchanged (mouse events are independent of focus); if it still does not trigger, fall back to judging `event.target is self.tabbar` inside `YateApp.on_mouse_down`. First implement with the widget-level handler; fall back to app-level only on failure.

- **Hit region mismatch with rendered character width**: `render_tabbar` already uses `theme.cell_len` to compute display width; regions directly reuse `used`/`seg_cells`, aligned cell-by-cell with rendering, so wide characters / CJK are unaffected (icons are Nerd Font monospace characters).

- **Scrollbar CSS property names**: Textual 8.x `styles` properties are `scrollbar_background` / `scrollbar_color` and their `_hover`/`_active` variants; if a variant does not exist (older Textual lacks hover/active), use `getattr` defensively or set only the two base properties, to avoid AttributeError crashes.

- **explorer_tree not mounted during theme switch**: `apply_theme` already has an `if self.explorer_tree is not None` guard; reuse it.
