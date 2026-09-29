# Plan C — Functionalizing Tables and Flows: `populate` / `register_commands` / Completion / Extensions

> Status: ✅ **Completed** (working tree) · Predecessor: [Plan B](app-layering-refactoring-widget-selfhold-plan-b.md) · Successor: [Plan D](app-layering-refactoring-shell-wiring-plan-d.md)
> Gate: `python -m pyright yate/` 0 diagnostics; built-in tables can be loaded externally (no import cycles)

---

## C.1 Background (Before Refactoring)

1. Built-in action/command tables were written inside Feature classes in `app_features/commands.py`, invoked via host forwarding;
2. The completion flow (buffer completion, LSP completion, popup state, accept/cancel) was tangled between Features and widgets;
3. The extension system required a "host" object to register actions/commands; `api.app` exposed `YateApp`, coupling extensions tightly to the shell;
4. `Editor` (the dispatch layer) did not exist — "operations" were scattered across the 1875 lines of `YateApp`.

## C.2 Deliverables

| File | Form | Content |
|---|---|---|
| `yate/actions.py` | `def populate(registry: ActionRegistry, editor: Editor) -> None` | Built-in action table: editing actions go through `ctx.buffer`; session/view actions go through `editor.*` (save / open_prompt / find / palette / keymap switching…) |
| `yate/commands.py` | `def register_commands(registry: CommandRegistry, editor: Editor) -> None` | Built-in `:` command table (save / quit / set / theme / files / diagnostics / explorer / extension info…) |
| `yate/prompt_completion.py` | `def prompt_completions(...)`, `_command_completions()`, `_path_matches()` + module-level constants | Prompt-bar completion candidates (command names / paths) — a **stateless module**; allowed to import `editor_view.theme` (legacy coupling, see R11) |
| `yate/completion.py` | `class CompletionController` | Session-level completion flow: `request` / `schedule` (triggering and debouncing), LSP/buffer candidates, popup state, `accept`, `close` (cancel), private `_stale` (staleness check) |
| `yate/services/extensions.py` | `ExtensionContext` (dataclass), `ExtensionAPI`, `ExtensionLoader`, `load_startup_extensions(loader, config, *, ext_dirs, ext_files)` | `api.app` now exposes **`ExtensionContext`** (session / workspace / lsp / keymaps / actions / commands / message / run_shell / open_path / save), no longer dependent on the shell |
| `yate/editor.py` | `class Editor` | Dispatch layer: `compose` / `on_mount` / `on_unmount` / `handle_key` / `handle_raw_key` + save/open, panes, prompt, search-replace, theme, shell, LSP, overlays, extension loading |
| `yate/diagnostics.py` | `version_lines()`, `format_report(editor)`, `print_report(editor)` + 12 `_section_*` pure functions and `_enable_windows_ansi` / `_colorize_line` / `_kv` / `_package_version` | Changed from "objects that depend on YateApp" to a **collection of functions that receive `Editor`** |

## C.3 Design Highlights

1. **Tables = functions, not classes**: `populate()` / `register_commands()` only do "register into the registry", and can naturally be
   called freely by the shell (or tests); `actions.py` / `commands.py` import `yate.editor` **unidirectionally**, and the reverse is forbidden, guaranteeing acyclicity (R5).
2. **Flow extraction**: Session-level flows like completion, which "span buffer / LSP / popup / prompt bar", were split out of `Editor` into
   `yate/completion.py`, and candidate generation was further split into the pure function `prompt_completions()` — `Editor` calls it in one line.
3. **Extensions target a context, not the shell**: `ExtensionContext` is a dataclass; every capability an extension needs is an explicit field,
   decoupling extensions from `YateApp`; `load_startup_extensions()` also degenerated into a purely functional loading flow.
4. **Diagnostics are functions**: `format_report(editor)` / `print_report(editor)` are stateless; the cli directly calls `print_report(app.editor)`.

## C.4 Old → New Mapping

| Old | New |
|---|---|
| `app_features/commands.py::CommandsFeature` (339 lines) | `yate/commands.py::register_commands()` (203 lines; verified 2026-09-28: **242** non-empty lines) |
| `app_features/completion.py::CompletionFeature` (307 lines) | `yate/completion.py::CompletionController` (280 lines) + `yate/prompt_completion.py` (126 lines) |
| `app_features/docs.py` (59 lines) | `Editor._open_doc` / `EditorView` / `manual.py` |
| `app_features/explorer.py` (211 lines) | `ExplorerTree` (Plan B) |
| `app_features/terminal.py` (146 lines) | `TerminalPanel` (Plan B) |
| `app.register_command(...)` / `app.command_entries()` | `CommandRegistry.register/names/describe` |
| `api.app` → `YateApp` | `api.app` → `ExtensionContext` (user-visible change) |
| `AppDiagnostics(app)` | `print_report(editor)` / `format_report(editor)` |

> Line-count conventions follow the master plan §1: **non-empty lines** (2026-09-23 recheck values: `commands.py` total 251 / non-empty 203, `completion.py`
> total 310 / non-empty 280, `prompt_completion.py` total 139 / non-empty 126.
> **2026-09-28 verification correction (measured)**: `commands.py` total 297 / non-empty 242, `completion.py` total 355 / non-empty 322,
> `prompt_completion.py` total 146 / non-empty 133.)

## C.5 Acceptance Evidence

- `import yate.editor` succeeds (after Plan D breaks the cycle); `yate/editor.py` does not import `actions` / `commands`.
- `load_startup_extensions` takes `(loader, config, *, ext_dirs, ext_files)` and does not receive the shell.
- `python -m pyright yate/` → 0 diagnostics.
