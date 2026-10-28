# plan-a: `editor_core` Plain Text Layer Fix

- Wave: wave-1 (parallel with plan-b)

- Coverage: W-10 / W-12 / S-14 / S-17 / S-18 / S-20

- Exclusive file list:

  - `yate/editor_core/project_search.py`

  - `yate/editor_core/search.py`

  - `yate/editor_core/buffer.py`

  - `yate/editor_core/diff.py`

  - `yate/editor_core/document.py`

  - `tests/test_project_search.py`

  - `tests/test_editor_core.py`

  - `tests/test_editor_core_diff.py`

- Only modify the files above; do not touch any other file.

## I. Input Facts (verified against source)

- W-10: [project_search.py](../../yate/editor_core/project_search.py) `compile_query`

  Lines 62-63 use `rf"(?:(?<=\W)|^){pattern}(?=\W|$)"`, where `pattern` is not grouped.

- W-12: same file `_search_one_file` lines 145-152 first `read_bytes()` then compare

  `max_file_bytes`.

- S-17: [search.py](../../yate/editor_core/search.py) `replace_all` lines 151-163

  directly writes `buffer.lines[row] = "".join(out)`.

- S-18: [diff.py](../../yate/editor_core/diff.py) `DiffResult.align` lines 54-61

  directly indexes `self._row_map[row]`.

- S-14: [buffer.py](../../yate/editor_core/buffer.py) `paste` last-line branch lines 1050-1059

  unconditionally `move_line_end(); move_left()`.

- S-20: [document.py](../../yate/editor_core/document.py) `_decode` lines 87-95

  prioritizes `"utf-8"`; BOM files leave `\ufeff` in the first line.

## II. Step-by-Step Modifications

### Step A1: W-10 Whole-Word Search Grouping

**File**: `yate/editor_core/project_search.py`

Change lines 62-63 to:

```python

    if whole_word:

        pattern = rf"(?:(?<=\W)|^)(?:{pattern})(?=\W|$)"

```

Rationale: the non-capturing group only constrains anchor precedence, does not change the `re.escape` result, and introduces no new capture group

(the `\1` semantics of the replacement string remain unchanged).

### Step A2: W-12 Check Size Before Reading File

**File**: `yate/editor_core/project_search.py`

Change `_search_one_file` lines 145-152 to:

```python

    try:

        if path.stat().st_size > max_file_bytes:

            return [], {}

        data = path.read_bytes()

    except OSError:

        log.debug("project search skipped unreadable file %s", path)

        return [], {}

    if len(data) > max_file_bytes:

        # the file grew between stat and read: keep the post-read guard

        return [], {}

```

### Step A3: S-17 Multi-Line Replacement via `replace_range`

**File**: `yate/editor_core/search.py`

Change the line-by-line write-back in lines 145-163 to "first build `new_lines`, then decide the write-back method":

1. Keep `before = buffer.snapshot()` in the non-multiline branch.

2. For each matched line, build `replacement_line`; collect results into `new_lines`

   (`new_lines = list(buffer.lines)`, only overwriting matched lines).

3. If `any("\n" in line for line in new_lines)`:

   - Use `last = len(buffer.lines) - 1`;

   - `buffer.replace_range((0, 0), (last, len(buffer.lines[last])), "\n".join(new_lines))`;

   - Skip the manual `buffer.commit` (`replace_range` already generates one undo step).

4. Otherwise keep the original path: write back line by line, clear anchors, clamp cursor, `buffer.commit(before, "step")`.

5. Finally still call `self.update(self.query, buffer)` and return `count`.

Note: `replace_range` calls `_ensure_writable()`; the read-only rejection semantics of `replace_all`

are preserved by the caller / existing `BufferReadOnlyError` propagation.

### Step A4: S-18 `align` Out-of-Bounds Check

**File**: `yate/editor_core/diff.py`

Change the `align` function body to:

```python

        if not 0 <= row < len(self._row_map):

            raise IndexError(f"row {row} is outside 0..{len(self._row_map) - 1}")

        return self._row_map[row]

```

### Step A5: S-14 Last-Line Empty-Register Paste Cursor

**File**: `yate/editor_core/buffer.py`

Change lines 1056-1060 to:

```python

                self.set_cursor((r, len(self.lines[r])))

                self.insert_text("\n" + text[:-1], kind="step")

                if text[:-1]:

                    self.move_line_end()

                    self.move_left()

                return

```

### Step A6: S-20 BOM Decoding

**File**: `yate/editor_core/document.py`

Change `_decode` to detect BOM first:

```python

    @staticmethod

    def _decode(raw: bytes) -> tuple[str, str]:

        if raw.startswith(b"\xef\xbb\xbf"):

            try:

                return raw.decode("utf-8-sig"), "utf-8-sig"

            except UnicodeDecodeError:

                pass

        for enc in ("utf-8", locale.getpreferredencoding(False), "cp1252"):

            ...

```

`save()` encodes using `self.encoding`, so `utf-8-sig` restores the BOM on write-back, achieving

byte-level round-trip consistency.

## III. New Tests

### `tests/test_project_search.py`

1. `test_compile_query_whole_word_groups_a_regex_alternation`

   - Input: `compile_query(r"foo|bar", use_regex=True, whole_word=True)`

   - Assert: `xbar` does not match, `foobar` does not match, `foo bar` matches both segments.

2. `test_search_files_stats_before_reading_an_oversized_file`

   - Setup: write 10 bytes to a file; `monkeypatch.setattr(Path, "read_bytes", _boom)`

     (`_boom` raises `AssertionError`).

   - Call: `search_files([path], "x", max_file_bytes=1)`

   - Assert: returns `[]` and `read_bytes` is not called.

### `tests/test_editor_core.py`

1. `test_replace_all_with_multiline_replacement_splits_rows`

   - Setup: `TextBuffer("cat dog")`, `engine.update("cat", buf)`

   - Action: `engine.replace_all(buf, "x\ny")`

   - Assert: `buf.lines == ["x", "y dog"]`, `buf.line_count == 2`, returns 1.

   - Additional: after `buf.undo()` text restores to `"cat dog"` (single-step undo).

2. `test_paste_linewise_empty_register_at_last_line_keeps_cursor`

   - Setup: `TextBuffer("abc")`, `buf.register = "\n"`, cursor at line 0.

   - Action: `buf.paste(below=True)`

   - Assert: `buf.lines == ["abc", ""]`, `buf.cursor == (1, 0)`.

3. `test_open_strips_bom_and_save_keeps_it`

   - Setup: `path.write_bytes(b"\xef\xbb\xbfhello\n")`

   - Action: `doc = Document.open(path)`; `doc.buffer.insert_text("x")`; `doc.save()`

   - Assert: `doc.buffer.lines[0] == "hello"`, `doc.encoding == "utf-8-sig"`,

     `path.read_bytes().startswith(b"\xef\xbb\xbf")`.

### `tests/test_editor_core_diff.py`

1. `test_align_rejects_out_of_range_rows`

   - Setup: `result = diff_lines(["a", "b"], ["a", "b"])`

   - Assert: `pytest.raises(IndexError)` covers `align(-1)` and `align(result.a_lines)`.

## IV. Acceptance Commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_project_search.py tests/test_editor_core.py tests/test_editor_core_diff.py -q

.venv\Scripts\python.exe -m pyright yate/editor_core tests/test_project_search.py tests/test_editor_core.py tests/test_editor_core_diff.py

```

Pass criteria: both commands exit with code 0; pytest output shows no failed/error.

## V. Risks and Rollback

- `replace_range` replaces the whole segment and resets the cursor; tests only require correct line structure and single-step undo,

  not preservation of the original cursor column (the cursor is clamped anyway after `replace_all`).

- `_decode` returning `"utf-8-sig"` makes newly saved BOM files keep the BOM; files without BOM take the

  original `"utf-8"` path, behavior unchanged.

- Rollback: this sub-plan is committed separately; on failure just roll back that commit; no cross-file irreversible state.
