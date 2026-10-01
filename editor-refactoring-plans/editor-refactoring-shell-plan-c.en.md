# plan_C — shell + font Flow Extraction (Wave 3)



## Goal

Extract shell command execution (sync/async/worker) and the `:font` font installation into `yate/shell_flow.py`.



## Files Changed (Exclusive)

- Create `yate/shell_flow.py`

- `yate/editor.py`

- `tests/test_architecture.py` (R11 registration)



## Inputs (Methods to Extract, editor.py Line Numbers)

| Method | Lines | Destination |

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

   (The prompt_bar active_mode/idle interaction is carried over verbatim from `run_later`.)

2. editor.py:

   - Create `self.shell = ShellFlow(...)` after `_build_pane_stack` (or at the end of `_build_widgets`).

   - Thin delegation (external call surface unchanged): `run_shell_command` (ExtensionContext

     `run_shell=self.run_shell_command`, editor.py:220), `run_shell_command_later`

     (shell_prompt lambda / run_command `:!` branch), `install_font` (commands.py:287).

   - `shell_prompt` (editor.py:951-957) stays in Editor (prompt entry point); its on_submit

     lambda now calls `self.shell.run_later`.

   - `run_command` (editor.py:1253) stays in Editor (ex dispatch); the `!` branch now calls

     `self.shell.run_later`.

3. `UI_FROZEN_FILES["shell_flow.py"] = {"yate.editor_view", "yate.editor_view.commandline",

   "yate.editor_view.modals"}`.

4. Self-check: do not import editor/app/actions/commands; the asyncio.to_thread / run_worker

   semantics are preserved line by line (worker group names "shell" / "font" unchanged).



## Output / Acceptance

All unified gates at 0; ExtensionContext.run_shell and commands.py `:!` / `:font` behavior unchanged

(evidenced by tests: zero diff, all green).



## Rollback

Revert in a single commit.
