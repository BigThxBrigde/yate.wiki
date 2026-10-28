# chunked-loading-hex-plan-c（wave-2：hex integration）

## Input

- Main plan [../chunked-loading-plan.md](../chunked-loading-plan.md) §三 Decision 4 (hex-side save) and §二 hex link facts.

- plan-a artifact `yate/editor_core/chunked.py` (`ChunkedBinaryFile`, using the actual signature as verified by plan-a acceptance).

## Goal

Change the hex view data source from a one-shot `read_bytes()` to injecting a `ChunkedBinaryFile` (sharing the same chunking mechanism with the text side); abolish the `MAX_HEX_VIEW_SIZE = 100 MB` cap; change saving from "full overwrite" to "in-place write-back of dirty bytes", keeping the TOCTOU fingerprint gate and conflict gate intact; rendering assertions must be byte-for-byte unchanged.

## Exclusive file list (only change these, do not touch any other files)

- `yate/flows/overlay_flows.py`

- `yate/editor_view/hexview.py`

- `tests/test_hex_view.py`

- `tests/test_overlay_flows_hex.py`

Zero overlap with plan-b.

## Specific changes

### 1. `yate/editor_view/hexview.py`（net change ~±40 lines, total still under 800）

- `HexView.__init__` (:251-275): parameter `data: bytes` → `source: ChunkedBinaryFile`; remove `self._data: bytearray` (:260-262), hold `self._source` instead; `virtual_size` (:273-275) now computed from `source.size` (`(size + 15) // 16`; no content read at construction time — semantics unchanged).

- `render_line` (:383-423): `chunk = self._data[offset:offset+16]` (:396-397) → `chunk = self._source.read(offset, 16)`. All other rendering logic (xxd layout/classification/ASCII column) unchanged.

- Edit path: nibble write `self._data[cursor] = byte` → `self._source.apply_edit(cursor, byte)` (undo stack `(offset, old_byte)` semantics unchanged, :351-368).

- `current_bytes()` (:298-300) removed; add `dirty_edits() -> dict[int, int]` (passes through to source).

- `HexScreen.__init__` (:466-499): `data: bytes` → `source: ChunkedBinaryFile`; `_load_size` initialization uses `source.size`; remove the raw data fallback (:480, :556) — when not mounted, `save()` refuses to write (the `_write_bytes is None` path already exists).

- `HexScreen.save()` (:538-569): `write_bytes` callback signature `(path, data, mtime, size)` → `(path, edits, mtime, size)` (`edits: dict[int, int]`); after success clear the dirty set: `self._source.clear_edits(edits.keys())` (new call, near :565-567); fingerprint refresh logic unchanged.

- Module docstring (:4-7 "data is handed in pre-read") and class docstring updated in sync to reflect chunked source semantics.

### 2. `yate/flows/overlay_flows.py`（±25 lines）

- `open_hex_view` (:186-233): remove the `MAX_HEX_VIEW_SIZE` gate (:208-214) and `data = path.read_bytes()` (:216); instead construct `source = ChunkedBinaryFile(path, size, mtime)` (O(1), no disk read); `HexScreen(path, source, ...)`.

- `_write_hex_bytes` (:235-267) renamed `write_hex_edits` (verbalized): parameter `data: bytes` → `edits: dict[int, int]`; conflict gate (:252-254) and TOCTOU gate (:255-258) kept as-is; write-back section changed to:

```python

with open(path, "r+b") as f:

    for offset in sorted(edits):

        f.seek(offset)

        f.write(bytes((edits[offset],)))

```

- After success, return the new fingerprint (:266-267) unchanged. Empty edits early-return (no-op returns current fingerprint).

- `MAX_HEX_VIEW_SIZE` removed from `hexview.py`; search the whole repo to confirm no residual references.

### 3. Test changes (render assertions byte-for-byte unchanged)

- `tests/test_hex_view.py`: unify the construction helper for the 39 cases into a factory of "given bytes → wrap `ChunkedBinaryFile(path, len(data), 0.0)`" (write a temp file to tmp_path then construct, so the read semantics stay real); keep all assertion targets intact.

- `tests/test_overlay_flows_hex.py`:

  - `test_open_hex_view_rejects_oversize_file` (:208) → rewritten as `test_open_hex_view_accepts_large_file_without_full_read`: mock/large stat size (sparse file in tmp_path), assert HexScreen is pushed and underlying disk-read byte count is bounded (monkeypatch count ≤ 1 block).

  - `test_open_hex_view_stat_precheck_rejects_without_read` (:227): keep the stat precheck semantics (stat failure still rejected, unreadable-path case at :254 unchanged); remove the original "over-limit rejection" assertion.

  - binary open fallback/startup/toggle cases: adapt the construction chain to source, assertions unchanged.

- New:

| Case | Precondition | Action | Assertion |
|---|---|---|---|
| `test_hex_view_renders_from_chunked_source_without_full_read` | 1 MiB file, block 64 KiB, monkeypatch underlying read count | push HexScreen, render first screen | cumulative underlying reads ≤ 2 blocks (independent of file size) |
| `test_hex_screen_save_writes_only_dirty_bytes_inplace` | 1 KiB file source, edit 2 bytes | `save()` | disk-wide diff vs original is exactly 2 bytes; new fingerprint returned; dirty set cleared |
| `test_hex_screen_save_gates_unchanged` | existing two gates | conflict gate / external-modification gate scenario | reject-write behavior and regression lock `test_hex_screen_save_refreshes_fingerprint_for_resave` (:753) semantics unchanged (this case must stay green after adapting its signature) |
| `test_hex_view_edit_undo_roundtrip_chunked` | source injected | e → nibble edit → u | read back original bytes; undo stack semantics unchanged |

## Acceptance commands (run by executor)

```powershell

Set-Location D:\Programming\yate-chunked-loading

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py tests/test_overlay_flows_hex.py -q

.venv\Scripts\python.exe -m pyright yate/flows/overlay_flows.py yate/editor_view/hexview.py tests/test_hex_view.py tests/test_overlay_flows_hex.py

.venv\Scripts\python.exe -m pytest tests/ -q -n auto

```

Pass criterion: all exit codes 0; `test_hex_screen_save_refreshes_fingerprint_for_resave` and the startup end-to-end `test_startup_binary_open_flows_to_hex_screen` must be in scope and green.

## Risks and rollback

- Byte-for-byte render assertions are the behavioral anchor: only swap the data source, zero logic changes inside `render_line`; if any render assertion fails, inspect the source first rather than changing the assertion.

- Sparse large-file test disk behavior on Windows tmp: prefer `tmp_path` + small file + monkeypatch stat size, avoiding a real 100 MB write.

- Rollback: revert both product files hunk by hunk; removing `MAX_HEX_VIEW_SIZE` is a behavioral change (relaxing the cap), so for emergency rollback just restore the constant and the gate hunks.

## Execution log (wave-3 backfill, 2026-10-25)

- Commit: `fba33c8` (`feat(chunked-loading): feed the hex view from the chunked source`).

- Acceptance (measured by executor, independently reviewed and passed by main agent):

  `pytest tests/test_hex_view.py tests/test_overlay_flows_hex.py -q` → 56 passed, exit code 0;

  `pyright yate/flows/overlay_flows.py yate/editor_view/hexview.py tests/test_hex_view.py

  tests/test_overlay_flows_hex.py` → 0 errors, exit code 0;

  `pytest tests/ -q -n auto` → all green, exit code 0;

  anchor cases `test_hex_screen_save_refreshes_fingerprint_for_resave` /

  `test_startup_binary_open_flows_to_hex_screen` independently reviewed and green.

- 5 deviations (all accepted by main agent ruling):

  1. `render_line` fetch line adds EOF length clamp (`min(16, size-offset)`) —

     `ChunkedBinaryFile.read` raises ValueError on out-of-range intervals; without clamping the last line render would always crash;

     this is a necessary part of wiring the data source, with zero changes to the render layout/style logic.

  2. `test_open_hex_view_read_failure_reports` adapted to monkeypatch `ChunkedBinaryFile`

     construction raising OSError (after removing full disk read the original form would necessarily fail), assertion "cannot read" kept intact.

  3. Two legacy gate cases each get one added line `source.apply_edit(0, 0x41)`: empty edits are now a no-op early-return,

     so no edit no longer reaches the gates; new `test_hex_screen_save_gates_unchanged` covers the same semantics.

  4. `test_hex_view_current_bytes_immutable` rewritten alongside the removal of `current_bytes()` as

     `test_hex_view_dirty_edits_returns_copy` (preserving the intent that snapshots cannot be mutated externally).

  5. Undo stack assertion follows measured semantics: one `(offset, old_byte)` record per nibble, two undos return to the original bytes.

- Leftover: none.
