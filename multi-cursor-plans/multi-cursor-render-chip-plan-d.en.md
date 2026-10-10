# multi-cursor plan-d: Multi-point Rendering and V-COLUMN Chip (L2 + editor.py)


> wave-2. Depends on: plan-a (`extra_cursors` model). No file overlap with plan-b/plan-c.

> Input: Master Plan §四.7 (status bar), §一.5 (render targets).


## I. Input


- `yate/editor_view/editor.py`: `render_line` (:337-448, cursor drawing
  :378-384 and :552-554), `_row_style_ranges` (:508-557),
  `_cursor_anchor` (:151-158), `reveal_cursor` (:285-310).

- `yate/editor_view/statusbar.py`: `mode_chip` (:32-52),
  `refresh_status` (:89-157, call site at :99).

- `yate/editor.py`: `mode_label` (:785-791, smoke-script assertion surface).

- Theme color: `t.mode_visual_bg` (reused by V-COLUMN, Master Plan §四.7).


## II. Exclusive File List


Only modify the following files; do not touch any others:


| File | Change |
|---|---|
| `yate/editor_view/editor.py` | `render_line` draws cursor per extra point |
| `yate/editor_view/statusbar.py` | `mode_chip` signature + V-COLUMN branch |
| `yate/editor.py` | `mode_label` passes buf |
| `tests/test_app_render.py` | Multi-point render snapshot cases |
| `tests/test_mode_chip.py` | New file: mode_chip unit tests |


## III. Specific Changes


### 3.1 editor_view/editor.py — Multi-cursor Rendering


`render_line` has two cursor-drawing sites:


1. **End-of-line block cursor padding** (:383-384):


   ```python

   if y == cursor_row and cursor_col == len(line):

       cells.append(" ")  # block cursor at end of line

   ```


   With multiple points this is also needed: if any extra point lands on
   `(y, len(line))`, pad one cell too. Implement as a per-point check
   (appended after the original check, conditions kept separate for readability):


   ```python

   for point in buf.extra_cursors:

       if point[0] == y and point[1] == len(line):

           cells.append(" ")

           break

   ```


   Note: place this **before** `n_cells = len(cells)` (:386) (the padding cell
   counts toward styles).


2. **`_row_style_ranges` cursor range** (:552-554): after the primary cursor
   range, append an S_CURSOR range for each extra point that falls on this row:


   ```python

   for point in buf.extra_cursors:

       if point[0] == row:

           cell = theme.char_to_cell(line, point[1], tw)

           ranges.append((cell, cell + 1, S_CURSOR))

   ```


   - S_CURSOR=4 is the highest overlay priority; `render_line`'s
     `if sid > styles[c]` (:393-395) naturally handles overlap with
     selection/match.

   - Extra points are drawn on the **document displayed by this pane**:
     `buf = self.buffer` (:349). A non-active pane showing the same document
     draws them too (the point set is document state, Master Plan §四.4).
     `_cursor_anchor`'s inactive-pane ViewState path does **not** include an
     extra-point rendering difference — extra points are read directly from
     `buf.extra_cursors`, independent of active/inactive.

   - `reveal_cursor` (:285-310) is **unchanged**: scrolling follows the primary
     cursor (same semantics as VS Code: follow primary).

   - Wide characters: `char_to_cell` shares the same path as the primary
     cursor, no special handling needed.


### 3.2 statusbar.py — mode_chip Signature and V-COLUMN


`mode_chip` (:32-52) signature is extended to
`mode_chip(prompt, keymaps, buf: TextBuffer)`
(import `TextBuffer` is already available in the module: the package-root
re-export of `from yate.editor_core import Document` permits it; per §三.5
leaf-package re-export exception, directly
`from yate.editor_core.buffer import TextBuffer`). Branch order:


```python

def mode_chip(prompt: PromptBar, keymaps: KeymapSet, buf: TextBuffer) -> tuple[str, str]:

    t = theme.active()

    if prompt.active_mode:

        ...  # unchanged

    if buf.has_extra_cursors():

        return "V-COLUMN", t.mode_visual_bg

    if keymaps.name == "vim":

        ...  # unchanged

    return "VSC", t.mode_normal_bg

```


- V-COLUMN comes after prompt but before vim keymap: when multi-cursor is
  active, `V-COLUMN` is shown regardless of NORMAL/INSERT and regardless of
  keymap (Master Plan §一.4).

- Add a sentence to the docstring explaining multi-cursor priority.


`StatusBar.refresh_status` (:99):


```python

mode, chip_bg = mode_chip(self.prompt, self.keymaps, buf)

```


(`buf = doc.buffer`, the local variable already exists at :93.)


### 3.3 editor.py — mode_label (:785-791)


```python

return mode_chip(self.prompt_bar, self.keymaps, self.session.buffer)

```


`Editor.mode_label`'s return shape (tuple[str, str]) is unchanged; smoke
scripts (`tools/smoke_test/scenarios/view.py`, `vim_advanced.py`) require zero
changes; existing assertions such as `label_restored == "VSC"` are unaffected
when there are no extra points.


## IV. Test Cases


### tests/test_mode_chip.py (new file, pure-function unit tests, no App)


fixture: `PromptBar` construction (reuse `statusbar.py` dependencies; minimal
construction with `active_mode` = None when prompt is inactive — refer to
`tests/test_app_render.py` or existing prompt test construction),
`KeymapSet({"vsc": VscKeymap(), "vim": VimKeymap()}, name)`,
`TextBuffer("ab\ncd")`.


| Case name | arrange | act | assert |
|---|---|---|---|
| `test_mode_chip_multi_cursor_shows_v_column_in_vim_normal` | vim keymap, NORMAL, `add_cursor_at((0,1))` | `mode_chip(prompt, keymaps, buf)` | `("V-COLUMN", t.mode_visual_bg)` (assert color via `theme.active().mode_visual_bg` variable, do not hardcode hex) |
| `test_mode_chip_multi_cursor_shows_v_column_in_insert` | vim INSERT (`vim.mode = VimMode.INSERT`) + extra point | same as above | still `("V-COLUMN", ...)` (INSERT does not mask multi-cursor chip) |
| `test_mode_chip_multi_cursor_shows_v_column_in_vsc` | vsc keymap + extra point | same as above | `("V-COLUMN", ...)` (vsc fallback "VSC" overridden) |
| `test_mode_chip_no_extra_cursors_keeps_vim_mapping` | vim NORMAL, no extra point | same as above | `("NORMAL", t.mode_normal_bg)` |
| `test_mode_chip_no_extra_cursors_vsc_fallback` | vsc, no extra point | same as above | `("VSC", t.mode_normal_bg)` |
| `test_mode_chip_prompt_active_beats_multi_cursor` | prompt `active_mode="command"` + extra point | same as above | `("COMMAND", t.mode_command_bg)` (prompt highest priority, branch order fixed) |


### tests/test_app_render.py (render snapshot/strip cases)


Reuse the file's existing render assertion approach (`render_line` → Strip /
Segment or snapshot SVG pipeline, refer to the file's current state).


| Case name | arrange | act | assert |
|---|---|---|---|
| `test_render_paints_cursor_block_on_each_extra_point_row` | in-app buffer `"alpha beta\ngamma delta"`, `add_cursor_at((1, 5))` | render row 1 Strip | row 1 shows an S_CURSOR style segment at char_to_cell(line,5) (reverse bold), other segments normal; row 0 primary cursor style unchanged |
| `test_render_extra_point_at_row_end_expands_cells` | extra point `(1, len(lines[1]))` | render row 1 | one cursor cell padded at line end (cells extension takes effect), no out-of-bounds/missing cell |
| `test_render_no_extra_points_matches_baseline` | no extra points | render full-screen strip | consistent with pre-change baseline (regression of existing snapshot cases — existing welcome/cache assertions in `tests/test_app_render.py` all green pins it) |


### Verification Commands


```powershell

.venv\Scripts\python.exe -m pytest tests/test_mode_chip.py tests/test_app_render.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pyright yate/editor_view/ yate/editor.py tests/test_mode_chip.py

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```


## V. Risks and Rollback


| Risk | Mitigation |
|---|---|
| End-of-line padding cell counted toward gate (`n_cells` vs styles length) misalignment | Padding placed before `n_cells = len(cells)`; snapshot case covers end-of-line point |
| Extra point overlaps with selection/match style | S_CURSOR highest-priority existing max-take mechanism (:393-395); case pinned |
| Missed callers of changed `mode_chip` signature | Only 2 call sites repo-wide (§3.2/§3.3), grep `mode_chip(` to confirm zero omissions; new unit-test file locks behavior directly |
| Non-Windows terminal color assertion fragility | Color asserted via `theme.active()` variable, not hardcoded |
| Rollback | Standalone commit `feat(editor-view): multi-cursor rendering and V-COLUMN chip`; `git revert` clean |


## VI. Acceptance Criteria


1. All new cases in §IV pass;

2. `pytest tests/ -q` all green (including `test_app_render.py` existing welcome
   cache and render-baseline regression);

3. pyright `yate/editor_view/ yate/editor.py` zero diagnostics;

4. `tests/test_architecture.py` 28 passed (R3: editor_view added no upward
   import; R13: did not directly change widget style coloring — S_CURSOR is an
   existing overlay id, not a theme coloring change).
