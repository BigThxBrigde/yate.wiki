# Hex Enhancement - Plan B (Wave 2): Goto Address

## Objective

Add a "goto specified address" feature to the hex view:

1. **Address input**: Provide an address input box inside `HexScreen` (Textual `Input`), supporting `0x`-prefixed hexadecimal and plain decimal;

2. **Address parsing and validation**: Parse the input text into an integer address and validate whether it is out of bounds (exceeds file size);

3. **View positioning**: After jumping, scroll to the target line and highlight the target byte so it is visible;

4. **Key triggers**: The `g` or `:` key opens the input box, `enter` submits, and `escape` cancels and closes the input box.

## Non-goals

- **Do not change the hex content format**: The xxd layout (offset + hex + ASCII) remains unchanged;

- **Do not add a command-line entry**: `HexScreen` is a modal, so the main-screen command line is unreachable; address input must be implemented inside the overlay;

- **Do not modify file content**: Jumping is a pure view operation; HexView does not touch the file system (R3);

- **Do not add new architecture rules**: The jump feature does not touch new architecture boundaries; maintain the existing R3/R10/R11/R13.

## Alternatives and Rejection Rationale

### Option A: Command-line `:hex goto <addr>` (Rejected)

- **Approach**: Attach a command-line input on `HexScreen` and parse `:hex goto 0x100`;

- **Rejection rationale**:

  - `HexScreen` is a `ModalScreen`; the main-screen `PromptBar` is obscured, so the command line is unreachable;

  - It would require adding an in-modal command-line mechanism, which is complex and inconsistent with the existing Input pattern of `palette` / `find_replace`;

  - Users expect quick jumping within the hex view; the command-line path is too long.

### Option B: Input box inside overlay (Adopted)

- **Approach**: Embed an `Input` widget inside `HexScreen` (hidden by default); pressing `g` or `:` shows and focuses it, `enter` submits, `escape` cancels;

- **Adoption rationale**:

  - Consistent with the Input usage in existing `palette.py` / `find_replace.py` (L2 components hold their own input);

  - Simple to implement, no new mechanism needed;

  - Short user-interaction path (one-key trigger, enter address, press enter to jump).

### Option C: vim-style `gg` / `G` jump (Rejected)

- **Approach**: `gg` jumps to the file head, `G` to the file tail, and `<addr>G` to the specified line;

- **Rejection rationale**:

  - The hex view is not vim; users expect to jump by address rather than by line number;

  - It would require adding vim mode recognition and count-prefix parsing, which is complex;

  - Inconsistent with the absolute/relative line-number pattern of the existing `prompt_flows.goto_line` (the hex view uses addresses, not line numbers).

## Step-by-Step Implementation

### Step 1: Address Parsing Function

**Input**: None (pure function, no external dependencies).

**Files to modify**:

1. `yate/editor_view/hexview.py`:

   - L1-12: Append a "goto address" capability description to the module docstring;

   - L14-31: Add import `import re`;

   - L36-44: Add a new function `parse_hex_address(text: str, file_size: int) -> int` after the constants section:

     - Strip leading and trailing whitespace;

     - Match the regex `r"^(?:0x)?([0-9a-fA-F]+)$"` (hexadecimal) or `r"^\d+$"` (decimal);

     - Parse as an integer, validate `0 <= addr < file_size`, and raise `ValueError` if out of bounds;

     - Return the address (byte offset).

**Output**: The pure function `parse_hex_address`, independently testable.

**Acceptance commands**:

```powershell

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_parse_hex_address_valid_hex -q

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_parse_hex_address_valid_decimal -q

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_parse_hex_address_out_of_bounds -q

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_parse_hex_address_invalid_format -q

.venv\Scripts\python.exe -m pyright yate/editor_view/hexview.py

```

Pass criteria: Exit code 0, all 4 new test cases green, pyright strict with zero diagnostics.

### Step 2: HexScreen Embedded Input and Jump Logic

**Input**: Current state of `yate/editor_view/hexview.py` (`HexScreen` only handles `q`/`escape`).

**Files to modify**:

1. `yate/editor_view/hexview.py`:

   - L14-31: Add imports `from textual.widgets import Input, Static`, `from textual.containers import Vertical`;

   - L123-140: Refactor `HexScreen`:

     - Change `compose()` to: inside a `Vertical` container, `HexView` + `Input` (default `display=False`, id=`"hex-goto-input"`) + `Static` (hint text, id=`"hex-goto-hint"`, hidden by default);

     - Add attribute `_goto_input: Input | None = None` (obtained via `query_one` after `on_mount`);

     - Add method `show_goto_input()`: show input + hint, focus the input;

     - Add method `hide_goto_input()`: hide input + hint, return focus to HexView;

     - Refactor `on_key()`:

       - `g` or `:` key: if input is not shown, call `show_goto_input()` and `event.stop()`;

       - `escape` key: if input is already shown, call `hide_goto_input()` and `event.stop()`; otherwise `dismiss(None)` and `event.stop()`;

       - `q` key: if input is not shown, `dismiss(None)` and `event.stop()`;

       - All other keys fall through (R10);

     - Add `on_input_submitted(event: Input.Submitted)`:

       - If `event.input.id == "hex-goto-input"`:

         - Call `parse_hex_address(event.value, len(self._data))`;

         - On success: call `hex_view.scroll_to_line(addr // 16)` and `hide_goto_input()`;

         - On failure (`ValueError`): `self._message(f"invalid address: {event.value!r}", "warn")` (requires injecting the message callback, see Step 3);

   - L47-121: Add method `scroll_to_line(line: int)` to `HexView`:

     - Compute `scroll_y = max(0, min(line, self.virtual_size.height - 1))`;

     - Call `self.scroll_to(y=scroll_y, animate=False)`.

**Output**: `HexScreen` supports `g`/`:` to trigger input, `enter` to jump, `escape` to cancel.

**Acceptance commands**:

```powershell

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_hex_screen_goto_input_shows_on_g -q

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_hex_screen_goto_input_submits_and_scrolls -q

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_hex_screen_goto_input_escapes_without_jump -q

.venv\Scripts\python.exe -m pyright yate/editor_view/hexview.py

```

Pass criteria: Exit code 0, all 3 new test cases green, pyright strict with zero diagnostics.

### Step 3: OverlayFlows Injects Message Callback

**Input**: Current state of `yate/flows/overlay_flows.py` (`open_hex_view` passes `path`/`data` to `HexScreen`).

**Files to modify**:

1. `yate/flows/overlay_flows.py`:

   - L185-214: Refactor `open_hex_view`:

     - Pass `message=self._message` when constructing `HexScreen` (new parameter);

   - L216-230: Same for `toggle_hex_view`.

2. `yate/editor_view/hexview.py`:

   - L123-140: Refactor `HexScreen.__init__`:

     - Add parameter `message: Callable[[str, str], None] | None = None`;

     - Store as `self._message = message`;

     - When calling `self._message(...)` inside `on_input_submitted`, check for null (`if self._message is not None`).

**Output**: `HexScreen` can display error messages (address out of bounds / invalid format).

**Acceptance commands**:

```powershell

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py -q

.venv\Scripts\python.exe -m pyright yate/editor_view/hexview.py yate/flows/overlay_flows.py

```

Pass criteria: Exit code 0, existing + new test cases all green, pyright strict with zero diagnostics.

### Step 4: Add Test Cases

**Input**: Current state of `tests/test_hex_view.py` (6 test cases).

**Files to modify**:

1. `tests/test_hex_view.py`: Add 7 test cases—

   - `test_parse_hex_address_valid_hex`:

     - arrange: `text = "0x1a"`, `file_size = 100`;

     - act: `addr = parse_hex_address(text, file_size)`;

     - assert: `addr == 26`;

   - `test_parse_hex_address_valid_decimal`:

     - arrange: `text = "42"`, `file_size = 100`;

     - act: `addr = parse_hex_address(text, file_size)`;

     - assert: `addr == 42`;

   - `test_parse_hex_address_out_of_bounds`:

     - arrange: `text = "0xff"`, `file_size = 100`;

     - act/assert: `with pytest.raises(ValueError, match="out of bounds")`;

   - `test_parse_hex_address_invalid_format`:

     - arrange: `text = "xyz"`, `file_size = 100`;

     - act/assert: `with pytest.raises(ValueError, match="invalid format")`;

   - `test_hex_screen_goto_input_shows_on_g`:

     - arrange: `_ScreenHost()`, `app.push_screen(HexScreen(path, data))`;

     - act: `await pilot.press("g")`;

     - assert: `input.display is True`, `input.has_focus`;

   - `test_hex_screen_goto_input_submits_and_scrolls`:

     - arrange: As above, `await pilot.press("g")`, `await pilot.fill("hex-goto-input", "0x10")`;

     - act: `await pilot.press("enter")`;

     - assert: `hex_view.scroll_offset.y == 1` (16 bytes per line, addr 0x10 = line 1);

   - `test_hex_screen_goto_input_escapes_without_jump`:

     - arrange: As above, `await pilot.press("g")`;

     - act: `await pilot.press("escape")`;

     - assert: `input.display is False`, `hex_view.scroll_offset.y == 0` (no jump performed).

**Output**: Both address parsing and jump interaction have assertion coverage.

**Acceptance commands**:

```powershell

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py -q

.venv\Scripts\python.exe -m pyright tests/test_hex_view.py

```

Pass criteria: Exit code 0, all 13 test cases green (6 existing + 7 new), pyright strict with zero diagnostics.

### Step 5: Smoke Scenario Extension

**Input**: Current state of `tools/smoke_test/scenarios/hexview.py` (2 scenarios).

**Files to modify**:

1. `tools/smoke_test/scenarios/hexview.py`:

   - Add scenario `_hex_view_goto_address`:

     - arrange: `new_app(target=tmp / "a.txt")`, `await run_command(pilot, "hex")`;

     - act: `await pilot.press("g")`, `await pilot.fill("hex-goto-input", "0x10")`, `await pilot.press("enter")`;

     - assert: `Check("svg_shows_offset_row_10", True, _has_offset_row(rows, row=1))` (SVG text contains `00000010:`);

   - Append `Scenario("hex_view_goto_address", _hex_view_goto_address, ("files", "command"))` to the `SCENARIOS` list.

**Output**: Smoke coverage for the jump feature.

**Acceptance commands**:

```powershell

.venv\Scripts\python.exe -m tools.smoke_test run --jobs 4 --filter hex_view_goto_address

```

Pass criteria: Exit code 0, all scenarios green.

### Step 6: Sync overview.md

**Input**: Current state of `.trae/documents/hex-enh-plans/overview.md`.

**Files to modify**:

1. `.trae/documents/hex-enh-plans/overview.md`:

   - Change the plan-b row in the sub-plan index table to `[hex-enh-goto-plan-b.md](hex-enh-goto-plan-b.md)`;

   - Append to the iteration log section: `- 2026-10-24 plan_b design complete: goto address feature (Input box + address parsing + view positioning).`

**Output**: overview.md reflects the plan-b design status.

**Acceptance commands**:

```powershell

# 纯文档变更，按 misc-rules §三 豁免测试

```

Pass criteria: Document format conforms to `doc-conventions.md` (relative path references, no drive-letter paths).

## Risk List and Rollback Paths

| Risk | Impact | Rollback Path |
|---|---|---|
| `Input` misaligned within `HexScreen` | Visual defect; input obscures hex content | Adjust `hex-view.tcss` or `compose()` layout, switch to a `Vertical` container for layering |
| Address-parsing regex misjudges valid input | User input `0x10` is rejected | Adjust the regex and add unit tests covering boundaries (`0x0`, `0xffffffff`, plain `0`) |
| `scroll_to_line` scrolls out of bounds | View jumps to wrong position | Add `max(0, min(line, max_line))` clamping, cover with unit tests |
| `message` callback not injected | Error prompt not displayed | `HexScreen.__init__` defaults `message=None`; check for null before calling |

## Mermaid Diagrams

### Jump Data Flow

```mermaid

flowchart TD

    A[user presses g or :] --> B[show_goto_input]

    B --> C[Input visible + focused]

    C --> D[user types address]

    D --> E{user presses enter}

    E -->|yes| F[on_input_submitted]

    F --> G[parse_hex_address]

    G -->|valid| H[scroll_to_line]

    G -->|invalid| I[message error]

    E -->|escape| J[hide_goto_input]

    H --> K[Input hidden, HexView focused]

    I --> C

    J --> K

```

### Address Parsing State Machine

```mermaid

stateDiagram-v2

    [*] --> Idle

    Idle --> InputVisible: g or :

    InputVisible --> Idle: escape

    InputVisible --> Parsing: enter

    Parsing --> Idle: valid address

    Parsing --> InputVisible: invalid address

    Idle --> [*]: q or escape

```

## Architecture Boundary Annotations

- **R3**: `hexview.py` does not import `yate.editor` / `yate.app` (maintain current state);

- **R10**: After consuming a key press, `event.stop()`; unrecognized keys fall through (`g`/`:`/`escape`/`q`/`enter` are consumed, others fall through);

- **R11**: `flows/overlay_flows.py` has already registered `yate.editor_view.hexview` (`test_architecture.py:239`); adding the jump feature does not introduce new `editor_view` import-surface changes;

- **R13**: The `HexView` component holds its own theme (maintain current state);

- **R12**: Logging goes through `tracing.get_logger(__name__)` (maintain current state).

## File Size Assessment

`hexview.py` is currently 140 lines; after adding the jump feature it is expected to grow to ~250 lines (new `parse_hex_address` ~20 lines, `HexScreen` refactor ~80 lines, `HexView.scroll_to_line` ~5 lines), far below the 800-line threshold, so no split or exemption is needed.

## Constraints (Hard)

- Comments and docstrings must be in English (misc-rules §四);

- Lazy logging with `%s` format (python-coding-style 4.6);

- pyright strict with zero diagnostics;

- Do not add `Protocol` / `TYPE_CHECKING` / `Any`;

- Document naming: this file is `hex-enh-goto-plan-b.md` (wave-2, alphabetical order b);

- Relative path references; drive-letter paths must not appear in the document body.
