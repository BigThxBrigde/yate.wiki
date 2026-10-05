# editor_view: Scrollbar Theming + Tab Click-Switching Implementation Plan



> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: document self-description is consistent with code artifacts.

>

> - **Scrollbar theming**: `EditorView.apply_scrollbar_theme()`

>   (`yate/editor_view/editor.py`, called in `on_mount`) writes 5

>   `scrollbar_*` styles (track=border / thumb=fg_dim / hover / active=accent);

>   `YateApp.apply_theme()` writes the same colors to `explorer_tree`.

> - **Tab click-switching**: `yate/app.py` adds `TabBar(Static)` (hit-test region +

>   `on_mouse_down`), `render_content()` calls `YateApp.build_tabbar(width)`

>   to obtain `(Text, regions)`; `compose` contains `yield TabBar(self, id="tabbar")`,

>   `on_mount` / `update_tabbar` are wired up.

> - Naming differences from this document: the planned `_apply_scrollbar_theme` is

>   actually the public method `apply_scrollbar_theme`; `render_tabbar` is actually

>   the public method `build_tabbar` (returns `(Text, regions)`), with

>   `TabBar.render_content` as its caller.



## Differences from Current Implementation (write-back, 2026-09-22)



- **Method naming**: the planned `EditorView._apply_scrollbar_theme()` is actually the public method

  `EditorView.apply_scrollbar_theme()` (`yate/editor_view/editor.py`);

  `YateApp.apply_theme()` calls it and writes the same scrollbar colors to `explorer_tree`.

- **TabBar wiring**: `render_tabbar` is actually

  `YateApp.build_tabbar(width) -> tuple[Text, list[tuple[int, int, int]]]`;

  `TabBar` (`yate/app.py`)'s `render_content()` calls it and saves the hit-test regions,

  `on_mouse_down` completes the click-switching.

- **Line numbers in Repository Research have drifted** (e.g. `editor.py:48`,

  `app.py:1647/1662`, etc.); defer to the current code.

- The rest of the design (color choices, hit-test region reuse of `cell_len` width, `event.stop()`) is consistent with the implementation.



## Requirements



1. **Scrollbar style does not match theme**: `EditorView` (`ScrollView`)'s vertical scrollbar uses Textual's default colors and does not switch with the Catppuccin theme, creating visual incoherence.

2. **Tabs cannot be clicked to switch**: currently mouse support (wheel) exists, but `#tabbar` is a plain-text `Static` with no hit-test handling, so documents cannot be switched by clicking.



## Repository Research (current-state findings)



- The only runtime dependency is `textual>=8.0`. `EditorView(ScrollView)` is at `yate/editor_view/editor.py:48`; the scrollbar is drawn automatically by the Textual framework, and there is **no `scrollbar-color` / `scrollbar-background` style** anywhere in the project.

- The theme is process-global state: `theme.active()` returns a `Theme` dataclass (`yate/editor_view/theme.py:30`) containing `border` (divider line), `surface`, `fg_dim`/`fg_muted`/`fg_bright`, `accent`/`accent2`, etc. — color values well-suited for scrollbars. Theme colors are written to `styles` **programmatically** in `app.apply_theme()` (`app.py:536`) and in each widget's `on_mount`, rather than via static CSS.

- `#tabbar` is a `Static` (`app.py:1647` produces it, `1662` binds it), `render_tabbar()` (`app.py:1523`) assembles flat Rich Text; each tab's cell width `seg_cells` is already computed but the **boundaries are discarded** — there is no hit-test table.

- A document-switching entry point already exists: `_activate_doc(doc)` (`app.py:283`), called by `cycle_tab`/`close_tab` and others.

- The only mouse handling in the project is `terminal.py`'s `on_mouse_scroll_up/down`; there is **no precedent for `on_mouse_down`**, but Textual's `MouseDown` event is dispatched to the widget under the cursor (no `can_focus` required) — after a hit, `event.stop()` prevents bubbling.

- Tab bar styling: active tab background `t.bg` (blends with the editor), inactive tab background `t.panel`. The scrollbar appears on the right side of the editor and should share the same color family as `EditorView`.



## Design



### I. Scrollbar Theming



**Strategy**: follow the project convention of "writing styles programmatically" — in `apply_theme()` write scrollbar colors to all `EditorView`s; meanwhile `EditorView.on_mount` writes them once as a fallback (to prevent `apply_theme` from being skipped when the widget is not yet mounted).



**Color choices** (Catppuccin semantics):



| Scrollbar part | CSS property | Theme color | Notes |
|---|---|---|---|
| Track | `scrollbar_background` | `t.border` | Very faint divider color, nearly invisible |
| Thumb | `scrollbar_color` | `t.fg_dim` | Comment gray, subtle yet distinguishable |
| Thumb hover | `scrollbar_color_hover` | `t.fg_muted` | Slightly brighter |
| Thumb active | `scrollbar_color_active` | `t.accent` | Highlighted to accent color while dragging |
| Track hover | `scrollbar_background_hover` | `t.surface` | Track brightens slightly on hover |



- Keep Textual's default size (1 cell), do not set `scrollbar_size`, to avoid squeezing content in narrow terminals.

- The scrollbar of `ExplorerTree` (`Tree`, also a `ScrollView`) is themed together to keep the sidebar consistent with the editor; write the same colors to `self.explorer_tree` in `apply_theme`.



**Code location**:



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



### II. Tab Click-Switching



**Strategy**: do not refactor into `Button` containers (that would change the flat VS Code-style appearance); keep the `Static` rendering and add a **hit-test table** + `on_mouse_down` hit detection.



**Add `TabBar(Static)` class** (placed in `app.py`, at the same level as `StatusBar`, to avoid a new module):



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



**Refactor `render_tabbar` → `_build_tabbar`**: return `tuple[Text, list[tuple[int, int, int]]]`. In the existing loop, record each tab's `[used, used+seg_cells)` range along with `doc_index` (the loop variable `i`). Trailing space padding is not counted in regions.



**Wiring**:

- `compose`: `yield TabBar(self, id="tabbar")`.

- `on_mount`: `self.tabbar = self.query_one("#tabbar", TabBar)`.

- `update_tabbar`: change to `self.tabbar.render_content(self.tabbar.size.width or 80)`, background still set to `t.panel`.

- The `update_tabbar()` call in `apply_theme` stays unchanged (internally uses the new method).



**Note**: `event.x` is the cell coordinate relative to the widget's top-left corner; `#tabbar` is 1 high, so `y` is always 0 and need not be checked. `MouseDown` requires `from textual.events import MouseDown` at the top of `app.py`.



## File List



**Modified**

- `yate/app.py`: add `TabBar` class + `MouseDown` import; wire up `compose`/`on_mount`/`update_tabbar`/`apply_theme`; refactor `render_tabbar` into `_build_tabbar` returning `(text, regions)`.

- `yate/editor_view/editor.py`: `EditorView` adds `_apply_scrollbar_theme`, called in `on_mount`.

- `tests/test_app_textual.py`: add pilot tests asserting tab clicks and scrollbar theming (optional — if pilot cannot easily assert styles, at least assert `doc_index` changes after a click).



## Implementation Steps



1. **Scrollbar theming** (low risk, independent)

   - `editor.py`: add `_apply_scrollbar_theme` + `on_mount` call.

   - `app.apply_theme`: call `_apply_scrollbar_theme` while iterating views, and write scrollbar colors to `explorer_tree`.

   - Manual test: switch among 4 themes, scrollbar color follows.

2. **Tab click-switching**

   - `app.py`: import `MouseDown`, add `TabBar` class.

   - Rename `render_tabbar` to `_build_tabbar` and return regions; `update_tabbar` calls `tabbar.render_content`.

   - `compose`/`on_mount` switch to using `TabBar`.

   - Manual test: in a multi-document setup, click any tab to switch; clicking blank area has no effect.

3. **Tests + wrap-up**: add pilot tests; run `pyright` and `pytest` all green.



## Verification



- `.venv\Scripts\python.exe -m pyright` → 0 errors.

- `$env:PYTHONDONTWRITEBYTECODE='1'; .venv\Scripts\python.exe -m pytest tests -q` → all green.

- Manual test: under the four themes mocha / latte / frappe / macchiato, the editor and explorer scrollbar colors are harmonized; in a multi-tab environment, clicking a non-active tab switches immediately, clicking the active tab has no side effect, and clicking the blank space between tabs does not trigger anything.



## Risks and Mitigations



- **`MouseDown` not dispatched to `Static`**: if Textual requires the widget to be focusable to receive mouse events, keep `TabBar.can_focus = False` unchanged (mouse events are independent of focus); if it still does not trigger, instead check `event.target is self.tabbar` in `YateApp.on_mouse_down`. Implement at the widget level first; fall back to the app level only if it fails.

- **Hit-test regions inconsistent with rendered character width**: `render_tabbar` already uses `theme.cell_len` to compute display width; regions directly reuse `used`/`seg_cells`, aligning cell-by-cell with rendering, so wide characters/CJK are unaffected (icons are Nerd Font monospace characters).

- **Scrollbar CSS property names**: Textual 8.x `styles` properties are `scrollbar_background` / `scrollbar_color` and their `_hover`/`_active` variants; if a variant does not exist (older Textual lacks hover/active), use `getattr` defensively or only set the two basic ones, to avoid an AttributeError crash.

- **explorer_tree not mounted during theme switch**: `apply_theme` already has an `if self.explorer_tree is not None` guard — just reuse it.
