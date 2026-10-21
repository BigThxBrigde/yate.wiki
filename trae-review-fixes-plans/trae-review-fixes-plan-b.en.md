# plan-b (W-B): Rendering Components and Terminal — 7 Items

- Wave: W-B (depends on W-A completion; runs in parallel with W-C / W-D)

- Exclusive files (**only modify these**): `yate/editor_view/terminal.py`, `yate/editor_view/diff_pane.py`,

  `yate/editor_view/find_replace.py`, `yate/editor_view/chrome.py`, `yate/editor_view/theme_files.py`,

  `yate/editor_view/panes.py`, `yate/editor_term/emulator.py`;

  Tests: `tests/test_terminal.py`, `tests/test_app_terminal.py`, `tests/test_diffview.py`,

  `tests/test_app_find_replace.py`, `tests/test_chrome.py`, `tests/test_theme_files.py`,

  `tests/test_panes.py`, `tests/test_terminal_emulator.py`

- Input: review records §5 M-4, §6 m-1/m-2/m-5/m-12/m-13/m-20

## 1. M-4 (MAJOR, performance) `yate/editor_view/terminal.py:311-315` rebuilds the grid every line

**Root cause**: `render_line(y)` calls `emulator.view_lines(self._scroll)` every line, which copies every one of the full `rows` lines via individual `list(line)` copies (`editor_term/emulator.py:755-778`) → O(rows²·cols) per frame.

**Baseline measurement** (`overview.md` §4): first use a one-off script to time 1000 consecutive `view_lines` calls on an 80×24 grid to obtain and record a baseline; if the 5× / 1 ms criterion cannot be met, this item is downgraded to "registered but not fixed".

**Fix (modify only L2, do not touch the emulator)**: cache one frame snapshot plus an invalidation sequence number inside `TerminalView`:

```python

# inside __init__

self._snapshot: list[list[Cell]] | None = None

self._snapshot_key: tuple[int, int, int, int] = (-1, -1, -1, -1)



def _grid(self) -> list[list[Cell]]:

    key = (self._scroll, int(self.size.width), int(self.size.height), self._grid_seq)

    if self._snapshot is None or key != self._snapshot_key:

        self._snapshot = self.emulator.view_lines(self._scroll)

        self._snapshot_key = key

    return self._snapshot

```

`_grid_seq` is incremented inside `_on_output` (:174-178), the `resize` branch (:215-219), `_on_exit` (:185-189), and `scroll_by` (:302-306) (or directly incremented around `self.refresh()`); `render_line` is changed to `lines = self._grid()`. Note that the `Cell` type comes from `editor_term`, and the `_snapshot` annotation uses `list[list[Cell]] | None` (keep pyright strict zero diagnostics).

**Regression tests** (`tests/test_terminal.py`):

- `test_render_line_reuses_one_grid_snapshot_per_frame` (two `render_line` calls within the same frame invoke `view_lines` only once: count using `monkeypatch`)

- `test_grid_snapshot_invalidates_after_output` (after `feed`, new content appears in the rendered result)

## 2. m-1 (MINOR) `yate/editor_view/diff_pane.py:362-379` inline tab highlight misalignment

**Root cause**: `cells` are expanded by `theme.expand_char` (`\t` → multiple `" "` cells), while `span` only increments on non-empty cells → `span` runs ahead of the real character index, and `_in_spans(inline, span)` reads a misaligned position.

**Fix**: build `cell_char: list[int]` in sync while constructing `cells` (the character index each cell corresponds to; wide-character continuation positions reuse the previous index), and the render loop passes `char_index = cell_char[cell_idx]` to `_in_spans`.

**Regression tests** (`tests/test_diffview.py`):

`test_inline_highlight_lines_up_after_a_leading_tab` (tab indentation + inline changed segment; assert that the colored Segment text range matches, after conversion via `char_to_cell`, the `inline` character range).

## 3. m-2 (MINOR, performance) `yate/editor_view/find_replace.py:102-109,256` `resolve()` during render

**Baseline measurement**: construct 500 `FileMatch` objects and time `_render_results`; if a 30% reduction is not achieved, register but do not fix.

**Fix**: add caching to `_relative`: wrap it with `@functools.lru_cache(maxsize=1024)` as `_relative_cached(path: Path, root: Path | None) -> str`, and have `_relative` delegate to it; document in the docstring that "this is for label purposes; after a rename, the old relative path may be displayed at worst, but it is corrected on the next result rebuild".

**Regression tests**: `tests/test_app_find_replace.py` existing cases staying green is sufficient (behavior unchanged);

add `test_result_labels_are_cached_per_path` (two renders resolve only once, count `Path.resolve` with `monkeypatch`).

## 4. m-5 (MINOR) `yate/editor_term/emulator.py:276` DEL treated as printable

**Fix**: `elif ord(ch) >= 0x20 and ch != "\x7f": self._print(ch)` (or explicitly `elif ch == "\x7f": pass`).

**Regression tests** (`tests/test_terminal_emulator.py`):

`test_del_byte_does_not_advance_the_cursor` (`feed(b"a\x7fb")` → grid is `a b` at positions 0/1, cursor in column 2).

## 5. m-12 (MINOR, performance) `yate/editor_view/chrome.py:181` two `resolve()` calls per redraw

**Baseline measurement**: time `refresh_crumbs` 1000 times on the same path; if reduction is < 30%, register but do not fix.

**Fix**: cache the `root.resolve()` result into an instance field (invalidated when the workspace root changes);

compute `path.resolve()` only once then `relative_to`.

**Regression tests**: `tests/test_chrome.py` existing cases stay green; add `test_breadcrumbs_resolve_root_once` (count).

## 6. m-13 (MINOR) `yate/editor_view/theme_files.py:73` failed theme file `exec` repeated

**Fix**: move `_loaded_theme_files.add(resolved)` before `exec` (or into `finally`), so that a failed file is also recorded in the loaded set and reported only once.

**Regression tests** (`tests/test_theme_files.py`):

`test_a_broken_theme_file_reports_once` (call `load_theme_file` twice on the same path; the second returns `None` and `load_theme_paths` produces only one error).

## 7. m-20 (MINOR) `yate/editor_view/panes.py:530` `compose()` missing return annotation

**Fix**: `def compose(self) -> ComposeResult:` (import this alias from `textual.app`, following the file's existing import grouping).

## Acceptance Commands

```powershell

.\.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.\.venv\Scripts\python.exe -m pytest tests/test_terminal.py tests/test_terminal_emulator.py tests/test_app_terminal.py tests/test_diffview.py tests/test_app_find_replace.py tests/test_chrome.py tests/test_theme_files.py tests/test_panes.py -q --cov-fail-under=0

```

## Risks and Rollback

- Missing an entry in the M-4 cache key would cause "terminal not refreshing" (more severe than performance): the four invalidation paths `feed` / `resize` / `scroll` / `exit` must all be covered, with each case asserted individually; missing even one must not be merged.

- Rollback: `git revert` per item; the four performance items are mutually independent.
