# Refactoring Plan: Split and Remove `AppProtocol`

> **Status: Completed, but the intermediate artifacts were superseded by later refactoring (2026-09-22)** — the direct goals of this plan have been achieved:
> `AppProtocol` and `yate/interfaces.py` have been deleted, `TYPE_CHECKING` has been eliminated across the whole repository, and the architecture guard test
> `tests/test_architecture.py` has been added.
> **However, the narrow interfaces it introduced (Host / Ops Protocols) and the `app_features/*` Feature layer were removed in the immediately following
> "layered refactoring"**: shared state was changed to **concrete objects** (`EditorSession` / `KeymapSet` /
> `ActionRegistry` / `CommandRegistry`), operation logic was moved up into `yate/editor.py` (`Editor`),
> the whole `app_features/` directory (6 files, 1070 lines) was deleted, and `YateApp` was slimmed down to 152 lines
> (**2026-09-28 verification correction**: measured **285 non-blank lines / 329 total**; the shell has since gained drive selection, devtools
> log bridging (R12), screensaver idle polling, and external CSS loading — still a "no business operations" thin shell).
> **For the current authoritative architecture definitions, refer to [app-layering-refactoring-plans/overview.md](app-layering-refactoring-plans/overview.md)
> and [`.trae/rules/architecture-boundaries.md`](../rules/architecture-boundaries.md)**;
> this document is kept as an architecture decision record (ADR).
>
> **Note**: **R1–R6 in §3.2 below are old numbering from the protocol-splitting era** and have different meanings from R1–R11 in §4 of the master plan; do not cross-reference them.

> **Goal**: delete `AppProtocol` (an "application-wide protocol" with 88 members) from `yate/interfaces.py`,
> and instead give **each module its own narrow interface (Protocol)**, implemented by `YateApp` as the composition root;
> operation-style logic (explorer / terminal / completion / docs / commands) is migrated into
> **Feature classes** that directly hold their own host interfaces and injected services, no longer forwarded through `YateApp`.
>
> **Hard acceptance criteria**: pyright strict 0 diagnostics · pytest all green · no `TYPE_CHECKING` ·
> no `AppProtocol` residue · nobody inside `yate/` except `cli.py` imports `yate.app` · no circular dependencies.
>
> Line numbers are based on the HEAD of the current branch `master`.

---

## 1. Current State and Problems (Evidence)

### 1.1 Current dependency structure

```
editor_core / editor_lsp / editor_syntax / editor_term / logs / paths   ← leaves (no AppProtocol)
        ↑
yate/interfaces.py  ── AppProtocol (88 members, created to break cycles)
        ↑
keymaps / services / actions / editor_view / app_features / diagnostics   ← 18 modules import it
        ↑
yate/app.py (YateApp, 1911 lines, 110 methods) ← assembled by cli.py
```

`AppProtocol` is by design "the full dependency surface of lower-level modules on YateApp". It stays leaf-level via
`TYPE_CHECKING` (`interfaces.py:42-56`) plus string forward references, and is itself
**an indirection layer introduced to work around circular dependencies**.

### 1.2 Problem list

| # | Problem | Evidence |
|---|------|------|
| 1 | **God interface**: 88 members mixing four kinds of concerns — state, services, UI, operations; any module's new requirement gets stuffed in | `interfaces.py:59-308` |
| 2 | **No interface segregation**: 18 modules share the same interface; there is no way to express "who needs what"; each module actually uses only 3–38 of the members | exploration summary (editor_view uses only 38, about 43%) |
| 3 | **app_features reads and writes app private state directly** (rather than "holding an interface") | `explorer.py:43,44,57,68`; `terminal.py:23,34,38,49,53,59,64,70,76-77` |
| 4 | **YateApp has 18 pure forwarding methods** (thin delegation), forcing app.py to grow fat | `app.py:1035-1057` (explorer×8), `1534-1547` (terminal×4), `1423-1438` (completion×4), `1480-1486` (docs×2) |
| 5 | **Reverse writes to app state**: lower-level modules directly mutate higher-level state | `panes.py:172` writes `app.doc_index`; `commands.py:163-191` mutates `config.shell/terminal_height`, `workspace.show_hidden`, `_terminal_visible` |
| 6 | **Dead code / dead references**: assigned but never used | see Appendix A (7 places) |
| 7 | **Eager `__init__` amplifies dependencies**: `from yate.editor_view import theme` fully loads 6 widgets | `editor_view/__init__.py:18-23`; `services/__init__.py:3-5`; `config.py:42` |
| 8 | `TYPE_CHECKING` must be kept in (`interfaces.py`), conflicting with the goal of "eliminating TYPE_CHECKING" | `interfaces.py:42-56`, `tests/test_editor_core.py:17-18` |

**Core judgment**: the root cause of the problem is not "types not being precise enough" — it is that **the dependency direction lost its structure after being uniformly funneled through a single intermediate protocol**.
The correct solution is **interface inversion + splitting by consumer + composition-root wiring**, not continuing to maintain `AppProtocol`.

---

## 2. Goals and Acceptance Criteria

| Goal (user's original wording) | Acceptance criteria |
|---|---|
| ① `AppProtocol` no longer needed | `AppProtocol` hit count in `yate/`, `tests/`, `tools/` = 0; `yate/interfaces.py` deleted |
| ② Modules point to interface implementations; actual operations delegated to implementation instances | Each widget/feature depends only on the narrow Protocol defined in its own module; explorer/terminal Ops implemented by Features |
| ③ Cross-module interaction mechanism is explicit | See §3.4 decision table (direct calls + callbacks + registries; no global bus introduced) |
| ④ Interface segregation, single responsibility | Each protocol's member count ≤ the consumer's actual access set; no cross-domain mixing within a protocol (see §3.5 criteria) |
| ⑤ `AppProtocol` ultimately removed | `interfaces.py` deleted; `__init__.py` docstrings updated in sync |
| ⑥ `app_features` holds typed interfaces | Feature classes receive `XxxHost` / services via constructor injection; no more `app._private` access |
| ⑦ YateApp top-level & loosely coupled | Only `cli.py` inside `yate/` imports `yate.app`; `grep TYPE_CHECKING yate/` = 0; runtime import graph acyclic (guarded by a new architecture test) |
| ⑦ Performance & structure | Protocols are static types with zero runtime overhead; removing the forwarding layer shortens call chains; no new indirection calls |
| ⑦ Extensible / maintainable | New `tests/test_architecture.py` guards against regression; extension API docs updated in sync |

---

## 3. Design Decisions

### 3.1 Three kinds of protocols

| Type | Defined in | Implemented by | Consumer | Examples |
|---|---|---|---|---|
| **Host (host interface)** | inside the consuming component's module | `YateApp` | the component itself | `EditorHost`, `PanesHost`, `StatusBarHost`, `ExtensionHost`, `DiagnosticsHost`, `ExplorerHost`, `TerminalHost` |
| **Ops (operation interface)** | inside the operation provider (`app_features/*`) | Feature classes | UI components | `ExplorerOps` (←`ExplorerTree`), `TerminalOps` (←`TerminalView/Panel`) |
| **Capability interface (role)** | inside the consuming subsystem | `YateApp` | the subsystem | `ActionHost`, `SessionOps`, `VimOps`, `CommandHost` |

Rules:
- Protocol member types may only come from stdlib / textual / leaf packages (`editor_core`, `editor_lsp`, `editor_syntax`, `editor_term`, `logs`, `paths`, `services.workspace`, `services.shell`) / types or protocols defined within the same module.
- **Forbidden**: cross-layer back-references caused by protocols importing each other (see §3.2 rules R3/R4).
- Do not use `Any` to dodge typing; do not use `# type: ignore` to mask protocol mismatches (pyright strict will force YateApp to genuinely satisfy the protocols — this is free compile-time validation).

### 3.2 Dependency rules (hard)

- **R1**: inside `yate/`, no module except `cli.py` may `import yate.app`.
- **R2**: no more "application-wide" protocols; each protocol contains only the members its single consumer actually accesses.
- **R3**: `app_features/*.py` **must not import `editor_view` widgets at module level** (`editor/explorer/panes/terminal/statusbar/commandline/modals/palette`).
  - Reason: widgets import the feature's Ops protocol (`editor_view/explorer.py → app_features/explorer.py`); if a feature imports the widget back, a module-level cycle forms:
    `app_features.terminal → editor_view (package __init__) → editor_view.terminal → app_features.terminal` (which has not yet defined `TerminalOps`) → `ImportError`.
  - When panel/screen/prompt-bar capabilities are needed, use **semantic Host methods** instead (e.g. `show_terminal_panel(height)`, `activate_prompt(...)`).
  - Exceptions (safe and necessary): `app_features/docs.py → editor_view.manual`, `app_features/completion.py → editor_view.completion` (pure functions + popups) — the imported widgets do not depend back on the corresponding feature.
- **R4**: `editor_view` widgets must not import `app_features` **implementation classes**; they may only import its **protocols** (`ExplorerOps`) or data types (`CommandRegistry`).
- **R5**: `services/extensions.py` must not import `editor_view`; `app_features/commands.py` must not import `editor_view` either (otherwise `services.extensions → app_features.commands → editor_view package → statusbar → services.extensions` forms a cycle).
  - Measure: change `commands.py`'s single `from yate.editor_view import theme` (used by the `:theme` command, `commands.py:198-201`) into semantic methods on `CommandHost` (`theme_label()` / `available_themes()` / `set_theme()`).
- **R6**: no use of `TYPE_CHECKING`. All protocol member types must be runtime-importable safely (validated against the whitelist above).

### 3.3 Target structure

```
                        ┌───────────────────────────────┐
                        │  cli.py  →  YateApp (composition root)   │  implements all Host protocols
                        └───────┬───────────┬───────────┘
            creates/injects │                 │ creates/injects
        ┌───────────▼──────┐   ┌──────▼────────────┐
        │ app_features/*    │   │ editor_view/*      │
        │  Feature classes   │◀──│  Widgets (depend on Ops)│
        │  implement Ops protocols     │Ops│  depend on Host protocols     │
        │  depend on Host protocols ───┼──▶│                    │
        └───────────┬───────┘   └──────┬────────────┘
                    │ depend on narrow protocols        │ depend on narrow protocols
        ┌───────────▼─────────┐ ┌──────▼─────────────┐
        │ keymaps / actions    │ │ services/extensions │
        │ diagnostics          │ │（ExtensionHost）    │
        └──────────────────────┘ └─────────────────────┘
```

Typical bidirectional protocol (explorer as the example):

```
YateApp ──implements──▶ ExplorerHost ◀──depends on── ExplorerFeature ──implements──▶ ExplorerOps ◀──depends on── ExplorerTree
   (composition root)         (sessions/services/UI primitives)        (operation implementer)        (operations the widget needs)      (UI)
```

### 3.4 Cross-module interaction: direct calls vs messaging (answering design question ③)

**Conclusion: no general message bus is introduced.** Choose the mechanism by interaction type:

| Interaction type | Scenario | Mechanism | Rationale |
|---|---|---|---|
| 1:1 operation | `ExplorerTree → ExplorerFeature.prompt_new_file` | narrow Protocol, synchronous direct call | type-safe, traceable call chain, zero extra overhead |
| 1:1 query | `StatusBar` reads `doc/lsp/mode_label` | narrow Protocol read-only properties/methods | same as above |
| 1:N broadcast (low frequency) | LSP diagnostics update → all panes redraw; theme switch → global refresh | keep existing callbacks (`LspManager(on_event=...)`, `app.py:230-233`); if new needs arise in the future, use a lightweight `Signal` (callback list, ~20 lines); no bus | subscribers fixed and few |
| UI events | key presses, mouse, `Input.Submitted` | keep Textual messages | framework mechanism |
| Async tasks | shell, completion, LSP notifications, PTY startup | `host.spawn(coro_fn, group=...)` primitive (wrapping `run_worker`) | unified entry point, eliminates never-awaited coroutines |
| Plugin registration | extensions registering commands/actions/keymaps | registries (`ActionRegistry`/`CommandRegistry`/`Keymap.add_binding`) | current state is fine; no change |

**Threshold for introducing a bus** (to be written into code comments/docs): when the scenario "the notifier does not know who is listening" with dynamically added/removed subscribers appears in ≥ 3 places,
re-evaluate `yate/signals.py` (`Signal[T].connect/emit`), keeping same-thread synchronous dispatch.

**Things we will not do**: a global EventBus, string event names, cross-thread message queues (use `spawn` + Textual workers when needed).

### 3.5 Interface segregation vs single responsibility (answering design question ④)

- **Interface segregation (ISP)**: split interfaces by "consumer". The same `YateApp` is depended on by 18 consumers, so there are 18+ narrow protocols;
  protocol members = the consumer's actual access set. Test: "Is this member for this consumer?"
  - Example: `PaneManager` needs only 5 members (`docs/doc_index/mounted/after_pane_focus/focus_explorer`) → `PanesHost`;
    it must not reuse `EditorHost` (13 members) just because it "is also a host".
- **Single responsibility (SRP)**: split modules/classes by "function". Test: "Is there only one reason for this class to change?"
  - `YateApp`: responsible only for **composition and wiring** (creating services/Features/widgets, implementing Host protocols); no explorer/terminal business logic;
  - `ExplorerFeature`: responsible only for explorer operations (prompt flows + filesystem changes + session sync);
  - `PaneManager`: responsible only for the pane tree model;
  - Document sessions (`docs/doc_index/search`) currently remain with `YateApp`, exposed via semantic Host methods
    (`open_document` / `close_documents_under` / `retarget_document`); optionally extract `EditorSession` later (Appendix D).
- How they combine: **ISP determines interface boundaries; SRP determines implementation ownership**. Splitting only interfaces without implementations (= today's AppProtocol) is useless; splitting only implementations without interfaces (= today's private access) also fails the bar.

---

## 4. Interface Inventory (Draft)

> Member lists = minimal current actual access surface; a few "semantic replacements" noted (replacing direct widget/service access with host methods).

### 4.1 `editor_view/` layer

| Module | Protocol | Members (consumer's actual access) | Implementer |
|---|---|---|---|
| `editor.py` | `EditorHost` | `doc`, `lsp`, `search`, `welcome_visible`, `keymap_name`, `completion_popup`, `panes: PaneRegistry`, `request_completion()`, `accept_completion()`, `toggle_terminal()`, `try_window_prefix(event)`, `handle_raw_key(raw)` | YateApp |
| `editor.py` | `PaneRegistry` (local) | `leaf_by_id(id)`, `leaf_for(id)`, `active_view`, `notify_focus(leaf_id)` | PaneManager |
| `panes.py` | `PanesHost(EditorHost)` | inherits EditorHost + `docs`, `doc_index`, `mounted`, `after_pane_focus()`, `focus_explorer()` | YateApp |
| `explorer.py` | (no protocol) | holds `ExplorerOps` (§4.5) | — |
| `statusbar.py` | `StatusBarHost` | `doc`, `lsp`, `extension_loader`, `mode_label()` | YateApp |
| `modals.py` | `HelpHost` | `keymap_name`, `active_keymap`, `commands` | YateApp |
| `commandline.py` | `PromptHost` | `prompt_completions(text, mode)`, `on_prompt_cancel()` | YateApp |
| `palette.py` | `PaletteHost` | `workspace`, `commands`, `actions`, `open_path_later()`, `focus_editor()`, `execute_action()`, `run_command()`, `ui_refresh()` | YateApp |
| `completion.py` | (no protocol) | delete the `yate` constructor parameter (dead reference) | — |
| `terminal.py` | (no protocol) | holds `TerminalOps` (§4.5) | — |
| `manual.py` | (no protocol) | delete the `yate` constructor parameter (dead reference) | — |

Key points:
- `EditorHost.panes` uses a **local** `PaneRegistry` protocol rather than importing `PaneManager` (avoiding an `editor ↔ panes` cycle; `panes.py:36,417` already imports `EditorView`).
- `PanesHost` inherits `EditorHost`: because `PaneManager` creates `EditorView` (`panes.py:417`), its host must satisfy both protocols.
- `editor.py:182`'s `self.yate.screen_stack` switches to Textual's own `self.app.screen_stack` (native widget property).
- `CommandInput` directly holds a `PromptBar` reference (constructor injection), eliminating the detour at `commandline.py:99` that looks up the parent container via `app.prompt_bar`.

### 4.2 `keymaps` / `actions` layer

| Module | Protocol | Members | Implementer |
|---|---|---|---|
| `keymaps/base.py` | `ActionHost` | `buffer`, `doc`, `execute_action(name)`, `insert_char(ch)` | YateApp |
| `keymaps/vim.py` | `VimOps(ActionHost)` | inherited + `message(text, kind)`, `toggle_keymap()`, `command_prompt()`, `find_prompt(forward)`, `goto_prompt()` | YateApp |
| `actions.py` | `SessionOps` | `page()`, `save_document()`, `prompt_open()`, `new_buffer()`, `close_tab()`, `cycle_tab()`, `quit()`, `find_prompt()`, `find_next()`, `replace_prompt()`, `command_prompt()`, `goto_prompt()`, `open_file_palette()`, `open_command_palette()`, `shell_prompt()`, `focus_editor()`, `focus_explorer()`, `toggle_explorer()`, `toggle_keymap()`, `show_manual()`, `show_help()` | YateApp |

Key points:
- `ActionContext(host: ActionHost)`; `ctx.app` renamed to `ctx.host` (semantically accurate; ~40 mechanical replacements).
- `populate(registry, ops: SessionOps)`: session-type action closures capture `ops`; editing-type actions keep using `ctx.host.buffer/doc`.
- `VimKeymap(ops: VimOps)`: `self._ops` injected; inside `vim.py`, `app = ctx.app` → `self._ops`;
  `_enter_insert(app)` becomes `_enter_insert()`. `VscKeymap` unchanged (pure string actions).
- This way `ActionContext` has only 4 members, and `SessionOps`/`VimOps` each mind their own business (ISP).

### 4.3 `services` / `diagnostics`

| Module | Protocol | Members | Implementer |
|---|---|---|---|
| `services/extensions.py` | `ExtensionHost` | `lsp`, `workspace`, `keymaps`, `actions`, `commands`, `buffer`, `doc`, `message()`, `run_shell_command()`, `open_path()`, `save_document()` | YateApp |
| `diagnostics.py` | `DiagnosticsHost` | `config`, `ext_dirs`, `ext_files`, `extension_loader`, `lsp` | YateApp |

Key points:
- Prerequisite fix (R5): `app_features/commands.py` drops the `editor_view.theme` import, which is what allows `ExtensionHost` to safely reference `CommandRegistry`.
- `ExtensionAPI.app` escape hatch: **keep the name** (extension ecosystem compatibility); the type annotation becomes `ExtensionHost`;
  update 4 doc locations in sync: `yate/docs/extensions.en.md:175`, `extensions.zh.md:163`, `resources/manual.en.md:1088`, `manual.zh.md:989`.
- `LspExtensionBridge` needs only `lsp`; it can be narrowed to receive just an `LspManager` (no longer the whole host).

### 4.4 `app_features/` layer (converted to Feature classes)

| Feature | Provides Ops | Requires Host | Injected services |
|---|---|---|---|
| `ExplorerFeature` | `ExplorerOps` (9 members, see below) | `ExplorerHost` | `Workspace` |
| `TerminalFeature` | `TerminalOps` (`toggle_terminal()`, `open_terminal()`) | `TerminalHost` | — |
| `CompletionController` | (no Ops; called indirectly via `EditorHost`) | `CompletionHost` | — |
| `DocsFeature` | (no Ops; called indirectly via `CommandHost`) | `DocsHost` | — |
| `CommandFeature` / `register_commands` | `CommandRegistry` (already exists) | `CommandHost` | — |

**`ExplorerOps`** (defined in `app_features/explorer.py`, held by `ExplorerTree`):

```python
class ExplorerOps(Protocol):
    """Explorer facade used by ExplorerTree (implemented by ExplorerFeature)."""
    @property
    def workspace(self) -> Workspace: ...          # tree building / hidden-files toggle
    def message(self, text: str, kind: str = "info") -> None: ...
    def open_path_later(self, path: Path) -> None: ...
    def focus_editor(self) -> None: ...
    def try_window_prefix(self, event: Key) -> bool: ...
    def prompt_new_file(self, directory: Optional[Path]) -> None: ...
    def prompt_new_dir(self, directory: Optional[Path]) -> None: ...
    def prompt_rename(self, path: Optional[Path]) -> None: ...
    def prompt_delete(self, path: Optional[Path]) -> None: ...
```

**`ExplorerHost`** (implemented by `YateApp`, with semantic replacements, avoiding widget imports):

```python
class ExplorerHost(Protocol):
    lsp: LspManager
    def message(self, text: str, kind: str = "info") -> None: ...
    def open_document(self, path: Path) -> Optional[Document]: ...      # was _open_document_path
    def refresh_explorer(self) -> None: ...                             # was explorer_tree.refresh_tree()
    def activate_prompt(self, mode: str, *, placeholder: str = "",
                        initial: str = "") -> bool: ...                 # was prompt_bar.activate
    def close_documents_under(self, path: Path) -> int: ...             # was explorer.py:135-158
    def retarget_document(self, old: Path, new: Path) -> None: ...     # was explorer.py:114-116
    def spawn(self, work: Callable[[], Awaitable[None]], *, group: str,
              exclusive: bool = False, exit_on_error: bool = True) -> None: ...
```

**`TerminalHost`** (semantic panel control, avoiding feature → widget cycles):

```python
class TerminalHost(Protocol):
    @property
    def terminal_height(self) -> int: ...
    @property
    def shell_command(self) -> str: ...
    @property
    def terminal_factory(self) -> Optional[Callable[..., object]]: ...  # test injection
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

**`CompletionHost`**: `completion_popup`, `mounted`, `editor_view`, `doc`, `docs`, `workspace`, `lsp`,
`keymap_name`, `keymaps`, `screen_stack`, `message()`, `ui_refresh()`, `spawn()` (13 members).
(`EditorView`/`CompletionPopup` types can be imported safely; see R3 exception: neither depends back on the completion feature.)

**`DocsHost`**: `mounted`, `screen`, `push_overlay(screen, callback=None)` (was `_push_overlay`; recommend making it public).

**`CommandHost(SessionOps)`**: inherits action capabilities + semantic access to `config` (see R5), `workspace`,
`open_path_later()`, `new_buffer()`, `show_welcome()`, `set_filetype()`, `select_keymap()`, `set_theme()`,
`theme_label()`, `available_themes()`, `refresh_explorer()`, `toggle_explorer()`, `open_terminal()`,
`close_terminal()`, `show_diagnostics()`, `install_font()`, `terminal_height`, etc.

### 4.5 Protocol panorama (20 protocols replacing one 88-member protocol)

| # | Protocol | Defined in | Member count | Implementer |
|---|---|---|---|---|
| 1 | `EditorHost` | `editor_view/editor.py` | 12 | YateApp |
| 2 | `PaneRegistry` | `editor_view/editor.py` | 4 | PaneManager |
| 3 | `PanesHost` | `editor_view/panes.py` | inherited+5 | YateApp |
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
| 14 | `CommandHost` | `app_features/commands.py` | inherited+~20 | YateApp |
| 15 | `ActionHost` | `keymaps/base.py` | 4 | YateApp |
| 16 | `VimOps` | `keymaps/vim.py` | inherited+5 | YateApp |
| 17 | `SessionOps` | `actions.py` | 21 | YateApp |
| 18 | `ExtensionHost` | `services/extensions.py` | 11 | YateApp |
| 19 | `DiagnosticsHost` | `diagnostics.py` | 5 | YateApp |
| 20 | `TaskSpawner` (reusable) | `yate/app_features/_protocols.py` (new, or inlined into each Host) | 1 | YateApp |

> Note: member counts are all the **consumer's actual access set**; no "reservations". The same member (e.g. `message`) appearing in multiple protocols is **correct** —
> under structural subtyping there is no need for a shared base interface; the repetition precisely reflects each consumer's independent needs.

---

## 5. Implementation Steps (each stage independently acceptable)

> Principle: **define interfaces and let them coexist first, migrate implementations next, delete last**. Run the gates (§7.1) at the end of every Stage.

### Stage 0 — Cleanup (no behavior change)

| Item | Location | Action |
|---|---|---|
| Dead methods | `app.py:1041-1042` `_explorer_prompt_new`, `app.py:1546-1547` `_spawn_terminal` | delete |
| Dead references | `completion.py:92-94` (`CompletionPopup.yate`) | delete parameter; `app.py:1790` becomes `CompletionPopup(id=...)` |
| Dead references | `manual.py:232-234` (`MarkdownDocScreen.yate`) | delete parameter; sync the call site at `docs.py:30` |
| Dead references | `commandline.py:190` (`PromptBar.yate`), `modals.py:46` (`_OverlayScreen.yate`), `terminal.py:342` (`TerminalPanel.yate`) | keep parameters (needed for forwarding), delete unused fields; or fold into Stage 1/2 |
| Docstrings | `app_features/__init__.py:4` etc. | leave for now; unified in Stage 4 |

Verification: pyright strict 0 diagnostics + pytest (including `test_changelog_view.py`) + smoke launch.

### Stage 1 — Protocolize `editor_view` (AppProtocol still exists but no longer referenced)

In dependency order, easiest first:

1. `statusbar.py`: define `StatusBarHost`, replace annotations (`statusbar.py:31`).
2. `modals.py`: define `HelpHost`; remove `yate` parameters from `OutputScreen`/`_OverlayScreen`; `HelpScreen` explicitly receives a host.
3. `completion.py`: already done (Stage 0).
4. `commandline.py`: define `PromptHost`; `PromptBar(host)`, `CommandInput(bar, host)` (eliminating the `app.prompt_bar` lookup).
5. `panes.py`: define `PanesHost(EditorHost)`; `PaneManager(app: PanesHost, doc)` (`panes.py:74`).
6. `editor.py`: define `EditorHost` + `PaneRegistry`; `EditorView(host: EditorHost, *, leaf_id)`; `screen_stack` uses the widget's own property.
7. `palette.py`: define `PaletteHost`; `PaletteScreen(host, mode)`.
8. `explorer.py`: define `ExplorerOps` (in `app_features/explorer.py`, implemented by YateApp for now); `ExplorerTree(ops)`.
9. `terminal.py`: define `TerminalOps` (in `app_features/terminal.py`, implemented by YateApp for now); `TerminalView(ops)`, `TerminalPanel(ops)`.

Verification: `grep AppProtocol` leaves only `interfaces.py` itself; pyright/pytest/smoke all green.

### Stage 2 — Convert `app_features` to classes (implementation migration)

1. `explorer.py` → `ExplorerFeature(host: ExplorerHost, workspace: Workspace)`, internally holding `_target`/`_is_dir` (was `app._explorer_target/_explorer_is_dir`); `apply_delete`'s session logic calls `host.close_documents_under()`, rename calls `host.retarget_document()`.
2. `terminal.py` → `TerminalFeature(host: TerminalHost)`, internally holding `_visible`/`_starting` (was `app._terminal_visible/_terminal_starting`).
3. `completion.py` → `CompletionController(host: CompletionHost)` (class already exists; change constructor parameters and access paths).
4. `docs.py` → `DocsFeature(host: DocsHost)`.
5. `commands.py` → `register_commands(host: CommandHost)` + drop the `theme` import (R5).
6. `app.py`:
   - create the 5 Feature instances and inject them into widgets (`ExplorerTree(self.explorer_feature, ...)` etc.);
   - delete the 18 forwarding methods (§1.2 item 4);
   - the `on_input_submitted` dispatch table (`app.py:1131-1183`) calls `self.explorer_feature.*`;
   - private state such as `_terminal_factory`/`_explorer_target` moves into Features (test injection points updated in sync).
7. Test updates: `test_app_textual.py` (terminal factory injection), `test_changelog_view.py` (`_push_overlay` → `push_overlay`), `test_panes.py` (`FakeApp` keeps duck typing; `type: ignore` adjusted per pyright feedback).

Verification: pyright/pytest/smoke; focus regression on explorer create/rename/delete, terminal open/close and restart, `:set terminal_height`.

### Stage 3 — `keymaps` / `actions` / `services` / `diagnostics`

1. `keymaps/base.py`: define `ActionHost`; `ActionContext(host)`; `ctx.app` → `ctx.host`.
2. `actions.py`: define `SessionOps`; `populate(registry, ops)`; session actions switch to closures capturing `ops`.
3. `keymaps/vim.py`: define `VimOps(ActionHost)`; `VimKeymap(ops)`; `ctx.app.*` → `self._ops.*`.
4. `services/extensions.py`: define `ExtensionHost`; `ExtensionAPI(host)`; `api.app` keeps its name, type becomes `ExtensionHost`; sync 4 doc locations.
5. `diagnostics.py`: define `DiagnosticsHost`.

Verification: pyright/pytest; extension loading smoke (`--ext`, `~/.yate/extensions`); vim mode smoke (i/esc/:/search/counts).

### Stage 4 — Delete `AppProtocol` (endgame)

1. Confirm `grep -rn "AppProtocol" yate/ tests/ tools/` = 0.
2. Delete `yate/interfaces.py`.
3. Clean up outdated descriptions in docstrings/comments (`app_features/__init__.py`; the "Extracted YateApp collaborator" comments in each module optionally updated).
4. Optional (recommended, non-blocking): clear the `TYPE_CHECKING` in `tests/test_editor_core.py:17-18` (that test's `from yate.app import YateApp` is used only in type annotations; change to `Any`/remove or keep; goal is 0 occurrences of TYPE_CHECKING).
5. Optional (recommended): change `config.py:42`'s `from yate.editor_view import theme` to a lazy in-function import (lets `config` return to leaf status, reducing UI package loading on the `--diag`/CLI paths).
6. Optional: change `editor_view/__init__.py`'s eager re-exports to PEP 562 lazy `__getattr__` (reducing cascading loads on submodule import; assess the impact on `from yate.editor_view import theme`).

Verification: full gates + architecture test + smoke + `python -m yate --diag`.

### Stage 5 — Verification and regression guards

1. Add `tests/test_architecture.py` (§7.2).
2. A dependency graph script/test confirms no cycles and no forbidden imports.
3. Smoke 8 scenarios (§7.3).
4. Update `CHANGELOG.md` / `CHANGELOG.zh.md` (architecture refactoring entry; extension API doc change notes).

---

## 6. Risks and Mitigations

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Protocol members mismatch `YateApp` signatures (pyright strict errors) | high (expected) | low | This is a **feature**: compile-time enforcement that implementations match interfaces; fix one by one per pyright errors |
| New module-level import cycles (feature ↔ widget) | medium | high | obey R3/R4; run the architecture test after every Stage; if necessary, replace type imports with semantic Host methods |
| Test `FakeApp` no longer satisfies protocols (pyright checks tests) | medium | medium | tests use `cast(Any, fake)` or update fake members; `test_panes.py`'s `type: ignore` is already the status quo |
| Behavior regression (terminal/explorer prompt-flow state migration) | medium | medium | before Stage 2, first add 2–3 unit tests for `ExplorerFeature`/`TerminalFeature` (with fake hosts), then migrate |
| Extension API compatibility (`api.app`) | low | medium | keep the name; document the type change; record in CHANGELOG |
| Deep decoupling (`doc_index` writes, `docs` replacement) has a large migration blast radius | medium | medium | Stage 2 wraps them with semantic Host methods; `EditorSession` extraction goes to Appendix D (optional, not on the main line) |
| Performance regression | low | low | protocols have zero runtime overhead; removing the forwarding layer actually shortens the chain; no bus/extra objects introduced |

---

## 7. Verification

### 7.1 Per-stage gates

```powershell
python -m pyright yate/ tests/ tools/     # expect 0 errors / 0 warnings
python -m pytest tests/ -q                # expect all green
python -m yate --diag                     # expect a normal report output
python -m yate --version                  # CLI smoke
```

Static checks (target state):

```powershell
Select-String -Path yate\**\*.py -Pattern "AppProtocol"    # expect 0
Select-String -Path yate\**\*.py -Pattern "TYPE_CHECKING"  # expect 0
Select-String -Path yate\**\*.py -Pattern "from yate\.app|import yate\.app"  # expect only cli.py
```

### 7.2 New architecture test (draft: `tests/test_architecture.py`)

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
    """app_features must not import editor_view widgets (R3)."""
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

Optional advanced: build the `yate.*` module dependency graph with AST and do a DFS cycle check (treating package `__init__` as nodes, allowing the known
`editor_view/__init__ → widgets` edges); fail on any detected cycle.

### 7.3 Manual smoke checklist (Stage 5)

1. Launch with an empty buffer, `yate <file>`, `yate <dir>`.
2. Explorer: `a` new file, `A` new directory, `r` rename, `d` delete (verify tab cleanup + LSP didClose).
3. Terminal: `` Ctrl+` `` toggle, key-press restart after shell exit, `:set terminal_height=20`.
4. Completion: Ctrl+Space manual trigger, input trigger, Esc to close.
5. Vim mode: `i`/`Esc`/`:`/`/`/`Ctrl+w` window prefix.
6. Commands: `:w`, `:q`, `:set theme=...`, `:theme`, `:files`, `:diagnostics`.
7. Extensions: `yate --ext ...`, `~/.yate/extensions` auto-load (verify `api.app` works).
8. `yate --diag` / `--version` / `--changelog zh`.

---

## 8. Implementation Order Overview

```
Stage 0 cleanup dead code/dead references ──────────────────┐
Stage 1 protocolize editor_view (9 files)────────┤ each stage: pyright + pytest + smoke
Stage 2 classify app_features + slim app.py ────┤
Stage 3 keymaps/actions/services/diagnostics┤
Stage 4 delete AppProtocol / interfaces.py ───┘
Stage 5 architecture test + smoke + CHANGELOG
```

**Commit advice**: one (or a few) independent commit per Stage, messages following the existing style;
Stage 2's explorer/terminal can be split into two commits to ease `git bisect`.

---

## Appendix

### A. Dead code / dead reference list (all deleted)

| Location | Content | Action |
|---|---|---|
| `app.py:1041-1042` | `_explorer_prompt_new` (no callers) | delete |
| `app.py:1546-1547` | `_spawn_terminal` (no callers) | delete |
| `editor_view/completion.py:92-94` | `CompletionPopup.yate` (assigned but never used) | delete parameter + call site |
| `editor_view/manual.py:232-234` | `MarkdownDocScreen.yate` (never used) | delete parameter + `docs.py:30` |
| `editor_view/commandline.py:190` | `PromptBar.yate` (never used; parameter still needs forwarding) | delete field |
| `editor_view/modals.py:46` | `_OverlayScreen.yate` (never used) | deleted with the `HelpHost` rework in Stage 1 |
| `editor_view/terminal.py:342` | `TerminalPanel.yate` (never used; parameter needs passing to the view) | Stage 2 parameter renamed to ops injection |

### B. Test impact list

| Test | Impact | Action |
|---|---|---|
| `tests/test_panes.py:26` `FakeApp` | structural match to `PanesHost` | keep duck typing; adjust `type: ignore` per pyright |
| `tests/test_changelog_view.py:31` `_FakeApp` | `DocsHost.push_overlay` renamed | sync method name |
| `tests/test_app_textual.py:2425` | `_terminal_factory` injection point | change to `app.terminal_feature` or a host getter |
| `tests/test_extensions.py:16` `_FakeApp` | `ExtensionAPI(host)` construction | `cast(Any, ...)` can stay as is |
| `tests/test_diagnostics.py:25` `_build_app` | real `YateApp`; no impact | watch whether `DiagnosticsHost` introduces import changes |
| `tests/test_editor_core.py:17-18` | `TYPE_CHECKING` imports `YateApp` | clean up in Stage 4 |

### C. Documentation update list

- `yate/docs/extensions.en.md:175`, `yate/docs/extensions.zh.md:163`: `api.app` type description (`YateApp` → extension host interface).
- `yate/resources/manual.en.md:1088`, `yate/resources/manual.zh.md:989`: sync.
- `CHANGELOG.md` / `CHANGELOG.zh.md`: new entry "Architecture refactoring: split and remove AppProtocol".
- `yate/app_features/__init__.py` docstring (`:4` mentions YateApp) and the "Extracted from YateApp" comments in each module: update wording in Stage 4.

### D. Follow-up optional deepening (implementation record)

1. ✅ **`config.py` decoupled from `editor_view.theme`**: changed to a lazy import inside `load_config()`, returning `config` to leaf status.
   (**2026-09-28 verification note**: after N30 this was replaced with a more thorough approach — `load_config` gained keyword-only
   `register_theme` / `load_theme_paths` callback parameters, injected by L4 `cli.py`; `config.py` is now listed in
   `tests/test_architecture.py`'s `UI_FREE_FILES` guard surface; see master plan README §11.)
2. ✅ **`editor_view/__init__.py` made lazy**: removed eager widget re-exports (confirmed no users),
   so `import yate.editor_view` no longer loads the widget stack.
3. ✅ **`services/__init__.py` made lazy**: removed unused re-exports,
   so `from yate.services import fonts` no longer drags in the extension / workspace stack.
4. ✅ **Terminal panel protocol narrowed**: `TerminalPanelOps` (6 methods) replaces the app's 6 panel proxy methods,
   cutting `app.py` by 38 lines (2042 → 2004).
5. ⏳ **`EditorSession`** (`yate/services/session.py`): (2026-09-28 verification: `EditorSession` has landed as
   `yate/session.py`, a different path from the originally envisioned `yate/services/session.py`; `docs` / `doc_index` /
   `search` and `close_under` / `retarget` all live there, and the pane tree model (Plan G) is in the same module.)
   Extract `docs`/`doc_index`/`search` and session operations,
   leaving `YateApp` as composition root only; the logic of `close_documents_under`/`retarget_document` moves in
   (major change, not yet implemented).
6. ⏳ **Final retirement of the extension API's `api.app`**: if breaking changes are allowed in the future, replace it with fine-grained accessors
   (`api.buffer/doc/...`) and delete the all-purpose facade (not yet implemented).
