# SP6 — editor dispatching and components (N10 N19 N22 N24 N26)



> **Implementation status**: ✅ Implemented — full review on 2026-10-05: the document's self-description matches the code artifacts.



## Exclusive file list



**Product (explicitly authorized file-by-file in the task brief):**

- `yate/editor.py` (N10 N26; N24 only if the prompt flow references the `on_cancel` attribute name — update accordingly)

- `yate/editor_view/terminal.py` (N19)

- `yate/editor_view/palette.py` (N22)

- `yate/editor_view/commandline.py` (N24)



**Tests:** `tests/test_app_textual.py` (only new cases added)



**Do not touch**: `tools/smoke_test/scenarios/` (if N19 needs a smoke scenario, first report to the main agent for separate authorization of a specific file),

any other file. **Architecture red line**: N10 must not introduce new cross-layer dependencies; R10 (one keypress dispatches only once) and the "unrecognized key

fall-through" self-check list apply to N19's keypass-through changes.



## Step 0: Status review



Review each P2 original anchor line by line (N10: with a single tab `cycle_tab` only shows a hint; N19: `TerminalView.on_key` swallows keys, leaving only

toggle; N22: palette `score += 0` dead statement; N24: `PromptBar.on_cancel` instance attribute falls into the `on_*`

reflection namespace; N26: `handle_key` docstring "every check is pure" is inaccurate). P1 made multiple passes modifying

editor.py and editor_view (S12–S17, S30, S37, S40), so use the current code as the baseline.



## Item execution



### N10 — Single-tab `cycle_tab` silent no-op



1. **Input**: P2 original N10 line (no-op and no hint when a single tab; silent preferred).

2. **Step**: At the `cycle_tab` entry, check `len(tabs) <= 1` and return directly; do not change other paths.

3. **Acceptance**: Add a pilot case — under a single tab, run the cycle command repeatedly and assert no message-line output and no exception;

multi-tab cycling behavior unchanged (existing cases all green).



### N19 — `ctrl+1` returns focus to editor when terminal panel is focused



1. **Input**: P2 original N19 line (besides `TOGGLE_KEYS`, allow `ctrl+1` (`focus_editor`); do not allow `Esc` — needs shell-dependency confirmation first; this round leaves `Esc` unchanged).

2. **Step**: Read the current state of `TerminalView.on_key` (P1 wave 2 modified this file: S16 dead branch, S32 spawn revival);

add `ctrl+1` to the key whitelist → calls the existing `focus_editor` callback; all other keys remain forwarded to the shell.

3. **Output**: When the terminal is focused, `ctrl+1` returns focus to the editing area; toggle-key behavior unchanged.

4. **Acceptance**: pilot case — enter terminal focus → press `ctrl+1` → assert focus returned to the editing area and the shell input stream

did not receive that key; **R10 self-check**: allowed keys produce no secondary dispatch.

5. **Note**: `ctrl+1` and kitty CSI-u (N8, decision gate G1) share the same domain — if G1 has decided on a rebind, implement with the post-decision key name here;

if undecided, implement per the `ctrl+1` status quo and note the association in the report.



### N22 — Delete palette dead statement



1. **Input**: P2 original N22 line (`score += 0  # consecutive: best`).

2. **Acceptance**: Delete it; existing palette cases all green.



### N24 — Rename `PromptBar.on_cancel` to `cancel_hook`



1. **Input**: P2 original N24 line (rename the instance attribute to eliminate the Textual `on_*` reflection namespace risk).

2. **Step**: Rename at the definition site in commandline.py + all assignment/use sites in editor.py (or elsewhere);

grep the whole repo for `on_cancel` to confirm nothing is missed (if test doubles are updated — **only within SP6 exclusive files**).

3. **Acceptance**: pyright 0 diagnostics; existing prompt cases all green; repo-wide grep for `on_cancel` residuals = 0 (append result to report).



### N26 — Fix `handle_key` docstring



1. **Input**: P2 original N26 line (fix "every check is pure": `try_window_prefix` mutates

`_window_pending`, the popup branch executes `accept_completion`).

2. **Acceptance**: Pure docstring; wording consistent with current code behavior (write against the actual implementation).



## Closing checklist



- [ ] `.venv\Scripts\python.exe -m pyright yate/editor.py yate/editor_view/terminal.py yate/editor_view/palette.py yate/editor_view/commandline.py tests/test_app_textual.py` → 0 diagnostics

- [ ] `.venv\Scripts\python.exe -m pytest tests/test_app_textual.py -q` → exit 0

- [ ] Report: change list + actual commands run with results + repo-wide `on_cancel` grep result + explanation of N19's relation to G1 + calibration record



## Calibration record



(Implemented 2026-09-25)



- All five anchor points still exist; no expired items: N22 actually lands at palette.py:59; N24 actually lands at

commandline.py:213/220/307 + editor.py:141.

- N10: the session attribute name is `docs` (the plan wrote `tabs`), implemented as `len(self.session.docs) <= 1`;

the existing case `test_cycle_tab_with_one_tab_warns` asserted exactly the behavior being removed, rewritten as

`test_cycle_tab_with_single_tab_is_silent_noop` (within the same exclusive file, not an extension).

- N22: the dead statement cannot be deleted directly (emptying the first branch would change the consecutive-branch semantics); instead assign `penalty`

in all three branches and then uniformly `score += penalty` (value-equivalent: +0/+1/+2+gap).

- N19: the branch is placed **before** the dead-shell revival branch (focus switch does not revive the shell); before the change

`key_to_terminal("ctrl+1")` already returned None, so existing forwarding paths are unaffected; R10 self-check passed (allowed key

stop+prevent_default, no secondary dispatch). No smoke scenario added (`tools/smoke_test/scenarios/`

is outside the exclusive domain); the pilot case covers the same assertions; G1 undecided, implemented per `ctrl+1` status quo, key name consolidated in

the single `FOCUS_EDITOR_KEY` constant for easy sync after G1 decides.

- N24: repo-wide grep for `on_cancel` code = 0 residuals (only mentioned in .trae historical planning docs, cleared by this round's backfill).

- N26: docstring rewritten against the actual implementation (`try_window_prefix` arm/clear pending chord, popup branch

`accept_completion`, `True` return requires the caller to stop the event).

- **Decision gate G2 (N18) follow-up added (implemented by main agent, 2026-09-25)**: `YateApp.action_quit` changed to call

`editor.execute_action("quit")` (app.py — a file originally forbidden by this subplan; per the README decision-gate path

"①→SP6" completed by the main agent at closing); smoke `quit_action_ctrl_q` / `quit_action_dispatch`

docstring synced; guard `test_ctrl_q_routes_through_the_registered_quit_action`

(at the tail of test_app_textual.py).



## Closing batch (2026-09-25)



- Cleared registry items: `commandline.py:227` `active_mode: str | None` → `Optional[str]`

(Optional already imported); `terminal.py` `start()` two `Any` usages supplemented with `# noqa: Any` rationale comments

(fake PTY factory injection, no stub).

- N19 smoke scenario `terminal_focus_editor` added (](../../../tools/smoke_test/scenarios/integration.py)):

existing terminal scenarios all start a real shell (marked slow); per the "smoke does not run concurrently / does not start a real shell" constraint, switched to an in-memory

fake PTY (mirroring tests' `_FakePty`, with `detach()` added), injected via `view_factory`;

not marked `slow` (does not touch the external world). Asserts: panel displays / proc starts / terminal focused / focus back to editing area /

`ctrl+1` bytes did not enter the shell stream.

- pilot case timing hardening (full run 5 times with 3 failures, single run always green; root cause in all cases: key/ search before layout or focus

completed): manual_search waits for the first laid-out widget (`region.height > 0`), palette waits for

`#palette-input` to gain focus before keypress, f8 worker timeout 5s → 15s. After hardening, two consecutive full runs all green.

- Leftover registry (untouched): `Reporter._table` grouping-table's passed caliber is same-source as summary (error scenarios

still counted in the grouping-table title), summary panel green style only looks at failing checks not errors,

`terminal.py` `**kwargs: Any` / `_cell_style` / `_cursor_style` 3 similar stock items,

`harness.ScenarioResult.error: str | None`, `commandline.py` `**kwargs: Any`.
