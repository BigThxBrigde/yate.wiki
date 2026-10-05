# Plan B — Self-contained components: `editor_view/*` owns its own behavior



> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: documentation claims are consistent with code artifacts.

> Gate: `python -m pyright yate/` 0 diagnostics; `grep -rn "yate.editor\|yate.app" yate/editor_view/` is empty (R3)



---



## B.1 Background (before the refactoring)



Before the refactoring, the widget was only responsible for "drawing"; behavior (create/rename/delete file flows, terminal start/stop, prompt-bar submission, completion popup state, tab click hit-testing, breadcrumb truncation) was all handled by Features in `YateApp` or `app_features/*`, forming a three-stage forwarding chain `widget ← host method ← Feature`, where any behavior change had to pass through three layers.



## B.2 Deliverables and "self-contained behavior"



| Module | Form | Self-contained behavior | Collaborators / callbacks injected at construction |
|---|---|---|---|
| `chrome.py` | `TabBar(Static)` | tab-bar rendering, mouse hit-testing (`_regions`), `refresh_tabs()` | `EditorSession`, `on_activate: Callable[[Document], None]` |
| | `Breadcrumbs(Static)` | `crumb_parts()` / `build(width)` truncation / `refresh_crumbs()` | `EditorSession`, `Workspace` |
| | `sidebar_head_text()` | sidebar header text (pure function) | — |
| `commandline.py` | `CommandInput(Input)` | input history (`push_history` / cursor recall), bash-style Tab completion state | owning `PromptBar` |
| | `PromptBar(Horizontal)` | prompt-mode state machine (`activate` / `idle` / `write`), submit/cancel dispatch, input history, Tab completion state | `completer: PromptCompleter` (`Callable[[str, str], list[str]]`, not a Protocol), `on_cancel`, `focus_editor`, `refresh` (stored internally as `refresh_ui` to avoid clashing with `Widget.refresh`) |
| `explorer.py` | `ExplorerTree(Tree)` | **complete flow** for new file `a` / new directory `A` / rename `r` / delete `d` (including `session.close_under`, `retarget`, refresh, hidden-file toggle) | `EditorSession`, `Workspace`, `PromptBar`; `open_path`, `focus_editor`, `window_prefix` |
| `terminal.py` | `TerminalPanel(Vertical)` | show/hide, `apply_height()`, start and restart shell, title bar | `YateConfig`, `Workspace`, `PromptBar`, `focus_editor`; **`view_factory` is the test injection point** (production is `None`) |
| | `TerminalView(Widget)` | PTY process lifecycle, VT emulator, scrolling, key/paste/wheel | owning `TerminalPanel` |
| `panes.py` | `PaneManager` | pane-tree operations (split / close / only / focus direction / resize / equalize), `active_view` | `EditorSession`, `Document`; `is_mounted` / `after_pane_focus` / `focus_explorer` |
| | `PaneHost(Widget)` | build/coordinate child widgets per `PaneManager`'s tree, apply sizing | `PaneManager`, `make_view: Callable[[int], EditorView]` |
| `session.py` (L1; formerly `editor_view/pane_types.py`, sunk down to `yate/session.py` on 2026-09-23 via Plan G, see [Plan G](app-layering-refactoring-pane-model-to-session-plan-g.md)) | `ViewState` / `Leaf` / `Split` + pure functions | pane-tree data structure and pure operations (`leaves` / `find_leaf` / `replace_node` / `remove_node` / `find_axis_split`) | — |
| `statusbar.py` | `StatusBar(Static)` | status-line content (mode, file, row/col, LSP echo) | `EditorSession`, `LspManager`, `KeymapSet`, `PromptBar`, `ExtensionLoader` |
| | `mode_chip(prompt, keymaps)` | mode label (pure function, reused by status bar and smoke scripts) | — |
| `modals.py` | `_OverlayScreen` / `HelpScreen` / `OutputScreen` | overlay shell, shortcut reference, shell output viewer | `KeymapSet`, `CommandRegistry` (help); title/output/return code (output) |
| `palette.py` | `PaletteScreen(ModalScreen)` | file/command palette: fuzzy matching, candidate construction, execution | `Workspace`, `CommandRegistry`, `ActionRegistry`; `open_path` / `focus_editor` / `execute_action` / `run_command` / `refresh` |
| | `fuzzy_match()` / `_walk()` | pure-function utilities | — |
| `editor.py` (view) | `EditorView(ScrollView)` | text rendering, cursor/selection, key forwarding to `handle_key` | `leaf_id`, `PaneRegistry` (**the only retained Protocol**), `EditorSession`, `LspManager`, `KeymapSet`, `handle_key` |
| `theme.py` / `icons.py` / `manual.py` / `scrollbars.py` / `screensaver.py` | themes, icons, manual screen, slim scrollbar injection, screensaver view | self-contained pure logic | — |
| ~~`keys.py`~~ | key-name conversion | **2026-09-28 audit correction**: this module has been moved out of L2 and is now L0 `yate/keyproto/legacy.py` (`textual_key_to_raw` is re-exported by `app.py`) | — |



## B.3 Design points



1. **Behavior travels with the component**: `ExplorerTree` completes "rename → `session.retarget` → refresh" on its own, and `TerminalPanel` completes "start → exit → key-restart" on its own; there is no longer any intermediate Feature forwarding.

2. **Inject concrete collaborators or callbacks**: components only take **concrete objects** such as `EditorSession` / `Workspace` / `PromptBar`, or `Callable` callbacks; when they need to reach upward to the editor they use callbacks (`open_path` / `focus_editor` / `execute_action`), so `editor_view/*` never imports `yate.editor` / `yate.app` (R3).

3. **Test injection points remain on the component**: `TerminalPanel.view_factory` lets tests substitute the PTY; `PromptBar.completer` is a function alias rather than a protocol, so tests can pass a lambda directly.

4. **`PaneRegistry` is the only exception**: there is a structural cycle between `PaneHost` and `EditorView`, broken by a method-level narrow Protocol (R2 whitelist).



## B.4 Old → new mapping



| Old | New |
|---|---|
| `app.build_tabbar(widget)` / `app.tabbar` (`TabBar` defined in `app.py`) | `yate/editor_view/chrome.py::TabBar`, `Editor` holds `self.tabbar` (`id="tabbar"`) |
| `app.render_breadcrumbs(widget)` | `Breadcrumbs.build(width)` |
| `app.explorer_feature.*` | `ExplorerTree` self-contained |
| `app.terminal_feature.*` / `app.spawn()` / `app._terminal_factory` | `TerminalPanel.toggle/open/close/apply_height` + `view_factory` |
| `app.docs_feature.*` | `Editor._open_doc` / `EditorView` |
| `app.completion_ctl` (Feature) | `CompletionController` (Plan C) + `CompletionPopup` (this Plan) |
| prompt-bar driving in Features | `PromptBar` self-contained submit/cancel |



## B.5 Acceptance evidence



- `yate/editor_view/*` has no `import yate.editor` / `import yate.app`.

- All ids relied on by the shell CSS are passed in when `Editor` is constructed: `#sidebar` `#sidebar-head` `#explorer` `#editor-col` `#tabbar` `#breadcrumbs` `#terminal-dock` `#statusbar`, plus the container ids in `compose()`: `#body` / `#bottom-dock` / `#bottom` (see [Plan D](app-layering-refactoring-shell-wiring-plan-d.md) §D.3 and the master plan §4 R9).

- **2026-09-23 audit review**: the constructor signatures and self-contained methods of all widgets in this table were verified line by line against the code and found consistent.

- `python -m pyright yate/` → 0 diagnostics.
