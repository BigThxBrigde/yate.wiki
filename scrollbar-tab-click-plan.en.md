# editor_view: Scrollbar Theming + Tab Click Switching Implementation Plan

> **Implementation status (verified 2026-09-22): ✅ Implemented.**
>
> - **Scrollbar theming**: `EditorView.apply_scrollbar_theme()`
>   (`yate/editor_view/editor.py`, called in `on_mount`) writes the 5
>   `scrollbar_*` styles (track=border / thumb=fg_dim / hover / active=accent);
>   `YateApp.apply_theme()` writes the same colors to `explorer_tree`.
> - **Tab click switching**: `yate/app.py` adds `TabBar(Static)` (hit regions +
>   `on_mouse_down`); `render_content()` calls `YateApp.build_tabbar(width)`
>   to obtain `(Text, regions)`; `compose` yields `TabBar(self, id="tabbar")`,
>   and `on_mount` / `update_tabbar` are already wired up.
> - Naming differences from this document: the plan's `_apply_scrollbar_theme`
>   is actually the public method `apply_scrollbar_theme`; `render_tabbar`
>   is actually the public method `build_tabbar` (returning `(Text, regions)`),
>   whose caller is `TabBar.render_content`.

## Differences from the current implementation (written back, 2026-09-22)

- **Method naming**: the plan's `EditorView._apply_scrollbar_theme()` is actually
  the public method `EditorView.apply_scrollbar_theme()` (`yate/editor_view/editor.py`);
  `YateApp.apply_theme()` calls it and writes the same scrollbar colors for `explorer_tree`.
- **TabBar wiring**: `render_tabbar` is actually
  `YateApp.build_tabbar(width) -> tuple[Text, list[tuple[int, int, int]]]`;
  `TabBar` (`yate/app.py`) `render_content()` calls it and stores the hit regions;
  `on_mouse_down` performs the click switching.
- **Line numbers in Repository Research have drifted** (e.g. `editor.py:48`,
  `app.py:1647/1662`, etc.); the current code is authoritative.
- The rest of the design (color value choices, hit regions reusing `cell_len`
  widths, `event.stop()`) matches the implementation.

## Requirements

1. **Scrollbar style does not match the theme**: `EditorView` (a `ScrollView`) vertical
   scrollbar uses Textual's default colors and does not follow the Catppuccin theme,
   creating a visual disconnect.
2. **Tabs cannot be clicked to switch**: mouse input is currently supported (wheel),
   but `#tabbar` is a plain text `Static` with no click hit handling, so documents
   cannot be switched by clicking.

## Repository Research (current findings)

- The only runtime dependency is `textual>=8.0`. `EditorView(ScrollView)` is at
  `yate/editor_view/editor.py:48`; scrollbars are drawn automatically by the Textual
  framework, and the project contains **no `scrollbar-color` / `scrollbar-background` styles**.
- Theme is process-global state: `theme.active()` returns a `Theme` dataclass
  (`yate/editor_view/theme.py:30`) with `border` (separators), `surface`,
  `fg_dim`/`fg_muted`/`fg_bright`, `accent`/`accent2`, and other colors suitable for
  scrollbars. Theme colors are written **programmatically** into `styles` in
  `app.apply_theme()` (`app.py:536`) and in each widget's `on_mount`, not via static CSS.
- `#tabbar` is a `Static` (produced at `app.py:1647`, bound at `1662`);
  `render_tabbar()` (`app.py:1523`) assembles flat Rich Text; each tab's cell width
  `seg_cells` is computed but **the boundaries are discarded** — there is no hit table.
- The document switching entry point already exists: `_activate_doc(doc)` (`app.py:283`);
  `cycle_tab`/`close_tab` etc. all call it.
- The only mouse handling in the project is `terminal.py`'s `on_mouse_scroll_up/down`;
  there is **no `on_mouse_down` precedent**, but Textual's `MouseDown` event is dispatched
  to the widget under the cursor (no `can_focus` required); after a hit, `event.stop()`
  prevents bubbling.
- Tab bar styling: active tab background `t.bg` (blends with the editor), inactive tab
  background `t.panel`. The scrollbar appears at the editor's right edge and should share
  the `EditorView` color scheme.

## Design

### 1. Scrollbar theming

**Strategy**: follow the project's "programmatic styles" convention — write scrollbar
colors to all `EditorView` instances in `apply_theme()`; also write them once as a
fallback in `EditorView.on_mount` (in case `apply_theme` is skipped when the widget
is not yet mounted).

**Color choices** (Catppuccin semantic):

| Scrollbar part | CSS property | Theme color | Notes |
|---|---|---|---|
| Track | `scrollbar_background` | `t.border` | Very light separator color, nearly invisible |
| Thumb | `scrollbar_color` | `t.fg_dim` | Comment gray, subtle but discernible |
| Thumb hover | `scrollbar_color_hover` | `t.fg_muted` | Slightly brighter |
| Thumb active | `scrollbar_color_active` | `t.accent` | Highlights to accent while dragging |
| Track hover | `scrollbar_background_hover` | `t.surface` | Track brightens slightly on hover |

- Keep Textual's default size (1 cell); do not set `scrollbar_size`, to avoid squeezing
  content on narrow terminals.
- `ExplorerTree` (`Tree`, also a `ScrollView`) scrollbars are themed as well, keeping the
  sidebar consistent with the editor; in `apply_theme`, write the same to `self.explorer_tree`.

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

`app.py` — `apply_theme()` calls `view._apply_scrollbar_theme()` while iterating over
views; and writes the same colors to `self.explorer_tree` (`Tree`'s styles support the
scrollbar properties as well).

### 2. Tab click switching

**Strategy**: do not refactor into a `Button` container (it would change the flat
VS Code-style look); keep `Static` rendering and add a **hit table** +
`on_mouse_down` hit testing.

**New `TabBar(Static)` class** (in `app.py`, at the same level as `StatusBar`, avoiding
a new module):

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

**Refactor `render_tabbar` → `_build_tabbar`**: return `tuple[Text, list[tuple[int, int, int]]]`.
In the existing loop, record each tab's `[used, used+seg_cells)` region and its
`doc_index` (the loop variable `i`). Trailing space padding is not included in regions.

**Wiring**:
- `compose`: `yield TabBar(self, id="tabbar")`.
- `on_mount`: `self.tabbar = self.query_one("#tabbar", TabBar)`.
- `update_tabbar`: change to `self.tabbar.render_content(self.tabbar.size.width or 80)`;
  the background is still set to `t.panel`.
- The `update_tabbar()` call in `apply_theme` stays unchanged (it goes through the new
  method internally).

**Note**: `event.x` is a cell coordinate relative to the widget's top-left corner;
`#tabbar` is 1 high, so `y` is always 0 and need not be checked. `MouseDown` requires
`from textual.events import MouseDown` at the top of `app.py`.

## File list

**Modified**
- `yate/app.py`: new `TabBar` class + `MouseDown` import; wiring in
  `compose`/`on_mount`/`update_tabbar`/`apply_theme`; `render_tabbar` refactored into
  `_build_tabbar` returning `(text, regions)`.
- `yate/editor_view/editor.py`: `EditorView` gains `_apply_scrollbar_theme`, called
  from `on_mount`.
- `tests/test_app_textual.py`: new pilot tests asserting tab click and scrollbar theme
  (optional; if pilot cannot assert styles easily, at least assert that `doc_index`
  changes after a click).

## Implementation steps

1. **Scrollbar theming** (low risk, independent)
   - Add `_apply_scrollbar_theme` + `on_mount` call in `editor.py`.
   - In `app.apply_theme`, call `_apply_scrollbar_theme` while iterating views, and
     write scrollbar colors for `explorer_tree`.
   - Manual test: switch between the 4 themes; scrollbar colors follow.
2. **Tab click switching**
   - Import `MouseDown` in `app.py`, add the `TabBar` class.
   - Rename `render_tabbar` to `_build_tabbar` and return regions; `update_tabbar`
     calls `tabbar.render_content`.
   - Switch `compose`/`on_mount` to `TabBar`.
   - Manual test: with multiple documents, clicking any tab switches; clicking blank
     space does nothing.
3. **Tests + wrap-up**: add pilot tests; run `pyright` and `pytest` all green.

## Validation

- `.venv\Scripts\python.exe -m pyright` → 0 errors.
- `$env:PYTHONDONTWRITEBYTECODE='1'; .venv\Scripts\python.exe -m pytest tests -q` → all green.
- Manual test: under mocha / latte / frappe / macchiato, editor and explorer scrollbar
  colors are coordinated; in a multi-tab session, clicking an inactive tab switches
  immediately, clicking the active tab has no side effects, and clicking blank space
  between tabs does not trigger.

## Risks and mitigations

- **`MouseDown` not dispatched to `Static`**: if Textual requires focusability for mouse
  events, keep `TabBar.can_focus = False` unchanged (mouse events are independent of
  focus); if still not triggered, check `event.target is self.tabbar` in
  `YateApp.on_mouse_down` instead. Implement at the widget level first, falling back
  to app level if it fails.
- **Hit regions inconsistent with rendered character widths**: `render_tabbar` already
  uses `theme.cell_len` to compute display widths; regions directly reuse
  `used`/`seg_cells`, aligned cell-by-cell with the render, so wide characters/CJK are
  unaffected (the icon is a Nerd Font single-width character).
- **Scrollbar CSS property names**: Textual 8.x `styles` properties are
  `scrollbar_background` / `scrollbar_color` and their `_hover`/`_active` variants; if
  a variant does not exist (older Textual lacks hover/active), use a defensive
  `getattr` or set only the two base properties, avoiding an AttributeError crash.
- **explorer_tree not mounted during theme switch**: `apply_theme` already has the
  `if self.explorer_tree is not None` guard; reuse it.
