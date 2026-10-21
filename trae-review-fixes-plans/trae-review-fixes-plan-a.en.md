# plan-a (W-A): Core Model and LSP — 8 Items

- Wave: W-A (parallelizable starting point)

- Exclusive files (**modify only these**):

  `yate/editor_core/diff.py`, `yate/editor_core/buffer.py`, `yate/editor_core/document.py`,

  `yate/editor_core/search.py`, `yate/editor_lsp/parsing.py`, `yate/editor_lsp/manager.py`;

  Tests: `tests/test_editor_core_diff.py`, `tests/test_editor_core.py`, `tests/test_lsp_parsing.py`,

  `tests/test_lsp.py`, `tests/test_project_search.py` (create a new file with the same name if it does not exist)

- Input: Review record §四 B-1, §五 M-1/M-2/M-3, §六 m-9/m-10/m-11/m-19

## 1. B-1 (BLOCKER) `yate/editor_core/diff.py:247-271` zero-length base range

**Root cause**: The `insert` opcode of `SequenceMatcher` has a zero-length range `(k, k)` on the base side;

`_merge_spans` keeps the isolated zero-length range, and the two skip conditions of `_side_span` skip all opcodes for `(k, k)` → `pieces` is empty → `raise`.

**Fix (two places, both in `diff.py`)**:

1. Add a zero-length early return at the top of `_side_span`:

   - When `start == end`, iterate over `ops` and take the first opcode satisfying `i1 <= start <= i2`:

     - `tag == "insert"`: return `(j1, j2)` (the actual range of the insertion block on that side);

     - `tag == "equal"`: return `(j1 + start - i1, j1 + start - i1)` (collapsed mapping);

     - `tag == "replace"`: return `(j1, j2)`.

   - If no match is found after the iteration (should not happen), return `(0, 0)` instead of `raise` — the crash surface is unacceptable under normal use,

     with the touched determination of the caller `classify` as a fallback.

2. Add the zero-length criterion to the touched determination in `classify` (:151-175): when `base_start == base_end`,

   use `s <= base_start < e` (an insertion point falling within the change range counts as touched on that side), so that a one-sided pure insertion is classified as

   `"local"` / `"remote"` rather than `"same"` (otherwise `diffview` cannot obtain that region and the inserted lines are not colored).

**Regression tests** (`tests/test_editor_core_diff.py`, must be red before the fix):

- `test_diff3_regions_reports_a_local_insertion_at_start`

- `test_diff3_regions_reports_a_remote_insertion_in_the_middle`

- `test_diff3_regions_reports_an_insertion_at_end_of_file`

  Assertions: no exception is raised; the `kind` of the corresponding region is `local` / `remote`; `local_start/local_end` (or the remote side)

  exactly cover the inserted lines; `base_start == base_end == k`.

- `test_diffview_opens_a_three_way_merge_with_a_one_sided_insertion` (`tests/test_diffview.py`

  if it belongs to W-B then W-B should add it; here only pin the L0 behavior)

## 2. M-1 (MAJOR) `yate/editor_core/buffer.py:1063-1067` linewise paste cursor

**Root cause**: After `insert_text(text[:-1] + "\n")`, `move_line_end()`/`move_left()` act on

the **original line** that was pushed down (`_apply_text` returns the newline position after the insertion point), which is inconsistent with the last-line branch (:1052-1061).

**Fix**: Replace `move_line_end()`/`move_left()` with explicit positioning (consistent with the last-line branch semantics:

the cursor lands on the last character of the **last pasted line** of the paste block):

```python

block = text[:-1].split("\n")

self.insert_text(text[:-1] + "\n", kind="step")

last_row = target + len(block) - 1

self.set_cursor((last_row, max(0, len(self.lines[last_row]) - 1)))

```

When `below=False` (`P`), `target = r`, and the formula still holds (the block occupies `r … r+len(block)-1`).

**Regression tests** (`tests/test_editor_core.py`):

- `test_linewise_paste_below_leaves_cursor_on_the_last_pasted_line` (three-line document, `(1,0)`, register `"aaa\n"` → cursor `(2,2)`)

- `test_linewise_paste_above_leaves_cursor_on_the_last_pasted_line` (multi-line register)

- `test_linewise_paste_with_count_appends_contiguous_blocks` (simulate `3p`: after three consecutive `paste(below=True)`

  the three blocks are contiguous with no original lines interleaved)

- The existing last-line branch cases near `tests/test_editor_core.py:1126` must stay green (assertions must not be changed)

## 3. M-2 (MAJOR) `yate/editor_lsp/parsing.py:215` non-list `diagnostics`

**Fix**: Add before building `result` in `_parse_diagnostics`:

```python

if not isinstance(raw, list):

    log.warning("malformed diagnostics payload (%s); ignored", type(raw).__name__)

    return []

```

**Regression tests** (`tests/test_lsp_parsing.py`):

`test_parse_diagnostics_ignores_a_null_payload` (`None` → `[]`, no exception),

`test_parse_diagnostics_ignores_a_dict_payload`.

## 4. M-3 (MAJOR) `yate/editor_lsp/manager.py:136-137` re-registration leaks client

**Fix**: Stop before detaching:

```python

for key in [k for k in self._clients if k[0] == config.name]:

    client = self._clients.pop(key, None)

    if client is not None:

        self._spawn_bg(client.stop())

```

(`_spawn_bg` already exists; :114 `_bg_tasks` holds the reference; `stop()` is idempotent and only logs on failure.)

**Regression tests** (`tests/test_lsp.py`, using the existing fake client factory):

`test_reregistering_a_server_stops_the_old_client` (assert that the old client's `stop` is called exactly once).

## 5. m-9 (MINOR) `yate/editor_core/search.py:100-101` bypasses `set_cursor`

**Fix**: Change to `buffer.set_cursor((match.row, match.end))` and then set `buffer.anchor = (match.row, match.start)`;

if `set_cursor` clears the anchor, call `set_cursor` first then assign the anchor (order to be determined by actual testing), ensuring `_goal_col` is cleared.

**Regression tests** (`tests/test_project_search.py`):

`test_search_jump_clears_the_vertical_goal_column` (first `move_down` to establish the goal col, then jump; subsequent `move_down`

should land on the adjacent row of the matched line rather than the old goal column).

## 6. m-10 (MINOR) `yate/editor_core/document.py:229-230` change path before writing to disk

**Fix**: Compute the local `target` at the start of the entire `save()`:

`target = Path(path) if path is not None else self.path`; `target is None` → existing `ValueError`;

after writing to disk (mkstemp → fdopen → `os.replace`) succeeds, execute `self.path = target` **last**.

**Regression tests** (`tests/test_editor_core.py`):

`test_failed_save_as_keeps_the_previous_path` (save to a non-writable directory → raises `OSError`, `doc.path` is still the original path).

## 7. m-11 (MINOR) `yate/editor_core/buffer.py:1030-1031` invalid assignment

**Fix**: Remove the two lines `self.anchor = (r, 0)` and `self.cursor = (r, c)` (`_delete_range` does not read anchor,

and the `cursor` assignment is identical to the current value), keeping `self.cursor = (r, 0)` / `self.anchor = None`.

## 8. m-19 (MINOR) `yate/editor_lsp/parsing.py:67,91,186` missing `Any` justification

**Fix**: Add `# noqa: Any - LSP wire payload, untyped server data` to the three signatures (line width ≤100, split lines if necessary).

## Acceptance commands

```powershell

.\.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.\.venv\Scripts\python.exe -m pytest tests/test_editor_core_diff.py tests/test_editor_core.py tests/test_lsp_parsing.py tests/test_lsp.py tests/test_project_search.py -q --cov-fail-under=0

```

Judgment: pyright 0/0/0; pytest exit 0; the new cases for B-1 / M-1 / M-2 are red before the fix and green after (red/green evidence written into the backfill section).

## Risk and rollback

- The touched-criterion change of B-1 will affect the region set of `diffview`: if the existing `tests/test_diffview.py` turns red,

  first verify whether it is an expected change of "pure insertion is now correctly reported", and write it into the deviation record; do not roll back the classification semantics just to make the old assertions pass.

- If the cursor semantics of M-1 conflict with the existing pin cases, follow vim behavior and explain it in the deviation section.

- Rollback: a single `git revert <sha>`; this plan contains no cross-item dependencies.
