# Plan D — Shell Slimming and Wiring

> Status: ✅ **Completed** (2026-09-22) · Predecessors: [Plan A](app-layering-refactoring-leaf-models-plan-a.md)–[C](app-layering-refactoring-functional-tables-plan-c.md) · Successor: [Plan E](app-layering-refactoring-tests-tools-plan-e.md)
> Gates (actually executed results): `python -c "import yate.app"` succeeds; `python -m pyright yate/` → **0 errors, 0 warnings**;
> `python -m yate --diag` prints normally. (Test migration belongs to Plan E.)
> Implementation results in §D.6.

---

## D.0 Background (pre-execution state, historical record)

1. `yate/app.py` was still a 2005-line "business + shell" hybrid: docs / panes / prompts / shell / LSP / theme /
   overlays / extensions all piled into `YateApp`; `TabBar` was even defined inside `app.py` and held a `YateApp`.
2. The workspace already had `yate/editor.py` (the `Editor` dispatch layer) but it was **not yet wired**, and a real import cycle existed:
   `yate/editor.py` imports `yate.actions`, while `yate/actions.py` imports `yate.editor`.
   The verification command `python -c "import yate.editor"` currently raises `ImportError` directly.
3. `yate/app_features/` (6 files) were thin delegations split out of `YateApp` at the time; their functionality has since landed in
   `Editor` / `ExplorerTree` / `TerminalPanel` / `CompletionController` /
   `load_startup_extensions` / `Editor._open_doc`, so the directory should be deleted wholesale.

**Goal**: slim `YateApp` down to ~150 lines, doing only "theme bridge + CSS + lifecycle + event forwarding + loading built-in tables";
all feature dispatch lands in `Editor` and its collaborators. Nature of changes = code moves + deletions, no behavior change.

---

## D.1 Cycle Breaking: `editor.py` no longer imports the built-in-table modules

| File | Action |
|---|---|
| `yate/editor.py` | Delete the two lines `from yate.actions import populate` and `from yate.commands import register_commands`, and delete the `populate(self.actions, self)` / `register_commands(self.commands, self)` calls in `__init__`. Keep `from yate.registries import ActionRegistry, CommandRegistry`; `self.actions = ActionRegistry()` / `self.commands = CommandRegistry()` are still created in `Editor.__init__` (empty tables) |
| `yate/app.py` | Loaded by the shell: `populate(self.editor.actions, self.editor)`, `register_commands(self.editor.commands, self.editor)` |

Rules: R5 (table modules → `editor.py` one-way), R7 (loading authority belongs to the shell).

---

## D.2 `yate/app.py` Rewrite (the only file this Plan allows major changes to)

Keep (and keep only) the following members:

| Member | Description |
|---|---|
| `ENABLE_COMMAND_PALETTE = False` | Disable Textual's built-in command palette |
| `CSS` | Layout CSS (`#body #sidebar #sidebar-head #explorer #editor-col #tabbar #breadcrumbs #bottom-dock #terminal-dock #bottom`), kept as-is |
| `__init__` | ① `self.title` ② `self.config` ③ theme bootstrap ④ construct `Editor` ⑤ load built-in tables |
| `editor: Editor` | The single business entry point |
| `compose()` | `yield from self.editor.compose()` |
| `on_mount()` | `await self.editor.on_mount()` |
| `on_unmount()` | `await self.editor.on_unmount()` |
| `on_key(event)` | `if self.editor.handle_key(event): event.stop(); event.prevent_default()` |
| `get_theme_variable_defaults()` | CSS variable defaults for the manual / changelog, kept as-is |
| `action_quit()` | `self.editor.quit()` |

Theme bootstrap (inside `__init__`, **must run before constructing `Editor`**, moved verbatim from `app.py:167-200`):
`theme.set_theme(wanted)` → `register_theme(theme.to_textual_theme(yt))` for each →
`self.theme = theme.textual_theme_name(...)` (falls back to `mocha` when the bridge is unavailable); error messages are still written to
`config.errors`.

Constructor signature unchanged (`cli.py` depends on it):
`YateApp(target=None, *, keymap=None, theme_name=None, config=None, ext_files=None, ext_dirs=None)`.

Deletions: the `TabBar` class (already in `editor_view/chrome.py`); the `docs` / `doc_index` / `search` / `doc` /
`buffer` / `focus_target` / `_message_owner` / `_replace_pending` / `welcome_visible` states;
and all methods beyond the table above (including `register_command` / `command_entries` / `action_entries` /
`mode_label` / `apply_terminal_height` / `terminal_height` / `shell_command` / `terminal_cwd` /
`spawn` / `terminal_factory` / `build_tabbar` / `render_breadcrumbs` / `_sync_explorer_visibility`
etc.).

`__all__` shrinks accordingly (no longer exports `CommandRegistry`; the `textual_key_to_raw` re-export
should also be deleted if unused — grep `tests/` and `tools/` usage first).

---

## D.3 `yate/editor.py` Gap Filling (moved from `app.py`)

| # | Action |
|---|---|
| 1 | **widget ids**: `TabBar(..., id="tabbar")`, `Breadcrumbs(..., id="breadcrumbs")`, `ExplorerTree(..., id="explorer")`, `TerminalPanel(..., id="terminal-dock")`, `StatusBar(..., id="statusbar")`. The shell CSS depends on these ids; miss one and the layout falls apart |
| 2 | In `on_mount()`, add the terminal initial state (formerly `app.py:1879-1880`): `self.terminal_panel.styles.height = self.config.terminal_height`, `self.terminal_panel.display = False` |
| 3 | Add `mode_label() -> tuple[str, str]`: a one-line delegation to `editor_view.statusbar.mode_chip(self.prompt_bar, self.keymaps)` (formerly `YateApp.mode_label`, reused by the status bar and the smoke script) |
| 4 | Delete the `focus_target`-related state (no consumers left) |
| 5 | Verify one by one that every external capability of `app.py` has a landing spot on `Editor`; confirmed present: `has_modal_screen`, `install_font`, `quit`, `run_command`, `page`, `insert_char`, `execute_action`, `prompt_completions`, `load_startup_services`, `show_manual` / `show_changelog` (`_open_doc`), `toggle_explorer` / `sync_explorer_visibility`, `refresh_explorer` / `set_show_hidden`, `select_keymap` / `toggle_keymap`, `set_theme` / `apply_theme`, `set_filetype`, `open_path` / `open_path_async` / `open_path_later`, `save_document` / `prompt_save_as`, `close_tab` / `cycle_tab` / `new_buffer`, `focus_explorer` / `focus_editor`, `handle_key` / `handle_raw_key`, `push_overlay` / `show_help` / both palettes, `show_diagnostics`. **For anything missing, port it in from the original `app.py` implementation, keeping behavior and wording identical** |
| 6 | Key events must not be dispatched twice: when `EditorView.on_key` calls `handle_key` and it returns `True`, it does `event.stop()`; when it returns `False`, the event bubbles up to `YateApp.on_key` and is dispatched a second time. Fix (pick one; the former is recommended): `EditorView.on_key` does `event.stop()` + `event.prevent_default()` regardless of return value (the editor view is the input sink; unconsumed keys should not bubble further); or `YateApp.on_key` checks `event.is_forwarded`/a handled flag first. **One keypress must trigger `handle_raw_key` exactly once** |

---

## D.4 Remaining Wiring

| File | Action |
|---|---|
| `yate/cli.py` | The `--diag` branch switches to `app.editor.load_startup_services()` and `diagnostics.print_report(app.editor)` (`diagnostics.py` has already been rewritten against `Editor`) |
| `yate/app_features/` | **Delete the entire directory** (`__init__.py`, `commands.py`, `completion.py`, `docs.py`, `explorer.py`, `terminal.py`), including `__pycache__` |
| `yate/__init__.py` | Add a line to the module docstring mentioning `:mod:yate.editor` (dispatch layer) and `:mod:yate.session` (session model) |

---

## D.5 Completion Check (self-check checklist)

- [x] Both `python -c "import yate.editor"` and `python -c "import yate.app"` run without error
- [x] `python -m pyright yate/` 0 diagnostics
- [x] `python -m yate --diag` prints normally, `python -m yate --version` normal
- [x] `grep -rn "app_features" yate/` is empty (tests/tools left to Plan E)
- [x] `yate/app.py` = **152 non-empty lines** (172 total; "≤ 170" measured by non-empty lines) —
  **2026-09-28 verification correction**: actually measured at **285 non-empty lines (329 total)**; the shell has since gained
  driver selection (`get_driver_class`), devtools bridging (R12), screen-saver idle polling, and external CSS loading (app.tcss);
  "≤ 170" no longer holds, but the responsibility boundary of "the shell implements no business operations" is unchanged.
- [x] No `import yate.app` inside `yate/` except `cli.py`

---

## D.6 Implementation Results (measured 2026-09-22)

| Item | Result |
|---|---|
| `yate/app.py` | 2005 lines → **152 lines**; at the time only `ENABLE_COMMAND_PALETTE` / `CSS` / `__init__` (title, config, theme bootstrap, constructing `Editor`, loading built-in tables) / `editor` / `compose` / `on_mount` / `on_unmount` / `on_key` / `get_theme_variable_defaults` / `action_quit` remained (**2026-09-28 verification addendum**: since then `_load_app_css()` / `get_driver_class()` / `watch_theme()` / `on_event()` / `poll_idle()` / `_report_unknown_screen_saver_characters()` / `idle_tracker` were added, CSS loaded from `yate/resources/app.tcss`, 285 lines; still a thin shell with "no business operations") |
| `yate/app_features/` | 6 files, 1070 lines, **all deleted** (`__init__` / `commands` / `completion` / `docs` / `explorer` / `terminal`) |
| Cycle breaking (D.1) | `yate/editor.py` no longer imports `yate.actions` / `yate.commands`; loading moved to `YateApp.__init__` (R7) |
| `yate/editor.py` | Newly created at **1245 non-empty lines** (1388 total), carrying all business operations from the original `app.py`; `KeyUi` / `ActionContext(self.session, self.key_ui)` built in `handle_key` / `execute_action` |
| Wiring (D.3) | All component ids attached: `#sidebar` `#sidebar-head` `#explorer` `#editor-col` `#tabbar` `#breadcrumbs` `#terminal-dock` `#statusbar`; `mode_label()` delegates to `statusbar.mode_chip()`; terminal initial `height = config.terminal_height` + `display = False` |
| cli (D.4) | `--diag` goes through `app.editor.load_startup_services()` and `diagnostics.print_report(app.editor)` |
| Combined gate | `pyright yate/` → 0 errors / 0 warnings; `python -m yate --diag`, `--version` normal |

**Unfinished items handed over**: migration of `app.<business-attribute>` usages in `tests/` and `tools/`, and `tests/test_architecture.py` rule updates
→ [Plan E](app-layering-refactoring-tests-tools-plan-e.md); user docs / CHANGELOG / architecture-rules doc sync → [Plan F](app-layering-refactoring-gate-docs-plan-f.md).

> **2026-09-23 audit re-check**: the non-empty line counts of `app.py` / `editor.py` were still 152 / 1245 (per the criterion in overview §1);
> **2026-09-28 verification correction**: actually measured at **285 / 1442** (329 / 1601 total lines); the numbers drift as subsystems grow;
> the widget id list in D.3 has been completed against the code — together with the container ids from `compose()`
> (`#body` `#bottom-dock` `#bottom`), see overview §4 R9.
