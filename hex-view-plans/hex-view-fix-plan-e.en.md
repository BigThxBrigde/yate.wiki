# Hex View - Plan E: Review Fixes (W1-W4 + S1 TODO)

## Goal

Fix the 4 WARNINGs found during review (dual perspective of python-code-review + pr-review); SUGGESTIONs are registered as TODOs per discipline and not fixed.

## Non-Goals

- No new hex view features added;

- No change to wave structure (wave-1..4 already completed).

## Input

- `yate/editor_view/hexview.py:41-44` (incorrect `_CONTENT_WIDTH` formula);

- `yate/flows/overlay_flows.py:196-207` (`read_bytes()` before the size gate);

- `yate/flows/document_flows.py:230-236` (binary branch of `_open_document_async` has zero unit tests);

- `yate/flows/overlay_flows.py:211-222` (empty session `:hex` crash);

- `yate/editor_view/hexview.py:69` (`self._path` only written, never read).

## Exclusive File List

- `yate/editor_view/hexview.py` (W1 formula fix + S1 registration);

- `yate/flows/overlay_flows.py` (W2 stat precheck + W4 empty-session guard + comment fix);

- `tests/test_overlay_flows_hex.py` (W3 async case + W4 empty-session case);

- `tests/test_hex_view.py` (W1 full-line width assertion).

## Specific Changes

### W1: Fix the `_CONTENT_WIDTH` Formula

**Location**: `yate/editor_view/hexview.py:41-44`

**Current logic**:

```python

#: Fixed content width of a full line: 8 offset digits + ``:`` + space +

#: 2 groups of 8 bytes (16 hex chars each, 2 spaces between groups) +

#: 2 spaces + 16 ASCII chars.

_CONTENT_WIDTH: int = 9 + 1 + 2 * (2 * _BYTES_PER_LINE) + 2 + _BYTES_PER_LINE

```

**Problem**: Computes 92, but an actual full line is 62 columns (offset 9+1=10 + hex 16*2 + 2 between groups = 34 + 2 + ASCII 16).

**New logic**:

```python

#: Fixed content width of a full line: 8 offset digits + ``:`` + space +

#: 2 groups of 8 bytes (16 hex chars each, 2 spaces between groups,

#: total 34 chars) + 2 spaces + 16 ASCII chars.

_CONTENT_WIDTH: int = 9 + 1 + (2 * _BYTES_PER_LINE + 2) + 2 + _BYTES_PER_LINE

```

**Test**: Add `test_hex_view_full_line_width_is_62` to `tests/test_hex_view.py`:

```python

def test_hex_view_full_line_width_is_62() -> None:

    """A full 16-byte line renders exactly 62 columns (offset + hex + ASCII)."""

    from yate.editor_view.hexview import _CONTENT_WIDTH

    assert _CONTENT_WIDTH == 62

```

**Acceptance**:

```powershell

cd D:\Programming\yate-hex-view

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py::test_hex_view_full_line_width_is_62 -q

```

### W2: Size Gate via stat Precheck

**Location**: `yate/flows/overlay_flows.py:196-207`

**Current logic**:

```python

try:

    data = path.read_bytes()

except OSError as exc:

    self._message(f"cannot read {path.name}: {exc}", "warn")

    return

if len(data) > MAX_HEX_VIEW_SIZE:

    self._message(

        f"file too large for hex view: {path.name} "

        f"(> {MAX_HEX_VIEW_SIZE} bytes)",

        "warn",

    )

    return

```

**Problem**: A 10GB file is read fully into memory before being rejected, and `MemoryError` (not an OSError) would pass through uncaught.

**New logic**:

```python

try:

    size = path.stat().st_size

except OSError as exc:

    self._message(f"cannot stat {path.name}: {exc}", "warn")

    return

if size > MAX_HEX_VIEW_SIZE:

    self._message(

        f"file too large for hex view: {path.name} "

        f"(> {MAX_HEX_VIEW_SIZE} bytes)",

        "warn",

    )

    return

try:

    data = path.read_bytes()

except OSError as exc:

    self._message(f"cannot read {path.name}: {exc}", "warn")

    return

```

**plan-c deviation registration**: plan-c originally designed a synchronous `read_bytes()` (consistent with the `open_diff` synchronous-read precedent). W2 changes to stat precheck + synchronous read, still not introducing worker injection (to avoid expanding the wiring surface), rationale: `open_diff` (`overlay_flows.py:132`) also does a synchronous `Document.open` within overlay_flows, so keeping synchronous read is consistent with the existing precedent.

**Test**: Add `test_open_hex_view_stat_precheck_rejects_without_read` to `tests/test_overlay_flows_hex.py`:

```python

def test_open_hex_view_stat_precheck_rejects_without_read(

    tmp_path: Path, monkeypatch: pytest.MonkeyPatch

) -> None:

    """A file beyond the size gate is refused via stat, read_bytes never called."""

    big = tmp_path / "big.bin"

    big.write_bytes(b"x" * 8)

    monkeypatch.setattr("yate.flows.overlay_flows.MAX_HEX_VIEW_SIZE", 4)

    read_called: list[bool] = []

    original_read_bytes = big.read_bytes

    def fake_read_bytes() -> bytes:

        read_called.append(True)

        return original_read_bytes()

    monkeypatch.setattr(big, "read_bytes", fake_read_bytes)

    app = _FakeApp()

    messages: list[tuple[str, str]] = []

    flows = _make_flows(app, messages)



    flows.open_hex_view(big)



    assert app.pushed == []

    assert read_called == []  # read_bytes never called

    assert messages[0][0].startswith("file too large for hex view: big.bin")

```

**Acceptance**:

```powershell

cd D:\Programming\yate-hex-view

.venv\Scripts\python.exe -m pytest tests/test_overlay_flows_hex.py::test_open_hex_view_stat_precheck_rejects_without_read -q

```

### W3: Add Unit Test for async Binary Branch

**Location**: `yate/flows/document_flows.py:230-236` (binary branch of `_open_document_async`)

**Problem**: Zero unit tests (coverage miss).

**Test**: Add `test_binary_open_async_pushes_hex_screen` to `tests/test_overlay_flows_hex.py`

(main-agent correction: the async public entry point of DocumentFlows is `open_path_async` (document_flows.py:285),

there is no `open_document_async`; after binary handoff `open_path_async` returns `False` and reports no message):

```python

def test_binary_open_async_pushes_hex_screen(tmp_path: Path) -> None:

    """An async binary open with a bound opener forwards the path to it."""

    binary = tmp_path / "thing.bin"

    binary.write_bytes(_BINARY_BYTES)

    session = EditorSession(YateConfig())

    opened: list[Path] = []

    messages: list[tuple[str, str]] = []

    flows = _make_doc_flows(

        session, messages, open_hex_view=opened.append

    )



    async def scenario() -> bool:

        return await flows.open_path_async(binary)



    result = asyncio.run(scenario())



    assert opened == [binary]

    assert messages == []

    assert result is False  # hex handoff reports "not a document" to callers

```

**Acceptance**:

```powershell

cd D:\Programming\yate-hex-view

.venv\Scripts\python.exe -m pytest tests/test_overlay_flows_hex.py::test_binary_open_async_pushes_hex_screen -q

```

### W4: Empty-Session `:hex` Guard

**Location**: `yate/flows/overlay_flows.py:211-222`

**Current logic**:

```python

def toggle_hex_view(self) -> None:

    """Toggle between text view and hex view for the active document."""

    if isinstance(self._current_screen(), HexScreen):

        self._pop_screen()

        return

    doc = self.session.doc

    # session.doc is a non-optional property (raises on empty docs) --

    # the only guard needed is the unsaved-buffer one.

    if doc.resolved_path is None:

        self._message("cannot hex view an unsaved buffer", "warn")

        return

    self.open_hex_view(doc.resolved_path)

```

**Problem**: On an empty session (`session.docs` is empty) executing `:hex` → `session.doc` raises IndexError that passes through `run_command`.

**New logic**:

```python

def toggle_hex_view(self) -> None:

    """Toggle between text view and hex view for the active document."""

    if isinstance(self._current_screen(), HexScreen):

        self._pop_screen()

        return

    if not self.session.docs:

        self._message("no document open", "warn")

        return

    doc = self.session.doc

    # session.doc is a non-optional property (safe after the docs-empty

    # guard above); the only remaining guard is the unsaved-buffer one.

    if doc.resolved_path is None:

        self._message("cannot hex view an unsaved buffer", "warn")

        return

    self.open_hex_view(doc.resolved_path)

```

**Comment fix**: The comment at `overlay_flows.py:217-218` "session.doc is a non-optional property (raises on empty docs) -- the only guard needed is the unsaved-buffer one" is corrected to "session.doc is a non-optional property (safe after the docs-empty guard above); the only remaining guard is the unsaved-buffer one".

**Test**: Add `test_toggle_hex_view_empty_session_warns` to `tests/test_overlay_flows_hex.py`:

```python

def test_toggle_hex_view_empty_session_warns() -> None:

    """:hex on an empty session (no docs) warns and does not crash."""

    session = EditorSession(YateConfig())

    assert session.docs == []

    app = _FakeApp()

    messages: list[tuple[str, str]] = []

    flows = _make_flows(app, messages, session=session)



    flows.toggle_hex_view()



    assert app.pushed == []

    assert app.pops == 0

    assert messages == [("no document open", "warn")]

```

**Acceptance**:

```powershell

cd D:\Programming\yate-hex-view

.venv\Scripts\python.exe -m pytest tests/test_overlay_flows_hex.py::test_toggle_hex_view_empty_session_warns -q

```

### S1: Register TODO (Not Fixed)

**Location**: `yate/editor_view/hexview.py:69` (`self._path` only written, never read)

**Handling**: Register in the "Leftover TODOs" section at the end of plan-e; later a filename header may be rendered or the parameter removed.

## Output

- `_CONTENT_WIDTH` formula corrected to 62;

- stat precheck size gate (avoids reading entire large file);

- async binary branch unit test coverage;

- empty-session `:hex` guard;

- S1 TODO registered.

## Acceptance Commands (Full Regression)

```powershell

cd D:\Programming\yate-hex-view

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py tests/test_overlay_flows_hex.py -q -n auto

.venv\Scripts\python.exe -m pyright yate/editor_view/hexview.py yate/flows/overlay_flows.py tests/test_overlay_flows_hex.py tests/test_hex_view.py

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

Pass criteria:

- pytest exit code 0, all cases pass;

- pyright zero diagnostics;

- architecture tests show no new violations.

## Risk List

| Risk | Mitigation |
|---|---|
| stat precheck introduces a new OSError path | Explicit try/except around stat, report "cannot stat" warning |
| Empty-session guard conflicts with existing `session.doc` semantics | Guard placed before `session.doc`, does not change existing semantics |
| async case duplicates existing sync case | Same shape but exercises the async path, covering lines 230-236 |

## Rollback Path

Restore the original versions of `hexview.py` / `overlay_flows.py` + delete the newly added tests to roll back.

## Touched Architecture Boundaries

- None (this wave only fixes existing logic, adds no new import wiring).

## Leftover TODOs

- **S1**: `hexview.py:69` `self._path` only written, never read — later a filename header may be rendered or the parameter removed (registered as TODO, not fixed in this wave).

- **S2** (added in re-review 2026-10-24, SUGGESTION): `overlay_flows.py:210-212` read fallback line not covered —

  adding a directory-path case (`open_hex_view(tmp_path)` → "cannot read") would cover the line and lock down directory semantics simultaneously.

- **S3** (added in re-review 2026-10-24, SUGGESTION): residual TOCTOU window between stat/read (if the file grows after stat, the limit is no longer rechecked) — adding a `len(data) > MAX` recheck after read would fully close it; the main harm in W2 is already removed.

- **Existing flake (not changed by this branch)**: `tests/test_app_panes.py::test_split_independent_cursors_and_navigation`

  occasionally fails under parallel load with `assert 0 == 2`; passes with `-n 1`, green on rerun; this file is untouched by this task,

  recommend filing a separate issue to fix the test (re-review note, 2026-10-24).

## [Execution] [Review] Iteration Log Section

### [Execution] wave-5 (2026-10-24)

W1-W4 all landed; S1 registered but not fixed per discipline. Acceptance commands measured:

- `pytest tests/test_hex_view.py tests/test_overlay_flows_hex.py -q -n auto` → 20 passed, EXIT=0;

- `pytest tests/test_hex_view.py::test_hex_view_full_line_width_is_62` and 3 other individual acceptances

  (merged into one pytest invocation, each visible individually) → 4 passed, EXIT=0;

- `pyright yate/editor_view/hexview.py yate/flows/overlay_flows.py

  tests/test_overlay_flows_hex.py tests/test_hex_view.py` → 0 errors / 0 warnings, EXIT=0;

- `pytest tests/test_architecture.py -q` → 36 passed, EXIT=0;

- full `pytest tests/ -q -n auto` → EXIT=0 (1 existing skip, no failures).

Deviation log (3 items, all implementation-layer adaptations of the plan draft, design unchanged):

1. **W2 test draft's Path patch approach infeasible**: the draft

   `monkeypatch.setattr(big, "read_bytes", fake)` actually raised

   `AttributeError: 'WindowsPath' object attribute 'read_bytes' is read-only`

   (Path instance attributes are read-only). Changed to class-level patch

   `monkeypatch.setattr(Path, "read_bytes", fake_read_bytes)` (pytest standard practice,

   auto-restored); the test intent "read_bytes never called" is unchanged.

2. **Existing unreadable test assertion updated alongside** (within exclusive file list): after W2 a missing file

   dies at the stat precheck, so `test_open_hex_view_unreadable_path_reports` assertion changed from

   `cannot read nope.bin` to `cannot stat nope.bin` (otherwise the full run would necessarily fail).

3. **W1 test import location**: the draft used an in-function import; per that test file's top-level unified

   import style it was merged into `from yate.editor_view.hexview import _CONTENT_WIDTH, ...`,

   assertion content unchanged.

### [Review] Second Re-Review (2026-10-24, commit f3ffd60)

python-code-review + pr-review dual-perspective re-review: **PASS**. W1-W4 each closed in a loop

(W1 formula recomputed, 62 holds; W2 full-repo grep shows no "cannot read" text leaking dependencies, directory path covered by

read fallback without regression; W3 coverage miss shrank from 230-236 to 235; W4 probe path closed;

S1 confirmed unfixed and registration compliant; plan-e deviation backfill verified correct). Five hard gates measured:

pyright 0 errors (EXIT=0); pytest full run 2958 passed / 9 skipped (EXIT=0);

architecture tests 36 passed (EXIT=0); coverage 91.95% ≥75 (first run 1 failed, after `-n 1`

recheck determined to be an existing parallel test flake, rerun green, registered as leftover TODO); smoke 114/114 scenarios

1379/1379 checks (EXIT=0). Two new SUGGESTIONs (S2/S3) registered as leftover TODOs,

not blocking merge.
