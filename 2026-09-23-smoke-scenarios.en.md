# yate Code Review — Smoke Scenario Supplement Investigation — 2026-09-23

## Smoke Scenario Supplement Investigation — 2026-09-23

> Source: smoke scenarios added per the `run --coverage` gap (plan §7.10, commit `0984361`). Recording only; no product source code was fixed here.

- [x] **action `quit` unreachable from the UI after registration (Low, redundant registration)** — [`keymaps/vsc.py:87`](../../yate/keymaps/vsc.py)
  Two independent reasons: ① vsc's `<ctrl+q>` binding is shadowed by a Textual App-level priority binding
  (`App.BINDINGS` ships a built-in `('ctrl+q','quit', priority=True)`, and [`app.py`](../../yate/app.py) overrides `action_quit` to call `Editor.quit()` directly);
  ② the command palette deliberately deduplicates actions that share a name with an existing `:command` ([`palette.py:186-190`](../../yate/editor_view/palette.py));
  since the `quit` command exists, the same-named action entry is dropped. The user-visible exit paths (the ctrl+q key, the `:quit` command) all work, with no user-visible symptom;
  only `execute_action("quit")` (the extension/test path) can reach that registered entry.
  **Optional fixes (pick one of three):** ① change `YateApp.action_quit` to call `editor.execute_action("quit")`; ② keep the same-named action in the palette; ③ delete the redundant vsc `<ctrl+q>` binding.
  On the smoke side this is already covered by [`scenarios/files.py::quit_action_dispatch`](../../tools/smoke_test/scenarios/files.py), bringing `--coverage` to 65/65.
  *✅ Fixed (2026-09-25, P2 decision gate G2 chose ①): `YateApp.action_quit` now calls `editor.execute_action("quit")` ([app.py](../../yate/app.py)); ctrl+q and the palette/extensions go through the same registry entry; the docstrings of the two quit smoke scenarios were updated accordingly; guard `test_ctrl_q_routes_through_the_registered_quit_action` (a spy re-registers `quit` to prove the key path goes through the registry).*

- [x] **While the terminal panel is focused, keypresses cannot hand focus back to the editor (Nice-to-have)** — [`terminal.py:193-204`](../../yate/editor_view/terminal.py)
  Once the panel gains focus, `TerminalView.on_key` swallows all keys except `ctrl+`` (`ctrl+1`, `Esc`, F5, etc. are all stopped and forwarded to the shell),
  so closing/refocusing can only be done via the toggle key. This is a design choice of "the terminal owns the keyboard" and has a clear way out (`ctrl+`` closes it), but it is unfriendly to vscode habits (`ctrl+1`).
  **Optional fix:** let `ctrl+1` (`focus_editor`) through in addition to `TOGGLE_KEYS`; `Esc` requires first confirming whether the shell depends on it.
  *✅ Fixed (2026-09-25, P2 wave 2 SP6): added a `FOCUS_EDITOR_KEY = "ctrl+1"` branch (after stop+prevent_default it calls `panel.focus_editor`, placed before the dead-shell revival branch — focus switching does not revive the shell); `Esc` untouched this round. R10 self-check: the let-through key is not dispatched twice. Guard: `test_terminal_focused_ctrl1_returns_focus_to_editor` (including an assertion that the shell input stream never received that key).*
  *✅ Smoke scenario added in the wrap-up batch (2026-09-25): `terminal_focus_editor` (integration.py; uses an in-memory fake PTY without launching a real shell, not marked slow; asserts focus returns to the editor area + the ctrl+1 bytes never enter the shell stream) — completing the smoke acceptance surface required by the original P2 text.*
