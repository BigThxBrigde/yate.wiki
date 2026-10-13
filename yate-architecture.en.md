# yate Architecture Overview



> Organized from the current codebase (`yate/` package, Textual terminal editor).

> Related documentation: `textual-framework-hooks.md` (framework hook details).



## 1. Layering and Ownership



Dependency direction is strictly one-way: **cli → app → editor → each submodule**, with the UI-independent core

(editor_core, editor_lsp, editor_syntax, editor_term, keyproto,

editor_sprites, session, registries, services) at the end of the dependency chain.



### 1.1 Layered Dependency Graph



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



- **Entry point** `yate/__main__.py` → `yate/cli.py::main()`: parses arguments, installs crash/trace

  logging, loads `yaterc` and the theme directory, lazily imports the TUI, then constructs `YateApp.run()`;

  `--diag` takes the headless diagnostics path (`yate/diagnostics.py`).

- **Shell CSS**: no longer inlined in `app.py`, but a packaged resource `yate/resources/app.tcss`

  (`YateApp.CSS = paths.load_tcss("app.tcss")`, see `app.py:82-83`; the file header comment declares

  "selector ids are frozen by R9") — changing an id must be synced into that `.tcss`.

- **L4 resources**: `yate/resources/` (`app.tcss` shell CSS, fonts, manual/changelog documentation,

  theme samples).



### 1.3 Editor Ownership



`yate/editor.py::Editor` is the L3 hub, holding the following objects (assembled by the

four factories `_build_models` / `_build_widgets` / `_build_pane_stack` / `_build_key_ui`

in `editor.py:75-350`):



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



- **Shell** `yate/app.py::YateApp` (Textual `App` subclass): deliberately thin — responsible only for the theme bridge,

  CSS (loading `app.tcss`), lifecycle (compose/on_mount/on_unmount), driver selection

  (`get_driver_class`: switches to `keyproto`'s key-chord driver on Windows), idle detection

  (`on_event` ticks `IdleTracker`, `poll_idle` triggers the screensaver), and key fallback forwarding.

  At construction it creates `Editor` and runs `populate(self.editor.actions, self.editor)` /

  `register_commands(self.editor.commands, self.editor)` to populate the built-in tables

  (R7 rule: table modules import editor; editor must not import them back).

- **Architecture guard**: `tests/test_architecture.py` enforces the layering above at the test layer

  (measured on 2026-10-13: **all 29 cases pass**, R1–R13 + naming/T1/T2 +

  callback aliases/absolute imports/file size and other guards).



## 2. Top-Level Module Responsibilities



| 模块 | 职责 | 关键类/函数 |

| --- | --- | --- |

| `editor_core/` | UI-independent editing core | `buffer.py::TextBuffer`, `document.py::Document`, `search.py::SearchEngine`, `diff.py` (line/character diff and three-way merge, pure `difflib`), `indentation.py` (language indentation and bracket-pair rules), `textobjects.py` (stateless scanning for vim motions and text objects), `words.py` (word-motion primitives, stateless column computation for vim `w`/`b`/`e`) |

| `session.py` | Document session model (tabs/active document/search) + **pane tree model** `Leaf` / `Split` / `ViewState` with pure tree operations, no UI dependency | `EditorSession`, `find_leaf` / `replace_node` / `remove_node` / `leaves` / `find_axis_split` |

| `registries.py` | Leaf module, two pure container registries | `ActionRegistry`, `CommandRegistry` |

| `actions.py` | Built-in action table | `populate()` (closures bind to a concrete Editor instance) |

| `commands.py` | Built-in ex command table | `register_commands()` |

| `config.py` | yaterc (Python script-style config) loading | `YateConfig`, supports `register_theme` injection and `language_servers` declaration |

| `flows/completion_flows.py` / `flows/prompt_completion.py` | Completion controller and prompt completion | `completion_flows.py::CompletionFlows` (i.e. the type of `Editor.completion` at `editor.py:349`) |

| `keymaps/` | Pluggable keymap schemes | `base.py::Keymap/ActionContext`, `registry.py::KeymapSet`, `vsc.py`, `vim.py` |

| `editor_term/` | Built-in terminal: VT100/xterm emulator + cross-platform PTY | `emulator.py` (2026-10-08: split out `palette.py` for the palette and `keys.py` for key mapping), `pty_proc.py`, `shells.py` |

| `editor_lsp/` | UI-independent LSP client and manager | `client.py::LspClient`, `manager.py::LspManager` (didOpen/didChange/didSave/didClose, completion, diagnostics), `parsing.py` (wire format parsing), `protocol.py` |

| `editor_syntax/` | Syntax highlighting, routed by file type | `engine.py` → tree-sitter backend (`ts_backend/`) or regex backend (`regex_backend.py`), language registry at package top level `langdefs.py`, `.scm` query files |

| `keyproto/` | Key-chord model and Windows key input driver (L0 leaf package, verified 2026-09-28) | `chords.py::KeyChord` + VK/modifier-bit constants, `aliases.py` (chord → Textual key name / → C0 bytes), `legacy.py::event_to_raw` / `textual_key_to_raw`, `frames.py` (Windows Terminal `win32-input-mode` key frame decoding), `driver_windows.py::YateWindowsDriver` |

| `editor_sprites/` | Screensaver sprite subsystem (L0 leaf package: pure data + pure rendering, no Textual/rich/IO, verified 2026-09-28) | `characters.py` (frame/palette registry for 27 characters, `character_names` / `get_character` / `shuffle_order`), `render.py::render_rows` / `walk_x`, `chars/` (24 character bitmap modules + shared `_shared.py`) |

| `services/` | Platform services | `extensions.py` facade (extension script `setup(api)` via `ExtensionAPI`; implementation split into `extension_api.py` (API surface + A13 rollback), `extension_bridges.py` (lsp/highlight/syntax/sprites bridges), `extension_loader.py` (discovery/loading/rollback driver)), `lua_extensions.py` (optional lupa Lua bridge, `pip install yate[lua]`), `workspace.py`, `fonts.py`, `user_setup.py`, `trust.py` (workspace trust gating), `shell.py`, `clipboard.py` (pyperclip safe-degradation wrapper), `idle_tracker.py::IdleTracker` (screensaver idle ticking, no timers/threads) |

| `flows/*` (`*_flows.py` + `lsp_sync.py`) | Flow modules extracted from `editor.py` (`yate/flows/` subpackage; constructed by `Editor`, never importing the UI layer back) | `document_flows.py::DocumentFlows`, `window_flows.py::WindowFlows`, `prompt_flows.py::PromptFlows`, `shell_flows.py::ShellFlows`, `extension_flows.py::ExtensionFlows` (extension loading + yaterc `language_servers` registration), `overlay_flows.py::OverlayFlows` (palette / help / manual / diff screen push), `mouse_flows.py::MouseFlows`, `completion_flows.py::CompletionFlows`, `prompt_completion.py::prompt_completions`, `lsp_sync.py::LspSync` |

| `extensions/` | Built-in extension examples | `python_lsp.py` (built-in Python LSP extension) + 7 `*.py.example` examples (batch / diff / example_ext / fsharp / git / ini / yatesh syntax) + `lua.example` and the Lua API library `_yate.lua` (`require("yate")`); highlighting for languages such as C# belongs to the **built-in** syntax layer (`editor_syntax/ts_backend/queries/csharp.scm` etc.), not this directory |

| 其他 | `logs.py` (crash/tracing), `paths.py::load_tcss` (packaged resource reading), `diagnostics.py`, `dist_meta.py` (parses its own Requires-Dist, shared by `--diag` and the PyInstaller spec), `resources/` (**`app.tcss` shell CSS**, fonts, manual/changelog documentation, theme samples) | |



## 3. editor_view/ Composition (Textual UI Layer)



| 文件 | 职责 |

| --- | --- |

| `editor.py::EditorView` | Main editing surface: Rich rendering, syntax highlighting, selection/search overlays (highlighting and the welcome page are split into `highlighting.py` / `welcome.py`) |

| `panes.py::PaneManager/PaneHost` | Editing-area pane management |

| `chrome.py` | TabBar / Breadcrumbs |

| `statusbar.py::StatusBar` | Status bar |

| `commandline.py::PromptBar` | Bottom command line / prompt bar |

| `explorer.py::ExplorerTree` | Side file explorer |

| `palette.py::PaletteScreen` | quick-open / command palette |

| `modals.py` | Help / Output overlays |

| `diffview.py::DiffScreen` / `diff_pane.py::DiffPane` | Two-way / three-way diff views (screen side in `diffview.py`, each side pane in `diff_pane.py`; `DEFAULT_CSS = load_tcss("diff-view.tcss")`, pushed by `overlay_flows.py::OverlayFlows.open_diff`) |

| `manual.py::MarkdownDocScreen` | Help manual / changelog viewer (references the `$doc-hit-*` CSS variables) |

| `terminal.py::TerminalPanel` | Built-in terminal panel |

| `completion.py::CompletionPopup` | Completion popup layer |

| `screensaver.py::ScreensaverScreen` | Full-screen screensaver (`ModalScreen`, sprite queue scheduling and self-dismissal; does not contain the sprite data itself) |

| `scrollbars.py` | Slim scrollbars injected per widget instance (`apply_slim_scrollbars(widget)`) |

| `theme.py` | Theme broadcast hub + facade re-export (theme data/validation/Textual bridge in `themes.py`, character geometry in `cells.py`, custom theme file loading in `theme_files.py`; the historical import surface is unchanged) |



> `keys.py` no longer exists: the Textual key name → raw byte translation was verified on 2026-09-28

> to have already moved to the L0 leaf package `yate/keyproto/legacy.py` (`event_to_raw` / `textual_key_to_raw`).

| `icons.py` | Nerd Font glyphs |



## 4. Event Flow: Key → Action → Command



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



The actual dispatch order and short-circuit points of `Editor.handle_key` (`editor.py:555-660`):



| # | 行号 | 分支 | 命中时 |

| --- | --- | --- | --- |

| 1 | `editor.py:567-568` | Modal screen (`has_modal_screen()`) | `return False`; input belongs to the modal screen |

| 2 | `editor.py:589-593` | Manual completion (`ctrl+space` / `ctrl+@`) | `completion.request(manual=True)` |

| 3 | `editor.py:594-596` | Terminal toggle (`TOGGLE_KEYS`) | `terminal_panel.toggle()` |

| 4 | `editor.py:603-616` | Completion popup (`tab`/`enter`/`up`/`down`/`escape`) | Accept candidate / move selection up-down / close |

| 5 | `editor.py:619-620` | vim `ctrl+w` window prefix | `window_flows.try_window_prefix` |

| 6 | `editor.py:625-627` | `alt+shift+p` | `overlays.open_command_palette()` |

| 7 | `editor.py:628-631` | `prompt_bar.active_mode` | **Early `return False`**: no key hijacking while typing `:command` |

| 8 | `editor.py:636-649` | Global chords (`alt+shift+s` screensaver, `ctrl+shift+e` sidebar, `ctrl+1`, `ctrl+p`) | Each executes its own action |

| 9 | `editor.py:650-651` | `explorer_focused()` | `return False`: the sidebar consumes keys itself |

| 10 | `editor.py:652-659` | `event_to_raw()` → `handle_raw_key()` | Enters the active keymap scheme (see the sequence diagram above) |



- Both registries are populated once in `YateApp.__init__` by `populate` / `register_commands`;

  extensions can append entries via `ExtensionAPI`.

- Keymap schemes are pluggable: `base`/`vsc`/`vim` under `keymaps/`, with `KeymapSet` managing the active one.



## 5. Theme Bridge Mechanism



- `editor_view/theme.py::Theme` defines the chrome + syntax palette (8 built-in themes);

- `to_textual_theme()` generates a Textual `Theme` (named `yate-<name>`);

- `YateApp.__init__` registers all bridges into Textual and sets `self.theme` to the active

  bridge, so every overlay (help/manual/palette…) follows the same theme automatically with zero switching;

- Custom themes: `set_theme` supports yaterc / `--theme-dir` / `--theme`

  (`register_theme` + `validate_theme` strict validation);

- Fallbacks for custom CSS variables such as `$doc-hit-*` are in `app.py::get_theme_variable_defaults`

  (see `textual-framework-hooks.md` for details);

- Theme coloring is owned by the components themselves (R13): components subscribe via `theme.subscribe(listener)` and color themselves,

  `Editor` only calls `theme.set_theme(name)`; the screensaver's colors also go through CSS variables,

  and the shell does not color it directly.



## 6. External Integrations



- **LSP**: `LspManager` is UI-independent; servers come from the yaterc `language_servers` declaration

  and the extension `api.lsp.register`; the editor hooks into four document lifecycle points

  (startup hooks at `editor.py:442-443` → `extension_flows.py:49` `load_extensions()`

  and `:104` `register_configured_servers()`; headless `--diag` goes through

  `cli.py:379-380`), and diagnostics drive UI redraws via the `on_event` callback.

- **Built-in terminal**: `pty_proc.py` starts a PTY → `emulator.py` turns the byte stream into a cell

  grid → `TerminalPanel` renders it.

- **Extension system**: the `services/extensions.py` facade (`ExtensionLoader` loads `setup(api)`

  scripts; implementation split into the three modules `extension_api.py` / `extension_bridges.py` /

  `extension_loader.py`), gated by `trust.py` workspace trust; Lua extensions

  (`*.lua`) share the same pipeline through the lupa runtime bridge in `services/lua_extensions.py`

  (`require("yate")`, `pip install yate[lua]`).

- **Windows key input**: `YateApp.get_driver_class()` returns `keyproto/driver_windows.py::YateWindowsDriver`

  when on `win32` and yaterc `key_protocol != "legacy"`

  — the original Textual driver degraded key records to characters, so ctrl+digit / `ctrl+`` were lost;

  the key-chord driver instead synthesizes canonical key names from the virtual key code + modifier bits recorded by the console.

- **Screensaver**: `services/idle_tracker.py::IdleTracker` is ticked by `YateApp.on_event`, and

  `poll_idle` (polled once per second) determines that `screen_saver.interval` is satisfied before executing

  the `toggle_screensaver` action; the display is scheduled by `editor_view/screensaver.py::ScreensaverScreen`,

  with sprite bitmaps coming from `editor_sprites/`.



## 7. Testing and Toolchain



- **`tests/`**: pytest, 90 `test_*.py` files (measured 2026-10-13) mapping one-to-one onto modules,

  including `test_architecture.py` (29 cases, guarding R1–R13 + naming/T1/T2 +

  callback aliases/absolute imports/file size and other constraints);

  plus theme assertions (e.g. `test_theme_palettes.py`).

- **`tools/`**: a standalone CLI tool set — `changelog/` (git + Gitee generates bilingual

  changelogs), `pack/` (icon packaging), `release/`, `smoke_test/` (scenario-split

  end-to-end smoke tests), `translate/` (Markdown documentation translation CLI).
