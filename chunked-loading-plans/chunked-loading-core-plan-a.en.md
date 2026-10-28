# chunked-loading-core-plan-a（wave-1：L0 chunking machinery）

## Input

Master plan [../chunked-loading-plan.md](../chunked-loading-plan.md) §二/§三/§四. This plan is a common dependency of the two wave-2 sub-plans.

## Goals

Add a new L0 leaf module `yate/editor_core/chunked.py`: file chunked reading + chunk cache (LRU) + text line prefix-sum index, to be consumed jointly by text segmentation (plan-b) and hex segmentation (plan-c). Pure stdlib, must not import any upper-layer module.

## Exclusive file list

Only modify these two files; do not touch any other files:

- `yate/editor_core/chunked.py` (new)

- `tests/test_chunked.py` (new)

## Detailed design

### `ChunkedTextFile`

```python

CHUNK_SIZE: int = 262_144          # 256 KiB target size per text chunk

SCAN_BATCH_CHUNKS: int = 4         # chunks per scan_next_batch() call



class ChunkedFallback(Exception):

    """File shape cannot be chunk-aligned (CR-only line endings)."""



class ChunkedTextFile:

    # __init__(path: Path, chunk_size: int = CHUNK_SIZE) -> None

    #   - stat(): total_bytes, chunk_count = ceil(total / chunk_size) lower bound

    #   - encoding probe: read first 64 KiB, reuse Document._decode semantics

    #     (BOM -> utf-8-sig -> utf-8 -> locale -> cp1252 -> replace); store

    #     encoding + strip BOM offset for the first chunk

    #   - CR-only guard: first block has b"\r" and no b"\n" -> raise ChunkedFallback

    # metadata (guarded by threading.Lock; scan appends prefix only)

    #   total_bytes: int / scanned_chunks: int / total_lines: int

    #   chunk_start_rows: list[int]  # prefix sums: first row of each chunk

    # scanning (called from a worker thread)

    #   scan_next_batch(batches: int = SCAN_BATCH_CHUNKS) -> bool  # False = done

    # rows (called from the UI thread; loads chunks on demand)

    #   row_count() -> int

    #   chunk_for_row(row: int) -> int          # O(log n) bisect over prefix sums

    #   read_rows(start: int, count: int) -> list[str]   # fills chunk cache

    # internals

    #   _read_chunk_lines(index: int) -> list[str]

    #   - block start = chunk end offsets[index] (chunk 0 = 0 or BOM offset)

    #   - read up to chunk_size bytes; if the last byte is not b"\n" and not

    #     EOF, keep reading until the next b"\n" (chunk boundary == row

    #     boundary; a line longer than chunk_size forms an oversized chunk)

    #   - decode(errors="replace"); normalize trailing "\r\n"/"\r" per row

    #   - LRU cache: dict[int, list[str]] + deque order, max MAX_CACHED_CHUNKS

```

LRU upper-bound constant:

```python

MAX_CACHED_CHUNKS: int = 32        # ~8 MiB text / 2 MiB binary resident cap

```

### `ChunkedBinaryFile`

```python

HEX_BLOCK_SIZE: int = 65_536       # 64 KiB blocks for the hex view



class ChunkedBinaryFile:

    # __init__(path: Path, size: int, mtime: float, block_size: int = HEX_BLOCK_SIZE)

    # read(offset: int, length: int) -> bytes

    #   - block-aligned reads through the LRU cache; dirty edits applied on top

    #   - out-of-range raises ValueError (mirrors parse_hex_address semantics)

    # apply_edit(offset: int, byte: int) -> None      # records into _dirty

    # dirty_edits() -> dict[int, int]                 # offset -> new byte

    # clear_edits(offsets: Iterable[int]) -> None     # after successful save

    # blocks_loaded() -> int                          # test/observability hook

```

Threading discipline: `ChunkedTextFile.scan_next_batch` is called from a worker thread; the rest are called from the UI thread. `threading.Lock` guards the append and read of the index prefix-sum list. The line-content cache is only touched along the `read_rows`/`_read_chunk_lines` (UI thread) path and needs no lock.

## Tests to add (tests/test_chunked.py)

Construction helper: generate deterministic-content files under tmp_path; use a small `chunk_size` (e.g. 64) to trigger multiple chunks. Each case must cover all three elements:

| Case | Precondition | Operation | Assertion |
|---|---|---|---|
| `test_chunked_text_reads_rows_across_chunks` | 1000-line text, chunk_size=64 (multiple chunks) | `read_rows(0, row_count())` concatenated | identical to original `split("\n")` (including final-line-without-newline form) |
| `test_chunked_text_scan_progression` | same as above | loop `scan_next_batch()` until False | `scanned_chunks` monotonically increases to chunk count; `total_lines` final value == line count; `chunk_start_rows` prefix-sum first item is 0 |
| `test_chunked_text_lru_evicts_old_chunks` | chunk_size=64, read > MAX_CACHED_CHUNKS chunks | after triggering eviction, re-read old chunks | content still correct; cache entry count ≤ MAX_CACHED_CHUNKS |
| `test_chunked_text_handles_crlf` | CRLF file (\r\n line endings) | read_rows | line content contains no `\r`; chunk boundary falling between CRLF lines does not split a line |
| `test_chunked_text_strips_utf8_bom` | UTF-8 file with BOM | read_rows(0,1) + encoding | first line has no U+FEFF; encoding == "utf-8-sig" |
| `test_chunked_text_falls_back_on_cr_only` | `\r`-only line-ending file | construct ChunkedTextFile | raises ChunkedFallback |
| `test_chunked_text_chunk_for_row_bisect` | after scanning complete | chunk_for_row(0 / middle / last row / out-of-range) | returns chunk index monotonically non-decreasing; out-of-range negative rows match ValueError/clamp semantics consistent with TextBuffer.line |
| `test_chunked_text_partial_final_chunk` | file tail not ending in \n | read_rows to last row | last line content correct, line count correct |
| `test_chunked_binary_read_random_offsets` | 1 KiB deterministic bytes, block_size=256 | multiple random offset/length read | identical to original bytes slice |
| `test_chunked_binary_dirty_edits_applied_on_read` | same as above | apply_edit two places then read | read bytes reflect edits; dirty_edits() records correctly |
| `test_chunked_binary_block_cache_limits_reads` | same as above | read same region twice, monkeypatch count underlying `read` | second read has zero underlying reads (cache hit) |
| `test_chunked_binary_out_of_range_raises` | size known | read(size+1, 1) | raises ValueError |

## Acceptance commands (run by executor)

```powershell

Set-Location D:\Programming\yate-chunked-loading

.venv\Scripts\python.exe -m pytest tests/test_chunked.py -q

.venv\Scripts\python.exe -m pyright yate/editor_core/chunked.py tests/test_chunked.py

```

Pass criteria: both exit code 0, pyright zero diagnostics.

## Risks and rollback

- New files, no regression surface; rollback = delete the two files.

- Encoding style per `python-coding-style.md`: `from __future__ import annotations`, complete annotations, prose-style docstrings (English), no Any / no print / no logging through this module (pure data machinery, no logging need; if needed then `tracing.get_logger` + lazy % placeholders).

## Execution record (wave-3 backfill, 2026-10-25)

- Commit: `97b13c8` (`feat(chunked-loading): add chunked file access machinery`).

- Acceptance re-check (plan-d executor re-ran 2026-10-25):

  `pytest tests/test_chunked.py -q` → 12 passed, exit code 0;

  `pyright yate/editor_core/chunked.py` → 0 errors, 0 warnings, exit code 0.

- Deviation: none (artifacts consistent with plan §Detailed design: `ChunkedTextFile` / `ChunkedBinaryFile` /

  `ChunkedFallback`, `CHUNK_SIZE=262144` / `SCAN_BATCH_CHUNKS=4` /

  `MAX_CACHED_CHUNKS=32` / `HEX_BLOCK_SIZE=65536` all landed as planned).

- Leftover: none.
