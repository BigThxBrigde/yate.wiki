# editor_dap: Implementation Plan for DAP Debugging Support and Built-in Python Debugging


> **Implementation status**: ❌ Not implemented — 2026-10-05 full audit: `yate/editor_dap*` has zero files in practice; `extensions/python_dap.py`, `yate/docs/dap.*.md` do not exist; `config.py` has no `debug_options`.

> ⚠️ This plan is **not yet implemented**; please confirm the existence of any artifacts referenced here before relying on them.

>

> No **DAP artifacts** exist anywhere in the repository: no `yate/editor_dap/` package, no
> `extensions/python_dap.py`, no `extensions/example_js_dap.py.example`,
> no `yate/docs/dap.{en,zh}.md`, no debug panel, no breakpoint gutter, no debug actions
> (`yate/actions.py` has no `debug_*` / `toggle_breakpoint`), no `:debug`-series commands,
> no related tests; `yate/config.py` has no `debug_options` / `debug_adapters`;
> `gutter_width()` in `yate/editor_view/editor.py` still returns two columns: "line number + LSP diagnostic markers".

>

> **Prerequisites changed** (2026-09-23): `yate/interfaces.py` / `AppProtocol` in this branch
> and `app_features/*` were **removed entirely** during the "layered refactoring". The current architecture uses concrete objects
> (`EditorSession` / `KeymapSet` / `ActionRegistry` / `CommandRegistry`)
> and `yate/editor.py` (`Editor`). The reuse baseline in §1 of this document must be adjusted to the new architecture:
> the module-level function pattern of the former `app_features/*` has been changed to methods of `Editor` or standalone modules
> (e.g. `yate/completion.py::CompletionController`, `yate/commands.py`).
> The line numbers in this document (based on the 2026-09-15 baseline) have drifted, so they must be re-located during implementation.
> The `yate/editor_term/` PTY package already exists; `extensions/python_lsp.py` now directly
> `from yate.services.extensions import ExtensionAPI` (no longer uses `TYPE_CHECKING`),
> so the JS extension example in §4.4 should be changed in sync to use direct import (paired with `from __future__ import
> annotations`), otherwise it would reintroduce the `TYPE_CHECKING` pattern that this repo has already removed.
> The "keymap layer supports modified F-keys" and the F5→F7 migration that §5.0 depends on are still not done.

>

> **2026-09-28 audit (supplement)**:
> - `yate/editor_view/keys.py` **no longer exists** — key-name↔raw-byte translation has been merged into the L0 leaf package
>   **`yate/keyproto/legacy.py`** (`event_to_raw` :52, `textual_key_to_raw` :87);
>   all references in this document pointing to `editor_view/keys.py` (§5.0, §7 keymap-layer table, §13 file list, etc.)
>   should be changed to point to `keyproto/legacy.py` during implementation. The new `yate/keyproto/` is a **chord model + Windows
>   driver** leaf package (`chords.py` / `aliases.py` / `legacy.py` / `driver_windows.py`),
>   relevant to this keymap extension.
> - `yate/app_features/terminal.py` (the "feature layer" in the §3 integrated-terminal table) **was deleted along with the layered refactoring**,
>   terminal-related logic now exists only in `yate/editor_view/terminal.py` (`TerminalPanel` :372) and
>   `yate/editor_term/`.
> - The line numbers in the §3 table (statusbar.py, diagnostics.py, cli.py, etc.) have drifted overall; re-locate during implementation;
>   the `--diag` entry is now `yate/cli.py:317-331` (`diagnostics.print_report(app.editor)`).

> Add a new `yate/editor_dap` package (zero third-party dependencies, pure standard library, UI-agnostic),
> whose architecture mirrors `editor_lsp` exactly: a DAP-over-stdio client + a session/breakpoint manager;
> the built-in `extensions/python_dap.py` extension provides Python debugging via debugpy,
> mirroring the registration/discovery pattern of `extensions/python_lsp.py`; ship alongside it
> `extensions/example_js_dap.py.example`, demonstrating how to use the same `api.dap`
> extension interface to plug in js-debug-adapter for debugging JavaScript/Node (rename to `.py` to
> activate; also a template for plugging in adapters of other languages); the TUI layer adds a breakpoint gutter
> marker, a debug panel, a status-bar segment, and the F5/F9/F10/F11 keys plus the `:debug`-series commands.

> This plan is split into three phases; **this iteration implements Phase 1 (MVP)**, while Phase 2/3 only freeze the direction.


> **2026-09-15 calibration**: This version is fully reconciled against the current code baseline. Factual status:
>

> - **No DAP code exists yet** in the repo (no `editor_dap` package, no
>   `python_dap.py`, no debug panel, no related tests), so Phase 1 starts from scratch;
> - Since the old plan, the codebase completed the feature-layer split: the ex-command registry is in
>   [app_features/commands.py](yate/app_features/commands.py),
>   terminal lifecycle is in
>   [app_features/terminal.py](yate/app_features/terminal.py),
>   and there is also a keymap-decoupled action table
>   ](../../yate/actions.py); `editor_view/commands.py` from the old plan **does not exist**;
> - The line numbers referenced in the old plan have all drifted; this version re-anchors everything to current line numbers;
> - Two new **prerequisite changes** were discovered (uncovered by the old plan): the keymap layer does not support modified
>   F-keys (Shift+F5, etc.), and **F5 is currently the dedicated key for opening the ex command line in vsc mode**,
>   so a decision and refactor must come first — see §5.0;
> - No packaging changes needed: the wheel is built by hatchling `packages = ["yate"]`
>   (](../../pyproject.toml#L58-L63),
>   non-`.py` resources inside the package are included automatically; sdist `include` at L65-66; hatchling
>   has no force-include option — that is PyInstaller terminology),
>   both PyInstaller specs collect the entire tree via `Tree(pkg_path("extensions"))` and the
>   `docs` directory (](../../pack/yate.spec#L76-L83),
>   ](../../pack/yate-onefile.spec#L84-L91)),
>   so the new `.py.example` and `docs/dap.*.md` are auto-included.
> - Second-review corrections: LSP has **no `spawn()` method** (process launch is in
>   `LspClient._connect()` L247-285, handshake in `start()` L192-245);
>   the welcome-page hints **do not contain F5 text** (F5 migration does not touch that); the manual's
>   en/zh versions have different F5 line numbers (zh: 172/314/331/499/518/1213);
>   record that the existing `editor_term` PTY/VT package is already present (Phase 1 leaves it alone, Phase 3
>   reuses it for RunInTerminal); the manager hard-imports Document at runtime
>   (not TYPE_CHECKING).



---


## 1. Current State and Reusable Assets (based on code facts, reconciled 2026-09-15)


| Asset | Location | DAP reuse approach |
|------|------|--------------|
| Content-Length framing (protocol-agnostic) | ](../../yate/editor_lsp/protocol.py#L28) `MAX_MESSAGE_BYTES`, ](../../yate/editor_lsp/protocol.py#L35-L38) `encode_message`, ](../../yate/editor_lsp/protocol.py#L69-L87) `parse_headers`, ](../../yate/editor_lsp/protocol.py#L90-L98) `decode_body`, ](../../yate/editor_lsp/protocol.py#L101-L120) `read_message` | DAP and LSP use identical stdio framing, **reuse directly via import** (see §3.1 decision) |
| Single-process JSON-RPC client pattern | ](../../yate/editor_lsp/client.py) `LspClient`: constructed at ](../../yate/editor_lsp/client.py#L157-L188) (`connect=` injection, `init_timeout`), `_connecting` future ](../../yate/editor_lsp/client.py#L186-L188), `start()` handshake ](../../yate/editor_lsp/client.py#L192-L245), `_connect()` process-launch block ](../../yate/editor_lsp/client.py#L247-L285) (**no method named spawn**; subprocess is inside `_connect()`), stop/`_cleanup` ](../../yate/editor_lsp/client.py#L287-L352) (`_cleanup` starts at L314) | Rewrite `DapClient` following this structure; the constructor signature is likewise `(config, root_path, *, on_event, connect, init_timeout)`; the message model changes to seq/request_seq |
| Placement of config/state dataclasses | LSP puts `ServerConfig`, `ServerState` in ](../../yate/editor_lsp/client.py#L47-L96) (**no standalone types module**); `ServerState` members are CONFIGURED/STARTING/READY/FAILED/STOPPED | DAP has a different state machine (needs RUNNING/PAUSED/TERMINATED), **do not share the enum**; DAP builds its own `types.py` (§3.2) |
| Multi-config manager + event callback | ](../../yate/editor_lsp/manager.py#L60) `LspManager`, `__init__(workspace_root=, on_event=, client_factory=)` ](../../yate/editor_lsp/manager.py#L63-L87); register/replace ](../../yate/editor_lsp/manager.py#L91-L115); state aggregation ](../../yate/editor_lsp/manager.py#L134-L149); `error_for` ](../../yate/editor_lsp/manager.py#L156-L160); root resolution `root_for` ](../../yate/editor_lsp/manager.py#L172-L185); `_make_client` factory ](../../yate/editor_lsp/manager.py#L187-L193) | `DapManager`: registry + single session + breakpoint storage + event callback; `on_event` signature matches LSP (single `kind` string arg), UI pulls snapshots from the manager |
| Extension registration bridge | ](../../yate/services/extensions.py#L52-L96) `LspExtensionBridge` (`api.lsp.register_server`, `name` positional, rest keyword-only); `ExtensionAPI` ](../../yate/services/extensions.py#L190-L234), `lsp` property ](../../yate/services/extensions.py#L221-L224); loader ](../../yate/services/extensions.py#L312-L384) | Add sibling `DapExtensionBridge` (`api.dap.register_debugger`), same file, same style |
| Built-in extension registration and discovery | ](../../yate/extensions/python_lsp.py): env override/opt-out ](../../yate/extensions/python_lsp.py#L66-L85), interpreter-adjacent launcher detection ](../../yate/extensions/python_lsp.py#L39-L52), parameterless `setup(api)` ](../../yate/extensions/python_lsp.py#L88-L106) | `python_dap.py`: `YATE_PYTHON_DAP` → `debugpy-adapter` → interpreter-adjacent launcher → `sys.executable -m debugpy.adapter` |
| Declarative config | ](../../yate/config.py#L48-L51) `_KNOWN_OPTIONS`, `LanguageServerSpec` ](../../yate/config.py#L56-L73), `language_servers` validation `_extract_language_servers` ](../../yate/config.py#L374-L469) | Phase 2 does declarative `debug_adapters` registration; Phase 1 only adds a plain dict option `debug_options` |
| gutter rendering | ](../../yate/editor_view/editor.py#L269-L271) `gutter_width()` (currently `max(3, digits) + 3`); line-number column + diagnostic markers composed at ](../../yate/editor_view/editor.py#L441-L463) (✖/▲); current-line background `t.surface` ](../../yate/editor_view/editor.py#L438-L439) | Formula +1 (one column for breakpoint/active line ●/▶); diagnostic-column logic unchanged |
| Downstream consumption of gutter width | [app_features/completion.py:135](yate/app_features/completion.py#L135) and [L184](yate/app_features/completion.py#L184) use `editor.gutter_width()` to position the completion popup | Width +1 propagates automatically; no change needed in completion |
| Event-callback UI refresh | ](../../yate/app.py#L1316-L1325) `_on_lsp_event` (iterates `panes.all_views()` refresh + status-bar refresh); worker pattern at ](../../yate/app.py#L1310-L1313) (`group="lsp-sync", exclusive=False, exit_on_error=False`) | `_on_dap_event` follows it: refresh gutter, panel, status bar; actions use `run_worker(group="dap", exit_on_error=False)` |
| App ownership and shutdown | ](../../yate/app.py#L199-L202) `self.lsp = LspManager(...)`; in teardown ](../../yate/app.py#L1747-L1750) `await self.lsp.shutdown_all()`; startup loading ](../../yate/app.py#L1754-L1761), rc-declaration registration ](../../yate/app.py#L1815-L1836) | `self.dap` mirrors this; at exit, in parallel `await self.dap.shutdown_all()`; DAP has no rc-declaration registration (Phase 1 is extensions only) |
| Action table (keymap-decoupled) | ](../../yate/actions.py#L25-L55) `ActionRegistry`; built-in actions `populate` ](../../yate/actions.py#L58-L168) (e.g. `command_prompt` ](../../yate/actions.py#L156)) | Add `debug_start_or_continue` (single action dispatching by session state, see §5.5), `toggle_breakpoint/step_over/step_into/step_out/pause_debug/debug_stop/debug_panel` actions; keymaps only reference action names |
| ex-command registry | [app_features/commands.py:25-42](yate/app_features/commands.py#L25-L42) `CommandRegistry`; built-in commands `register_commands` [L45-197](yate/app_features/commands.py#L45-L197) (`:term` etc. [L190-196](yate/app_features/commands.py#L190-L196)); App constructed at ](../../yate/app.py#L181-L182) | Register the `:debug` series here; **not** `editor_view/commands.py` (does not exist) |
| Feature lifecycle module pattern | [app_features/terminal.py](yate/app_features/terminal.py): `toggle/open/close/spawn` are all app-receiving module-level functions; the panel widget and state flags stay in app | Add `app_features/debug.py` with the same structure: panel open/close, worker orchestration for launch/step actions, mutually exclusive with the terminal panel |
| Bottom-panel pattern (widget) | ](../../yate/editor_view/terminal.py): `TerminalPanel(Vertical)` (](../../yate/editor_view/terminal.py#L326)) wraps `TerminalView(Widget, can_focus=True)` (](../../yate/editor_view/terminal.py#L56)), `TOGGLE_KEYS` ](../../yate/editor_view/terminal.py#L45-L47); mounted on ](../../yate/app.py#L1695-L1699) `#bottom-dock` (comment at L1693-1694), initially `display=False` ](../../yate/app.py#L1710-L1712) | `DebugPanel(Vertical)` mirrors this, mounted on the same dock, above the terminal; only one shows at a time; reuses `terminal_height` for height |
| Integrated-terminal backend (PTY/VT, new package) | ](../../yate/editor_term): `emulator.py` (VT emulation, with its own `_MOD_ARROWS` ](../../yate/editor_term/emulator.py#L108)), `pty_proc.py` (cross-platform PTY/`PtyProcessError`), `shells.py` (`resolve_shell`); `TerminalView` is used via import ](../../yate/editor_view/terminal.py#L23), ~~feature layer parses shell in [terminal.py:68](yate/app_features/terminal.py#L68)~~ (**2026-09-28 audit: `yate/app_features/` was deleted in the layered refactoring**; shell parsing now only in `yate/editor_term/shells.py` / `yate/editor_view/terminal.py`) | **Untouched in Phase 1** (internalConsole returns via the DAP output event); Phase 3's `console: "integratedTerminal"`/RunInTerminal lets the debuggee run into the panel through this PTY backend (§12) |
| Status-bar segments | ](../../yate/editor_view/statusbar.py#L40-L95) `refresh_status`; `_lsp_segment` ](../../yate/editor_view/statusbar.py#L97-L122) (state→text/style, READY appends ✖/▲ counts) | Add `_debug_segment()` analogously, insert into the right-side assembly chain ](../../yate/editor_view/statusbar.py#L57-L60) |
| Keymap layer (raw bytes) | ](../../yate/keymaps/base.py#L22-L52) `SPECIAL_KEYS`, ](../../yate/keymaps/base.py#L80-L117) `parse_key`, ](../../yate/keymaps/base.py#L120-L150) `key_name`, ](../../yate/keymaps/base.py#L204-L215) `add_binding`; Textual key-name→raw-byte **](../../yate/keyproto/legacy.py#L87) `textual_key_to_raw`** (2026-09-28 audit: the original `editor_view/keys.py` was merged into this L0 leaf package, `event_to_raw` at :52) | **Must be extended first**: `<shift-f5>` and other modified F-keys currently parse as a bare F5 (](../../yate/keymaps/base.py#L96-L98) only handles single-char shift), see §5.0 |
| Diagnostic report | ](../../yate/diagnostics.py#L86-L99) section registry; lsp section ](../../yate/diagnostics.py#L391-L414); config section ](../../yate/diagnostics.py#L288-L302); `--diag` entry ](../../yate/cli.py#L256-L268) | Insert a `dap` section after lsp; note the tests hard-code a 12-section list (see §8.2) |
| Template distribution | ](../../yate/services/user_setup.py#L102-L106) wildcard-copies `*.py.example` into the built-in extensions directory | `example_js_dap.py.example` is auto-distributed with `--setup-defaults` with zero changes |



---


## 2. Protocol Differences Between DAP and LSP (design rationale)


DAP (Debug Adapter Protocol) and LSP are **not the same message model**, so they cannot share a client — only the framing:


| Dimension | LSP (JSON-RPC 2.0) | DAP |
|------|--------------------|-----|
| Framing | `Content-Length: N\r\n\r\n` + JSON | **Same** |
| Request | `{jsonrpc, id, method, params}` | `{seq, type:"request", command, arguments}` |
| Response | `{jsonrpc, id, result/error}` | `{seq, type:"response", request_seq, command, success, body, message}` |
| Server push | notification of `method` | `{seq, type:"event", event, body}` |
| Reverse request | server request (rare) | reverse requests such as `runInTerminal` (unsupported in Phase 1 by declaration) |
| Handshake | `initialize` → `initialized` notification | `initialize` → response contains capabilities → after receiving the server **`initialized` event**: `setBreakpoints`/`setExceptionBreakpoints` → `launch` → `configurationDone` |
| Coordinates | 0-based rows/cols | **1-based rows, 1-based cols** (converted at the manager layer; UI always receives 0-based) |
| Process model | one server × one process per project root | one **debug session** per adapter; MVP is a single global session |


How debugpy connects (like pylsp, over stdio):


- After `pip install debugpy`, the `debugpy-adapter` executable is provided (equivalent to `python -m debugpy.adapter`): it speaks DAP over stdio, and the adapter itself spawns the debuggee; the debuggee's stdout/stderr is returned via the DAP `output` event (`console: "internalConsole"` + `redirectOutput: true`).
- No socket/attach port negotiation needed, no `runInTerminal`, almost identical to LSP's subprocess factory (`stderr=DEVNULL`, cwd=workspace root).



---


## 3. `editor_dap` Package Design (UI-agnostic, pure standard library)


```text

yate/editor_dap/

  __init__.py     # 公共导出（仿 editor_lsp/__init__.py 的包 docstring 与 __all__）

  protocol.py     # DAP 消息构造/解析；复用 editor_lsp 的分帧原语

  client.py       # DapClient：一个 adapter 进程 + 握手 + seq/future + event

  manager.py      # DapManager：注册器、会话、断点存储、高层调试动作

  types.py        # DebuggerConfig / Breakpoint / StackFrame / Scope / Variable /

                  # StoppedSnapshot / SessionState（LSP 无独立 types 模块，DAP 独立建）

```


### 3.1 protocol.py


Framing primitives are reused directly from LSP and re-exported (zero-copy, zero-regression, no changes to LSP):


```python

from yate.editor_lsp.protocol import (  # 与 LSP 共享的纯 Content-Length 分帧

    MAX_MESSAGE_BYTES, decode_body, encode_message,

    parse_headers, read_message,

)

```



> Alternative (not recommended for this iteration): sink the framing into a neutral module `yate/editor_rpc/framing.py` and have both sides import it. The benefit is cleaner naming; the cost is changing the already-stable LSP module and its tests; listed as a §12 refactor item.



DAP message layer:


```python

JSON_MESSAGES = ("request", "response", "event")



def build_request(seq: int, command: str, arguments: dict | None = None) -> dict

def build_response_body(message: dict) -> tuple[int, bool, str, object]

    # 从 response 取 (request_seq, success, message, body)

def is_event(message: dict, name: str | None = None) -> bool

def event_body(message: dict) -> dict

```



`DapError(RuntimeError)` is the base error class for this package (contrast with LSP's `LspError` ](../../yate/editor_lsp/client.py#L55)); the `DapResponseError`/`DapConnectionError` of §3.3 both inherit from it (contrast with `LspResponseError` ](../../yate/editor_lsp/client.py#L59)).


### 3.2 types.py


```python

@dataclass(frozen=True)

class DebuggerConfig:            # 镜像 lsp ServerConfig（client.py:73-96）的形状

    name: str                    # "python"

    command: str                 # debugpy-adapter 绝对路径；空串=不可用

    args: list[str]

    filetypes: list[str]         # ["py"]

    env: dict[str, str] | None

    launch: dict[str, Any]       # 静态 launch 参数模板（type/request/console/...）

    root_markers: list[str]

    def handles(self, filetype: str) -> bool: ...





@dataclass(frozen=True)

class Breakpoint:

    path: Path

    row: int                     # 永远 0-based（manager 发协议时 +1）

    condition: str | None = None # Phase 2





@dataclass(frozen=True)

class StackFrame:

    id: int

    name: str                   # 函数名 / "<module>"

    path: Path | None

    row: int                    # 0-based（协议行-1）；无源码时为 -1

    column: int                 # 0-based

    source_present: bool





@dataclass(frozen=True)

class Variable:

    name: str

    value: str

    type_name: str

    variables_reference: int    # >0 可展开；children_count 供 UI 标记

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

    scopes: list[Scope]         # active frame 的 scopes

    variables: dict[int, list[Variable]]  # variables_reference → 已拉取列表

```



Session-state enum (**not shared with LSP** — LSP's `ServerState` ](../../yate/editor_lsp/client.py#L47-L52) only has CONFIGURED/STARTING/READY/FAILED/STOPPED, which cannot express running/paused):


```python

class SessionState(str, enum.Enum):

    CONFIGURED = "configured"   # 已注册、无会话

    STARTING = "starting"       # initialize → configurationDone 期间

    RUNNING = "running"         # debuggee 在跑

    PAUSED = "paused"           # stopped event 后

    TERMINATED = "terminated"   # debuggee 退出（会话残留可重启 launch）

    FAILED = "failed"           # 启动失败 / adapter EOF

```



(The READY window where the adapter is connected but the debuggee has not launched is folded into STARTING, not listed separately.)

The manager → app event-callback signature is identical to LSP: `on_event(kind: str)`, with `kind` taking values `stopped | continued | output | terminated | initialized | failed`. After receiving the callback, the UI reads `snapshot()`/`output_text()`/`session_state()` from the manager, avoiding the need to design another event-payload type (if internal text needs to be attached, it is only a manager-private record).


### 3.3 client.py — DapClient


Structure mirrors `LspClient` (same-named private members: `_next_seq`, `_pending: dict[int, Future]`, `_read_task`, `_bg_tasks`, `_write_lock`, `connect=` transport injection, `init_timeout`, `_connecting` future). The constructor signature is deliberately aligned with LSP so that `client_factory` has a consistent shape (contrast ](../../yate/editor_lsp/manager.py#L187-L193)):


```python

class DapResponseError(DapError):  # success=False：command + message + body

class DapConnectionError(DapError):





class DapClient:

    def __init__(self, config: DebuggerConfig, root_path: Path, *,

                 on_event=None, connect=None,

                 init_timeout: float = 20.0) -> None: ...





    async def start(self) -> dict:

        """拉起 adapter（_connect）+ initialize 握手；返回 capabilities。"""

        # initialize arguments（冻结，不允许扩展覆盖公共参数）:

        # {

        #   "adapterID": "yate", "clientID": "yate",

        #   "clientName": "yate", "locale": "en",

        #   "linesStartAt1": True, "columnsStartAt1": True,

        #   "pathFormat": "path",

        #   "supportsRunInTerminalRequest": False,

        #   "supportsVariableType": True,

        #   "supportsVariablePaging": False,

        #   "supportsConditionalBreakpoints": False,   # Phase 2 改 True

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

    async def terminate(self) -> None: ...           # 礼貌终止 debuggee

    async def disconnect(self, *, terminate_debuggee: bool = True) -> None: ...

    async def stop(self) -> None: ...                # 兜底 terminate/kill（镜像 LSP teardown）

```



dispatch rules (`_dispatch`):


- `type=="response"`: retrieve the future by `request_seq`; `success=false` completes with `DapResponseError`;
- `type=="event"`: forward to `on_event(event_name, body)`; the client itself only captures `initialized` (set future) and `exited`/`terminated` (record exit code for reporting);
- `type=="request"` (reverse request): Phase 1 uniformly replies `success=false, message="unsupported by yate"` (capabilities already declare no runInTerminal support, so a normal adapter will not send it).

`launch()` special point: debugpy's response to the `launch` request returns only after the debuggee starts, so we must not wait for it before configurationDone — **the DAP standard sequence is to send configurationDone right after launch is sent, without waiting for the launch response** (the response arrives naturally later). In implementation, launch uses `start_request` (gets the future but does not await it), then awaits configurationDone. Tests must freeze this ordering.

Process launch/teardown directly replicates LSP's battle-tested code: `create_subprocess_exec` inside `_connect()` ](../../yate/editor_lsp/client.py#L247-L285) (`stderr=DEVNULL`, cwd=root, L255-263) + in-flight stop branch (L265-284); `stop()`/`_cleanup` ](../../yate/editor_lsp/client.py#L287-L352) uses the `_connecting` future to wait for the in-flight `_connect()` to finish, and Windows cwd locking/residual child processes are covered by the same chain (test frozen at ](../../tests/test_lsp.py#L387)).


### 3.4 manager.py — DapManager


```python

class DapManager:

    def __init__(self, *, workspace_root=None, on_event=None,

                 client_factory=None) -> None:

        # client_factory: Callable[[DebuggerConfig, Path], DapClient] | None

        ...



    # ---- 注册（扩展/yaterc），镜像 LspManager

    def register_debugger(self, config: DebuggerConfig) -> None: ...  # 同名替换，同 L91-115 语义

    def configs(self) -> list[DebuggerConfig]: ...

    def config_for(self, filetype: str) -> DebuggerConfig | None: ...

    def states(self) -> dict[str, SessionState]: ...   # 注册表视角（diag 用；未启动=CONFIGURED）

    def error_for(self, name: str) -> str: ...



    # ---- 断点（UI 无关；dict[path, set[row]]，0-based）

    def toggle_breakpoint(self, path: Path, row: int) -> bool: ...  # 返回新状态

    def breakpoints_for(self, path: Path) -> list[int]: ...

    def has_breakpoint(self, path: Path, row: int) -> bool: ...

    def clear_breakpoints(self, path: Path | None = None) -> None: ...



    # ---- 会话（MVP 单会话；内部保留 sessions 字典的演进位置）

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

    def output_text(self) -> str: ...            # 面板输出缓冲（环形上限 N KB）

    def active_location(self) -> tuple[Path, int] | None: ...  # 执行行（0-based）



    async def shutdown_all(self) -> None: ...

    def set_debug_options(self, options: dict) -> None: ...     # yaterc debug_options

```



Key behaviors:


1. **root/program resolution**: replicate LSP's `root_for` three-tier logic (](../../yate/editor_lsp/manager.py#L172-L185): if `workspace_root` callback is set and the file is under it → workspace root; otherwise walk up via root_markers; otherwise the file's parent directory); `program` must be an absolute path; only **saved files with no unsaved changes** are supported, otherwise return False and call back `failed`, with the UI prompting to save first.
2. **launch-argument composition**: `{**config.launch, "program": ..., "args": ..., "cwd": str(root), **self._debug_options}`; debug_options only merges **cross-adapter common keys** (Phase 1: env/stopOnEntry/args); unknown keys are collected as errors rather than blindly passed; adapter-specific keys (justMyCode, outputCapture, etc.) come from the extension's `launch` template (see the layering rationale in §4.3). When the template mistakenly writes program/cwd conflicting with injected keys, the injected value wins and is recorded in diagnostics.
3. **startup sequence** (serial within the event loop): `client.start()` → wait for `initialized` event → for **all existing breakpoint files**, `set_breakpoints` one by one → `set_exception_breakpoints([])` → `launch(args)` (do not await response) → `configurationDone()`; any step failure: state FAILED, call back `failed` (with reason), teardown.
4. **stopped-event handling**: fetch threads (take the event's threadId name; on failure use "Thread N") → stackTrace (max 50 frames) → for frame 0, fetch scopes → for non-expensive scopes, fetch variables (expensive ones are fetched on demand when expanded, via `expand_variable`) → assemble `StoppedSnapshot` into `self._snapshot` → `on_event("stopped")`. Per-item degradation on fetch failure (e.g. if variables fail, keep frames); never let event handling raise.
5. **continued/output/terminated**: continued clears the snapshot and calls back "continued"; output appends to the ring buffer (distinguishing stdout/stderr/console by `category`, normalizing `\r`/`\n`), calls back "output"; terminated/exited: call back "terminated" (with exit code), state TERMINATED, keep the output buffer until the next launch, client goes into cleanup but breakpoints **are kept** (same behavior as VS Code).
6. **single-session constraint**: if launch is called again while RUNNING/PAUSED/STARTING, return False and call back `failed` ("debug session already active; use :debug-stop").
7. **coordinate conversion**: 1-based↔0-based conversion happens only at the client↔manager boundary; `StackFrame.row` is -1 when there is no source (`source is None`).
8. **pure async, no Textual import**: the manager imports only asyncio/dataclasses/pathlib/typing + this package + `editor_core.document.Document` (**imported directly at runtime, not TYPE_CHECKING** — ](../../yate/editor_lsp/manager.py#L23) is exactly this; `editor_core` is the UI-agnostic core layer that does not pull in textual, and DAP shares this boundary).



---


## 4. Extension Layer: `api.dap` and the Built-in `python_dap.py`


### 4.1 DapExtensionBridge (services/extensions.py)


Symmetric with ](../../yate/services/extensions.py#L52-L96) (`name` positional, rest keyword-only, same doc convention for lazy failure on empty command); `ExtensionAPI` gains a `dap` property (adjacent to ](../../yate/services/extensions.py#L221-L224)):


```python

class DapExtensionBridge:

    """``api.dap`` -- register debug adapters from an extension."""

    def register_debugger(self, name: str, *, command: str, args=None,

                          filetypes=None, env=None,

                          launch: dict | None = None,

                          root_markers=None) -> None: ...

    def statuses(self) -> dict[str, str]: ...

    def has_state(self, name: str, state: str) -> bool: ...   # 对齐 LSP 桥 L94-96

```



Parameter validation/defaults are done inside the bridge (`root_markers=None` gives DAP a default marker tuple, isomorphic to the LSP bridge ](../../yate/services/extensions.py#L86-L87)), and it constructs a `DebuggerConfig` to hand to `self._app.dap.register_debugger(...)`.


### 4.2 extensions/python_dap.py (built-in, can be disabled)


Mirrors the docstring and discovery logic of ](../../yate/extensions/python_lsp.py), with **five-tier discovery (including an all-empty fallback)** (one more tier than the old plan — interpreter-adjacent launcher — replicating LSP's `_venv_langserver` ](../../yate/extensions/python_lsp.py#L39-L52), covering the case where the venv's Scripts are not on PATH):


```python

# 禁用：disabled_extensions = ["python_dap"]

# 覆盖：set YATE_PYTHON_DAP=C:\venv\Scripts\debugpy-adapter.exe

# opt-out：YATE_PYTHON_DAP=0 只注册不 spawn（懒失败）



def discover_command() -> tuple[str, list[str]]:

    # 1) YATE_PYTHON_DAP（shlex.split(posix=True)；0/off/false/none/no 为 opt-out）

    # 2) shutil.which("debugpy-adapter")

    # 3) 解释器相邻 launcher：sys.executable 目录下的

    #    debugpy-adapter.exe / .cmd / .bat / 无后缀（venv\Scripts 不在 PATH 时）

    # 4) importlib.util.find_spec("debugpy") 存在 →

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



At launch, `program/args/cwd/env/pythonPath` are injected by the manager; `justMyCode=False` is hardcoded as the template default in Phase 1 (clearer when debugging third-party/stdlib), and this key is debugpy-specific, so it is **not** open to yaterc override (rationale and follow-up channel in the end note of §4.3).

Extension loading timing: the existing `load_startup_services` (](../../yate/app.py#L1754-L1761)) has only two steps `_load_extensions()` + `_register_configured_servers()`; DAP registration takes effect naturally in the same setup(api) pass, so Phase 1 needs no third step.


### 4.3 yaterc: `debug_options`


config.py adds a plain dict option (not the complex validation of LanguageServerSpec):


```python

# Phase 1 白名单仅三个跨 adapter 通用键：env / stopOnEntry / args

debug_options = {"stopOnEntry": False}

debug_options = {"env": {"FLASK_DEBUG": "1"}}   # 合并进 debuggee 环境

# console 固定 internalConsole；console 键 Phase 3 随 integratedTerminal 一起放开

```



`_KNOWN_OPTIONS` (](../../yate/config.py#L48-L51)) gains `"debug_options"`; the value must be a dict, and its keys must be in the **cross-adapter common allowlist** (Phase 1: `env`/`stopOnEntry`/`args`; `console` deferred to Phase 3), otherwise they are collected as a config error in the existing style into `config.errors` (startup message line + yaterc-section load errors + visible via `--diag`) and the key is ignored. Adapter-specific keys (debugpy's `justMyCode`/`subProcess`, js-debug's `outputCapture`/`sourceMaps`/`skipFiles`) **do not enter** the yaterc allowlist; they are given only in the extension's `launch` template — ensuring that switching adapters won't blindly pass unknown keys out via yaterc options.


> Implementation note: if the `justMyCode` from the example above should allow user override via yaterc, use a dedicated environment variable read by the debugpy extension itself / a documented approach, **not** by loosening the common allowlist; Phase 1 simply does not offer this override (template value justMyCode=False finalized), and if the need truly arises, design an adapter-specific option channel in Phase 2. Declarative `debug_adapters` is scheduled for Phase 2.


### 4.4 Extension example: `extensions/example_js_dap.py.example` (new)


Ship a JavaScript/Node debugging extension example that demonstrates "any stdio DAP adapter can be plugged in via `api.dap`". It sits alongside `example_ext.py.example` with the same suffix convention (`.py.example` is not auto-loaded; `--setup-defaults` wildcard-copies `*.py.example` via ](../../yate/services/user_setup.py#L102-L106) into `~/.yate/extensions/`, and the user activates it by renaming to `.py`).

Adapter: a standalone npm package of [microsoft/vscode-js-debug](https://github.com/microsoft/vscode-js-debug), command name `js-debug-adapter` (stdio DAP); install with `npm install -g js-debug-adapter`. Full contents of the example file:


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



Key notes (to be written into the dap docs; keep the example's header comment brief):


- yate always sends `adapterID` `"yate"` in `initialize`; adapter selection is by `launch["type"]` (`pwa-node`) — this is the key to multiple adapters coexisting, and the §3.3 client does not allow extensions to override initialize's common parameters;
- The only three differences from python_dap are: discovery command, filetypes/root_markers, and the adapter-specific launch template; the session/breakpoint/step/variable chain is fully reused;
- Global npm installs on Windows often produce `js-debug-adapter.CMD`; `shutil.which` and `asyncio.create_subprocess_exec` handle it via the existing LSP spawn path (same validated chain as pyright-langserver.cmd);
- Lazy failure when the adapter is not installed: registration proceeds as usual, and F5 only reports `js-debug-adapter not found — npm install -g js-debug-adapter`.


### 4.5 Other stdio adapters pluggable via the same pattern (documentation list example, not bundled)


| Language | adapter command | launch type/notes |
|------|--------------|------------------|
| JS/TS/Node | `js-debug-adapter` | `pwa-node` (example shipped with this plan) |
| C/C++/Rust | `gdb -i dap` / `lldb-dap` / `codelldb` | when args are not an executable path, use `args=["-i","dap"]`; the bridge parameter already supports this |
| Go | `dlv dap` | adapter-specific keys such as `mode: debug` go in the launch template |
| Ruby | `rdbg --open --command --` | |
| Bash | `bash-debug` (the adapter from `@vscode/bash-debug`) | needs launch keys such as pathBash |


The dap docs use the JS example as the full walkthrough, and present the rest as a table of "discovery command + launch-template differences".


---


## 5. TUI Integration (editor_view / app_features / app)


### 5.0 Prerequisite refactor: keymap layer and the F5 conflict (missed by the old plan, must be done first)


**Fact 1: F5 is already taken.** In the vsc keymap, F5 is the ex command-line entry (](../../yate/keymaps/vsc.py#L88-L91), action `command_prompt`, registered at ](../../yate/actions.py#L156)). In vsc mode `:` is a **plain input character** (the colon must be typed directly into code and is deliberately unbound; see the welcome-page comment at ](../../yate/editor_view/editor.py#L539-L542)); the ex command line is triggered only in vim mode by `:` (](../../yate/keymaps/vim.py#L200), ](../../yate/keymaps/vim.py#L381)). The manual's "F5 = command line" description appears 6 times in each of en/zh (**different line numbers across the two versions**): ](../../yate/resources/manual.en.md) L181/L329/L347/L530/L554/L1346; ](../../yate/resources/manual.zh.md) L172/L314/L331/L499/L518/L1213. Other F-key assignments: F1 help, F2 shell, F3 find next, F4 replace, F8 manual; **F6/F7/F9/F10/F11/F12 are free**.

**Fact 2: modified F-keys cannot currently be parsed.** ](../../yate/keymaps/base.py#L80-L117) reduces `<shift-f5>` to a bare F5 sequence (the shift branch only uppercases a single character, ](../../yate/keymaps/base.py#L96-L98)); the modifier table in ](../../yate/keyproto/legacy.py#L87) (2026-09-28 audit: the original `editor_view/keys.py` was merged into this L0 leaf package) only covers arrows/home/end/tab, not F-keys. Shift+F5/Shift+F11 have no usable key binding.

**Decision (recommended landing plan; review may overturn it)**:


1. **Give F5 to debugging following the VS Code convention** (no session = launch, PAUSED = continue, RUNNING = noop with a message prompt); the ex command line in vsc mode moves to **F7** (currently free; `:set keymap`-style customization is deferred to later keymap configurability, Phase 2). `:` remains a plain input character. Update in sync the vsc.py comment (L88-90) and binding (L91), the 6 references in each of the en/zh manuals (line numbers in Fact 1), and the README keymap tables (](../../README.md#L89), ](../../README.zh.md#L109) and ](../../README.zh.md#L412)); the F1 help overlay is auto-generated from the keymap table (explained in manual.en.md L260-261), so the new DBG category appears automatically without a separate change. **The welcome-page hints do not contain F5** (](../../yate/editor_view/editor.py#L535-L548) only has Ctrl+P / Alt+Shift+P / Ctrl+F / Ctrl+` / Ctrl+S / F1, plus the vim-only `:` comment at L539-542), so there is no F5 text to migrate; whether to add debug keys to the welcome page is new content, decided during implementation.
   - Alternative A (conservative): keep F5 for the ex line, do not bind F5 to debug launch; use `:debug`/command palette and F9-F11 for stepping — deviates from VS Code muscle memory;
   - Alternative B: implicitly reuse F5 based on "whether the current filetype has a registered debugger" — unpredictable behavior, not recommended.
2. **Extend the keymap layer to support modified F-keys**. xterm convention: the `~`-family base codes for F5-F12 are F5=15, F6=17, F7=18, F8=19, F9=20, F10=21, F11=23, F12=24; when modified they send `\x1b](../../yate/keymaps/base.py): `parse_key` composes the parameter sequence by modifier for the `~`-family F-keys; `key_name` and `KEY_ALIASES` (](../../yate/keymaps/base.py#L55-L77) gain the reverse mapping so the help overlay can display `<shift+f5>`;
   - ](../../yate/keyproto/legacy.py) (2026-09-28 audit: original `editor_view/keys.py`): `textual_key_to_raw` recognizes Textual's `shift+f5`/`ctrl+shift+f5` event names (mods sorted-tuple matching, style same as the existing modifier table);
   - This iteration implements only the shift combinations actually used by debugging (Shift+F5, Shift+F11); the other parameter sequences are supported in one pass but not bound.
3. **Add debug keys to both keymaps**: vsc takes effect globally; vim takes effect only in NORMAL/VISUAL mode (INSERT is not intercepted, handled by the vim keymap's mode check, which does not conflict with its existing empty F-key bindings). vim users can always use the `:debug`-series commands.
4. Add the help-category constant `DBG = "Debug"` (top constant area of vsc.py ](../../yate/keymaps/vsc.py#L8-L16)), so the help page groups automatically.


### 5.1 Breakpoint and Session-State Model (app side)


- Breakpoints are stored uniquely in `DapManager` (by path); the App does not store them separately;
- The active line `self.dap.active_location()` is read by the gutter;
- `_on_dap_event(kind: str)` (right after ](../../yate/app.py#L1316-L1325), with the same event-loop thread-safety convention):
  - stopped/continued: refresh all editor views (gutter marks/active line), refresh the debug panel (stack/variables/output), refresh the status bar; on stopped the panel auto-switches to info;
  - output: if the panel is open, append-render; if not, the status bar/message line shows a "●" hint that there is new output;
  - terminated: the message line shows the exit code, restores the gutter, and the panel keeps the output;
  - failed: the message line shows the reason in red (when the adapter is missing, give the `pip install debugpy` hint);
- All actions are launched with `self.run_worker(coro, group="dap", exclusive=False, exit_on_error=False)` (same pattern as the lsp-sync group at ](../../yate/app.py#L1310-L1313)), and the action function itself does not block the event loop.


### 5.2 Gutter Marks (editor.py)


](../../yate/editor_view/editor.py#L269-L271) changes from `max(3, digits) + 3` to `+ 4`; the gutter layout expands from `blank|line-number|blank|diagnostic` (](../../yate/editor_view/editor.py#L460-L463)) to `blank|line-number|blank|diagnostic|debug-mark`, with a constant width (independent of whether a session exists, avoiding horizontal text jitter); the completion popup follows automatically because it reuses gutter_width (](../../yate/app_features/completion.py#L135)), so no separate change is needed:


| Situation | Debug-mark column |
|------|----------|
| Active line (active_location matches doc+row) | `▶`, t.yellow, bold |
| Normal breakpoint row | `●`, t.red |
| Active line that also hits a breakpoint | `▶` takes priority (yellow) |
| Other | space |


Extra whole-row treatment for the active line: line number bold + row background `t.surface` (the MVP directly reuses the existing surface background of the current row at ](../../yate/editor_view/editor.py#L438-L439), zero Theme changes; no new color fields added). The diagnostic-column logic is unchanged. Breakpoint-red/active-yellow are both existing fields (t.red/t.yellow). The welcome page goes through the same gutter rendering; during implementation, verify its centering (`_render_welcome` uses gutter_w as the left boundary) does not misalign.


### 5.3 Debug Panel: widget + feature layering (two new files)


**widget**: `editor_view/debug_panel.py` (modeled on the Textual widget of ](../../yate/editor_view/terminal.py): `DebugPanel(Vertical)` corresponds to `TerminalPanel` ](../../yate/editor_view/terminal.py#L326), wrapping a focusable `DebugView(Widget, can_focus=True)` corresponding to `TerminalView` ](../../yate/editor_view/terminal.py#L56); it only handles rendering and key input, and does not hold debug state; **no editor_term dependency**, the panel has no PTY). Mounted on ](../../yate/app.py#L1695-L1699) (above `TerminalPanel`), initially `display=False`, and in on_mount it takes references and sets height the same way as the terminal (](../../yate/app.py#L1710-L1712)).

**feature lifecycle**: `app_features/debug.py` (modeled on [app_features/terminal.py](yate/app_features/terminal.py): module-level `toggle_debug_panel/open_debug_panel/close_debug_panel(app)`, the state flag `_debug_visible` stays in app; the worker orchestration for launch/step/stop also lives here). **Mutually exclusive** with the terminal panel: opening the debug panel calls `close_terminal(app)` (](../../yate/app_features/terminal.py#L49-L58)), and vice versa; height shares the `terminal_height` config (](../../yate/config.py#L93)), so `:set terminal_height` affects both simultaneously, and no new config item is added.

Two modes:


- **out mode**: the debuggee output stream (output events rendered into the ring buffer, with color distinguishing stderr: the MVP marks stderr lines with t.fg_dim + a red message header, and does no ANSI parsing). A single evaluate-input line at the bottom; input starting with `>`, Enter sends `evaluate(context="repl")`, and results/exceptions are appended as console-type output;
- **info mode**: when stopped, shows `Threads → Stack frames (current frame highlighted ▶) → Scopes → Variables (two-level tree indentation, variables_reference>0 marked with `+`, Enter expands by calling manager expand_variable)`. When not stopped, shows "program is running / not started".
- Mode switching: when the panel is focused, Tab or the command `:debug-panel out|info`; the stopped event auto-switches to info, continued auto-switches to out.

Not in MVP: watch-expression window, switching between multiple threads (defaults to the stopped event's threadId; other threads are shown read-only at the top of info but cannot be switched), in-place variable editing (setVariable), hover inline values (hover evaluation).


### 5.4 Status Bar (statusbar.py)


Modeled on `_lsp_segment` (](../../yate/editor_view/statusbar.py#L97-L122)), add `_debug_segment()` and wire it into the right-side assembly chain (](../../yate/editor_view/statusbar.py#L57-L60)). It shows only when the session is not CONFIGURED/TERMINATED; when there is no session it takes zero space and does not affect the existing width budget:


```text

▮ debug: python  paused at main.py:42

▮ debug: python  running

▮ debug: python  failed: debugpy-adapter not found (pip install debugpy)

```



### 5.5 Actions, Commands, and Keybindings


Actions are registered in ](../../yate/actions.py)'s `populate` (keymaps only reference action names; the action body forwards to `app_features/debug.py`): `debug_start_or_continue` (F5 single action dispatches by session state: no session → launch, PAUSED → continue, RUNNING → message prompt), `toggle_breakpoint`, `step_over`, `step_into`, `step_out`, `pause_debug`, `debug_stop`, `debug_panel`.

Commands are registered in [register_commands](yate/app_features/commands.py#L45) (searchable in the command palette, bindable to keys, and callable by extensions):


| ex command | action | vsc default key (after migration) | vim |
|---------|------|-----------|-----|
| `:debug [path]` | start debugging (current file / specified file; prompt to save first if unsaved) | **F5** (no active session) | F5 in NORMAL |
| `:cont` (`:continue`) | continue | **F5** (when PAUSED) | F5 in NORMAL |
| `:break` | toggle breakpoint on the current line | **F9** | F9 in NORMAL |
| `:next` | step over | **F10** | F10 in NORMAL |
| `:step` | step into | **F11** | F11 in NORMAL |
| `:finish` | step out | **Shift+F11** (needs §5.0 keymap-layer refactor) | same |
| `:pause-debug` | pause | F6 | F6 in NORMAL |
| `:debug-stop` | terminate session (terminate→disconnect) | **Shift+F5** (needs refactor) | same |
| `:debug-restart` | restart (Phase 2; this iteration's command reports "not yet") | — | — |
| `:eval [expr]` | evaluate in paused state, results to message line/panel | none (panel input) | same |
| `:debug-panel [out\|info]` | open/switch debug panel | F12 | F12 in NORMAL |
| (migrated) ex command line | original F5 action `command_prompt` | **F7** (§5.0 decision) | `:` unchanged |


F5 contextual behavior: no active session = launch, PAUSED = continue, RUNNING = noop with a message prompt. F9 also allows toggling breakpoints when there is no session (breakpoints exist before the session and are pushed down uniformly at launch, see §3.4 startup sequence).


### 5.6 Shutdown Paths


- Exiting the App: in the teardown sequence ](../../yate/app.py#L1741-L1750), insert `await self.dap.shutdown_all()` between terminal/lsp; terminate gets a 3s grace period before disconnect/kill, so exit does not hang; each teardown is isolated (reusing the existing try/except pattern);
- Closing the debugged file: does not affect the session (breakpoints are stored by path); reopening a file with the same name naturally restores the breakpoint marks;
- adapter crash/EOF: reader ends → state FAILED → `failed` event ("debug adapter exited") + the panel keeps the existing output.


---


## 6. Error Handling and Discoverability


| Scenario | Behavior |
|------|------|
| debugpy not installed | extension registers as usual (lazy failure, same as pylsp); message line on `:debug`: `no Python debug adapter found — pip install debugpy (or set YATE_PYTHON_DAP)`, no traceback raised |
| initialize timeout / process launch failure | FAILED + message line; teardown leaves no residual child process (reuses LSP's in-flight spawn handling) |
| debuggee exits immediately | terminated event + exit code; panel keeps output for debugging |
| launching an unsaved / pathless file | reject and prompt to save |
| pressing F5 again while debugging | continue; non-paused state gives a message prompt, does not re-launch |
| evaluate called while running | returns "paused only" message, sends no request |
| js-debug's `startDebugging` reverse request (auto-attach child process) | Phase 1 replies unsupported, only debugs the root process; docs/example comments make this explicit; Phase 2 supports it |
| terminal does not send modified F-key sequences (some terminals/multiplexers) | all actions have a `:command` and command-palette fallback; the dap docs' "keymap" section lists this limitation and the raw Shift+F5 sequence |
| single-file unit tests all use an in-memory fake adapter | `client_factory`/`connect` dual injection points, zero real processes (same technique as LSP tests) |


`yate --diag` adds a new **`[dap]`** section after the `[lsp]` section (](../../yate/diagnostics.py#L391-L414)): the list of registered debuggers, filetypes, the discovered command (or `(none)`), extension opt-out status, launch-template key names, and the current session state. The style follows the lsp section's two-column indentation.


---


## 7. Implementation Steps (Phase 1)


0. **Prerequisite**: keymap layer supports modified F-keys (§5.0 Fact 2), including base.py/keys.py/key_name and unit tests; F5→F7 migration (vsc.py binding L91 and L88-90 comments, 6 references in each of the en/zh manuals, three README keymap-table lines; the welcome page has no F5 text, so no change; the help overlay is auto-generated, see §5.0 decision 1).
1. `editor_dap/protocol.py`, `types.py`, `client.py` (first get the full-sequence tests with an in-memory fake adapter running without UI).
2. `editor_dap/manager.py` (registration, breakpoints, launch sequence, stopped snapshot, output buffer, single session, shutdown) + `__init__.py` exports.
3. `services/extensions.py` gains `DapExtensionBridge` and `api.dap`.
4. `extensions/python_dap.py` (five-tier discover + launch template).
5. `extensions/example_js_dap.py.example` (complete Node/js-debug example, including install/limitations header comment).
6. `config.py`: `debug_options` option and cross-adapter common allowlist; add a section to yaterc.example.
7. `actions.py` debug actions; `app_features/debug.py` lifecycle and worker orchestration; `app_features/commands.py` registers the `:debug` series; vsc/vim keymaps (§5.5).
8. `app.py`: `self.dap` construction (L199 area), `_on_dap_event` (L1316 area), compose/on_mount mounts DebugPanel (L1695/L1710 area), panel mutual exclusion, teardown shutdown (L1747 area).
9. `editor_view/debug_panel.py`; editor.py gutter +1 column and active-line background; statusbar debug segment.
10. `diagnostics.py` dap section (sync the tests' section-list constant, §8.2).
11. Docs (§9); full test suite + pyright strict + manual real debugpy/js-debug verification (§8.3).


---


## 8. Test Plan


### 8.1 Unit (no real processes, mirroring LSP test technique)


Existing LSP test technique (copied directly): in-memory framing fake reader (`FakeReader`, ](../../tests/test_lsp.py#L40)), TCP loopback fake server harness (`FakeProc`/`ServerHarness`, ](../../tests/test_lsp.py#L144-L240), injected via `connect=`), manager-layer `FakeClient` + `client_factory` session fixture (](../../tests/test_lsp.py#L471), ](../../tests/test_lsp.py#L573-L600)).

**tests/test_dap_protocol.py**: build_request shape (seq/type/command/arguments); response parsing (success/error, request_seq association); event determination; round-trip of the reused framing (encode→parse_headers→decode_body); reject over-long Content-Length.

**tests/test_dap_client.py**: scripted in-memory adapter (queues received messages, replies in order: initialize response / initialized event / each response / stopped+output events / terminated):
- initialize args include adapterID/linesStartAt1/pathFormat;
- **order frozen**: setBreakpoints → launch (no await) → configurationDone; assert the command sequence of received messages;
- response matched by request_seq (correct even when returned out of order);
- success=false → DapResponseError; initialize timeout → FAILED + teardown;
- stop() terminates in-flight spawn (replicating LSP's Windows cwd-lock lesson, contrast ](../../tests/test_lsp.py#L387));
- reverse request receives unsupported response.

**tests/test_dap_manager.py**:
- registration / lookup by filetype / same-name replacement (contrast LSP ](../../tests/test_lsp.py#L530));
- breakpoint toggle dedup, grouping by file, 1-based conversion assertion (capture setBreakpoints args lines=[n+1...]);
- launch composed args (program absolute path, cwd=root, debug_options allowlist merge, unknown-key rejection); unsaved file rejected; second launch on active session rejected;
- stopped-event-driven threads→stackTrace→scopes→variables fetch chain and snapshot assembly (including scopes-fetch-failure degradation, row=-1 when frame has no source);
- step/continue/pause/terminate correctly forward threadId;
- output buffer classification and ring limit; terminated clears snapshot but keeps breakpoints;
- shutdown_all is idempotent.

**tests/test_python_dap_ext.py**: five-tier discover (env override/opt-out, which hit, interpreter-adjacent launcher hit, find_spec hit → `sys.executable -m debugpy.adapter`, all-empty); registered launch template and filetypes; not loaded under disabled_extensions (uses the existing ](../../tests/test_extensions.py) loading facility).

**tests/test_dap_examples.py**: static/loading validation of the bundled `extensions/*_dap.py.example`:
- file exists, UTF-8 parseable, `compile()` passes syntax;
- exec the module with a fake `ExtensionAPI` (recording `api.dap.register_debugger` call args) and call `setup(fake_api)`: assert registered name `node`, filetypes contain `js`, launch contains `type=pwa-node`/`request=launch`/`outputCapture`, root_markers contain `package.json`;
- `discover_command()` returns the correct three tiers under a monkeypatched `YATE_JS_DAP`/`shutil.which` (override value / opt-out / not found);
- source discipline: the example does not import yate (only TYPE_CHECKING), ensuring a consistent runtime environment after being copied to `~/.yate/extensions/`.

**tests/test_extensions.py additions** (note: the repo has **no** test_extensions_bridge.py; bridge-related tests are concentrated in test_extensions.py): `api.dap.register_debugger` parameter defaults and forwarding, empty command still registers, `api.dap.statuses()`/`has_state()`.

**tests/test_config.py additions** (existing file, style references its language_servers series ](../../tests/test_config.py#L173-L421), section header comment at L173, cases L176-421): debug_options valid dict merge, non-dict error, unknown-key error.

**Keymap-layer tests (§5.0 prerequisite)**: `parse_key("<shift-f5>")` etc. are bidirectional-consistent with `textual_key_to_raw("shift+f5")`, `key_name` reverse mapping is correct, and a bare F5 is not masked by the shift sequence; assigned to the existing keymap test area (the named/ctrl/alt/modified-arrows group at ](../../tests/test_app_textual.py#L56-L86), or the same level as test_panes.py).


### 8.2 UI / Integration


- **tests/test_app_textual.py** (pilot headless, pattern at ](../../tests/test_app_textual.py#L88-L140)): gutter string assertion (breakpoint row ●, active row ▶, both overlaid prioritize ▶, gutter width constant +1, welcome page does not misalign, completion popup left boundary moves with gutter); F9 toggle → press again to cancel; no debug segment in status bar when no session, PAUSED segment contains `paused at`; F7 opens the ex command line in vsc mode, F5 launches/continues;
- command dispatch: `:debug/:next/:cont/:debug-stop` behave correctly under a fake manager, unsaved file shows a prompt;
- debug panel: output appended (stdout/stderr distinguished), stopped switches to info, variable `+` expand triggers expand_variable, evaluate input result echoed; mutually exclusive with the terminal panel;
- App shutdown path calls dap.shutdown_all (same test pattern as lsp);
- **tests/test_diagnostics.py must change**: the section-order constant hard-codes 12 sections (](../../tests/test_diagnostics.py#L19-L22)) and `test_report_contains_all_twelve_sections` (](../../tests/test_diagnostics.py#L54-L57)); after inserting dap, change to 13 sections and add a dap-section case modeled on the lsp-section test (](../../tests/test_diagnostics.py#L107-L122));
- **tests/test_user_setup.py addition**: `--setup-defaults` output includes `extensions/example_js_dap.py.example` (wildcard copy ](../../yate/services/user_setup.py#L102-L106));
- **tests/test_cli.py**: `--diag` report contains `[dap]` (existing diag walkthrough ](../../tests/test_cli.py#L183-L206)).


### 8.3 Manual Real Verification (venv with debugpy installed)


```powershell

pip install debugpy

# 准备 t.py：

#   import sys

#   for i in range(3):

#       print("hello", i, file=sys.stderr if i == 1 else sys.stdout)

yate t.py

# F9 在 print 行设断点 → F5：暂停在该行、面板 info 显示 i 的值、

# F10 单步观察变量变化、F11/F10/Shift+F11、:eval i+10、F5 继续、

# Shift+F5 终止；输出面板出现 hello 0/1/2（1 为 stderr 样式）

# 自然跑完：terminated + 退出码 0；故意 raise：stopped(reason=exception)

yate --diag    # 核对 dap 节

```



Node/js-debug walkthrough (verify the extension example end-to-end):


```powershell

npm install -g js-debug-adapter

# 安装示例扩展：yate --setup-defaults（拷为 *.example）后改名

Copy-Item yate\extensions\example_js_dap.py.example `

          $HOME\.yate\extensions\example_js_dap.py

# 准备 app.js：

#   for (let i = 0; i < 3; i++) console.log("hello", i);

yate app.js

# F9 设断点 → F5：暂停、info 面板看 i（含原型/闭包变量）、F10/F11 步进、

# 输出面板出现 hello 0/1/2、Shift+F5 终止；--diag 中 dap 节出现 node。

# 未装 js-debug-adapter 时 F5 给 npm 安装提示而非 traceback。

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
| `yate/docs/dap.zh.md` / `dap.en.md` (new) | Debugging guide: architecture diagram, debugpy install, F5/F9/F10/F11 keymap table, breakpoint/evaluate/panel usage, `YATE_PYTHON_DAP`/`YATE_JS_DAP` and `debug_options`, current limits of internalConsole/startDebugging, **terminal-compatibility notes for modified F-keys**, **tutorial "plugging in other adapters via extensions" (full walkthrough of the bundled JS example + a table of differences for gdb/dlv etc.)**; same level and bilingual style as the existing ](../../yate/docs/lsp.zh.md) |
| `yate/resources/manual.zh.md` / `manual.en.md` | New "Debugging" chapter (placed after §13 Integrated Terminal / §14 Shell Integration): quick start (t.py walkthrough), command/keymap table, a JS-example section (rename to install), limitations; **rewrite the existing "F5 = command line" entries in sync** (en version L181/L329/L347/L530/L554/L1346 and the 5.1 keymap table (heading L263); zh version L172/L314/L331/L499/L518/L1213 — different line numbers across versions, change each one) |
| `yate/yaterc.example` | After the `language_servers` section (](../../yate/yaterc.example#L94-L128)), add a debug_options comment section (listing only cross-adapter common keys); the built-in extension list (L52-56) gains one `python_dap` line |
| `yate/extensions/example_ext.py.example` | The API-surface list (](../../yate/extensions/example_ext.py.example#L30-L31)) gains a small `api.dap.register_debugger` example (in comment form, pointing to the full JS example) |
| `yate/extensions/example_js_dap.py.example` (new) | Complete JS/Node (js-debug-adapter) extension example: discover + register + pwa-node launch template + limitation comments |
| `README.md` / `README.zh.md` | Feature area (](../../README.md#L24-L40)) gains a debugging feature line (DAP: built-in debugpy + JS extension example); the "F5 = command line" keymap-table row is rewritten to F7 and debug keys are added (](../../README.md#L89), ](../../README.zh.md#L109) and ](../../README.zh.md#L412), zh has two tables); the structure tree (app_features/extensions/docs description at L212-228) gains editor_dap/editor_term |
| `yate/editor_dap/__init__.py` | Package docstring explaining the module split and the UI-agnostic boundary (modeled on ](../../yate/editor_lsp/__init__.py)) |
| `.trae/documents/dap-support-plan.md` | This document |


---


## 10. File Change List (Phase 1)


| File | Action | Description |
|------|------|------|
| `yate/editor_dap/__init__.py` | new | public exports + package docstring |
| `yate/editor_dap/protocol.py` | new | DAP message layer; reuses LSP framing |
| `yate/editor_dap/types.py` | new | config/breakpoint/frame/variable/snapshot dataclasses, SessionState enum |
| `yate/editor_dap/client.py` | new | DapClient full lifecycle |
| `yate/editor_dap/manager.py` | new | registry / session / breakpoints / snapshot / output |
| `yate/extensions/python_dap.py` | new | built-in debugpy support (can be disabled) |
| `yate/extensions/example_js_dap.py.example` | new | JS/Node extension example; rename to `.py` to activate; wildcard copy via `--setup-defaults` (zero changes) |
| `yate/services/extensions.py` | modify | DapExtensionBridge + `api.dap` property |
| `yate/config.py` | modify | `debug_options` option and allowlist (`_KNOWN_OPTIONS` ](../../yate/config.py#L48-L51)) |
| `yate/keymaps/base.py` | **modify (prerequisite)** | modified F-key parse/key_name/KEY_ALIASES (§5.0) |
| `yate/keyproto/legacy.py` (2026-09-28 audit: original `yate/editor_view/keys.py` was merged into this L0 leaf package) | **modify (prerequisite)** | textual_key_to_raw recognizes shift/ctrl+shift + F keys |
| `yate/keymaps/vsc.py`, `yate/keymaps/vim.py` | modify | F7=command_prompt migration; F5/F6/F9/F10/F11/F12/Shift+F5/Shift+F11 debug actions; vim limited to NORMAL/VISUAL; DBG category |
| `yate/actions.py` | modify | `populate` gains debug actions (near the L154 view section) |
| `yate/app_features/commands.py` | modify | `register_commands` registers the `:debug` series |
| `yate/app_features/debug.py` | **new** | debug feature lifecycle: panel open/close mutual exclusion, launch/step worker orchestration (modeled on terminal.py) |
| `yate/app_features/terminal.py` | modify | on open, mutually exclude by closing the debug panel (one-line hook) |
| `yate/app.py` | modify | self.dap (L199 area), `_on_dap_event` (L1316 area), compose/on_mount mounts panel (L1695/L1710 area), teardown (L1747 area) |
| `yate/editor_view/editor.py` | modify | gutter +1 (●/▶, L269/L441 area), active-line background; welcome hints have no F5 text (L535-548 only verified for alignment, no F5 migration done) |
| `yate/editor_view/debug_panel.py` | new | out/info dual-mode panel widget + evaluate |
| `yate/editor_view/statusbar.py` | modify | `_debug_segment()` (modeled on L97-122) |
| `yate/diagnostics.py` | modify | sections registry ](../../yate/diagnostics.py#L86-L99) inserts dap section + `_section_dap` |
| `yate/yaterc.example`, `example_ext.py.example` | modify | config section / API example |
| `docs/dap.zh/en.md`, `manual.zh/en.md`, `README(.zh).md` | new/modify | docs (including manual F5 entry migration) |
| `tests/test_dap_protocol.py`, `test_dap_client.py`, `test_dap_manager.py`, `test_python_dap_ext.py`, `test_dap_examples.py` | new | core tests |
| `tests/test_extensions.py`, `test_config.py`, `test_app_textual.py`, `test_diagnostics.py`, `test_user_setup.py`, `test_cli.py` | modify | bridge/config/UI/section-list/template-distribution/diag wiring tests (**no** test_extensions_bridge.py, that file does not exist) |
| `pack/yate.spec`, `pack/yate-onefile.spec`, `pyproject.toml` | **unchanged** | the spec's Tree whole-tree collection and hatchling `packages=["yate"]` automatically cover the new files (see the first section) |
| `.trae/documents/dap-support-plan.md` | modify | this document (2026-09-15 calibration) |


**Explicitly not done (Phase 1)**: do not touch any editor_lsp code (only import framing), do not change the Theme data structure, no socket/attach, no integratedTerminal (runInTerminal), no conditional/log breakpoint, no breakpoint persistence, no watch/inline hover/setVariable, no keymap customization config (F7 migration is hardcoded; Phase 2 does configurable keymaps).


---


## 11. Key Handshake / Event Timing (frozen baseline for implementation and tests)


```text

yate（client）                         debugpy-adapter

        │  initialize ────────────────────────▶│

        │ ◀──────────────────── response(caps) │

        │ ◀──────────── event "initialized" ──│

        │  setBreakpoints(file A, [lines]) ───▶│ ─ response

        │  setBreakpoints(file B, [lines]) ───▶│ ─ response

        │  setExceptionBreakpoints([]) ───────▶│ ─ response

        │  launch(arguments) ─────────────────▶│  (不等待响应)

        │  configurationDone ─────────────────▶│ ─ response

        │ ◀──────────── launch response ──────│（晚到，future 收口）

        │ ◀ event "process" / "output" ... ───│

        │ ◀ event "stopped"(reason,threadId) ─│

        │  threads ───────────────────────────▶│ → frames 选择

        │  stackTrace(threadId) ──────────────▶│

        │  scopes(frameId) ───────────────────▶│

        │  variables(ref) × N ────────────────▶│ → 组装快照 → 刷 UI

        │  next/stepIn/stepOut/continue ──────▶│

        │ ◀ event "continued" ────────────────│

        │ ◀ event "terminated" (+ "exited") ──│ → 会话清理，断点保留

```



---


## 12. Future Phases


**Phase 2 (usability completion)**: conditional/log breakpoints (capabilities declaration + gutter overlay input), declarative `debug_adapters` yaterc registration, breakpoint persistence (`.yate/debug-state.json`), restart, multi-thread switching, paginated variable expansion (indexed/named variables), setVariable, watch list, hover evaluation, exception-breakpoint filter UI (debugpy's raised/uncaught), more adapter docs (gdb/dlv/lldb-dap difference examples; JS already shipped in Phase 1), debugpy/js-debug attach config examples, **keymap customization config** (action keys like F5/F7 allowed to rebind via yaterc).

**Phase 2 also includes**: DAP `startDebugging` reverse request (the capability js-debug relies on to auto-attach child processes/workers and debugpy subProcess auto-attach — Phase 1 uniformly replies unsupported, and it can only be enabled after the client gains a reverse-request handler and multi-session support), and an evaluation of promoting the JS example from `.example` to a truly built-in extension.

**Phase 3 (deep integration)**: `console: "integratedTerminal"` (implement the RunInTerminal reverse request, so the debuggee process runs into the integrated-terminal panel via the ](../../yate/editor_term) PTY backend (pty_proc/shells, TerminalView's existing lower layer), instead of Phase 1's internalConsole output return), attach to an already-running process (socket mode, client transport layer needs an abstracted stream factory), remote debugging, jump to stack frame to open source, debug-console syntax completion, repl multi-line/plotting, test debugging (pytest/npm run test launch template).

**Refactor item (independent of features)**: sink framing into a neutral module (§3.1) to remove editor_dap's import dependency on editor_lsp; at that point LSP/DAP share `yate/editor_rpc/framing.py`.


---


## 13. Risks and Mitigations


| Risk | Mitigation |
|------|------|
| Different debugpy versions vary launch-response / initialized timing | strictly follow the DAP spec and do not await the launch response; defensively check each capability's existence; manually verify the current PyPI version of debugpy |
| Windows paths / backslashes / spaces | pathFormat="path", absolute program path, subprocess_exec (not via shell); same validated spawn code as LSP |
| Adapter leaks processes (cwd lock prevents temp dir deletion) | replicate LSP's `_connecting` future + stop grace period + terminate/kill chain; run the manager shutdown test on Windows CI |
| 1-based coordinate misalignment | conversion only at the manager boundary; tests make bidirectional assertions on setBreakpoints lines and StackFrame.row |
| F5 migration conflicts with existing users' muscle memory | fully sync manual/welcome/help/README; `:debug` and command-palette dual entry points; Phase 2 offers keymap rebinding; if rejected at review, fall back to §5.0 Alternative A (F5 kept, debugging switched to command-driven) |
| Some terminals/multiplexers do not report Shift+F5/Shift+F11 sequences | add bidirectional unit tests in the keymap layer to freeze the xterm sequence; all debug actions have a `:command` fallback; dap docs explicitly list the limitation and the raw sequence |
| Debug panel and terminal panel compete for bottom space | open mutually exclusively (opening debug panel closes terminal and vice versa), sharing the panel-height config terminal_height |
| Large variables / output flooding the screen | variables expand lazily per scope + output ring buffer (default 256KB) |
| Breakpoint set on a comment / empty line | the setBreakpoints response body returns the actually-bound line; the manager corrects using the response (Phase 1 trusts the response first but only shows the count in info, not back-filling the gutter; Phase 2 back-fills) |
