# multi-cursor plan-c: multi-point actions and mouse ALT+click to add cursor (L3)



> wave-2. Depends on: plan-a. No file overlap with plan-b (plan-b provides vsc's

> `<alt-c>` binding, pointing to the `add_cursor_below` action registered in this plan).

> Input: master plan §四.3 (mouse chain), §四.6 (vsc keybinding entry points).



## 一、Input



- `yate/actions.py`: editing section (:36-57), navigation/selection section

  (:59-99, including `clear_selection` :99), cut/copy/paste (:106-160).

- `yate/flows/mouse_flows.py`: `handle_view_mouse` (:39-54),

  `_on_down` (:65-78, vim mode first calls `drop_visual()` :69-70),

  `_on_move` (:80-88), `_on_up` (:90-98).

- plan-a's buffer API; `VimKeymap` type check (already imported at `mouse_flows.py:21`).



## 二、Exclusive file list



Only modify the files below; do not touch any other files:



| File | Change |
|---|---|
| `yate/actions.py` | `add_cursor_below` action; `newline`/`delete_backward`/`delete_forward`/`clear_selection` multi-point branches |
| `yate/flows/mouse_flows.py` | `_on_down` meta branch + plain-click consolidation |
| `tests/test_action_table.py` | action registration and multi-point branch cases |
| `tests/test_app_mouse.py` | ALT+click / plain-click consolidation cases |



## 三、Specific changes



### 3.1 actions.py



1. **Add action** (selection section, before `clear_selection` (:99)):



```python

reg("add_cursor_below",

    lambda ctx: ctx.buffer.add_cursor_below(),

    "Add a cursor on the next row (multi-cursor)")

```



2. **`newline` (:36-40) multi-point branch**:



```python

reg(

    "newline",

    lambda ctx: (

        ctx.buffer.insert_at_points("\n")

        if ctx.buffer.has_extra_cursors()

        else ctx.buffer.insert_newline(language=ctx.doc.filetype)

    ),

    "Insert newline (auto-indent)",

)

```



(No auto-indent for multi-point newline — known limitation in the master plan.)



3. **`delete_backward` (:42-43) multi-point branch**: same shape, multi-point goes through

   `ctx.buffer.delete_at_points()`.

4. **`delete_forward` (:43) multi-point branch**: same shape, multi-point goes through

   `ctx.buffer.delete_forward_at_points()`.

5. **`clear_selection` (:99) extension**:



```python

def _clear_selection(ctx: ActionContext) -> None:

    ctx.buffer.clear_extra_cursors()

    ctx.buffer.clear_selection()



reg("clear_selection", _clear_selection, "Clear selection")

```



(vsc `<esc>` goes through this to consolidate both points and selection; vim's ESC goes through plan-b's vim branch,

not through the action.)

6. **cut/copy/paste unchanged**: multi-cursor selection is a non-goal (master plan §二); existing multi-points are

   bare cursors with no selection, so `has_selection()` is False and the original whole-line/paste semantics apply.



### 3.2 mouse_flows.py — `_on_down` (:65-78)



Change to three branches (keep existing indentation/guard-clause style):



```python

def _on_down(self, view: EditorView, event: MouseDown) -> bool:

    if event.button != LEFT_BUTTON:

        return False

    pos = view.buffer_pos_from_mouse(event)

    if pos is None:

        return False

    keymap = self.keymaps.active

    if isinstance(keymap, VimKeymap):

        keymap.drop_visual()  # existing behavior: vim-mode click exits visual

    if event.meta and not isinstance(keymap, VimKeymap):

        # ALT+click adds a multi-cursor point (vsc mode).  Textual maps

        # the SGR Alt bit (8) to ``meta``; MouseEvent has no ``alt``.

        # Click semantics: no drag starts, so the point survives MouseUp.

        view.buffer.clear_selection()

        view.buffer.add_cursor_at(pos)

    else:

        if not event.shift and not event.meta:

            view.buffer.clear_extra_cursors()  # a plain click collapses

        view.buffer.set_cursor(pos, select=event.shift)

    view.content_changed()

    self._refresh()

    self._dragging = not (event.meta and not isinstance(keymap, VimKeymap))

    return True

```



Behavior matrix:



| Scenario | Behavior |
|---|---|
| vsc + meta (ALT) left click | add point (`add_cursor_at`), no drag start, keep existing extra points |
| vsc plain left click (no modifier) | **clear extra points** + move cursor (VS Code semantics) + start drag |
| vsc shift+left click | keep original selection-extension semantics + start drag (no consolidation — shift-click extends selection and coexists with multi-cursor meaninglessly, but keep existing behavior for minimal change; if there is a point set on shift-click, `set_cursor(select=True)` anchors on the existing anchor, behavior consistent with current) |
| vim-mode any left click | `drop_visual()` + original single-cursor behavior (plain click also clears extra points — vim-mode point set can only come from ALT+C, a click is treated as "back to single cursor" as expected) |



- `_on_move`/`_on_up` unchanged: meta-click does not start drag (`_dragging=False`),

  move/up naturally fall through the existing guard clauses.

- **Watch the order**: keep `drop_visual()` before the meta branch (vim check first);

  `buffer_pos_from_mouse` checks `None` and returns early (avoid state change when no pos).



## 四、Test cases



### tests/test_action_table.py (add case group)



Follow the existing registry/ctx fixture style in the file.



| Case name | arrange | act | assert |
|---|---|---|---|
| `test_add_cursor_below_action_registers_and_adds_point` | registry + ctx (cursor (0,1)) | `execute("add_cursor_below")` | returns True; `buf.extra_cursors == [(1, 1)]` |
| `test_newline_action_multi_cursor_inserts_at_all_points` | two extra points | `execute("newline")` | newline at each point (`line_count` increases by 2); one undo restores |
| `test_delete_backward_action_multi_cursor_deletes_at_all_points` | two extra points (0,1)(1,1) | `execute("delete_backward")` | each line deletes previous char; one undo restores |
| `test_clear_selection_action_drops_extra_cursors_too` | two extra points + anchor | `execute("clear_selection")` | `extra_cursors == []` and `anchor is None` |
| `test_single_cursor_actions_unchanged_when_no_extras` | no extra points | `execute("newline")` / `execute("delete_backward")` | original semantics: newline with auto-indent (insert indented line after `"if x:"` tail line); assertions consistent with pre-change (existing case regression) |



### tests/test_app_mouse.py (add case group)



Follow the existing pilot/mouse event synthesis style in the file (`MouseDown`/`MouseMove` synthesis,

`meta=True` channel — pilot synthesis precedent from abandoned branch plan-f: `MouseEvent` has no

`alt` attribute, meta is the Alt channel).



| Case name | arrange | act | assert |
|---|---|---|---|
| `test_meta_mouse_down_adds_cursor_point_vsc` | vsc keybinding, app running | send `MouseDown(meta=True, button=1)` to a cell in the edit area | `buf.extra_cursors` contains that point; `_dragging` is False (mouse_flows instance); `content_changed` already flushed (render refresh asserted after pilot.pause state) |
| `test_meta_mouse_down_in_vim_mode_stays_single_cursor` | vim keybinding | same as above send meta MouseDown | `buf.extra_cursors == []`; cursor moves to click position (original behavior) |
| `test_plain_mouse_down_clears_extra_cursors_vsc` | first ALT+click to build point | plain left MouseDown at another position | `extra_cursors == []`; cursor at new position |
| `test_shift_mouse_down_keeps_selection_semantics` | no point set | shift+MouseDown | `anchor`/`cursor` form a selection (original semantics regression pin) |
| `test_meta_click_then_type_via_pilot_inserts_at_all_points` | vsc, ALT+click two places | `pilot.press("x")` | both points insert synchronously (end-to-end: mouse adds point → keyboard multi-point editing connected); one `undo` restores |



**Verification commands**:



```powershell

.venv\Scripts\python.exe -m pytest tests/test_action_table.py tests/test_app_mouse.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pyright yate/actions.py yate/flows/ tests/test_action_table.py tests/test_app_mouse.py

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```



## 五、Risks and rollback



| Risk | Mitigation |
|---|---|
| meta type check missed (vim mode wrongly adds point) | `isinstance(keymap, VimKeymap)` double guard + dedicated case; `mouse_flows.py:21` already imports VimKeymap, no new dependency edge |
| plain-click consolidation changes mouse interaction expectations after vim ALT+C | behavior matrix written into `_on_down` docstring; case pins "vim-mode click consolidation" |
| `_dragging` semantics change introduces drag regression | meta branch explicitly sets `_dragging=False`; `tests/test_app_mouse.py` existing drag cases regress |
| `newline` ternary expression readability | if over 100 cols or review finds it hard to read, extract module-level `_newline(ctx)` function (same style as `cut`/`copy`); both forms compliant |
| rollback | standalone commit `feat(actions): multi-cursor actions and ALT+click cursor`; `git revert` cleanly reverts |



## 六、Acceptance criteria



1. All new cases in §四 pass; both test files exit code 0 with `-q`;

2. `pytest tests/ -q` all green;

3. pyright `yate/actions.py yate/flows/` zero diagnostics;

4. `tests/test_architecture.py` 28 passed (R11: mouse_flows' editor_view import is a frozen stock surface, no additions;

   `test_flow_modules_hold_no_app_handle` not touched — mouse_flows does not hold App handle).
