# chunked-loading-text-plan-b (wave-2: text integration)

## Input

- Main plan [../chunked-loading-plan.md](../chunked-loading-plan.md) §三 finalized items 1/2/3/4 (text side).

- plan-a artifacts `yate/editor_core/chunked.py` (`ChunkedTextFile` / `ChunkedFallback`, with the actual signatures as verified after plan-a acceptance).

## Goal

`session.open` routes over-threshold files to a chunked Document; `TextBuffer` is filled incrementally; L3 `ChunkedFlows` orchestrates background scanning and on-demand loading; `EditorView` render triggers the row-load callback; the threshold is configurable via yaterc; `:fullload` explicitly upgrades.

## Exclusive file list (only modify these, do not touch any other files)

- `yate/editor_core/document.py`

- `yate/editor_core/buffer.py`

- `yate/session.py`

- `yate/config.py`

- `yate/yaterc_options.py`

- `yate/commands.py`

- `yate/flows/chunked_flows.py` (new)

- `yate/editor.py`

- `yate/editor_view/editor.py`

- `tests/test_document_chunked.py` (new), `tests/test_session.py`, `tests/test_editor_core.py` (add test cases only), `tests/test_config.py` (add test cases only, if this file exists — at execution time use the actual test file name; if not found, create `tests/test_large_file_option.py`)

Zero overlap with plan-c (`overlay_flows.py` / `hexview.py` / hex tests).

## Specific changes

### 1. `yate/editor_core/buffer.py` (~+35 lines)

- Add field `locked: bool = False` (add one sentence each to the module docstring and class docstring: locked = structural write lock for chunked read-only documents).

- Guard clause: at the entry of every user-facing mutation method `if self.locked: return` — concentrated at the six low-level primitives `_apply_text` (:423), `insert_at_points` (:656), `delete_at_points` (:691), `delete_forward_at_points` (:737), and `set_text` (:164); higher-level wrappers (type_char/insert_newline/delete_*/paste/…) all go through the low-level primitives, so no need to change them individually.

- Add `fill_lines(start: int, rows: list[str]) -> None`: dedicated to chunked filling — **not subject to locked**, no snapshot, no increment to `content_edits` (not a user edit, `modified` stays False), increments `content_version` and extends `self.lines` to `start + len(rows)` (extend with `""` placeholder lines then replace in place). A primitive-level implementation, called by ChunkedFlows.

- Add `rows_loaded(start: int, count: int) -> bool` query: whether this row range has been filled with real content (placeholder empty line = not loaded; convention: filling only happens as "contiguous replacement starting from the first placeholder line", judged using `content_version` and a fill watermark variable `_filled_rows: int`, to avoid scanning line by line).

### 2. `yate/editor_core/document.py` (~+55 lines)

- Add class field `chunked: ChunkedTextFile | None = None` (default None in `__init__` params; `from yate.editor_core.chunked import ...` is an L0 intra-package absolute import, compliant).

- Add `open_chunked(cls, path: Path | str, chunk_size: int = CHUNK_SIZE) -> Document`:

  1. `chunked_file = ChunkedTextFile(path, chunk_size)` (`ChunkedFallback` propagates upward, caller falls back to `open`);

  2. `doc = cls(p, TextBuffer())`; `doc.chunked = chunked_file`; `doc.buffer.locked = True`; `doc.eol` takes the pre-scanned first-chunk EOL statistics (progressive, final value shares the same semantics as `_dominant_eol`); `encoding` takes chunked_file.encoding;

  3. `doc.buffer.move_doc_start()`;

  4. return (at this point lines are empty placeholders, `line_count == 0`, filled with the first chunk by ChunkedFlows).

- Add `promote_to_full(cls-level not needed, instance method) -> None`: used by `fullload` — read the whole file (reusing `open`'s decode/EOL path), replace `self.buffer` with a full `TextBuffer(text)`, `self.chunked = None`, `locked = False`, re-record `_saved_edits/_saved_lines`.

- `save()` (:200) entry guard clause: `if self.chunked is not None: raise` (or report the error via flows; a chunked read-only document should never reach save — `:w` on a locked document is intercepted by the read-only layer, here a defensive assertion using `RuntimeError`).

- `modified`: in chunked mode `content_edits` is always equal to `_saved_edits` (fill_lines does not increment) → the O(1) path is naturally False, no branch needed.

### 3. `yate/session.py` (~+12 lines)

- `EditorSession` already holds config (constructor param, existing `apply_buffer_options` consumes tab_width, :72-83; at execution time verify the exact holding form of the config reference, and obtain `config.large_file_threshold` following the same pattern).

- `open` (:97-116) and `open_async` (:118-139): within the `path.exists()` branch, before `Document.open`, judge `st = path.stat(); if st.st_size > threshold: doc = Document.open_chunked(path)`; after catching `ChunkedFallback`, fall back to `Document.open(path)`. The stat for `open_async` is merged into the existing `_inspect` thread task (returns a 3-tuple).

### 4. `yate/config.py` + `yate/yaterc_options.py` (~+40 lines)

- Following the `file_preview` dict shape: `@dataclass LargeFileConfig`, field `threshold: int = 8_388_608` (8 MiB; 0 allowed = disable chunking; range 0 or [1_048_576, 1_073_741_824]); `YateConfig` adds a `large_file: LargeFileConfig` field; register `large_file` in `KNOWN_OPTIONS`.

- `yaterc_options.py` adds `_extract_large_file` (parses dict option, illegal values go into `config.errors`, wording aligned with `_extract_file_preview` :394-407), and calls it at the tail of the dict section in `_extract_options` (near :538-540).

- `:set` table: do not add a SetOption (threshold takes effect at next restart; recorded in the manual).

### 5. `yate/flows/chunked_flows.py` (new, L3 flow module, ~120 lines)

`ChunkedFlows` (§三.8 list: holds no App handle; construction injection, all dependencies via `__init__`):

```python

class ChunkedFlows:

    # __init__(

    #     ensure_view_refresh: Callable[[], None],   # -> editor_view refresh

    #     message: Callable[[str, str], None],       # status line

    #     spawn: Callable[..., object],              # editor.run_worker (verb injection, IKJB0Q)

    # ) -> None

    # attach(doc: Document, view_row_probe: Callable[[int], None]) -> None

    #   - binds the active chunked doc; resets scan state; kicks the initial

    #     fill (first chunk, synchronous) + background scan worker

    # ensure_row(row: int) -> None

    #   - called from EditorView render path; dedups per row watermark;

    #     loads the owning chunk synchronously if missing (≤ CHUNK_SIZE read)

    #     and fills; heavy prefetch stays on the scan worker

    # promote_to_full() -> None

    #   - :fullload handler: doc.promote_to_full() + message

```

- Background scan worker: `spawn` (Editor injects `run_worker`) loops `chunked.scan_next_batch()` → `buffer.fill_lines(...)` the newly scanned chunk's rows (only advances the index and watermark, does not prefill content — content is still read on demand) → `ensure_view_refresh()` after completion. Scan vs fill responsibilities: **scan builds the index** (line-number correctness), **fill only fills content when ensure_row is reached** (memory cap).

- `fill_lines` watermark: the filled range must be consistent with the `rows_loaded` judgment (advance contiguously, no gaps).

### 6. `yate/editor.py` (L3 assembly, ~+15 lines)

- Declare class attribute `chunked_flows: ChunkedFlows | None = None` (type annotation + None initial value, §三.8.2).

- Construct within `_build_*` factories (§三.8.3): inject `ensure_view_refresh=ed.<view refresh entry>`, `message=<message line callback>`, `spawn=ed.run_worker` (verb injection); sync the `__init__` assembly order comment.

- Hook after successful open: after the success path of `_open_document` (document_flows is not in the exclusive list — the hook point goes in `Editor`: does `ed.document_flows` already have an after-open callback seam? At execution time verify the call chain of `_after_open` (document_flows.py:250-261); if modifying document_flows.py is required to hook, **stop and report to the main agent** to revise the exclusive list — do not expand files on your own).

- Read-only layer confirmation: edit interception for chunked docs reuses the existing read-only mechanism (shape of `document_flows.py:432-437`); at execution time verify the existing key path for locked/read-only in EditorView; if EditorView needs an explicit read-only query, add it via a constructor-injected callback (editor_view/editor.py is within the exclusive list).

### 7. `yate/editor_view/editor.py` (L2, ~+18 lines)

- `__init__` adds keyword param `ensure_row: Callable[[int], None] | None = None` (default None = current behavior, zero changes to all existing constructions).

- `render_line` (:345-381): after `y += self.scroll_offset.y` and before `buf.lines[y]`: `if self._ensure_row is not None: self._ensure_row(y)`. Unloaded row = empty string → goes through the existing render path showing blank (:377 out-of-bounds branch handles progressive line_count).

- R3 compliant: only adds callback param, no upward import.

### 8. `yate/commands.py` (~+8 lines)

- `:fullload` command: `reg("fullload", _fullload, "promote the chunked document to a fully loaded editable buffer")`; `_fullload` calls `editor.chunked_flows.promote_to_full()` (no-op + hint for non-chunked documents).

## Tests to add

`tests/test_document_chunked.py` (new):

| Case | Setup | Action | Assertion |
|---|---|---|---|
| `test_open_chunked_fills_first_chunk_and_locks` | small file (inject small chunk_size) | `Document.open_chunked` | `doc.chunked is not None`; `buffer.locked is True`; first chunk rows filled (rows_loaded(0,n) True range) |
| `test_fill_lines_progresses_watermark_without_edits` | chunked doc | fill_lines chunk by chunk | `content_edits` unchanged; `modified is False`; `rows_loaded` watermark advances monotonically |
| `test_locked_buffer_rejects_all_edits` | locked TextBuffer | type_char/insert_newline/delete_lines/set_text/insert_at_points | all no-op (lines/cursors unchanged, no exception raised) |
| `test_promote_to_full_restores_editing` | chunked doc (first chunk already filled) | promote_to_full | `chunked is None`, `locked is False`, `get_text()` identical to disk, `modified is False` |
| `test_save_raises_on_chunked_document` | chunked doc | `doc.save()` | raises RuntimeError |
| `test_open_chunked_fallback_on_cr_only` | CR-only file | `Document.open_chunked` | raises ChunkedFallback (session-layer fallback tested separately) |

`tests/test_session.py` additions:

| Case | Setup | Action | Assertion |
|---|---|---|---|
| `test_open_uses_chunked_document_above_threshold` | config.large_file.threshold=0 disables, otherwise tiny threshold + generated file | `session.open` | returns doc.chunked is not None |
| `test_open_full_load_below_threshold` | threshold 0 (disabled) | `session.open` | doc.chunked is None, behavior consistent with current |
| `test_open_async_uses_chunked_document_above_threshold` | same as above, async version | `session.open_async` | equivalent to sync version |
| `test_open_falls_back_to_full_on_cr_only` | CR-only file + small threshold | `session.open` | returns full doc (chunked is None) with correct content |

config option (verify file name at execution time):

| Case | Action | Assertion |
|---|---|---|
| `test_large_file_threshold_option_round_trip` | rc text `large_file = {"threshold": 16777216}` → load_config | `config.large_file.threshold == 16_777_216`; errors empty |
| `test_large_file_threshold_rejects_bad_values` | `{"threshold": 512}` and `{"threshold": "big"}` | into `config.errors`; config field stays default |

flows/Editor (add if existing flows test infra is reusable; do not force-build if not):

| Case | Setup | Action | Assertion |
|---|---|---|---|
| `test_editor_view_ensure_row_called_for_visible_rows` | EditorView with recording ensure_row injected | render_line visible rows | callback-received row is within viewport range |
| `test_chunked_flows_ensure_row_fills_requested_chunk` | ChunkedFlows attach chunked doc | ensure_row(last row) | corresponding chunk filled, rows_loaded True |

## Acceptance commands (run by executor)

```powershell

Set-Location D:\Programming\yate-chunked-loading

.venv\Scripts\python.exe -m pytest tests/test_document_chunked.py tests/test_session.py tests/test_editor_core.py -q

.venv\Scripts\python.exe -m pytest tests/ -q -n auto

.venv\Scripts\python.exe -m pyright yate/ tests/

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

Pass criteria: all exit codes 0; the 36 architecture cases must not have new violations caused by this plan (watch `test_no_unregistered_upward_imports` / `test_flow_modules_hold_no_app_handle` / `test_source_files_within_size_threshold` closely).

## Risks and rollback

- buffer.py / editor.py (L3) are exemption-list members: after changes, synchronously update `architecture-boundaries.md` §三.7 corresponding entry line counts and `SIZE_EXEMPT_FILES` in `tests/test_architecture.py` (both in sync, §三.7 mandatory).

- editor_view/editor.py: if it exceeds 800 lines after changes, evaluate split/exemption and report first; do not silently cross the line.

- Rollback: this plan's changes are concentrated in the 9 product files listed, revert hunk by hunk; the `large_file` option defaults to 8 MiB when not written in rc — if during execution the default-on is judged risky, the rollback point = change the default threshold to `0` (disabled) to stay behavior-neutral, register the deviation for the main agent to decide.

## Execution log (wave-3 backfill, 2026-10-25)

- Commit: `3af0126` (`feat(chunked-loading): wire chunked documents into the text pipeline`,

  15 files +912/-29, including `:w`/`:saveas` interception).

- Acceptance (executor measured, main agent independently reviewed and passed): target set pytest exit code 0 (19 new cases),

  full `pytest tests/ -q -n auto` exit code 0, `pyright yate/ tests/` 0 diagnostics,

  `tests/test_architecture.py` 37 green.

- 7 deviations (main agent ruled all accepted): locked guard clause per "entry of every user-facing mutation method"

  measured expanded to 15 methods + 2 primitives; `open_chunked` also sets `read_only` (reuses read-only interception layer,

  `:w` pre-check depends on it); `extend_placeholders` independent of `fill_lines` (watermark contract) +

  `_fill_lock` serialization; ChunkedFlows injection surface 5 items (`active_doc` / `mounted` needed

  for correctness); `chunked_flows` class attribute non-Optional (consistent with sibling flows); eol

  probed from first 64 KiB of file (public API constraint); first-chunk fill case action includes attach.

- Disposition of 3 reported unresolved items (main agent): ① `:saveas` leaked RuntimeError on chunked docs

  → fixed (`_submit_save_as` chunked pre-check interception + guide to `:fullload`, placeholder rows written to disk

  is a data-corruption risk), and added pilot case `test_saveas_refuses_chunked_document`;

  ② `architecture-boundaries.md` `chunked_flows.py` registration completed (§一 L3 /

  R11 / guard-line three places); ③ editor.py 1193 lines stays exempt, big-module-split filed separately.

- Follow-up fix (found during plan-d integration, executed by executor-b, commit `c391a22`):

  `ChunkedFlows.start_scan` ran as a sync function on Textual's async worker path —

  `run_worker` defaults to `thread=False`, `WorkerError` ("Request to run a non-async

  function as an async worker") was silently swallowed by `exit_on_error=False`, so the background scan

  never advanced (measured: opening a 9 MB log, `line_count` stuck at first chunk 2703 lines); after changing

  to async worker form, the scan advanced normally. This defect was exposed in plan-d's smoke scenario

  `chunked_text_open_and_scroll` on first integrated run; plan-b's unit tests did not cover

  the "worker actually advances line_count" path.

- Acceptance re-check (after fix, plan-d executor reran):

  `pytest tests/test_document_chunked.py tests/test_chunked.py -q` → 23 passed,

  exit code 0; `pyright yate/editor_core/chunked.py yate/flows/chunked_flows.py

  yate/editor_core/document.py` → 0 errors, exit code 0.

- Leftover: none.
