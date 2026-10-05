# plan_D — moving overlays out of the flow (Wave 4)



> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: the document's self-description matches the code artifacts.

Full-screen overlays (help / manual / changelog / dual palette / screensaver) have been moved out to

`yate/overlays.py`, with `push_overlay` also moving there (shell_flow has injected an equivalent callback and does not depend back on it).



## Changed files (exclusive)

- New file `yate/overlays.py`

- `yate/editor.py`

- `tests/test_architecture.py` (R11 registration)



## Input (methods moved out, editor.py line numbers)

| Method | Line | Destination |
|---|---|---|
| `push_overlay` | 1399-1412 | `OverlayController.push` |
| `show_help` | 1414-1417 | `OverlayController.show_help` |
| `show_manual` / `show_changelog` / `_open_doc` | 1419-1430 | same name / `_open_doc` |
| `open_file_palette` / `open_command_palette` / `_palette` | 1432-1453 | same name / `_palette` |
| `toggle_screensaver` | 1455-1490 | `OverlayController.toggle_screensaver` |



## Implementation

1. `OverlayController` constructor parameters: `app`, `config: YateConfig`, `keymaps: KeymapSet`,

   `commands: CommandRegistry`, `actions: ActionRegistry`, `workspace: Workspace`,

   `prompt: PromptBar`, `message`, `mounted`, `open_path: Callable[[Path], None]`,

   `focus_editor: Callable[[], None]`, `execute_action: Callable[[str], bool]`,

   `run_command: Callable[[str], None]`, `refresh: Callable[[], None]`.

   (14 parameters is somewhat heavy — palette/help genuinely need these capabilities; structurally identical to CompletionController's 9 parameters, which is acceptable and recorded as a known trade-off.)

2. editor.py thin delegation (actions.py 6 sites + commands.py 7 sites + tests may call directly):

   `push_overlay` / `show_help` / `show_manual` / `show_changelog` /

   `open_file_palette` / `open_command_palette` / `toggle_screensaver`, each 3-4 lines.

   `_open_doc` / `_palette` are internalized and not retained.

3. The `push_overlay` callback injected by `shell_flow` (Wave 3) is rebound to `self.overlays.push` —

   in implementation order Wave 3 injected `ed.push_overlay` first (still an Editor method at that point), then Wave 4 simply rebinds

   the callback target; shell_flow.py itself has zero diff.

4. `toggle_screensaver` needs `character_names` (editor_sprites, L0 leaf) and

   `ScreensaverScreen` (editor_view.screensaver) — the former has no guard, the latter is registered.

5. `UI_FROZEN_FILES["overlays.py"] = {"yate.editor_view", "yate.editor_view.commandline",

   "yate.editor_view.modals", "yate.editor_view.manual", "yate.editor_view.palette",

   "yate.editor_view.screensaver"}`.

6. The screensaver idle polling (app.py:278 via `editor.execute_action`) goes through execute_action →

   the delegation chain is unchanged, with no double-dispatch issue (R10 not involved).



## Output / Acceptance

Unified gate all 0; smoke's help_modal / file_palette scenarios green; F1 / Ctrl+P /

Alt+Shift+P / :manual behavior unchanged (tests zero diff).



## Rollback

Single-commit revert.
