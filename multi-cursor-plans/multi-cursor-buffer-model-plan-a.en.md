# multi-cursor plan-a: TextBuffer Multi-Cursor Model and Multi-Point Primitives (L0)



> wave-1. Dependencies: none. See `overview.md` for the master plan.

> Inputs: master plan §四.4 (model facts), §四.1 (undo facts), and §二 of this document.



## I. Inputs



- `yate/editor_core/buffer.py` (820 lines, within the exemption list):

  `_Snapshot` (:44-48), `_snapshot`/`_restore`/`_commit` (:164-201),
  public `snapshot()`/`commit()` (:209-215), `set_cursor` (:276-291),
  `_delete_range` (:301-309), `insert_text`/`_apply_text`
  (:311-339), `type_char` (:356-423), `delete_backward` (:478-513).

- `tests/test_editor_core.py` (existing undo/selection test-case style).



## II. Exclusive File List



Only modify the following files; do not touch any others:



| File | Change |
|---|---|
| `yate/editor_core/buffer.py` | model field + 4 multi-point methods + parameterize `_apply_text`/`_delete_range` |
| `tests/test_editor_core.py` | add `TestMultiCursor` test group (§四) |
| (line-count backfill not done here — consolidated into plan-e to avoid contending for the rules file with the wave-2 subplan) | |



## III. Specific Modifications (`yate/editor_core/buffer.py`)



### 3.1 Model Fields



1. `__init__` (:66-103): after `self.anchor: Pos | None = None` (:76), add:



   ```python

   #: Additional multi-cursor points (issue IKKJHH).  Empty list = the

   #: regular single-cursor behaviour everywhere.  Points are bare

   #: ``(row, col)`` cursors without anchors -- multi-cursor selections

   #: are a non-goal -- and the primary cursor stays :attr:`cursor`, so

   #: every existing consumer keeps working unchanged.

   self.extra_cursors: list[Pos] = []

   ```



2. `_Snapshot` (:44-48): append a field with a default value (the existing
   positional construction `_Snapshot(tuple(self.lines), self.cursor,
   self.anchor)` remains fully compatible):



   ```python

   @dataclass

   class _Snapshot:

       lines: tuple[str, ...]

       cursor: Pos

       anchor: Pos | None

       #: Multi-cursor points captured with the lines (empty = single cursor).

       extra_cursors: tuple[Pos, ...] = ()

   ```



   The `==` comparison automatically includes the point set: the no-op
   check in `_commit` (:178) and the `"char"` coalescing check (:187) expand
   automatically with the snapshot, requiring no changes.



### 3.2 Snapshot Read/Write



- `_snapshot` (:164-165): fill `extra_cursors` with `tuple(self.extra_cursors)`.

- `_restore` (:167-174): after restoring `self.extra_cursors =
   list(snap.extra_cursors)`, clamp each point (row clamped to
   `[0, len(lines)-1]`, col to `[0, len(lines[r])]`), following the same
   rule as `set_cursor`; out-of-range points are **silently clamped**, not
   discarded (after undo the document may be shorter; keeping the point at
   the nearest legal position matches VS Code behavior).

- `set_text` (:135-145): clear `self.extra_cursors` (content is replaced
   wholesale, so points necessarily become invalid), alongside
   `self.anchor = None` (:140).



### 3.3 Low-Level Primitive Parameterization (internal refactor; public semantics unchanged)



- `_delete_range(self, start: Pos, end: Pos) -> None` (:301-309):
  **signature unchanged**; only remove the trailing `self.cursor = (r1, c1)`
  (:309) — that side effect is single-point semantics, moved to the callers
  (`insert_text` :320, `type_char` :404, `delete_selection` :473,
  `delete_to_line_start` :784 set `self.cursor` explicitly after the
  `_delete_range` call; `replace_range` :351 already does `self.cursor =
  start` (:349) before the call, behavior equivalent). Verify each call site
  one by one: if the original code relied on the cursor side effect of `:309`
  after the call, explicitly add `self.cursor = start`.

- `_apply_text(self, text: str) -> None` (:325-339) changes to
  `_apply_text(self, text: str, pos: Pos) -> Pos`: *pos* is the insertion
  position, returning the new position after insertion; the original
  `self.cursor` reads/writes (:327, :332-339) are replaced by a local
  `r, c = pos` and the return value. Callers (`insert_text` :321,
  `type_char` :405/:419, `replace_range` :352) change to:



  ```python

  self.cursor = self._apply_text(text, self.cursor)

  ```



  (At `replace_range`, `self.cursor` is already start, same shape.)



### 3.4 Multi-Point Public Methods (new, right after `clear_selection` :272-274)



```python

def add_cursor_at(self, pos: Pos) -> bool:

    """Add a multi-cursor point at *pos*; ``False`` when it already exists.





    Entering multi-cursor mode clears the primary selection (the anchor),

    keeping the two state axes (selection vs extra cursors) exclusive.

    *pos* is clamped exactly like :meth:`set_cursor`.

    """





def add_cursor_below(self) -> bool:

    """Add a cursor on the next row at the last point's column.





    The "last point" is the bottom-most of the primary cursor and the

    extra cursors, so repeated ``ALT+C`` walks downward one point per

    press.  ``False`` (no-op) when there is no next row.

    """





def clear_extra_cursors(self) -> None:

    """Drop every extra multi-cursor point (back to single cursor)."""





def has_extra_cursors(self) -> bool:

    """Whether multi-cursor mode is active (any extra point exists)."""

```



### 3.5 Multi-Point Editing Primitives (new, right after `delete_forward` :515-533)



```python

def _multi_points(self) -> list[Pos]:

    """All active points (primary first, then extras), deduplicated and

    clamped.  Primary is always present; extras equal to the primary are

    dropped so one physical location never edits twice."""





def insert_at_points(self, text: str, kind: str = "char") -> None:

    """Insert *text* at every active point as ONE undo step.





    Points are processed in descending (row, col) order so an insertion

    containing newlines never invalidates a not-yet-processed point's

    position; the primary cursor ends at its own post-insert position.

    No bracket auto-completion (a single-cursor ``type_char`` affordance).

    Read-only buffers raise :class:`BufferReadOnlyError`.

    """





def delete_at_points(self) -> None:

    """Delete one character before every active point as ONE undo step.





    At column 0 the point joins the previous row (newline deletion);

    (0, 0) is a no-op for that point.  Descending order, deduplicated.

    """





def delete_forward_at_points(self) -> None:

    """Delete one character after every active point as ONE undo step.





    At end-of-row the point joins the next row; end of document is a

    no-op for that point.

    """

```



Implementation notes (follow when writing code):



1. Each public primitive: `_ensure_writable()` → `before =
   self._snapshot()` → process points in descending order via
   `_delete_range`/`_apply_text` (**do not set cursor**; only collect each
   point's new position) → write back primary/extra point positions →
   `self._goal_col = None` → `self._commit(before, kind)` (use `"char"` for
   typing so it coalesces with adjacent keystrokes).

2. `_commit` automatically handles `content_version`/`content_edits` (:199-201).

3. When inserting `\n`, each point wraps independently with no indentation
   (known limitation, noted in the docstring).

4. Use the existing `log.debug` lazy `%`-style for logging (R12), e.g.
   `log.debug("multi-cursor insert: points=%d", len(points))`.



## IV. Test Cases (`tests/test_editor_core.py`, new class `TestMultiCursor`)



Test naming `test_<behavior>_<condition>_<expected>`; the constructor
uniformly uses `TextBuffer("alpha beta\ngamma delta\nepsilon zeta")` (a 3-line sample).



| Test name | arrange | act | assert |
|---|---|---|---|
| `test_add_cursor_at_clamps_and_clears_selection` | `set_cursor((0,1), select=True)` builds a selection | `add_cursor_at((0, 99))` | returns `True`; `extra_cursors == [(0, 10)]` (col clamped to line length); `anchor is None`; `has_extra_cursors() is True` |
| `test_add_cursor_at_rejects_duplicate_point` | `add_cursor_at((0, 5))` | `add_cursor_at((0, 5))` again | second call returns `False`; `extra_cursors == [(0, 5)]` (no duplicate) |
| `test_add_cursor_below_walks_down_from_bottom_most_point` | initial cursor (0,2) | `add_cursor_below()` → `add_cursor_below()` | first returns `True` and `extra_cursors == [(1, 2)]`; second `extra_cursors == [(1, 2), (2, 2)]` (from the bottom-most point (1,2) one more row down); `cursor` remains `(0, 2)` |
| `test_add_cursor_below_at_last_row_is_noop` | cursor on last row (2,0) | `add_cursor_below()` | returns `False`; `extra_cursors == []` |
| `test_clear_extra_cursors_restores_single_cursor` | two extra points | `clear_extra_cursors()` | `extra_cursors == []`; `cursor`/`anchor` unchanged |
| `test_insert_at_points_single_char_edits_all_rows` | cursor (0,0) + `add_cursor_below()` ×2 (three points (0,0)(1,0)(2,0)) | `insert_at_points("X")` | `lines == ["Xalpha beta", "Xgamma delta", "Xepsilon zeta"]`; `cursor == (0, 1)` (primary advances); `extra_cursors == [(1, 1), (2, 1)]` |
| `test_insert_at_points_descending_order_with_newline` | three points (0,0)(1,0)(2,0) | `insert_at_points("\n")` | `line_count == 6`; one extra empty line above each original line (`lines[0] == ""`, `lines[1] == "alpha beta"`, `lines[2] == ""` …); descending order ensures the (2,0) point is not displaced by the line insertion of the first two points |
| `test_insert_at_points_same_row_two_points_no_double_edit` | `add_cursor_at((0, 5))` + `add_cursor_at((0, 8))` (two points on same row) | `insert_at_points("-")` | `lines[0] == "alpha- beta-"` (larger column inserts first; both points take effect without displacing each other) |
| `test_insert_at_points_is_one_undo_step` | three points | `insert_at_points("X")` then `undo()` | after one `undo`, `lines` are fully restored and `extra_cursors` restored (snapshot includes the point set); `content_edits` increment equals that of single-point typing (1) |
| `test_insert_at_points_coalesces_with_adjacent_typing` | three points | `insert_at_points("a")`; `insert_at_points("b")`; `undo()` | one undo removes both characters (the `"char"` coalescing semantics): `lines` returns to the state with 0 insertions; another `redo()` restores both characters |
| `test_delete_at_points_backspace_joins_rows_at_column_zero` | three points (0,1)(1,1)(2,1) | `delete_at_points()` | `lines == ["lpha beta", "amma delta", "psilon zeta"]`; `cursor == (0, 0)` |
| `test_delete_at_points_at_document_origin_is_noop_for_that_point` | point (0,0) + `add_cursor_at((1, 3))` | `delete_at_points()` | the (0,0) point stays unchanged, the (1,3) point deletes "m"; `lines == ["alpha beta", "gama delta", "epsilon zeta"]`; one undo fully restores |
| `test_delete_forward_at_points_at_row_end_joins_next_row` | point (0, len("alpha beta")) + extra point (2,0) | `delete_forward_at_points()` | the (0,EOL) point merges with the next row: `lines[0] == "alpha betagamma delta"`; the (2,0) point deletes "e" |
| `test_undo_restores_extra_cursors_clamped_after_shrink` | three points; `insert_at_points("\n" * 3)` produces 6 lines | `undo()` | all `extra_cursors` return to legal positions (clamp assertion: each point `pos[0] < line_count`); no IndexError |
| `test_set_text_clears_extra_cursors` | two extra points | `set_text("new")` | `extra_cursors == []`; `cursor == (0, 0)` |
| `test_insert_at_points_on_read_only_raises` | `TextBuffer(read_only=True)` + one extra point | `pytest.raises(BufferReadOnlyError)` wrapping `insert_at_points("X")` / `delete_at_points()` | both primitives raise `BufferReadOnlyError`, buffer content unchanged |



**Existing regression focus** (blast radius from the `_delete_range` side-effect
relocation and the `_apply_text` signature change): all existing cases in
`tests/test_editor_core.py` + `tests/test_vim_keymap.py` +
`tests/test_action_table.py` + `tests/test_input_assist.py` (type_char path)
must be green.



**Verification commands** (per-step acceptance + wave-1 wrap-up):



```powershell

.venv\Scripts\python.exe -m pytest tests/test_editor_core.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pyright yate/editor_core/ tests/test_editor_core.py

```



## V. Risks and Rollback



| Risk | Mitigation |
|---|---|
| After `_delete_range` drops the cursor side effect, some call site misses re-adding it | §3.3 enumerates all 4 call sites to verify one by one; full pytest regression as a safety net |
| Descending-order handling misses same-row deduplication | `_multi_points` dedup + a dedicated case (two points on same row) |
| `buffer.py` bloat | estimated +~180 lines → ~1000 lines, within the exemption list; plan-e backfills the rules text |
| Rollback | this subplan is an independent commit `feat(editor-core): multi-cursor model on TextBuffer`; a `git revert` is clean |



## VI. Acceptance Criteria (subplan completion determination)



1. All new cases in §四 pass; `pytest tests/test_editor_core.py -q` exit code 0;

2. `pytest tests/ -q` all green (no regression in existing tests);

3. `pyright yate/editor_core/` zero diagnostics;

4. `pytest tests/test_architecture.py -q` 28 passed (`buffer.py` still in
   `SIZE_EXEMPT_FILES`, no new exemption).
