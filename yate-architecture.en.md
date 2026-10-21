# yate Architecture Overview

> Based on a review of the current code (`yate/` package, a Textual terminal editor).

> Related documentation: `textual-framework-hooks.md` (framework hook details).

## 1. Layered Structure and Ownership Relationships

The dependency direction is strictly one-way: **cli → app → editor → various submodules**, with the UI-independent kernel

(editor_core, editor_lsp, editor_syntax, editor_term, keyproto,

editor_sprites, session, registries, services) sitting at the end of the dependency chain.

### 1.1 Layered Dependency Diagram

```mermaid

flowchart LR

    subgraph L4["L4 · 外壳"]

        CLI["cli.py<br/>(唯一入口)"]

        APP["app.py::YateApp"]

    end

    subgraph L3["L3 · 调度"]

        ED["editor.py::Editor"]

        ACT["actions.py / commands.py<br/>内置表"]

        FLOWS["flows/*<br/>(completion/document/window/<br/>prompt/shell/overlay/mouse<br/>+ lsp_sync/prompt_completion)"]

    end

    subgraph L2["L2 · 组件 (editor_view/)"]

        EV["EditorView / panes.py<br/>chrome / statusbar / commandline<br/>explorer / palette / modals<br/>diffview / diff_pane / manual<br/>terminal / completion / screensaver<br/>highlighting / welcome / scrollbars<br/>theme(hub) / themes / cells<br/>theme_files / icons"]

    end

    subgraph L1["L1 · 会话与模型"]

        SES["session.py<br/>(EditorSession + 窗格树<br/>Leaf/Split/ViewState)"]

        REG["registries.py<br/>(ActionRegistry/<br/>CommandRegistry)"]

        KMREG["keymaps/registry.py<br/>(KeymapSet)"]

    end

    subgraph L0["L0 · 叶子 (无 UI)"]

        CORE["editor_core/"]

        LSP["editor_lsp/"]

        SYN["editor_syntax/"]

        TERM["editor_term/"]

        KP["keyproto/"]

        SPR["editor_sprites/"]

        SRV["services/*"]

        MISC["logs / paths / config<br/>yaterc / yaterc_options<br/>keymaps/base|vim|vsc"]

    end

    CLI --> APP

    APP --> ED

    APP --> ACT

    ED --> FLOWS

    ED --> L2

    ED --> SES

    ED --> REG

    ED --> KMREG

    FLOWS --> L2

    SES --> CORE

    ED --> LSP

    ED --> SYN

    ED --> TERM

    ED --> KP

    ED --> SPR

    ED --> SRV

    ED --> MISC

    classDef l4 fill:#ffe0b2,color:#e65100

    classDef l3 fill:#bbdefb,color:#0d47a1

    classDef l2 fill:#c8e6c9,color:#1a5e20

    classDef l1 fill:#fff9c4,color:#f57f17

    classDef l0 fill:#f5f5f5,color:#424242

    class CLI,APP l4

    class ED,ACT,FLOWS l3

    class EV l2

    class SES,REG,KMREG l1

    class CORE,LSP,SYN,TERM,KP,SPR,SRV,MISC l0

```

### 1.2 Resources and Entry Points

- **Entry point** `yate/__main__.py` → `yate/cli.py::main()`: parses arguments, installs crash/trace logs, loads `yaterc` and the theme directory, lazily imports the TUI, then constructs `YateApp.run()`; `--diag` takes the headless diagnostic path (`yate/diagnostics.py`).

- **Shell CSS**: no longer inlined in `app.py`, but packaged as the resource `yate/resources/app.tcss` (`YateApp.CSS = paths.load_tcss("app.tcss")`, see `app.py:82-83`; the file header comment states "selector ids are frozen by R9"); changing an id must be synced to that `.tcss`.

- **L4 resources**: `yate/resources/` (`app.tcss` shell CSS, fonts, manual/changelog docs, theme examples).

### 1.3 Editor Ownership Relationships

`yate/editor.py::Editor` is the L3 hub, holding the following objects (assembled by the four factory constructors `_build_models` / `_build_widgets` / `_build_pane_stack` / `_build_key_ui` in `editor.py:82-328`):

```mermaid

flowchart TB

    ED["Editor"]

    subgraph MODELS["模型 / 服务 (L1/L0)"]

        SES["session: EditorSession"]

        WS["workspace: Workspace"]

        LSP["lsp: LspManager"]

        KM["keymaps: KeymapSet"]

        AR["actions: ActionRegistry"]

        CR["commands: CommandRegistry"]

        EVH["events: EventHub"]

    end

    subgraph FLOWS["流程编排 (L3 flows/)"]

        COM["completion: CompletionFlows"]

        DOC["document_flows: DocumentFlows"]

        WIN["window_flows: WindowFlows"]

        PRM["prompt_flows: PromptFlows"]

        SHL["shell: ShellFlows"]

        OVL["overlays: OverlayFlows"]

        EXT["extension_flows: ExtensionFlows"]

        MS["mouse_flows: MouseFlows"]

        LS["lsp_sync: LspSync"]

    end

    subgraph WIDGETS["UI 组件 (L2 editor_view/)"]

        PB["prompt_bar: PromptBar"]

        TB["tabbar: TabBar"]

        CRB["breadcrumbs: Breadcrumbs"]

        CP["completion_popup: CompletionPopup"]

        TP["terminal_panel: TerminalPanel"]

        ET["explorer_tree: ExplorerTree"]

        SB["status_bar: StatusBar"]

        PM["panes: PaneManager"]

    end

    ED --> MODELS

    ED --> FLOWS

    ED --> WIDGETS

    classDef ed fill:#bbdefb,color:#0d47a1

    class ED ed

```

- **Shell** `yate/app.py::YateApp` (a Textual `App` subclass): deliberately thin, only responsible for the theme bridge, CSS (loading `app.tcss`), lifecycle (compose/on_mount/on_unmount), driver selection (`get_driver_class`: switches to `keyproto`'s key-chord driver on Windows), idle detection (`on_event` marks `IdleTracker`, `poll_idle` triggers the screensaver), and fallback key forwarding. At construction it creates `Editor` and runs `populate(self.editor.actions, self.editor)` / `register_commands(self.editor.commands, self.editor)` to inject the built-in tables (R7 rule: table modules import editor, editor must not import them in reverse).

- **Architecture guard**: `tests/test_architecture.py` enforces the above layering at the test layer (verified on 2026-10-14, **all 31 cases passed**, guarding R1–R14 + naming/T1/T2 + callback aliases/absolute imports/file-size constraints; R14 guards that extension machinery lives only in the `services/extensions/` subpackage, and plugins import only from the facade).

## 2. Top-Level Module Responsibilities

| Module | Responsibility | Key classes/functions |
| --- | --- | --- |
| `editor_core/` | UI-independent editing kernel | `buffer.py::TextBuffer`, `document.py::Document`, `search.py::SearchEngine`, `diff.py` (line/character diff and three-way merge, pure `difflib`), `indentation.py` (language indentation and bracket-pair rules), `textobjects.py` (stateless scanning of vim motions and text objects), `words.py` (word-movement primitives, stateless column computation for vim `w`/`b`/`e`) |
| `session.py` | Document session model (tabs/active document/search) + **pane tree model** `Leaf` / `Split` / `ViewState` and pure tree operations, independent of UI | `EditorSession`, `find_leaf` / `replace_node` / `remove_node` / `leaves` / `find_axis_split` |
| `registries.py` | Leaf module, two pure container registries | `ActionRegistry`, `CommandRegistry` |
| `actions.py` | Built-in action table | `populate()` (closure binding a concrete Editor instance) |
| `commands.py` | Built-in ex command table | `register_commands()` |
| `config.py` | yaterc (Python script-style configuration) loading | `YateConfig`, supports `register_theme` injection, `language_servers` declaration |
| `flows/completion_flows.py` / `flows/prompt_completion.py` | Completion controller and prompt completion | `completion_flows.py::CompletionFlows` (i.e. the `Editor.completion` type) |
| `keymaps/` | Pluggable keymap schemes | `base.py::Keymap/ActionContext`, `registry.py::KeymapSet`, `vsc.py`, `vim.py` |
| `editor_term/` | Built-in terminal: VT100/xterm emulator + cross-platform PTY | `emulator.py` (on 2026-10-08, `palette.py` color palette and `keys.py` key mapping were extracted), `pty_proc.py`, `shells.py` |
| `editor_lsp/` | UI-independent LSP client and manager | `client.py::LspClient`, `manager.py::LspManager` (didOpen/didChange/didSave/didClose, completion, diagnostics), `parsing.py` (wire-format parsing), `protocol.py` |
| `editor_syntax/` | Syntax highlighting, routed by file type | `engine.py` → tree-sitter backend (`ts_backend/`) or regex backend (`regex_backend.py`), language registry at package top-level `langdefs.py`, `.scm` query files |
| `keyproto/` | Key-chord model and Windows key-input driver (L0 leaf package, verified 2026-09-28) | `chords.py::KeyChord` + VK/modifier-bit constants, `aliases.py` (chord → Textual key name / → C0 byte), `legacy.py::event_to_raw` / `textual_key_to_raw`, `frames.py` (Windows Terminal `win32-input-mode` key-frame decoding), `driver_windows.py::YateWindowsDriver` |
| `editor_sprites/` | Screensaver sprite subsystem (L0 leaf package: pure data + pure rendering, no Textual/rich/IO, verified 2026-09-28) | `characters.py` (frame/palette registry for 27 characters, `character_names` / `get_character` / `shuffle_order`), `render.py::render_rows` / `walk_x`, `chars/` (24 character bitmap modules + shared `_shared.py`) |
| `services/` | Platform services | `extensions/` subpackage (extension-system machinery: R14 facade `__init__` re-exports frozen plugin import paths + `api.py` (`ExtensionAPI`/`ExtensionContext` and A13 rollback scope) + `bridges.py` (ten `api.*` bridges + `StatusSegment`) + `loader.py` (discovery/loading/rollback driver/teardown) + `lua/` subpackage (lupa Lua bridge)), `events.py` (`EditorEvent` / `EventHub` extension event hub, injected by Editor at construction), `workspace.py`, `fonts.py`, `user_setup.py`, `trust.py` (workspace trust gate), `shell.py`, `clipboard.py` (safe wrapper with pyperclip fallback), `idle_tracker.py::IdleTracker` (screensaver idle marking, no timer/thread) |
| `flows/*` (`*_flows.py` + `lsp_sync.py`) | Flow modules extracted from `editor.py` (`yate/flows/` subpackage; constructed by `Editor`, never importing the UI layer in reverse) | `document_flows.py::DocumentFlows`, `window_flows.py::WindowFlows`, `prompt_flows.py::PromptFlows`, `shell_flows.py::ShellFlows`, `extension_flows.py::ExtensionFlows` (extension loading + `:trust` trust confirmation + yaterc `language_servers` registration), `overlay_flows.py::OverlayFlows` (palette / help / manual / diff push screens), `mouse_flows.py::MouseFlows`, `completion_flows.py::CompletionFlows`, `prompt_completion.py::prompt_completions`, `lsp_sync.py::LspSync` |
| `extensions/` (top-level, distinct from the `services/extensions/` machinery subpackage) | Built-in extension examples | `python_lsp.py` (built-in Python LSP extension) + 7 `*.py.example` examples (batch / diff / example_ext / fsharp / git / ini / yatesh syntax) + `lua.example` and Lua API library `_yate.lua` (`require("yate")`) plus IDE lint definition `_yate.d.lua`; C# and similar language highlighting belong to the **built-in** syntax layer (`editor_syntax/ts_backend/queries/csharp.scm` etc.), not this directory |
| Others | `logs.py` (crash/tracing), `paths.py::load_tcss` (packaged-resource reading), `diagnostics.py`, `dist_meta.py` (parses its own Requires-Dist, shared by `--diag` and the PyInstaller spec), `resources/` (**`app.tcss` shell CSS**, fonts, manual/changelog docs, theme examples) | |

## 3. editor_view/ Composition (Textual UI Layer)

| File | Responsibility |
| --- | --- |
| `editor.py::EditorView` | Main editing surface: Rich rendering, syntax highlighting, selection/search overlays (highlighting and welcome page split into `highlighting.py` / `welcome.py`) |
| `panes.py::PaneManager/PaneHost` | Editing-area pane management |
| `chrome.py` | TabBar / Breadcrumbs |
| `statusbar.py::StatusBar` | Status bar (includes extension status-segment pull-and-render, see §6) |
| `commandline.py::PromptBar` | Bottom command line / prompt bar |
| `explorer.py::ExplorerTree` | Side file explorer |
| `palette.py::PaletteScreen` | quick-open / command palette |
| `modals.py` | Help / Output overlays |
| `diffview.py::DiffScreen` / `diff_pane.py::DiffPane` | Two-way / three-way diff view (screen side in `diffview.py`, each side's pane in `diff_pane.py`; `DEFAULT_CSS = load_tcss("diff-view.tcss")`, pushed in by `overlay_flows.py::OverlayFlows.open_diff`) |
| `manual.py::MarkdownDocScreen` | Help manual / changelog viewer (references `$doc-hit-*` CSS variables) |
| `terminal.py::TerminalPanel` | Built-in terminal panel |
| `completion.py::CompletionPopup` | Completion popup layer |
| `screensaver.py::ScreensaverScreen` | Full-screen screensaver (`ModalScreen`, sprite-queue scheduling and self-dismissal; does not contain sprite data itself) |
| `scrollbars.py` | Slim scrollbars injected per widget instance (`apply_slim_scrollbars(widget)`) |
| `theme.py` | Theme broadcast hub + facade re-export (theme data/validation/Textual bridge in `themes.py`, character geometry in `cells.py`, custom theme-file loading in `theme_files.py`; historical import surface unchanged) |

> `keys.py` no longer exists: the Textual key-name → raw-byte translation was verified on 2026-09-28 to have been migrated to the L0 leaf package `yate/keyproto/legacy.py` (`event_to_raw` / `textual_key_to_raw`).

| `icons.py` | Nerd Font glyphs |

## 4. Event Flow: Keystroke → Action → Command

```mermaid

sequenceDiagram

    participant W as 焦点 widget

    participant A as YateApp.on_key

    participant E as Editor.handle_key

    participant KP as keyproto/legacy<br/>event_to_raw

    participant KM as keymaps.active<br/>handle_key

    participant AR as ActionRegistry

    participant CR as CommandRegistry



    W->>A: 未消费的键

    A->>E: event (Key)

    Note over E: 按序短路检查：<br/>1. 模态框<br/>2. 手动补全 ctrl+space<br/>3. terminal 切换<br/>4. 补全弹窗按键<br/>5. vim ctrl+w 前缀<br/>6. alt+shift+p 命令面板<br/>7. prompt_bar 激活 → return False<br/>8. 全局 chord (alt+shift+s / ctrl+shift+e / ctrl+1 / ctrl+p)<br/>9. explorer_focused → return False

    alt 被分支消费

        E-->>A: True (R10: 不再冒泡)

    else 落到键位方案

        E->>KP: event_to_raw(key, char)

        KP-->>E: raw 字节

        E->>KM: handle_key(ActionContext, raw)

        alt 键位绑定到动作名

            KM->>AR: Editor.execute_action(name)

            AR-->>E: True/False

        else 未绑定 / 退格等

            KM-->>E: False

        end

        E-->>A: handled

    end

    Note over CR: ":命令" 路径不走按键分派：<br/>prompt_bar 提交 → Editor.run_command(text) → CommandRegistry

```

`Editor.handle_key` (`editor.py:590-694`) actual dispatch order and short-circuit points:

| # | Line | Branch | When hit |
| --- | --- | --- | --- |
| 1 | `editor.py:602-603` | Modal screen (`has_modal_screen()`) | `return False`; input belongs to the modal screen |
| 2 | `editor.py:624-628` | Manual completion (`ctrl+space` / `ctrl+@`) | `completion.request(manual=True)` |
| 3 | `editor.py:629-631` | Terminal toggle (`TOGGLE_KEYS`) | `terminal_panel.toggle()` |
| 4 | `editor.py:638-651` | Completion popup (`tab`/`enter`/`up`/`down`/`escape`) | Accept candidate / move up-down / close |
| 5 | `editor.py:654-655` | vim `ctrl+w` window prefix | `window_flows.try_window_prefix` |
| 6 | `editor.py:660-662` | `alt+shift+p` | `overlays.open_command_palette()` |
| 7 | `editor.py:663-666` | `prompt_bar.active_mode` | **Early `return False`**: does not hijack keys while entering `:command` |
| 8 | `editor.py:671-684` | Global chord (`alt+shift+s` screensaver, `ctrl+shift+e` sidebar, `ctrl+1`, `ctrl+p`) | Each executes its action |
| 9 | `editor.py:685-686` | `explorer_focused()` | `return False`: sidebar consumes the key itself |
| 10 | `editor.py:687-694` | `event_to_raw()` → `handle_raw_key()` | Enters the active keymap scheme (see sequence diagram above) |

- The two registries are populated once in `YateApp.__init__` via `populate` / `register_commands`; extensions may append via `ExtensionAPI`.

- Keymap schemes are pluggable: `base`/`vsc`/`vim` under `keymaps/`, with `KeymapSet` managing the active state; switching emits `KEYMAP_CHANGED` via `EventHub` (extensions can subscribe via `api.events`).

## 5. Theme Bridging Mechanism

- `editor_view/theme.py::Theme` defines chrome + syntax palette (8 built-in themes);

- `to_textual_theme()` generates a Textual `Theme` (named `yate-<name>`);

- In `YateApp.__init` all bridges are registered into Textual, and `self.theme` is set as the active bridge, so all overlays (help/manual/palette…) automatically share the theme with zero switching;

- Custom themes: `set_theme` supports yaterc / `--theme-dir` / `--theme` (`register_theme` + `validate_theme` strict validation);

- Fallback for custom CSS variables like `$doc-hit-*` is in `app.py::get_theme_variable_defaults` (see `textual-framework-hooks.md` for details);

- Theme coloring is self-owned by components (R13): components subscribe via `theme.subscribe(listener)` to color themselves, while `Editor` only calls `theme.set_theme(name)`; the screensaver's colors also go through CSS variables, and the shell does not color it directly; theme switching likewise emits `THEME_CHANGED` via `EventHub`.

## 6. External Integrations

- **LSP**: `LspManager` is UI-independent; servers come from the yaterc `language_servers` declaration and extension `api.lsp.register`; editor hooks into document lifecycle points (startup hooks at `editor.py:477-478` → `extension_flows.py:49` `load_extensions()` and `:104` `register_configured_servers()`; headless `--diag` goes through `cli.py:379-380`), diagnostics drive UI repaint via the `on_event` callback, and emit `DIAGNOSTICS_UPDATED` via `EventHub`.

- **Built-in terminal**: `pty_proc.py` starts a PTY → `emulator.py` drives the byte stream into a cell grid → `TerminalPanel` renders.

- **Extension system**: `services/extensions/` subpackage (R14: plugins import only from the facade `services/extensions/__init__.py`, submodules are non-public API) — `loader.py::ExtensionLoader` discovers/loads `setup(api)` scripts, drives the A13 rollback scope and `teardown_all()`; `api.py::ExtensionAPI` exposes `buffer` / `message` / `save` / `bind_key` / `command` and ten `api.*` bridges (events / ui / lsp / highlight / syntax / sprites / theme / clipboard / docs / actions, in `bridges.py`); gated by `trust.py` workspace trust: at startup it skips `./extensions` of untrusted projects, and loads immediately after a `:trust` confirmation (path deduplication, symlink cwd rejected).

- **Extension events**: `services/events.py::EventHub` is constructed by `Editor` and injected into `api.events` and each emit point (not a global bus); event identity is the `EditorEvent` enum (`DOCUMENT_SAVED` / `DOCUMENT_OPENED` / `DOCUMENT_CLOSED` / `DOCUMENT_ACTIVATED` / `DIAGNOSTICS_UPDATED` / `KEYMAP_CHANGED` / `THEME_CHANGED`), dispatched synchronously on the same thread in subscription order; a single listener's exception is isolated (trace log + message-line report), not affecting other listeners or the triggering operation; `subscribe` returns an unsubscribe function (VS Code disposable semantics).

- **Status-segment contribution point**: extensions register a `StatusSegment` via `api.ui.add_status_segment` (`bridges.py`, re-exported from the facade); `StatusBar` uses a pull model — on each refresh it pulls segment text and self-draws it (R13); a provider exception degrades to hiding that segment for the current refresh.

- **Lua extensions**: `*.lua` go through the `services/extensions/lua/` subpackage (`runtime.py` lupa runtime, `library.py` built-in API library source) sharing the same pipeline as Python extensions, with an API surface mirroring the Python side (`require("yate")`, `api` global); three entry forms by priority: returning a module table (`mod.setup(api)` / `mod.teardown(api)`) → global `setup(api)` → top-level is setup (legacy); returning a table without `setup` is an explicit error. Optional dependency `pip install yate[lua]`; the IDE lint definition `_yate.d.lua` ships with the package.

- **Windows key input**: `YateApp.get_driver_class()` returns `keyproto/driver_windows.py::YateWindowsDriver` on `win32` when yaterc `key_protocol != "legacy"` — the original Textual driver degrades key records into characters, losing ctrl+digit / `ctrl+``; the key-chord driver instead synthesizes canonical key names from the virtual-key codes + modifier bits recorded by the console.

- **Screensaver**: `services/idle_tracker.py::IdleTracker` is marked by `YateApp.on_event`, and `poll_idle` (polled every second) triggers the `toggle_screensaver` action once `screen_saver.interval` is reached; the screen is scheduled by `editor_view/screensaver.py::ScreensaverScreen`, with sprite bitmaps from `editor_sprites/`.

## 7. Testing and Toolchain

- **`tests/`**: pytest, 93 `test_*.py` files (verified 2026-10-14) mapped one-to-one to modules, including `test_architecture.py` (31 cases, guarding R1–R14 + naming/T1/T2 + callback aliases/absolute imports/file-size constraints, all green as of 2026-10-14); also theme assertions (e.g. `test_theme_palettes.py`) and extension-system specifics (event hub, status segments, Lua runtime, rollback scope, etc.).

- **`tools/`**: standalone CLI toolset — `changelog/` (git + Gitee bilingual changelog generation), `pack/` (icon packaging), `release/`, `smoke_test/` (scenario-based end-to-end smoke tests, including extension and custom-theme scenarios), `translate/` (Markdown doc translation CLI).
