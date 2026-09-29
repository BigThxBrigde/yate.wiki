# plan_D: L2 ScreensaverScreen + L3 Actions/Keybindings + L4 Idle Wiring

- **Status: Completed (2026-09-27, commit `6766bed`; deviations: alt+shift+s routed
  through editor.handle_key as a global chord, toggle logic moved into
  `Editor.toggle_screensaver`, `_check_idle` gained a screensaver-active guard,
  see master plan §VIII)**
- Parent: [README](overview.md) / master plan §0 §2.1 §2.2 §4.1 §4.2 §4.5
- Effort: **Medium** | Depends on: plan_A (sprite pack), plan_C (config)
- v6.1 (rechecked after master merge): wiring method corrected per actual testing —
  the idle probe uses `YateApp.on_event` (the original `message_hook` does not exist),
  pushing goes through the existing `Editor.push_overlay`, and the widget holds its
  own theme per R13.

## Goals

1. A full-terminal screensaver Screen: 10fps half-cell block animation, walking,
  per-second switch, and shuffle rotation; any input exits and restores the
  editing context.
2. `Alt+Shift+S` toggle + idle auto-trigger (interval seconds, 0 = disabled).

## Changed File List (only these)

| File | Action | Layer | Content |
|---|---|---|---|
| `yate/services/idle_tracker.py` | New | L0 | `IdleTracker` pure data class: `poke()` records monotonic time, `due(now, threshold) -> bool`; no timers / no UI / no threads (per the master plan's rejection of option E) |
| `yate/editor_view/screensaver.py` | New | L2 | `ScreensaverScreen(ModalScreen[None])`: constructor-injected `characters: tuple[str, ...]`, `switch_seconds: int` (self-held exit: `event.stop()` + `self.app.pop_screen()` inside `on_key`/`on_mouse_move`, no on_exit callback needed); `DEFAULT_CSS` uses theme variables for self-held coloring (`background: $background;`, hint line `color: $text-muted;` — R13: colors take effect automatically via the L4 theme bridge, not injected from L3/L4); `on_mount` sets `set_interval(1/10)`; a full-screen `Static` is rebuilt every tick with L0 `render_cells`; sprites spawn on a random row, walk left→right, and on leaving the screen or after switch seconds switch to the next one (`shuffle_order`); a dimmed hint line at the bottom-left (R10: consume key events, no bubbling) |
| `yate/actions.py` | Modify | L3 | `reg("toggle_screensaver", ...)` (adds `from yate.editor_view.screensaver import ScreensaverScreen`; no architecture-guard obstruction — R5 only forbids the editor.py→actions reverse direction): `isinstance(editor.app.screen, ScreensaverScreen)` → `editor.app.pop_screen()`, otherwise when `enable=False` prompt via the prompt bar; when enabled, assemble the filtered lineup and `editor.push_overlay(...)` (editor.py:1390, which resets the message line itself) |
| `yate/keymaps/vsc.py` | Modify | L0 | `"alt-shift-s": "toggle_screensaver"` (recheck confirmed unoccupied) |
| `yate/keymaps/vim.py` | Modify | L0 | Same as above |
| `yate/app.py` | Modify | L4 | ① `YateApp.__init__`: build an `IdleTracker` when `config.screen_saver.enable`; ② override `async def on_event(event)`: when `isinstance(event, events.InputEvent)`, call `idle.poke()` then `await super().on_event(event)` (verified against Textual 8.2.8 textual/app.py:4060 — receives all Key+Mouse events, including consumed ones, before dispatch; the only reliable probe); ③ `set_interval(1)` polling of `due`; on expiry → `self.editor.execute_action("toggle_screensaver")` (same registry dispatch as app.py:244 `action_quit`; the isinstance check naturally prevents re-entry); ④ `character_names()` checks against the whitelist, unknown names go to the message line |
| `tests/test_screensaver.py` | New | — | Pilot test cases (see acceptance) |
| `tests/test_idle_tracker.py` | New | — | Pure-data test cases: poke resets, not due / due, threshold=0 always due |

## Implementation Steps

1. `IdleTracker` + tests (independent, first).
2. `ScreensaverScreen`: first a static frame (reusing L0 rendering) → animation loop →
   walking / switching / shuffle → exit path.
3. L3 action + both keymap tables.
4. L4 wiring (`on_event` probe + polling + whitelist validation).
5. pilot tests + textual-pilot-smoke smoke test.

## Architecture Self-Check (against §V checklist)

- All dependencies point downward: screensaver.py only receives concrete objects/Callables; services/idle_tracker
  and editor_sprites contain no Textual; no new Protocols/`TYPE_CHECKING`/`Any`;
  no `self.log` (R12); **R13**: all colors are self-held by ScreensaverScreen's
  DEFAULT_CSS theme variables; L3/L4 never touch widget `.styles.*` (T2 assertions are not
  collateral-damaged: app.py's existing `self.screen.styles.background` belongs to the
  L4 shell's own screens);
  no new widget ids (R9 not involved); the screensaver consumes key events with `event.stop()` (R10).

## Acceptance Commands

```powershell
.venv\Scripts\python.exe -m pytest tests/test_screensaver.py tests/test_idle_tracker.py -q
.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q   # 20 passed
.venv\Scripts\python.exe -m pyright yate/
```

pilot assertions: after push, `app.screen` is of type ScreensaverScreen; any key pops
and the editor buffer text is unchanged (no key leak); a second `toggle` returns to
the edit screen; when `enable=False` the action only prompts and does not push;
pushing on a 20x6 narrow terminal does not raise.

## Rollback

2 new modules + 4 wiring points (actions/vsc/vim/app); a revert removes everything.
