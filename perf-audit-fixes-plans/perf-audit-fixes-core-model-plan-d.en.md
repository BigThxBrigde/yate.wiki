# perf-audit-fixes-core-model-plan-d (Member B1: P1 + P13 + P14 + P2-API)

Overview: [overview.md](overview.md). Evidence sources: [review record](../../reviews/2026-10-26-perf-audit.md) §Major P1, §Minor P13/P14.

## I. Objectives

1. **P1 (major)**: Snapshot-style undo performs 2 full-document line-list copies plus up to 3 full comparisons per keystroke

   (`_snapshot`:319-322, `_commit`:340-364); four early-return paths return only after the snapshot

   (`delete_backward`:731-734, `delete_forward`:764-768, `move_line`:1152-1156,

   `join_lines`:1168-1171); each `_Edit` holds before/after double snapshots, and the undo stack for a 200k-line file

   peaks at GB-scale pointers;

2. **P13 (minor)**: Multi-cursor remapping is O(k²) (`_remap_after_insert`:86-90 traverses the full dict per point;

   `_multi_points`:793 does membership testing against a list) and O(N) line join per point;

3. **P14 (minor)**: `Document.modified` (document.py:190-194) does O(N) rollback comparison per keystroke

   `tuple(self.buffer.lines) != self._saved_lines`;

4. **P2-API (interface contract, consumed by Wave d's plan-j)**: buffer exposes the changed line range.

## II. Exclusive Files (only these may be modified; stop and report anything outside the list)

Product code:

- `yate/editor_core/buffer.py`

- `yate/editor_core/document.py`

Related tests (may modify / may add cases):

- `tests/test_editor_core.py`, `tests/test_document_chunked.py`,

  `tests/test_session.py`, `tests/test_clipboard.py`,

- `tests/test_textobjects.py`, `tests/test_vim_keymap.py`

## III. Implementation Notes

### P1: Change undo to incremental delta (target approach)

1. Change the `_Edit` structure to record the changed range: `(kind, weight, top_row, old_lines, bottom_row, new_lines, cursor_before, cursor_after, ...)` — specific fields are implementation-defined; the core is to store only

   the old line list and new line list of the **changed line range** (the number of replaced lines may differ), plus the cursor / multi-cursor

   state pair; small edits (the vast majority of keystrokes) store only 1-3 lines;

2. undo/redo restores via range replacement (old lines ↔ new lines swapped back into `self.lines[row_a:row_b+1]`);

3. char merging (`_commit` kind=="char" branch): change the merge condition from the full comparison `top.after == before`

   to a lightweight check of "the edit ranges are adjacent/overlapping and both are small single-line edits" (implementation-defined,

   keeping the existing merge granularity behavior consistent — align with existing tests);

4. `after == before` no-change early return: change to comparing whether the operation before the change actually modified lines/cursor

   (most methods already know whether they produced an edit; only fall back to a range comparison when it cannot be cheaply determined);

5. Move the four early-return guards ahead of the snapshot;

6. `content_version`/`content_edits` advance semantics unchanged (lines_changed determination changed to whether the range is non-empty);

7. **Fallback route** (if undo semantics regression becomes uncontrollable): keep the snapshot structure, only do "reuse before tuple +

   changed-range comparison + early-return pre-move", and register the memory-residency issue as a todo. Any deviation must be registered in overview §VI.

### P13

1. `_multi_points` (793): change the list membership test `if (r, c) not in points` to a set;

2. `_remap_after_insert` (86-90): run the remap incrementally by line offset — sort points by line first,

   accumulate line offsets in a single pass to avoid a full per-point dict re-traversal; column offset only affects same-column points on the first row,

   handled in a separate small loop.

### P14 (document.py)

- Remove the `tuple(self.buffer.lines) != self._saved_lines` rollback (190-194);

  `modified` uses `content_edits != self._saved_content_edits` (or an equivalent O(1) check)

  — confirm that when `_saved_edits` is recorded, the current content_edits/content_version are recorded at the same time;

  behavioral consistency is judged by existing tests (the original rollback covered the "version advanced but text restored" scenario;

  if that scenario has a test, comparing the content_edits count covers it: after editing then undoing, content_edits does not roll back —

  adjust per existing tests after confirming semantics; if there is a behavioral difference, register it explicitly in the report).

### P2-API (interface contract, signature frozen)

```python

def take_dirty_range(self) -> tuple[int, int] | None:

    """Return the inclusive row range edited since the last call, or None."""

```

- All content-change paths maintain `_dirty_top/_dirty_bottom` (including insert/delete/paste/

  undo/redo/_restore/fill_lines/extend_placeholders/replace family/multi-cursor family);

  clear after retrieval;

- Range merge semantics: multiple edits take the union (min/max);

- This API is for plan-j's highlight-sync diff-limited range; **this member does not modify highlighting.py**.

## IV. Acceptance Commands (within worktree)

```powershell

Set-Location d:\Programming\yate-perf-audit

.\.venv\Scripts\python.exe -m pyright yate/

.\.venv\Scripts\python.exe -m pytest tests/test_editor_core.py tests/test_document_chunked.py tests/test_session.py tests/test_clipboard.py tests/test_textobjects.py tests/test_vim_keymap.py -q

```

Supplement cases: undo/redo cross-range replacement (line count increase/decrease) round-trip consistency; char merge granularity consistent with before the change;

multi-cursor large batch of points (≥50) remap correctness; take_dirty_range union / clear-on-retrieval semantics;

modified behavior under "edit then undo" aligned with before the change (register any difference).

## V. Report Format

Change list → command and result summary → deviations (especially whether P1 took the fallback route) and unresolved items.

## VI. Risks and Rollback

Undo semantics regression is the highest risk: use the 6 test files under your name as guardrails; any behavioral difference must be explicitly registered

or take the fallback route. Rollback: this member's deliverables are committed separately and can be reverted independently.
