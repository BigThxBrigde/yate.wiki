# editor_dap: DAP Debugging Support and Built-in Python Debugging Implementation Plan

> **Implementation status**: ❌ Not implemented — 2026-10-05 full audit: `yate/editor_dap*` found to have zero files; `extensions/python_dap.py`, `yate/docs/dap.*.md` do not exist; `config.py` has no `debug_options`.

> ⚠️ This plan is **not yet implemented**; please confirm the existence of any referenced artifacts before using them.

>

> **No DAP artifacts exist in the repository**: no `yate/editor_dap/` package, no

> `extensions/python_dap.py`, no `extensions/example_js_dap.py.example`,

> no `yate/docs/dap.{en,zh}.md`, no debug panel, no breakpoint gutter, no debug actions

> (`yate/actions.py` has no `debug_*` / `toggle_breakpoint`), no `:debug`-series commands,

> no related tests; `yate/config.py` has no `debug_options` / `debug_adapters`;

> `yate/editor_view/editor.py`'s `gutter_width()` is still a two-column "line number + LSP diagnostic marker".

>

> **Preconditions changed** (2026-09-23): this branch's `yate/interfaces.py` / `AppProtocol`

> and `app_features/*` were **entirely deleted** in the "layering refactor". The current

> architecture uses concrete objects

> (`EditorSession` / `KeymapSet` / `ActionRegistry` / `CommandRegistry`)

> and `yate/editor.py` (`Editor`). The reuse baseline in §1 of this document needs to be

> adjusted for the new architecture:

> the module-level function pattern of the former `app_features/*` has been changed to

> `Editor` methods or standalone modules

> (e.g., `yate/completion.py::CompletionController`, `yate/commands.py`).

> The line numbers in this document (based on the 2026-09-15 baseline) have drifted and

> must be re-located during implementation.

> `yate/editor_term/` PTY package already exists; `extensions/python_lsp.py` now directly

> `from yate.services.extensions import ExtensionAPI` (no longer using `TYPE_CHECKING`),

> so the JS extension example in §4.4 should also be changed to direct import

> (with `from __future__ import annotations`), otherwise the `TYPE_CHECKING`

> pattern that this repo has already removed will be reintroduced.

> The §5.0 precondition "keymap layer supports modified F keys" and the F5→F7 migration are still not done.

>

> **2026-09-28 audit (supplement)**:

> - `yate/editor_view/keys.py` **no longer exists** — the key-name↔raw-byte translation

>   has been merged into the L0 leaf package

>   **`yate/keyproto/legacy.py`** (`event_to_raw` :52, `textual_key_to_raw` :87);

>   all references in this document pointing to `editor_view/keys.py` (§5.0, §7 keymap table,

>   §13 file list, etc.) should be changed to point to `keyproto/legacy.py` during implementation.

>   The new `yate/keyproto/` is a **chord model + Windows driver** leaf package

>   (`chords.py` / `aliases.py` / `legacy.py` / `driver_windows.py`),

>   relevant to this keymap extension work.

> - `yate/app_features/terminal.py` (the "feature layer" in the §3 integrated terminal table)

>   **was deleted along with the layering refactor**; terminal-related logic now only exists

>   in `yate/editor_view/terminal.py` (`TerminalPanel` :372) and `yate/editor_term/`.

> - The line numbers in the §3 table (statusbar.py, diagnostics.py, cli.py, etc.) have

>   drifted overall; re-locate during implementation; the `--diag` entry is now

>   `yate/cli.py:317-331` (`diagnostics.print_report(app.editor)`).

> A new `yate/editor_dap` package is added (zero third-party dependencies, pure standard

> library, UI-agnostic), its architecture mirroring `editor_lsp` exactly: a DAP-over-stdio

> client + session/breakpoint manager; the built-in `extensions/python_dap.py` extension

> provides Python debugging via debugpy, mirroring `extensions/python_lsp.py`'s

> registration/discovery pattern; shipped alongside is

> `extensions/example_js_dap.py.example`, demonstrating how to connect

> js-debug-adapter to debug JavaScript/Node using the same `api.dap`

> extension interface (rename to `.py` to activate; also a template for connecting

> other-language adapters); the TUI layer adds a breakpoint gutter

> marker, debug panel, status-bar segment, F5/F9/F10/F11 keybindings, and `:debug`-series commands.

>

> This plan is split into three phases; **this phase implements Phase 1 (MVP)**, with Phase 2/3

> only freezing the direction.

> **2026-09-15 calibration version**: this version is fully audited against the current code

> baseline. Factual status:

>

> - The repository **contains no DAP code yet** (no `editor_dap` package, no

>   `python_dap.py`, no debug panel, no related tests); Phase 1 starts from scratch;

> - Since the old plan, the codebase completed the feature-layer split: ex command

>   registry is in

>   [app_features/commands.py](yate/app_features/commands.py),

>   terminal lifecycle is in

>   [app_features/terminal.py](yate/app_features/terminal.py),

>   and there is a key-decoupled action table

>   ](../../yate/actions.py); the old plan's

>   `editor_view/commands.py` **does not exist**;

> - All line numbers referenced by the old plan have drifted; this version re-anchors

>   all of them to current line numbers;

> - Two new **prerequisite rework items** were discovered (uncovered by the old plan):

>   the keymap layer does not support modified F keys (Shift+F5, etc.), and **F5 is

>   currently the dedicated key in vsc mode for opening the ex command line**;

>   a decision and rework must be done first, see §5.0;

> - No packaging changes needed: the wheel is built by hatchling `packages = ["yate"]`

>   (](../../pyproject.toml#L58-L63),

>   non-`.py` resources inside the package are collected automatically; sdist `include` see L65-66;

>   hatchling has no force-include config — that is a PyInstaller term),

>   both PyInstaller specs collect whole trees via `Tree(pkg_path("extensions"))` and the

>   `docs` directory (](../../pack/yate.spec#L76-L83),

>   ](../../pack/yate-onefile.spec#L84-L91)),

>   so the new `.py.example` and `docs/dap.*.md` are automatically packaged.

> - Secondary review corrections: LSP has **no `spawn()` method** (process launch is in

>   `LspClient._connect()` L247-285, handshake is `start()` L192-245);

>   the welcome page hints **do not contain F5 text** (F5 migration does not include that item);

>   the en/zh manual F5 line numbers differ (zh: 172/314/331/499/518/1213);

>   the already-existing `editor_term` PTY/VT package is recorded (Phase 1 does not touch it;

>   Phase 3's RunInTerminal reuses it); the manager's import of Document is a runtime hard

>   import (not TYPE_CHECKING).

---

## 1. Current State and Reusable Assets (Based on Code Facts, Audited 2026-09-15)

| Asset | Location | DAP reuse approach |
|------|------|--------------|
| Content-Length framing (protocol-agnostic) | ](../../yate/editor_lsp/protocol.py#L28) `MAX_MESSAGE_BYTES`, ](../../yate/editor_lsp/protocol.py#L35-L38) `encode_message`, ](../../yate/editor_lsp/protocol.py#L69-L87) `parse_headers`, ](../../yate/editor_lsp/protocol.py#L90-L98) `decode_body`, ](../../yate/editor_lsp/protocol.py#L101-L120) `read_message` | DAP and LSP stdio framing are identical; **directly import and reuse** (see §3.1 decision) |
| Single-process JSON-RPC client paradigm | ](../../yate/editor_lsp/client.py) `LspClient`: constructed at ](../../yate/editor_lsp/client.py#L157-L188) (`connect=` injection, `init_timeout`), `_connecting` future ](../../yate/editor_lsp/client.py#L186-L188), `start()` handshake ](../../yate/editor_lsp/client.py#L192-L245), `_connect()` process-launch block ](../../yate/editor_lsp/client.py#L247-L285) (**no method named spawn**, subprocess is inside `_connect()`), stop/`_cleanup` ](../../yate/editor_lsp/client.py#L287-L352) (`_cleanup` starts at L314) | `DapClient` rewrites following this structure; constructor signature also takes `(config, root_path, *, on_event, connect, init_timeout)`; message model changed to seq/request_seq |
| Placement of config/state dataclasses | LSP puts `ServerConfig`, `ServerState` at ](../../yate/editor_lsp/client.py#L47-L96) (**no standalone types module**); `ServerState` members are CONFIGURED/STARTING/READY/FAILED/STOPPED | DAP state machine differs (needs RUNNING/PAUSED/TERMINATED), **no shared enum**; DAP builds its own `types.py` (§3.2) |
| Multi-config manager + event callback | ](../../yate/editor_lsp/manager.py#L60) `LspManager`, `__init__(workspace_root=, on_event=, client_factory=)` ](../../yate/editor_lsp/manager.py#L63-L87); register/replace ](../../yate/editor_lsp/manager.py#L91-L115); state aggregation ](../../yate/editor_lsp/manager.py#L134-L149); `error_for` ](../../yate/editor_lsp/manager.py#L156-L160); root resolution `root_for` ](../../yate/editor_lsp/manager.py#L172-L185); `_make_client` factory ](../../yate/editor_lsp/manager.py#L187-L193) | `DapManager`: registry + single session + breakpoint storage + event callback; `on_event` signature matches LSP (single kind string param); UI pulls snapshot from manager |
| Extension registration bridge | ](../../yate/services/extensions.py#L52-L96) `LspExtensionBridge` (`api.lsp.register_server`, `name` positional, rest keyword-only); `ExtensionAPI` ](../../yate/services/extensions.py#L190-L234), `lsp` property ](../../yate/services/extensions.py#L221-L224); loader ](../../yate/services/extensions.py#L312-L384) | Add sibling `DapExtensionBridge` (`api.dap.register_debugger`), same file and style |
| Built-in extension registration and discovery | ](../../yate/extensions/python_lsp.py): env override/opt-out ](../../yate/extensions/python_lsp.py#L66-L85), interpreter-adjacent launcher detection ](../../yate/extensions/python_lsp.py#L39-L52), parameterless `setup(api)` ](../../yate/extensions/python_lsp.py#L88-L106) | `python_dap.py`: `YATE_PYTHON_DAP` → `debugpy-adapter` → interpreter-adjacent launcher → `sys.executable -m debugpy.adapter` |
| Declarative config | ](../../yate/config.py#L48-L51) `_KNOWN_OPTIONS`, `LanguageServerSpec` ](../../yate/config.py#L56-L73), `language_servers` validation `_extract_language_servers` ](../../yate/config.py#L374-L469) | Phase 2 adds `debug_adapters` declarative registration; Phase 1 only adds a plain dict option `debug_options` |
| Gutter rendering | ](../../yate/editor_view/editor.py#L269-L271) `gutter_width()` (currently `max(3, digits) + 3`); line-number column + diagnostic marker assembled at ](../../yate/editor_view/editor.py#L441-L463) (✖/▲); current-line background `t.surface` ](../../yate/editor_view/editor.py#L438-L439) | Formula +1 (breakpoint/execution-line column ●/▶); diagnostic column logic unchanged |
| Downstream consumption of gutter width | [app_features/completion.py:135](yate/app_features/completion.py#L135) and [L184](yate/app_features/completion.py#L184) use `editor.gutter_width()` to position the completion popup | Width +1 propagates automatically; no need to change completion |
| Event callback to refresh UI | ](../../yate/app.py#L1316-L1325) `_on_lsp_event` (iterate `panes.all_views()` refresh + status bar refresh); worker paradigm see ](../../yate/app.py#L1310-L1313) (`group="lsp-sync", exclusive=False, exit_on_error=False`) | `_on_dap_event` follows immediately after: refresh gutter, panel, status bar; actions use `run_worker(group="dap", exit_on_error=False)` |
| App holding and shutdown | ](../../yate/app.py#L199-L202) `self.lsp = LspManager(...)`; in teardown ](../../yate/app.py#L1747-L1750) `await self.lsp.shutdown_all()`; startup loading ](../../yate/app.py#L1754-L1761), rc declaration registration ](../../yate/app.py#L1815-L1836) | `self.dap` same structure; on exit, alongside `await self.dap.shutdown_all()`; DAP has no rc declaration registration (Phase 1 extensions only) |
| Action table (keymap-decoupled) | ](../../yate/actions.py#L25-L55) `ActionRegistry`; built-in actions `populate` ](../../yate/actions.py#L58-L168) (e.g., `command_prompt` ](../../yate/actions.py#L156)) | Add `debug_start_or_continue` (single action dispatching by session state, see §5.5), `toggle_breakpoint/step_over/step_into/step_out/pause_debug/debug_stop/debug_panel` actions; keymap only references action names |
| ex command registry | [app_features/commands.py:25-42](yate/app_features/commands.py#L25-L42) `CommandRegistry`; built-in commands `register_commands` [L45-197](yate/app_features/commands.py#L45-L197) (`:term` etc. [L190-196](yate/app_features/commands.py#L190-L196)); App constructed at ](../../yate/app.py#L181-L182) | `:debug` series registered here; **not** `editor_view/commands.py` (does not exist) |
| Feature lifecycle module paradigm | [app_features/terminal.py](yate/app_features/terminal.py): `toggle/open/close/spawn` are all module-level functions taking app, the panel widget and state flags stay in app | Add `app_features/debug.py` with same structure: panel open/close, worker orchestration for launch/step actions, mutually exclusive with the terminal panel |
| Bottom panel paradigm (widget) | ](../../yate/editor_view/terminal.py): `TerminalPanel(Vertical)` (](../../yate/editor_view/terminal.py#L326)) wraps `TerminalView(Widget, can_focus=True)` (](../../yate/editor_view/terminal.py#L56)), `TOGGLE_KEYS` ](../../yate/editor_view/terminal.py#L45-L47); mounted at ](../../yate/app.py#L1695-L1699) `#bottom-dock` (comment at L1693-1694), initial `display=False` ](../../yate/app.py#L1710-L1712) | `DebugPanel(Vertical)` same structure, mounted on the same dock, above the terminal; only one shown at a time; height reuses `terminal_height` |
| Integrated terminal backend (PTY/VT, new package) | ](../../yate/editor_term): `emulator.py` (VT emulation, contains its own `_MOD_ARROWS` ](../../yate/editor_term/emulator.py#L108)), `pty_proc.py` (cross-platform PTY/`PtyProcessError`), `shells.py` (`resolve_shell`); `TerminalView` uses it via import at ](../../yate/editor_view/terminal.py#L23), ~~feature layer resolves shell at [terminal.py:68](yate/app_features/terminal.py#L68)~~ (**2026-09-28 audit: `yate/app_features/` deleted along with layering refactor**, shell resolution now only in `yate/editor_term/shells.py` / `yate/editor_view/terminal.py`) | **Not touched in Phase 1** (internalConsole returns via DAP output event); Phase 3's `console: "integratedTerminal"`/RunInTerminal lets the debuggee run through this PTY backend into the panel (§12) |
| Status bar segments | ](../../yate/editor_view/statusbar.py#L40-L95) `refresh_status`; `_lsp_segment` ](../../yate/editor_view/statusbar.py#L97-L122) (state→text/style, READY shows ✖/▲ counts) | Add `_debug_segment()` analogously, inserted into the right-side assembly chain ](../../yate/editor_view/statusbar.py#L57-L60) |
| Keymap layer (raw bytes) | ](../../yate/keymaps/base.py#L22-L52) `SPECIAL_KEYS`, ](../../yate/keymaps/base.py#L80-L117) `parse_key`, ](../../yate/keymaps/base.py#L120-L150) `key_name`, ](../../yate/keymaps/base.py#L204-L215) `add_binding`; Textual key-name→raw byte **](../../yate/keyproto/legacy.py#L87) `textual_key_to_raw`** (2026-09-28 audit: the former `editor_view/keys.py` was merged into this L0 leaf package, `event_to_raw` at :52) | **Needs extension first**: `<shift-f5>` and other modified F keys currently parse as bare F5 (](../../yate/keymaps/base.py#L96-L98) only handles single-char shift), see §5.0 for details |
| Diagnostic report | ](../../yate/diagnostics.py#L86-L99) section registry; lsp section ](../../yate/diagnostics.py#L391-L414); config section ](../../yate/diagnostics.py#L288-L302); `--diag` entry ](../../yate/cli.py#L256-L268) | Insert a `dap` section after lsp; note that tests have a hardcoded 12-section list (see §8.2) |
| Template distribution | ](../../yate/services/user_setup.py#L102-L106) glob-copies `*.py.example` for the built-in extensions directory | `example_js_dap.py.example` is distributed automatically with zero changes via `--setup-defaults` |

---

## 2. Differences Between DAP and LSP Protocols (Design Basis)

DAP (Debug Adapter Protocol) and LSP are **not the same message model**, so their

client cannot be shared — only the framing can be shared:

| Dimension | LSP (JSON-RPC 2.0) | DAP |
|------|--------------------|-----|
| Framing | `Content-Length: N\r\n\r\n` + JSON | **Identical** |
| Request | `{jsonrpc, id, method, params}` | `{seq, type:"request", command, arguments}` |
| Response | `{jsonrpc, id, result/error}` | `{seq, type:"response", request_seq, command, success, body, message}` |
| Server push | `method` notification | `{seq, type:"event", event, body}` |
| Reverse request | server request (rare) | `runInTerminal` and other reverse requests (Phase 1 declares unsupported) |
| Handshake | `initialize` → `initialized` notification | `initialize` → response includes capabilities → after receiving server **`initialized` event**: `setBreakpoints`/`setExceptionBreakpoints` → `launch` → `configurationDone` |
| Coordinates | 0-based row/col | **1-based row, 1-based col** (converted at manager layer; UI always receives 0-based) |
| Process model | one server × project root one process | one **debug session** one adapter; MVP is a single global session |

How debugpy connects (same stdio path as pylsp):

- After `pip install debugpy`, the `debugpy-adapter` executable is provided (equivalent to

  `python -m debugpy.adapter`): it speaks DAP over stdio, and the adapter itself spawns

  the debuggee; the debuggee's stdout/stderr are returned via the DAP `output` event

  (`console: "internalConsole"` + `redirectOutput: true`).

- No socket/attach port negotiation is needed; `runInTerminal` is not introduced; it is

  almost identical to LSP's subprocess factory (`stderr=DEVNULL`, cwd=workspace root).

---

## 3. `editor_dap` Package Design (UI-agnostic, Pure Standard Library)

```text

yate/editor_dap/

  __init__.py     # public exports (mirror editor_lsp/__init__.py's package docstring and __all__)

  protocol.py     # DAP message construction/parsing; reuse editor_lsp's framing primitives

  client.py       # DapClient: one adapter process + handshake + seq/future + event

  manager.py      # DapManager: registry, session, breakpoint storage, high-level debug actions

  types.py        # DebuggerConfig / Breakpoint / StackFrame / Scope / Variable /

                  # StoppedSnapshot / SessionState (LSP has no standalone types module; DAP builds its own)

```

### 3.1 protocol.py

Framing primitives are directly reused from LSP and re-exported (zero-copy, zero-regression, no changes to LSP):

```python

from yate.editor_lsp.protocol import (  # Content-Length framing shared with LSP

    MAX_MESSAGE_BYTES, decode_body, encode_message,

    parse_headers, read_message,

)

```

> Alternative (not recommended for this phase): sink framing into a neutral module `yate/editor_rpc/framing.py`

> and have both sides import it. The benefit is cleaner naming; the cost is changing the already-stable LSP module and its tests;

> listed as a §12 refactor item.

DAP message layer:

```python

JSON_MESSAGES = ("request", "response", "event")



def build_request(seq: int, command: str, arguments: dict | None = None) -> dict

def build_response_body(message: dict) -> tuple[int, bool, str, object]

    # extract (request_seq, success, message, body) from response

def is_event(message: dict, name: str | None = None) -> bool

def event_body(message: dict) -> dict

```

`DapError(RuntimeError)` is the error base class for this package (compare with LSP's `LspError`

](../../yate/editor_lsp/client.py#L55));

the `DapResponseError`/`DapConnectionError` in §3.3 both inherit from it (compare with

`LspResponseError` ](../../yate/editor_lsp/client.py#L59)).

### 3.2 types.py

```python

@dataclass(frozen=True)

class DebuggerConfig:            # mirrors the shape of lsp ServerConfig (client.py:73-96)

    name: str                    # "python"

    command: str                 # absolute path to debugpy-adapter; empty string = unavailable

    args: list[str]

    filetypes: list[str]         # ["py"]

    env: dict[str, str] | None

    launch: dict[str, Any]       # static launch parameter template (type/request/console/...)

    root_markers: list[str]

    def handles(self, filetype: str) -> bool: ...



@dataclass(frozen=True)

class Breakpoint:

    path: Path

    row: int                     # always 0-based (manager adds +1 when sending on the wire)

    condition: str | None = None # Phase 2



@dataclass(frozen=True)

class StackFrame:

    id: int

    name: str                   # function name / "<module>"

    path: Path | None

    row: int                    # 0-based (protocol row - 1); -1 when no source available

    column: int                 # 0-based

    source_present: bool



@dataclass(frozen=True)

class Variable:

    name: str

    value: str

    type_name: str

    variables_reference: int    # >0 expandable; children_count for UI marking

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

    scopes: list[Scope]         # active frame's scopes

    variables: dict[int, list[Variable]]  # variables_reference → already-fetched list

```

Session state enum (**not shared with LSP** — LSP's `ServerState`

](../../yate/editor_lsp/client.py#L47-L52)

only has CONFIGURED/STARTING/READY/FAILED/STOPPED, which cannot express running/paused):

```python

class SessionState(str, enum.Enum):

    CONFIGURED = "configured"   # registered, no session

    STARTING = "starting"       # during initialize → configurationDone

    RUNNING = "running"         # debuggee is running

    PAUSED = "paused"           # after a stopped event

    TERMINATED = "terminated"   # debuggee exited (session remains, can relaunch)

    FAILED = "failed"           # launch failed / adapter EOF

```

(The READY window where the adapter is connected but the debuggee is not launched is folded into STARTING, not listed separately.)

The event callback signature from manager → app is exactly the same as LSP: `on_event(kind: str)`,

where kind is `stopped | continued | output | terminated | initialized | failed`.

After receiving the callback, the UI reads `snapshot()`/`output_text()`/`session_state()` from the manager,

avoiding designing another set of event-payload types (if an internal text attachment is needed, it is only a manager-private record).

### 3.3 client.py — DapClient

Structure compared with `LspClient` (same private members: `_next_seq`, `_pending: dict[int, Future]`,

`_read_task`, `_bg_tasks`, `_write_lock`, `connect=` transport injection,

`init_timeout`, `_connecting` future). The constructor signature is deliberately aligned with LSP so that

the `client_factory` shape is consistent (compare

](../../yate/editor_lsp/manager.py#L187-L193)):

```python

class DapResponseError(DapError):  # success=False: command + message + body

class DapConnectionError(DapError):



class DapClient:

    def __init__(self, config: DebuggerConfig, root_path: Path, *,

                 on_event=None, connect=None,

                 init_timeout: float = 20.0) -> None: ...



    async def start(self) -> dict:

        """Launch adapter (_connect) + initialize handshake; returns capabilities."""

        # initialize arguments (frozen, extensions not allowed to override public params):

        # {

        #   "adapterID": "yate", "clientID": "yate",

        #   "clientName": "yate", "locale": "en",

        #   "linesStartAt1": True, "columnsStartAt1": True,

        #   "pathFormat": "path",

        #   "supportsRunInTerminalRequest": False,

        #   "supportsVariableType": True,

        #   "supportsVariablePaging": False,

        #   "supportsConditionalBreakpoints": False,   # Phase 2 change to True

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

    async def terminate(self) -> None: ...           # polite termination of debuggee

    async def disconnect(self, *, terminate_debuggee: bool = True) -> None: ...

    async def stop(self) -> None: ...                # fallback terminate/kill (mirror LSP teardown)

```

dispatch rules (`_dispatch`):

- `type=="response"`: take the future by `request_seq`; `success=false` completes with

  `DapResponseError`;

- `type=="event"`: forward `on_event(event_name, body)`; the client itself only captures

  `initialized` (sets future), `exited`/`terminated` (records exit code for reporting);

- `type=="request"` (reverse request): Phase 1 uniformly returns

  `success=false, message="unsupported by yate"` (capabilities already declared

  as not supporting runInTerminal; a well-behaved adapter will not send it).

Special point of `launch()`: debugpy's response to the `launch` request is returned only after

the debuggee starts, so we cannot await it before `configurationDone` — **the DAP standard sequence

is to send `launch`, then immediately send `configurationDone`, without awaiting the launch response**

(the response arrives naturally later).

In implementation, `launch` uses `start_request` (gets the future but does not await it), then awaits

`configurationDone`. Tests must freeze this ordering.

Process launch/teardown directly replicate the proven pieces from LSP: `_connect()`

](../../yate/editor_lsp/client.py#L247-L285)

contains `create_subprocess_exec` (`stderr=DEVNULL`, cwd=root, L255-263) +

in-flight stop branch (L265-284); `stop()`/`_cleanup`

](../../yate/editor_lsp/client.py#L287-L352)

use the `_connecting` future to wait for the in-flight `_connect()` to finish; Windows cwd

lock/child-process residue are covered by the same path (test frozen at

](../../tests/test_lsp.py#L387)).

### 3.4 manager.py — DapManager

```python

class DapManager:

    def __init__(self, *, workspace_root=None, on_event=None,

                 client_factory=None) -> None:

        # client_factory: Callable[[DebuggerConfig, Path], DapClient] | None

        ...



    # ---- registration (extension/yaterc), mirror LspManager

    def register_debugger(self, config: DebuggerConfig) -> None: ...  # replace by same name, same semantics as L91-115

    def configs(self) -> list[DebuggerConfig]: ...

    def config_for(self, filetype: str) -> DebuggerConfig | None: ...

    def states(self) -> dict[str, SessionState]: ...   # registry view (for diag; not started = CONFIGURED)

    def error_for(self, name: str) -> str: ...



    # ---- breakpoints (UI-agnostic; dict[path, set[row]], 0-based)

    def toggle_breakpoint(self, path: Path, row: int) -> bool: ...  # returns new state

    def breakpoints_for(self, path: Path) -> list[int]: ...

    def has_breakpoint(self, path: Path, row: int) -> bool: ...

    def clear_breakpoints(self, path: Path | None = None) -> None: ...



    # ---- session (MVP single session; internal sessions dict keeps the evolution slot)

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

    def output_text(self) -> str: ...            # panel output buffer (ring cap N KB)

    def active_location(self) -> tuple[Path, int] | None: ...  # execution line (0-based)



    async def shutdown_all(self) -> None: ...

    def set_debug_options(self, options: dict) -> None: ...     # yaterc debug_options

```

Key behaviors:

1. **root/program resolution**: replicate LSP `root_for`'s three-layer logic

   (](../../yate/editor_lsp/manager.py#L172-L185):

   `workspace_root` callback and file under it → workspace root; otherwise walk up via

   root_markers; otherwise the file's parent directory); `program` must be an absolute path;

   only **saved files with no unsaved modifications** are supported, otherwise return False and

   callback `failed`, with the UI prompting to save first.

2. **launch argument synthesis**: `{**config.launch, "program": ..., "args": ...,

   "cwd": str(root), **self._debug_options}`; debug_options only merges

   **cross-adapter common keys** (Phase 1: env/stopOnEntry/args); unknown keys are collected as

   errors and not blindly passed; adapter-specific keys (justMyCode, outputCapture, etc.) are

   provided by the extension's `launch` template (see the layering rationale in §4.3). When a template

   mistakenly writes program/cwd conflicting with injected keys, the injected value wins and is

   recorded in diagnostics.

3. **startup sequence** (serial within the event loop):

   `client.start()` → wait for `initialized` event → for **all existing breakpoint files**

   call `set_breakpoints` one by one → `set_exception_breakpoints([])` →

   `launch(args)` (do not await response) → `configurationDone()`;

   any step fails: state FAILED, callback failed (with reason), teardown.

4. **stopped event handling**: pull threads (get the name of the event's threadId, fall back to

   "Thread N" on failure) → stackTrace (cap 50 frames) → for frame 0 pull scopes →

   for non-expensive scopes pull variables (expensive scopes pulled on demand via

   `expand_variable`) → assemble `StoppedSnapshot` into `self._snapshot` →

   `on_event("stopped")`. Any single pull failure degrades gracefully (e.g., variables failure keeps

   frames); the event handler must never raise.

5. **continued/output/terminated**: continued clears snapshot, callbacks

   "continued"; output appends to the ring buffer (distinguishing stdout/stderr/console by

   `category`, normalizing `\r`/`\n`), callbacks "output"; terminated/exited:

   callbacks "terminated" (with exit code), state TERMINATED, keeps output buffer until the

   next launch, client is cleaned up but breakpoints **are preserved** (same behavior as VS Code).

6. **single-session constraint**: when RUNNING/PAUSED/STARTING, calling launch again returns False and

   callbacks failed ("debug session already active; use :debug-stop").

7. **coordinate conversion**: only at the client↔manager boundary do 1-based↔0-based conversions;

   `StackFrame.row` is -1 when there is no source (`source is None`).

8. **pure async, no Textual import**: manager only imports asyncio/dataclasses/

   pathlib/typing + this package + `editor_core.document.Document` (**runtime direct

   import, not TYPE_CHECKING** —

   ](../../yate/editor_lsp/manager.py#L23)

   already does this; `editor_core` is the UI-agnostic core layer and does not pull in textual; DAP shares this boundary).

---

## 4. Extension Layer: `api.dap` and Built-in `python_dap.py`

### 4.1 DapExtensionBridge (services/extensions.py)

Symmetric with ](../../yate/services/extensions.py#L52-L96)

(`name` positional, rest keyword-only, same doc convention of lazy failure on empty command);

`ExtensionAPI` adds a `dap` property (right next to

](../../yate/services/extensions.py#L221-L224)):

```python

class DapExtensionBridge:

    """``api.dap`` -- register debug adapters from an extension."""

    def register_debugger(self, name: str, *, command: str, args=None,

                          filetypes=None, env=None,

                          launch: dict | None = None,

                          root_markers=None) -> None: ...

    def statuses(self) -> dict[str, str]: ...

    def has_state(self, name: str, state: str) -> bool: ...   # align with LSP bridge L94-96

```

Parameter validation/defaults are done inside the bridge (`root_markers=None` gives DAP a default marker tuple,

same as LSP bridge ](../../yate/services/extensions.py#L86-L87)),

constructing a `DebuggerConfig` and handing it to `self._app.dap.register_debugger(...)`.

### 4.2 extensions/python_dap.py (built-in, can be disabled)

Mirrors ](../../yate/extensions/python_lsp.py)'s

docstring and discovery logic, with a **five-level discovery (including a full-empty fallback)** (one more

level than the old plan: interpreter-adjacent launcher, replicating LSP's `_venv_langserver`

](../../yate/extensions/python_lsp.py#L39-L52),

covering the case where venv's Scripts is not on PATH):

```python

# Disable: disabled_extensions = ["python_dap"]

# Override: set YATE_PYTHON_DAP=C:\venv\Scripts\debugpy-adapter.exe

# opt-out: YATE_PYTHON_DAP=0 registers but does not spawn (lazy failure)



def discover_command() -> tuple[str, list[str]]:

    # 1) YATE_PYTHON_DAP (shlex.split(posix=True); 0/off/false/none/no = opt-out)

    # 2) shutil.which("debugpy-adapter")

    # 3) interpreter-adjacent launcher: debugpy-adapter.exe / .cmd / .bat / no-suffix

    #    in the directory of sys.executable (when venv\Scripts is not on PATH)

    # 4) importlib.util.find_spec("debugpy") exists →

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

At launch, `program/args/cwd/env/pythonPath` are injected by the manager;

`justMyCode=False` is hardcoded as the template default in Phase 1 (more intuitive for debugging

third-party/stdlib), and this key is debugpy-specific, **not** open to yaterc override (rationale and

the follow-up channel are in the note at the end of §4.3).

Extension loading timing: the existing `load_startup_services`

(](../../yate/app.py#L1754-L1761))

only has two steps: `_load_extensions()` + `_register_configured_servers()`;

DAP registration takes effect naturally in the same `setup(api)` pass, so Phase 1 needs no third step.

### 4.3 yaterc: `debug_options`

config.py adds a plain dict option (not going through the complex `LanguageServerSpec` validation):

```python

# Phase 1 whitelist has only three cross-adapter common keys: env / stopOnEntry / args

debug_options = {"stopOnEntry": False}

debug_options = {"env": {"FLASK_DEBUG": "1"}}   # merged into debuggee environment

# console is fixed to internalConsole; the console key opens in Phase 3 with integratedTerminal

```

`_KNOWN_OPTIONS` (](../../yate/config.py#L48-L51))

adds `"debug_options"`; the value must be a dict whose keys are in the **cross-adapter common whitelist**

(Phase 1: `env`/`stopOnEntry`/`args`; `console` deferred to Phase 3), otherwise it is recorded into

`config.errors` (startup message line + yaterc section load errors + visible via `--diag`) in the

existing config error-collection style, and the key is ignored. Adapter-specific keys (debugpy's `justMyCode`/

`subProcess`, js-debug's `outputCapture`/`sourceMaps`/`skipFiles`) are **not** in the yaterc whitelist,

and are only given in the extension's `launch` template — ensuring that switching adapters does not

blindly pass unknown keys from yaterc options to the adapter.

> Implementation note: if the `justMyCode` in the example above needs to allow user override via yaterc,

> use a dedicated environment variable / documented approach read by the debugpy extension itself, **not**

> by relaxing the common whitelist; Phase 1 simply does not offer this override (the template value

> justMyCode=False is finalized), and if the need genuinely arises, design an adapter-specific option

> channel in Phase 2. The declarative `debug_adapters` is listed for Phase 2.

### 4.4 Extension Example: `extensions/example_js_dap.py.example` (new)

Ships a JavaScript/Node debugging extension example, demonstrating that "any stdio DAP adapter can

be connected via `api.dap`". Same level and suffix convention as `example_ext.py.example`

(`.py.example` is not auto-loaded; `--setup-defaults` glob-copies it via

](../../yate/services/user_setup.py#L102-L106)

to `~/.yate/extensions/` along with the others; the user renames it to `.py` to activate).

Adapter: the standalone npm package [microsoft/vscode-js-debug](https://github.com/microsoft/vscode-js-debug),

command name `js-debug-adapter` (stdio DAP), install with

`npm install -g js-debug-adapter`. Full contents of the example file:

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

Key notes (written into the dap docs; keep the example header comment brief):

- The `adapterID` in `initialize` is fixed to `"yate"` by yate; the adapter is chosen by

  `launch["type"]` (`pwa-node`) — this is the key to multiple adapters coexisting;

  §3.3 client does not allow extensions to override initialize public params;

- The only differences from python_dap are three things: the discovery command, filetypes/root_markers,

  and the adapter-specific launch template; the session/breakpoint/step/variable chain is fully reused;

- On Windows, a global npm install often produces `js-debug-adapter.CMD`, handled via `shutil.which`

  and `asyncio.create_subprocess_exec` following the existing LSP spawn

  path (same verified chain as pyright-langserver.cmd);

- Lazy failure when the adapter is not installed: registration proceeds normally, and only F5 reports

  `js-debug-adapter not found — npm install -g js-debug-adapter`.

### 4.5 Other stdio adapters connectable with the same pattern (documentation list example, not built-in)

| Language | adapter command | launch type / notes |
|------|--------------|------------------|
| JS/TS/Node | `js-debug-adapter` | `pwa-node` (ships as example in this plan) |
| C/C++/Rust | `gdb -i dap` / `lldb-dap` / `codelldb` | when args are not an executable path, use `args=["-i","dap"]`; bridge param already supports it |
| Go | `dlv dap` | adapter-specific keys like `mode: debug` go in the launch template |
| Ruby | `rdbg --open --command --` | |
| Bash | `bash-debug` (adapter from `@vscode/bash-debug`) | needs launch keys like pathBash |

The dap docs use the JS example as a full walkthrough, with the rest presented as a table of

"discovery command + launch template differences".

---

## 5. TUI Integration (editor_view / app_features / app)

### 5.0 Prerequisite rework: keymap layer and F5 conflict (omitted from old plan, must do first)

**Fact 1: F5 is already taken.** In the vsc keymap, F5 is the ex command-line entry

(](../../yate/keymaps/vsc.py#L88-L91),

action `command_prompt`, registered at

](../../yate/actions.py#L156)).

In vsc mode `:` is a **normal input character** (colon is written directly into code, deliberately unbound;

see ](../../yate/editor_view/editor.py#L539-L542)

welcome-page comment); the ex command line is triggered by `:` only in vim mode

(](../../yate/keymaps/vim.py#L200),

](../../yate/keymaps/vim.py#L381)).

The manual's F5=command-line explanation has 6 places each in en/zh (**the two versions have different line numbers**):

](../../yate/resources/manual.en.md)

L181/L329/L347/L530/L554/L1346;

](../../yate/resources/manual.zh.md)

L172/L314/L331/L499/L518/L1213.

Other F-key assignments: F1 help, F2 shell, F3 find next, F4 replace, F8 manual;

**F6/F7/F9/F10/F11/F12 are free**.

**Fact 2: modified F keys currently cannot be parsed.** ](../../yate/keymaps/base.py#L80-L117)

degrades `<shift-f5>` to the bare F5 sequence (the shift branch only uppercases a single char,

](../../yate/keymaps/base.py#L96-L98));

](../../yate/keyproto/legacy.py#L87) (2026-09-28 audit: the former

`editor_view/keys.py` was merged into this L0 leaf package)

only covers arrows/home/end/tab in its modifier table, not F keys. Shift+F5/Shift+F11

have no usable keybindings.

**Decision (recommended landing plan, review may overturn)**:

1. **Give F5 to debugging per VS Code convention** (no session = launch, PAUSED = continue,

   RUNNING = noop with a message prompt); the ex command line in vsc mode moves to **F7** (currently

   free; `:set keymap`-style customization is deferred to later keymap configurability, Phase 2).

   `:` remains a normal input character unchanged. Update the vsc.py comment (L88-90) and binding

   (L91), the 6 en/zh manual references (line numbers in Fact 1), the README keymap tables

   (](../../README.md#L89),

   ](../../README.zh.md#L109) and ](../../README.zh.md#L412));

   the F1 help overlay is auto-generated from the keymap table (explained at manual.en.md L260-261),

   so adding a DBG category makes it appear automatically, with no separate change needed. **The welcome

   page hints do not contain F5** (](../../yate/editor_view/editor.py#L535-L548)

   only has Ctrl+P / Alt+Shift+P / Ctrl+F / Ctrl+` / Ctrl+S / F1, plus the vim-only `:` comment L539-542),

   so there is no F5 text to migrate; whether to add a debug-key column to the welcome page is new

   content, decide during implementation.

   - Alternative A (conservative): keep F5 for the ex line, don't bind debugging to F5, instead use

     `:debug`/command palette and F9-F11 for stepping — diverges from VS Code muscle memory;

   - Alternative B: F5 implicitly reuses based on "whether the current filetype has a registered

     debugger" — unpredictable behavior, not recommended.

2. **Extend the keymap layer to support modified F keys**. xterm convention: the `~`-family base codes

   for F5-F12 are F5=15, F6=17, F7=18, F8=19, F9=20, F10=21, F11=23, F12=24;

   with modifiers they send `\x1b](../../yate/keymaps/base.py)`:

     `parse_key` assembles the parameter sequence for `~`-family F keys by modifier; `key_name` and

     `KEY_ALIASES` (](../../yate/keymaps/base.py#L55-L77))

     add the reverse mapping so the help overlay can show `<shift+f5>`;

   - ](../../yate/keyproto/legacy.py) (2026-09-28 audit: the former

     `editor_view/keys.py`):

     `textual_key_to_raw` recognizes Textual's `shift+f5`/`ctrl+shift+f5`

     event names (mods sorted-tuple match, same style as the existing modifier table);

   - this phase only implements the shift combos actually used by debugging (Shift+F5, Shift+F11);

     the rest of the parameter sequences are supported in one go but not bound.

3. **Both keymaps add debug keys**: vsc takes effect globally; vim only takes effect in NORMAL/VISUAL

   mode (INSERT does not intercept, handled by vim keymap's mode check, no conflict with its existing

   empty F-key slots). vim users can always use the `:debug`-series commands.

4. Add a help category constant `DBG = "Debug"` (vsc.py top constants area

   ](../../yate/keymaps/vsc.py#L8-L16)),

   so the help page auto-groups.

### 5.1 Breakpoint and Session State Model (app side)

- The single source of truth for breakpoints is `DapManager` (by path); App does not store separately;

- The execution line `self.dap.active_location()` is read by the gutter;

- `_on_dap_event(kind: str)` (right after

  ](../../yate/app.py#L1316-L1325),

  same event-loop thread-safety conventions):

  - stopped/continued: all editor views refresh (gutter marker/execution line),

    debug panel refresh (stack/variables/output), status bar refresh; on stopped the panel auto-switches to info;

  - output: if the panel is open, append-render; if not, the status bar/message line shows a "●" hint of new output;

  - terminated: message line shows exit code, restores gutter, panel keeps output;

  - failed: message line shows red reason (gives `pip install debugpy` hint when adapter not found);

- All actions are launched with `self.run_worker(coro, group="dap", exclusive=False,

  exit_on_error=False)` (same paradigm as the lsp-sync group at

  ](../../yate/app.py#L1310-L1313)),

  the action functions themselves do not block the event loop.

### 5.2 Gutter marker (editor.py)

](../../yate/editor_view/editor.py#L269-L271)

changes from `max(3, digits) + 3` to `+ 4`; the gutter layout goes from

`empty|line-number|empty|diagnostic` (](../../yate/editor_view/editor.py#L460-L463))

to `empty|line-number|empty|diagnostic|debug-point`, with constant width (independent of whether a

session exists, avoiding left-right text jitter); the completion popup auto-follows because it reuses

gutter_width ([completion.py:135](yate/app_features/completion.py#L135)),

no separate change needed:

| Case | Debug-point column |
|------|----------|
| Execution line (active_location hits doc + row) | `▶`, t.yellow, bold |
| Normal breakpoint line | `●`, t.red |
| Execution line that also hits a breakpoint | `▶` takes priority (yellow) |
| Other | space |

The execution line gets extra whole-row handling: line number bold + row background `t.surface` (MVP

directly reuses the existing current-row surface background at ](../../yate/editor_view/editor.py#L438-L439),

zero Theme changes; no new color field added). Diagnostic column logic unchanged.

Breakpoint red / execution yellow are both existing fields (t.red/t.yellow). The welcome page goes

through the same gutter rendering; during implementation, verify its centering (`_render_welcome` uses

gutter_w as the left boundary) is not misaligned.

### 5.3 Debug panel: widget + feature layering (two new files)

**widget**: `editor_view/debug_panel.py` (mimic

](../../yate/editor_view/terminal.py)'s

Textual widgets: `DebugPanel(Vertical)` corresponds to `TerminalPanel`

](../../yate/editor_view/terminal.py#L326),

wrapping a focusable `DebugView(Widget, can_focus=True)` corresponding to

`TerminalView` ](../../yate/editor_view/terminal.py#L56),

only responsible for rendering and key handling, holding no debug state; **no editor_term dependency**,

the panel has no PTY). Mounted at

](../../yate/app.py#L1695-L1699)

(above `TerminalPanel`), initial `display=False`, in on_mount it takes the reference and sets height

like the terminal (](../../yate/app.py#L1710-L1712)).

**feature lifecycle**: `app_features/debug.py` (mimic

[app_features/terminal.py](yate/app_features/terminal.py):

module-level `toggle_debug_panel/open_debug_panel/close_debug_panel(app)`,

state flag `_debug_visible` stays in app; the worker orchestration for launch/step/stop also

goes here). Mutually exclusive with the terminal panel: when opening the debug panel, call

`close_terminal(app)` ([terminal.py:49-58](yate/app_features/terminal.py#L49-L58)),

and vice versa; height shares the `terminal_height` config

(](../../yate/config.py#L93)),

`:set terminal_height` applies to both simultaneously, no new config item.

Dual mode:

- **out mode**: debuggee output stream (output events rendered from the ring buffer, color-distinguishing

  stderr: MVP uses t.fg_dim + red message header to mark stderr lines, no ANSI parsing).

  One bottom line for evaluate input, prefixed with `>`, Enter sends

  `evaluate(context="repl")`, result/exception appended as a console-type output;

- **info mode**: when stopped, shows

  `Threads → Stack frames (current frame highlighted ▶) → Scopes → Variables (two-level

  tree indent, variables_reference>0 marked `+`, Enter expands and calls manager

  expand_variable)`. When not stopped, shows "program is running / not started".

- mode switch: Tab while panel focused, or command `:debug-panel out|info`; stopped

  event auto-switches to info, continued auto-switches to out.

MVP does not do: watch expression window, thread switching (defaults to the stopped event's

threadId; other threads are read-only shown at the top of info but not switchable), in-place variable

editing (setVariable), inline hover values (hover eval).

### 5.4 Status bar (statusbar.py)

Mimic `_lsp_segment`

(](../../yate/editor_view/statusbar.py#L97-L122))

add `_debug_segment()` and wire it into the right-side assembly chain

(](../../yate/editor_view/statusbar.py#L57-L60)).

Only shown when the session is not CONFIGURED/TERMINATED; when no session, zero placeholder, no effect

on the existing width budget:

```text

▮ debug: python  paused at main.py:42

▮ debug: python  running

▮ debug: python  failed: debugpy-adapter not found (pip install debugpy)

```

### 5.5 Actions, Commands, and Keybindings

Actions are registered in ](../../yate/actions.py)'s

`populate` (keymap only references action names; the action body forwards to `app_features/debug.py`):

`debug_start_or_continue` (F5 single action dispatches by session state: no session → launch,

PAUSED → continue, RUNNING → message prompt), `toggle_breakpoint`, `step_over`,

`step_into`, `step_out`, `pause_debug`, `debug_stop`, `debug_panel`.

Commands are registered in

[register_commands](yate/app_features/commands.py#L45)

(searchable from command palette, bindable, callable by extensions):

| ex command | action | vsc default key (post-migration) | vim |
|---------|------|-----------|-----|
| `:debug [path]` | start debugging (current/specified file; prompt if unsaved) | **F5** (no active session) | F5 in NORMAL |
| `:cont` (`:continue`) | continue | **F5** (when PAUSED) | F5 in NORMAL |
| `:break` | toggle breakpoint on current line | **F9** | F9 in NORMAL |
| `:next` | step over | **F10** | F10 in NORMAL |
| `:step` | step into | **F11** | F11 in NORMAL |
| `:finish` | step out | **Shift+F11** (needs §5.0 keymap layer rework) | same |
| `:pause-debug` | pause | F6 | F6 in NORMAL |
| `:debug-stop` | terminate session (terminate→disconnect) | **Shift+F5** (needs rework) | same |
| `:debug-restart` | restart (Phase 2, command reports "not yet" this phase) | — | — |
| `:eval [expr]` | evaluate in paused state, result to message line/panel | none (panel input) | same |
| `:debug-panel [out\|info]` | open/switch debug panel | F12 | F12 in NORMAL |
| (migration) ex command line | original F5 action `command_prompt` | **F7** (§5.0 decision) | `:` unchanged |

F5 context behavior: no active session = launch, PAUSED = continue, RUNNING = noop with a

message prompt. F9 also allows toggling a breakpoint when there is no session (breakpoints exist before

the session; uniformly sent at launch, see §3.4 startup sequence).

### 5.6 Shutdown paths

- Exiting App: in the teardown sequence

  ](../../yate/app.py#L1741-L1750)

  insert `await self.dap.shutdown_all()` between terminal/lsp,

  giving 3s grace for terminate then disconnect/kill, so exit is not hung; each teardown

  is isolated (reusing the existing try/except pattern);

- Closing the debugged file: does not affect the session (breakpoints stored by path); reopening

  the same-named file naturally restores breakpoint markers;

- adapter crash/EOF: reader ends → state FAILED → failed event

  ("debug adapter exited") + panel keeps existing output.

---

## 6. Error Handling and Discoverability

| Scenario | Behavior |
|------|------|
| debugpy not installed | extension registers normally (lazy failure, same as pylsp); on `:debug` the message line shows: `no Python debug adapter found — pip install debugpy (or set YATE_PYTHON_DAP)`, no traceback |
| initialize timeout / process launch failure | FAILED + message line; teardown leaves no child process (reuses LSP's in-flight spawn handling) |
| debuggee exits immediately | terminated event + exit code; panel keeps output for investigation |
| launch on unsaved/no-path file | reject and prompt to save |
| pressing F5 again while debugging | continue; non-paused state gives a message prompt, no repeated launch |
| evaluate called in running state | returns "paused only" message, no request sent |
| js-debug requests `startDebugging` reverse request (auto-attach child) | Phase 1 returns unsupported, only the root process is debugged; docs/example comments make this explicit; Phase 2 supports it |
| terminal not sending modified F-key sequence (some terminals/multiplexers) | all actions have `:command` and command-palette fallback; dap docs "keymap" section lists this limitation and Shift+F5's raw sequence |
| single-file unit tests all use an in-memory fake adapter | `client_factory`/`connect` dual injection points, zero real process (same technique as LSP tests) |

`yate --diag` adds a **`[dap]`** section after the `[lsp]` section (](../../yate/diagnostics.py#L391-L414)):

the registered debugger names, filetypes, discovered command (or `(none)`), extension opt-out status,

launch template key names, current session state. Style follows the lsp section's two-column indentation.

---

## 7. Implementation Steps (Phase 1)

0. **Prerequisite**: keymap layer supports modified F keys (§5.0 Fact 2), including

   base.py/keys.py/key_name and unit tests; F5→F7 migration (vsc.py binding L91 and

   L88-90 comment, 6 en/zh manual places, README three-line keymap table; welcome page has no

   F5 text, unchanged; help overlay auto-generated, see §5.0 Decision 1).

1. `editor_dap/protocol.py`, `types.py`, `client.py` (first get the full-sequence tests running with an in-memory fake adapter, no UI).

2. `editor_dap/manager.py` (registration, breakpoints, launch sequence, stopped snapshot,

   output buffer, single session, shutdown) + `__init__.py` exports.

3. `services/extensions.py` adds `DapExtensionBridge` and `api.dap`.

4. `extensions/python_dap.py` (five-level discover + launch template).

5. `extensions/example_js_dap.py.example` (complete Node/js-debug example,

   with install/limitations header comment).

6. `config.py`: `debug_options` option and cross-adapter common whitelist;

   yaterc.example supplements the section.

7. `actions.py` debug actions; `app_features/debug.py` lifecycle and worker

   orchestration; `app_features/commands.py` registers `:debug` series; vsc/vim

   keybindings (§5.5).

8. `app.py`: `self.dap` construction (L199 area), `_on_dap_event` (L1316 area),

   compose/on_mount mounts DebugPanel (L1695/L1710 area), panel mutual exclusion,

   teardown shutdown (L1747 area).

9. `editor_view/debug_panel.py`; editor.py gutter +1 column and execution-row background;

   statusbar debug segment.

10. `diagnostics.py` dap section (sync the section-list constant in tests, §8.2).

11. Docs (§9); full test suite + pyright strict + manual real debugpy/js-debug

    verification (§8.3).

---

## 8. Testing Plan

### 8.1 Unit (no real process, mirror LSP test approach)

LSP test's existing approach (copy directly): in-memory fake reader

(`FakeReader`, ](../../tests/test_lsp.py#L40)),

TCP loopback fake server harness

(`FakeProc`/`ServerHarness`, ](../../tests/test_lsp.py#L144-L240),

injected via `connect=`), manager-layer `FakeClient` + `client_factory`

session fixture (](../../tests/test_lsp.py#L471),

](../../tests/test_lsp.py#L573-L600)).

**tests/test_dap_protocol.py**: build_request shape

(seq/type/command/arguments); response parsing (success/error,

request_seq association); event determination; reused framing round-trip

(encode→parse_headers→decode_body); over-long Content-Length rejected.

**tests/test_dap_client.py**: scripted in-memory adapter (queue receives messages,

replies in order with initialize response / initialized event / various responses /

stopped+output events / terminated):

- initialize params include adapterID/linesStartAt1/pathFormat;

- **ordering frozen**: setBreakpoints → launch (no await) →

  configurationDone; assert the received command sequence;

- response matched by request_seq (correct even if returned out of order);

- success=false → DapResponseError; initialize timeout → FAILED + teardown;

- stop() terminates in-flight spawn (replicating LSP's Windows cwd-lock lesson, compare

  ](../../tests/test_lsp.py#L387));

- reverse request receives unsupported response.

**tests/test_dap_manager.py**:

- register/lookup by filetype/same-name replace (compare LSP

  ](../../tests/test_lsp.py#L530));

- breakpoint toggle dedup, grouping by file, 1-based conversion assertion (capture

  setBreakpoints param lines=[n+1...]);

- launch synthesized params (program absolute path, cwd=root, debug_options whitelist

  merge, unknown keys rejected); unsaved file rejected; active session second launch rejected;

- stopped-event-driven threads→stackTrace→scopes→variables fetch chain and

  snapshot assembly (including scopes fetch failure degradation, frame with no source row=-1);

- step/continue/pause/terminate correctly forward threadId;

- output buffer classification and ring cap; terminated clears snapshot but keeps breakpoints;

- shutdown_all idempotent.

**tests/test_python_dap_ext.py**: five-level discover (env override/opt-out,

which hit, interpreter-adjacent launcher hit, find_spec hit →

`sys.executable -m debugpy.adapter`, full-empty); registered launch template and

filetypes; not loaded under disabled_extensions mechanism (uses the existing

](../../tests/test_extensions.py)

loading facilities).

**tests/test_dap_examples.py**: static/loading checks on the shipped

`extensions/*_dap.py.example`:

- file exists, UTF-8 parseable, `compile()` syntax passes;

- exec the module with a fake `ExtensionAPI` (records `api.dap.register_debugger` call params)

  and call `setup(fake_api)`: assert registered name `node`, filetypes include

  `js`, launch includes `type=pwa-node`/`request=launch`/`outputCapture`,

  root_markers include `package.json`;

- `discover_command()` returns the three levels correctly under monkeypatched

  `YATE_JS_DAP`/`shutil.which` (override value/opt-out/not found);

- source discipline: the example does not import yate (only TYPE_CHECKING), ensuring a

  consistent runtime environment after being copied to `~/.yate/extensions/`.

**tests/test_extensions.py additions** (note: the repo has **no**

test_extensions_bridge.py; bridge-related tests are concentrated in test_extensions.py):

`api.dap.register_debugger` parameter defaults and forwarding, empty command still registers,

`api.dap.statuses()`/`has_state()`.

**tests/test_config.py additions** (existing file, style referencing its language_servers

series ](../../tests/test_config.py#L173-L421),

section header is L173 comment, cases L176-421):

debug_options valid dict merge, non-dict error, unknown key error.

**Keymap layer tests (§5.0 prerequisite)**: `parse_key("<shift-f5>")` etc. consistent both ways

with `textual_key_to_raw("shift+f5")`, `key_name` reverse mapping correct,

bare F5 not overridden by shift sequence; placed in the existing keymap test area

(](../../tests/test_app_textual.py#L56-L86)

named/ctrl/alt/modified-arrows group, or same level as test_panes.py).

### 8.2 UI / Integration

- **tests/test_app_textual.py** (pilot headless, paradigm see

  ](../../tests/test_app_textual.py#L88-L140)):

  gutter string assertion (breakpoint line ●, execution line ▶, both overlaid prioritize ▶, gutter width

  constant +1, welcome page not misaligned, completion popup left boundary moves with gutter);

  F9 toggle → press again to cancel; no debug segment in status bar when no session, PAUSED segment

  contains `paused at`; F7 opens ex command line in vsc mode, F5 starts/continues;

- command dispatch: `:debug/:next/:cont/:debug-stop` behave correctly under a fake manager,

  unsaved file gives a prompt;

- debug panel: output append (stdout/stderr distinguished), stopped switches to info,

  variable `+` expand triggers expand_variable, evaluate input result echoed back; mutually

  exclusive with terminal panel;

- App shutdown path calls dap.shutdown_all (same test paradigm as lsp);

- **tests/test_diagnostics.py must change**: the section-order constant hardcodes 12 sections

  (](../../tests/test_diagnostics.py#L19-L22))

  and `test_report_contains_all_twelve_sections`

  (](../../tests/test_diagnostics.py#L54-L57)),

  after inserting dap change to 13 sections, and add a dap-section case following the lsp-section test

  ](../../tests/test_diagnostics.py#L107-L122);

- **tests/test_user_setup.py additions**: `--setup-defaults` output includes

  `extensions/example_js_dap.py.example` (glob copy

  ](../../yate/services/user_setup.py#L102-L106));

- **tests/test_cli.py**: `--diag` report contains `[dap]` (existing diag walkthrough

  ](../../tests/test_cli.py#L183-L206)).

### 8.3 Manual Real Verification (venv with debugpy installed)

```powershell

pip install debugpy

# prepare t.py:

#   import sys

#   for i in range(3):

#       print("hello", i, file=sys.stderr if i == 1 else sys.stdout)

yate t.py

# F9 set breakpoint on the print line → F5: pause on that line, panel info shows i's value,

# F10 step to observe variable changes, F11/F10/Shift+F11, :eval i+10, F5 continue,

# Shift+F5 terminate; output panel shows hello 0/1/2 (1 is stderr style)

# runs to completion naturally: terminated + exit code 0; deliberately raise: stopped(reason=exception)

yate --diag    # verify dap section

```

Node/js-debug walkthrough (verify the extension example works end-to-end):

```powershell

npm install -g js-debug-adapter

# install example extension: yate --setup-defaults (copied as *.example) then rename

Copy-Item yate\extensions\example_js_dap.py.example `

          $HOME\.yate\extensions\example_js_dap.py

# prepare app.js:

#   for (let i = 0; i < 3; i++) console.log("hello", i);

yate app.js

# F9 set breakpoint → F5: pause, info panel shows i (including prototype/closure variables), F10/F11 step,

# output panel shows hello 0/1/2, Shift+F5 terminate; dap section shows node in --diag.

# When js-debug-adapter is not installed, F5 gives an npm install hint rather than a traceback.

```

```powershell

python -m pytest tests/test_dap_protocol.py tests/test_dap_client.py `

  tests/test_dap_manager.py tests/test_python_dap_ext.py `

  tests/test_dap_examples.py -v

python -m pytest tests/ -v

```

---

## 9. Documentation and Resources

| File | Content |
|------|------|
| `yate/docs/dap.zh.md` / `dap.en.md` (new) | Debugging guide: one architecture diagram, debugpy install, F5/F9/F10/F11 keymap table, breakpoint/eval/panel usage, `YATE_PYTHON_DAP`/`YATE_JS_DAP` and `debug_options`, internalConsole/startDebugging current limitations, **modified-F-key terminal compatibility notes**, **"connect other adapters via extension" tutorial (full walkthrough with the shipped JS example + gdb/dlv difference table)**; same level and bilingual style as the existing ](../../yate/docs/lsp.zh.md) |
| `yate/resources/manual.zh.md` / `manual.en.md` | New "Debugging" chapter (placed after §13 Integrated Terminal / §14 Shell Integration): quick start (t.py walkthrough), command/keymap table, one JS-example section (rename to install), limitations; **also rewrite the existing F5=command-line entries** (en version L181/L329/L347/L530/L554/L1346 and 5.1 keymap table (header L263); zh version L172/L314/L331/L499/L518/L1213 — the two versions have different line numbers, change each one) |
| `yate/yaterc.example` | After the `language_servers` section (](../../yate/yaterc.example#L94-L128)) add a debug_options comment section (only listing cross-adapter common keys), and the built-in extension list (L52-56) adds a `python_dap` line |
| `yate/extensions/example_ext.py.example` | API surface list (](../../yate/extensions/example_ext.py.example#L30-L31)) adds a small `api.dap.register_debugger` example (commented, pointing to the full JS example) |
| `yate/extensions/example_js_dap.py.example` (new) | JS/Node (js-debug-adapter) complete extension example: discover + register + pwa-node launch template + limitation comments |
| `README.md` / `README.zh.md` | Feature area (](../../README.md#L24-L40)) adds a debugging feature line (DAP: built-in debugpy + JS extension example); the F5=command-line keymap table row is rewritten to F7 and debug keys added (](../../README.md#L89), ](../../README.zh.md#L109) and ](../../README.zh.md#L412), zh has two tables); the structure tree (L212-228 app_features/extensions/docs descriptions) adds editor_dap/editor_term |
| `yate/editor_dap/__init__.py` | Package docstring explaining module division and UI-agnostic boundary (mimic ](../../yate/editor_lsp/__init__.py)) |
| `.trae/documents/dap-support-plan.md` | This document |

---

## 10. File Change List (Phase 1)

| File | Operation | Description |
|------|------|------|
| `yate/editor_dap/__init__.py` | New | Public exports + package docstring |
| `yate/editor_dap/protocol.py` | New | DAP message layer; reuses LSP framing |
| `yate/editor_dap/types.py` | New | Config/breakpoint/frame/variable/snapshot dataclasses, SessionState enum |
| `yate/editor_dap/client.py` | New | DapClient full lifecycle |
| `yate/editor_dap/manager.py` | New | Registry/session/breakpoint/snapshot/output |
| `yate/extensions/python_dap.py` | New | debugpy built-in support (can be disabled) |
| `yate/extensions/example_js_dap.py.example` | New | JS/Node extension example, rename `.py` to activate; `--setup-defaults` glob-copies (zero change) |
| `yate/services/extensions.py` | Modify | DapExtensionBridge + `api.dap` property |
| `yate/config.py` | Modify | `debug_options` option and whitelist (`_KNOWN_OPTIONS` ](../../yate/config.py#L48-L51)) |
| `yate/keymaps/base.py` | **Modify (prerequisite)** | Modified-F-key parse/key_name/KEY_ALIASES (§5.0) |
| `yate/keyproto/legacy.py` (2026-09-28 audit: former `yate/editor_view/keys.py` merged into this L0 leaf package) | **Modify (prerequisite)** | textual_key_to_raw recognizes shift/ctrl+shift + F keys |
| `yate/keymaps/vsc.py`, `yate/keymaps/vim.py` | Modify | F7=command_prompt migration; F5/F6/F9/F10/F11/F12/Shift+F5/Shift+F11 debug actions; vim limited to NORMAL/VISUAL; DBG category |
| `yate/actions.py` | Modify | `populate` adds debug actions (near L154 view section) |
| `yate/app_features/commands.py` | Modify | `register_commands` registers `:debug` series |
| `yate/app_features/debug.py` | **New** | Debug feature lifecycle: panel open/close mutual exclusion, launch/step worker orchestration (mimic terminal.py) |
| `yate/app_features/terminal.py` | Modify | On open, mutually exclude by closing debug panel (one-line hook) |
| `yate/app.py` | Modify | self.dap (L199 area), `_on_dap_event` (L1316 area), compose/on_mount mounts panel (L1695/L1710 area), teardown (L1747 area) |
| `yate/editor_view/editor.py` | Modify | gutter +1 (●/▶, L269/L441 area), execution-row background; welcome hints have no F5 text (L535-548 only verified not misaligned, no F5 migration) |
| `yate/editor_view/debug_panel.py` | New | out/info dual-mode panel widget + evaluate |
| `yate/editor_view/statusbar.py` | Modify | `_debug_segment()` (mimic L97-122) |
| `yate/diagnostics.py` | Modify | sections registry ](../../yate/diagnostics.py#L86-L99) insert dap section + `_section_dap` |
| `yate/yaterc.example`, `example_ext.py.example` | Modify | config section / API example |
| `docs/dap.zh/en.md`, `manual.zh/en.md`, `README(.zh).md` | New/Modify | docs (including manual F5 entry migration) |
| `tests/test_dap_protocol.py`, `test_dap_client.py`, `test_dap_manager.py`, `test_python_dap_ext.py`, `test_dap_examples.py` | New | core tests |
| `tests/test_extensions.py`, `test_config.py`, `test_app_textual.py`, `test_diagnostics.py`, `test_user_setup.py`, `test_cli.py` | Modify | bridge/config/UI/section-list/template-distribution/diag wiring tests (**no** test_extensions_bridge.py, that file does not exist) |
| `pack/yate.spec`, `pack/yate-onefile.spec`, `pyproject.toml` | **Unchanged** | spec's Tree whole-tree collection and hatchling `packages=["yate"]` automatically cover new files (see first section) |
| `.trae/documents/dap-support-plan.md` | Modify | This document (2026-09-15 calibration) |

**Explicitly not done (Phase 1)**: do not touch any editor_lsp code (only import framing),

do not change Theme data structures, do not do socket/attach, do not do integratedTerminal

(runInTerminal), do not do conditional/log breakpoints, do not do breakpoint persistence, do not do watch/

inline hover/setVariable, do not do keymap custom config (F7 migration is hardcoded, Phase 2

does configurable keymap).

---

## 11. Key Handshake/Event Sequence (Frozen Baseline for Implementation and Testing)

```text

yate (client)                         debugpy-adapter

        │  initialize ────────────────────────▶│

        │ ◀──────────────────── response(caps) │

        │ ◀──────────── event "initialized" ──│

        │  setBreakpoints(file A, [lines]) ───▶│ ─ response

        │  setBreakpoints(file B, [lines]) ───▶│ ─ response

        │  setExceptionBreakpoints([]) ───────▶│ ─ response

        │  launch(arguments) ─────────────────▶│  (do not wait for response)

        │  configurationDone ─────────────────▶│ ─ response

        │ ◀──────────── launch response ──────│ (arrives late, future settles)

        │ ◀ event "process" / "output" ... ───│

        │ ◀ event "stopped"(reason,threadId) ─│

        │  threads ───────────────────────────▶│ → choose frames

        │  stackTrace(threadId) ──────────────▶│

        │  scopes(frameId) ───────────────────▶│

        │  variables(ref) × N ────────────────▶│ → assemble snapshot → refresh UI

        │  next/stepIn/stepOut/continue ──────▶│

        │ ◀ event "continued" ────────────────│

        │ ◀ event "terminated" (+ "exited") ──│ → session cleanup, breakpoints preserved

```

---

## 12. Future Phases

**Phase 2 (usability completion)**: conditional/log breakpoints (capabilities declaration + gutter

overlay input), `debug_adapters` declarative yaterc registration, breakpoint persistence

(`.yate/debug-state.json`), restart, multi-thread switching, variable expand paging

(indexed/named variables), setVariable, watch list, hover eval,

exception breakpoint filter UI (debugpy's raised/uncaught), more adapter docs

(gdb/dlv/lldb-dap difference examples; JS already ships in Phase 1),

debugpy/js-debug attach config examples, **keymap custom config** (F5/F7 etc. action keys

allowed to be rebound in yaterc).

**Phase 2 also includes**: DAP `startDebugging` reverse request (js-debug auto-attach child

process/worker, debugpy subProcess auto-attach — the capability Phase 1 uniformly answers

unsupported; requires adding a reverse-request handler and multi-session support to the client

before it can be enabled), and an evaluation of promoting the JS example from `.example` to a

truly built-in extension.

**Phase 3 (deep integration)**: `console: "integratedTerminal"` (implement the RunInTerminal

reverse request, so the debuggee process runs into the integrated terminal panel via the

](../../yate/editor_term)

PTY backend (pty_proc/shells, the existing lower layer of TerminalView) instead of Phase 1's

internalConsole output回流), attach to a running process (socket mode, the client transport

layer needs to abstract a stream factory), remote debugging, jump to stack frame to open source,

debug console syntax completion, repl multi-line/plotting,
