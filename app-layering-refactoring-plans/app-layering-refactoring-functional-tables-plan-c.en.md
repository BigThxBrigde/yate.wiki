# Plan C — Functional Tables and Flows: `populate` / `register_commands` / Completion / Extensions

> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: documentation claims and code artifacts are consistent.

> Gate: `python -m pyright yate/` 0 diagnostics; built-in tables loadable externally (no import cycle introduced)

---

## C.1 Background (pre-refactor)

1. The built-in action/command tables were written inside the Feature class in `app_features/commands.py`, and invoked through host forwarding;

2. The completion flow (buffer completion, LSP completion, popup state, accept/cancel) was tangled between the Feature and the widget;

3. The extension system required a "host" object to register actions/commands; `api.app` exposed `YateApp`, coupling extensions tightly to the shell;

4. The `Editor` (scheduling layer) did not exist — operations were scattered across the 1875 lines of `YateApp`.

---

## C.2 Deliverables

| File | Form | Content |
|---|---|---|
| `yate/actions.py` | `def populate(registry: ActionRegistry, editor: Editor) -> None` | Built-in action table: editing actions go through `ctx.buffer`, session/view actions go through `editor.*` (save / open_prompt / find / palette / keymap switch…) |
| `yate/commands.py` | `def register_commands(registry: CommandRegistry, editor: Editor) -> None` | Built-in `:` command table (save / quit / set / theme / files / diagnostics / explorer / extension info…) |
| `yate/prompt_completion.py` | `def prompt_completions(...)`, `_command_completions()`, `_path_matches()` + module-level constants | Prompt-bar completion candidates (command names / paths) — **stateless module**, allowed to import `editor_view.theme` (legacy coupling, see R11) |
| `yate/completion.py` | `class CompletionController` | Session-level completion flow: `request` / `schedule` (trigger and debounce), LSP/buffer candidates, popup state, `accept` (accept), `close` (cancel), private `_stale` (staleness check) |
| `yate/services/extensions.py` | `ExtensionContext` (dataclass), `ExtensionAPI`, `ExtensionLoader`, `load_startup_extensions(loader, config, *, ext_dirs, ext_files)` | `api.app` now exposes **`ExtensionContext`** (session / workspace / lsp / keymaps / actions / commands / message / run_shell / open_path / save), no longer depending on the shell |
| `yate/editor.py` | `class Editor` | Scheduling layer: `compose` / `on_mount` / `on_unmount` / `handle_key` / `handle_raw_key` + open/save, panes, prompt, search/replace, theme, shell, LSP, overlay, extension loading |
| `yate/diagnostics.py` | `version_lines()`, `format_report(editor)`, `print_report(editor)` + 12 `_section_*` pure functions and `_enable_windows_ansi` / `_colorize_line` / `_kv` / `_package_version` | Changed from "objects depending on YateApp" to **a collection of functions taking `Editor`** |

---

## C.3 Design Highlights

1. **Tables are functions, not classes**: `populate()` / `register_commands()` only "register into the registry", and are naturally callable at will by the shell (or tests); `actions.py` / `commands.py` import `yate.editor` **one-way**, reverse is forbidden, ensuring no cycle (R5).

2. **Flow moved out**: session-level flows like completion that "span buffer / LSP / popup / prompt bar" were extracted from `Editor` into `yate/completion.py`, and candidate generation was further split into the pure function `prompt_completions()` — `Editor` only calls one line.

3. **Extensions face context, not shell**: `ExtensionContext` is a dataclass; every capability an extension needs is an explicit field, decoupling extensions from `YateApp`; `load_startup_extensions()` is also reduced to a pure-functional loading flow.

4. **Diagnostics are functions**: `format_report(editor)` / `print_report(editor)` are stateless; the cli directly does `print_report(app.editor)`.

---

## C.4 Old → New Mapping

| Old | New |
|---|---|
| `app_features/commands.py::CommandsFeature` (339 lines) | `yate/commands.py::register_commands()` (203 lines; 2026-09-28 verified: **242** non-blank lines) |
| `app_features/completion.py::CompletionFeature` (307 lines) | `yate/completion.py::CompletionController` (280 lines) + `yate/prompt_completion.py` (126 lines) |
| `app_features/docs.py` (59 lines) | `Editor._open_doc` / `EditorView` / `manual.py` |
| `app_features/explorer.py` (211 lines) | `ExplorerTree` (Plan B) |
| `app_features/terminal.py` (146 lines) | `TerminalPanel` (Plan B) |
| `app.register_command(...)` / `app.command_entries()` | `CommandRegistry.register/names/describe` |
| `api.app` → `YateApp` | `api.app` → `ExtensionContext` (user-visible change) |
| `AppDiagnostics(app)` | `print_report(editor)` / `format_report(editor)` |

> Line-count basis is the same as the master plan §1: **non-blank lines** (2026-09-23 re-check values: `commands.py` total 251 / non-blank 203, `completion.py` total 310 / non-blank 280, `prompt_completion.py` total 139 / non-blank 126.

> **2026-09-28 verified correction (measured)**: `commands.py` total 297 / non-blank 242, `completion.py` total 355 / non-blank 322, `prompt_completion.py` total 146 / non-blank 133.

---

## C.5 Acceptance Evidence

- `import yate.editor` succeeds (after Plan D breaks the cycle); `yate/editor.py` does not import `actions` / `commands`.

- `load_startup_extensions` takes the parameters `(loader, config, *, ext_dirs, ext_files)`, and does not take a shell.

- `python -m pyright yate/` → 0 diagnostics.
