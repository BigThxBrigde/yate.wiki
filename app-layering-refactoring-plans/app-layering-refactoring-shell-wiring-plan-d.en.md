# Plan D — Shell Slimming and Wiring


> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: the document's self-description matches the code artifacts.

> Gates (actual execution results): `python -c "import yate.app"` succeeded; `python -m pyright yate/` → **0 errors, 0 warnings**;

> `python -m yate --diag` output normally. (Test migration belongs to Plan E.)

> See §D.6 for implementation results.



---



## D.0 Background (pre-execution state, historical record)



1. `yate/app.py` is still a 2005-line "business + shell" hybrid: docs / panes / prompts / shell / LSP / themes /

   overlays / extensions are all stacked inside `YateApp`; `TabBar` is even defined in `app.py` and holds `YateApp`.

2. The workspace already has `yate/editor.py` (the `Editor` dispatch layer) but it is **not yet wired up**, and there is a real import cycle:

   `yate/editor.py` imports `yate.actions`, while `yate/actions.py` imports `yate.editor`.

   Verification command `python -c "import yate.editor"` currently fails directly with `ImportError`.

3. `yate/app_features/` (6 files) were the thin delegations originally split out from `YateApp`; their functionality has now respectively landed in

   `Editor` / `ExplorerTree` / `TerminalPanel` / `CompletionController` /

   `load_startup_extensions` / `Editor._open_doc`, so the directory should be deleted wholesale.



**Goal**: slim `YateApp` down to about 150 lines, doing only "theme bridge + CSS + lifecycle + event forwarding + load built-in tables";

all functional dispatch lands in `Editor` and its collaborators. The nature of the change = code relocation + deletion, no behavioral change.



---



## D.1 Breaking the cycle: `editor.py` no longer imports the built-in table modules



| File | Action |
|---|---|
| `yate/editor.py` | Remove the two lines `from yate.actions import populate` and `from yate.commands import register_commands`, and remove the `populate(self.actions, self)` / `register_commands(self.commands, self)` calls in `__init__`. Keep `from yate.registries import ActionRegistry, CommandRegistry`; `self.actions = ActionRegistry()` / `self.commands = CommandRegistry()` are still created in `Editor.__init__` (empty tables) |
| `yate/app.py` | Loaded by the shell: `populate(self.editor.actions, self.editor)`, `register_commands(self.editor.commands, self.editor)` |



Rules: R5 (table module → `editor.py` single direction), R7 (loading authority belongs to the shell).



---



## D.2 `yate/app.py` rewrite (the only heavily-modified file permitted in this Plan)



Keep (and keep only) the following members:



| Member | Description |
|---|---|
| `ENABLE_COMMAND_PALETTE = False` | Disable Textual's built-in command palette |
| `CSS` | Layout CSS (`#body #sidebar #sidebar-head #explorer #editor-col #tabbar #breadcrumbs #bottom-dock #terminal-dock #bottom`), preserved verbatim |
| `__init__` | ① `self.title` ② `self.config` ③ theme bootstrap ④ construct `Editor` ⑤ load built-in tables |
| `editor: Editor` | The sole business entry point |
| `compose()` | `yield from self.editor.compose()` |
| `on_mount()` | `await self.editor.on_mount()` |
| `on_unmount()` | `await self.editor.on_unmount()` |
| `on_key(event)` | `if self.editor.handle_key(event): event.stop(); event.prevent_default()` |
| `get_theme_variable_defaults()` | CSS variable defaults for the manual / changelog, preserved verbatim |
| `action_quit()` | `self.editor.quit()` |



Theme bootstrap (inside `__init__`, **must be before constructing `Editor`**, moved verbatim from `app.py:167-200`):

`theme.set_theme(wanted)` → register each `register_theme(theme.to_textual_theme(yt))` →

`self.theme = theme.textual_theme_name(...)` (falls back to `mocha` if the bridge is unavailable); error messages are still written to

`config.errors`.



Constructor signature stays unchanged (depended on by `cli.py`):

`YateApp(target=None, *, keymap=None, theme_name=None, config=None, ext_files=None, ext_dirs=None)`.



Remove: the `TabBar` class (now in `editor_view/chrome.py`), and state such as `docs` / `doc_index` / `search` / `doc` /

`buffer` / `focus_target` / `_message_owner` / `_replace_pending` / `welcome_visible`,

plus all methods outside the table above (including `register_command` / `command_entries` / `action_entries` /

`mode_label` / `apply_terminal_height` / `terminal_height` / `shell_command` / `terminal_cwd` /

`spawn` / `terminal_factory` / `build_tabbar` / `render_breadcrumbs` / `_sync_explorer_visibility`

and so on).



`__all__` shrinks accordingly (no longer exports `CommandRegistry`; also remove the re-export of `textual_key_to_raw` if unused —

first grep to confirm usage in `tests/` and `tools/`).



---



## D.3 `yate/editor.py` gap-filling (relocated from `app.py`)



| # | Action |
|---|---|
| 1 | **widget ids**: `TabBar(..., id="tabbar")`, `Breadcrumbs(..., id="breadcrumbs")`, `ExplorerTree(..., id="explorer")`, `TerminalPanel(..., id="terminal-dock")`, `StatusBar(..., id="statusbar")`. The shell CSS depends on these ids; miss one and the layout falls apart |
| 2 | In `on_mount()` add the terminal initial state (originally `app.py:1879-1880`): `self.terminal_panel.styles.height = self.config.terminal_height`, `self.terminal_panel.display = False` |
| 3 | Add `mode_label() -> tuple[str, str]`: a one-line delegation to `editor_view.statusbar.mode_chip(self.prompt_bar, self.keymaps)` (originally `YateApp.mode_label`, reused by the status bar and smoke scripts) |
| 4 | Remove `focus_target` related state (no consumers remain) |
| 5 | Check one by one that every external capability of `app.py` has a landing spot on `Editor`; already confirmed present: `has_modal_screen`, `install_font`, `quit`, `run_command`, `page`, `insert_char`, `execute_action`, `prompt_completions`, `load_startup_services`, `show_manual` / `show_changelog` (`_open_doc`), `toggle_explorer` / `sync_explorer_visibility`, `refresh_explorer` / `set_show_hidden`, `select_keymap` / `toggle_keymap`, `set_theme` / `apply_theme`, `set_filetype`, `open_path` / `open_path_async` / `open_path_later`, `save_document` / `prompt_save_as`, `close_tab` / `cycle_tab` / `new_buffer`, `focus_explorer` / `focus_editor`, `handle_key` / `handle_raw_key`, `push_overlay` / `show_help` / the two palettes, `show_diagnostics`. **Fill in any missing ones per `app.py`'s original implementation, keeping behavior and wording consistent** |
| 6 | Key events must not be dispatched twice: after `EditorView.on_key` calls `handle_key`, returning `True` triggers `event.stop()`; when returning `False`, the event bubbles up to `YateApp.on_key` and is dispatched again. Fix (pick one, prefer the former): `EditorView.on_key` always does `event.stop()` + `event.prevent_default()` regardless of return value (the editor view is the input endpoint; unconsumed keys should not bubble further); or `YateApp.on_key` first checks `event.is_forwarded` / a processed flag. **Must guarantee one keypress triggers `handle_raw_key` exactly once** |



---



## D.4 Remaining wiring



| File | Action |
|---|---|
| `yate/cli.py` | The `--diag` branch changes to `app.editor.load_startup_services()` and `diagnostics.print_report(app.editor)` (`diagnostics.py` has already been rewritten for `Editor`) |
| `yate/app_features/` | **Delete the entire directory** (`__init__.py`, `commands.py`, `completion.py`, `docs.py`, `explorer.py`, `terminal.py`), including `__pycache__` |
| `yate/__init__.py` | Add a line to the module docstring for `:mod:yate.editor` (dispatch layer) and `:mod:yate.session` (session model) |



---



## D.5 Completion check (self-check list)



- [x] `python -c "import yate.editor"`, `python -c "import yate.app"` both error-free

- [x] `python -m pyright yate/` 0 diagnostics

- [x] `python -m yate --diag` prints normally, `python -m yate --version` normal

- [x] `grep -rn "app_features" yate/` is empty (tests/tools left to Plan E)

- [x] `yate/app.py` = **152 non-empty lines** (total 172; "≤ 170" by non-empty-line count) —

  **2026-09-28 verification correction**: measured **285 non-empty lines (total 329)**; the shell subsequently added driver selection

  (`get_driver_class`), devtools bridging (R12), screensaver idle polling and external CSS loading (app.tcss),

  so "≤ 170" no longer holds, but the responsibility boundary of "the shell implements no business operations" stays unchanged.

- [x] Within `yate/`, except `cli.py`, there is no `import yate.app`



---



## D.6 Implementation results (measured 2026-09-22)



| Item | Result |
|---|---|
| `yate/app.py` | 2005 lines → **152 lines**; at the time only `ENABLE_COMMAND_PALETTE` / `CSS` / `__init__` (title, config, theme bootstrap, construct `Editor`, load built-in tables) / `editor` / `compose` / `on_mount` / `on_unmount` / `on_key` / `get_theme_variable_defaults` / `action_quit` remained (**2026-09-28 verification note**: subsequently added `_load_app_css()` / `get_driver_class()` / `watch_theme()` / `on_event()` / `poll_idle()` / `_report_unknown_screen_saver_characters()` / `idle_tracker`, CSS loaded from `yate/resources/app.tcss`, 285 lines; still a thin shell with "no business operations") |
| `yate/app_features/` | 6 files, 1070 lines **all deleted** (`__init__` / `commands` / `completion` / `docs` / `explorer` / `terminal`) |
| Cycle break (D.1) | `yate/editor.py` no longer imports `yate.actions` / `yate.commands`; instead loaded by `YateApp.__init__` (R7) |
| `yate/editor.py` | Newly created, **1245 non-empty lines** (total 1388), carrying all of the original `app.py` business operations; `KeyUi` / `ActionContext(self.session, self.key_ui)` are constructed at `handle_key` / `execute_action` |
| Wiring (D.3) | All component ids attached: `#sidebar` `#sidebar-head` `#explorer` `#editor-col` `#tabbar` `#breadcrumbs` `#terminal-dock` `#statusbar`; `mode_label()` delegates to `statusbar.mode_chip()`; terminal initial `height = config.terminal_height` + `display = False` |
| cli (D.4) | `--diag` goes through `app.editor.load_startup_services()` and `diagnostics.print_report(app.editor)` |
| Combined gates | `pyright yate/` → 0 errors / 0 warnings; `python -m yate --diag`, `--version` normal |



**Unfinished items handed off**: migration of `app.<business attribute>` in `tests/` and `tools/`, and `tests/test_architecture.py` rule updates

→ [Plan E](app-layering-refactoring-tests-tools-plan-e.md); user docs / CHANGELOG / architecture rule docs sync → [Plan F](app-layering-refactoring-gate-docs-plan-f.md).



> **2026-09-23 audit review**: the non-empty line counts of `app.py` / `editor.py` remain 152 / 1245 (counting basis see master plan §1);

> **2026-09-28 verification correction**: measured **285 / 1442** (total lines 329 / 1601), values drift as subsequent subsystems grow;

> The D.3 widget id list has been completed per the code — together with the container ids of `compose()`

> (`#body` `#bottom-dock` `#bottom`) see master plan §4 R9.
