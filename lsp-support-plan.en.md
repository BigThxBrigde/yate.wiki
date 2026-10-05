# editor_lsp: LSP Support (autocomplete + diagnostics) Implementation Plan



> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: document self-description is consistent with code artifacts.

>

> - `yate/editor_lsp/` (`protocol.py` / `client.py` / `manager.py`),
>   `yate/editor_view/completion.py`, `extensions/python_lsp.py`,
>   `tests/test_lsp.py` have all landed.

> - Architecture status (2026-09-23 update): `AppProtocol` (`yate/interfaces.py`) has been
>   removed in the "layering refactor". Currently `EditorView` / completion popup etc. receive
>   concrete objects (`EditorSession` / `LspManager` / `KeymapSet`, etc.) and no longer depend on
>   any `Protocol`.

> - Subsequent evolution: stale completion guards have been strengthened per
>   `completion-staleness-check-plan.md`; doc screen / theme and other UI details follow the
>   current code.

> - Enum and dataclass naming (e.g. `ServerState`, `ServerConfig`) should follow the current
>   state of `yate/editor_lsp/client.py`; the body of this document reflects their early form.



## Requirements



- Add an `editor_lsp` subsystem to connect yate to the Language Server Protocol: **autocomplete (completion)** and **diagnostics (diagnostics)**.

- Configuration of specific LSP servers is done via **extensions** (the core package does not bundle any language).

- Provide a **Python extension** (`extensions/python_lsp.py`) that automatically probes `pyright-langserver`, falling back to `pylsp`.

- User-confirmed default choices: ① Python server auto-detection (pyright → pylsp, gracefully disabled if neither exists); ② completion **auto-popup on typing + manual trigger via Ctrl+Space**.



## Repository Research (current-state findings)



- Python ≥3.10, only runtime dependency is `textual>=8.0` (8.2.8); **do not introduce third-party LSP libraries such as pygls/lsprotocol**; implement a minimal JSON-RPC client with stdlib `asyncio` + subprocess, consistent with the project's "zero extra dependencies" style.

- Layering: `editor_core` (pure logic, no UI) / `editor_view` (Textual components) / `services` (extensions, shell, workspace). The LSP client is UI-agnostic core, so create a new `yate/editor_lsp/` package; the completion popup UI goes in `editor_view`.

- Extension mechanism: `ExtensionAPI` (`services/extensions.py`) exposes app capabilities; `setup(api)` registers commands/keys; extensions are loaded via `_load_extensions()` in `on_mount`, with the default directory including `Path.cwd()/extensions`. Extension errors must not crash the app.

- Async conventions (just-completed asyncification): heavy interactions use `app.run_worker(coro, group, exclusive, exit_on_error=False)` + `asyncio.to_thread`; workers are not auto-cancelled when a screen unmounts, requiring `is_mounted`/identity guards; **nested `asyncio.run` inside the event loop is forbidden**.

- Key chain: Textual `Key` → `event_to_raw` → keymap dispatch (`handle_raw_key` → `ui_refresh()`); `EditorView.on_key` can intercept before raw dispatch (vim ctrl+w already uses this pattern). `ctrl+space` (0x00) currently returns None from `textual_key_to_raw`, so the mapping needs to be added.

- Rendering: `EditorView.render_line` generates Rich Segments line by line; overlays use per-cell style id; diagnostic styles can be layered here. The gutter consists of line number + spaces.

- Document sync hook points: open/switch/close in `app.py` (`_open_document_path(_async)`, `open_path(_async)`, `new_buffer`, `cycle_tab`, `close_tab`); post-edit uniformly goes through `ui_refresh()`; save goes through `save_document()`.

- Testing: `python -m pytest`, Textual uses `app.run_test()` + `pilot`; pyright strict has zero errors for `yate`/`tests`/`extensions`; baseline 123 tests.

- Key testing constraint: the repo's `extensions/` is auto-loaded by tests, so when the Python extension loads it may only register configuration — **it must produce no message-line output / must not spawn processes** (otherwise it pollutes the message assertions of the existing 123 tests).



## Design



### Protocol and client (UI-agnostic, pure async)



**`yate/editor_lsp/protocol.py`**

- `encode_message(obj: dict) -> bytes`: `Content-Length: N\r\n\r\n` + JSON (UTF-8).

- `async def read_message(reader) -> dict | None`: parse header (tolerant of extra header fields, case-insensitive), read body by length; return None on EOF.

- Pure functions `build_request(id, method, params)`, `build_notification(method, params)`, `build_response/error` (for test fake server).

- URI utilities: `path_to_uri` / `uri_to_path` (Windows drive letter form `file:///c%3a/...`, handled via `pathlib.Path.as_uri()`/`urllib`; do not hand-build spaces/Chinese characters).



**`yate/editor_lsp/client.py`**

- Dataclasses (lightweight typed, do not thread dicts throughout): `ServerConfig` (name, cmd, args, filetypes, language_ids, init_options, settings, env), `ServerStatus` enum (CONFIGURED/STARTING/READY/FAILED/STOPPED), `Completion` (label, detail, kind, insert_text, range start/end optional), `Diagnostic` (row, col, end_row, end_col, severity, message, source).

- `LspClient`:

  - `async start()`: `asyncio.create_subprocess_exec` (Windows relies on ProactorEventLoop, which is Textual/py3.13 default); send `initialize` (capabilities declare textDocumentSync, completion (snippets=false, no resolve needed), publishDiagnostics; choose rootUri/root markers); send `initialized`; start a single reader task for dispatch: responses → future map (id correlation), notifications → registered handlers (`textDocument/publishDiagnostics`, `log/message`, etc.).

  - `request(method, params, *, cancellable=False, timeout=...)`, `notify(...)`, `cancel(id)` (`$/cancelRequest`).

  - Independent id per request; completion uses an incrementing token; old responses are dropped by request sequence number.

  - `async stop()`: `shutdown` (with timeout) → `exit` → `terminate()` as a fallback, to prevent zombie processes.

  - Injectable reader/writer constructor parameters, so tests can drive a fake server via in-memory duplex pipes without actually spawning a process.



**`yate/editor_lsp/manager.py`**

- `LspManager` (the app holds one):

  - `register_server(config)`: called by extensions; indexed by filetype (extension).

  - `client_for(doc)`: lazily start client (in a worker) cached by (config, root_uri); root = workspace.root or the file's containing directory (root_markers match).

  - Document sync: `on_document_changed(doc)` (switch tab/open: do not close old doc (multiple views share server), didOpen the new doc fully if not yet open), `notify_edited(doc)` (debounced ~250ms didChange, **Full sync**, with version increment), `notify_saved(doc)` (didSave), `close_document(doc)` (didClose, reference counting).

  - `async request_completion(doc, row, col) -> list[Completion]`: cancel the previous incomplete request; parse `CompletionList`/bare array/`itemDefaults.editRange`; take `textEdit.newText`/`insertText`/`label`; ignore snippet (fall back to label when InsertTextFormat=2).

  - diagnostics: `dict[uri, list[Diagnostic]]`; `diagnostics_for(doc)`, `counts(doc) -> (errors, warnings)`, `at(doc, row, col)`; after receiving publishDiagnostics, callback to refresh UI (inject callback to avoid core dependency on Textual).

  - Status: `status(config_name)`; if executable does not exist (FileNotFoundError) → FAILED + save error info, **no message line**, only visible in status bar; starting a same-named server is attempted only once, to avoid repeated spawns.

  - `async shutdown_all()`: called on app unmount/exit.



### UI (editor_view + app wiring)



**`yate/editor_view/completion.py`: `CompletionPopup`**

- A lightweight non-focusable `Container` (containing a `Static` self-drawn list, to avoid ListView stealing focus), attached to `#editor-col`, positioned at the cursor's screen location via CSS `layer: popup` + `offset: x y` (computed from EditorView's scroll_offset, scroll_col, gutter, tab/wide-cell mapping).

- Display ≤8 rows: kind icon/abbrev + label + dim detail; highlight selected row; initially hidden with `display=False`.

- Public pure-data interface: `show(items, prefix)`, `select_next/prev`, `accept()` → returns selected `Completion`, `close()`, `is_open`, `index`.



**EditorView changes (`editor_view/editor.py`)**

- `on_key` before raw dispatch: when popup is open, intercept `tab`/`enter` (accept), `up/down` (select), `esc` (close), other keys dispatched as usual then decide refresh/close by result; `Ctrl+Space` directly triggers manual completion in any mode (not in vim NORMAL).

  *Implementation note (2026-09-23): `e70dd15` once changed "other keys dispatched as usual" to unconditional consumption; at that time `EditorView.on_key` did not `stop()` unrecognized keys,
  so they still bubbled up to `YateApp.on_key` and were dispatched normally, hence **master was unaffected in practice**. After this round of layering refactor changed `EditorView.on_key` to unconditional `stop()`
  and moved the popup branch into `Editor.handle_key`, un-consumed keys no longer bubbled, and the defect surfaced; it is now fixed back to this design's fall-through
  (`yate/editor.py::handle_key` consumes only the above 5 keys). Guards see
  `tests/test_app_textual.py::test_completion_popup_keeps_typing_and_filters` and the smoke test `regress_completion_staleness`,
  issue record at ](../reviews/README.md).*

- When popup is not open: after a printable character is dispatched, if the file has a registered server and the character is an identifier character or a server-declared triggerCharacters, schedule a debounced ~120ms auto-completion request.

- Diagnostic rendering overlay:

  - Line number coloring: rows with error color the line number/line-start red, warning yellow (reuse theme's red/yellow).

  - Diagnostic range: Rich `Style(underline=True, color=...)` cannot color the underline separately and would change the text color — applying **underline + preserving syntax color overlay** is infeasible, so the range uses a very light `bgcolor` tint to distinguish (error=red family, warn=yellow family; underline preferred: Rich supports `Style(underline=True)` + syntax foreground color, errors/warnings uniformly use underline, severity distinguished by line-number color and gutter icon, to avoid breaking syntax highlighting). Final: gutter gains a diagnostic-marker column (`✖` red / `▲` yellow / `●` info, width+1, empty when no diagnostic), range underlined.

- When the cursor rests on a row with a diagnostic, the app debounces and shows `message` in the message line (without stealing input focus).



**app.py wiring**

- `__init__`: `self.lsp = LspManager(on_diagnostics=self._on_lsp_diagnostics)`; at the end of `on_mount` mount the popup (must be after extensions are loaded, since extensions only write to the registry during loading).

- Document lifecycle hooks: open/switch/new/close/save each call the manager; in `ui_refresh()` deduplicate by `(doc, version)` then call `notify_edited` (avoid notifying on every cursor move — compare buffer text snapshot or dirty flag: the manager internally records each uri's last synced text and skips if identical).

- `request_completion_later(manual)` worker; after accepting a completion, compute the prefix (identifier from trigger position to cursor) and insert via buffer replacement, then continue typing.

- `:diagnostics` command: OutputScreen lists the current document's diagnostics (line:col severity message), or a message-line hint when none.

- `on_unmount`: schedule `shutdown_all` (best-effort, non-blocking exit).



**statusbar.py**: add LSP status and counts to the right-side meta area (e.g. `{} 2 ! 1`, hidden when no server/no diagnostics); new icons taken from `icons.py` (use text `LSP` if none suitable).



**keys.py** (2026-09-28 audit: this file no longer exists, now the L0 leaf package `yate/keyproto/legacy.py`
—— `event_to_raw` :52 / `textual_key_to_raw` :87): `("ctrl",) + "space"` → `\x00`; completion does not go through raw binding, but EditorView directly recognizes `event.key == "ctrl+space"` (consistent with existing explicit-branch style, and works under vim INSERT).



### Extension API (`services/extensions.py`)



- Add `LspExtensionBridge` (narrow interface wrapping the manager):

  - `register_server(name, *, command, args=None, filetypes, language_ids=None, initialization_options=None, settings=None, env=None, root_markers=None)`; `filetypes` supports an extension list (`["py"]`), `language_ids` defaults to same-name mapping.

  - Read-only `statuses()`.

- `ExtensionAPI` adds an `lsp` attribute.

- Fully typed (pyright strict), extension-side calls carry complete type annotations.



### Python extension `extensions/python_lsp.py`



- setup(api):

  - Command resolution: env var `YATE_PYTHON_LSP` (e.g. `pyright-langserver --stdio`, split via shlex) takes priority; otherwise `shutil.which("pyright-langserver")` → `["pyright-langserver","--stdio"]`; then `shutil.which("pylsp")` → `["pylsp"]`; if none, still register config but mark "lazy failure" (core side FAILED on first .py open, no message-line noise) — the extension itself does not proactively error, only exposes status.

  - `filetypes=["py"]`, languageId `python`; pylsp provides conservative initializationOptions (no forced plugin install: jedi completion is enough); pyright gets no extra options.

  - Top docstring documents `pip install python-lsp-server` or `npm i -g pyright` / `pip install pyright`.



### Documentation



- `manual.en.md` / `manual.zh.md`: add a "LSP / Language servers" section (capabilities, Ctrl+Space, `:diagnostics`, how to register via extensions, Python extension install method and `YATE_PYTHON_LSP`).

- `README.md`: add one LSP feature line to the feature list.

- `docs/yaterc.md`: mention in a sentence if config is involved (extension discovery mechanism already exists, no new rc option added).

- `extensions/example_ext.py` top api list: add one `api.lsp` line (minor change).



## File list



**New**

- `yate/editor_lsp/__init__.py`, `protocol.py`, `client.py`, `manager.py`

- `yate/editor_view/completion.py`

- `extensions/python_lsp.py`

- `tests/test_lsp.py`



**Modified**

- `yate/app.py` (manager lifecycle, document hooks, completion worker, `:diagnostics`, popup mount)

- `yate/editor_view/editor.py` (popup key interception, auto-trigger, diagnostic rendering: gutter marker + underline + line-number color)

- `yate/editor_view/statusbar.py` (LSP status/counts)

- `yate/keyproto/legacy.py` (ctrl+space; 2026-09-28 audit: original `yate/editor_view/keys.py` merged into this L0 leaf package)

- `yate/services/extensions.py` (api.lsp bridge)

- `tests/test_app_textual.py` (completion/diagnostic UI tests)

- `yate/resources/manual.en.md`, `manual.zh.md`, `README.md`, `docs/yaterc.md` (minor), `extensions/example_ext.py` (docstring minor change)



## Implementation steps (dependency order)



1. `editor_lsp/protocol.py`: framing + URI utilities + unit tests (in-memory StreamReader/Writer duplex, half-packet / multi-packet coalescing).

2. `editor_lsp/client.py`: process lifecycle, initialize handshake, request/response/notification dispatch, cancel, stop; unit test with fake server coroutine (pipe duplex).

3. `editor_lsp/manager.py`: registration, client cache, document sync payload, completion mapping, diagnostic storage, FAILED path for missing executable; unit tests.

4. `CompletionPopup` + EditorView render/key wiring + app hooks + `:diagnostics` + statusbar; Textual pilot tests (inject fake LspClient, no dependency on real server).

5. ExtensionAPI.lsp bridge + `extensions/python_lsp.py` (which probe, env override) + extension loading tests.

6. Documentation updates.

7. Full verification and wrap-up.



## Verification



- `.venv\Scripts\python.exe -m pyright` → 0 errors (including new extensions, new tests).

- `$env:PYTHONDONTWRITEBYTECODE='1'; .venv\Scripts\python.exe -m pytest tests -q` → original 123 + ~10-12 new all green.

- If this machine's venv/system has pylsp or pyright-langserver installed, do one real smoke test (temporary .py file triggers completion/diagnostics); skip if install conditions are not met, do not install software for this.

- Key regression: existing `.py` file open tests (test_syntax_highlight, etc.) still pass after python_lsp extension is auto-loaded (registration does not spawn, failure emits no message line).



## Risks and handling



- **Windows asyncio subprocess**: needs ProactorEventLoop; Textual uses it by default on Windows. If `create_subprocess_exec` raises NotImplementedError, the manager catches it → FAILED state, no crash.

- **Zombie server processes**: shutdown has timeout + terminate fallback; app.on_unmount best-effort close.

- **Completion response race**: request sequence number + cancel previous; before applying result, verify doc/cursor position/prefix unchanged.

- **didChange storm**: manager dedup via full-text snapshot + 250ms debounce; Full sync avoids incremental position computation.

- **popup positioning/scrolling**: compute offset from EditorView geometry (scroll_offset/scroll_col/gutter/tab cell mapping); pop upward when cursor is at bottom; shift left when exceeding right boundary.

- **Strict pyright and JSON dict**: keep dict at protocol boundary, convert everything to dataclass in business layer; narrow with type-guard helper functions.

- **No server in test environment**: all core tests go through in-memory pipe fake server; UI tests inject fake client; tests do not assert that pylsp/pyright is installed on the machine.

- **Duplicate extension loading**: register_server same-name overwrite semantics are explicit (later registration replaces), to avoid duplicate registration from directory scanning.
