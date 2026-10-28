# Hex View - Plan C: `:hex` Command + `--hex` CLI + Flow Integration

## Goal

1. Add `open_hex_view` / `toggle_hex_view` methods to `OverlayFlows`;

2. Inject a binary-file open via callback in `DocumentFlows` so it routes to the hex view;

3. Register the `:hex` command (L3 `commands.py`);

4. Add a `--hex <file>` CLI option (L4 `cli.py` + `app.py`).

## Non-Goals

- Modifying `is_text_file` semantics (already done in plan-a);

- Modifying the HexView widget (already done in plan-b).

## Input

- `yate/flows/overlay_flows.py:39-81` (OverlayFlows constructor, already holds push/pop/current_screen);

- `yate/flows/document_flows.py:54-84` (DocumentFlows constructor, lacks push/pop capability);

- `yate/editor.py:188-202` (DocumentFlows construction) + `:258-278` (OverlayFlows construction) + `:223-234` (`_build_pane_stack`);

- `yate/commands.py:367-368` (`:help` command precedent: `editor.overlays.show_help()`);

- `yate/cli.py:235-247` (`_validate_diff_args` precedent);

- `yate/app.py:171` (`self._diff_files` precedent) + `:208-214` (`call_after_refresh` precedent).

## Exclusive File List

- `yate/flows/overlay_flows.py` (modify: add `open_hex_view` + `toggle_hex_view`);

- `yate/flows/document_flows.py` (modify: constructor gains `open_hex_view` callback param, binary branch calls the callback);

- `yate/editor.py` (modify: DocumentFlows construction injects callback + Editor holds deferred flush logic);

- `yate/commands.py` (modify: register `:hex` command);

- `yate/cli.py` (modify: add `--hex` option + validation);

- `yate/app.py` (modify: `YateApp.__init__` stores `self._hex_file` + `on_mount` calls `call_after_refresh`);

- `tests/test_overlay_flows_hex.py` (new: OverlayFlows hex view tests).

## Specific Changes

### 1. Modify `yate/flows/overlay_flows.py`

**New imports**:

```python

from yate.editor_view.hexview import HexScreen, MAX_HEX_VIEW_SIZE

```

**R11 registration**: In `tests/test_architecture.py:234-243`, append `"yate.editor_view.hexview"` to the `UI_FROZEN_FILES["flows/overlay_flows.py"]` set.

**Add `open_hex_view` method**:

```python

def open_hex_view(self, path: Path) -> None:

    """Open a file in the hex view (read-only).



    If a HexScreen is already the top screen, pop it (toggle-off semantics).

    """

    if isinstance(self._current_screen(), HexScreen):

        self._pop_screen()

        return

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

    if self._mounted():

        self.push(HexScreen(path, data))

```

> `MessageFn = Callable[[str, str], None]` (`yate/flows/__init__.py:28`): all

> `_message` calls must include the second severity argument (`"warn"` / `"info"`).

**Add `toggle_hex_view` method** (called by the `:hex` command):

```python

def toggle_hex_view(self) -> None:

    """Toggle between text view and hex view for the active document."""

    if isinstance(self._current_screen(), HexScreen):

        self._pop_screen()

        return

    doc = self.session.doc

    # session.doc is a non-optional property (session.py:63, raises on empty

    # docs) -- the only guard needed is the unsaved-buffer one.

    if doc.resolved_path is None:

        self._message("cannot hex view an unsaved buffer", "warn")

        return

    self.open_hex_view(doc.resolved_path)

```

### 2. Modify `yate/flows/document_flows.py`

**New constructor parameter** (`document_flows.py:54-84`):

```python

def __init__(

    self,

    spawn: SpawnFn,

    session: EditorSession,

    workspace: Workspace,

    lsp: LspManager,

    explorer_tree: ExplorerTree,

    prompt_bar: PromptBar,

    events: EventHub,

    message: MessageFn,

    report: MessageFn,

    refresh_ui: Callable[[], None],

    mounted: StateQuery,

    reveal_explorer: Callable[[], None],

    startup_readonly: bool,

    open_hex_view: Callable[[Path], None] | None = None,  # NEW

) -> None:

    ...

    self._open_hex_view = open_hex_view

```

**Modify `_open_document` binary branch** (`document_flows.py:182-185`):

Current logic:

```python

if doc is None:

    self._report(f"not a text file: {path.name}", "warn")

    log.info("open skipped (binary): %s", path)

    return None

```

New logic:

```python

if doc is None:

    if self._open_hex_view is not None:

        self._open_hex_view(path)

    else:

        self._report(f"not a text file: {path.name}", "warn")

    log.info("open skipped (binary): %s", path)

    return None

```

**Modify `_open_document_async` binary branch** (`document_flows.py:206-208`):

Similarly, the binary branch calls `self._open_hex_view(path)`.

### 3. Modify `yate/editor.py`

**Inject callback into DocumentFlows construction** (`editor.py:188-202`):

The current construction (`editor.py:188-202`) does not pass `open_hex_view`. Revised:

```python

ed.document_flows = DocumentFlows(

    spawn=ed.app.run_worker,

    session=ed.session,

    workspace=ed.workspace,

    lsp=ed.lsp,

    explorer_tree=ed.explorer_tree,

    prompt_bar=ed.prompt_bar,

    events=ed.events,

    message=ed.message,

    report=ed.report,

    refresh_ui=ed.refresh_ui,

    mounted=lambda: ed.mounted,

    reveal_explorer=ed.reveal_explorer,

    startup_readonly=ed.startup_readonly,

    open_hex_view=None,  # Bound late in _build_pane_stack (overlays not yet built)

)

```

**Bind callback at `_build_pane_stack` stage** (`editor.py:223-278`):

After the OverlayFlows construction completes (`editor.py:278` and after), bind the callback:

```python

ed.document_flows.bind_hex_opener(ed.overlays.open_hex_view)

```

**Note**: DocumentFlows is constructed before OverlayFlows (`editor.py:188` vs `editor.py:258`),

and the startup target opens during Editor construction (`editor.py:432` calls `_open_startup_target`, earlier than

`_build_pane_stack` and mounting). If the startup target is a binary file, `self._open_hex_view` is still `None` when

`_open_document` is called, so it falls back to a pending stash; it is flushed after mounting.

**Revised approach (finalized by main agent)**: the pending state belongs to **DocumentFlows** (the fallback happens in

its `_open_document`), and the Editor is only responsible for flushing after mounting:

**DocumentFlows additions**:

```python

# __init__:

self._pending_hex_path: Path | None = None



def bind_hex_opener(self, opener: Callable[[Path], None]) -> None:

    """Bind the overlay-flow hex opener (overlays are built later)."""

    self._open_hex_view = opener



def take_pending_hex(self) -> Path | None:

    """Return and clear the deferred binary startup target (post-mount)."""

    pending = self._pending_hex_path

    self._pending_hex_path = None

    return pending

```

**`_open_document` binary branch (finalized fallback)**:

```python

if doc is None:

    if self._open_hex_view is not None:

        self._open_hex_view(path)

    else:

        # Overlays not yet built (startup target): defer to post-mount flush.

        self._pending_hex_path = path

    log.info("open skipped (binary): %s", path)

    return None

```

(`_open_document_async` binary branch is the same.)

**Editor.on_mount tail flush** (app.on_mount handles `--diff` only after `app.py:207` `await self.editor.on_mount()`;

the pending flush is likewise placed at the tail of Editor.on_mount, using the

`call_after_refresh` safety layer):

```python

# Editor.on_mount tail:

pending = self.document_flows.take_pending_hex()

if pending is not None:

    self.app.call_after_refresh(self.overlays.open_hex_view, pending)

```

(Editor is the only L3 holder of the App handle, so the `call_after_refresh` verb is valid; the pending fetch

goes through the `take_pending_hex` method, not touching private attributes across objects.)

**Do not** flush at the tail of `_build_pane_stack` (it is not yet mounted then, and the push would be

silently dropped by the `_mounted()` guard).

### 4. Modify `yate/commands.py`

**Add in `register_commands`** (following the `:help` precedent, `commands.py:367-368`):

```python

def _hex(args: str) -> None:

    editor.overlays.toggle_hex_view()



reg("hex", _hex, "toggle hex view for the current file")

```

### 5. Modify `yate/cli.py`

**Add in `build_parser`**:

```python

parser.add_argument(

    "--hex",

    dest="hex_file",

    metavar="FILE",

    help="open a file in hex view (read-only hex dump)",

)

```

**Add validation function** (following `_validate_diff_args`, `cli.py:235-247`):

```python

def _validate_hex_args(parser: argparse.ArgumentParser, args: argparse.Namespace) -> None:

    if args.hex_file:

        if args.path:

            parser.error("--hex cannot be combined with a startup path argument")

        if args.diff_files:

            parser.error("--hex cannot be combined with --diff")

```

**Pass through in `main`**:

```python

app = YateApp(

    target=target,

    keymap=keymap,

    theme_name=args.theme,

    config=config,

    readonly=args.readonly,

    ext_files=args.ext_files,

    ext_dirs=args.ext_dirs,

    diff_files=[Path(p) for p in args.diff_files] if args.diff_files else None,

    hex_file=Path(args.hex_file) if args.hex_file else None,

)

```

### 6. Modify `yate/app.py`

**`YateApp.__init__` new parameter** (following `diff_files`, `app.py:156-171`):

```python

def __init__(

    self,

    target: str | Path | None = None,

    *,

    keymap: str | None = None,

    theme_name: str | None = None,

    config: YateConfig | None = None,

    readonly: bool = False,

    ext_files: list[str | Path] | None = None,

    ext_dirs: list[str | Path] | None = None,

    diff_files: list[Path] | None = None,

    hex_file: Path | None = None,  # NEW

) -> None:

    ...

    self._hex_file = hex_file

```

**Call `call_after_refresh` in `on_mount`** (following `diff_files`, `app.py:208-214`):

```python

if self._hex_file:

    self.call_after_refresh(

        self.editor.overlays.open_hex_view, self._hex_file

    )

```

### 7. New `tests/test_overlay_flows_hex.py`

**Test cases**:

| Case name | Verifies behavior |
|---|---|
| `test_open_hex_view_pushes_hex_screen` | given a binary file → push HexScreen |
| `test_open_hex_view_pops_when_already_hex_screen` | when HexScreen is active → pop screen |
| `test_open_hex_view_rejects_oversize_file` | >100MB file → error, no HexScreen push |
| `test_toggle_hex_view_opens_for_text` | `:hex` on a text file → push HexScreen |
| `test_toggle_hex_view_closes_when_active` | `:hex` when HexScreen is active → pop screen |
| `test_toggle_hex_view_unsaved_buffer_warns` | `:hex` on unsaved buffer → warning |

**Test file exclusive**: `tests/test_overlay_flows_hex.py`.

## Output

- Binary files auto-open the hex view (via callback injection);

- The `:hex` command toggles text/hex view;

- The `--hex <file>` CLI option launches the hex view directly;

- Tests cover positive and negative paths.

## Acceptance Commands

```powershell

cd D:\Programming\yate-hex-view

.venv\Scripts\python.exe -m pytest tests/test_overlay_flows_hex.py -q -n auto

.venv\Scripts\python.exe -m pyright yate/flows/overlay_flows.py yate/flows/document_flows.py yate/editor.py yate/commands.py yate/cli.py yate/app.py tests/test_overlay_flows_hex.py

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

Pass criteria:

- pytest exit code 0, all cases pass;

- pyright zero diagnostics;

- No new architecture-test violations (R11 registration takes effect).

## Risk List

| Risk | Mitigation |
|---|---|
| `--hex` conflicts with `--diff` / `path` | `_validate_hex_args` intercepts early |
| `:hex` crashes on an unsaved buffer | `toggle_hex_view` checks `doc.resolved_path is None` |
| R11 registration omission | `UI_FROZEN_FILES` updated in sync |
| DocumentFlows constructed before OverlayFlows | Editor holds `_pending_hex_path`, flush at tail of `_build_pane_stack` |

## Rollback Path

Restore the original versions of `overlay_flows.py` / `document_flows.py` / `editor.py` / `commands.py` / `cli.py` / `app.py` to roll back.

## Architecture Boundaries Touched

- **R11**: `flows/overlay_flows.py` adds `yate.editor_view.hexview` import, must register `UI_FROZEN_FILES`;

- **R5**: `commands.py` imports `yate.editor` (already present), reverse is forbidden (already followed);

- **R7**: `YateApp.__init__` loads built-in tables (already present), not touched in this wave;

- **R3**: `editor_view/hexview.py` must not import `yate.editor` / `yate.app` (already followed in plan-b).

## [Execution][Review] Iteration Log Section

- 2026-10-24 Main agent re-review revision: `open_hex_view` moved to OverlayFlows (DocumentFlows lacks push/pop capability);

  DocumentFlows switched to callback injection (`open_hex_view: Callable[[Path], None] | None`);

  CLI wiring follows the `--diff` precedent (`YateApp.__init__` stores `self._hex_file`, `on_mount` uses `call_after_refresh`);

  `:hex` command follows the `:help` precedent (`editor.overlays.toggle_hex_view()`);

  R11 registration corrected to the full dotted module name (`"yate.editor_view.hexview"`).

- 2026-10-24 Main agent second-round finalization: pending state belongs to DocumentFlows (`take_pending_hex` /

  `bind_hex_opener` methods, no touching private attributes across objects), flush point set at the tail of Editor.on_mount

  (tail flush in `_build_pane_stack` would be silently dropped by the `_mounted()` guard);

  `session.doc` emptiness-check semantics corrected (non-optional attribute, only check `resolved_path is None`);

  `_message` fully supplied with severity arguments (`MessageFn = Callable[[str, str], None]`).
