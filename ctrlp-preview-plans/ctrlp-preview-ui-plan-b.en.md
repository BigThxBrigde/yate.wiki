# plan-b: Preview Pane UI (L2)


> See `overview.md` for the master plan. Prerequisite: plan-a's `FilePreviewConfig`.

> This wave is the only commit with a large surface of change; the existing
> behavior of `enable=False` and commands mode must be preserved byte-for-byte
> and pinned by tests.



## 一、Goals


`PaletteScreen` renders a preview pane in file mode: reads the file under the
current cursor, applies syntax highlighting, controls caching and worker
concurrency, and degrades gracefully for large/binary files — all
self-contained within the component.



## 二、Exclusive File List


- `yate/editor_view/palette.py` (modify)
- `yate/resources/palette-screen.tcss` (modify)
- `tests/test_palette_preview.py` (new)



## 三、Per-File Change Details


### `yate/editor_view/palette.py`


1. **New imports** (each in its own group):

   - `from dataclasses import dataclass` (stdlib group);
   - `from textual.widgets import RichLog` (merged into the existing textual.widgets import line);
   - `from yate.config import FilePreviewConfig` (project group; L2→L0, precedent at `editor_view/terminal.py:23`);
   - `from yate.editor_syntax.engine import tokenize_document` (L2→L0, precedent at `editor_view/editor.py:23`);
   - `from yate.editor_syntax.tokens import Token`.

2. **Preview data record** (module-level, right after `MAX_VISIBLE`):


   ```python

   @dataclass(frozen=True)

   class _PreviewData:

       """Worker-produced preview payload (raw lines + tokens, no widgets)."""



       path: Path

       lines: list[str]

       tokens: list[list[Token]]

       mtime_ns: int

       size: int

       truncated: bool

       note: str | None   # binary / oversize / unreadable explanation

   ```


   `#: preview cache entry cap (FIFO eviction)` `PREVIEW_CACHE_SIZE: int = 16`.

3. **`PaletteScreen.__init__`** adds the keyword argument `preview: FilePreviewConfig`
   (placed after `refresh` and before `**kwargs`), storing `self.preview = preview`;
   also initialize `self._preview_cache: dict[Path, _PreviewData] = ()` — i.e.
   `dict[Path, _PreviewData]` (validity judged by mtime/size recorded inside).
   Add a sentence to the docstring explaining the preview parameter semantics.

4. **`compose()`** transformation:


   ```python

   with Vertical(id="palette"):

       yield Input(...)                       # unchanged

       with Horizontal(id="palette-body"):

           yield Static(id="palette-results") # unchanged

           if self.mode == "files" and self.preview.enable:

               yield PreviewLog(id="palette-preview")

   ```


   - When `position == "left"`, yield preview first then results (DOM order is visual order);
   - Inside compose, set `styles.width = f"{self.preview.size}%"` on `#palette-preview`
     (component owns its own geometry, permitted by R13; coloring still belongs to tcss/theme);
   - `self.add_class("with-preview")` is only called in the preview branch.

5. **`PreviewLog` subclass** (module-level, before `PaletteScreen`):


   ```python

   class PreviewLog(RichLog):  # can_focus=False keeps focus on the input

       can_focus = False

   ```


   (R10: prevents focus stealing via mouse click that leads to duplicate dispatch/lost keys.)

6. **Preview thread function** `_load_preview(path: Path) -> _PreviewData` (method,
   runs inside the worker thread, **touches no widget**):


   - `path.stat()` → on OSError return an empty payload with `note=f"cannot read: {exc}"`;
   - `st_size > max_size` → empty payload with `note=f"file too large (> {max_size} bytes)"`;
   - `not Workspace.is_text_file(path)` → empty payload with `note="(binary file)"`
     (`Workspace` already imported);
   - Read up to `max_lines` lines: `islice(fh, max_lines)` + `rstrip("\n")`,
     after reading check `next(fh, None) is not None` to determine `truncated`;
     tolerate `UnicodeDecodeError` with `errors="replace"` (declared at open time);
   - `filetype = path.suffix.lower().lstrip(".") or "plaintext"`
     (same judgment as `Document.filetype`, without building a Document);
   - `tokens = tokenize_document(lines, filetype)` (pure function, thread-safe;
     skip the call and return `[]` directly when the line list is empty);
   - Return the complete `_PreviewData` (including `stat().st_mtime_ns` / `st_size`).

7. **Trigger `_update_preview()`** (new method):


   - `self.mode != "files" or not self.preview.enable` → return immediately;
   - No selection (`_filtered` empty or in status) → clear preview (`RichLog.clear()`) and return;
   - Take the current `payload: Path`; cache hit (recorded `mtime_ns`/`size` match current `stat()`)
     → directly `_render_preview(cached)`;
   - Miss → show `loading…` (dim) in preview area, start
     `self.run_worker(self._load_preview_worker(path), group="palette-preview",
     exclusive=True, exit_on_error=False)`
     (coroutine wrapper: `await asyncio.to_thread(self._load_preview, path)`
     then return to the UI thread for the callback portion — shaped like `_index_files`);
   - Call sites: end of `refilter()`, and the two cursor-move branches in `on_key`
     (after `_render_results()`).

8. **Worker completion callback** (same coroutine UI segment):

   - `if not self.is_mounted: return` (precedent at palette.py:180);
   - Write to cache: when capacity ≥ `PREVIEW_CACHE_SIZE`, FIFO evict via `pop(next(iter(...)))`;
   - **Race guard**: re-read the current cursor payload; if it differs from the requested path, only write to cache without rendering;
   - Render: `_render_preview(data)`.

9. **`_render_preview(data: _PreviewData)`** (UI thread):

   - `t = theme.active()`; `log_widget = self.query_one("#palette-preview", PreviewLog)`;
   - `note` non-empty → `log_widget.clear(); write(Text(note, style=t.fg_dim))` and return;
   - Assemble Rich Text via `_preview_text(data)`:


     ```python

     for line, row_tokens in zip(data.lines, data.tokens):

         pos = 0

         for tok in row_tokens:

             start, end = min(tok.start, len(line)), min(tok.end, len(line))

             if start > pos:

                 text.append(line[pos:start], style=t.fg)

             text.append(line[start:end], style=t.syntax_style(tok.kind))

             pos = max(pos, end)

         if pos < len(line):

             text.append(line[pos:], style=t.fg)

         text.append("\n")

     ```


     (Column ranges clamped to line length to prevent backend out-of-bounds; lines with no token use `t.fg` for the whole line.)

   - `truncated` → append `f"… truncated at {self.preview.max_lines} lines"` (`t.fg_dim`);
   - After `log_widget.clear()`, a **single** `write(text)`.

10. **`on_mount`**: when file-mode preview is enabled, call `_update_preview()` after
    `_render_results()` (when indexing is incomplete, it goes through the "no selection" clear branch, no side effects).



### `yate/resources/palette-screen.tcss`


Append (existing entries untouched, only add one width line to `#palette-results`):


```tcss

PaletteScreen #palette-results {

    width: 1fr;          /* supplement: fills width when no preview, behavior unchanged */

}

PaletteScreen.with-preview #palette {

    height: 70%;

    max-height: 30;

    width: 90%;

    max-width: 140;

}

PaletteScreen #palette-body {

    height: 1fr;

}

PaletteScreen #palette-preview {

    border-left: tall $panel;

    background: $surface;

    padding: 0 1;

}

```


(Preview width percentage is set at runtime by compose; tcss does not hardcode it.)



### `tests/test_palette_preview.py` (new)


Structure follows `tests/test_diffview.py`: a `_Host(App)` that in on_mount pushes
a constructed `PaletteScreen`, `asyncio.run(scenario())`, with file header
`# tests legitimately poke at screen internals:` + `pyright: reportPrivateUsage=false`;
use `conftest.wait_until` for waiting (worker async completion cannot rely on `pilot.pause()` alone).


Fixtures: create files under tmp_path — `alpha.py` (with `def`/string, assert token coloring),
`beta.md`, a large file (3000 lines, exceeds default max_lines), a binary file (containing `\x00` bytes),
an oversized file (write `max_size` with a small limit config to avoid bulk).


| Test case | Assertion |
|---|---|
| `test_files_mode_composes_preview_pane` | With enable, `#palette-preview` exists; `PaletteScreen` has `with-preview` class; `#palette-body` wraps results+preview |
| `test_disabled_preview_keeps_legacy_dom` | `enable=False`: `query("#palette-preview")` empty, no `with-preview` class, `filtered_count` behavior unchanged |
| `test_commands_mode_has_no_preview` | mode="commands": no preview widget (still pass preview config at construction) |
| `test_preview_follows_cursor` | Two different files hit search → after moving cursor, `wait_until` preview contains second file's content (assert `_PreviewData.path`) |
| `test_preview_shows_syntax_tokens` | Rich Text of `alpha.py` preview has a keyword token span with non-default color (probe: `data.tokens` non-empty + at least one kind ∈ SYNTAX_KINDS) |
| `test_preview_truncates_large_file` | 3000-line file → preview text contains "truncated"; line count ≤ max_lines |
| `test_preview_reports_binary` | Binary file → preview area shows "(binary file)" |
| `test_preview_reports_oversize` | Tiny `max_size` config → "file too large" message |
| `test_preview_cache_hits_without_reread` | Move cursor back and forth on same file → second hit from cache (probe: `_load_preview` call count, monkeypatch counter) |
| `test_preview_position_left_reorders_dom` | `position="left"` → compose order preview before results |



## 四、Architecture Boundary Self-Check


- R3: `palette.py` only adds new L0 downward imports (config / editor_syntax), does not touch
  `yate.editor` / `yate.app` ✓
- R8: `preview: FilePreviewConfig` concrete object injected, no protocol ✓
- R10: no new key path; `PreviewLog.can_focus = False` prevents focus drift ✓
- R12: no `self.log` / `app.log`; if logging needed use module-level `tracing.get_logger` (not expected this wave) ✓
- R13: all coloring via `theme.active()` self-contained; width is geometry not coloring;
  scrollbar `apply_slim_scrollbars(preview)` per-widget injection (inside on_mount, same as manual.py:223),
  no class-level patch ✓
- T1/T2 assertion surface (`editor.py`) zero touch ✓
- R6: no TYPE_CHECKING; no new Protocol ✓



## 五、Acceptance Commands (within worktree)


```powershell

.venv\Scripts\python.exe -m pytest tests/test_palette_preview.py tests/test_config.py -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pyright yate/editor_view/palette.py tests/test_palette_preview.py

```


Expected: all green + 22 architecture cases all green + pyright zero diagnostics.



## 六、Rollback


Merged into a single commit together with plan-c; after revert, `palette.py`/`tcss`
return to original state with no residue (all additions are pure increments; among
the old branches' methods, only `compose` structure changed semantics).
