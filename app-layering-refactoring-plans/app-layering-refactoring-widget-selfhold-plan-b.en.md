# Plan B — Widget Self-Ownership: `editor_view/*` Owns Its Own Behavior

> Status: ✅ **Completed** (working tree) · Predecessor: [Plan A](app-layering-refactoring-leaf-models-plan-a.md) · Successor: [Plan C](app-layering-refactoring-functional-tables-plan-c.md)
> Gate: `python -m pyright yate/` 0 diagnostics; `grep -rn "yate.editor\|yate.app" yate/editor_view/` is empty (R3)

---

## B.1 Background (Before the Refactoring)

Before the refactoring, widgets were only responsible for "drawing", while behavior (the new-file/rename/delete file flows, terminal start/stop, prompt bar submission, completion popup state, tab click hit-testing, breadcrumb truncation) was all handled on their behalf by `YateApp` or Features in `app_features/*`, forming a three-stage forwarding chain of `widget ← host method ← Feature`, so any behavioral change had to pass through three layers.

## B.2 Deliverables and "Self-Owned Behavior"

| Module | Form | Self-owned behavior | Collaborators / callbacks injected via constructor |
|---|---|---|---|
| `chrome.py` | `TabBar(Static)` | Tab row rendering, mouse hit-testing (`_regions`), `refresh_tabs()` | `EditorSession`, `on_activate: Callable[[Document], None]` |
| | `Breadcrumbs(Static)` | `crumb_parts()` / `build(width)` truncation / `refresh_crumbs()` | `EditorSession`, `Workspace` |
| | `sidebar_head_text()` | Sidebar title text (pure function) | — |
| `commandline.py` | `CommandInput(Input)` | Input history (`push_history` / cursor backtracking), bash-style Tab completion state | Owning `PromptBar` |
| | `PromptBar(Horizontal)` | Prompt-mode state machine (`activate` / `idle` / `write`), submit/cancel dispatch, input history, Tab completion state | `completer: PromptCompleter` (`Callable[[str, str], list[str]]`, not a Protocol), `on_cancel`, `focus_editor`, `refresh` (stored internally as `refresh_ui` to avoid clashing with `Widget.refresh`) |
| `explorer.py` | `ExplorerTree(Tree)` | The **complete flows** for new file `a` / new directory `A` / rename `r` / delete `d` (including `session.close_under`, `retarget`, refresh, hidden-file toggle) | `EditorSession`, `Workspace`, `PromptBar`; `open_path`, `focus_editor`, `window_prefix` |
| `terminal.py` | `TerminalPanel(Vertical)` | Show/hide, `apply_height()`, starting and restarting the shell, title bar | `YateConfig`, `Workspace`, `PromptBar`, `focus_editor`; **`view_factory` is the test injection point** (production: `None`) |
| | `TerminalView(Widget)` | PTY process lifecycle, VT emulator, scrolling, key/paste/mouse-wheel handling | Owning `TerminalPanel` |
| `panes.py` | `PaneManager` | Pane tree operations (split / close / only / focus direction / resize / equalize), `active_view` | `EditorSession`, `Document`; `is_mounted` / `after_pane_focus` / `focus_explorer` |
| | `PaneHost(Widget)` | Building/coordinating child widgets according to the `PaneManager` tree, applying sizes | `PaneManager`, `make_view: Callable[[int], EditorView]` |
| `session.py` (L1; formerly `editor_view/pane_types.py`, sunk to `yate/session.py` under Plan G on 2026-09-23, see [Plan G](app-layering-refactoring-pane-model-to-session-plan-g.md)) | `ViewState` / `Leaf` / `Split` + pure functions | Pane tree data structures and pure operations (`leaves` / `find_leaf` / `replace_node` / `remove_node` / `find_axis_split`) | — |
| `statusbar.py` | `StatusBar(Static)` | Status line content (mode, file, row/col, LSP echo) | `EditorSession`, `LspManager`, `KeymapSet`, `PromptBar`, `ExtensionLoader` |
| | `mode_chip(prompt, keymaps)` | Mode chip (pure function, reused by the status bar and smoke scripts) | — |
| `modals.py` | `_OverlayScreen` / `HelpScreen` / `OutputScreen` | Overlay shell, keybinding reference, shell output viewer | `KeymapSet`, `CommandRegistry` (help); title/output/return code (output) |
| `palette.py` | `PaletteScreen(ModalScreen)` | File/command palette: fuzzy matching, candidate building, execution | `Workspace`, `CommandRegistry`, `ActionRegistry`; `open_path` / `focus_editor` / `execute_action` / `run_command` / `refresh` |
| | `fuzzy_match()` / `_walk()` | Pure-function utilities | — |
| `editor.py` (view) | `EditorView(ScrollView)` | Text rendering, cursor/selection, forwarding key presses to `handle_key` | `leaf_id`, `PaneRegistry` (**the only remaining Protocol**), `EditorSession`, `LspManager`, `KeymapSet`, `handle_key` |
| `theme.py` / `icons.py` / `manual.py` / `scrollbars.py` / `screensaver.py` | Themes, icons, manual screen, slim scrollbar injection, screensaver canvas | Self-owned pure logic | — |
| ~~`keys.py`~~ | Key name conversion | **2026-09-28 verification fix**: this module has been moved out of L2 and is now L0 `yate/keyproto/legacy.py` (`textual_key_to_raw` is re-exported by `app.py`) | — |

## B.3 Design Points

1. **Behavior follows the component**: `ExplorerTree` completes "rename → `session.retarget` → refresh" on its own, and `TerminalPanel` completes "start → exit → restart on keypress" on its own; there is no longer any intermediate Feature forwarding.
2. **Inject concrete collaborators or callbacks**: components only receive **concrete objects** such as `EditorSession` / `Workspace` / `PromptBar`, or `Callable` callbacks; when they need to reach upward into the editor, they use callbacks (`open_path` / `focus_editor` / `execute_action`), so `editor_view/*` never imports `yate.editor` / `yate.app` (R3).
3. **Test injection points live on the components**: `TerminalPanel.view_factory` allows tests to substitute the PTY; `PromptBar.completer` is a function alias rather than a protocol, so tests can pass a lambda directly.
4. **`PaneRegistry` is the sole exception**: there is a structural cycle between `PaneHost` and `EditorView`, broken by a method-level narrow Protocol (R2 whitelist).

## B.4 Old → New Mapping

| Old | New |
|---|---|
| `app.build_tabbar(widget)` / `app.tabbar` (`TabBar` defined in `app.py`) | `yate/editor_view/chrome.py::TabBar`, with `Editor` holding `self.tabbar` (`id="tabbar"`) |
| `app.render_breadcrumbs(widget)` | `Breadcrumbs.build(width)` |
| `app.explorer_feature.*` | Self-owned by `ExplorerTree` |
| `app.terminal_feature.*` / `app.spawn()` / `app._terminal_factory` | `TerminalPanel.toggle/open/close/apply_height` + `view_factory` |
| `app.docs_feature.*` | `Editor._open_doc` / `EditorView` |
| `app.completion_ctl` (Feature) | `CompletionController` (Plan C) + `CompletionPopup` (this Plan) |
| Prompt-bar driving inside Features | Submit/cancel self-owned by `PromptBar` |

## B.5 Acceptance Evidence

- `yate/editor_view/*` contains no `import yate.editor` / `import yate.app`.
- All ids required by the shell CSS are passed in when `Editor` is constructed: `#sidebar` `#sidebar-head` `#explorer` `#editor-col` `#tabbar` `#breadcrumbs` `#terminal-dock` `#statusbar`, plus the container ids `#body` / `#bottom-dock` / `#bottom` in `compose()`
  (see [Plan D](app-layering-refactoring-shell-wiring-plan-d.md) §D.3 and the master plan §4 R9).
- **2026-09-23 audit re-check**: the constructor signatures and self-owned methods of every widget in this table were verified one by one against the code and found consistent.
- `python -m pyright yate/` → 0 diagnostics.
