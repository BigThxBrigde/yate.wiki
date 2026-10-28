# Hex Enhancement - Plan C (Wave 3): Hex Edit / Replace

## Objective

Add "edit / replace hex values" functionality to the hex view:

1. **Edit mode toggle**: press `e` to enter edit mode, `escape` or `e` to exit edit mode;

2. **Nibble input**: in edit mode, hex digit keys (`0-9`, `a-f`) write byte-by-byte into the current cursor position;

3. **ASCII column sync**: after hex editing, the ASCII column reflects the new byte in real time (printable characters as-is, non-printable as `.`);

4. **Undo stack**: press `u` to undo the last edit, with in-memory byte mapping + undo stack;

5. **Write-back persistence**: press `w` to trigger disk write, injected via the L3 flow layer callback (HexView must not touch the filesystem, R3);

6. **Conflict protection**: before writing, check whether the same path is already open in the text editor (`session.is_open`); conservatively refuse + show a message prompt;

7. **Read-only boundary**: refuse editing when the file is opened read-only or permissions are insufficient.

## Non-Goals

- **No change to hex content format**: the xxd layout (offset + hex + ASCII) remains unchanged;

- **No new command-line entry point**: all edit operations are triggered via key bindings within `HexScreen`;

- **No insert / delete bytes**: only same-length overwrite is supported (file size unchanged);

- **No large-file segmented editing**: maintain the 100MB one-time read limit;

- **No multi-cursor editing**: single-cursor editing, cursor position determined by row / column (byte offset).

## Alternatives and Rejection Rationale

### Option A: HexView writes the file directly (rejected)

- **Approach**: `open(path, "r+b")` + seek + write inside `HexView`;

- **Rejection rationale**:

  - Violates the module docstring declaration ("presentation-only: never touches the filesystem");

  - Violates R3 (`editor_view/*` must not import `yate.editor` / `yate.app`, but writing files requires L3 flow-layer session / workspace coordination);

  - Inconsistent with the existing architectural layering (L2 components should not hold persistence logic).

### Option B: Callback-injected write action (adopted)

- **Approach**: inject a `write_bytes: Callable[[Path, bytes, int, int], None]` callback (offset, new_byte) at `HexScreen` construction, with the implementation provided by `OverlayFlows`;

- **Adoption rationale**:

  - Complies with R3 (HexView does not touch the filesystem; the write action goes through the L3 flow layer);

  - Consistent with the existing `OverlayFlows` injection pattern (`push_screen` / `message` / `session` are all callback-injected);

  - Write logic centralized in `OverlayFlows`, allowing unified handling of conflict detection / TOCTOU protection / error prompts.

### Option C: New `HexEditFlows` flow module (rejected)

- **Approach**: create `flows/hex_flows.py` dedicated to hex editing;

- **Rejection rationale**:

  - Over-engineering: hex editing is simple and does not need an independent flow module;

  - `OverlayFlows` already holds `open_hex_view` / `toggle_hex_view`; the edit write-back logic naturally belongs there;

  - Adding a new module increases architectural complexity and conflicts with the principle "if a function suffices, don't build a class".

### Option D: Share buffer with EditorSession (rejected)

- **Approach**: hex editing directly modifies `EditorSession.doc.buffer`;

- **Rejection rationale**:

  - `TextBuffer` is a text model, while hex editing is a byte model — the two have different semantics;

  - Opening the same path for both text + hex editing simultaneously would cause data races;

  - Conservative strategy: refuse hex editing when the same path is already open in the text editor (`session.is_open` check).

## Step-by-Step Implementation

### Step 1: Edit Mode and Cursor State

**Input**: current state of `yate/editor_view/hexview.py` (`HexView` is read-only, with no cursor state).

**Files to change**:

1. `yate/editor_view/hexview.py`:

   - L1-12: append "hex editing" capability description to the module docstring, noting that write-back goes through callback injection;

   - L47-76: `HexView.__init__` adds new attributes:

     - `self._cursor_pos: int = 0` (byte offset, 0-based);

     - `self._edit_mode: bool = False`;

     - `self._data: bytearray = bytearray(data)` (changed to a mutable byte mapping);

     - `self._undo_stack: list[tuple[int, int]] = []` (`(offset, old_byte)` stack);

   - L47-121: `HexView` adds new methods:

     - `enter_edit_mode()`: `self._edit_mode = True`, `self.refresh()`;

     - `exit_edit_mode()`: `self._edit_mode = False`, `self.refresh()`;

     - `move_cursor(delta: int)`: `self._cursor_pos = max(0, min(self._cursor_pos + delta, len(self._data) - 1))`, `self.refresh()`;

     - `cursor_line() -> int`: `return self._cursor_pos // 16`;

     - `cursor_col() -> int`: `return self._cursor_pos % 16`;

   - L92-106: `render_line` rework:

     - Highlight the current cursor row (background color `surface` or foreground color `accent`);

     - In edit mode, invert the cursor byte (`on_accent` on `accent`).

**Output**: `HexView` supports cursor movement and edit-mode toggling.

**Acceptance commands**:

```powershell

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_hex_view_cursor_move -q

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_hex_view_edit_mode_toggle -q

.venv\Scripts\python.exe -m pyright yate/editor_view/hexview.py

```

Pass criteria: exit code 0, all 2 new cases green, pyright strict zero diagnostics.

### Step 2: Nibble Input and ASCII Sync

**Input**: current state of `yate/editor_view/hexview.py` (`HexView` has cursor state but no input logic).

**Files to change**:

1. `yate/editor_view/hexview.py`:

   - L47-121: `HexView` adds new methods:

     - `edit_nibble(hex_digit: str) -> None`:

       - Validate `hex_digit` is `0-9` / `a-f` / `A-F`;

       - Compute current byte `old_byte = self._data[self._cursor_pos]`;

       - Merge the new value according to the cursor position within the byte (high / low nibble);

       - Record undo: `self._undo_stack.append((self._cursor_pos, old_byte))`;

       - Write: `self._data[self._cursor_pos] = new_byte`;

       - `self.refresh()`;

     - `undo() -> None`:

       - If `self._undo_stack` is non-empty: `offset, old_byte = self._undo_stack.pop()`;

       - `self._data[offset] = old_byte`;

       - `self._cursor_pos = offset`;

       - `self.refresh()`;

   - L123-140: `HexScreen.on_key` rework:

     - In edit mode:

       - `0-9` / `a-f`: call `hex_view.edit_nibble(event.key)`, `event.stop()`;

       - `u`: call `hex_view.undo()`, `event.stop()`;

       - `hjkl` / arrow keys: call `hex_view.move_cursor(delta)` (`h=-1`, `l=+1`, `k=-16`, `j=+16`), `event.stop()`;

       - `escape` / `e`: call `hex_view.exit_edit_mode()`, `event.stop()`;

     - In non-edit mode:

       - `e`: call `hex_view.enter_edit_mode()`, `event.stop()`;

       - Other keys fall-through (R10).

**Output**: in edit mode, nibble input, undo, and cursor movement are supported.

**Acceptance commands**:

```powershell

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_hex_view_edit_nibble -q

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_hex_view_undo -q

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_hex_view_ascii_sync -q

.venv\Scripts\python.exe -m pyright yate/editor_view/hexview.py

```

Pass criteria: exit code 0, all 3 new cases green, pyright strict zero diagnostics.

### Step 3: Write-Back Callback Injection

**Input**: current state of `yate/editor_view/hexview.py` (`HexView` has editing capability but no write-back logic).

**Files to change**:

1. `yate/editor_view/hexview.py`:

   - L14-31: add import `from collections.abc import Callable`;

   - L123-140: `HexScreen.__init__` adds new parameter:

     - `write_bytes: Callable[[Path, bytes, int, int], None] | None = None` (path, data, mtime, size);

     - Store as `self._write_bytes = write_bytes`;

   - L123-140: `HexScreen` adds new method `save() -> None`:

     - If `self._write_bytes is None`: `self._message("write not available", "warn")`, return;

     - Call `self._write_bytes(self._path, bytes(self._hex_view._data), self._mtime, self._size)`;

     - On success: `self._message("saved", "ok")`;

     - On failure (`OSError` / `ValueError`): `self._message(f"save failed: {exc}", "warn")`;

   - L123-140: `HexScreen.__init__` adds new parameters:

     - `mtime: float = 0.0`, `size: int = 0` (recorded from stat at load time, re-checked before write);

   - L123-140: `HexScreen.on_key` rework:

     - `w` key: call `self.save()`, `event.stop()`.

2. `yate/flows/overlay_flows.py`:

   - L185-214: `open_hex_view` rework:

     - At load time record stat `mtime = path.stat().st_mtime`, `size = path.stat().st_size`;

     - When constructing `HexScreen`, pass `write_bytes=self._write_hex_bytes`, `mtime=mtime`, `size=size`;

   - L37-82: `OverlayFlows` adds new method `_write_hex_bytes(path, data, mtime, size) -> None`:

     - Conflict detection: `if self.session.is_open(path) is not None`: `self._message(f"file open in text editor: {path.name}", "warn")`, return;

     - TOCTOU protection: `stat = path.stat()`, `if stat.st_mtime != mtime or stat.st_size != size`: `self._message(f"file modified externally: {path.name}", "warn")`, return;

     - Write: `with open(path, "r+b") as f: f.seek(offset); f.write(data)` (same-length overwrite, offset=0, data is the full byte payload);

     - Error handling: `except OSError as exc`: `self._message(f"save failed: {exc}", "warn")`.

**Output**: `HexScreen` supports triggering write-back via the `w` key, implemented through the `OverlayFlows` callback.

**Acceptance commands**:

```powershell

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_hex_screen_save_writes_bytes -q

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_hex_screen_save_refuses_conflict -q

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_hex_screen_save_refuses_external_modification -q

.venv\Scripts\python.exe -m pyright yate/editor_view/hexview.py yate/flows/overlay_flows.py

```

Pass criteria: exit code 0, all 3 new cases green, pyright strict zero diagnostics.

### Step 4: Read-Only Boundary

**Input**: current state of `yate/flows/overlay_flows.py` (`open_hex_view` reads the file, with no read-only check).

**Files to change**:

1. `yate/flows/overlay_flows.py`:

   - L185-214: `open_hex_view` rework:

     - At load time check `os.access(path, os.W_OK)`; if read-only: `self._message(f"file read-only: {path.name}", "info")`, still open `HexScreen` but with `write_bytes=None` (writing disabled);

     - If writable: pass `write_bytes=self._write_hex_bytes`.

**Output**: read-only files can be browsed but not edited.

**Acceptance commands**:

```powershell

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_hex_view_read_only_refuses_save -q

.venv\Scripts\python.exe -m pyright yate/flows/overlay_flows.py

```

Pass criteria: exit code 0, all 1 new case green, pyright strict zero diagnostics.

### Step 5: Add Test Cases

**Input**: current state of `tests/test_hex_view.py` (13 cases, including 7 added in plan-b).

**Files to change**:

1. `tests/test_hex_view.py`: add 9 cases —

   - `test_hex_view_cursor_move`:

     - arrange: `_ViewHost(b"x" * 32)`, `app.run_test(size=(100, 30))`;

     - act: `view.move_cursor(5)`;

     - assert: `view._cursor_pos == 5`;

   - `test_hex_view_edit_mode_toggle`:

     - arrange: same as above;

     - act: `view.enter_edit_mode()`;

     - assert: `view._edit_mode is True`; `view.exit_edit_mode()`; `assert view._edit_mode is False`;

   - `test_hex_view_edit_nibble`:

     - arrange: `_ViewHost(b"\x00\x00")`, `view._cursor_pos = 0`, `view._edit_mode = True`;

     - act: `view.edit_nibble("a")`, `view.edit_nibble("b")`;

     - assert: `view._data[0] == 0xab`;

   - `test_hex_view_undo`:

     - arrange: `_ViewHost(b"\x00")`, `view._cursor_pos = 0`, `view.edit_nibble("f")`;

     - act: `view.undo()`;

     - assert: `view._data[0] == 0x00`;

   - `test_hex_view_ascii_sync`:

     - arrange: `_ViewHost(b"\x00")`, `view._cursor_pos = 0`, `view.edit_nibble("4")`, `view.edit_nibble("1")` (0x41 = 'A');

     - act: `strip = view.render_line(0)`;

     - assert: ASCII column contains `A` (`strip.text.endswith("A")` or similar);

   - `test_hex_screen_save_writes_bytes`:

     - arrange: `tmp_path / "test.bin"`, write `b"\x00" * 16`, `stat = path.stat()`;

     - act: `screen = HexScreen(path, data, write_bytes=spy, mtime=stat.st_mtime, size=stat.st_size)`, `screen.save()`;

     - assert: `spy.called`, `path.read_bytes() == b"\x00" * 16` (or the edited value);

   - `test_hex_screen_save_refuses_conflict`:

     - arrange: `session.is_open(path)` returns non-`None` (mock);

     - act: `screen.save()`;

     - assert: `message` callback invoked, argument contains `"open in text editor"`;

   - `test_hex_screen_save_refuses_external_modification`:

     - arrange: `mtime` mismatch (mock stat returns a different mtime);

     - act: `screen.save()`;

     - assert: `message` callback invoked, argument contains `"modified externally"`;

   - `test_hex_view_read_only_refuses_save`:

     - arrange: `write_bytes=None`;

     - act: `screen.save()`;

     - assert: `message` callback invoked, argument contains `"not available"`.

**Output**: editing / undo / write-back / conflict protection / read-only boundary all have assertion coverage.

**Acceptance commands**:

```powershell

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py -q

.venv\Scripts\python.exe -m pyright tests/test_hex_view.py

```

Pass criteria: exit code 0, all 22 cases green (6 existing + 7 plan-b + 9 plan-c), pyright strict zero diagnostics.

### Step 6: Smoke Scenario Expansion

**Input**: current state of `tools/smoke_test/scenarios/hexview.py` (3 scenarios, including 1 added in plan-b).

**Files to change**:

1. `tools/smoke_test/scenarios/hexview.py`:

   - Add scenario `_hex_view_edit_and_save`:

     - arrange: `tmp / "edit.bin"`, write `b"\x00" * 16`, `new_app(target=tmp / "edit.bin")`;

     - act: `await run_command(pilot, "hex")`, `await pilot.press("e")` (enter edit), `await pilot.press("4")`, `await pilot.press("1")` (write 0x41), `await pilot.press("w")` (write to disk);

     - assert: `Check("file_written", True, (tmp / "edit.bin").read_bytes()[0] == 0x41)`;

   - Append `Scenario("hex_view_edit_and_save", _hex_view_edit_and_save, ("files", "command"))` to the `SCENARIOS` list.

**Output**: smoke coverage for edit + write-to-disk functionality.

**Acceptance commands**:

```powershell

.venv\Scripts\python.exe -m tools.smoke_test run --jobs 4 --filter hex_view_edit_and_save

```

Pass criteria: exit code 0, all scenarios green.

### Step 7: Sync overview.md

**Input**: current state of `.trae/documents/hex-enh-plans/overview.md`.

**Files to change**:

1. `.trae/documents/hex-enh-plans/overview.md`:

   - Change the plan-c row in the sub-plan index table to `[hex-enh-edit-plan-c.md](hex-enh-edit-plan-c.md)`;

   - Append to the iteration log section: `- 2026-10-24 plan_c design complete: hex edit / replace + write-back + undo + conflict protection.`

**Output**: overview.md reflects the plan-c design status.

**Acceptance commands**:

```powershell

# Pure documentation change, exempt from tests per misc-rules §三

```

Pass criteria: document format conforms to `doc-conventions.md` (relative path references, no drive-letter paths).

## Risk List and Rollback Paths

| Risk | Impact | Rollback path |
|---|---|---|
| `bytearray` replacing `bytes` causes existing test assertions to fail | assertions like `_FULL_LINE_DATA` in `test_hex_view.py` may depend on the `bytes` type | Inspect assertions; change to `bytes(view._data)` comparison where necessary |
| Key-binding conflict in edit mode (`w` is both write and vim movement) | User expects `w` as vim forward-word, but hex view is non-vim | Document explicitly: in hex view edit mode `w` = write, in non-edit mode `w` fall-through |
| TOCTOU protection window too wide | External modification between stat and write could still overwrite | Accept risk: same-length overwrite window is extremely short, and conflict detection already covers 99% of cases |
| Undo stack grows unbounded | Memory usage rises after heavy editing | Add `MAX_UNDO_STEPS = 1000` cap (ref `editor_core/buffer.py:41`); discard oldest when exceeded |
| Callback-injected `write_bytes` signature change | `OverlayFlows` and `HexScreen` coupling deepens | Use `Callable[[Path, bytes, int, int], None]` with an explicit signature; pyright validates at the wiring point |

## Mermaid Diagrams

### Edit Data Flow

```mermaid

flowchart TD

    A[user presses e] --> B[enter_edit_mode]

    B --> C[edit_mode = True]

    C --> D[user types hex digit]

    D --> E[edit_nibble]

    E --> F[record undo]

    F --> G[write to bytearray]

    G --> H[refresh view]

    H --> D

    D -->|u| I[undo]

    I --> J[pop undo stack]

    J --> K[restore old byte]

    K --> H

    D -->|w| L[save]

    L --> M[write_bytes callback]

    M --> N{conflict check}

    N -->|open in text editor| O[refuse + message]

    N -->|externally modified| P[refuse + message]

    N -->|ok| Q[open r+b, seek, write]

    Q --> R[saved message]

```

### Write-Back Sequence Diagram

```mermaid

sequenceDiagram

    participant U as User

    participant HS as HexScreen

    participant OV as OverlayFlows

    participant FS as Filesystem

    U->>HS: press w

    HS->>OV: write_bytes(path, data, mtime, size)

    OV->>OV: session.is_open(path)?

    alt open in text editor

        OV->>HS: refuse + message

    else not open

        OV->>FS: stat(path)

        FS->>OV: st_mtime, st_size

        OV->>OV: mtime/size match?

        alt externally modified

            OV->>HS: refuse + message

        else ok

            OV->>FS: open r+b, seek, write

            FS->>OV: ok

            OV->>HS: saved message

        end

    end

```

## Architecture Boundary Annotations

- **R3**: `hexview.py` does not import `yate.editor` / `yate.app` (maintain status quo); write-back goes through `OverlayFlows` callback injection, HexView must not touch the filesystem;

- **R10**: after consuming a keypress call `event.stop()`; unrecognized keys fall through (in edit mode `0-9`/`a-f`/`u`/`hjkl`/`escape`/`e`/`w` are consumed, others fall through);

- **R11**: `flows/overlay_flows.py` has already registered `yate.editor_view.hexview` (`test_architecture.py:239`); adding edit functionality does not introduce new editor_view import-surface changes;

- **R13**: `HexView` component holds its own theme (maintain status quo);

- **R12**: logging goes through `tracing.get_logger(__name__)` (maintain status quo).

## File Size Assessment

`hexview.py` is currently 140 lines; after adding the edit functionality it is expected to grow to ~400 lines (new cursor state ~30 lines, nibble input ~40 lines, HexScreen rework ~100 lines, render_line highlighting ~30 lines), well below the 800-line threshold, so no split or exemption is needed.

`overlay_flows.py` is currently 302 lines; after adding `_write_hex_bytes` (~30 lines) it is expected to be ~332 lines, below the 800-line threshold.

## Constraints (Hard)

- Comments and docstrings must be in English (misc-rules §四);

- Log lazy `%s` formatting (python-coding-style 4.6);

- pyright strict zero diagnostics;

- No new `Protocol` / `TYPE_CHECKING` / `Any`;

- Document naming: this file `hex-enh-edit-plan-c.md` (wave-3, alphabetical order c);

- Relative path references; no drive-letter paths allowed in document body.
