# plan_C — shell + font flow extraction (Wave 3)


> **Implementation status**: ✅ Implemented —— 2026-10-05 full review: documentation claims match code artifacts.

Shell command execution (sync/async/worker) and `:font` font installation have been extracted to `yate/shell_flow.py`.


## Changed files (exclusive)

- New `yate/shell_flow.py`

- `yate/editor.py`

- `tests/test_architecture.py` (R11 registration)


## Input (extracted methods, editor.py line numbers)

| Method | Line | Destination |
|---|---|---|
| `run_shell_command` | 1187-1203 | `ShellFlow.run` |
| `run_shell_command_later` | 1205-1220 | `ShellFlow.run_later` |
| `run_shell_command_async` | 1222-1234 | `ShellFlow.run_async` |
| `_shell_cwd` | 1236-1242 | `ShellFlow._cwd` |
| `_show_shell_result` | 1244-1251 | `ShellFlow._show_result` |
| `install_font` + `_font_command_async` | 1276-1293 | `ShellFlow.install_font` / `._font_async` |


## Implementation

1. `ShellFlow` constructor parameters: `app`, `session`, `workspace`, `prompt: PromptBar`,
   `message: Callable[[str, str], None]`, `mounted: Callable[[], bool]`,
   `push_overlay: Callable[[Screen[Any], Callable[[Any], None] | None], None]`.
   (The active_mode/idle interaction of prompt_bar is moved as-is with `run_later`.)

2. editor.py:

   - After `_build_pane_stack` (or at the end of `_build_widgets`), create `self.shell = ShellFlow(...)`.

   - Thin delegation (external call surface unchanged): `run_shell_command` (ExtensionContext
     `run_shell=self.run_shell_command`, editor.py:220), `run_shell_command_later`
     (shell_prompt lambda / run_command `:!` branch), `install_font` (commands.py:287).

   - `shell_prompt` (editor.py:951-957) stays in Editor (prompt entry point), its on_submit
     lambda now calls `self.shell.run_later`.

   - `run_command` (editor.py:1253) stays in Editor (ex dispatch), the `!` branch now calls
     `self.shell.run_later`.

3. `UI_FROZEN_FILES["shell_flow.py"] = {"yate.editor_view", "yate.editor_view.commandline",
   "yate.editor_view.modals"}`.

4. Self-check: do not import editor/app/actions/commands; the semantics of asyncio.to_thread / run_worker
   are preserved line by line (worker group names "shell" / "font" unchanged).


## Output / Acceptance

Unified gates all 0; the behavior of ExtensionContext.run_shell and commands.py `:!` / `:font` is unchanged
(zero diff in tests, all green, as evidence).


## Rollback

Single-commit revert.
