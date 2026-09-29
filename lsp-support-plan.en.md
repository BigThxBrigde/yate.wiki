# editor_lsp: LSP Support (autocomplete + diagnostics) Implementation Plan

> **Implementation status (verified 2026-09-22): ✅ Implemented.**
>
> - `yate/editor_lsp/` (`protocol.py` / `client.py` / `manager.py`),
>   `yate/editor_view/completion.py`, `extensions/python_lsp.py`,
>   and `tests/test_lsp.py` have all landed.
> - Architecture status (updated 2026-09-23): `AppProtocol` (`yate/interfaces.py`)
>   was removed during the "layered refactor". `EditorView`, the completion popup,
>   etc. now receive concrete objects (`EditorSession` / `LspManager` /
>   `KeymapSet`, etc.) and no longer depend on any `Protocol`.
> - Follow-up evolution: the completion staleness guard was hardened per
>   `completion-staleness-check-plan.md`; UI details such as the document screen
>   and themes follow the current code.
> - For enum and dataclass naming (e.g. `ServerState`, `ServerConfig`), defer to
>   the current state of `yate/editor_lsp/client.py`; the body of this document
>   is an early form of the design.

## Requirements

- Add an `editor_lsp` subsystem to bring the Language Server Protocol to yate: **completion** and **diagnostics**.
- Configuration of specific LSP servers is done through **extensions** (the core package bundles no languages).
- Provide a **Python extension** (`extensions/python_lsp.py`) that auto-detects `pyright-langserver`, falling back to `pylsp`.
- Defaults confirmed with the user: ① automatic detection of the Python server (pyright → pylsp; if neither exists, disable gracefully); ② completion **auto-popup while typing + Ctrl+Space manual trigger**.

## Repository Research (current-state conclusions)

- Python ≥3.10, sole runtime dependency `textual>=8.0` (8.2.8); **no third-party LSP libraries such as pygls/lsprotocol are introduced** — a minimal JSON-RPC client is implemented with stdlib `asyncio` + subprocess, consistent with the project's "zero extra dependencies" style.
- Layering: `editor_core` (pure logic, no UI) / `editor_view` (Textual widgets) / `services` (extensions, shell, workspace). The LSP client is UI-agnostic core, hence the new `yate/editor_lsp/` package; the completion popup UI goes in `editor_view`.
- Extension mechanism: `ExtensionAPI` (`services/extensions.py`) exposes app capabilities, `setup(api)` registers commands/keys; extensions are loaded in `on_mount` via `_load_extensions()`, with the default directory including `Path.cwd()/extensions`. Extension errors must not crash the app.
- Async conventions (from the recently completed async rework): interactive heavy work uses `app.run_worker(coro, group, exclusive, exit_on_error=False)` + `asyncio.to_thread`; workers are not automatically cancelled when a screen unmounts, so `is_mounted`/identity guards are needed; **nesting `asyncio.run` inside the event loop is forbidden**.
- Key chain: Textual `Key` → `event_to_raw` → keymap dispatch (`handle_raw_key` → `ui_refresh()`); `EditorView.on_key` can intercept before raw dispatch (vim ctrl+w already uses this pattern). `ctrl+space` (0x00) currently returns None from `textual_key_to_raw` and needs a mapping added.
- Rendering: `EditorView.render_line` produces Rich Segments line by line; overlays use per-cell style ids, where diagnostic styles can be layered on. The gutter is line number + space.
- Document sync hook points: open/switch/close in `app.py` (`_open_document_path(_async)`, `open_path(_async)`, `new_buffer`, `cycle_tab`, `close_tab`); after edits everything funnels through `ui_refresh()`; saving goes through `save_document()`.
- Testing: `python -m pytest`; Textual uses `app.run_test()` + `pilot`; pyright strict is at zero errors for `yate`/`tests`/`extensions`; baseline is 123 tests.
- Key test constraint: the in-repo `extensions/` directory is auto-loaded by tests, so when the Python extension loads it may only register configuration — **it must not emit message-line output or spawn processes** (otherwise it would pollute the message assertions of the existing 123 tests).

## Design

### Protocol and client (UI-agnostic, pure async)

**`yate/editor_lsp/protocol.py`**
- `encode_message(obj: dict) -> bytes`: `Content-Length: N\r\n\r\n` + JSON (UTF-8).
- `async def read_message(reader) -> dict | None`: parses headers (tolerating extra header fields and case), reads the body by length; returns None on EOF.
- Pure functions `build_request(id, method, params)`, `build_notification(method, params)`, `build_response/error` (for the fake server in tests).
- URI helpers: `path_to_uri` / `uri_to_path` (Windows drive letters appear as `file:///c%3a/...`; handled with `pathlib.Path.as_uri()`/`urllib` — never hand-concatenate spaces/Chinese characters).

**`yate/editor_lsp/client.py`**
- Dataclasses (lightweight typed, no dicts threaded through): `ServerConfig` (name, cmd, args, filetypes, language_ids, init_options, settings, env), `ServerStatus` enum (CONFIGURED/STARTING/READY/FAILED/STOPPED), `Completion` (label, detail, kind, insert_text, optional range start/end), `Diagnostic` (row, col, end_row, end_col, severity, message, source).
- `LspClient`:
  - `async start()`: `asyncio.create_subprocess_exec` (Windows relies on ProactorEventLoop, which Textual/py3.13 use by default); sends `initialize` (capabilities declaring textDocumentSync, completion (snippets=false, no resolve needed), publishDiagnostics; rootUri/root marker selection); sends `initialized`; starts a single reader task that dispatches: responses → future mapping (matched by id), notifications → registered handlers (`textDocument/publishDiagnostics`, `log/message`, etc.).
  - `request(method, params, *, cancellable=False, timeout=...)`, `notify(...)`, `cancel(id)` (`$/cancelRequest`).
  - A unique id per request; completion uses an incrementing token, with stale responses dropped by request sequence number.
  - `async stop()`: `shutdown` (with timeout) → `exit` → `terminate()` as a fallback, to prevent zombie processes.
  - Reader/writer can be injected as constructor parameters, so tests can drive a fake server over in-memory duplex pipes without launching real processes.

**`yate/editor_lsp/manager.py`**
- `LspManager` (the app holds one):
  - `register_server(config)`: called by extensions; indexed by filetype (extension).
  - `client_for(doc)`: caches and lazily starts clients by (config, root_uri) (in a worker); root = workspace.root or the file's directory (root_markers matched).
  - Document sync: `on_document_changed(doc)` (tab switch/open: the old doc is not closed (multiple views share a server); didOpen with full text for a new doc not yet open), `notify_edited(doc)` (debounced ~250ms didChange, **Full sync**, with an incrementing version), `notify_saved(doc)` (didSave), `close_document(doc)` (didClose, reference counted).
  - `async request_completion(doc, row, col) -> list[Completion]`: cancels the previous in-flight request; parses `CompletionList`/bare arrays/`itemDefaults.editRange`; takes `textEdit.newText`/`insertText`/`label`; ignores snippets (falls back to label when InsertTextFormat=2).
  - Diagnostics: `dict[uri, list[Diagnostic]]`; `diagnostics_for(doc)`, `counts(doc) -> (errors, warnings)`, `at(doc, row, col)`; after receiving publishDiagnostics, invokes a UI refresh callback (injected callback, keeping the core free of Textual dependencies).
  - Status: `status(config_name)`; a missing executable (FileNotFoundError) → FAILED + saved error message, **no message-line popup**, only visible in the status bar; a same-named server is only attempted once at startup, to avoid repeated spawning.
  - `async shutdown_all()`: called on app unmount/exit.

### UI (editor_view + app wiring)

**`yate/editor_view/completion.py`: `CompletionPopup`**
- A non-focusable lightweight `Container` (containing a single `Static` that draws its own list, avoiding ListView stealing focus), mounted on `#editor-col`, positioned to the cursor's screen location with CSS `layer: popup` + `offset: x y` (computed from EditorView's scroll_offset, scroll_col, gutter, and tab/wide-cell mapping).
- Shows ≤8 lines: kind icon/abbreviation + label + light-colored detail; selected row highlighted; `display=False` hides it initially.
- Exposes a pure-data interface: `show(items, prefix)`, `select_next/prev`, `accept()`→returns the selected `Completion`, `close()`, `is_open`, `index`.

**EditorView changes (`editor_view/editor.py`)**
- `on_key` before raw dispatch: when the popup is open, intercept `tab`/`enter` (accept), `up/down` (select), `esc` (close); other keys dispatch as usual, then refresh/close based on the result; `Ctrl+Space` triggers manual completion in any mode (not triggered in vim NORMAL).
  *Implementation note (2026-09-23): `e70dd15` changed "other keys dispatch as usual" to unconditional consumption; at the time `EditorView.on_key` did not `stop()` unrecognised keys,
  they still bubbled up to `YateApp.on_key` and were dispatched normally, so **master was unaffected in practice**. In this round's layered refactor, after `EditorView.on_key` was changed to unconditionally `stop()` and
  the popup branch moved into `Editor.handle_key`, unconsumed keys no longer bubble and the defect surfaced; it has now been fixed back to this design's fall-through
  (`yate/editor.py::handle_key` only consumes the 5 keys above). Guards:
  `tests/test_app_textual.py::test_completion_popup_keeps_typing_and_filters` and the smoke test `regress_completion_staleness`;
  the issue record is in [`../issues/review.md`](../issues/review.md).*
- When the popup is not open: after a printable character is dispatched, if the file has a registered server and the character is an identifier character or one of the server's declared triggerCharacters, schedule a debounced ~120ms auto-completion request.
- Diagnostic render overlay:
  - Line-number coloring: rows containing errors get a red line number/row start, warnings yellow (reusing the theme's red/yellow).
  - Diagnostic ranges: Rich `Style(underline=True, color=...)` cannot color the underline independently and changes the text color — since **underline + preserving syntax colors as an overlay** is not feasible, ranges use a very light `bgcolor` to distinguish (error=reddish, warn=yellowish; prefer underline: Rich supports `Style(underline=True)` + syntax foreground color, so errors/warnings uniformly use underline, with severity distinguished by line-number color and gutter icons, avoiding breaking syntax highlighting). Final decision: the gutter gains a diagnostic marker column (`✖` red / `▲` yellow / `●` info, width +1, blank when no diagnostics), and ranges get underlined.
- When the cursor's row has diagnostics, the app side debounces showing `message` on the message line (without stealing input focus).

**app.py wiring**
- `__init__`: `self.lsp = LspManager(on_diagnostics=self._on_lsp_diagnostics)`; at the end of `on_mount`, mount the popup (must come after extensions load, since extensions only write to the registry during loading).
- Document lifecycle hooks: call the manager at each of open/switch/new/close/save; in `ui_refresh()`, deduplicate by `(doc, version)` before calling `notify_edited` (to avoid notifying on every cursor move — compare a buffer text snapshot or a dirty flag: the manager records the last-synced text per uri internally and skips if unchanged).
- `request_completion_later(manual)` worker; after accepting a completion, compute the prefix (identifiers from the trigger position to the cursor) and insert it with a buffer replacement, then continue typing.
- `:diagnostics` command: OutputScreen lists the current document's diagnostics (line:col severity message); when there are none, the message line says so.
- `on_unmount`: schedules `shutdown_all` (best-effort, does not block exit).

**statusbar.py**: the right meta area gains LSP status and counts (e.g. `{} 2 ! 1`; hidden when no server/no diagnostics); new icons come from `icons.py` (or the text `LSP` if none fits).

**keys.py** (verified 2026-09-28: the file no longer exists; it is now the L0 leaf package `yate/keyproto/legacy.py`
— `event_to_raw` :52 / `textual_key_to_raw` :87): `("ctrl",) + "space"` → `\x00`; completion does not go through raw bindings — EditorView directly recognises `event.key == "ctrl+space"` (consistent with the existing explicit-branch style, and works under vim INSERT).

### Extension API (`services/extensions.py`)

- New `LspExtensionBridge` (narrow interface wrapping the manager):
  - `register_server(name, *, command, args=None, filetypes, language_ids=None, initialization_options=None, settings=None, env=None, root_markers=None)`; `filetypes` accepts a list of extensions (`["py"]`), `language_ids` defaults to same-name mapping.
  - Read-only `statuses()`.
- `ExtensionAPI` gains an `lsp` property.
- Fully typed (pyright strict), with complete type annotations on extension-side calls.

### Python extension `extensions/python_lsp.py`

- setup(api):
  - Command resolution: the environment variable `YATE_PYTHON_LSP` (e.g. `pyright-langserver --stdio`, split with shlex) takes priority; otherwise `shutil.which("pyright-langserver")` → `["pyright-langserver","--stdio"]`; then `shutil.which("pylsp")` → `["pylsp"]`; if none are found, the configuration is still registered but marked "lazy-fail" (the core side reports FAILED the first time a .py file is opened, with no message-line noise) — the extension itself does not proactively error, only exposes status.
  - `filetypes=["py"]`, languageId `python`; pylsp gets conservative initializationOptions (no plugin enforcement: jedi completion being available is enough); pyright gets no extra options.
  - The top docstring documents `pip install python-lsp-server` or `npm i -g pyright` / `pip install pyright`.

### Documentation

- `manual.en.md` / `manual.zh.md`: a new "LSP / Language servers" section (capabilities, Ctrl+Space, `:diagnostics`, how to register via extensions, Python extension installation and `YATE_PYTHON_LSP`).
- `README.md`: add an LSP entry to the feature list.
- `docs/yaterc.md`: a one-line mention if configuration is involved (the extension discovery mechanism already exists; no new rc option).
- `extensions/example_ext.py`: add a line `api.lsp` to the top api list (small change).

## File list

**New**
- `yate/editor_lsp/__init__.py`, `protocol.py`, `client.py`, `manager.py`
- `yate/editor_view/completion.py`
- `extensions/python_lsp.py`
- `tests/test_lsp.py`

**Modified**
- `yate/app.py` (manager lifecycle, document hooks, completion worker, `:diagnostics`, popup mount)
- `yate/editor_view/editor.py` (popup key interception, auto trigger, diagnostic rendering: gutter marker + underline + line-number color)
- `yate/editor_view/statusbar.py` (LSP status/counts)
- `yate/keyproto/legacy.py` (ctrl+space; verified 2026-09-28: the original `yate/editor_view/keys.py` has been merged into this L0 leaf package)
- `yate/services/extensions.py` (api.lsp bridge)
- `tests/test_app_textual.py` (completion/diagnostic UI tests)
- `yate/resources/manual.en.md`, `manual.zh.md`, `README.md`, `docs/yaterc.md` (small), `extensions/example_ext.py` (small docstring change)

## Implementation steps (dependency order)

1. `editor_lsp/protocol.py`: framing + URI helpers + unit tests (in-memory StreamReader/Writer duplex, half-packet/multi-packet coalescing).
2. `editor_lsp/client.py`: process lifecycle, initialize handshake, request/response/notification dispatch, cancel, stop; unit tests with a fake-server coroutine (pipe duplex).
3. `editor_lsp/manager.py`: registration, client cache, document sync payloads, completion mapping, diagnostic storage, the FAILED path for missing executables; unit tests.
4. `CompletionPopup` + EditorView rendering/key wiring + app hooks + `:diagnostics` + statusbar; Textual pilot tests (injecting a fake LspClient, no real server required).
5. ExtensionAPI.lsp bridge + `extensions/python_lsp.py` (which-based detection, env override) + extension loading tests.
6. Documentation updates.
7. Full verification and wrap-up.

## Verification

- `.venv\Scripts\python.exe -m pyright` → 0 errors (including the new extension and new tests).
- `$env:PYTHONDONTWRITEBYTECODE='1'; .venv\Scripts\python.exe -m pytest tests -q` → the original 123 plus roughly 10~12 new tests, all green.
- If the local venv/system has pylsp or pyright-langserver installed, do one real smoke test (trigger completion/diagnostics from a temporary .py file); if the installation conditions are not met, skip — do not install software for this.
- Key regression: tests that open existing `.py` files (test_syntax_highlight etc.) must still pass after the python_lsp extension is auto-loaded (registration does not spawn; failures emit no message line).

## Risks and mitigations

- **Windows asyncio subprocess**: requires ProactorEventLoop; Textual uses it by default on Windows. If `create_subprocess_exec` raises NotImplementedError, the manager catches it → FAILED status, no crash.
- **Zombie server processes**: shutdown has a timeout + terminate fallback; app.on_unmount closes best-effort.
- **Completion response races**: request sequence numbers + cancelling the previous request; before applying results, verify doc/cursor position/prefix are unchanged.
- **didChange storms**: full-text snapshot deduplication inside the manager + 250ms debounce; Full sync avoids incremental position computation.
- **Popup positioning/scrolling**: compute the offset using EditorView geometry (scroll_offset/scroll_col/gutter/tab cell mapping); pop upward when the cursor is at the bottom; shift left when overflowing the right edge.
- **Strict pyright vs JSON dicts**: dicts stay at the protocol boundary, everything above converts to dataclasses; narrowing uses type-guard helper functions.
- **No server in the test environment**: all core tests use in-memory pipe fake servers; UI tests inject fake clients; tests never assert that pylsp/pyright is installed locally.
- **Duplicate extension loading**: register_server has clearly defined same-name override semantics (later registration replaces), avoiding duplicate registration from directory scanning.
