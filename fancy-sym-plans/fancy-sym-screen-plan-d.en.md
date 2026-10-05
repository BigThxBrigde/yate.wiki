# plan_D: L2 ScreensaverScreen + L3 Actions/Keybindings + L4 Idle Wiring



> **Implementation Status**: ✅ Implemented — 2026-10-05 full audit: documentation self-description is consistent with code artifacts.

  editor.handle_key global chord, toggle logic moved into `Editor.toggle_screensaver`、

  `_check_idle` added screensaver activation guard, see main plan §八）**

- Parent: [README](overview.md) / main plan §0 §2.1 §2.2 §4.1 §4.2 §4.5

- Effort: **Medium** | Dependency: plan_A (sprite package), plan_C (config)

- v6.1 (post-master-merge review): wiring corrected per actual testing — idle probe uses

  `YateApp.on_event` (original `message_hook` does not exist), push goes through existing

  `Editor.push_overlay`, components self-maintain theme per R13.



## Goal



1. Full-terminal screensaver Screen: 10fps half-block animation, walking, switch second-switching,

   shuffle rotation; any input exits and restores editing context.

2. `Alt+Shift+S` toggle + idle auto-trigger (interval seconds, 0=disabled).



## List of Changed Files (only these)



| File | Action | Layer | Content |
|---|---|---|---|
| `yate/services/idle_tracker.py` | new | L0 | `IdleTracker` pure data class: `poke()` records monotonic, `due(now, threshold) -> bool`; no timer/no UI/no thread (conclusion of rejecting E in main plan) |
| `yate/editor_view/screensaver.py` | new | L2 | `ScreensaverScreen(ModalScreen[None])`: constructor injects `characters: tuple[str, ...]`, `switch_seconds: int` (exit self-contained: in `on_key`/`on_mouse_move` do `event.stop()` + `self.app.pop_screen()`, no on_exit callback needed); `DEFAULT_CSS` uses theme variables for self-contained coloring (`background: $background;`, hint line `color: $text-muted;` — R13: colors take effect automatically via L4 theme bridge, not injected from L3/L4); `on_mount` sets `set_interval(1/10)`; whole screen `Static` rebuilt each tick via L0 `render_cells`; sprite spawns at random row, walks left→right, switches to the next when off-screen or switch seconds reached (`shuffle_order`); dimmed hint line at bottom-left (R10: consumes key without bubbling) |
| `yate/actions.py` | change | L3 | `reg("toggle_screensaver", ...)` (add `from yate.editor_view.screensaver import ScreensaverScreen`; no architecture guard blocks — R5 only forbids editor.py→actions reverse): `isinstance(editor.app.screen, ScreensaverScreen)` → `editor.app.pop_screen()`, otherwise when `enable=False` show prompt, when enabled assemble filtered roster and `editor.push_overlay(...)` (editor.py:1390, with built-in message line reset) |
| `yate/keymaps/vsc.py` | change | L0 | `"alt-shift-s": "toggle_screensaver"` (reviewed and confirmed no conflict) |
| `yate/keymaps/vim.py` | change | L0 | same as above |
| `yate/app.py` | change | L4 | ① `YateApp.__init__`: when `config.screen_saver.enable` build `IdleTracker`; ② override `async def on_event(event)`: when `isinstance(event, events.InputEvent)` do `idle.poke()` then `await super().on_event(event)` (tested Textual 8.2.8 textual/app.py:4060 — receives all Key+Mouse including already-consumed before dispatch, the only reliable probe); ③ `set_interval(1)` polls `due` expiry → `self.editor.execute_action("toggle_screensaver")` (same registry dispatch as app.py:244 `action_quit`, isinstance check naturally prevents reentrancy); ④ `character_names()` compares against whitelist, unknown name goes to message line |
| `tests/test_screensaver.py` | new | — | pilot cases (see acceptance) |
| `tests/test_idle_tracker.py` | new | — | pure data cases: poke reset, not due/due, threshold=0 always due |



## Implementation Steps



1. `IdleTracker` + tests (independent, do first).

2. `ScreensaverScreen`: first static frame (reuse L0 rendering) → animation loop → walking/

   switching/shuffle → exit path.

3. L3 action + dual keybinding tables.

4. L4 wiring (`on_event` probe + polling + whitelist validation).

5. pilot tests + textual-pilot-smoke smoke test.



## Architecture Self-Check (against §5 checklist)



- All dependencies point downward: screensaver.py only takes concrete objects/Callable; services/idle_tracker

   and editor_sprites have no Textual; no new Protocol/`TYPE_CHECKING`/`Any`;

   no `self.log` (R12); **R13**: colors all self-contained via ScreensaverScreen's

   DEFAULT_CSS theme variables, L3/L4 do not touch widget `.styles.*` (T2 assertion no false positives:

   app.py's existing `self.screen.styles.background` belongs to L4 shell's own screen);

   no new widget id (R9 not involved); screensaver consumes key via `event.stop()` (R10).



## Acceptance Commands



```powershell

.venv\Scripts\python.exe -m pytest tests/test_screensaver.py tests/test_idle_tracker.py -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q   # 20 passed

.venv\Scripts\python.exe -m pyright yate/

```

pilot assertions: after push `app.screen` type is ScreensaverScreen; any key pops

   and editor buffer text unchanged (key not leaked); `toggle` second execution returns to editor screen;

   `enable=False` action only prompts without push; 20x6 narrow terminal push does not throw.



## Rollback



2 new modules + 4 wiring points (actions/vsc/vim/app), revert to remove.
