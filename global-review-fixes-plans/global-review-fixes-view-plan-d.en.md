# plan-d: `editor_view` Component Fix

- Wave: wave-2 (parallel with plan-c)

- Coverage: W-04 / W-09 / S-07 / S-08 / S-11

- Exclusive file list:

  - `yate/editor_view/cells.py`

  - `yate/editor_view/themes.py`

  - `yate/editor_view/terminal.py`

  - `yate/editor_view/find_replace.py`

  - `yate/editor_view/manual.py`

  - `tests/test_cells.py`

  - `tests/test_theme_palettes.py`

  - `tests/test_manual.py`

  - `tests/test_app_find_replace.py`

- Only modify the files above; do not touch any other files.

## I. Input Facts (source code verified)

- W-04: [cells.py](../../yate/editor_view/cells.py) `cell_offsets` lines 97-118 and

  `char_to_cell` / `cell_to_char` lines 71-94 both advance zero-width characters via `max(1, ...)`,

  while `expand_char` lines 121-134 attaches combining marks to the previous cell.

- W-09: [themes.py](../../yate/editor_view/themes.py) `validate_theme` lines 488-502

  only iterates over the 13 fields of `_MAPPED_COLOR_FIELDS`.

- S-07: [terminal.py](../../yate/editor_view/terminal.py) `_cell_style` /

  `_cursor_style` lines 393-415 use `Any`.

- S-08: [find_replace.py](../../yate/editor_view/find_replace.py) `_render_results`

  lines 249-294 calls `_relative` in the render path, synchronously `resolve()`-ing each hit file.

- S-11: [manual.py](../../yate/editor_view/manual.py) `_load_doc` lines 476-488 only catches

  `OSError`; `UnicodeDecodeError` silently exits the worker with `exit_on_error=False`,

  leaving the loading row stuck permanently.

## II. Step-by-Step Changes

### Step D1: W-04 Unify zero-width character semantics in three places

**File**: `yate/editor_view/cells.py`

Change the non-tab branches of `char_to_cell` / `cell_to_char` / `cell_offsets` to:

```python

        width = cell_width(ch)

        if width == 0 and cells:

            # combining mark attaches to the previous cell (expand_char)

            continue  # or: no cell advance

        cells += max(1, width)

```

Specifically:

- `char_to_cell`: inside the loop body, handle per the above in the `else` branch of `if ch == "\t": ... else: ...`; do not advance when zero-width and a cell already exists.

- `cell_to_char`: likewise do not advance when zero-width and `cells > 0` (the `cells >= cell` check remains at the start of the loop).

- `cell_offsets`: same rule; `offsets[i]` carries over the previous cell's offset for combining marks.

Also update the `cell_offsets` docstring: clarify "zero-width characters (combining marks) occupy 0 cells; when the first character is a combining mark, it degrades to 1 cell per `expand_char`".

### Step D2: W-09 Validate all color fields

**File**: `yate/editor_view/themes.py`

1. Change `from dataclasses import dataclass, field` to

   `from dataclasses import dataclass, field, fields`.

2. Add after the `Theme` class definition and before `_MAPPED_COLOR_FIELDS`:

```python

#: Every color slot on :class:`Theme` (``name`` / ``label`` / ``dark`` /

#: ``extra`` are not colors).  Derived from the dataclass so a new color field

#: cannot silently escape validation.

_COLOR_FIELDS: tuple[str, ...] = tuple(

    f.name for f in fields(Theme)

    if f.name not in ("name", "label", "dark", "extra")

)

```

1. Change `validate_theme`'s `for field_name in _MAPPED_COLOR_FIELDS:` to

   `for field_name in _COLOR_FIELDS:`; update point 3 of the docstring to "every color slot

   declared on Theme parses ... the `_OPAQUE_FIELDS` subset ...".

   The `_OPAQUE_FIELDS` check remains effective only when a field is hit.

### Step D3: S-07 Narrow down `Any`

**File**: `yate/editor_view/terminal.py`

1. `from yate.editor_term import Cell` is already at the top; no new import needed.

2. Add `from yate.editor_view.themes import Theme` (alongside the existing

   `from yate.editor_view import theme`; do not change the package's lazy-import convention, only import the type).

3. Change the two signatures to:

```python

    def _cell_style(cell: Cell, t: Theme) -> Style:

    def _cursor_style(cell: Cell, t: Theme) -> Style:

```

(`Cell`'s attributes `fg/bg/dim/reverse/bold/...` are all concrete types; if pyright complains about

the `Cell.fg` type, defer to the `editor_term` declaration rather than masking it with `Any`.)

### Step D4: S-08 Move relative-path label computation into the search worker

**File**: `yate/editor_view/find_replace.py`

1. Remove `_relative_cached` / `_relative` and the `functools.lru_cache` import (if no longer used).

2. Add a pure function:

```python

def _relative_text(path: Path, root: Path | None) -> str:

    """Workspace-relative display label; bare name outside the root."""

    if root is not None:

        try:

            return path.resolve().relative_to(root.resolve()).as_posix()

        except ValueError:

            pass

    return path.name

```

1. Add `self._labels: dict[Path, str] = {}` in `FindReplaceScreen.__init__`.

2. `_scan` (lines 385-395) returns a triple `(results, truncated, labels)`, where

```python

        labels = {

            fm.path: _relative_text(fm.path, self._workspace.root)

            for fm in results

        }

```

   is executed inside the worker thread.

1. `_run_search` lines 397-404 receives the triple and stores `self._labels = labels`.

2. `_clear_results` also does `self._labels = {}`.

3. In `_render_results` line 272, change to

   `text.append(self._labels.get(fm.path, fm.path.name), style=t.fg_muted)`;

   remove the local `root` variable and the `_relative` call.

### Step D5: S-11 Documentation loading fallback

**File**: `yate/editor_view/manual.py`

Change `_load_doc` lines 478-483 to:

```python

        try:

            source = await asyncio.to_thread(

                load_doc_markdown, self._kind, self._lang

            )

        except Exception as exc:  # noqa: BLE001 - a bad read must not hang the viewer

            log.exception("failed to load the %s", self._title)

            source = f"failed to load the {self._title}: {exc}"

```

## III. New Tests

### `tests/test_cells.py`

1. `test_cell_offsets_keep_a_combining_mark_in_the_previous_cell`

   - Setup: `line = "a\u0301b"`.

   - Assert: `cell_offsets(line) == [0, 1, 1, 2]`.

2. `test_char_to_cell_and_cell_offsets_agree_on_combining_marks`

   - Assert: for each i in `range(len(line) + 1)`, `offsets[i] == char_to_cell(line, i)`.

3. `test_leading_combining_mark_still_occupies_one_cell`

   - Assert: `cell_offsets("\u0301a") == [0, 1, 2]` (consistent with `expand_char`'s first-character degradation).

### `tests/test_theme_palettes.py`

1. `test_validate_theme_rejects_an_invalid_unmapped_color`

   - Setup: `validate_theme(_bad(name="bad-syn", syn_keyword="nope"))`

   - Assert: `any("syn_keyword" in p for p in problems)`.

2. `test_validate_theme_rejects_an_invalid_selection_color`

   - Setup: `_bad(name="bad-selection", selection_bg="not-a-color")`

   - Assert: problems mentions `selection_bg`.

3. `test_set_theme_normalizes_case_and_whitespace`

   - Action: `theme.set_theme("  MoChA  ")`

   - Assert: `theme.active().name == "mocha"`; restore `"mocha"` in `finally`.

### `tests/test_manual.py`

1. `test_unreadable_manual_degrades_to_an_error_row`

   - Setup: `patch("yate.editor_view.manual.load_doc_markdown", side_effect=UnicodeDecodeError("utf-8", b"\xff", 0, 1, "bad"))`

   - Action: Open manual with F8, `wait_until(not loading.display, timeout=15)`

   - Assert: `"failed to load" in screen.query_one("#doc-md", DocBody).source`;

     the screen is still mounted (not crashed).

### `tests/test_app_find_replace.py`

1. The existing "result list shows relative paths" case remains passing (S-08 has no visible behavior change);

   if the existing case does not cover it, add `test_results_show_workspace_relative_labels`:

   - Workspace root `tmp`, file `sub/a.txt` contains a hit;

   - Run a project-wide search, assert the result text contains `sub/a.txt`.

## IV. Acceptance Commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_cells.py tests/test_theme_palettes.py tests/test_manual.py tests/test_app_find_replace.py -q

.venv\Scripts\python.exe -m pyright yate/editor_view tests/test_cells.py tests/test_theme_palettes.py tests/test_manual.py tests/test_app_find_replace.py

```

Pass criterion: both commands exit with code 0.

## V. Risks and Rollback

- The zero-width semantics change alters mouse column→character conversion; after unifying the three functions it aligns with rendering, which is the fix target.

- `_labels` is computed by the worker; the render path no longer stats; theme redraws reuse the same labels.

  Stale labels after a file rename are rebuilt by the next search results (consistent with the original lru comment).

- Manual loading now falls back on all exceptions; the error text is still shown in the body and exceptions are not swallowed (logged via `log.exception`).

- Rollback: this sub-plan is committed separately.
