# yate Architecture Overview

> Based on a review of the current code (`yate/` package, a Textual terminal editor).

> Related docs: `textual-framework-hooks.md` (framework hook details).

## 1. Layering and Ownership

Dependency direction is strictly one-way: **cli → app → editor → submodules**, with the UI-agnostic core (editor_core, editor_lsp, editor_syntax, editor_term, keyproto, editor_sprites, session, registries, services) at the end of the dependency chain.

### 1.1 Layering Dependency Graph

```mermaid

flowchart LR

    subgraph L4["L4 · Shell"]

        CLI["cli.py<br/>(sole entry point)"]

        APP["app.py::YateApp"]

    end

    subgraph L3["L3 · Orchestration"]

        ED["editor.py::Editor"]

        ACT["actions.py / commands.py<br/>builtin tables"]

        FLOWS["flows/*<br/>(completion/document/window/<br/>prompt/shell/overlay/mouse<br/>+ lsp_sync/prompt_completion)"]

    end

    subgraph L2["L2 · Components (editor_view/)"]

        EV["EditorView / panes.py<br/>chrome / statusbar / commandline<br/>explorer / palette / modals<br/>diffview / manual / terminal<br/>completion / screensaver<br/>scrollbars / theme / icons"]

    end

    subgraph L1["L1 · Session and Models"]

        SES["session.py<br/>(EditorSession + pane tree<br/>Leaf/Split/ViewState)"]

        REG["registries.py<br/>(ActionRegistry/<br/>CommandRegistry)"]

        KMREG["keymaps/registry.py<br/>(KeymapSet)"]

    end

    subgraph L0["L0 · Leaves (no UI)"]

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

- **Entry** `yate/__main__.py` → `yate/cli.py::main()`: parses arguments, installs crash/trace logging, loads `yaterc` and theme directories, imports the TUI lazily, then constructs and runs `YateApp.run()`; `--diag` takes a headless diagnostic path (`yate/diagnostics.py`).
- **Shell CSS**: no longer inlined in `app.py`, but packaged as resource `yate/resources/app.tcss` (`YateApp.CSS = paths.load_tcss("app.tcss")`, see `app.py:82-83`; the file header comment states "selector ids are frozen by R9") — changing an id requires syncing the `.tcss`.
- **L4 resources**: `yate/resources/` (shell CSS `app.tcss`, fonts, manual/changelog docs, theme examples).

### 1.3 Editor Ownership

`yate/editor.py::Editor` is the L3 hub that owns the following objects (`editor.py:318-382` for construction and wiring):

```mermaid

flowchart TB

    ED["Editor"]

    subgraph MODELS["Models / Services (L1/L0)"]

        SES["session: EditorSession"]

        WS["workspace: Workspace"]

        LSP["lsp: LspManager"]

        KM["keymaps: KeymapSet"]

        AR["actions: ActionRegistry"]

        CR["commands: CommandRegistry"]

    end

    subgraph FLOWS["Flow Orchestration (L3 flows/)"]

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

    subgraph WIDGETS["UI Components (L2 editor_view/)"]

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

- **Shell** `yate/app.py::YateApp` (a Textual `App` subclass): deliberately thin, only responsible for the theme bridge, CSS (loading `app.tcss`), lifecycle (compose/on_mount/on_unmount), driver selection (`get_driver_class`: switches to `keyproto`'s key-chord driver on Windows), idle detection (`on_event` pings `IdleTracker`; `poll_idle` triggers the screensaver), and key fallback forwarding. On construction it creates the `Editor` and runs `populate(self.editor.actions, self.editor)` / `register_commands(self.editor.commands, self.editor)` to inject the builtin tables (R7 rule: table modules import editor, editor must not import them in return).
- **Architecture guard**: `tests/test_architecture.py` enforces the above layering at the test layer (as of 2026-10-09, **all 27 cases pass**, guarding R1–R13 + naming/T1/T2 + file-size rules).

## 2. Top-Level Module Responsibilities

| Module | Responsibility | Key class/function |
| --- | --- | --- |
| `editor_core/` | UI-agnostic editing core | `buffer.py::TextBuffer`, `document.py::Document`, `search.py::SearchEngine`, `diff.py` (line/char diff and 3-way merge, pure `difflib`), `indentation.py` (language indentation and bracket-pair rules), `textobjects.py` (stateless scanning of vim motions and text objects) |
| `session.py` | Document session model (tabs/active document/search) + **pane tree model** `Leaf` / `Split` / `ViewState` and pure tree operations, no UI dependency | `EditorSession`, `find_leaf` / `replace_node` / `remove_node` / `leaves` / `find_axis_split` |
| `registries.py` | Leaf module, two pure container registries | `ActionRegistry`, `CommandRegistry` |
| `actions.py` | Builtin action table | `populate()` (closure bound to a concrete Editor instance) |
| `commands.py` | Builtin ex command table | `register_commands()` |
| `config.py` | yaterc (Python-script-style config) loading | `YateConfig`, supports `register_theme` injection, `language_servers` declaration |
| `flows/completion_flows.py` / `flows/prompt_completion.py` | Completion controller and prompt completion | `completion_flows.py::CompletionFlows` (the type of `Editor.completion` at `editor.py:349`) |
| `keymaps/` | Pluggable keymap schemes | `base.py::Keymap/ActionContext`, `registry.py::KeymapSet`, `vsc.py`, `vim.py` |
| `editor_term/` | Builtin terminal: VT100/xterm emulator + cross-platform PTY | `emulator.py`, `pty_proc.py`, `shells.py` |
| `editor_lsp/` | UI-agnostic LSP client and manager | `client.py::LspClient`, `manager.py::LspManager` (didOpen/didChange/didSave/didClose, completion, diagnostics) |
| `editor_syntax/` | Syntax highlighting, routed by file type | `engine.py` → tree-sitter backend (`ts_backend/`) or regex backend (`regex_backend.py`), `.scm` query files |
| `keyproto/` | Key-chord model and Windows key-input driver (L0 leaf package, verified 2026-09-28) | `chords.py::KeyChord` + VK/modifier-bit constants, `aliases.py` (chord→Textual key name / →C0 bytes), `legacy.py::event_to_raw` / `textual_key_to_raw`, `frames.py` (Windows Terminal `win32-input-mode` key-frame decoding), `driver_windows.py::YateWindowsDriver` |
| `editor_sprites/` | Screensaver sprite subsystem (L0 leaf package: pure data + pure rendering, no Textual/rich/IO, verified 2026-09-28) | `characters.py` (registry of 27 characters' frames/palettes, `character_names` / `get_character` / `shuffle_order`), `render.py::render_rows` / `walk_x`, `chars/` (24 character bitmap modules + shared `_shared.py`) |
| `services/` | Platform services | `extensions.py::ExtensionAPI` (extension script `setup(api)`), `workspace.py`, `fonts.py`, `user_setup.py`, `trust.py` (workspace trust gate), `shell.py`, `clipboard.py` (safe pyperclip fallback wrapper), `idle_tracker.py::IdleTracker` (screensaver idle ticking, no timer/thread) |
| `flows/*` (`*_flows.py` + `lsp_sync.py`) | Flow modules extracted from `editor.py` (`yate/flows/` subpackage; constructed by `Editor`, never imports UI layer in return) | `document_flows.py::DocumentFlows`, `window_flows.py::WindowFlows`, `prompt_flows.py::PromptFlows`, `shell_flows.py::ShellFlows`, `extension_flows.py::ExtensionFlows` (extension loading + yaterc `language_servers` registration), `overlay_flows.py::OverlayFlows` (palette / help / manual / diff push screens), `mouse_flows.py::MouseFlows`, `completion_flows.py::CompletionFlows`, `prompt_completion.py::prompt_completions`, `lsp_sync.py::LspSync` |
| `extensions/` | Builtin extension examples | `python_lsp.py` (builtin Python LSP extension) + 6 `*.py.example` examples (batch / diff / fsharp / git / ini / yatesh syntax); C# and similar language highlighting belong to the **builtin** syntax layer (`editor_syntax/ts_backend/queries/csharp.scm`, etc.), not in this directory |
| Other | `logs.py` (crash/tracing), `paths.py::load_tcss` (packaged resource reading), `diagnostics.py`, `dist_meta.py` (parses its own Requires-Dist, shared by `--diag` and the PyInstaller spec), `resources/` (**shell CSS `app.tcss`**, fonts, manual/changelog docs, theme examples) | |

## 3. editor_view/ Composition (Textual UI Layer)

| File | Responsibility |
| --- | --- |
| `editor.py::EditorView` | Main editing surface: Rich rendering, syntax highlighting, selection/search overlay |
| `panes.py::PaneManager/PaneHost` | Editing-area pane management |
| `chrome.py` | TabBar / Breadcrumbs |
| `statusbar.py::StatusBar` | Status bar |
| `commandline.py::PromptBar` | Bottom command line / prompt bar |
| `explorer.py::ExplorerTree` | Side file explorer |
| `palette.py::PaletteScreen` | quick-open / command palette |
| `modals.py` | Help / Output overlays |
| `diffview.py::DiffScreen` / `DiffPane` | Two-way / three-way diff view (`DEFAULT_CSS = load_tcss("diff-view.tcss")`, pushed by `overlays.py::OverlayFlows.open_diff`; one `DiffPane` per side) |
| `manual.py::MarkdownDocScreen` | Help manual / changelog viewer (references `$doc-hit-*` CSS variables) |
| `terminal.py::TerminalPanel` | Builtin terminal panel |
| `completion.py::CompletionPopup` | Completion popup |
| `screensaver.py::ScreensaverScreen` | Full-screen screensaver (`ModalScreen`, sprite-queue scheduling and self-dispose; does not contain the sprite data itself) |
| `scrollbars.py` | Slim scrollbars injected per widget instance (`apply_slim_scrollbars(widget)`) |
| `theme.py` | yate theme definitions + `to_textual_theme()` bridge |

> `keys.py` no longer exists: the Textual key-name → raw-byte translation was verified on 2026-09-28 to have moved to L0 leaf package `yate/keyproto/legacy.py` (`event_to_raw` / `textual_key_to_raw`).

| `icons.py` | Nerd Font glyphs |

## 4. Event Flow: Key → Action → Command

```mermaid

sequenceDiagram

    participant W as focused widget

    participant A as YateApp.on_key

    participant E as Editor.handle_key

    participant KP as keyproto/legacy<br/>event_to_raw

    participant KM as keymaps.active<br/>handle_key

    participant AR as ActionRegistry

    participant CR as CommandRegistry



    W->>A: unconsumed key

    A->>E: event (Key)

    Note over E: Short-circuit checks in order:<br/>1. modal screen<br/>2. manual completion ctrl+space<br/>3. terminal toggle<br/>4. completion popup key<br/>5. vim ctrl+w prefix<br/>6. alt+shift+p command palette<br/>7. prompt_bar active → return False<br/>8. global chord (alt+shift+s / ctrl+shift+e / ctrl+1 / ctrl+p)<br/>9. explorer_focused → return False

    alt consumed by a branch

        E-->>A: True (R10: no longer bubbles)

    else falls through to keymap scheme

        E->>KP: event_to_raw(key, char)

        KP-->>E: raw bytes

        E->>KM: handle_key(ActionContext, raw)

        alt key bound to action name

            KM->>AR: Editor.execute_action(name)

            AR-->>E: True/False

        else unbound / backspace, etc.

            KM-->>E: False

        end

        E-->>A: handled

    end

    Note over CR: ":command" path does not go through key dispatch:<br/>prompt_bar submit → Editor.run_command(text) → CommandRegistry

```

The actual dispatch order and short-circuit points of `Editor.handle_key` (`editor.py:549-653`):

| # | Line | Branch | On hit |
| --- | --- | --- | --- |
| 1 | `editor.py:561-562` | Modal screen (`has_modal_screen()`) | `return False`, input belongs to modal screen |
| 2 | `editor.py:583-587` | Manual completion (`ctrl+space` / `ctrl+@`) | `completion.request(manual=True)` |
| 3 | `editor.py:588-590` | Terminal toggle (`TOGGLE_KEYS`) | `terminal_panel.toggle()` |
| 4 | `editor.py:597-610` | Completion popup (`tab`/`enter`/`up`/`down`/`escape`) | accept candidate / move selection up-down / close |
| 5 | `editor.py:613-614` | vim `ctrl+w` window prefix | `window_flows.try_window_prefix` |
| 6 | `editor.py:619-621` | `alt+shift+p` | `overlays.open_command_palette()` |
| 7 | `editor.py:622-625` | `prompt_bar.active_mode` | **early `return False`**: no key hijacking during `:command` input |
| 8 | `editor.py:630-643` | Global chord (`alt+shift+s` screensaver, `ctrl+shift+e` sidebar, `ctrl+1`, `ctrl+p`) | each executes its action |
| 9 | `editor.py:644-645` | `explorer_focused()` | `return False`: sidebar consumes the key itself |
| 10 | `editor.py:646-653` | `event_to_raw()` → `handle_raw_key()` | enters the active keymap scheme (see sequence diagram above) |

- The two registries are populated once in `YateApp.__init__` via `populate` / `register_commands`; extensions can append via `ExtensionAPI`.
- Keymap schemes are pluggable: `base`/`vsc`/`vim` under `keymaps/`, managed and activated by `KeymapSet`.

## 5. Theme Bridging Mechanism

- `editor_view/theme.py::Theme` defines the chrome + syntax palette (8 builtin themes);
- `to_textual_theme()` generates a Textual `Theme` (named `yate-<name>`);
- In `YateApp.__init__`, all bridges are registered into Textual and `self.theme` is set as the active bridge, so all overlays (help/manual/palette…) match the theme with zero switching;
- Custom themes: `set_theme` supports yaterc / `--theme-dir` / `--theme` (`register_theme` + `validate_theme` strict validation);
- Fallback for custom CSS variables like `$doc-hit-*` is in `app.py::get_theme_variable_defaults` (see `textual-framework-hooks.md` for details);
- Theme coloring is owned by components themselves (R13): components subscribe via `theme.subscribe(listener)` to color themselves; `Editor` only calls `theme.set_theme(name)`; the screensaver screen's colors also go through CSS variables, the shell does not color it directly.

## 6. External Integrations

- **LSP**: `LspManager` is UI-agnostic; servers come from the yaterc `language_servers` declaration and extensions' `api.lsp.register`; editor hooks into four document lifecycle points (startup hook at `editor.py:442-443` → `extension_flows.py:49` `load_extensions()` and `:104` `register_configured_servers()`; headless `--diag` goes through `cli.py:379-380`), diagnostics drive UI repaint via the `on_event` callback.
- **Builtin terminal**: `pty_proc.py` spawns a PTY → `emulator.py` drives the byte stream into a cell grid → `TerminalPanel` renders it.
- **Extension system**: `services/extensions.py::ExtensionLoader` loads `setup(api)` scripts, gated by `trust.py` workspace trust.
- **Windows key input**: `YateApp.get_driver_class()` returns `keyproto/driver_windows.py::YateWindowsDriver` on `win32` when yaterc `key_protocol != "legacy"` — the original Textual driver degrades key records into characters, losing ctrl+number / `ctrl+``; the key-chord driver instead synthesizes canonical key names from the console's recorded virtual-key codes + modifier bits.
- **Screensaver**: `services/idle_tracker.py::IdleTracker` is ticked by `YateApp.on_event` and, once `poll_idle` (polled every second) reaches `screen_saver.interval`, runs the `toggle_screensaver` action; the screen is scheduled by `editor_view/screensaver.py::ScreensaverScreen`, with sprite bitmaps from `editor_sprites/`.

## 7. Testing and Toolchain

- **`tests/`**: pytest, 78 `test_*.py` files (as of 2026-10-09) mapped one-to-one to modules, including `test_architecture.py` (27 cases, guarding R1–R13 + naming/T1/T2 + file-size rules); also theme assertions (e.g. `test_theme_palettes.py`).
- **`tools/`**: standalone CLI toolset — `changelog/` (git + Gitee bilingual changelog generation), `pack/` (icon packing), `release/`, `smoke_test/` (scenario-based end-to-end smoke tests), `translate/` (Markdown document translation CLI).
