# which-key UI redesign plan-b: L2 panel UI redesign + L4 layout migration + bug fix

wave-1 (runs in parallel with plan-a, files do not overlap). Self-contained task brief.

## Input (research findings)

- Current renderer

  [yate/editor_view/whichkey.py](../../yate/editor_view/whichkey.py) 47-78

  Lines: header written to the first content row (`bold {t.accent2}`), single column `key.ljust(12) + desc`,

  `MAX_ROWS=12` truncation + overflow hint `… N more — F1 for the full map`, R13

  self-owned theme (`on_mount` calls `theme.attach(self, self._repaint)`).

- Current tcss

  [yate/resources/which-key.tcss](../../yate/resources/which-key.tcss):

  `display: none; height: auto; max-height: 14; padding: 0 1; background: $panel; border-top: solid $accent;`

  —— bottom-bar form.

- Current layout

  [yate/editor.py:484-489](../../yate/editor.py) `compose()` yields the panel into

  `#bottom` (fixed 2 rows), sharing the container with statusbar / prompt as three children.

- Root cause of the old layout: [yate/resources/app.tcss](../../yate/resources/app.tcss) line

  9 `#bottom { height: 2; }` locks `#bottom` to 2 rows; the panel's `height: auto`

  is squeezed to a 0~1 row visible region, where the first text line (header / `vim`) is shown alone — **which is the "always shows VIM, no other info" the user sees** — the fix is layout migration, no longer relying on container

  squeezing.

- Textual 8.2.8 capability facts (verified):

  - `border_title` is a `Widget` attribute; tcss supports `title-color` /

    `title-text-style` / `border-title-align`;

  - absolutely positioned children are reset to the container origin by `WidgetPlacement.apply_absolute`

    (`textual/layout.py:135-143` + `_arrange.py:120`); the parent container's

    `align-*` has no effect on them; CSS has no calc, no `pointer-events: none`, and percentage

    offsets relative to parent width push the auto-width box out of bounds — the only viable path is a Python

    `_place()`: after layout via `call_after_refresh`, measure `self.region` and

    `self.parent.region`, then write back `styles.offset`;

  - `on_resize` fires when its own `region` or `container_size` changes, and can re-anchor on window

    / sidebar open-close;

  - a child referencing a layer name not declared in the parent's `layers` can still mount but its ordering is unreliable; the parent

    `#editor-col` should explicitly add the `whichkey` layer (above `lsp-popup`);

  - theme variable mapping

    [yate/editor_view/themes.py:535+](../../yate/editor_view/themes.py)

    `to_textual_theme`: `$primary`=yate accent2 (mauve),

    `$secondary`=yate accent (blue), `$success`=green, `$accent`=orange,

    `$panel` all present; using these variables in tcss makes colors follow `:set theme`.

- R11 guard `UI_FROZEN_FILES` already includes `flows/whichkey_flows.py` →

  `yate.editor_view`, `yate.editor_view.whichkey` (already landed; plan-c adds no more).

- R9 guard: the `#which-key` widget id is passed by Editor at compose time

  ([editor.py:162](../../yate/editor.py)); moving the container does not change the id.

- R10 guard: the panel takes no focus and consumes no key events (existing `Static.can_focus=False` default),

  unchanged after the form migration.

- R13 guard: the component owns its theme via `theme.attach` + `theme.active()` dual path; this plan's

  tcss theme variables + Python text repaint coexist, same strategy as statusbar.

- Existing panel tests [tests/test_whichkey_panel.py](../../yate/tests/test_whichkey_panel.py)

  7 cases (`test_show_entries_renders_header_and_grid` /

  `test_clear_hides_panel` / `test_entries_over_max_rows_truncate_with_hint` /

  `test_empty_entries_with_header_keeps_header` /

  `test_theme_change_repaints_panel` / `test_panel_never_consumes_key_events`)

  whose `_Host(App[None])` directly `yield self.panel` — after switching to absolute layout,

  Textual 8.2.8 requires the container to declare `layers: default whichkey` to guarantee layer ordering.

## Goals

1. Change the panel into a right-edge floating rounded-border panel:

   - absolutely positioned within `#editor-col`, horizontally flush to the right edge (1 column margin), vertically centered

     (lower bound y ≥ 2 so as not to cover tabbar/breadcrumbs);

   - `border: round $secondary` (= yate accent blue), background `$panel`;

   - embed `border_title` at top: current chord (`2d` / `di` / `ctrl+w`) / pinned state

     `keymaps.name`, `title-color: $primary` (= yate accent2) bold;

   - the content area no longer draws the header row (migrated out to `border_title`);

   - single-column entries: key column width adapts to content (`max(len(keys)) + 2`), key label `theme.green`,

     description `theme.fg_bright`;

   - pinned group rows render as `▸ <category>` (accent2 bold), still not counted toward

     the `MAX_ROWS` quota (keeping the current behavior);

   - overflow row retained (`… N more — F1 for the full map`).

2. Layout migration: `yate/editor.py` `compose()` moves `yield self.which_key_panel`

   from the `#bottom` Vertical into the `#editor-col` Vertical, next to `pane_host`;

   `yate/resources/app.tcss` `#editor-col` line becomes `layers: default lsp-popup whichkey`;

   id `#which-key` unchanged (R9 satisfied in tandem).

3. Structurally fix "always shows VIM": the panel no longer crowds `#bottom`; the panel height is determined by content

   (`MAX_ROWS` + header + overflow), decoupled from statusbar/prompt.

4. R10 guard retained: still hidden via `display: none`, consumes no keys / focus.

5. Test rework: `_Host` wraps a container declaring `layers: default whichkey`; the 7 existing

   cases' header assertions migrate to `border_title`; add 3 new cases (positioning / hiding /

   border_title cleared).

## Non-goals

- Do not change the data API shape of `show_entries` / `clear` / `ChordEntry` (plan-c can still

  drive the panel through them); do not change `WhichKeyFlows` (only plan-c injects the `which_key

  _enabled` predicate).

- No scrollable panel (keep `MAX_ROWS` truncation + overflow hint).

- Do not change F9 toggle behavior (action binding and `toggle_whichkey` stay in place; plan-c lands

  the disable short-circuit).

- Do not introduce `pointer-events: none` (Textual 8.2.8 has no such attribute, **the panel has no

  mouse-handling logic**, and is itself `can_focus=False`).

- Do not add new R11 `UI_FROZEN_FILES` entries (this plan introduces no new

  `flows/* → editor_view/*` imports; existing frozen entries continue to cover).

- No visual differentiation beyond theme colors (rounded border, background, key text computed from content).

- Do not persist panel position (position is entirely derived from `_place()`).

## Exclusive file list

| File | Action |
|---|---|
| `yate/editor_view/whichkey.py` | Rewrite: remove `GRID_KEY_WIDTH`, keep `MAX_ROWS`; `show_entries` writes header into `self.border_title`; add `_place()` and `on_resize`; single column + adaptive key width; `clear()` clears `border_title` |
| `yate/resources/which-key.tcss` | Rewrite: absolute + `layer: whichkey` + rounded border + `title-color`/`title-text-style`/`border-title-align`; remove `border-top: solid $accent` |
| `yate/resources/app.tcss` | `#editor-col` line adds `whichkey` layer (R9 in tandem) |
| `yate/editor.py` | `compose()` moves `which_key_panel` yield from `#bottom` into `#editor-col` (id unchanged) |
| `tests/test_whichkey_panel.py` | `_Host` wraps container declaring `layers: default whichkey`; header assertions migrated; add positioning case |

## Detailed changes

### 1. [editor_view/whichkey.py](../../yate/editor_view/whichkey.py) — Rewrite

Module docstring updated (keep R13 / R10 / R9 wording, add UI form notes):

```python

"""The which-key panel: a floating right-edge box with self-owned theme.



The widget paints whatever the L3 flow module pushes into it via

:meth:`WhichKeyPanel.show_entries` -- a pending chord header plus the

single-column list of next-key candidates -- and hides itself again on

:meth:`WhichKeyPanel.clear`.  It holds no keymap and computes no

candidates: data flow belongs to the flow module.



Visual contract:



- absolute positioned, anchored to the right edge of its parent

  (#editor-col) via :meth:`_place` (Textual 8.2.8 cannot reach the right

  edge with CSS alone -- ``apply_absolute`` resets to the container

  origin and ``align-*`` does not apply to absolute children);

- rounded border with a theme-tinted ``border_title`` carrying the

  current chord / keymap name; theme variables come from

  :mod:`yate.editor_view.themes`;

- single-column entries with a content-adaptive key column; pinned

  category rows render as ``▸ <name>``.



Ownership notes:



- Theme (R13): the widget attaches to :mod:`yate.editor_view.theme` on

  mount and repaints itself on every broadcast; the bundled stylesheet

  only carries structure and theme-variable colours, key-label and

  description colours still come from ``theme.active()``.

- Keys (R10): the panel never takes focus and never stops a key event,

  so presses keep flowing to the focused widget underneath.

- Layout id (R9): the ``#which-key`` widget id is assigned by the

  ``Editor`` at compose time, not by this module.

"""





from __future__ import annotations





from collections.abc import Sequence

from dataclasses import dataclass

from typing import Any, override





from rich.text import Text

from textual.widgets import Static





from yate.paths import load_tcss





from yate.editor_view import theme






#: One row of the which-key grid: a display key label and its description.

@dataclass(frozen=True)

class ChordEntry:

    key: str        # display label, e.g. "dd" or "<ctrl-d>"

    desc: str       # short description

    category: str = ""  # group header in pinned-sheet mode






#: Maximum rendered rows before the overflow hint line kicks in.

MAX_ROWS: int = 12






#: Default horizontal gap between the panel's right edge and the parent's

#: right edge (one cell keeps the border off the parent's frame).

_RIGHT_MARGIN_CELLS: int = 1






#: Minimum vertical offset so the panel never overlaps the tabbar /

#: breadcrumbs strip at the top of the editor column (1 row tabbar + 1

#: row breadcrumbs).

_TOP_GUARD_CELLS: int = 2






class WhichKeyPanel(Static):

    """The which-key popup: pending chord header plus single-column grid.



    Pure renderer: :meth:`show_entries` receives precomputed entries

    from the L3 flow module and paints a single-column list; the chord

    header is rendered into :attr:`border_title` so the content area

    only carries the rows.  :meth:`clear` blanks the title and the

    content and hides the panel.  The widget never takes focus and

    never consumes key events (R10).

    """



    DEFAULT_CSS = load_tcss("which-key.tcss")



    #: Unsubscribe hook from :func:`yate.editor_view.theme.attach`;

    #: ``None`` while not mounted.

    _theme_unsubscribe: theme.Unsubscribe | None = None



    def __init__(self, **kwargs: Any) -> None:

        super().__init__("", **kwargs)

        # Last pushed data, retained so a theme broadcast can repaint it.

        self._header: str = ""

        self._entries: Sequence[ChordEntry] = ()



    @override

    def on_mount(self) -> None:

        """Join the theme broadcast, start hidden, and re-anchor."""

        theme.attach(self, self._repaint)

        self.display = False

        # First place run -- measure regions once the widget has one.

        self.call_after_refresh(self._place)



    @override

    def on_unmount(self) -> None:

        """Detach from the theme broadcast."""

        theme.detach(self)



    @override

    def on_resize(self) -> None:

        """Re-anchor when our size or the container size changes."""

        self._place()



    def show_entries(

        self, header: str, entries: Sequence[ChordEntry]

    ) -> None:

        """Render *entries* under *header* (border title) and reveal."""

        self._header = header

        self._entries = tuple(entries)

        self.border_title = header

        self._repaint()

        self.display = True

        # The container may have just resized to fit the new content.

        self.call_after_refresh(self._place)



    def clear(self) -> None:

        """Drop the pushed data, blank content + title and hide."""

        self._header = ""

        self._entries = ()

        self.border_title = ""

        self.update("")

        self.display = False



    def _place(self) -> None:

        """Anchor the panel to the right edge, vertically centered.



        Textual 8.2.8 places absolute children at the container origin

        and ignores parent ``align-*`` for them -- right anchoring

        therefore requires us to compute the offset from

        ``self.parent.region.size`` and write it back.  The top guard

        keeps the panel out of the tabbar / breadcrumbs strip.

        """

        parent = self.parent

        if parent is None or self.display is False:

            return

        parent_size = parent.region.size

        if parent_size.width <= 0 or parent_size.height <= 0:

            return

        own_size = self.region.size

        if own_size.width <= 0 or own_size.height <= 0:

            return

        x = max(0, parent_size.width - own_size.width - _RIGHT_MARGIN_CELLS)

        y = max(

            _TOP_GUARD_CELLS,

            (parent_size.height - own_size.height) // 2,

        )

        # Idempotent write -- on_resize can fire repeatedly.

        self.styles.offset = (x, y)



    def _repaint(self) -> None:

        """Rebuild the panel text from the last pushed data (theme-aware).



        Entries are grouped by ``category`` in first-seen order; an empty

        category renders its rows without a group header.  At most

        :data:`MAX_ROWS` rows are drawn -- the rest collapse into one

        muted hint pointing at the full reference (F1).  The chord

        header is rendered as the ``border_title`` and is NOT drawn

        inside the content area.

        """

        t = theme.active()

        text = Text()

        groups: dict[str, list[ChordEntry]] = {}

        for entry in self._entries:

            groups.setdefault(entry.category, []).append(entry)



        shown = 0

        if self._entries:

            # Adaptive key-column width (longest key + 2 cell padding).

            max_key = max(len(entry.key) for entry in self._entries)

            key_width = max_key + 2

            for category, entries in groups.items():

                room = MAX_ROWS - shown

                if room <= 0:

                    break

                visible = entries[:room]

                if category and visible:

                    text.append("\u25B8 ", style="")  # ▸

                    text.append(category, style=f"bold {t.accent2}")

                    text.append("\n")

                for entry in visible:

                    text.append(

                        entry.key.ljust(key_width), style=t.green

                    )

                    text.append(entry.desc, style=t.fg_bright)

                    text.append("\n")

                shown += len(visible)



        overflow = len(self._entries) - shown

        if overflow > 0:

            text.append(

                f"\N{HORIZONTAL ELLIPSIS} {overflow} more "

                "\N{EM DASH} F1 for the full map",

                style=t.fg_muted,

            )

            text.append("\n")

        self.update(text)

```

Key change list (line numbers refer to the rewritten code):

- `:32` remove `GRID_KEY_WIDTH`;

- `:32-42` add `_RIGHT_MARGIN_CELLS` / `_TOP_GUARD_CELLS` constants;

- `:79-84` `show_entries` writes `self.border_title`; at the end `call_after_refresh(self._place)`;

- `:86-93` `clear` clears `border_title`;

- `:95-119` add `_place`: parent size + own size → offset; when `display is False`

  or size 0, return early; `on_resize` and `on_mount` each trigger once;

- `:121-159` `_repaint`: no longer renders header at the top (migrated to `border_title`);

  adaptive key width `max(len(keys)) + 2`; pinned group row `▸ <category>`;

  overflow retained; empty entries render no group / overflow (only `border_title` visible).

### 2. [which-key.tcss](../../yate/resources/which-key.tcss) — Rewrite

```css

/* WhichKeyPanel self-owned stylesheet. The widget id (#which-key) is

   assigned by the Editor at compose time (R9) -- the widget is mounted

   inside #editor-col which declares the matching layer name. The

   anchor is computed by Python (Textual 8.2.8 cannot right-anchor an

   absolute child via CSS alone, see editor_view/whichkey.py::_place). */

WhichKeyPanel {

    display: none;

    position: absolute;

    layer: whichkey;

    width: auto;

    max-width: 48;

    height: auto;

    max-height: 100%;

    padding: 0 1;

    background: $panel;

    border: round $secondary;

    title-color: $primary;

    title-text-style: bold;

    border-title-align: left;

}

```

### 3. [app.tcss](../../yate/resources/app.tcss) — `#editor-col` adds layer

```diff

 #editor-col {

     width: 1fr;

     height: 1fr;

-    layers: default lsp-popup;

+    layers: default lsp-popup whichkey;

 }

```

### 4. [editor.py](../../yate/editor.py) — `compose()` migration

`:477-489` compose section adjusted (line numbers refer to current code):

```diff

         with Horizontal(id="body"):

             with self.sidebar:

                 yield self.sidebar_head

                 yield self.explorer_tree

             with self.editor_col:

                 yield self.tabbar

                 yield self.breadcrumbs

                 yield self.pane_host

-                yield self.which_key_panel

+                # The which-key panel is absolutely positioned inside

+                # #editor-col (see resources/which-key.tcss).  Yielding

+                # here keeps it on the layer above pane_host while

+                # #bottom (statusbar / prompt) no longer competes for

+                # vertical space (bug fix for "always shows VIM").

         # Both live in one docked container so the terminal always sits

         # directly above the status/prompt strip (VS Code layout).

         with Vertical(id="bottom-dock"):

             yield self.terminal_panel

             with Vertical(id="bottom"):

-                yield self.which_key_panel

                 yield self.status_bar

                 yield self.prompt_bar

```

> `ed.which_key_panel` is still constructed at `:162` (`WhichKeyPanel(id="which-key")`),

> `id="which-key"` unchanged (R9 satisfied in tandem).

> `#bottom { height: 2 }` is left unchanged (statusbar + prompt still occupy 2 rows); after the panel moves out

> of `#bottom` it is no longer squeezed to 2 rows, and the bug disappears structurally.

### 5. [tests/test_whichkey_panel.py](../../yate/tests/test_whichkey_panel.py) — Rework + additions

```python

"""Runtime tests for the which-key panel (WhichKeyKeyPanel renderer).



Pilot-driven (headless Textual): a minimal host app mounts the panel in

a container that declares the ``whichkey`` layer (Textual 8.2.8

guarantees layer ordering only when the parent declares the name),

the tests push entries through ``show_entries`` / ``clear`` and assert

on the border-title / on the rendered text, the truncation, the theme

repaint path (R13) and the R10 guarantee that the panel never consumes

a key event.



Layout note (Lightweight-test anchor): the panel is absolute-positioned

inside a parent of known size; ``on_resize`` re-anchors it, the tests

let the layout settle before checking the offset.

"""



# (imports unchanged; _KeyProbe unchanged)





class _LayerHost(App[None]):

    """Minimal host: a parent container declaring the whichkey layer.



    The container is sized explicitly so ``on_resize`` has settled

    before the tests assert on ``styles.offset``.  The panel is yielded

    inside the container, exactly like ``Editor.compose`` does in

    production.

    """



    DEFAULT_CSS = """

    Screen { layout: vertical; }

    _LayerBox { width: 80; height: 24; layers: default whichkey; }

    WhichKeyPanel { layer: whichkey; }

    """



    def __init__(self) -> None:

        super().__init__()

        self.panel = WhichKeyPanel()

        self.probe = _KeyProbe()



    @override

    def compose(self) -> ComposeResult:

        with Vertical(id="layer-box", classes="layer-box"):

            yield self.panel

            yield self.probe

```

> At the top of the module, `from textual.containers import Vertical` must be newly imported.

7 existing cases rework notes:

| Case | Rework |
|---|---|
| `test_show_entries_renders_header_and_grid` | header assertion changed to `panel.border_title == "2d"`; entry assertion changed to `panel.contains("dd")` / `panel.contains("Delete line")` / `panel.contains("{motion}")`; `panel.display is True`; add assertion that `panel.styles.offset` falls in the `[0, panel.parent.region.width)` range |
| `test_clear_hides_panel` | add `panel.border_title == ""` |
| `test_entries_over_max_rows_truncate_with_hint` | unchanged (rendered text keeps the same semantics) |
| `test_empty_entries_with_header_keeps_header` | header assertion changed to `panel.border_title == '"'`; `text.strip() == ""` (content area blank, header in border_title) |
| `test_theme_change_repaints_panel` | header assertion changed to `panel.border_title == "2d"`; keep `display is True` |
| `test_panel_never_consumes_key_events` | unchanged (R10 still passes) |
| (new) `test_panel_anchors_right_edge_when_shown` | see below |
| (new) `test_panel_offsets_reset_to_origin_when_hidden` | see below |
| (new) `test_clear_blanks_border_title` | see below |

Add 3 new cases:

```python

def test_panel_anchors_right_edge_when_shown() -> None:

    """show_entries places the panel on the parent's right edge."""



    async def scenario() -> None:

        host = _LayerHost()

        async with host.run_test(size=(80, 24)):

            host.panel.show_entries(

                "2d",

                [

                    ChordEntry("dd", "Delete line"),

                    ChordEntry("{motion}", "Delete over motion"),

                ],

            )

            await host.pilot.pause()

            await host.panel.call_after_refresh(lambda: None)  # wait

            parent_width = host.panel.parent.region.width

            own_width = host.panel.region.width

            # right edge of the panel == parent right edge - margin

            offset_x, _ = host.panel.styles.offset

            assert offset_x == parent_width - own_width - 1

            assert host.panel.border_title == "2d"



    asyncio.run(scenario())





def test_panel_offsets_reset_to_origin_when_hidden() -> None:

    """While hidden, the offset write is skipped (no spurious offset)."""



    async def scenario() -> None:

        host = _LayerHost()

        async with host.run_test(size=(80, 24)):

            host.panel.clear()

            await host.pilot.pause()

            assert host.panel.display is False

            # When hidden, _place early-returns: offset stays at the

            # CSS default (0, 0) -- nothing pinned against the right

            # edge while invisible.

            offset_x, offset_y = host.panel.styles.offset

            assert (offset_x, offset_y) == (0, 0)



    asyncio.run(scenario())





def test_clear_blanks_border_title() -> None:

    """clear() wipes the border title (no stale 'VIM' lingering)."""



    async def scenario() -> None:

        host = _LayerHost()

        async with host.run_test(size=(80, 24)):

            host.panel.show_entries("vim", [])

            assert host.panel.border_title == "vim"

            host.panel.clear()

            assert host.panel.border_title == ""

            assert host.panel.display is False



    asyncio.run(scenario())

```

> Alternative to `await host.panel.call_after_refresh(lambda: None)`: use

> `await host.pilot.pause()` + one empty `call_after_refresh` to let the layout settle;

> the actual写法 follows the existing `conftest` utilities (e.g. `conftest.settle(pilot)`).

## New tests (summary)

| File | Case | Verification target |
|---|---|---|
| `tests/test_whichkey_panel.py` | `test_panel_anchors_right_edge_when_shown` | `_place()` hugs the right edge (`offset.x == parent_width - own_width - 1`) |
| same | `test_panel_offsets_reset_to_origin_when_hidden` | when `display: False`, `_place` short-circuits and writes no offset |
| same | `test_clear_blanks_border_title` | `clear()` clears `border_title`, leaving no stale title |

The migration list for the 7 existing cases is in the "existing cases rework notes" table above.

## Acceptance commands

```text

.venv\Scripts\python.exe -m pyright yate/editor_view/whichkey.py yate/editor.py yate/resources/which-key.tcss yate/resources/app.tcss

.venv\Scripts\python.exe -m pytest tests/test_whichkey_panel.py -q

.venv\Scripts\python.exe -m pytest tests/test_whichkey_flows.py -q -k "not test_window_chord_hint_covers_whichkey_rows and not test_reserved_keys_come_from_the_active_keymap"

```

Pass criteria:

- pyright 0 diagnostics;

- `tests/test_whichkey_panel.py` all green (including the 7 migrated existing + 3 new);

- `tests/test_whichkey_flows.py` the existing 9 cases continue to pass (panel API unchanged,

  `_PanelRecorder` untouched; does not depend on the panel's internal `border_title`, only

  on `show_entries` / `clear` call counts and content).

> Note: at the end of wave-1, `tests/test_whichkey_flows.py` does not run `test_wave_chord_hint_covers_whichkey_rows`

> / `test_reserved_keys_come_from_the_active_keymap` because they read

> the `WINDOW_CHORDS` and `RESERVED_KEYS` from `flows/whichkey_flows.py` — this plan

> does not touch `flows/`, so a full run would also pass; the `-k` exclusion is only a wave-1 sampling strategy; at the end of wave-2

> a full run is done.

## Risks and rollback

- **Risk A: positioning timing race** — `_place` is triggered concurrently at the end of `on_mount`, `on_resize`,

  and `call_after_refresh`; the same offset is written idempotently, so repeated triggering causes no

  jitter. Covered by `test_panel_anchors_right_edge_when_shown`.

- **Risk B: adding `whichkey` layer to `#editor-col` occludes the completion popup** — `whichkey` sits above

  `lsp-popup`, so the chance of being visible alongside completion is low; when the panel's `display: None` it does not participate in

  layout; verify visually (manually or via textual-pilot smoke test).

- **Risk C: panel bottom clipped on very short terminals** — `max-height: 100%` as fallback; normally

  `MAX_ROWS=12` entries + header do not exceed 14 rows, so the boundary is not hit.

- **Risk D: `_place` parent `region` is 0-sized** — early `return` (`<= 0` guard),

  subsequent `on_resize` triggers refill.

- **Rollback**: landed in a single commit, simply `git revert`; the panel is decoupled from app.tcss / editor.py

  compose, so it can be reverted independently with `git revert`.

## Flowchart

```mermaid

flowchart LR

    A["WhichKeyPanel.show_entries<br/>header -> self.border_title"] --> B["_repaint 单列<br/>key_width 自适应 + 主题"]

    A --> C["call_after_refresh _place"]

    D["on_mount / on_resize"] --> C

    C --> E["styles.offset<br/>x=parent_w-own_w-1<br/>y=max(2, (parent_h-own_h)//2)"]

    B --> F["圆角 $secondary<br/>标题 $primary<br/>背景 $panel"]

    E --> F

    style A fill:#bbdefb,color:#0d47a1

    style C fill:#c8e6c9,color:#1a5e20

```
