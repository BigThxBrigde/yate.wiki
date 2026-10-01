# plan_D — Moving overlays Out of the Flow (Wave 4)

## Goal

Move the full-screen overlays (help / manual / changelog / both palettes / screensaver) out to

`yate/overlays.py`, with `push_overlay` belonging there as well (shell_flow already injects an equivalent callback, so there's no backward dependency).

## Files Changed (Exclusive)

- New file `yate/overlays.py`

- `yate/editor.py`

- `tests/test_architecture.py` (R11 registration)

## Inputs (Methods to Move Out, editor.py Line Numbers)

| Method | Lines | Destination |
|---|---|---|
| `push_overlay` | 1399-1412 | `OverlayController.push` |
| `show_help` | 1414-1417 | `OverlayController.show_help` |
| `show_manual` / `show_changelog` / `_open_doc` | 1419-1430 | Same names / `_open_doc` |
| `open_file_palette` / `open_command_palette` / `_palette` | 1432-1453 | Same names / `_palette` |
| `toggle_screensaver` | 1455-1490 | `OverlayController.toggle_screensaver` |

## Implementation

1. `OverlayController` constructor parameters: `app`, `config: YateConfig`, `keymaps: KeymapSet`,

   `commands: CommandRegistry`, `actions: ActionRegistry`, `workspace: Workspace`,

   `prompt: PromptBar`, `message`, `mounted`, `open_path: Callable[[Path], None]`,

   `focus_editor: Callable[[], None]`, `execute_action: Callable[[str], bool]`,

   `run_command: Callable[[str], None]`, `refresh: Callable[[], None]`.

   (14 parameters is a bit heavy — palette/help genuinely need these capabilities; it's isomorphic to CompletionController's 9 parameters, acceptable, and recorded as a known trade-off.)

2. Thin delegation in editor.py (6 call sites in actions.py + 7 in commands.py + possible direct calls in tests):

   `push_overlay` / `show_help` / `show_manual` / `show_changelog` /

   `open_file_palette` / `open_command_palette` / `toggle_screensaver`, each 3-4 lines.

   `_open_doc` / `_palette` are internalized and not retained.

3. Rebind the `push_overlay` callback injected by `shell_flow` (Wave 3) to `self.overlays.push` —

   in terms of implementation order, Wave 3 first injects `ed.push_overlay` (still an Editor method at that point), then Wave 4 just rebinds the

   callback target, leaving zero diff in shell_flow.py itself.

4. `toggle_screensaver` needs `character_names` (editor_sprites, L0 leaf) and

   `ScreensaverScreen` (editor_view.screensaver) — the former has no guard, the latter is registered.

5. `UI_FROZEN_FILES["overlays.py"] = {"yate.editor_view", "yate.editor_view.commandline",

   "yate.editor_view.modals", "yate.editor_view.manual", "yate.editor_view.palette",

   "yate.editor_view.screensaver"}`.

6. The screensaver idle poll (app.py:278 via `editor.execute_action`) goes through execute_action with an

   unchanged delegation chain, so there's no double-dispatch problem (R10 not involved).

## Output / Acceptance

Unified gate all 0; smoke help_modal / file_palette scenarios green; F1 / Ctrl+P /

Alt+Shift+P / :manual behavior unchanged (zero diff in tests).

## Rollback

Single-commit revert.
