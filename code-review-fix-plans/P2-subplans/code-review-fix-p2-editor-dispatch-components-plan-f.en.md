# SP6 — editor dispatch and components (N10 N19 N22 N24 N26)

> Wave two · Size M · The [P2 original](../code-review-fix-nice-to-have-plan-c.md) is the sole normative source.

## Exclusive file list

**Product (file-by-file explicit authorization from the task brief):**
- `yate/editor.py` (N10 N26; N24 — if the prompt flow references the `on_cancel` attribute name, update it as well)
- `yate/editor_view/terminal.py` (N19)
- `yate/editor_view/palette.py` (N22)
- `yate/editor_view/commandline.py` (N24)

**Tests:** `tests/test_app_textual.py` (new cases only)

**Must not touch**: `tools/smoke_test/scenarios/` (if N19 needs a smoke scenario, first report to the lead agent for separate file-level authorization),
any other files. **Architecture red lines**: N10 must not introduce new cross-layer dependencies; R10 (one keypress dispatched exactly once)
and the "unrecognized key fall-through" self-check list apply to N19's key pass-through changes.

## Step 0: re-verify current state

Check each P2 original anchor one by one (N10: with a single tab, `cycle_tab` only warns; N19: `TerminalView.on_key` swallows keys, keeping only
toggle; N22: palette `score += 0` dead statement; N24: the `PromptBar.on_cancel` instance attribute lands in the `on_*`
reflection namespace; N26: the `handle_key` docstring's "every check is pure" is untrue). P1's multi-wave work just touched
editor.py and editor_view (S12–S17, S30, S37, S40); use the current code as the baseline.

## Item execution

### N10 — single-tab `cycle_tab` silent no-op

1. **Input**: the N10 line of the P2 original (with a single tab it is a no-op without a warning; prefer silence).
2. **Steps**: at the top of `cycle_tab`, check `len(tabs) <= 1` and return directly; change no other paths.
3. **Acceptance**: add a pilot case — with a single tab, run the cycle command repeatedly and assert no message-line output and no exception;
   multi-tab cycling behavior unchanged (all existing cases green).

### N19 — `ctrl+1` returns focus to the editor while the terminal panel has focus

1. **Input**: the N19 line of the P2 original (pass through `ctrl+1` (`focus_editor`) in addition to `TOGGLE_KEYS`; `Esc` is not passed through — first confirm shell dependencies; leave Esc untouched this round).
2. **Steps**: read the current state of `TerminalView.on_key` (wave two of P1 changed this file: S16 dead branch, S32 spawn revival);
   add `ctrl+1` to the key whitelist → invoke the existing `focus_editor` callback; all other keys keep forwarding to the shell.
3. **Output**: when the terminal has focus, `ctrl+1` hands focus back to the editor area; toggle key behavior unchanged.
4. **Acceptance**: pilot case — enter the terminal and give it focus → press `ctrl+1` → assert focus returns to the editor area and the shell input stream
   did not receive the key; **R10 self-check**: the passed-through key produces no secondary dispatch.
5. **Note**: `ctrl+1` and kitty CSI-u (N8, decision gate G1) are in the same domain — if G1 has already decided a rebind, implement it with the
   post-decision key name; if not decided, implement with `ctrl+1` as-is and note the linkage in the report.

### N22 — remove the palette dead statement

1. **Input**: the N22 line of the P2 original (`score += 0  # consecutive: best`).
2. **Acceptance**: delete it; all existing palette cases green.

### N24 — rename `PromptBar.on_cancel` to `cancel_hook`

1. **Input**: the N24 line of the P2 original (rename the instance attribute, eliminating the Textual `on_*` reflection-namespace hazard).
2. **Steps**: rename at the definition site in commandline.py + all assignment/use sites in editor.py (or elsewhere);
   grep the whole repo for `on_cancel` to confirm nothing is missed (update test doubles in sync if any — **only within SP6's exclusive files**).
3. **Acceptance**: pyright 0 diagnostics; all existing prompt cases green; repo-wide grep for `on_cancel` leaves 0 residues (attach results to the report).

### N26 — correct the `handle_key` docstring

1. **Input**: the N26 line of the P2 original (correct "every check is pure": `try_window_prefix` mutates
   `_window_pending`, and the popup branch executes `accept_completion`).
2. **Acceptance**: docstring-only; wording consistent with current code behavior (written against the current implementation).

## Wrap-up checklist

- [ ] `.venv\Scripts\python.exe -m pyright yate/editor.py yate/editor_view/terminal.py yate/editor_view/palette.py yate/editor_view/commandline.py tests/test_app_textual.py` → 0 diagnostics
- [ ] `.venv\Scripts\python.exe -m pytest tests/test_app_textual.py -q` → exit 0
- [ ] Report: change list + commands actually run and results + repo-wide grep results for `on_cancel` + note on the N19–G1 linkage + calibration log

## Calibration log

(Implemented 2026-09-25)

- All five anchors still exist, no stale items: N22's actual location palette.py:59; N24's actual locations
  commandline.py:213/220/307 + editor.py:141.
- N10: the session attribute is named `docs` (the plan said `tabs`); implemented as `len(self.session.docs) <= 1`;
  the existing case `test_cycle_tab_with_one_tab_warns` asserted exactly the removed behavior, rewritten as
  `test_cycle_tab_with_single_tab_is_silent_noop` (within the same exclusive file, not scope expansion).
- N22: the dead statement could not be deleted outright (zeroing the first branch would change the semantics of the consecutive branch); instead all three branches assign `penalty`
  and then a unified `score += penalty` (value-for-value equivalent: +0/+1/+2+gap).
- N19: the branch placed **before** the dead-shell revival branch (focus switching must not revive the shell); before the change
  `key_to_terminal("ctrl+1")` already returned None, so the existing forwarding path was unaffected; R10 self-check passed (the passed-through key
  is stop+prevent_default, no secondary dispatch). Smoke scenario **not added** (`tools/smoke_test/scenarios/`
  is outside the exclusive domain); the pilot case covers the same assertions; with G1 undecided, implemented with `ctrl+1` as-is, with the key name
  centralized in the single-point constant `FOCUS_EDITOR_KEY` for easy sync once G1 is decided.
- N24: repo-wide grep for `on_cancel` shows 0 code residues (only .trae historical planning docs mention it, eliminated by this round's backfill).
- N26: docstring rewritten against the current implementation (`try_window_prefix` arms/clears the pending chord, popup branch
  `accept_completion`, `True` return requires the caller to stop the event).
- **Appended after decision gate G2 (N18) was decided (implemented by the lead agent, 2026-09-25)**: `YateApp.action_quit` changed to call
  `editor.execute_action("quit")` (app.py — originally a forbidden file in this subplan, completed by the lead agent via the README decision-gate path
  "① → SP6"); smoke `quit_action_ctrl_q` / `quit_action_dispatch`
  docstrings synced; guard `test_ctrl_q_routes_through_the_registered_quit_action`
  (tail of test_app_textual.py).

## Wrap-up batch (2026-09-25)

- Ledger cleanup of registered items: `commandline.py:227` `active_mode: str | None` → `Optional[str]`
  (Optional already imported); `terminal.py` `start()`'s two `Any` occurrences gain `# noqa: Any` justification comments
  (fake PTY factory injection, no stub).
- N19 smoke scenario `terminal_focus_editor` added as follow-up ([integration.py](../../../tools/smoke_test/scenarios/integration.py)):
  existing terminal scenarios all launch a real shell (marked slow); per the "smoke tests don't run concurrently / don't launch real shells" constraint, an in-memory
  fake PTY is used instead (mirroring tests' `_FakePty`, adding `detach()`), injected via `view_factory`;
  not marked `slow` (touches nothing external). Assertions: panel display / proc start / terminal focus / focus back to editor area /
  `ctrl+1` bytes never enter the shell stream.
- Pilot-case timing hardening (5 full runs had 3 failures, single runs always green; root causes all keypress/search preceding layout or focus
  completion): manual_search waits for the first laid-out widget (`region.height > 0`), palette waits for
  `#palette-input` to gain focus before pressing keys, f8 worker timeout 5s → 15s. After hardening, two consecutive full runs all green.
- Leftover ledger (untouched): `Reporter._table` grouped-table passed counts share the same source as summary (error scenarios
  still counted in the grouped-table title), summary panel green styling checks only failing checks not errors,
  `terminal.py` `**kwargs: Any` / `_cell_style` / `_cursor_style` — 3 similar existing cases,
  `harness.ScenarioResult.error: str | None`, `commandline.py` `**kwargs: Any`.
