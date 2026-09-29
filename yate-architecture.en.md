# yate Architecture Overview

> Based on a review of the current code (the `yate/` package, a Textual terminal editor).
> Related doc: `textual-framework-hooks.md` (framework hook details).

## 1. Layering and Ownership

Dependencies are strictly one-directional: **cli → app → editor → sub-modules**; the UI-agnostic kernel
(editor_core, editor_lsp, editor_syntax, editor_term, keyproto,
editor_sprites, session, registries, services) sits at the end of the dependency chain.

```
__main__.py ──► cli.py::main() ──► YateApp (app.py) ──► Editor (editor.py)
                                                        │
   ┌──────────┬──────────┬──────────┬──────────┬──────────┬──────────┬─────────┐
editor_core/ editor_view/ keymaps/  editor_lsp/ editor_term/ editor_syntax/ services/
(editing     (Textual    (pluggable (LSP,       (PTY+       (syntax      (platform
 kernel,      widgets)    keymaps,   UI-free)    emulator)   highlight,   services:
 UI-free)                 w/                     UI-free)                workspace/
                          registry)                                      fonts/trust/
                                                                         shell/
                                                                         idle_tracker/
                                                                         extensions)
   └─ L1: session.py(document session + pane tree Leaf/Split/ViewState) / registries.py
   └─ L0 leaf packages: keyproto/(chord model + Windows driver) · editor_sprites/(screensaver sprites)
   └─ L4 resources: yate/resources/app.tcss (shell CSS, R9 frozen ids)
```

- **Entry** `yate/__main__.py` → `yate/cli.py::main()`: parses arguments, installs
  crash/trace logging, loads `yaterc` and the theme directory, lazily imports the TUI and then constructs
  `YateApp.run()`; `--diag` takes the headless diagnostic path (`yate/diagnostics.py`).
- **Shell** `yate/app.py::YateApp` (a Textual `App` subclass): deliberately thin, only handling
  the theme bridge, CSS (no longer an inline string; now a packaged resource `yate/resources/app.tcss`,
  read in by `_load_app_css()`), lifecycle (compose/on_mount/on_unmount),
  driver selection (`get_driver_class`: on Windows, swaps in the `keyproto` chord driver),
  idle probing (`on_event` feeds `IdleTracker`, `poll_idle` triggers the screensaver), and key-event fallback forwarding.
  On construction it creates `Editor` and runs `populate(self.editor.actions, self.editor)` /
  `register_commands(self.editor.commands, self.editor)` to fill the built-in tables
  (R7 rule: the table modules import editor; the editor must not import them back).
- **Core hub** `yate/editor.py::Editor`: holds `EditorSession`,
  `Workspace`, `LspManager`, `KeymapSet`, `PaneManager`,
  `CompletionController`, and the two registries; holds a back-reference `self.app`.
- **Architecture guard**: `tests/test_architecture.py` enforces the above layering at the test level
  (measured 2026-09-28: **all 20 cases pass**, R1–R13 + naming/T1/T2 guards).

## 2. Top-Level Module Responsibilities

| Module | Responsibility | Key classes/functions |
| --- | --- | --- |
| `editor_core/` | UI-agnostic editing kernel | `buffer.py::TextBuffer`, `document.py::Document`, `search.py::SearchEngine` |
| `session.py` | Document session model (tabs/active document/search) + **pane tree model** `Leaf` / `Split` / `ViewState` and pure tree operations, UI-free | `EditorSession`, `find_leaf` / `replace_node` / `remove_node` / `leaves` / `find_axis_split` |
| `registries.py` | Leaf module, two pure container registries | `ActionRegistry`, `CommandRegistry` |
| `actions.py` | Built-in action table | `populate()` (closures bind a concrete Editor instance) |
| `commands.py` | Built-in ex command table | `register_commands()` |
| `config.py` | yaterc (Python-script-style configuration) loading | `YateConfig`, supports `register_theme` injection and `language_servers` declarations |
| `completion.py` / `prompt_completion.py` | Completion controller and prompt completion | `CompletionController` |
| `keymaps/` | Pluggable keymap schemes | `base.py::Keymap/ActionContext`, `registry.py::KeymapSet`, `vsc.py`, `vim.py` |
| `editor_term/` | Built-in terminal: VT100/xterm emulator + cross-platform PTY | `emulator.py`, `pty_proc.py`, `shells.py` |
| `editor_lsp/` | UI-agnostic LSP client and manager | `client.py::LspClient`, `manager.py::LspManager` (didOpen/didChange/didSave/didClose, completion, diagnostics) |
| `editor_syntax/` | Syntax highlighting, routed by file type | `engine.py` → tree-sitter backend (`ts_backend/`) or regex backend (`regex_backend.py`), `.scm` query files |
| `keyproto/` | Chord model and Windows key input driver (L0 leaf package, added in the 2026-09-28 verification) | `chords.py::KeyChord` + VK/modifier constants, `aliases.py` (chord→Textual key name / →C0 bytes), `legacy.py::event_to_raw` / `textual_key_to_raw`, `driver_windows.py::YateWindowsDriver` |
| `editor_sprites/` | Screensaver sprite subsystem (L0 leaf package: pure data + pure rendering, no Textual/rich/IO, added in the 2026-09-28 verification) | `characters.py` (frame/palette registry of 27 characters, `character_names` / `get_character` / `shuffle_order`), `render.py::render_rows` / `walk_x`, `chars/` (24 character bitmap modules + shared `_shared.py`) |
| `services/` | Platform services | `extensions.py::ExtensionAPI` (extension script `setup(api)`), `workspace.py`, `fonts.py`, `user_setup.py`, `trust.py` (workspace trust gating), `shell.py`, `idle_tracker.py::IdleTracker` (screensaver idle tick, no timers/threads) |
| `extensions/` | Built-in extension examples | C# highlighting, Python LSP extension |
| Others | `logs.py` (crash/tracing), `paths.py`, `diagnostics.py`, `resources/` (**`app.tcss` shell CSS**, fonts, manual/changelog docs, theme examples) | |

## 3. editor_view/ Composition (Textual UI layer)

| File | Responsibility |
| --- | --- |
| `editor.py::EditorView` | Main editing surface: Rich rendering, syntax highlighting, selection/search overlays |
| `panes.py::PaneManager/PaneHost` | Editor-area pane management |
| `chrome.py` | TabBar / Breadcrumbs |
| `statusbar.py::StatusBar` | Status bar |
| `commandline.py::PromptBar` | Bottom command line / prompt bar |
| `explorer.py::ExplorerTree` | Side file browser |
| `palette.py::PaletteScreen` | quick-open / command palette |
| `modals.py` | Help / Output overlays |
| `manual.py::MarkdownDocScreen` | Help manual / changelog viewer (references `$doc-hit-*` CSS variables) |
| `terminal.py::TerminalPanel` | Built-in terminal panel |
| `completion.py::CompletionPopup` | Completion popup layer |
| `screensaver.py::ScreensaverScreen` | Full-screen screensaver (`ModalScreen`; schedules the sprite queue and self-resolves; contains no sprite data itself) |
| `scrollbars.py` | Slim scrollbars injected per widget instance (`apply_slim_scrollbars(widget)`) |
| `theme.py` | yate theme definitions + `to_textual_theme()` bridge |

> `keys.py` no longer exists: the Textual key name → raw byte translation was confirmed moved (2026-09-28 verification) to
> the L0 leaf package `yate/keyproto/legacy.py` (`event_to_raw` / `textual_key_to_raw`).
| `icons.py` | Nerd Font glyphs |

## 4. Event Flow: Keys → Actions → Commands

```
Focused widget ──unconsumed──► YateApp.on_key ──► Editor.handle_key(event)
                                              │ checks in order: modal / completion popup /
                                              │ terminal toggle / vim ctrl+w prefix /
                                              │ global chords (ctrl+p, alt+shift+p…)
                                              ▼
                     keyproto/legacy.py::event_to_raw()  (Textual key → raw bytes)
                                              ▼
                     keymaps.active.handle_key(ActionContext(...))
                                              ▼
              Keybinding action name → Editor.execute_action() looks up ActionRegistry
              ":command"        → Editor.run_command()    looks up CommandRegistry
```

- The two registries are filled once in `YateApp.__init__` by `populate` / `register_commands`;
  extensions can append via `ExtensionAPI`.
- Keymap schemes are pluggable: `base`/`vsc`/`vim` under `keymaps/`, with `KeymapSet` managing the active state.

## 5. Theme Bridging Mechanism

- `editor_view/theme.py::Theme` defines chrome + syntax palettes (8 built-in themes);
- `to_textual_theme()` generates a Textual `Theme` (named `yate-<name>`);
- In `YateApp.__init__`, all bridges are registered into Textual and `self.theme` is set to the active
  bridge, so all overlays (help/manual/palette…) automatically share the same theme with zero switching;
- Custom themes: `set_theme` supports yaterc / `--theme-dir` / `--theme`
  (`register_theme` + `validate_theme` strict validation);
- The fallback for custom CSS variables such as `$doc-hit-*` is in `app.py::get_theme_variable_defaults`
  (details in `textual-framework-hooks.md`);
- Theme coloring is owned by components themselves (R13): components subscribe via `theme.subscribe(listener)` and color themselves;
  `Editor` only calls `theme.set_theme(name)`; the screensaver's colors also go through CSS variables,
  and the shell does not color it directly.

## 6. External Integrations

- **LSP**: `LspManager` is UI-agnostic; servers come from yaterc `language_servers` declarations
  and extension `api.lsp.register`; the editor hooks in at four document lifecycle points
  (started by `editor.py::load_startup_services`); diagnostics drive UI redraws via `on_event` callbacks.
- **Built-in terminal**: `pty_proc.py` starts the PTY → `emulator.py` drives the byte stream into a cell
  grid → `TerminalPanel` renders it.
- **Extension system**: `services/extensions.py::ExtensionLoader` loads `setup(api)`
  scripts, gated by `trust.py` workspace trust.
- **Windows key input**: `YateApp.get_driver_class()` on `win32` returns
  `keyproto/driver_windows.py::YateWindowsDriver` when yaterc `key_protocol != "legacy"`
  — the original Textual driver degrades key records into characters, losing ctrl+digit / `ctrl+``;
  the chord driver instead synthesizes canonical key names from virtual-key codes + modifier bits recorded by the console.
- **Screensaver**: `services/idle_tracker.py::IdleTracker` is ticked by `YateApp.on_event`;
  `poll_idle` (polled every second) triggers the `toggle_screensaver` action once `screen_saver.interval` is reached;
  the visuals are scheduled by `editor_view/screensaver.py::ScreensaverScreen`, and the sprite bitmaps come from `editor_sprites/`.

## 7. Tests and Toolchain

- **`tests/`**: pytest, 47 `test_*.py` files (measured 2026-09-28) in one-to-one correspondence with modules,
  including `test_architecture.py` (20 cases guarding the R1–R13 layering constraints);
  plus theme assertions (e.g. `test_theme_palettes.py`).
- **`tools/`**: standalone CLI toolset — `changelog/` (git + Gitee bilingual
  changelog generation), `pack/` (icon packing), `release/`, `smoke_test/` (scenario-based
  end-to-end smoke tests).
