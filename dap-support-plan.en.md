# editor_dap: DAP Debugging Support and Built-in Python Debugging Implementation Plan

> **Implementation status (verified 2026-09-22): ❌ Not implemented (Phase 1 has not started).**
>
> **No DAP artifacts exist anywhere in the repository**: no `yate/editor_dap/` package, no
> `extensions/python_dap.py`, no `extensions/example_js_dap.py.example`,
> no `yate/docs/dap.{en,zh}.md`, no debug panel, no breakpoint gutter, no debug actions
> (`yate/actions.py` has no `debug_*` / `toggle_breakpoint`), no `:debug` command family,
> no related tests; `yate/config.py` has no `debug_options` / `debug_adapters`;
> the `gutter_width()` of `yate/editor_view/editor.py` is still the two-column
> "line number + LSP diagnostic mark" layout.
>
> **The premises have changed** (2026-09-23): `yate/interfaces.py` / `AppProtocol`
> and `app_features/*` on this branch have been **removed wholesale** in the
> "layering refactoring". The current architecture uses concrete objects
> (`EditorSession` / `KeymapSet` / `ActionRegistry` / `CommandRegistry`)
> and `yate/editor.py` (`Editor`). The reuse baseline in §1 of this document must be
> adjusted to the new architecture: the module-level function pattern of the former
> `app_features/*` has become `Editor` methods or standalone modules
> (e.g. `yate/completion.py::CompletionController`, `yate/commands.py`).
> Line numbers in this document (based on the 2026-09-15 baseline) have drifted and must
> be re-located during implementation.
> The `yate/editor_term/` PTY package already exists; `extensions/python_lsp.py` now does
> `from yate.services.extensions import ExtensionAPI` directly (no longer via `TYPE_CHECKING`),
> so the JS extension example in §4.4 should likewise be changed to a direct import
> (paired with `from __future__ import
> annotations`), otherwise it would reintroduce the `TYPE_CHECKING` pattern already
> purged from this repository.
> The "keymap layer support for modified F keys" that §5.0 depends on and the F5→F7 migration are still not done.
>
> **2026-09-28 verification (supplement)**:
> - `yate/editor_view/keys.py` **no longer exists** — key name ↔ raw byte translation has been
>   merged into the L0 leaf package
>   **`yate/keyproto/legacy.py`** (`event_to_raw` :52, `textual_key_to_raw` :87);
>   during implementation, every reference in this document that points to `editor_view/keys.py` (§5.0, the §7 keymap layer table, the §13 file list, etc.)
>   must be read as pointing to `keyproto/legacy.py`. The new `yate/keyproto/` is the
>   **key chord model + Windows
>   driver** leaf package (`chords.py` / `aliases.py` / `legacy.py` / `driver_windows.py`),
>   related to this keybinding extension.
> - `yate/app_features/terminal.py` (the "feature layer" in the §3 integrated terminal table) **was removed along with the layering refactoring**;
>   terminal-related logic now lives only in `yate/editor_view/terminal.py` (`TerminalPanel` :372) and
>   `yate/editor_term/`.
> - Line numbers in the §3 tables (statusbar.py, diagnostics.py, cli.py, etc.) have drifted wholesale; re-locate them during implementation;
>   the `--diag` entry point is now `yate/cli.py:317-331` (`diagnostics.print_report(app.editor)`).

> Add a new `yate/editor_dap` package (zero third-party dependencies, pure standard library, UI-free),
> with an architecture that fully mirrors `editor_lsp`: a DAP-over-stdio client + a session/breakpoint manager;
> the built-in `extensions/python_dap.py` extension provides Python debugging via debugpy,
> mirroring the registration/discovery pattern of `extensions/python_lsp.py`; bundled with the package is
> `extensions/example_js_dap.py.example`, demonstrating how to hook up js-debug-adapter for JavaScript/Node debugging through the same `api.dap`
> extension interface (activated by renaming to `.py`; it also serves as the onboarding template for adapters of other languages); the TUI layer gains breakpoint gutter
> marks, a debug panel, a status bar segment, F5/F9/F10/F11 keybindings and the `:debug` command family.
>
> The plan is split into three phases; **this round implements Phase 1 (MVP)**, while Phase 2/3 only freeze direction.

> **2026-09-15 calibrated edition**: this edition was fully re-verified against the current code baseline. Factual status:
>
> - **No DAP code exists in the repository yet** (no `editor_dap` package, no
>   `python_dap.py`, no debug panel, no related tests); Phase 1 starts from zero;
> - Since the old plan, the codebase completed the feature-layer split: the ex command registry lives in
>   [app_features/commands.py](yate/app_features/commands.py),
>   the terminal lifecycle in
>   [app_features/terminal.py](yate/app_features/terminal.py),
>   plus a key-decoupled action table
>   [actions.py](yate/actions.py); the old plan's
>   `editor_view/commands.py` **does not exist**;
> - All line numbers cited by the old plan have drifted; this edition re-anchors everything to current line numbers;
> - Two new **prerequisite rework items** were discovered (not covered by the old plan): the keymap layer does not support modified
>   F keys (Shift+F5 etc.), and **F5 is currently the dedicated key for opening the ex command line in vsc mode**,
>   so a decision and rework must come first, see §5.0;
> - No packaging-side changes are needed: the wheel is produced by hatchling `packages = ["yate"]`
>   ([pyproject.toml:58-63](pyproject.toml#L58-L63),
>   non-`.py` resources inside the package are bundled automatically; sdist `include` is at L65-66; hatchling
>   has no force-include config — that is PyInstaller terminology),
>   and both PyInstaller specs collect the whole `Tree(pkg_path("extensions"))` and
>   `docs` directory trees ([yate.spec:76-83](pack/yate.spec#L76-L83),
>   [yate-onefile.spec:84-91](pack/yate-onefile.spec#L84-L91)),
>   so the new `.py.example` and `docs/dap.*.md` files enter the bundles automatically.
> - Second-pass corrections: LSP has **no `spawn()` method** (process spawning lives in
>   `LspClient._connect()` L247-285; the handshake is `start()` L192-245);
>   the welcome page hints **do not mention F5** (the F5 migration excludes that item); the manual's
>   en/zh editions differ in F5 line numbers (zh: 172/314/331/499/518/1213);
>   the already-existing `editor_term` PTY/VT package is added to the inventory (Phase 1 does not touch it; Phase 3
>   RunInTerminal reuses it); the manager's import of Document is a runtime hard import
>   (not TYPE_CHECKING).

---

## 1. Current state and reusable assets (based on code facts, verified 2026-09-15)

| Asset | Location | DAP reuse |
|------|------|--------------|
| Content-Length framing (protocol-agnostic) | [protocol.py:28](yate/editor_lsp/protocol.py#L28) `MAX_MESSAGE_BYTES`, [L35-38](yate/editor_lsp/protocol.py#L35-L38) `encode_message`, [L69-87](yate/editor_lsp/protocol.py#L69-L87) `parse_headers`, [L90-98](yate/editor_lsp/protocol.py#L90-L98) `decode_body`, [L101-120](yate/editor_lsp/protocol.py#L101-L120) `read_message` | DAP and LSP use identical stdio framing — **reuse via direct import** (see the §3.1 decision) |
| Single-process JSON-RPC client paradigm | [client.py](yate/editor_lsp/client.py) `LspClient`: constructed at [L157-188](yate/editor_lsp/client.py#L157-L188) (`connect=` injection, `init_timeout`), `_connecting` future [L186-188](yate/editor_lsp/client.py#L186-L188), `start()` handshake [L192-245](yate/editor_lsp/client.py#L192-L245), `_connect()` process-spawn block [L247-285](yate/editor_lsp/client.py#L247-L285) (**no method named spawn**; the subprocess lives inside `_connect()`), stop/`_cleanup` [L287-352](yate/editor_lsp/client.py#L287-L352) (`_cleanup` starts at L314) | `DapClient` rewrites this structure; the constructor signature likewise takes `(config, root_path, *, on_event, connect, init_timeout)`; the message model changes to seq/request_seq |
| Placement of config/state dataclasses | LSP keeps `ServerConfig` and `ServerState` in [client.py:47-96](yate/editor_lsp/client.py#L47-L96) (**no standalone types module**); `ServerState` members are CONFIGURED/STARTING/READY/FAILED/STOPPED | The DAP state machine differs (it needs RUNNING/PAUSED/TERMINATED) — **do not share the enum**; DAP builds its own `types.py` (§3.2) |
| Multi-config manager + event callback | [manager.py:60](yate/editor_lsp/manager.py#L60) `LspManager`, `__init__(workspace_root=, on_event=, client_factory=)` [L63-87](yate/editor_lsp/manager.py#L63-L87); register/replace [L91-115](yate/editor_lsp/manager.py#L91-L115); state aggregation [L134-149](yate/editor_lsp/manager.py#L134-L149); `error_for` [L156-160](yate/editor_lsp/manager.py#L156-L160); root resolution `root_for` [L172-185](yate/editor_lsp/manager.py#L172-L185); `_make_client` factory [L187-193](yate/editor_lsp/manager.py#L187-L193) | `DapManager`: registry + single session + breakpoint store + event callback; the `on_event` signature matches LSP (a single kind-string parameter); the UI pulls snapshots from the manager |
| Extension registration bridge | [extensions.py:52-96](yate/services/extensions.py#L52-L96) `LspExtensionBridge` (`api.lsp.register_server`; `name` positional, the rest keyword-only); `ExtensionAPI` [L190-234](yate/services/extensions.py#L190-L234), `lsp` property [L221-224](yate/services/extensions.py#L221-L224); loader [L312-384](yate/services/extensions.py#L312-L384) | Add a sibling `DapExtensionBridge` (`api.dap.register_debugger`), same file, same style |
| Built-in extension registration and discovery | [python_lsp.py](yate/extensions/python_lsp.py): env override/opt-out [L66-85](yate/extensions/python_lsp.py#L66-L85), interpreter-adjacent launcher probing [L39-52](yate/extensions/python_lsp.py#L39-L52), zero-arg `setup(api)` [L88-106](yate/extensions/python_lsp.py#L88-L106) | `python_dap.py`: `YATE_PYTHON_DAP` → `debugpy-adapter` → interpreter-adjacent launcher → `sys.executable -m debugpy.adapter` |
| Declarative configuration | [config.py:48-51](yate/config.py#L48-L51) `_KNOWN_OPTIONS`, `LanguageServerSpec` [L56-73](yate/config.py#L56-L73), `language_servers` validation `_extract_language_servers` [L374-469](yate/config.py#L374-L469) | Declarative `debug_adapters` registration is deferred to Phase 2; Phase 1 only adds a plain dict option `debug_options` |
| Gutter rendering | [editor.py:269-271](yate/editor_view/editor.py#L269-L271) `gutter_width()` (currently `max(3, digits) + 3`); line-number column + diagnostic marks assembled at [L441-463](yate/editor_view/editor.py#L441-L463) (✖/▲); current-line background `t.surface` [L438-439](yate/editor_view/editor.py#L438-L439) | Formula +1 (one column for breakpoint/execution marks ●/▶); diagnostic column logic untouched |
| Downstream consumers of gutter width | [app_features/completion.py:135](yate/app_features/completion.py#L135) and [L184](yate/app_features/completion.py#L184) use `editor.gutter_width()` to position the completion popup | The width +1 propagates automatically; no completion changes needed |
| Event callback UI refresh | [app.py:1316-1325](yate/app.py#L1316-L1325) `_on_lsp_event` (iterates `panes.all_views()` refresh + status bar refresh); worker paradigm at [L1310-1313](yate/app.py#L1310-L1313) (`group="lsp-sync", exclusive=False, exit_on_error=False`) | `_on_dap_event` follows right after: refresh the gutter, panel, and status bar; actions use `run_worker(group="dap", exit_on_error=False)` |
| App ownership and shutdown | [app.py:199-202](yate/app.py#L199-L202) `self.lsp = LspManager(...)`; teardown at [app.py:1747-1750](yate/app.py#L1747-L1750) `await self.lsp.shutdown_all()`; startup loading [app.py:1754-1761](yate/app.py#L1754-L1761), rc-declared registration [L1815-1836](yate/app.py#L1815-L1836) | `self.dap` mirrors this; on exit, run `await self.dap.shutdown_all()` alongside; no rc-declared registration for DAP (Phase 1 is extensions only) |
| Action table (key-decoupled) | [actions.py:25-55](yate/actions.py#L25-L55) `ActionRegistry`; built-in actions `populate` [L58-168](yate/actions.py#L58-L168) (e.g. `command_prompt` [L156](yate/actions.py#L156)) | Add `debug_start_or_continue` (a single action dispatching on session state, see §5.5), plus the `toggle_breakpoint/step_over/step_into/step_out/pause_debug/debug_stop/debug_panel` actions; keybindings reference action names only |
| ex command registry | [app_features/commands.py:25-42](yate/app_features/commands.py#L25-L42) `CommandRegistry`; built-in commands `register_commands` [L45-197](yate/app_features/commands.py#L45-L197) (`:term` etc. [L190-196](yate/app_features/commands.py#L190-L196)); constructed by the App at [app.py:181-182](yate/app.py#L181-L182) | The `:debug` family registers here; **not** `editor_view/commands.py` (does not exist) |
| Feature lifecycle module paradigm | [app_features/terminal.py](yate/app_features/terminal.py): `toggle/open/close/spawn` are module-level functions taking the app; the panel widget and state flags stay on the app | Add `app_features/debug.py` in the same shape: panel toggling, worker orchestration of launch/step actions, mutual exclusion with the terminal panel |
| Bottom panel paradigm (widget) | [editor_view/terminal.py](yate/editor_view/terminal.py): `TerminalPanel(Vertical)` ([L326](yate/editor_view/terminal.py#L326)) wrapping a focusable `TerminalView(Widget, can_focus=True)` ([L56](yate/editor_view/terminal.py#L56)), `TOGGLE_KEYS` [L45-47](yate/editor_view/terminal.py#L45-L47); mounted at [app.py:1695-1699](yate/app.py#L1695-L1699) `#bottom-dock` (comment at L1693-1694), initial `display=False` [L1710-1712](yate/app.py#L1710-L1712) | `DebugPanel(Vertical)` mirrors this, mounted on the same dock above terminal; only one is visible at a time; height reuses `terminal_height` |
| Integrated terminal backend (PTY/VT, new package) | [`yate/editor_term/`](yate/editor_term): `emulator.py` (VT emulation, with its own `_MOD_ARROWS` [L108](yate/editor_term/emulator.py#L108)), `pty_proc.py` (cross-platform PTY/`PtyProcessError`), `shells.py` (`resolve_shell`); `TerminalView` imports it via [terminal.py:23](yate/editor_view/terminal.py#L23); ~~the feature layer resolved the shell at [terminal.py:68](yate/app_features/terminal.py#L68)~~ (**2026-09-28 verification: `yate/app_features/` was removed in the layering refactoring**; shell resolution now lives only in `yate/editor_term/shells.py` / `yate/editor_view/terminal.py`) | **Untouched in Phase 1** (internalConsole comes back through DAP output events); Phase 3's `console: "integratedTerminal"`/RunInTerminal runs the debuggee into the panel through this PTY backend (§12) |
| Status bar segments | [statusbar.py:40-95](yate/editor_view/statusbar.py#L40-L95) `refresh_status`; `_lsp_segment` [L97-122](yate/editor_view/statusbar.py#L97-L122) (state→text/style, READY appends ✖/▲ counts) | Add a similar `_debug_segment()`, inserted into the right-side assembly chain [L57-60](yate/editor_view/statusbar.py#L57-L60) |
| Keymap layer (raw bytes) | [keymaps/base.py:22-52](yate/keymaps/base.py#L22-L52) `SPECIAL_KEYS`, [L80-117](yate/keymaps/base.py#L80-L117) `parse_key`, [L120-150](yate/keymaps/base.py#L120-L150) `key_name`, [L204-215](yate/keymaps/base.py#L204-L215) `add_binding`; Textual key name → raw bytes **[keyproto/legacy.py:87](yate/keyproto/legacy.py#L87) `textual_key_to_raw`** (2026-09-28 verification: the former `editor_view/keys.py` was merged into this L0 leaf package; `event_to_raw` is at :52) | **Must be extended first**: `<shift-f5>` and other modified F keys currently parse as bare F5 ([base.py:96-98](yate/keymaps/base.py#L96-L98) handles only single-character shift); see §5.0 |
| Diagnostic report | [diagnostics.py:86-99](yate/diagnostics.py#L86-L99) section registry; lsp section [L391-414](yate/diagnostics.py#L391-L414); config section [L288-302](yate/diagnostics.py#L288-L302); `--diag` entry [cli.py:256-268](yate/cli.py#L256-L268) | Insert a `dap` section after lsp; note that the tests hard-code a 12-section list (see §8.2) |
| Template distribution | [services/user_setup.py:102-106](yate/services/user_setup.py#L102-L106) wildcard-copies `*.py.example` from the built-in extension directory | `example_js_dap.py.example` ships via `--setup-defaults` with zero changes |

---

## 2. Protocol differences between DAP and LSP (design rationale)

DAP (Debug Adapter Protocol) and LSP are **not the same message model**; they cannot
share a client — only the framing can be shared:

| Dimension | LSP (JSON-RPC 2.0) | DAP |
|------|--------------------|-----|
| Framing | `Content-Length: N\r\n\r\n` + JSON | **Identical** |
| Request | `{jsonrpc, id, method, params}` | `{seq, type:"request", command, arguments}` |
| Response | `{jsonrpc, id, result/error}` | `{seq, type:"response", request_seq, command, success, body, message}` |
| Server push | notifications via `method` | `{seq, type:"event", event, body}` |
| Reverse request | server request (rare) | reverse requests such as `runInTerminal` (Phase 1 declares them unsupported) |
| Handshake | `initialize` → `initialized` notification | `initialize` → the response carries capabilities → after receiving the server's **`initialized` event**: `setBreakpoints`/`setExceptionBreakpoints` → `launch` → `configurationDone` |
| Coordinates | 0-based row/column | **1-based rows, 1-based columns** (converted at the manager layer; the UI always receives 0-based) |
| Process model | one server process per project root | one adapter per **debug session**; the MVP is globally single-session |

debugpy integration (stdio, same as pylsp):

- After `pip install debugpy`, the `debugpy-adapter` executable becomes available (equivalent to
  `python -m debugpy.adapter`): it speaks DAP over stdio and spawns the debuggee itself; the debuggee's
  stdout/stderr come back through DAP `output` events
  (`console: "internalConsole"` + `redirectOutput: true`).
- No socket/attach port negotiation is needed and no `runInTerminal` is introduced; this is nearly identical to LSP's
  subprocess factory (`stderr=DEVNULL`, cwd=workspace root).

---

## 3. `editor_dap` package design (UI-free, pure standard library)

```text
yate/editor_dap/
  __init__.py     # Public exports (mirroring the package docstring and __all__ of editor_lsp/__init__.py)
  protocol.py     # DAP message construction/parsing; reuses editor_lsp's framing primitives
  client.py       # DapClient: one adapter process + handshake + seq/future + events
  manager.py      # DapManager: registry, session, breakpoint store, high-level debug actions
  types.py        # DebuggerConfig / Breakpoint / StackFrame / Scope / Variable /
                  # StoppedSnapshot / SessionState (LSP has no standalone types module; DAP builds its own)
```

### 3.1 protocol.py

The framing primitives are reused directly from LSP and re-exported (zero copy, zero
regression, no LSP changes):

```python
from yate.editor_lsp.protocol import (  # pure Content-Length framing shared with LSP
    MAX_MESSAGE_BYTES, decode_body, encode_message,
    parse_headers, read_message,
)
```

> Alternative (not recommended for this round): sink the framing into a neutral module
> `yate/editor_rpc/framing.py` and have both sides import it. The benefit is cleaner naming; the
> cost is touching the already-stable LSP module and its tests;
> listed as a §12 refactoring item.

DAP message layer:

```python
JSON_MESSAGES = ("request", "response", "event")

def build_request(seq: int, command: str, arguments: dict | None = None) -> dict
def build_response_body(message: dict) -> tuple[int, bool, str, object]
    # extract (request_seq, success, message, body) from a response
def is_event(message: dict, name: str | None = None) -> bool
def event_body(message: dict) -> dict
```

`DapError(RuntimeError)` is the package's error base class (counterpart to LSP's `LspError`
[client.py:55](yate/editor_lsp/client.py#L55));
§3.3's `DapResponseError`/`DapConnectionError` both inherit from it (counterpart to
`LspResponseError` [L59](yate/editor_lsp/client.py#L59)).

### 3.2 types.py

```python
@dataclass(frozen=True)
class DebuggerConfig:            # mirrors the shape of lsp ServerConfig (client.py:73-96)
    name: str                    # "python"
    command: str                 # absolute path of debugpy-adapter; empty string = unavailable
    args: list[str]
    filetypes: list[str]         # ["py"]
    env: dict[str, str] | None
    launch: dict[str, Any]       # static launch argument template (type/request/console/...)
    root_markers: list[str]
    def handles(self, filetype: str) -> bool: ...

@dataclass(frozen=True)
class Breakpoint:
    path: Path
    row: int                     # always 0-based (the manager +1s when speaking the protocol)
    condition: str | None = None # Phase 2

@dataclass(frozen=True)
class StackFrame:
    id: int
    name: str                   # function name / "<module>"
    path: Path | None
    row: int                    # 0-based (protocol row -1); -1 when there is no source
    column: int                 # 0-based
    source_present: bool

@dataclass(frozen=True)
class Variable:
    name: str
    value: str
    type_name: str
    variables_reference: int    # >0 means expandable; children_count for UI marking
    indexed_variables: int
    named_variables: int

@dataclass(frozen=True)
class Scope:
    name: str                   # "Locals" / "Globals"
    variables_reference: int
    expensive: bool

@dataclass(frozen=True)
class StoppedSnapshot:
    reason: str                 # breakpoint | step | exception | pause | entry
    thread_id: int
    thread_name: str
    frames: list[StackFrame]
    active_frame: StackFrame | None
    scopes: list[Scope]         # scopes of the active frame
    variables: dict[int, list[Variable]]  # variables_reference → fetched list
```

Session state enum (**not shared with LSP** — LSP's `ServerState`
[client.py:47-52](yate/editor_lsp/client.py#L47-L52)
only has CONFIGURED/STARTING/READY/FAILED/STOPPED, which cannot express running/paused):

```python
class SessionState(str, enum.Enum):
    CONFIGURED = "configured"   # registered, no session
    STARTING = "starting"       # during initialize → configurationDone
    RUNNING = "running"         # the debuggee is running
    PAUSED = "paused"           # after a stopped event
    TERMINATED = "terminated"   # the debuggee exited (session remnant; launch can restart)
    FAILED = "failed"           # startup failure / adapter EOF
```

(The READY window — adapter connected but debuggee not yet launched — is folded into
STARTING rather than listed separately.)

The manager → app event callback signature is exactly the same as LSP's: `on_event(kind: str)`,
where kind is one of `stopped | continued | output | terminated | initialized | failed`.
Upon the callback the UI reads `snapshot()`/`output_text()`/`session_state()` from the manager,
avoiding the design of a separate event payload type (any internally carried text stays a
manager-private record).

### 3.3 client.py — DapClient

The structure mirrors `LspClient` (same-named private members: `_next_seq`, `_pending: dict[int, Future]`,
`_read_task`, `_bg_tasks`, `_write_lock`, `connect=` transport injection,
`init_timeout`, the `_connecting` future). The constructor signature is deliberately aligned with LSP so the
`client_factory` shape matches (counterpart:
[manager.py:187-193](yate/editor_lsp/manager.py#L187-L193)):

```python
class DapResponseError(DapError):  # success=False: command + message + body
class DapConnectionError(DapError):

class DapClient:
    def __init__(self, config: DebuggerConfig, root_path: Path, *,
                 on_event=None, connect=None,
                 init_timeout: float = 20.0) -> None: ...

    async def start(self) -> dict:
        """Spawn the adapter (_connect) + initialize handshake; returns capabilities."""
        # initialize arguments (frozen; extensions may not override common parameters):
        # {
        #   "adapterID": "yate", "clientID": "yate",
        #   "clientName": "yate", "locale": "en",
        #   "linesStartAt1": True, "columnsStartAt1": True,
        #   "pathFormat": "path",
        #   "supportsRunInTerminalRequest": False,
        #   "supportsVariableType": True,
        #   "supportsVariablePaging": False,
        #   "supportsConditionalBreakpoints": False,   # becomes True in Phase 2
        # }

    async def wait_initialized_event(self, timeout: float = 10.0) -> None: ...
    async def set_breakpoints(self, path: Path, rows_1based: list[int]) -> list[dict]: ...
    async def set_exception_breakpoints(self, filters: list[str]) -> None: ...
    async def launch(self, arguments: dict) -> None: ...
    async def configuration_done(self) -> None: ...

    async def threads(self) -> list[tuple[int, str]]: ...
    async def stack_trace(self, thread_id: int, levels: int = 50) -> list[dict]: ...
    async def scopes(self, frame_id: int) -> list[dict]: ...
    async def variables(self, variables_reference: int) -> list[dict]: ...
    async def evaluate(self, expression: str, *, frame_id: int | None,
                       context: str = "repl") -> dict: ...

    async def continue_(self, thread_id: int) -> None: ...
    async def next_(self, thread_id: int) -> None: ...
    async def step_in(self, thread_id: int) -> None: ...
    async def step_out(self, thread_id: int) -> None: ...
    async def pause(self, thread_id: int) -> None: ...
    async def restart(self) -> None: ...              # Phase 2
    async def terminate(self) -> None: ...           # graceful termination of the debuggee
    async def disconnect(self, *, terminate_debuggee: bool = True) -> None: ...
    async def stop(self) -> None: ...                # fallback terminate/kill (mirrors LSP teardown)
```

dispatch rules (`_dispatch`):

- `type=="response"`: look up the future by `request_seq`; on `success=false` complete with
  `DapResponseError`;
- `type=="event"`: forward `on_event(event_name, body)`; the client itself only captures
  `initialized` (sets the future) and `exited`/`terminated` (records the exit code for reporting);
- `type=="request"` (reverse request): Phase 1 uniformly replies
  `success=false, message="unsupported by yate"` (capabilities already declare
  no runInTerminal support, so a well-behaved adapter will not send it).

A peculiarity of `launch()`: debugpy only returns the response to the `launch` request after the
debuggee has started, so we must not wait for it before configurationDone — **the standard DAP
sequence is to send configurationDone right after launch, without waiting for the launch
response** (the response comes back naturally later).
Implementation-wise, launch uses `start_request` (grabs the future but does not await), then awaits
configurationDone. Tests must pin down this ordering.

Process spawn/teardown directly replicates LSP's proven pieces: `create_subprocess_exec` inside
`_connect()`
[client.py:247-285](yate/editor_lsp/client.py#L247-L285)
(`stderr=DEVNULL`, cwd=root, L255-263) + the in-flight stop branch (L265-284);
`stop()`/`_cleanup`
[L287-352](yate/editor_lsp/client.py#L287-L352)
uses the `_connecting` future to wait for an in-flight `_connect()` to finish; Windows cwd
occupation / leftover subprocesses are handled by the same chain (test pinned at
[test_lsp.py:387](tests/test_lsp.py#L387)).

### 3.4 manager.py — DapManager

```python
class DapManager:
    def __init__(self, *, workspace_root=None, on_event=None,
                 client_factory=None) -> None:
        # client_factory: Callable[[DebuggerConfig, Path], DapClient] | None
        ...

    # ---- Registration (extensions/yaterc), mirrors LspManager
    def register_debugger(self, config: DebuggerConfig) -> None: ...  # replace-by-name, same semantics as L91-115
    def configs(self) -> list[DebuggerConfig]: ...
    def config_for(self, filetype: str) -> DebuggerConfig | None: ...
    def states(self) -> dict[str, SessionState]: ...   # registry view (for diag; not started = CONFIGURED)
    def error_for(self, name: str) -> str: ...

    # ---- Breakpoints (UI-free; dict[path, set[row]], 0-based)
    def toggle_breakpoint(self, path: Path, row: int) -> bool: ...  # returns the new state
    def breakpoints_for(self, path: Path) -> list[int]: ...
    def has_breakpoint(self, path: Path, row: int) -> bool: ...
    def clear_breakpoints(self, path: Path | None = None) -> None: ...

    # ---- Sessions (MVP single session; keeps the evolution room for a sessions dict)
    async def launch(self, doc_or_path, *, program_args=None) -> bool: ...
    async def resume(self) -> None: ...          # continue
    async def step_over(self) -> None: ...
    async def step_into(self) -> None: ...
    async def step_out(self) -> None: ...
    async def pause(self) -> None: ...
    async def stop_session(self) -> None: ...
    async def evaluate(self, expression: str) -> str: ...
    async def expand_variable(self, variables_reference: int) -> list[Variable]: ...

    def snapshot(self) -> StoppedSnapshot | None: ...
    def session_state(self) -> SessionState: ...
    def output_text(self) -> str: ...            # panel output buffer (ring-capped at N KB)
    def active_location(self) -> tuple[Path, int] | None: ...  # execution line (0-based)

    async def shutdown_all(self) -> None: ...
    def set_debug_options(self, options: dict) -> None: ...     # yaterc debug_options
```

Key behaviors:

1. **Root/program resolution**: replicates LSP `root_for`'s three-tier logic
   ([manager.py:172-185](yate/editor_lsp/manager.py#L172-L185):
   if a `workspace_root` callback exists and the file is under it → workspace root; otherwise walk
   up looking for root_markers; failing that, the file's parent directory); `program` must be an
   absolute path; only **saved files without unsaved changes** are supported, otherwise return
   False and raise the `failed` callback, with the UI prompting to save first.
2. **Launch argument synthesis**: `{**config.launch, "program": ..., "args": ...,
   "cwd": str(root), **self._debug_options}`; debug_options merges only the
   **cross-adapter generic keys** (Phase 1: env/stopOnEntry/args); unknown keys are collected as
   errors, never passed blindly; adapter-specific keys (justMyCode, outputCapture, etc.) come from
   the extension's `launch` template (see the layering rationale in §4.3). If the template
   mistakenly writes program/cwd that conflicts with the injected keys, the injected values win
   and the conflict is recorded in diagnostics.
3. **Startup sequence** (serialized within the event loop):
   `client.start()` → wait for the `initialized` event → `set_breakpoints` for **every file with
   stored breakpoints**, one by one → `set_exception_breakpoints([])` →
   `launch(args)` (not awaiting the response) → `configurationDone()`;
   on failure of any step: state FAILED, the `failed` callback (with reason), teardown.
4. **stopped event handling**: pull threads (take the name of the event's threadId; fall back to
   "Thread N") → stackTrace (capped at 50 frames) → pull scopes for frame 0 →
   pull variables for non-expensive scopes (expensive ones are pulled on demand when expanded, via
   `expand_variable`) → assemble the `StoppedSnapshot` into `self._snapshot` →
   `on_event("stopped")`. Individual fetch failures degrade gracefully (e.g. a variables failure
   keeps the frames); the event handling must never raise.
5. **continued/output/terminated**: continued clears the snapshot and raises the
   "continued" callback; output appends to the ring buffer (distinguishing the
   `category` of stdout/stderr/console, normalizing `\r`/`\n`), raises the "output" callback;
   terminated/exited: raise the "terminated" callback (with exit code), state TERMINATED, keep the
   output buffer until the next launch, and the client goes to cleanup while breakpoints are
   **kept** (VS Code behaves the same way).
6. **Single-session constraint**: launching while RUNNING/PAUSED/STARTING returns False and
   raises `failed` ("debug session already active; use :debug-stop").
7. **Coordinate conversion**: 1-based↔0-based only at the client↔manager boundary;
   `StackFrame.row` is -1 when there is no source (`source is None`).
8. **Purely async, no Textual import**: the manager imports only asyncio/dataclasses/
   pathlib/typing + this package + `editor_core.document.Document` (**runtime direct
   import, not TYPE_CHECKING** —
   [manager.py:23](yate/editor_lsp/manager.py#L23)
   does exactly this; `editor_core` is the UI-free core layer and pulls in no textual; DAP keeps
   the same boundary).

---

## 4. Extension layer: `api.dap` and the built-in `python_dap.py`

### 4.1 DapExtensionBridge (services/extensions.py)

Symmetric with [LspExtensionBridge](yate/services/extensions.py#L52-L96)
(same conventions: `name` positional, the rest keyword-only, empty command = lazy failure);
`ExtensionAPI` gains a `dap` property (right next to the
[lsp property L221-224](yate/services/extensions.py#L221-L224)):

```python
class DapExtensionBridge:
    """``api.dap`` -- register debug adapters from an extension."""
    def register_debugger(self, name: str, *, command: str, args=None,
                          filetypes=None, env=None,
                          launch: dict | None = None,
                          root_markers=None) -> None: ...
    def statuses(self) -> dict[str, str]: ...
    def has_state(self, name: str, state: str) -> bool: ...   # aligned with the LSP bridge L94-96
```

Parameter validation/defaults are done inside the bridge (`root_markers=None` yields the DAP
default marker tuple,
isomorphic to the LSP bridge [L86-87](yate/services/extensions.py#L86-L87));
it constructs a `DebuggerConfig` and hands it to `self._app.dap.register_debugger(...)`.

### 4.2 extensions/python_dap.py (built-in, disableable)

Mirrors the docstring and discovery logic of [python_lsp.py](yate/extensions/python_lsp.py)
with **five-tier discovery (including an all-empty fallback)** (one tier more than the old plan:
the interpreter-adjacent launcher, replicating LSP's `_venv_langserver`
[python_lsp.py:39-52](yate/extensions/python_lsp.py#L39-L52),
covering the case where a venv's Scripts directory is not on PATH):

```python
# Disable: disabled_extensions = ["python_dap"]
# Override: set YATE_PYTHON_DAP=C:\venv\Scripts\debugpy-adapter.exe
# Opt-out: YATE_PYTHON_DAP=0 registers but never spawns (lazy failure)

def discover_command() -> tuple[str, list[str]]:
    # 1) YATE_PYTHON_DAP (shlex.split(posix=True); 0/off/false/none/no means opt-out)
    # 2) shutil.which("debugpy-adapter")
    # 3) Interpreter-adjacent launcher: debugpy-adapter.exe / .cmd / .bat / extensionless
    #    under the sys.executable directory (when the venv's Scripts is not on PATH)
    # 4) importlib.util.find_spec("debugpy") present →
    #    (sys.executable, ["-m", "debugpy.adapter"])
    # 5) ("", [])

def setup(api):
    command, args = discover_command()
    api.dap.register_debugger(
        name="python", command=command, args=args,
        filetypes=["py"],
        root_markers=["pyproject.toml", "setup.py", "setup.cfg",
                      "requirements.txt", "Pipfile", ".git"],
        launch={
            "type": "python", "request": "launch",
            "console": "internalConsole", "redirectOutput": True,
            "justMyCode": False, "subProcess": True, "stopOnEntry": False,
        },
    )
```

At launch time `program/args/cwd/env/pythonPath` are injected by the manager;
`justMyCode=False` is hard-coded as the template default in Phase 1 (more intuitive when
debugging third-party/stdlib code);
that key is debugpy-specific and is **not** exposed for yaterc override (rationale and the future
channel: note at the end of §4.3).

Extension loading timing: the existing `load_startup_services`
([app.py:1754-1761](yate/app.py#L1754-L1761))
has only two steps, `_load_extensions()` + `_register_configured_servers()`;
DAP registration takes effect naturally in the same `setup(api)` pass; Phase 1 needs no third step.

### 4.3 yaterc: `debug_options`

config.py gains one plain dict option (not the LanguageServerSpec-style complex validation):

```python
# The Phase 1 whitelist has only three cross-adapter generic keys: env / stopOnEntry / args
debug_options = {"stopOnEntry": False}
debug_options = {"env": {"FLASK_DEBUG": "1"}}   # merged into the debuggee environment
# console is fixed to internalConsole; the console key is unlocked in Phase 3 together with integratedTerminal
```

`_KNOWN_OPTIONS` ([config.py:48-51](yate/config.py#L48-L51))
gains `"debug_options"`; the value must be a dict, and keys must be within the **cross-adapter
generic whitelist**
(Phase 1: `env`/`stopOnEntry`/`args`; `console` waits for Phase 3), otherwise the existing
config error-collection style records it in `config.errors` (visible in the startup message lines
+ the yaterc section's load errors +
`--diag`) and the key is ignored. Adapter-specific keys (debugpy's `justMyCode`/
`subProcess`, js-debug's `outputCapture`/`sourceMaps`/`skipFiles`)
**do not enter** the yaterc whitelist; they are only given in the extension's `launch`
template — guaranteeing that when switching adapters, yaterc options never blindly forward
unknown keys.

> Implementation note: if `justMyCode` in the example above should become user-overridable via
> yaterc, go through a dedicated environment variable / documented approach read by the debugpy
> extension itself, **not** by loosening the generic
> whitelist; Phase 1 simply provides no such override (the template value justMyCode=False is
> final). Declarative
> `debug_adapters` is listed for Phase 2.

### 4.4 Extension example: `extensions/example_js_dap.py.example` (new)

Ships a JavaScript/Node debugging extension example, demonstrating that "any stdio DAP adapter
can be hooked up through `api.dap`". Same directory level and suffix convention as
`example_ext.py.example` (`.py.example` files are not auto-loaded; `--setup-defaults` copies them
via the
[user_setup.py:102-106](yate/services/user_setup.py#L102-L106)
`*.py.example` wildcard into `~/.yate/extensions/`; the user activates it by renaming to
`.py`).

Adapter: the standalone npm package of
[microsoft/vscode-js-debug](https://github.com/microsoft/vscode-js-debug),
command name `js-debug-adapter` (stdio DAP), installed with
`npm install -g js-debug-adapter`. Full content of the example file:

```python
# Example yate extension: debug JavaScript / Node.js programs via DAP.
#
# Install:
#   1) npm install -g js-debug-adapter
#      (the standalone stdio build of microsoft/vscode-js-debug)
#   2) copy this file to ~/.yate/extensions/example_js_dap.py
#      (drop the .example suffix; or run: yate --setup-defaults, then rename)
#   3) open a .js file and press F5.
#
# Override the adapter with YATE_JS_DAP, e.g.
#   set YATE_JS_DAP=C:\node\js-debug-adapter.cmd
# Set YATE_JS_DAP=0 to register but never spawn (lazy failure on F5).
#
# Phase-1 limitations (see yate/docs/dap.en.md):
#   * internalConsole only — debuggee stdout/stderr appear in the debug panel;
#   * js-debug sends a "startDebugging" reverse request to auto-attach child
#     processes; yate answers "unsupported" in Phase 1, so only the root
#     process is debugged (subProcess-style nesting arrives in Phase 2).

from __future__ import annotations

import os
import shlex
import shutil
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from yate.services.extensions import ExtensionAPI


def discover_command() -> tuple[str, list[str]]:
    """(executable, args) for the standalone js-debug DAP adapter."""
    override = os.environ.get("YATE_JS_DAP", "").strip()
    if override.lower() in {"0", "off", "false", "none", "no"}:
        return "", []
    if override:
        parts = shlex.split(override, posix=True)
        if parts:
            return parts[0], parts[1:]
    found = shutil.which("js-debug-adapter")
    return (found, []) if found else ("", [])

def setup(api: "ExtensionAPI") -> None:
    command, args = discover_command()
    api.dap.register_debugger(
        name="node",
        command=command,
        args=args,
        filetypes=["js", "mjs", "cjs", "jsx"],
        # TypeScript ("ts", "tsx") works too when the program is runnable,
        # e.g. NODE_OPTIONS with a loader / tsx; add the filetypes as needed.
        root_markers=["package.json", "jsconfig.json", ".git"],
        # Adapter-specific launch keys live here (never in yaterc):
        launch={
            "type": "pwa-node",      # js-debug session type (also "node")
            "request": "launch",
            "console": "internalConsole",
            "outputCapture": "std", # route console.log/process.stdout to DAP output
            "sourceMaps": True,
            "cascadeTerminateToParents": True,
            "skipFiles": ["<node_internals>/**"],
            # "program", "args", "cwd" are injected by DapManager at launch.
        },
    )
```

Key points (written into the dap documentation; the example header comments stay brief):

- The `adapterID` of `initialize` is fixed by yate to `"yate"`; adapter selection is governed
  by `launch["type"]` (`pwa-node`) — this is the key to multiple adapters coexisting;
  the §3.3 client does not allow extensions to override initialize common parameters;
- Only three differences from python_dap: the discovery command, filetypes/root_markers,
  and the adapter-specific launch template; the session/breakpoint/stepping/variable chains are
  fully reused;
- On Windows, global npm installs often produce `js-debug-adapter.CMD`;
  `shutil.which` and `asyncio.create_subprocess_exec` handle it via the existing LSP spawn
  path (the same proven chain as pyright-langserver.cmd);
- Lazy failure when the adapter is missing: registration proceeds as usual; F5 only then reports
  `js-debug-adapter not found — npm install -g js-debug-adapter`.

### 4.5 Other stdio adapters that fit the same pattern (documentation list example, not built-in)

| Language | adapter command | launch type/notes |
|------|--------------|------------------|
| JS/TS/Node | `js-debug-adapter` | `pwa-node` (bundled with this plan as the example) |
| C/C++/Rust | `gdb -i dap` / `lldb-dap` / `codelldb` | use `args=["-i","dap"]` when args is not an executable path; the bridge parameters already support it |
| Go | `dlv dap` | adapter-specific keys such as `mode: debug` go into the launch template |
| Ruby | `rdbg --open --command --` | |
| Bash | `bash-debug` (the adapter of `@vscode/bash-debug`) | needs launch keys such as pathBash |

The dap documentation uses the JS example as the full walkthrough; the rest are presented as
"discovery command + launch template difference" tables.

---

## 5. TUI integration (editor_view / app_features / app)

### 5.0 Prerequisite rework: the keymap layer and the F5 conflict (missed by the old plan; must be done first)

**Fact 1: F5 is already taken.** In the vsc keymap, F5 is the ex command line entry
([vsc.py:88-91](yate/keymaps/vsc.py#L88-L91),
action `command_prompt`, registered at
[actions.py:156](yate/actions.py#L156)).
In vsc mode `:` is an **ordinary input character** (colons must be typed directly into code,
deliberately unbound;
see the welcome page comment at [editor.py:539-542](yate/editor_view/editor.py#L539-L542));
the ex command line is triggered by `:` only in vim mode
([vim.py:200](yate/keymaps/vim.py#L200),
[L381](yate/keymaps/vim.py#L381)).
The manual documents F5=command line in 6 places in each of en/zh (**the two editions differ in
line numbers**):
[manual.en.md](yate/resources/manual.en.md)
L181/L329/L347/L530/L554/L1346;
[manual.zh.md](yate/resources/manual.zh.md)
L172/L314/L331/L499/L518/L1213.
Other F-key usage: F1 help, F2 shell, F3 find next, F4 replace, F8 manual;
**F6/F7/F9/F10/F11/F12 are free**.

**Fact 2: modified F keys currently cannot be parsed.** [parse_key](yate/keymaps/base.py#L80-L117)
degrades `<shift-f5>` to a bare F5 sequence (the shift branch only uppercases single characters,
[base.py:96-98](yate/keymaps/base.py#L96-L98));
the modifier table of [textual_key_to_raw](yate/keyproto/legacy.py#L87) (2026-09-28
verification: the former
`editor_view/keys.py` was merged into this L0 leaf package)
covers only arrow keys/home/end/tab, no F keys. Shift+F5/Shift+F11 have no usable keybinding.

**Decision (recommended implementation; the review may overturn it)**:

1. **F5 goes to debugging per the VS Code convention** (no session=launch, PAUSED=continue,
   RUNNING=noop with a message hint); the ex command line in vsc mode moves to **F7** (currently
   free; `:set keymap`-style customization is left for future keymap configurability, Phase 2).
   `:` remains an ordinary input character. Update the vsc.py comments (L88-90) and binding
   (L91), the 6 references in each of the manual en/zh (line numbers in Fact 1), and the README
   key tables ([README.md:89](README.md#L89),
   [README.zh.md:109](README.zh.md#L109) and [L412](README.zh.md#L412));
   the F1 help overlay is generated automatically from the key tables (explained at manual.en.md
   L260-261), so after adding
   the new DBG category it appears automatically, no separate change needed. **The welcome
   page hints do not contain F5**
   ([editor.py:535-548](yate/editor_view/editor.py#L535-L548)
   has only Ctrl+P / Alt+Shift+P / Ctrl+F / Ctrl+` / Ctrl+S / F1, plus
   the vim-only `:` comment at L539-542), so no F5 text needs migrating; whether to list debug
   keys on the welcome
   page is new content, decided at implementation time.
   - Alternative A (conservative): keep F5 for the ex line; debug start is not bound to F5 but
     uses `:debug`/the command palette with F9-F11 stepping — deviates from VS Code muscle
     memory;
   - Alternative B: F5 is implicitly reused based on "whether the current filetype has a
     registered debugger" — unpredictable
     behavior, not recommended.
2. **Extend the keymap layer to support modified F keys**. xterm convention: the `~` family base
   codes for F5-F12 are F5=15, F6=17, F7=18, F8=19, F9=20, F10=21, F11=23, F12=24;
   with modifiers the sequence is `\x1b[<code>;<param>~`, param = 2(shift)/3(alt)/
   5(ctrl)/6(ctrl+shift). Rework points:
   - [base.py](yate/keymaps/base.py):
     `parse_key` assembles the parameter sequence for `~`-family F keys per modifiers; `key_name`
     and
     `KEY_ALIASES` ([L55-77](yate/keymaps/base.py#L55-L77))
     gain the reverse mapping so the help overlay can display `<shift+f5>`;
   - [keyproto/legacy.py](yate/keyproto/legacy.py) (2026-09-28 verification: formerly
     `editor_view/keys.py`):
     `textual_key_to_raw` recognizes Textual's `shift+f5`/`ctrl+shift+f5` event names (mods
     sorted-tuple matching, in the style of the existing modifier table);
   - This round implements only the shift combinations actually used by debugging (Shift+F5,
     Shift+F11);
     the other parameter sequences are supported in one go but not bound.
3. **Both keymaps gain debug keys**: vsc takes effect globally; vim only in NORMAL/VISUAL modes
   (INSERT is not intercepted, handled by the vim keymap's mode gating, no conflict with its
   existing F-key blanks). vim users can always use the `:debug` command family.
4. Add the help category constant `DBG = "Debug"` (the top-of-file constant area of vsc.py
   [L8-16](yate/keymaps/vsc.py#L8-L16)),
   and the help page groups automatically.

### 5.1 Breakpoint and session state model (app side)

- The single store for breakpoints is `DapManager` (keyed by path); the App keeps no other copy;
- The execution line `self.dap.active_location()` is read by the gutter;
- `_on_dap_event(kind: str)` (immediately after
  [_on_lsp_event L1316-1325](yate/app.py#L1316-L1325),
  the same event-loop thread-safety convention):
  - stopped/continued: refresh all editor views (gutter marks/execution line),
    refresh the debug panel (stack/variables/output), refresh the status bar; on stopped the
    panel auto-switches to info;
  - output: if the panel is open, append the render; if not, give a "●" hint on the status
    bar/message line that new output arrived;
  - terminated: the message line shows the exit code, the gutter is restored, the panel keeps
    its output;
  - failed: the message line shows the reason in red (when the adapter is missing, include the
    `pip install debugpy` hint);
- All actions are launched with `self.run_worker(coro, group="dap", exclusive=False,
  exit_on_error=False)` (the paradigm of the lsp-sync group at
  [app.py:1310-1313](yate/app.py#L1310-L1313)); the action functions themselves never block the
  event loop.

### 5.2 Gutter marks (editor.py)

[gutter_width()](yate/editor_view/editor.py#L269-L271)
changes from `max(3, digits) + 3` to `+ 4`; the gutter layout expands from
`space|line number|space|diagnostics` ([L460-463](yate/editor_view/editor.py#L460-L463))
to `space|line number|space|diagnostics|debug mark`, with constant width (independent of session
presence, avoiding horizontal text flicker); the completion popup follows automatically because
it reuses gutter_width
([completion.py:135](yate/app_features/completion.py#L135)),
no separate change needed:

| Case | Debug mark column |
|------|----------|
| Execution line (active_location hits document+row) | `▶`, t.yellow, bold |
| Ordinary breakpoint row | `●`, t.red |
| Execution line that hit a breakpoint | `▶` wins (yellow) |
| Others | space |

Extra whole-line treatment for the execution line: bold line number + line background
`t.surface` (the MVP directly reuses the surface background the current line already has at
[L438-439](yate/editor_view/editor.py#L438-L439),
zero Theme changes; no new color fields). The diagnostic column logic is untouched.
Breakpoint red/execution yellow are both existing fields (t.red/t.yellow). The welcome page
renders through the same gutter; during implementation verify that its centering
(`_render_welcome` uses gutter_w as the left boundary) is not skewed.

### 5.3 Debug panel: widget + feature layering (two new files)

**Widget**: `editor_view/debug_panel.py` (mirroring the Textual parts of
[editor_view/terminal.py](yate/editor_view/terminal.py): `DebugPanel(Vertical)` corresponding to
`TerminalPanel`
[terminal.py:326](yate/editor_view/terminal.py#L326),
wrapping a focusable `DebugView(Widget, can_focus=True)` corresponding to
`TerminalView` [L56](yate/editor_view/terminal.py#L56),
responsible only for rendering and keys, holding no debug state; **no editor_term dependency**;
the panel
has no PTY). Mounted at
[compose's #bottom-dock](yate/app.py#L1695-L1699)
(above `TerminalPanel`), initial `display=False`; in on_mount it grabs references and sets the
height the same way terminal does ([L1710-1712](yate/app.py#L1710-L1712)).

**Feature lifecycle**: `app_features/debug.py` (mirroring
[app_features/terminal.py](yate/app_features/terminal.py):
module-level `toggle_debug_panel/open_debug_panel/close_debug_panel(app)`,
the state flag `_debug_visible` stays on the app; the worker orchestration of launch/step/stop
also
lives here). Mutually **exclusive** with the terminal panel: opening the debug panel calls
`close_terminal(app)` ([terminal.py:49-58](yate/app_features/terminal.py#L49-L58)),
and vice versa; the height shares the config `terminal_height`
([config.py:93](yate/config.py#L93)),
`:set terminal_height` takes effect for both, no new config item.

Dual modes:

- **out mode**: the debuggee output stream (rendered from the output events ring buffer, stderr
  distinguished by color:
  the MVP uses t.fg_dim + a red message header to mark stderr lines, no ANSI parsing).
  One evaluate input line at the bottom: input starts with `>`, Enter sends
  `evaluate(context="repl")`, and the result/exception is appended as console-category output;
- **info mode**: on stopped shows
  `Threads → Stack frames (current frame highlighted ▶) → Scopes → Variables (two-level
  tree indent; variables_reference>0 marked with `+`; Enter expands via manager
  expand_variable)`. When not stopped, displays "program is running / not started".
- Mode switching: Tab while the panel is focused, or the command `:debug-panel out|info`; the
  stopped event auto-switches to info, continued auto-switches to out.

The MVP does not do: watch expressions, thread switching (defaults to the stopped event's
threadId; other threads are shown read-only at the top of info but are not switchable), in-place
variable editing
(setVariable), hover inline values (hover evaluation).

### 5.4 Status bar (statusbar.py)

Following `_lsp_segment`
([statusbar.py:97-122](yate/editor_view/statusbar.py#L97-L122)),
add `_debug_segment()` and hook it into the right-side assembly chain
([L57-60](yate/editor_view/statusbar.py#L57-L60)).
It shows only when the session is not CONFIGURED/TERMINATED; with no session it takes zero space
and does not affect the existing width budget:

```text
▮ debug: python  paused at main.py:42
▮ debug: python  running
▮ debug: python  failed: debugpy-adapter not found (pip install debugpy)
```

### 5.5 Actions, commands and keybindings

Actions are registered in the `populate` of [actions.py](yate/actions.py)
(keybindings reference action names only; the action bodies forward to
`app_features/debug.py`):
`debug_start_or_continue` (the single F5 action dispatching on session state: no session→launch,
PAUSED→continue, RUNNING→message hint), `toggle_breakpoint`, `step_over`,
`step_into`, `step_out`, `pause_debug`, `debug_stop`, `debug_panel`.

Commands are registered in
[register_commands](yate/app_features/commands.py#L45)
(searchable in the command palette, bindable to keys, callable by extensions):

| ex command | Action | vsc default key (after migration) | vim |
|---------|------|-----------|-----|
| `:debug [path]` | Start debugging (current file/specified file; prompts to save first if unsaved) | **F5** (no active session) | F5 in NORMAL |
| `:cont` (`:continue`) | Continue | **F5** (when PAUSED) | F5 in NORMAL |
| `:break` | Toggle the breakpoint on the current line | **F9** | F9 in NORMAL |
| `:next` | step over | **F10** | F10 in NORMAL |
| `:step` | step into | **F11** | F11 in NORMAL |
| `:finish` | step out | **Shift+F11** (needs the §5.0 keymap rework) | same |
| `:pause-debug` | Pause (pause) | F6 | F6 in NORMAL |
| `:debug-stop` | Terminate the session (terminate→disconnect) | **Shift+F5** (needs the rework) | same |
| `:debug-restart` | Restart (Phase 2; this round the command replies "not yet") | — | — |
| `:eval [expr]` | Evaluate while paused; the result goes to the message line/panel | none (panel input) | same |
| `:debug-panel [out\|info]` | Open/switch the debug panel | F12 | F12 in NORMAL |
| (migrated) ex command line | the original F5 action `command_prompt` | **F7** (§5.0 decision) | `:` unchanged |

F5 contextual behavior: no active session=launch, PAUSED=continue, RUNNING=noop with a
message hint. F9 also allows toggling breakpoints without a session (breakpoints exist before
the session; they are pushed down in bulk at launch, see the §3.4 startup sequence).

### 5.6 Shutdown paths

- Exiting the App: in the teardown sequence
  [app.py:1741-1750](yate/app.py#L1741-L1750)
  insert `await self.dap.shutdown_all()` between terminal/lsp;
  terminate gets a 3s grace period before disconnect/kill, so exit never hangs; the teardowns
  stay isolated from each other (following the existing try/except pattern);
- Closing the debugged file: does not affect the session (breakpoints are keyed by path);
  reopening the same file restores the breakpoint marks naturally;
- Adapter crash/EOF: the reader ends → state FAILED → the failed event
  ("debug adapter exited") + the panel keeps its existing output.

---

## 6. Error handling and discoverability

| Scenario | Behavior |
|------|------|
| debugpy not installed | The extension registers as usual (lazy failure, same as pylsp); at `:debug` the message line shows: `no Python debug adapter found — pip install debugpy (or set YATE_PYTHON_DAP)`, no traceback popup |
| initialize timeout/process spawn failure | FAILED + message line; the teardown leaves no subprocess behind (reuses LSP's in-flight spawn handling) |
| The debuggee exits immediately | terminated event + exit code; the panel keeps its output for troubleshooting |
| Starting an unsaved/pathless file | Refused with a save prompt |
| Pressing F5 again while debugging | continue; in non-paused states a message hint, no duplicate launch |
| evaluate called while running | Returns the "paused only" message, no request sent |
| js-debug sends the `startDebugging` reverse request (auto-attaching child processes) | Phase 1 replies unsupported, only the root process is debugged; stated clearly in the docs/example comments, supported in Phase 2 |
| The terminal does not send modified F key sequences (some terminals/multiplexers) | Every action has a `:command` and command-palette fallback; the dap doc's "keybindings" section lists this limitation and the raw Shift+F5 sequences |
| All single-file unit tests use in-memory fake adapters | `client_factory`/`connect` dual injection points, zero real processes (the same technique as the LSP tests) |

`yate --diag` adds a new **`[dap]`** section after the `[lsp]` section
([diagnostics.py:391-414](yate/diagnostics.py#L391-L414)):
the list of registered debuggers, filetypes, the discovered
command (or `(none)`), extension opt-out status, launch template key names, and the current
session state. The style follows the lsp section's two-column indentation.

---

## 7. Implementation steps (Phase 1)

0. **Prerequisite**: keymap layer support for modified F keys (§5.0 Fact 2), covering
   base.py/keys.py/key_name and unit tests; the F5→F7 migration (the vsc.py binding at L91 and
   the L88-90 comments, 6 places in each of the manual en/zh, the three README key table lines;
   the welcome page has no
   F5 text, no change; the help overlay is generated automatically, see §5.0 decision 1).
1. `editor_dap/protocol.py`, `types.py`, `client.py` (get the full-sequence tests over an
   in-memory fake adapter passing before any UI).
2. `editor_dap/manager.py` (registry, breakpoints, launch sequence, stopped snapshot,
   output buffer, single session, shutdown) + `__init__.py` exports.
3. `services/extensions.py` adds `DapExtensionBridge` and `api.dap`.
4. `extensions/python_dap.py` (five-tier discover + launch template).
5. `extensions/example_js_dap.py.example` (a complete Node/js-debug example,
   with install/limitation header comments).
6. `config.py`: the `debug_options` option and the cross-adapter generic whitelist;
   add the section to yaterc.example.
7. `actions.py` debug actions; `app_features/debug.py` lifecycle and worker
   orchestration; `app_features/commands.py` registers the `:debug` family; vsc/vim
   keybindings (§5.5).
8. `app.py`: `self.dap` construction (L199 area), `_on_dap_event` (L1316 area),
   compose/on_mount mounting of DebugPanel (L1695/L1710 area), panel mutual exclusion,
   teardown shutdown (L1747 area).
9. `editor_view/debug_panel.py`; editor.py gutter +1 column and execution line background;
   statusbar debug segment.
10. `diagnostics.py` dap section (sync the section-list constant in the tests, §8.2).
11. Documentation (§9); the full test suite + pyright strict + manual verification against real
    debugpy/js-debug (§8.3).

---

## 8. Test plan

### 8.1 Unit (no real processes, mirroring the LSP test techniques)

The existing LSP test techniques (copied directly): an in-memory fake framing reader
(`FakeReader`, [test_lsp.py:40](tests/test_lsp.py#L40)),
a TCP loopback fake server harness
(`FakeProc`/`ServerHarness`, [L144-240](tests/test_lsp.py#L144-L240),
injected via `connect=`), and at the manager level `FakeClient` + a `client_factory`
session fixture ([L471](tests/test_lsp.py#L471),
[L573-600](tests/test_lsp.py#L573-L600)).

**tests/test_dap_protocol.py**: build_request shape
(seq/type/command/arguments); response parsing (success/error,
request_seq correlation); event detection; the reused framing round trip
(encode→parse_headers→decode_body); rejection of an oversized Content-Length.

**tests/test_dap_client.py**: a scripted in-memory adapter (a queue receives messages, replying
in order with the initialize response / initialized event / each response /
stopped+output events / terminated):
- the initialize arguments contain adapterID/linesStartAt1/pathFormat;
- **Order pinned**: setBreakpoints → launch (not awaited) →
  configurationDone; assert the received command sequence;
- responses matched by request_seq (out-of-order returns still resolve correctly);
- success=false → DapResponseError; initialize timeout → FAILED + teardown;
- stop() terminates an in-flight spawn (replicating LSP's Windows cwd-occupation lesson;
  counterpart
  [test_lsp.py:387](tests/test_lsp.py#L387));
- a reverse request receives the unsupported response.

**tests/test_dap_manager.py**:
- registration/lookup by filetype/replace-by-name (counterpart to LSP
  [test_lsp.py:530](tests/test_lsp.py#L530));
- breakpoint toggle dedup, grouping by file, 1-based conversion assertions (capture
  the setBreakpoints argument lines=[n+1...]);
- launch argument synthesis (program absolute path, cwd=root, debug_options whitelist
  merge, unknown keys rejected); unsaved files rejected; a second launch with an active session
  rejected;
- the stopped-event-driven threads→stackTrace→scopes→variables fetch chain and
  snapshot assembly (including degraded handling when the scopes fetch fails, and row=-1 when a
  frame has no source);
- step/continue/pause/terminate forwarding the correct threadId;
- output buffer categorization and the ring cap; terminated clears the snapshot but keeps
  breakpoints;
- shutdown_all idempotent.

**tests/test_python_dap_ext.py**: the five discovery tiers (env override/opt-out,
which hit, interpreter-adjacent launcher hit, find_spec hit →
`sys.executable -m debugpy.adapter`, all empty); the registered launch template and
filetypes; not loaded under the disabled_extensions mechanism (via the existing
[test_extensions.py](tests/test_extensions.py)
loading facilities).

**tests/test_dap_examples.py**: static/load checks of the bundled
`extensions/*_dap.py.example` files:
- the files exist, parse as UTF-8, and pass `compile()` syntax checks;
- exec the module with a fake `ExtensionAPI` (recording the `api.dap.register_debugger` call
  arguments)
  and call `setup(fake_api)`: assert the registered name is `node`, filetypes include
  `js`, launch includes `type=pwa-node`/`request=launch`/`outputCapture`,
  root_markers include `package.json`;
- `discover_command()` returns correctly at all three tiers under monkeypatched
  `YATE_JS_DAP`/`shutil.which` (override value/opt-out/not found);
- source discipline: the example does not import yate (only TYPE_CHECKING), guaranteeing a
  consistent runtime after copying to
  `~/.yate/extensions/`.

**tests/test_extensions.py additions** (note: the repo **has no**
test_extensions_bridge.py; the bridge tests are concentrated in test_extensions.py):
`api.dap.register_debugger` parameter defaults and forwarding, an empty command still registers,
`api.dap.statuses()`/`has_state()`.

**tests/test_config.py additions** (existing file; the style follows its language_servers
series [L173-421](tests/test_config.py#L173-L421),
section header comment at L173, cases at L176-421):
debug_options valid dict merge, non-dict error, unknown key error.

**Keymap layer tests (§5.0 prerequisite)**: `parse_key("<shift-f5>")` etc. and
`textual_key_to_raw("shift+f5")` agree in both directions, the `key_name` reverse mapping is
correct, and bare F5 is not shadowed by the shift sequences; filed into the existing keymap test
area
(the named/ctrl/alt/modified-arrows groups at
[test_app_textual.py:56-86](tests/test_app_textual.py#L56-L86), or the same layer of
test_panes.py).

### 8.2 UI / integration

- **tests/test_app_textual.py** (pilot headless, paradigm at
  [L88-140](tests/test_app_textual.py#L88-L140)):
  gutter string assertions (breakpoint row ●, execution row ▶, both together ▶ wins, gutter
  width
  constant +1, welcome page not skewed, the completion popup's left edge moves with the
  gutter);
  F9 toggle → press again to cancel; no debug segment on the status bar without a session; the
  PAUSED segment contains
  `paused at`; F7 opens the ex command line in vsc mode, F5 starts/continues;
- Command dispatch: `:debug/:next/:cont/:debug-stop` act correctly against a fake manager;
  unsaved files produce a prompt;
- debug panel: output appending (stdout/stderr distinguished), stopped switches to info,
  variable `+` expansion triggers expand_variable, evaluate input echoes results; mutual
  exclusion with the
  terminal panel;
- the App close path calls dap.shutdown_all (the same test paradigm as lsp);
- **tests/test_diagnostics.py must change**: the section-order constant hard-codes 12 sections
  ([_ALL_SECTIONS L19-22](tests/test_diagnostics.py#L19-L22))
  and `test_report_contains_all_twelve_sections`
  ([L54-57](tests/test_diagnostics.py#L54-L57));
  after inserting dap, change to 13 sections and add dap section cases in the style of the lsp
  section test
  [L107-122](tests/test_diagnostics.py#L107-L122);
- **tests/test_user_setup.py additions**: the `--setup-defaults` output includes
  `extensions/example_js_dap.py.example` (wildcard copy at
  [user_setup.py:102-106](yate/services/user_setup.py#L102-L106));
- **tests/test_cli.py**: the `--diag` report contains `[dap]` (the existing diag walkthrough at
  [L183-206](tests/test_cli.py#L183-L206)).

### 8.3 Manual verification against the real thing (a venv with debugpy installed)

```powershell
pip install debugpy
# Prepare t.py:
#   import sys
#   for i in range(3):
#       print("hello", i, file=sys.stderr if i == 1 else sys.stdout)
yate t.py
# F9 sets a breakpoint on the print line → F5: pauses there, the panel info shows i's value,
# F10 steps and watch the variable change, F11/F10/Shift+F11, :eval i+10, F5 continues,
# Shift+F5 terminates; the output panel shows hello 0/1/2 (1 styled as stderr)
# Natural completion: terminated + exit code 0; a deliberate raise: stopped(reason=exception)
yate --diag    # check the dap section
```

Node/js-debug walkthrough (verifying the extension example works end to end):

```powershell
npm install -g js-debug-adapter
# Install the example extension: yate --setup-defaults (copied as *.example), then rename
Copy-Item yate\extensions\example_js_dap.py.example `
          $HOME\.yate\extensions\example_js_dap.py
# Prepare app.js:
#   for (let i = 0; i < 3; i++) console.log("hello", i);
yate app.js
# F9 sets a breakpoint → F5: pauses, the info panel shows i (including prototype/closure
# variables), F10/F11 stepping,
# the output panel shows hello 0/1/2, Shift+F5 terminates; the dap section in --diag shows node.
# Without js-debug-adapter installed, F5 gives an npm install hint instead of a traceback.
```

```powershell
python -m pytest tests/test_dap_protocol.py tests/test_dap_client.py `
  tests/test_dap_manager.py tests/test_python_dap_ext.py `
  tests/test_dap_examples.py -v
python -m pytest tests/ -v
```

---

## 9. Documentation and resources

| File | Content |
|------|------|
| `yate/docs/dap.zh.md` / `dap.en.md` (new) | Debugging guide: one architecture diagram, debugpy installation, the F5/F9/F10/F11 key table, breakpoint/evaluation/panel usage, `YATE_PYTHON_DAP`/`YATE_JS_DAP` and `debug_options`, the current internalConsole/startDebugging limitations, **terminal compatibility notes for modified F keys**, **a "hook up other adapters via an extension" tutorial (a complete walkthrough of the bundled JS example + a difference table for gdb/dlv etc.)**; same level and bilingual style as the existing [lsp.zh.md](yate/docs/lsp.zh.md) |
| `yate/resources/manual.zh.md` / `manual.en.md` | Add a "Debugging" chapter (after §13 Integrated Terminal/§14 Shell Integration): quick start (the t.py walkthrough), command/key tables, one JS example paragraph (installed by renaming), limitations; **also rewrite the existing F5=command line entries** (en edition L181/L329/L347/L530/L554/L1346 plus the 5.1 key table (heading at L263); zh edition L172/L314/L331/L499/L518/L1213 — the two editions differ in line numbers, edit each one) |
| `yate/yaterc.example` | After the `language_servers` section ([L94-128](yate/yaterc.example#L94-L128)) add a debug_options comment section (listing only the cross-adapter generic keys); the built-in extension list (L52-56) gains a `python_dap` line |
| `yate/extensions/example_ext.py.example` | The API surface list ([L30-31](yate/extensions/example_ext.py.example#L30-L31)) gains a small `api.dap.register_debugger` example (commented out, pointing to the full JS example) |
| `yate/extensions/example_js_dap.py.example` (new) | A complete JS/Node (js-debug-adapter) extension example: discover + registration + the pwa-node launch template + limitation comments |
| `README.md` / `README.zh.md` | The feature list ([README.md:24-40](README.md#L24-L40)) gains a debugging feature line (DAP: built-in debugpy + JS extension example); the F5=command line key table row is rewritten to F7 plus the debug keys ([README.md:89](README.md#L89), [README.zh.md:109](README.zh.md#L109) and [L412](README.zh.md#L412), zh has two tables); the structure tree (the app_features/extensions/docs notes at L212-228) adds editor_dap/editor_term |
| `yate/editor_dap/__init__.py` | Package docstring explaining the module division and the UI-free boundary (mirroring [editor_lsp/__init__.py](yate/editor_lsp/__init__.py)) |
| `.trae/documents/dap-support-plan.md` | This document |

---

## 10. File change list (Phase 1)

| File | Operation | Notes |
|------|------|------|
| `yate/editor_dap/__init__.py` | new | Public exports + package docstring |
| `yate/editor_dap/protocol.py` | new | DAP message layer; reuses LSP framing |
| `yate/editor_dap/types.py` | new | Config/breakpoint/frame/variable/snapshot dataclasses, the SessionState enum |
| `yate/editor_dap/client.py` | new | The full DapClient lifecycle |
| `yate/editor_dap/manager.py` | new | Registry/session/breakpoints/snapshot/output |
| `yate/extensions/python_dap.py` | new | Built-in debugpy support (disableable) |
| `yate/extensions/example_js_dap.py.example` | new | JS/Node extension example, activated by renaming to `.py`; copied by the `--setup-defaults` wildcard (zero changes) |
| `yate/services/extensions.py` | modified | DapExtensionBridge + the `api.dap` property |
| `yate/config.py` | modified | The `debug_options` option and whitelist (`_KNOWN_OPTIONS` [L48-51](yate/config.py#L48-L51)) |
| `yate/keymaps/base.py` | **modified (prerequisite)** | Modified F key parse/key_name/KEY_ALIASES (§5.0) |
| `yate/keyproto/legacy.py` (2026-09-28 verification: the former `yate/editor_view/keys.py` was merged into this L0 leaf package) | **modified (prerequisite)** | textual_key_to_raw recognizes shift/ctrl+shift + F keys |
| `yate/keymaps/vsc.py`, `yate/keymaps/vim.py` | modified | F7=command_prompt migration; F5/F6/F9/F10/F11/F12/Shift+F5/Shift+F11 debug actions; vim restricted to NORMAL/VISUAL; the DBG category |
| `yate/actions.py` | modified | `populate` gains the debug actions (near the L154 view section) |
| `yate/app_features/commands.py` | modified | `register_commands` registers the `:debug` family |
| `yate/app_features/debug.py` | **new** | Debug feature lifecycle: panel toggle mutual exclusion, launch/stepping worker orchestration (mirroring terminal.py) |
| `yate/app_features/terminal.py` | modified | Closes the debug panel when opening (a one-line hook) |
| `yate/app.py` | modified | self.dap (L199 area), `_on_dap_event` (L1316 area), compose/on_mount panel mounting (L1695/L1710 area), teardown (L1747 area) |
| `yate/editor_view/editor.py` | modified | Gutter +1 (●/▶, L269/L441 area), execution line background; the welcome hints have no F5 text (L535-548 only checked for skew, no F5 migration) |
| `yate/editor_view/debug_panel.py` | new | The out/info dual-mode panel widget + evaluate |
| `yate/editor_view/statusbar.py` | modified | `_debug_segment()` (mirroring L97-122) |
| `yate/diagnostics.py` | modified | The sections registry [L86-99](yate/diagnostics.py#L86-L99) inserts the dap section + `_section_dap` |
| `yate/yaterc.example`, `example_ext.py.example` | modified | Config section/API example |
| `docs/dap.zh/en.md`, `manual.zh/en.md`, `README(.zh).md` | new/modified | Documentation (including the manual F5 entry migration) |
| `tests/test_dap_protocol.py`, `test_dap_client.py`, `test_dap_manager.py`, `test_python_dap_ext.py`, `test_dap_examples.py` | new | Core tests |
| `tests/test_extensions.py`, `test_config.py`, `test_app_textual.py`, `test_diagnostics.py`, `test_user_setup.py`, `test_cli.py` | modified | Bridge/config/UI/section list/template distribution/diag wiring tests (**no** test_extensions_bridge.py; that file does not exist) |
| `pack/yate.spec`, `pack/yate-onefile.spec`, `pyproject.toml` | **unchanged** | The specs' whole-tree Tree collection and hatchling `packages=["yate"]` automatically cover the new files (§ opening note) |
| `.trae/documents/dap-support-plan.md` | modified | This document (2026-09-15 calibration) |

**Explicitly not done (Phase 1)**: no editor_lsp code is touched (only framing imports),
no Theme data structure changes, no socket/attach, no integratedTerminal
(runInTerminal), no conditional/log breakpoints, no breakpoint persistence, no watch/
inline hover/setVariable, no keybinding customization config (the F7 migration is hard-coded;
configurable keybindings come in Phase 2).

---

## 11. Key handshake/event sequence (the frozen baseline for implementation and tests)

```text
yate (client)                          debugpy-adapter
        │  initialize ────────────────────────▶│
        │ ◀──────────────────── response(caps) │
        │ ◀──────────── event "initialized" ──│
        │  setBreakpoints(file A, [lines]) ───▶│ ─ response
        │  setBreakpoints(file B, [lines]) ───▶│ ─ response
        │  setExceptionBreakpoints([]) ───────▶│ ─ response
        │  launch(arguments) ─────────────────▶│  (no waiting for the response)
        │  configurationDone ─────────────────▶│ ─ response
        │ ◀──────────── launch response ──────│ (arrives late; the future settles)
        │ ◀ event "process" / "output" ... ───│
        │ ◀ event "stopped"(reason,threadId) ─│
        │  threads ───────────────────────────▶│ → frame selection
        │  stackTrace(threadId) ──────────────▶│
        │  scopes(frameId) ───────────────────▶│
        │  variables(ref) × N ────────────────▶│ → assemble the snapshot → refresh UI
        │  next/stepIn/stepOut/continue ──────▶│
        │ ◀ event "continued" ────────────────│
        │ ◀ event "terminated" (+ "exited") ──│ → session cleanup, breakpoints kept
```

---

## 12. Later phases

**Phase 2 (usability completion)**: conditional/log breakpoints (capabilities declaration +
gutter
overlay input), declarative `debug_adapters` yaterc registration, breakpoint persistence
(`.yate/debug-state.json`), restart, multi-thread switching, paged variable expansion
(indexed/named variables), setVariable, the watch list, hover evaluation,
the exception breakpoint filter UI (debugpy's raised/uncaught), documentation for more adapters
(difference-point examples for gdb/dlv/lldb-dap; JS is already bundled in Phase 1),
debugpy/js-debug attach configuration examples, and **keybinding customization**
(action keys like F5/F7 rebindable via yaterc).

**Phase 2 also includes**: the DAP `startDebugging` reverse request (the capability js-debug
needs to
auto-attach child processes/workers and debugpy subProcess auto-attach —
Phase 1 uniformly replies unsupported; it can only be unlocked after adding a reverse request
handler and multi-session
support to the client), and an evaluation of promoting the JS example from `.example` to a true
built-in extension.

**Phase 3 (deep integration)**: `console: "integratedTerminal"` (implementing the
RunInTerminal reverse request; the debuggee process runs into the integrated terminal
panel via the
[`editor_term`](yate/editor_term)
PTY backend (pty_proc/shells, the existing foundation of TerminalView) instead of Phase 1's
internalConsole output reflux),
attaching to an already-running process (socket mode; the client transport layer needs an
abstracted stream factory),
remote debugging, jumping to a stack frame to open its source, debug console syntax completion,
repl multi-line/plotting,
test debugging (pytest/npm run test launch templates).

**Refactoring items (independent of features)**: sink the framing into a neutral module (§3.1),
removing
editor_dap's import dependency on editor_lsp; at that point LSP/DAP share
`yate/editor_rpc/framing.py`.

---

## 13. Risks and mitigations

| Risk | Mitigation |
|------|------|
| Version-to-version differences in debugpy launch response/initialized timing | Strictly follow the DAP spec and never await the launch response; defend on each capabilities field individually; manually verify the current debugpy PyPI version |
| Windows paths/backslashes/spaces | pathFormat="path", program as an absolute path, subprocess_exec (no shell in between); the same proven spawn code as LSP |
| The adapter leaks processes (cwd occupation prevents deleting temp dirs) | Replicate LSP's `_connecting` future + stop grace + terminate/kill chain; the manager shutdown tests run on Windows CI |
| 1-based coordinate misalignment | Conversion only at the manager boundary; tests assert both directions on the setBreakpoints lines and StackFrame.row |
| The F5 migration clashes with existing users' muscle memory | Full sync of manual/welcome/help/README; the dual entries of `:debug` and the command palette; Phase 2 provides key rebinding; if the review vetoes, fall back to §5.0 Alternative A (keep F5, make debugging command-driven) |
| Some terminals/multiplexers do not report the Shift+F5/Shift+F11 sequences | Bidirectional unit tests pin down the xterm sequences in the keymap layer; every debug action has a `:command` fallback; the dap doc explicitly lists the limitations and the raw sequences |
| The debug panel and the terminal panel fight over bottom space | Mutually exclusive opening (opening the debug panel closes the terminal, and vice versa), sharing the panel height config terminal_height |
| Huge variables/output flooding the screen | Lazy per-scope variable expansion + an output ring buffer (default 256KB) |
| Breakpoints set on comments/blank lines | The setBreakpoints response body returns the actually bound lines; the manager corrects with the response (Phase 1 trusts the response but only hints at the count in info, without backfilling the gutter; Phase 2 backfills) |

