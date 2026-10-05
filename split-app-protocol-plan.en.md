# Refactoring Plan: Split and Remove `AppProtocol`


> **Implementation status**: ↩️ Superseded — full reconciliation on 2026-10-05: the plan is complete; the intermediate artifact `yate/interfaces.py` was removed along with R2 and replaced by R8.

> ℹ️ This plan has been **superseded** and is retained only as a historical record; please refer to the current sources indicated above.

> `AppProtocol` and `yate/interfaces.py` have been deleted, `TYPE_CHECKING` has been eliminated repo-wide, and the architecture guard test `tests/test_architecture.py` has been added.

> **However, the narrow interfaces (Host / Ops Protocol) it introduced and the `app_features/*` Feature layer were removed in the subsequent "layering refactoring": shared state was changed to **concrete objects** (`EditorSession` / `KeymapSet` / `ActionRegistry` / `CommandRegistry`), operation logic was moved up into `yate/editor.py` (`Editor`), `app_features/` (6 files, 1070 lines) was removed wholesale, and `YateApp` was slimmed down to 152 lines

> (**2026-09-28 reconciliation note**: measured **285 non-blank lines / 329 total**; the shell has since gained driver selection, devtools log bridging (R12), screensaver idle polling, and external CSS loading, but remains a thin shell with "no business operations").

> **The current authoritative architecture definition should be taken from [app-layering-refactoring-plans/overview.md](app-layering-refactoring-plans/overview.md) and [`.trae/rules/architecture-boundaries.md`](../rules/architecture-boundaries.md)**; this document is retained as an Architecture Decision Record (ADR).

>

> **Note**: the **R1–R6 in §3.2 of the body are the old numbering from the protocol-split era** and differ in meaning from R1–R11 in §4 of the master plan; please do not cross-reference them.



> **Goal**: delete `AppProtocol` (the "whole-app protocol" with 88 members) from `yate/interfaces.py`, replacing it with **each module holding its own narrow interface (Protocol)**, implemented by `YateApp` as the composition root; migrate operation-oriented logic (explorer / terminal / completion / docs / commands) into **Feature classes** that directly hold their own host interface and injected services, no longer routing through `YateApp`.

>

> **Hard acceptance criteria**: pyright strict with 0 diagnostics · pytest all green · no `TYPE_CHECKING` · no leftover `AppProtocol` · no one in `yate/` imports `yate.app` except `cli.py` · no circular dependencies.

>

> Line numbers are based on the HEAD of the current `master` branch.



---

## 1. Current State and Problems (Evidence)


### 1.1 Current Dependency Structure


```
editor_core / editor_lsp / editor_syntax / editor_term / logs / paths   ← 叶子（无 AppProtocol）

        ↑

yate/interfaces.py  ── AppProtocol（88 成员，为打破循环而生）

        ↑

keymaps / services / actions / editor_view / app_features / diagnostics   ← 18 个模块 import 它

        ↑

yate/app.py（YateApp，1911 行、110 个方法） ← cli.py 组装

```


`AppProtocol` was designed as the "entire dependency surface that low-level modules have on YateApp". It relied on `TYPE_CHECKING` (`interfaces.py:42-56`) + string forward references to stay at leaf-level, and is itself **an indirection layer introduced to circumvent circular dependencies**.


### 1.2 Problem List


| # | Problem | Evidence |
|---|------|------|
| 1 | **God interface**: 88 members mix four concerns—state, services, UI, and operations; any new requirement from any module gets crammed in | `interfaces.py:59-308` |
| 2 | **No interface isolation**: 18 modules share one interface, unable to express "who needs what"; each module actually uses only 3~38 of its members | exploration summary (editor_view uses only 38, ~43%) |
| 3 | **app_features directly reads/writes app private state** (rather than "holding an interface") | `explorer.py:43,44,57,68`；`terminal.py:23,34,38,49,53,59,64,70,76-77` |
| 4 | **YateApp has 18 pure forwarding methods** (thin delegations), forcing app.py to grow thick | `app.py:1035-1057`（explorer×8）、`1534-1547`（terminal×4）、`1423-1438`（completion×4）、`1480-1486`（docs×2） |
| 5 | **Writing app state in reverse**: low-level modules directly mutate high-level state | `panes.py:172` writes `app.doc_index`；`commands.py:163-191` changes `config.shell/terminal_height`、`workspace.show_hidden`、`_terminal_visible` |
| 6 | **Dead code/dead references**: assigned but never used | see Appendix A (7 occurrences) |
| 7 | **eager `__init__` amplifies dependencies**: `from yate.editor_view import theme` loads all 6 widgets eagerly | `editor_view/__init__.py:18-23`；`services/__init__.py:3-5`；`config.py:42` |
| 8 | `TYPE_CHECKING` must be retained (`interfaces.py`), conflicting with the goal of "eliminating TYPE_CHECKING" | `interfaces.py:42-56`、`tests/test_editor_core.py:17-18` |


**Core judgment**: the root cause is not "imprecise types" but that **the dependency direction lost its structure after being uniformly absorbed by a single intermediate protocol**. The correct solution is **interface inversion + splitting by consumer + composition-root wiring**, not continuing to maintain `AppProtocol`.


---

## 2. Goals and Acceptance Criteria


| Goal (user's original words) | Acceptance criteria |
|---|---|
| ① `AppProtocol` is unnecessary | occurrences of `AppProtocol` in `yate/`, `tests/`, `tools/` = 0; `yate/interfaces.py` deleted |
| ② each module points to an interface implementation, and actual operations are delegated to the implementation instance | each widget/feature depends only on the narrow Protocol defined in its own module; explorer/terminal implement Ops via a Feature |
| ③ cross-module interaction mechanism is clear | see §3.4 decision table (direct calls + callbacks + registry, no global bus introduced) |
| ④ interface segregation, single responsibility | number of members per protocol ≤ what the consumer actually accesses; no protocol mixes cross-domain concerns (see §3.5 criteria) |
| ⑤ `AppProtocol` ultimately removed | `interfaces.py` deleted, `__init__.py` docstrings kept in sync |
| ⑥ `app_features` holds typed interfaces | Feature class constructor injects `XxxHost` / services; no more `app._private` access |
| ⑦ YateApp at the top & loosely coupled | only `cli.py` in `yate/` imports `yate.app`; `grep TYPE_CHECKING yate/` = 0; runtime import graph is acyclic (new architecture test guard) |
| ⑦ performance and structure | protocols are static types with zero runtime overhead; removing the forwarding layer shortens the call chain; no new indirection |
| ⑦ extensibility/maintainability | new `tests/test_architecture.py` guards against regressions; extension API docs kept in sync |


---

## 3. Design Decisions


### 3.1 Three Categories of Protocols


| Type | Definition location | Implementer | Consumer | Example |
|---|---|---|---|---|
| **Host (host interface)** | within the consumer component module | `YateApp` | the component itself | `EditorHost`、`PanesHost`、`StatusBarHost`、`ExtensionHost`、`DiagnosticsHost`、`ExplorerHost`、`TerminalHost` |
| **Ops (operation interface)** | within the operation provider (`app_features/*`) | Feature class | UI components | `ExplorerOps`（←`ExplorerTree`）、`TerminalOps`（←`TerminalView/Panel`） |
| **Capability interface (role)** | within the consuming subsystem | `YateApp` | subsystem | `ActionHost`、`SessionOps`、`VimOps`、`CommandHost` |


Rules:

- Protocol member types may only come from stdlib / textual / leaf packages (`editor_core`, `editor_lsp`, `editor_syntax`, `editor_term`, `logs`, `paths`, `services.workspace`, `services.shell`) / types or protocols defined within this module.

- **Forbidden**: cross-layer back-references caused by protocols importing each other (see §3.2 rules R3/R4).

- Do not use `Any` to dodge typing; do not use `# type: ignore` to mask protocol mismatches (pyright strict forces YateApp to truly satisfy the protocols—a free compile-time check).


### 3.2 Dependency Rules (Hard)


- **R1**: within `yate/`, no module other than `cli.py` may `import yate.app`.

- **R2**: no "whole-app" protocol may appear again; each protocol contains only the members actually accessed by a single consumer.

- **R3**: `app_features/*.py` must **not import `editor_view`'s widgets at module level** (`editor/explorer/panes/terminal/statusbar/commandline/modals/palette`).

  - Reason: widgets import the feature's Ops protocol (`editor_view/explorer.py → app_features/explorer.py`); if the feature imports widgets in reverse it forms a module-level cycle:

    `app_features.terminal → editor_view(包 __init__) → editor_view.terminal → app_features.terminal`（对方尚未定义 `TerminalOps`）→ `ImportError`.

  - When panel/screen/prompt-bar capability is needed, use **semantic Host methods** instead (e.g., `show_terminal_panel(height)`, `activate_prompt(...)`).

  - Exception (safe and necessary): `app_features/docs.py → editor_view.manual`, `app_features/completion.py → editor_view.completion` (pure functions + popups)—the imported widgets do not depend back on the corresponding feature.

- **R4**: `editor_view`'s widgets must not import `app_features`' **implementation classes**; they may only import its **protocols** (`ExplorerOps`) or data types (`CommandRegistry`).

- **R5**: `services/extensions.py` must not import `editor_view`; `app_features/commands.py` must also not import `editor_view` (otherwise `services.extensions → app_features.commands → editor_view 包 → statusbar → services.extensions` forms a cycle).

  - Measure: change the only `from yate.editor_view import theme` in `commands.py` (used by the `:theme` command, `commands.py:198-201`) into semantic methods of `CommandHost` (`theme_label()` / `available_themes()` / `set_theme()`).

- **R6**: do not use `TYPE_CHECKING`. All protocol member types must be safely importable at runtime (validated against the whitelist above).


### 3.3 Target Structure


```
                        ┌───────────────────────────────┐
                        │  cli.py  →  YateApp (组合根)   │  实现所有 Host 协议
                        └───────┬───────────┬───────────┘
            创建/注入 │                 │ 创建/注入
        ┌───────────▼──────┐   ┌──────▼────────────┐
        │ app_features/*    │   │ editor_view/*      │
        │  Feature 类        │◀──│  Widgets（依赖 Ops）│
        │  实现 Ops 协议     │Ops│  依赖 Host 协议     │
        │  依赖 Host 协议 ───┼──▶│                    │
        └───────────┬───────┘   └──────┬────────────┘
                    │ 依赖窄协议        │ 依赖窄协议
        ┌───────────▼─────────┐ ┌──────▼─────────────┐
        │ keymaps / actions    │ │ services/extensions │
        │ diagnostics          │ │（ExtensionHost）    │
        └──────────────────────┘ └─────────────────────┘
```


Typical bidirectional protocol (using explorer as an example):


```
YateApp ──实现──▶ ExplorerHost ◀──依赖── ExplorerFeature ──实现──▶ ExplorerOps ◀──依赖── ExplorerTree
   (组合根)         (会话/服务/UI 原语)        (操作实现者)        (widget 需要的操作面)      (UI)
```


### 3.4 Cross-Module Interaction: Direct Calls vs. Messaging (answering design question ③)


**Conclusion: do not introduce a general message bus.** Choose the mechanism based on interaction type:


| Interaction type | Scenario | Mechanism | Rationale |
|---|---|---|---|
| 1:1 operation | `ExplorerTree → ExplorerFeature.prompt_new_file` | narrow Protocol synchronous direct call | type-safe, traceable call chain, zero extra overhead |
| 1:1 query | `StatusBar` reads `doc/lsp/mode_label` | narrow Protocol read-only attribute/method | same as above |
| 1:N broadcast (low frequency) | LSP diagnostic update → all panes redraw; theme switch → global refresh | keep existing callbacks (`LspManager(on_event=...)`, `app.py:230-233`); if future needs arise, use a lightweight `Signal` (callback list ~20 lines), do not build a bus | subscribers are fixed and few |
| UI events | key presses, mouse, `Input.Submitted` | keep Textual messages | framework mechanism |
| async tasks | shell, completion, LSP notifications, PTY startup | `host.spawn(coro_fn, group=...)` primitive (wrapping `run_worker`) | unified entry point, prevents never-awaited coroutines |
| plugin registration | extensions register commands/actions/keybindings | registry (`ActionRegistry`/`CommandRegistry`/`Keymap.add_binding`) | current state is good, no change |


**Threshold for introducing a bus** (written into code comments/docs): when there are ≥ 3 scenarios where "the notifier does not know who is listening" and subscribers are dynamically added/removed, then re-evaluate `yate/signals.py` (`Signal[T].connect/emit`), and keep dispatch synchronous on the same thread.


**What we will not do**: a global EventBus, string event names, cross-thread message queues (when needed, use `spawn` + Textual worker).


### 3.5 Interface Segregation vs. Single Responsibility (answering design question ④)


- **Interface Segregation (ISP)**: split interfaces by "consumer". The same `YateApp` is depended on by 18 consumers, so there are 18+ narrow protocols; protocol members = the set actually accessed by that consumer. Test: "Is this member for this consumer?"

  - Example: `PaneManager` needs only 5 members (`docs/doc_index/mounted/after_pane_focus/focus_explorer`) → `PanesHost`; do not reuse `EditorHost` (13 members) just because it "is also a host".

- **Single Responsibility (SRP)**: split modules/classes by "function". Test: "Does this class have only one reason to change?"

  - `YateApp`: only responsible for **composition and wiring** (creating services/Features/widgets, implementing Host protocols), no explorer/terminal business logic;

  - `ExplorerFeature`: only responsible for explorer operations (prompt flow + filesystem changes + session sync);

  - `PaneManager`: only responsible for the pane tree model;

  - Document sessions (`docs/doc_index/search`) still belong to `YateApp` for now, with their operations exposed as semantic Host methods (`open_document` / `close_documents_under` / `retarget_document`); optionally extract `EditorSession` later (Appendix D).

- Combining the two: **ISP decides interface boundaries, SRP decides implementation ownership**. Splitting interfaces without implementations (= today's AppProtocol) is useless; splitting implementations without interfaces (= today's private access) also falls short.


---

## 4. Interface List (Draft)


> Member list = a minimization of the currently actually-accessed surface; a few "semantic replacements" are marked (changing direct widget/service access to host methods).


### 4.1 `editor_view/` Layer


| Module | Protocol | Members (actually accessed by consumer) | Implementer |
|---|---|---|---|
| `editor.py` | `EditorHost` | `doc`、`lsp`、`search`、`welcome_visible`、`keymap_name`、`completion_popup`、`panes: PaneRegistry`、`request_completion()`、`accept_completion()`、`toggle_terminal()`、`try_window_prefix(event)`、`handle_raw_key(raw)` | YateApp |
| `editor.py` | `PaneRegistry` (local) | `leaf_by_id(id)`、`leaf_for(id)`、`active_view`、`notify_focus(leaf_id)` | PaneManager |
| `panes.py` | `PanesHost(EditorHost)` | inherits EditorHost + `docs`、`doc_index`、`mounted`、`after_pane_focus()`、`focus_explorer()` | YateApp |
| `explorer.py` | (no protocol) | holds `ExplorerOps` (§4.5) | — |
| `statusbar.py` | `StatusBarHost` | `doc`、`lsp`、`extension_loader`、`mode_label()` | YateApp |
| `modals.py` | `HelpHost` | `keymap_name`、`active_keymap`、`commands` | YateApp |
| `commandline.py` | `PromptHost` | `prompt_completions(text, mode)`、`on_prompt_cancel()` | YateApp |
| `palette.py` | `PaletteHost` | `workspace`、`commands`、`actions`、`open_path_later()`、`focus_editor()`、`execute_action()`、`run_command()`、`ui_refresh()` | YateApp |
| `completion.py` | (no protocol) | remove `yate` constructor parameter (dead reference) | — |
| `terminal.py` | (no protocol) | holds `TerminalOps` (§4.5) | — |
| `manual.py` | (no protocol) | remove `yate` constructor parameter (dead reference) | — |


Key points:

- `EditorHost.panes` uses the **local** `PaneRegistry` protocol instead of importing `PaneManager` (to avoid the `editor ↔ panes` cycle; `panes.py:36,417` already imports `EditorView`).

- `PanesHost` inherits `EditorHost`: because `PaneManager` creates `EditorView` (`panes.py:417`), its host must satisfy both protocols simultaneously.

- `self.yate.screen_stack` at `editor.py:182` is replaced with Textual's built-in `self.app.screen_stack` (a native widget attribute).

- `CommandInput` holds a `PromptBar` reference directly (constructor injection), eliminating the detour at `commandline.py:99` of looking up the parent container via `app.prompt_bar`.


### 4.2 `keymaps` / `actions` Layer


| Module | Protocol | Members | Implementer |
|---|---|---|---|
| `keymaps/base.py` | `ActionHost` | `buffer`、`doc`、`execute_action(name)`、`insert_char(ch)` | YateApp |
| `keymaps/vim.py` | `VimOps(ActionHost)` | inherits + `message(text, kind)`、`toggle_keymap()`、`command_prompt()`、`find_prompt(forward)`、`goto_prompt()` | YateApp |
| `actions.py` | `SessionOps` | `page()`、`save_document()`、`prompt_open()`、`new_buffer()`、`close_tab()`、`cycle_tab()`、`quit()`、`find_prompt()`、`find_next()`、`replace_prompt()`、`command_prompt()`、`goto_prompt()`、`open_file_palette()`、`open_command_palette()`、`shell_prompt()`、`focus_editor()`、`focus_explorer()`、`toggle_explorer()`、`toggle_keymap()`、`show_manual()`、`show_help()` | YateApp |


Key points:

- `ActionContext(host: ActionHost)`; `ctx.app` is renamed to `ctx.host` (semantically accurate; ~40 mechanical replacements).

- `populate(registry, ops: SessionOps)`: session-class action closures capture `ops`, while edit-class actions continue to use `ctx.host.buffer/doc`.

- `VimKeymap(ops: VimOps)`: `self._ops` is injected; within `vim.py`, `app = ctx.app` → `self._ops`; `_enter_insert(app)` becomes `_enter_insert()`. `VscKeymap` is unchanged (pure string actions).

- This way `ActionContext` has only 4 members, and `SessionOps`/`VimOps` each take their own responsibility (ISP).


### 4.3 `services` / `diagnostics`


| Module | Protocol | Members | Implementer |
|---|---|---|---|
| `services/extensions.py` | `ExtensionHost` | `lsp`、`workspace`、`keymaps`、`actions`、`commands`、`buffer`、`doc`、`message()`、`run_shell_command()`、`open_path()`、`save_document()` | YateApp |
| `diagnostics.py` | `DiagnosticsHost` | `config`、`ext_dirs`、`ext_files`、`extension_loader`、`lsp` | YateApp |


Key points:

- Prerequisite fix (R5): `app_features/commands.py` removes the `editor_view.theme` import so that `ExtensionHost` can safely reference `CommandRegistry`.

- `ExtensionAPI.app` escape hatch: **keep the name** (for extension-ecosystem compatibility), but change the type annotation to `ExtensionHost`; update 4 doc locations in sync: `yate/docs/extensions.en.md:175`, `extensions.zh.md:163`, `resources/manual.en.md:1088`, `manual.zh.md:989`.

- `LspExtensionBridge` only needs `lsp`, so it can be narrowed to accept only `LspManager` (no longer the whole host).


### 4.4 `app_features/` Layer (Feature-Class Migration)


| Feature | Ops provided | Host needed | Services injected |
|---|---|---|---|
| `ExplorerFeature` | `ExplorerOps` (9 members, see below) | `ExplorerHost` | `Workspace` |
| `TerminalFeature` | `TerminalOps` (`toggle_terminal()`、`open_terminal()`) | `TerminalHost` | — |
| `CompletionController` | (no Ops, called indirectly via `EditorHost`) | `CompletionHost` | — |
| `DocsFeature` | (no Ops, called indirectly via `CommandHost`) | `DocsHost` | — |
| `CommandFeature` / `register_commands` | `CommandRegistry` (already exists) | `CommandHost` | — |


**`ExplorerOps`** (defined in `app_features/explorer.py`, held by `ExplorerTree`):


```python

class ExplorerOps(Protocol):

    """ExplorerTree 使用的 explorer 门面（由 ExplorerFeature 实现）。"""

    @property

    def workspace(self) -> Workspace: ...          # 树构建 / 隐藏文件开关

    def message(self, text: str, kind: str = "info") -> None: ...

    def open_path_later(self, path: Path) -> None: ...

    def focus_editor(self) -> None: ...

    def try_window_prefix(self, event: Key) -> bool: ...

    def prompt_new_file(self, directory: Optional[Path]) -> None: ...

    def prompt_new_dir(self, directory: Optional[Path]) -> None: ...

    def prompt_rename(self, path: Optional[Path]) -> None: ...

    def prompt_delete(self, path: Optional[Path]) -> None: ...

```


**`ExplorerHost`** (implemented by `YateApp`, with semantic replacements to avoid importing widgets):


```python

class ExplorerHost(Protocol):

    lsp: LspManager

    def message(self, text: str, kind: str = "info") -> None: ...

    def open_document(self, path: Path) -> Optional[Document]: ...      # 原 _open_document_path

    def refresh_explorer(self) -> None: ...                             # 原 explorer_tree.refresh_tree()

    def activate_prompt(self, mode: str, *, placeholder: str = "",

                        initial: str = "") -> bool: ...                 # 原 prompt_bar.activate

    def close_documents_under(self, path: Path) -> int: ...             # 原 explorer.py:135-158

    def retarget_document(self, old: Path, new: Path) -> None: ...     # 原 explorer.py:114-116

    def spawn(self, work: Callable[[], Awaitable[None]], *, group: str,

              exclusive: bool = False, exit_on_error: bool = True) -> None: ...

```


**`TerminalHost`** (semantic panel control, to avoid the feature → widget cycle):


```python

class TerminalHost(Protocol):

    @property

    def terminal_height(self) -> int: ...

    @property

    def shell_command(self) -> str: ...

    @property

    def terminal_factory(self) -> Optional[Callable[..., object]]: ...  # 测试注入

    def terminal_cwd(self) -> Path: ...

    def has_terminal_panel(self) -> bool: ...

    def show_terminal_panel(self, height: int) -> None: ...

    def hide_terminal_panel(self) -> None: ...

    def focus_terminal_panel(self) -> None: ...

    def terminal_panel_started(self) -> bool: ...

    async def start_terminal_panel(self, argv: list[str], cwd: Path) -> None: ...

    def message(self, text: str, kind: str = "info") -> None: ...

    def focus_editor(self) -> None: ...

    def spawn(self, ...) -> None: ...

```


**`CompletionHost`**: `completion_popup`, `mounted`, `editor_view`, `doc`, `docs`, `workspace`, `lsp`, `keymap_name`, `keymaps`, `screen_stack`, `message()`, `ui_refresh()`, `spawn()` (13 members). (`EditorView`/`CompletionPopup` types can be safely imported; see R3 exception: these two do not depend back on the completion feature.)


**`DocsHost`**: `mounted`, `screen`, `push_overlay(screen, callback=None)` (originally `_push_overlay`, suggested to be made public).


**`CommandHost(SessionOps)`**: inherits action capability + semantic `config` access (see R5), `workspace`, `open_path_later()`, `new_buffer()`, `show_welcome()`, `set_filetype()`, `select_keymap()`, `set_theme()`, `theme_label()`, `available_themes()`, `refresh_explorer()`, `toggle_explorer()`, `open_terminal()`, `close_terminal()`, `show_diagnostics()`, `install_font()`, `terminal_height`, etc.


### 4.5 Protocol Panorama (20 protocols, replacing 1 protocol with 88 members)


| # | Protocol | Definition location | Members | Implementer |
|---|---|---|---|---|
| 1 | `EditorHost` | `editor_view/editor.py` | 12 | YateApp |
| 2 | `PaneRegistry` | `editor_view/editor.py` | 4 | PaneManager |
| 3 | `PanesHost` | `editor_view/panes.py` | inherits+5 | YateApp |
| 4 | `StatusBarHost` | `editor_view/statusbar.py` | 4 | YateApp |
| 5 | `HelpHost` | `editor_view/modals.py` | 3 | YateApp |
| 6 | `PromptHost` | `editor_view/commandline.py` | 2 | YateApp |
| 7 | `PaletteHost` | `editor_view/palette.py` | 8 | YateApp |
| 8 | `ExplorerOps` | `app_features/explorer.py` | 9 | ExplorerFeature |
| 9 | `ExplorerHost` | `app_features/explorer.py` | 8 | YateApp |
| 10 | `TerminalOps` | `app_features/terminal.py` | 2 | TerminalFeature |
| 11 | `TerminalHost` | `app_features/terminal.py` | 13 | YateApp |
| 12 | `CompletionHost` | `app_features/completion.py` | 13 | YateApp |
| 13 | `DocsHost` | `app_features/docs.py` | 3 | YateApp |
| 14 | `CommandHost` | `app_features/commands.py` | inherits+~20 | YateApp |
| 15 | `ActionHost` | `keymaps/base.py` | 4 | YateApp |
| 16 | `VimOps` | `keymaps/vim.py` | inherits+5 | YateApp |
| 17 | `SessionOps` | `actions.py` | 21 | YateApp |
| 18 | `ExtensionHost` | `services/extensions.py` | 11 | YateApp |
| 19 | `DiagnosticsHost` | `diagnostics.py` | 5 | YateApp |
| 20 | `TaskSpawner` (reusable) | `yate/app_features/_protocols.py` (new, or inlined in each Host) | 1 | YateApp |


> Note: member counts are all **the actually-accessed set of the consumer**, no longer "reserved". The same member (e.g., `message`) appearing repeatedly across multiple protocols is **correct**—under structural subtyping there is no need for a shared base interface, and the repetition precisely reflects each consumer's independent needs.


---

## 5. Implementation Steps (each stage independently verifiable)


> Principle: **define interfaces to coexist first, then migrate implementations, and delete last**. Every Stage end must run the gate (§7.1).


### Stage 0 — Cleanup (no behavioral change)


| Item | Location | Action |
|---|---|---|
| dead method | `app.py:1041-1042` `_explorer_prompt_new`、`app.py:1546-1547` `_spawn_terminal` | delete |
| dead reference | `completion.py:92-94`（`CompletionPopup.yate`） | remove parameter, change `app.py:1790` to `CompletionPopup(id=...)` |
| dead reference | `manual.py:232-234`（`MarkdownDocScreen.yate`） | remove parameter, sync call site at `docs.py:30` |
| dead reference | `commandline.py:190`（`PromptBar.yate`）、`modals.py:46`（`_OverlayScreen.yate`）、`terminal.py:342`（`TerminalPanel.yate`） | keep parameter (needed for forwarding), remove unused field; or fold into Stage 1/2 |
| docstring | `app_features/__init__.py:4` etc. | leave unchanged for now, unified in Stage 4 |


Verification: pyright strict 0 diagnostics + pytest (including `test_changelog_view.py`) + smoke launch.


### Stage 1 — `editor_view` Protocolization (AppProtocol still exists but is no longer referenced)


Ordered by dependency, from easiest to hardest:


1. `statusbar.py`: define `StatusBarHost`, replace the annotation (`statusbar.py:31`).

2. `modals.py`: define `HelpHost`; remove `yate` parameter from `OutputScreen`/`_OverlayScreen`; `HelpScreen` explicitly receives host.

3. `completion.py`: already done (Stage 0).

4. `commandline.py`: define `PromptHost`; `PromptBar(host)`, `CommandInput(bar, host)` (eliminating the `app.prompt_bar` lookup).

5. `panes.py`: define `PanesHost(EditorHost)`; `PaneManager(app: PanesHost, doc)` (`panes.py:74`).

6. `editor.py`: define `EditorHost` + `PaneRegistry`; `EditorView(host: EditorHost, *, leaf_id)`; `screen_stack` uses the widget itself.

7. `palette.py`: define `PaletteHost`; `PaletteScreen(host, mode)`.

8. `explorer.py`: define `ExplorerOps` (placed in `app_features/explorer.py`, temporarily implemented by YateApp); `ExplorerTree(ops)`.

9. `terminal.py`: define `TerminalOps` (placed in `app_features/terminal.py`, temporarily implemented by YateApp); `TerminalView(ops)`, `TerminalPanel(ops)`.


Verification: `grep AppProtocol` leaves only `interfaces.py` itself; pyright/pytest/smoke all green.


### Stage 2 — `app_features` Class Migration (implementation migration)


1. `explorer.py` → `ExplorerFeature(host: ExplorerHost, workspace: Workspace)`, internally holding `_target`/`_is_dir` (originally `app._explorer_target/_explorer_is_dir`); change `apply_delete`'s session logic to call `host.close_documents_under()`, and rename to call `host.retarget_document()`.

2. `terminal.py` → `TerminalFeature(host: TerminalHost)`, internally holding `_visible`/`_starting` (originally `app._terminal_visible/_terminal_starting`).

3. `completion.py` → `CompletionController(host: CompletionHost)` (class already exists; change constructor parameter and access path).

4. `docs.py` → `DocsFeature(host: DocsHost)`.

5. `commands.py` → `register_commands(host: CommandHost)` + remove `theme` import (R5).

6. `app.py`:

   - Create the 5 Feature instances and inject widgets (`ExplorerTree(self.explorer_feature, ...)`, etc.);

   - Delete the 18 forwarding methods (item 4 of §1.2);

   - Change the `on_input_submitted` dispatch table (`app.py:1131-1183`) to call `self.explorer_feature.*`;

   - Migrate private state such as `_terminal_factory`/`_explorer_target` into the Feature (sync test injection points).

7. Test updates: `test_app_textual.py` (terminal factory injection), `test_changelog_view.py` (`_push_overlay` → `push_overlay`), `test_panes.py` (`FakeApp` keeps duck typing, adjust `type: ignore` per pyright feedback).


Verification: pyright/pytest/smoke; focus regression on explorer create/rename/delete, terminal toggle and restart, `:set terminal_height`.


### Stage 3 — `keymaps` / `actions` / `services` / `diagnostics`


1. `keymaps/base.py`: define `ActionHost`; `ActionContext(host)`; `ctx.app` → `ctx.host`.

2. `actions.py`: define `SessionOps`; `populate(registry, ops)`; session actions change to capture `ops` via closure.

3. `keymaps/vim.py`: define `VimOps(ActionHost)`; `VimKeymap(ops)`; `ctx.app.*` → `self._ops.*`.

4. `services/extensions.py`: define `ExtensionHost`; `ExtensionAPI(host)`; `api.app` keeps the name, type changed to `ExtensionHost`; sync 4 doc locations.

5. `diagnostics.py`: define `DiagnosticsHost`.


Verification: pyright/pytest; extension-loading smoke (`--ext`, `~/.yate/extensions`); vim-mode smoke (i/esc/:/search/count).


### Stage 4 — Remove `AppProtocol` (final step)


1. Confirm `grep -rn "AppProtocol" yate/ tests/ tools/` = 0.

2. Delete `yate/interfaces.py`.

3. Clean up outdated descriptions in docstrings/comments (`app_features/__init__.py`, optional update of each module's "Extracted YateApp collaborator" comment).

4. Optional (recommended, non-blocking): remove the `TYPE_CHECKING` at `tests/test_editor_core.py:17-18` (this test's `from yate.app import YateApp` is used only for type annotations; change to `Any`/remove or keep; target 0 `TYPE_CHECKING` occurrences).

5. Optional (recommended): change `from yate.editor_view import theme` at `config.py:42` to a deferred import inside the function (so `config` returns to leaf status, reducing UI-package loading on the `--diag`/CLI path).

6. Optional: change the eager re-export in `editor_view/__init__.py` to a PEP 562 lazy `__getattr__` (reduces collateral loading of submodules; needs evaluation of impact on `from yate.editor_view import theme`).


Verification: full gate + architecture test + smoke + `python -m yate --diag`.


### Stage 5 — Verification and Regression Prevention


1. Add `tests/test_architecture.py` (§7.2).

2. Dependency-graph script/test confirms no cycles and no forbidden imports.

3. Smoke-test the 8 scenarios (§7.3).

4. Update `CHANGELOG.md` / `CHANGELOG.zh.md` (architecture-refactoring entry, extension API doc change notes).


---

## 6. Risks and Mitigations


| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Protocol members do not match `YateApp` signatures (pyright strict error) | High (expected) | Low | This is a **feature**: compile-time forces implementation/interface consistency; fix per pyright error |
| new module-level import cycle (feature ↔ widget) | Medium | High | follow R3/R4; run architecture test after each Stage; if necessary use semantic Host methods instead of type imports |
| test `FakeApp` no longer satisfies the protocol (pyright checks the test) | Medium | Medium | test uses `cast(Any, fake)` or updates fake members; `test_panes.py`'s `type: ignore` is already the status quo |
| behavioral regression (terminal/explorer prompt-flow state migration) | Medium | Medium | before Stage 2, first add 2~3 unit tests targeting `ExplorerFeature`/`TerminalFeature` (with a fake host), then migrate |
| extension API compatibility (`api.app`) | Low | Medium | keep the name; sync type description in docs; record in CHANGELOG |
| deep decoupling (`doc_index` write, `docs` replacement) has a large migration surface | Medium | Medium | encapsulate with semantic Host methods in Stage 2; `EditorSession` extraction goes to Appendix D (optional, not on main line) |
| performance regression | Low | Low | protocols have zero runtime overhead; removing the forwarding layer actually shortens the chain; no bus/extra objects introduced |


---

## 7. Verification


### 7.1 Per-Stage Gate


```powershell

python -m pyright yate/ tests/ tools/     # 期望 0 error / 0 warning

python -m pytest tests/ -q                # 期望全绿

python -m yate --diag                     # 期望正常输出报告

python -m yate --version                  # CLI 冒烟

```


Static checks (target state):


```powershell

Select-String -Path yate\**\*.py -Pattern "AppProtocol"    # 期望 0

Select-String -Path yate\**\*.py -Pattern "TYPE_CHECKING"  # 期望 0

Select-String -Path yate\**\*.py -Pattern "from yate\.app|import yate\.app"  # 期望仅 cli.py

```


### 7.2 New Architecture Test (draft: `tests/test_architecture.py`)


```python

"""Architecture guards: interfaces must stay local and acyclic."""

from __future__ import annotations



import ast

from pathlib import Path



ROOT = Path(__file__).resolve().parent.parent / "yate"

APP_IMPORTERS_ALLOWED = {"cli.py"}





def _modules() -> list[Path]:

    return [p for p in ROOT.rglob("*.py") if "__pycache__" not in p.parts]





def test_no_app_protocol() -> None:

    for p in _modules():

        assert "AppProtocol" not in p.read_text(encoding="utf-8"), p





def test_no_type_checking() -> None:

    for p in _modules():

        assert "TYPE_CHECKING" not in p.read_text(encoding="utf-8"), p





def test_only_cli_imports_app() -> None:

    for p in _modules():

        if p.name in APP_IMPORTERS_ALLOWED or p.name == "app.py":

            continue

        src = p.read_text(encoding="utf-8")

        assert "from yate.app import" not in src and "import yate.app" not in src, p





def test_feature_modules_do_not_import_widgets() -> None:

    """app_features 不得导入 editor_view 的 widget（R3）。"""

    widgets = {

        "editor", "explorer", "panes", "terminal",

        "statusbar", "commandline", "modals", "palette",

    }

    features = ROOT / "app_features"

    for p in features.rglob("*.py"):

        tree = ast.parse(p.read_text(encoding="utf-8"))

        for node in ast.walk(tree):

            if isinstance(node, ast.ImportFrom) and node.module:

                if node.module.startswith("yate.editor_view"):

                    leaf = node.module.split(".")[-1]

                    assert leaf not in widgets, (p, node.module)

```


Optional advanced: use AST to build the `yate.*` module dependency graph and run DFS cycle detection (treat package `__init__` as a node, allow the known `editor_view/__init__ → widgets` edge); fail on detecting a cycle.


### 7.3 Manual Smoke Checklist (Stage 5)


1. launch empty buffer, `yate <file>`, `yate <dir>`.

2. explorer: `a` new file, `A` new directory, `r` rename, `d` delete (verify tab cleanup + LSP didClose).

3. terminal: `` Ctrl+` `` toggle, key-press restart after shell exits, `:set terminal_height=20`.

4. completion: Ctrl+Space manual trigger, input trigger, Esc to close.

5. vim mode: `i`/`Esc`/`:`/`/`/`Ctrl+w` window prefix.

6. commands: `:w`, `:q`, `:set theme=...`, `:theme`, `:files`, `:diagnostics`.

7. extensions: `yate --ext ...`, `~/.yate/extensions` auto-load (verify `api.app` is usable).

8. `yate --diag` / `--version` / `--changelog zh`.


---

## 8. Implementation Order Overview


```
Stage 0 清理死代码/死引用 ──────────────────┐

Stage 1 editor_view 协议化（9 文件）────────┤ 每阶段：pyright + pytest + 冒烟

Stage 2 app_features 类化 + app.py 瘦身 ────┤

Stage 3 keymaps/actions/services/diagnostics┤

Stage 4 删除 AppProtocol / interfaces.py ───┘

Stage 5 架构测试 + 冒烟 + CHANGELOG

```


**Commit suggestion**: one (or several) independent commits per Stage, following the existing message style; the explorer/terminal part of Stage 2 can be split into two commits to ease `git bisect`.


---

## Appendix


### A. Dead Code / Dead Reference List (all to be deleted)


| Location | Content | Action |
|---|---|---|
| `app.py:1041-1042` | `_explorer_prompt_new` (no caller) | delete |
| `app.py:1546-1547` | `_spawn_terminal` (no caller) | delete |
| `editor_view/completion.py:92-94` | `CompletionPopup.yate` (assigned but never used) | remove parameter + call site |
| `editor_view/manual.py:232-234` | `MarkdownDocScreen.yate` (never used) | remove parameter + `docs.py:30` |
| `editor_view/commandline.py:190` | `PromptBar.yate` (never used; parameter still needed for forwarding) | remove field |
| `editor_view/modals.py:46` | `_OverlayScreen.yate` (never used) | deleted in Stage 1 along with `HelpHost` rework |
| `editor_view/terminal.py:342` | `TerminalPanel.yate` (never used; parameter needs to be passed to view) | in Stage 2 rename parameter to ops injection |


### B. Test Impact List


| Test | Impact | Action |
|---|---|---|
| `tests/test_panes.py:26` `FakeApp` | `PanesHost` structure match | keep duck typing; adjust `type: ignore` per pyright |
| `tests/test_changelog_view.py:31` `_FakeApp` | `DocsHost.push_overlay` rename | sync method name |
| `tests/test_app_textual.py:2425` | `_terminal_factory` injection point | change to `app.terminal_feature` or host getter |
| `tests/test_extensions.py:16` `_FakeApp` | `ExtensionAPI(host)` construction | `cast(Any, ...)` may be kept as is |
| `tests/test_diagnostics.py:25` `_build_app` | real `YateApp`, no impact | observe whether `DiagnosticsHost` introduces import changes |
| `tests/test_editor_core.py:17-18` | `TYPE_CHECKING` imports `YateApp` | cleaned up in Stage 4 |


### C. Documentation Update List


- `yate/docs/extensions.en.md:175`, `yate/docs/extensions.zh.md:163`: `api.app` type description (`YateApp` → extension host interface).

- `yate/resources/manual.en.md:1088`, `yate/resources/manual.zh.md:989`: sync.

- `CHANGELOG.md` / `CHANGELOG.zh.md`: add an "Architecture refactoring: split and remove AppProtocol" entry.

- docstring in `yate/app_features/__init__.py` (`:4` mentions YateApp) and each module's "Extracted from YateApp" comment: update wording in Stage 4.


### D. Future Optional Deepening (implementation log)


1. ✅ **Decouple `config.py` from `editor_view.theme`**: changed to a deferred import inside `load_config()`, returning `config` to leaf status.

   (**2026-09-28 reconciliation note**: after N30, changed to a more thorough approach—`load_config` gained keyword-only `register_theme` / `load_theme_paths` callback parameters, injected by L4 `cli.py`; `config.py` is now listed in the `UI_FREE_FILES` guard of `tests/test_architecture.py`; see master README §11.)

2. ✅ **Lazify `editor_view/__init__.py`**: removed eager widget re-export (confirmed no users); `import yate.editor_view` no longer loads the widget stack.

3. ✅ **Lazify `services/__init__.py`**: removed re-export with no users; `from yate.services import fonts` no longer pulls in the extension / workspace stack.

4. ✅ **Narrow the terminal panel protocol**: `TerminalPanelOps` (6 methods) replaces app's 6 panel proxy methods, reducing `app.py` by 38 lines (2042 → 2004).

5. ⏳ **`EditorSession`** (`yate/services/session.py`): (2026-09-28 reconciliation: `EditorSession` was actually landed as `yate/session.py`, different from the originally envisioned `yate/services/session.py`; `docs` / `doc_index` / `search` and `close_under` / `retarget` are all inside it, and the pane tree model (Plan G) is also in this module.) Extract `docs`/`doc_index`/`search` and session operations so `YateApp` only acts as composition root; move the logic of `close_documents_under`/`retarget_document` in (large change, not yet implemented).

6. ⏳ **Final retirement of `api.app` in the extension API**: if breaking changes are allowed in the future, switch to fine-grained accessors (`api.buffer/doc/...`) and remove the universal facade (not yet implemented).
