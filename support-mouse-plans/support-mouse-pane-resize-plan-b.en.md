# support-mouse plan-b: Panel Drag Resize (wave-1)


Input: overview.md research conclusions §Pane Model and Separator Form; issue IKJRFK requirement 3

(panel drag resize).

The current separator is implemented via CSS border classes on child widgets
(`pane-sep-h`/`pane-sep-v`, `yate/resources/pane-host.tcss:15-20`), not as an
independent widget.


## I. Form Selection (Decision and Rejection Rationale)


**Chosen: PaneHost container-level hit-testing + drag (no new widget).** When a
MouseDown lands on a child widget's border cell and is not consumed, it bubbles
up via Textual's event propagation to `PaneHost`
(`yate/editor_view/panes.py:422`, `PaneHost(Widget)` is the parent of these
containers), where it performs hit-testing and takes over subsequent MouseMove
via `capture_mouse()`.


Rejected alternatives:


1. **Insert an independent Separator widget into splits**: The fractions in
   `_build`/`_style_split`/`_apply_sizes` (panes.py:489-569) currently map
   directly onto `Split.children`; inserting a 1-cell-high separator widget
   would break the model invariant "children and sizes are parallel lists"
   (the assert at `yate/session.py:331` guards exactly this equation) — either
   the L1 model must change or a second fraction geometry must be maintained at
   the UI layer, both out of scope. Rejected.

2. **meta hit-testing (the `meta={"@mouse.down": ...}` route used by
   scrollbars)**: This requires rewriting the render_line output of EditorView/
   containers to emit meta — EditorView's strip does not contain border cells
   (borders are drawn by the Textual framework), so meta cannot be attached.
   Rejected.

3. **Each EditorView itself recognizes "I am a separator child" and handles the
   drag**: Separator logic belongs to the pane-tree layout (PaneHost/PaneManager
   responsibility); scattering it into leaf components would make n leaves each
   hold their own geometry inference. Rejected.


Contract with plan-c: A press on a pane-sep border cell must **not be consumed
by the text area** (it must bubble to PaneHost) — that guard lives in plan-c's
`EditorView.on_mouse_down` (see plan-c §II.4). In this plan, during wave-1 the
EditorView has no mouse handler yet, so bubbling holds naturally and does not
block.


## II. Exclusive File List


| File | Action |
|---|---|
| `yate/editor_view/panes.py` | Modify |
| `tests/test_panes.py` | Add cases |
| `tests/test_app_panes.py` | Add cases |


## III. Specific Changes (located by line number)


### 1. `PaneManager.resize_fractions` (new, placed after `resize` (lines 381-404))

```python

def resize_fractions(self, split: Split, index: int, delta: float) -> bool:

    """Transfer *delta* fraction between child *index* and its neighbor.



    Drag-resize primitive behind the separator gesture: *delta* is the

    pointer travel converted to fraction units.  The transfer is clamped

    so both slots keep at least MIN_FRACTION (pinned at the boundary

    instead of refusing, so a long drag parks at the limit); ``False``

    when nothing moved.

    """

    neighbor = index + 1 if index + 1 < len(split.children) else index - 1

    if delta > 0:

        delta = min(delta, split.sizes[neighbor] - MIN_FRACTION)

    else:

        delta = max(delta, -(split.sizes[index] - MIN_FRACTION))

    if delta == 0.0:

        return False

    split.sizes[index] += delta

    split.sizes[neighbor] -= delta

    if self.host is not None:

        self.host.apply_sizes()

    return True

```

Semantics are consistent with the clamping rules of `resize` (lines 381-404)
(MIN_FRACTION lower bound, `host.apply_sizes()` to finish), only the step source
changes from RESIZE_STEP to pointer displacement.


### 2. `PaneHost` drag state and hit-testing (added to class body)

`__init__` (lines 427-433) appends two instance attributes:

```python

#: (box widget, model Split) pairs recorded by _build; the separator

#: hit-test walks this mapping (reconcile clears it on rebuild).

self._split_boxes: list[tuple[Widget, Split]] = []

#: Active separator drag: (split, child index, axis, last screen coord).

self._drag: tuple[Split, int, str, int] | None = None

```

`_build` (lines 489-501): between
`box = box_cls(*children, classes="pane-box")` and
`self._style_split(box, node)`, record
`self._split_boxes.append((box, node))`.
`reconcile` (lines 514-550): at the start of the method body (where
`self.manager.views.clear()` is), also call `self._split_boxes.clear()` (after a
full tree rebuild all old boxes are invalid).


Add three handlers and one hit-test:

```python

def _separator_hit(self, x: int, y: int) -> tuple[Widget, Split, int, str] | None:

    """Hit-test separator border cells; (box, split, child index, axis)."""

    for box, split in self._split_boxes:

        children = list(box.children)

        for i in range(len(children) - 1):

            region = children[i].region

            if split.axis == "vertical":

                if (

                    region.x + region.width - 1 == x

                    and region.y <= y < region.y + region.height

                ):

                    return (box, split, i, "vertical")

            elif (

                region.y + region.height - 1 == y

                and region.x <= x < region.x + region.width

            ):

                return (box, split, i, "horizontal")

    return None





def on_mouse_down(self, event: MouseDown) -> None:

    """Start a separator drag when the press lands on a divider border."""

    if event.button != 1:

        return

    hit = self._separator_hit(event.screen_x, event.screen_y)

    if hit is None:

        return

    box, split, index, axis = hit

    self._drag = (

        split, index, axis,

        event.screen_x if axis == "vertical" else event.screen_y,

    )

    self.capture_mouse()

    event.stop()

    event.prevent_default()





def on_mouse_move(self, event: MouseMove) -> None:

    """Convert pointer travel to a fraction transfer (live resize)."""

    if self._drag is None or len(self._drag) != 4:

        return

    split, index, axis, last = self._drag

    pos = event.screen_x if axis == "vertical" else event.screen_y

    delta_cells = pos - last

    self._drag = (split, index, axis, pos)

    if delta_cells == 0:

        return

    box = next(

        (box for box, s in self._split_boxes if s is split), None

    )

    if box is None:

        return

    span = box.region.width if axis == "vertical" else box.region.height

    if span <= 0:

        return

    if self.manager.resize_fractions(split, index, delta_cells / span):

        event.stop()





def on_mouse_up(self, event: MouseUp) -> None:

    """End the separator drag."""

    if self._drag is None:

        return

    self._drag = None

    self.release_mouse()

    event.stop()

```

imports append: `from textual.events import MouseDown, MouseMove, MouseUp`.


Note: The third element of `_drag` stores the model axis semantics (`"vertical"`
= left-right distribution, matching `Split.axis` values, see
`yate/session.py:225-227`), consistent with the CSS class name `pane-sep-v`
(border-right); `_separator_hit` returns a value that includes the box, so
`on_mouse_move` does not look it up a second time. The style in the above
`on_mouse_move` example — fetching the box first then computing span — should be
treated as authoritative via the returned 4-tuple (keep a single return point
`(box, split, index, axis)` in the implementation).


## IV. New Tests (detailed cases)


### `tests/test_panes.py` (model-level, no App; fixtures follow the existing PaneManager cases in this file)


1. `test_resize_fractions_grows_first_slot`
   - Setup: A manager with `Split("vertical", [leaf_a, leaf_b], [0.5, 0.5])`.
   - Action: `resize_fractions(split, 0, 0.1)`.
   - Assert: Returns `True`; `split.sizes == [0.6, 0.4]` (pytest.approx).
2. `test_resize_fractions_clamps_at_min_fraction`
   - Setup: sizes `[0.5, 0.5]`.
   - Action: `resize_fractions(split, 0, 0.9)` (far exceeds available space).
   - Assert: `split.sizes[1] >= MIN_FRACTION`, and
     `split.sizes == [1 - MIN_FRACTION, MIN_FRACTION]` (approx).
3. `test_resize_fractions_negative_delta_shrinks_first_slot`
   - Action: `resize_fractions(split, 0, -0.2)`.
   - Assert: `split.sizes == [0.3, 0.7]` (approx).
4. `test_resize_fractions_zero_delta_returns_false`
   - Action: When sizes are already at the clamp boundary
     (`[MIN_FRACTION, 1 - MIN_FRACTION]`), request a further shrink:
     `resize_fractions(split, 0, -0.1)`.
   - Assert: Returns `False`, sizes unchanged.


### `tests/test_app_panes.py` (pilot-level, following the existing run_test cases in this file)


5. `test_separator_drag_updates_split_sizes`
   - Setup: `app.run_test()`; `pilot.press(":", "vsplit", "enter")` triggers a
     split (sizes `[0.5, 0.5]`); `pilot.pause()` to wait for layout.
   - Action: Query `PaneHost`, take `app.editor.pane_host`, and compute the
     vertical separator cell's screen coordinates `(sx, sy)` from `_split_boxes`
     and the child region; `pilot.mouse_down(None, offset=(sx, sy))`; then use
     `pilot._post_mouse_events([MouseMove, MouseUp], offset=(sx + 4, sy))`
     to simulate a rightward drag (`_post_mouse_events` is the low-level routine
     shared by pilot's public mouse methods, pilot.py:383).
   - Assert: `app.editor.panes.root.sizes[0] > 0.5` (approx greater), and the
     `region.width` difference of the two EditorViews changes with the fraction
     (left wider than right).
6. `test_separator_click_does_not_move_cursor`
   - Setup: Same two-pane layout as above; first record `panes.active` and its
     `buf.cursor`.
   - Action: Only `pilot.click(None, offset=(sx, sy))` on the separator cell.
   - Assert: `panes.active` unchanged, `buf.cursor` unchanged (a click on the
     separator cell does not fall into the text area and does not change focus —
     maintained by plan-c's border guard after plan-c lands).


## V. Verification Plan


| Item | Command | Pass Criteria |
|---|---|---|
| Unit tests | `.venv\Scripts\python.exe -m pytest tests/test_panes.py tests/test_app_panes.py -q` | Exit code 0, includes the 6 new cases above |
| Regression | `.venv\Scripts\python.exe -m pytest tests/test_session.py tests/test_dispatch_guards.py -q` | Exit code 0 (no regression in pane-tree model and dispatch guards) |
| Types | `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | Zero diagnostics |
| Manual | Run `yate`, then `:vsplit`/`:split` and drag the separator line while holding | Separator follows in real time and stops at the boundary; after release keyboard `ctrl+w +/-` still works |


## VI. Risks and Rollback


- Risk: Hit-testing relies on `Widget.region`'s screen coordinates (including the
  1-cell border); terminal scaling/DPI changes do not affect it (cell coordinate
  system); `region` may be 0-sized before layout completes — `_separator_hit`'s
  range check is naturally False, which is safe.
- Risk: `on_mouse_move` keeps receiving events at PaneHost during capture; if a
  reconcile (`:only`, etc.) occurs during `_drag`, `_split_boxes` is already
  cleared and the box lookup returns None → the drag silently fails without
  crashing (the model has been rebuilt, fractions take the model as source of
  truth).
- Risk: After wave-2 lands plan-c, EditorView will first consume text-area
  presses — the separator-cell guard is a hard step in plan-c (see its §II.4),
  and this plan's case 6 must still pass after wave-2 (it serves as the
  cross-plan regression nail for the contract).
- Rollback: Revert `yate/editor_view/panes.py` in a single commit;
  `resize_fractions` is a new method with no existing callers, so reverting
  returns to pure-keyboard resize.
