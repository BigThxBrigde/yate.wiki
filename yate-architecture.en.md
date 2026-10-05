# yate Architecture Overview



> Based on current code review (`yate/` package, Textual terminal editor).

> Related docs: `textual-framework-hooks.md` (framework hook details).



## 1. Layered Structure and Ownership Relations



The dependency direction is strictly unidirectional: **cli → app → editor → submodules**, with the UI-agnostic core

(editor_core, editor_lsp, editor_syntax, editor_term, keyproto,

editor_sprites, session, registries, services) at the end of the dependency chain.



```

__main__.py ──► cli.py::main() ──► YateApp (app.py) ──► Editor (editor.py)

                                                        │

   ┌──────────┬──────────┬──────────┬──────────┬──────────┬──────────┬─────────┐

editor_core/ editor_view/ keymaps/  editor_lsp/ editor_term/ editor_syntax/ services/

(edit kernel, (Textual    (pluggable (LSP,     (PTY+      (syntax    (platform

  no UI)       widgets)    keymaps,   no UI)    emulator)  highlight, services:

              incl.                                  no UI)    workspace/

              registry)                                                  fonts/trust/

                                                                    shell/

                                                                    idle_tracker/

                                                                    extensions)

   └─ L1: session.py (document session + pane tree Leaf/Split/ViewState) / registries.py

   └─ L0 leaf packages: keyproto/ (key-chord model + Windows driver) · editor_sprites/ (screensaver sprites)

   └─ L4 resource: yate/resources/app.tcss (shell CSS, R9 freezes ids)

```



- **Entry point** `yate/__main__.py` → `yate/cli.py::main()`: parses arguments, installs

  crash/trace logging, loads `yaterc` and the theme directory, lazily imports the TUI, then constructs

  `YateApp.run()`; `--diag` takes the headless diagnostic path (`yate/diagnostics.py`).

- **Shell** `yate/app.py::YateApp` (Textual `App` subclass): deliberately thin, only responsible for

  the theme bridge, CSS (no longer an inline string, now a packaged resource `yate/resources/app.tcss`,

  read in via `yate/paths.py::load_tcss`, see `app.py:82-83`), lifecycle

  (compose/on_mount/on_unmount),

  driver selection (`get_driver_class`: on Windows switches to `keyproto`'s key-chord driver),

  idle detection (`on_event` polls `IdleTracker`, `poll_idle` triggers the screensaver) and fallback key forwarding.

  On construction it creates `Editor` and runs `populate(self.editor.actions, self.editor)` /

  `register_commands(self.editor.commands, self.editor)` to fill in the built-in tables

  (R7 rule: table modules import editor, editor must not import them in reverse).

- **Core hub** `yate/editor.py::Editor`: holds `EditorSession`,

  `Workspace`, `LspManager`, `KeymapSet`, `PaneManager`,

  `CompletionFlows` (`yate/completion.py:51`) and two registries; reverse reference `self.app`.

- **Architecture guard**: `tests/test_architecture.py` enforces the above layering at the test layer

  (as of 2026-10-05, **all 22 cases pass**, R1–R13 + naming/T1/T2 guards).



## 2. Top-Level Module Responsibilities



| Module | Responsibility | Key classes/functions |

| --- | --- | --- |

| `editor_core/` | UI-agnostic editing kernel | `buffer.py::TextBuffer`, `document.py::Document`, `search.py::SearchEngine`, `diff.py` (line/char diff and 3-way merge, pure `difflib`), `indentation.py` (language indentation and bracket-pair rules), `textobjects.py` (stateless scanning of vim motions and text objects) |

| `session.py` | Document session model (tabs/active document/search) + **pane tree model** `Leaf` / `Split` / `ViewState` and pure tree operations, UI-independent | `EditorSession`, `find_leaf` / `replace_node` / `remove_node` / `leaves` / `find_axis_split` |

| `registries.py` | Leaf module, two pure-container registries | `ActionRegistry`, `CommandRegistry` |

| `actions.py` | Built-in action table | `populate()` (closure bound to a concrete Editor instance) |

| `commands.py` | Built-in ex command table | `register_commands()` |

| `config.py` | yaterc (Python script-style config) loader | `YateConfig`, supports `register_theme` injection, `language_servers` declaration |

| `completion.py` / `prompt_completion.py` | Completion controller and prompt completion | `completion.py::CompletionFlows` (i.e. the type of `Editor.completion` at `editor.py:342`) |

| `keymaps/` | Pluggable keymap schemes | `base.py::Keymap/ActionContext`, `registry.py::KeymapSet`, `vsc.py`, `vim.py` |

| `editor_term/` | Built-in terminal: VT100/xterm emulator + cross-platform PTY | `emulator.py`, `pty_proc.py`, `shells.py` |

| `editor_lsp/` | UI-agnostic LSP client and manager | `client.py::LspClient`, `manager.py::LspManager` (didOpen/didChange/didSave/didClose, completion, diagnostics) |

| `editor_syntax/` | Syntax highlighting, routed by file type | `engine.py` → tree-sitter backend (`ts_backend/`) or regex backend (`regex_backend.py`), `.scm` query files |

| `keyproto/` | Key-chord model and Windows key-input driver (L0 leaf package, added/verified 2026-09-28) | `chords.py::KeyChord` + VK/modifier-bit constants, `aliases.py` (chord → Textual key name / → C0 byte), `legacy.py::event_to_raw` / `textual_key_to_raw`, `frames.py` (Windows Terminal `win32-input-mode` key-frame decoder), `driver_windows.py::YateWindowsDriver` |

| `editor_sprites/` | Screensaver sprite subsystem (L0 leaf package: pure data + pure rendering, no Textual/rich/IO, added/verified 2026-09-28) | `characters.py` (frame/palette registry for 27 characters, `character_names` / `get_character` / `shuffle_order`), `render.py::render_rows` / `walk_x`, `chars/` (24 character bitmap modules + shared `_shared.py`) |

| `services/` | Platform services | `extensions.py::ExtensionAPI` (extension script `setup(api)`), `workspace.py`, `fonts.py`, `user_setup.py`, `trust.py` (workspace trust gate), `shell.py`, `clipboard.py` (pyperclip safe fallback wrapper), `idle_tracker.py::IdleTracker` (screensaver idle polling, no timer/thread) |

| `*_flows.py` + `overlays.py` / `lsp_sync.py` | Flow modules extracted from `editor.py` (constructed by `Editor`, never import the UI layer in reverse) | `document_flows.py`, `window_flows.py`, `prompt_flows.py`, `shell_flows.py`, `extension_flows.py::ExtensionFlows` (extension loading + yaterc `language_servers` registration), `overlays.py::OverlayFlows` (palette / help / manual / diff push screen), `lsp_sync.py` |

| `extensions/` | Built-in extension examples | `python_lsp.py` (built-in Python LSP extension) + 6 `*.py.example` examples (batch / diff / fsharp / git / ini / yatesh syntax); C# and similar language highlighting belong to the **built-in** syntax layer (`editor_syntax/ts_backend/queries/csharp.scm`, etc.), not in this directory |

| Other | `logs.py` (crash/tracing), `paths.py::load_tcss` (packaged resource reader), `diagnostics.py`, `dist_meta.py` (parses its own Requires-Dist, shared by `--diag` and the PyInstaller spec), `resources/` (**`app.tcss` shell CSS**, fonts, manual/changelog docs, theme examples) | |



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

| `modals.py` | Help / Output overlay |

| `diffview.py::DiffScreen` / `DiffPane` | Two-way / three-way diff view (`DEFAULT_CSS = load_tcss("diff-view.tcss")`, pushed in by `overlays.py::OverlayFlows.open_diff`; one `DiffPane` per side) |

| `manual.py::MarkdownDocScreen` | Help manual / changelog viewer (references `$doc-hit-*` CSS variables) |

| `terminal.py::TerminalPanel` | Built-in terminal panel |

| `completion.py::CompletionPopup` | Completion popup |

| `screensaver.py::ScreensaverScreen` | Fullscreen screensaver (`ModalScreen`, sprite queue scheduling and self-dismissal; does not contain sprite data itself) |

| `scrollbars.py` | Slim scrollbar injected per widget instance (`apply_slim_scrollbars(widget)`) |

| `theme.py` | yate theme definition + `to_textual_theme()` bridge |



> `keys.py` no longer exists: the Textual key name → raw byte translation was verified on 2026-09-28 to have migrated to

> the L0 leaf package `yate/keyproto/legacy.py` (`event_to_raw` / `textual_key_to_raw`).

| `icons.py` | Nerd Font glyphs |



## 4. Event Flow: Key → Action → Command



```

focus widget ──unconsumed──► YateApp.on_key ──► Editor.handle_key(event)

                                              │ in order: modal / manual completion / terminal toggle /

                                              │ completion popup / vim ctrl+w prefix / alt+shift+p command palette /

                                              │ prompt_bar active → return False (other keys continue downstream)

                                              ▼

                     keyproto/legacy.py::event_to_raw()  (Textual key → raw byte)

                                              ▼

                     keymaps.active.handle_key(ActionContext(...))

                                              ▼

              keymap-bound action name → Editor.execute_action() looks up ActionRegistry

              ":command"        → Editor.run_command()     looks up CommandRegistry

```



The actual dispatch order and short-circuit points of `Editor.handle_key` (`editor.py:541-645`):



| # | Line | Branch | On hit |

| --- | --- | --- | --- |

| 1 | `editor.py:553-554` | Modal screen (`has_modal_screen()`) | `return False`, input belongs to the modal screen |

| 2 | `editor.py:575-579` | Manual completion (`ctrl+space` / `ctrl+@`) | `completion.request(manual=True)` |

| 3 | `editor.py:580-582` | Terminal toggle (`TOGGLE_KEYS`) | `terminal_panel.toggle()` |

| 4 | `editor.py:589-602` | Completion popup (`tab`/`enter`/`up`/`down`/`escape`) | Accept candidate / move up-down / close |

| 5 | `editor.py:605-606` | vim `ctrl+w` window prefix | `window_flows.try_window_prefix` |

| 6 | `editor.py:611-613` | `alt+shift+p` | `overlays.open_command_palette()` |

| 7 | `editor.py:614-617` | `prompt_bar.active_mode` | **early `return False`**: do not hijack keys while typing `:command` |

| 8 | `editor.py:622-637` | other global chords (`alt+shift+s` screensaver, `ctrl+shift+e` sidebar, `ctrl+1`, `ctrl+p`) and `explorer_focused` | each runs its action; when sidebar focused `return False` |

| 9 | `editor.py:638-645` | `event_to_raw()` → `handle_raw_key()` | enter active keymap scheme (see flowchart above) |



- The two registries are filled once in `YateApp.__init__` via `populate` / `register_commands`;

  extensions can append via `ExtensionAPI`.

- Keymap schemes are pluggable: `base`/`vsc`/`vim` under `keymaps/`, managed by `KeymapSet` for the active state.



## 5. Theme Bridging Mechanism



- `editor_view/theme.py::Theme` defines the chrome + syntax palette (8 built-in themes);

- `to_textual_theme()` generates a Textual `Theme` (named `yate-<name>`);

- In `YateApp.__init__` all bridges are registered into Textual, and `self.theme` is set as the active

  bridge, so all overlays (help/manual/palette…) share the theme automatically with zero switching;

- Custom themes: `set_theme` supports yaterc / `--theme-dir` / `--theme`

  (`register_theme` + `validate_theme` strict validation);

- Fallbacks for custom CSS variables like `$doc-hit-*` are in `app.py::get_theme_variable_defaults`

  (see `textual-framework-hooks.md` for details);

- Theme coloring is owned by the components themselves (R13): components subscribe via `theme.subscribe(listener)` to color themselves,

  `Editor` only calls `theme.set_theme(name)`; the screensaver screen's colors also go through CSS variables,

  the shell does not color it directly.



## 6. External Integrations



- **LSP**: `LspManager` is UI-agnostic; servers come from the yaterc `language_servers` declaration

  and the extension `api.lsp.register`; the editor hooks into four document lifecycle points

  (startup hook at `editor.py:433-434` → `extension_flows.py:49` `load_extensions()`

  and `:104` `register_configured_servers()`; headless `--diag` goes through

  `cli.py:379-380`), diagnostics drive UI redraw via the `on_event` callback.

- **Built-in terminal**: `pty_proc.py` starts a PTY → `emulator.py` drives the byte stream into a cell

  grid → `TerminalPanel` renders it.

- **Extension system**: `services/extensions.py::ExtensionLoader` loads `setup(api)`

  scripts, gated by `trust.py` workspace trust.

- **Windows key input**: `YateApp.get_driver_class()` returns `keyproto/driver_windows.py::YateWindowsDriver`

  on `win32` and when yaterc `key_protocol != "legacy"`

  ——the original Textual driver degrades key records into characters, so ctrl+number / `ctrl+`` are lost;

  the key-chord driver instead synthesizes canonical key names from the virtual keycodes + modifier bits recorded by the console.

- **Screensaver**: `services/idle_tracker.py::IdleTracker` is polled by `YateApp.on_event`,

  `poll_idle` (polled every second) checks against `screen_saver.interval` then runs the

  `toggle_screensaver` action; the screen is scheduled by `editor_view/screensaver.py::ScreensaverScreen`,

  sprite bitmaps come from `editor_sprites/`.



## 7. Tests and Toolchain



- **`tests/`**: pytest, 58 `test_*.py` files (as of 2026-10-05) mapped one-to-one to modules,

  including `test_architecture.py` (22 cases, guarding R1–R13 layering constraints);

  plus theme assertions (e.g. `test_theme_palettes.py`).

- **`tools/`**: standalone CLI tool set — `changelog/` (bilingual changelog generation via git + Gitee),

  `pack/` (icon packaging), `release/`, `smoke_test/` (scenario-based end-to-end smoke tests),

  `translate/` (Markdown doc translation CLI).
