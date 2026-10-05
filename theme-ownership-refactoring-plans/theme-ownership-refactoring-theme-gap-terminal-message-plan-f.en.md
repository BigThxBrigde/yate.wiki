# Plan F — Legacy Theme Gap Remediation: TerminalPanel Subscription + PromptBar Dynamic Color Re-rendering


> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documentation self-report matches code artifacts.

> Pre-existing debt from before the refactor (see F1/F7), not introduced by this refactor; this plan brings them under unified governance.


## F.1 Fact Baseline (2026-09-27 measured)


| # | Fact | Location |
|---|---|---|
| F1 | `TerminalPanel.on_mount` refreshes header/view colors once, **no subscription** — stale colors persist after theme switch | `yate/editor_view/terminal.py:421-426` |
| F2 | TerminalPanel mounts on startup and hides via `display=False` (not unmount) → `on_mount` runs only once over the full lifecycle, gap inevitably exposed | `yate/editor.py:246,255`；`terminal.py:447,461` |
| F3 | `Vertical` MRO has **no public `on_mount`** (probe result: `textual.containers.Vertical` → none) → adding `on_mount` causes no shadowing, no `super()` needed, no `@override` | probe output 2026-09-27 |
| F4 | `TerminalView.render_line` reads `theme.active()` live every line, self-heals on output; but **no redraw when idle**, background lingers | `terminal.py:290` |
| F5 | `PromptBar._apply_theme` only refreshes 4 background spots; active prompt prefix color is written once to `styles.color` at `activate()` | `yate/editor_view/commandline.py:264-269,300` |
| F6 | Message-line color is baked into content via Rich markup at `_show_message` (`[{color}]text[/]`), lingers after theme switch until next message | `commandline.py:327` |
| F7 | Old L3 `apply_theme` never covered terminal — gap is inherited (`046fcff^:yate/editor.py`'s 8 write points exclude terminal) | git forensics `046fcff^` |
| F8 | `write`/`idle` are the only callers of `_show_message`; `owner` semantics are independent of color | `commandline.py:310-318` |


## F.2 Goals and Non-Goals


**Goals**


- G1: `TerminalPanel` adopts the component self-contained trio (`_apply_theme` + `on_mount` subscription + `on_unmount` unsubscription) so theme switches take effect immediately.

- G2: On theme switch, `PromptBar`: ① re-fetches the active prompt prefix color per the new theme; ② re-renders the current message line per the new theme (text and `owner` unchanged).

- G3: Unit tests cover both behaviors; full gate + smoke compare with zero drift.


**Non-Goals**


- ANSI 256/truecolor in the terminal content area does not follow the theme (emulator semantics, same as VS Code; `TerminalView` reading active live is sufficient).

- No new broadcast mechanism/protocol/event — reuse `theme.subscribe` (plan_A infrastructure).

- No handling of `CommandInput` placeholder/cursor coloring (driven by Textual design tokens, already follows automatically via the `to_textual_theme` bridge).


## F.3 Alternatives Considered and Rejection Rationale


| Option | Description | Conclusion |
|---|---|---|
| **1. Component self-contained trio (adopted)** | Both TerminalPanel and PromptBar subscribe to the broadcast within the component and self-refresh/self-draw | Fully consistent with plan_C's seven-component pattern, architecture direction unchanged |
| 2. L3 manual refresh (rejected) | Append `terminal_panel._apply_theme()` in `Editor.set_theme` | Violates the component self-containment principle, a regression of the T2 governance direction; and the PromptBar scenario would also require going back to L3, equivalent to resurrecting the deleted `apply_theme` |
| 3. Message color via Textual design token (rejected) | Message line stops baking color via markup, switches to CSS variables like `$text` | Messages render via `Static.update(Rich markup)`, high retrofit cost; and it introduces a second mapping surface of "yate Theme field → Textual variable", duplicating the existing `to_textual_theme` bridge |


## F.4 Step-by-Step Implementation Plan


### Step 1 — TerminalPanel Trio


- **Input**: F1/F2/F3/F4.

- **Files changed**: `yate/editor_view/terminal.py`.

- **Output**:

  - `_theme_unsubscribe: Callable[[], None] | None = None` class attribute;

  - `_apply_theme()`: header `background=t.panel` / `color=t.fg_dim`, view `background=t.bg`, `refresh_header()` (rebuild cached header text, identical item-by-item to current F1 values);

  - `on_mount`: `_apply_theme()` + `theme.subscribe(self._apply_theme)` (**no `super()`**, F3 measured no shadowing; no `@override`);

  - `on_unmount`: unsubscribe + set to `None` (same as chrome.py).

- **Acceptance commands**:

  ```
  $env:PYRIGHT_PYTHON_FORCE_VERSION='latest'; .venv\Scripts\python.exe -m pyright yate/ tests/ tools/

  .venv\Scripts\python.exe -m pytest tests/test_theme_subscribe.py -q
  ```


### Step 2 — PromptBar Dynamic Color Re-rendering


- **Input**: F5/F6/F8.

- **Files changed**: `yate/editor_view/commandline.py`.

- **Output**:

  - Module-level helper `prefix_attr(mode: str) -> str`: returns `PREFIXES.get(mode, (":", "yellow"))[1]` (shared by both `activate` and `_apply_theme` to avoid default-value drift);

  - `_show_message` signature changes from `(text, color: str | None)` to `(text, attr: str)` (Theme attribute name rather than baked hex); internally add `_render_message()` which only does `self.message.update(...)` (resolves `theme.active()` at parse time);

  - Add `_message: tuple[str, str] | None` (`(text, attr)`), written by `write`/`idle`;

  - `_apply_theme` appends at the tail: when `active_mode is not None`, reset `prompt.styles.color` per `prefix_attr`; when `message.display`, call `_render_message()` to re-render (**does not touch `owner`/`active_mode`/callback state**, F8).

- **Acceptance commands**: same as Step 1 (plus `tests/test_commandline.py` if it exists).


### Step 3 — Unit Tests


- **Files changed**: `tests/test_theme_subscribe.py` (extended; test files not counted against file-count criteria).

- **New cases**:

  1. `test_terminal_panel_follows_theme_change`: switch theme within run_test → `terminal_panel.header.styles.background` becomes the new theme's `panel` color;

  2. `test_terminal_panel_unsubscribes_on_unmount`: after `remove()`, `set_theme` no longer touches the unmounted panel (unsubscribe hook set to `None`);

  3. `test_promptbar_prompt_color_follows_theme_change`: after `activate("find")`, switch theme → `prompt.styles.color` == new theme's `accent`;

  4. `test_promptbar_message_rerendered_on_theme_change`: after `write("...", kind="warn")`, switch theme → message content contains the new `yellow` color value;

  5. `test_promptbar_message_owner_survives_theme_change`: after theme switch, `owner` and text unchanged.

- **Acceptance commands**: `.venv\Scripts\python.exe -m pytest tests/test_theme_subscribe.py -q`


### Step 4 — Full Gate + Documentation Backfill


- **Files changed**: `.trae/documents/theme-ownership-refactoring-plans/overview.md` (§5 index adds F row, §10 audit appends, §11 commit log backfills real results).

- **Acceptance commands (full)**:

  ```
  .venv\Scripts\python.exe -m pytest tests/ -q

  .venv\Scripts\python.exe -m tools.smoke_test run --skip-slow

  .venv\Scripts\python.exe -m tools.smoke_test compare        # expect exit 0 zero drift
  ```


## F.5 Risk List and Rollback Paths


| Risk | Mitigation | Rollback |
|---|---|---|
| Future Textual adding a public `on_mount` to `Container`/`Vertical` causing shadowing (same class as 29eeb52) | F3 already measured currently none; if upstream changes, a single `super()` line suffices (probe conclusion documented in comments) | single commit revert |
| Message re-render accidentally harms LSP echo's `owner` semantics | `_render_message` is a pure visual function, does not touch `owner`/callback; case 5 pins it down | single commit revert |
| smoke compare drift | Startup path visually unchanged (only adds "on switch" behavior); if drift occurs, attribute it via the existing flow first before handling — do not change assertions directly | re-shoot per baseline flow |
| `_show_message` signature change affects external callers | F8 forensics: only `write`/`idle` two internal callers, no external dependency | signature revert |


## F.6 Interaction Diagram


```mermaid
sequenceDiagram

    participant U as :theme command

    participant T as theme.py (L2 infrastructure)

    participant P as TerminalPanel

    participant B as PromptBar

    U->>T: set_theme(name)

    T->>T: _active = THEMES[name]

    T->>P: _notify() → _apply_theme()

    P->>P: header bg/color + view bg + refresh_header()

    T->>B: _notify() → _apply_theme()

    B->>B: 4 background spots (existing)

    B->>B: active → prompt.styles.color = prefix_attr(mode)

    B->>B: message.display → _render_message() (re-render with new color, owner unchanged)

    T-->>U: return Theme

```


## F.7 Commit Planning


- Single commit: `fix(ui): close legacy theme gaps in TerminalPanel and PromptBar`

- Lands on `ref/theme-ownership` (worktree `<worktree>`); **commit not pushed** (established constraint).


## F.8 Execution Results (2026-09-27 backfill)


| Step | Result |
|---|---|
| Step 1 TerminalPanel | Trio landed (`_theme_unsubscribe` / `on_mount` subscription / `on_unmount` unsubscription / `_apply_theme` with `refresh_header()`); no `super()` (F3 measured) |
| Step 2 PromptBar | `prefix_spec` + `_show_message(text, attr)` signature refactor + `_render_message` re-render + two tail segments in `_apply_theme`; `write`/`idle` all callers consolidated |
| Step 3 Unit tests | `test_theme_subscribe.py` 4 → 9 passed (5 new cases) |
| Step 4 Gate | pyright strict **0 errors**; pytest full suite all green; smoke run **882/882**, compare **932/932 exit 0 zero drift** |


### Deviations From Plan (all verified better in implementation)


1. **`prefix_attr(mode) -> str` → `prefix_spec(mode) -> tuple[str, str]`**: `activate`

   needs both prefix and attr; the tuple version lets both sites share the same default, eliminating the plan-uncovered duplicate `PREFIXES.get` default literal (the plan's intent of "avoid default-value drift" is fully realized).

2. **Case 2 assertion method**: the plan wrote "assert unsubscribe hook set to None", but pyright strict's `reportPrivateUsage` blocks external access to `_theme_unsubscribe` → changed to a behavioral assertion (switch theme after unmount, dock style keeps its original value), which avoids the private surface and is closer to the real contract.

3. **`OWNER_LSP` import source**: the plan miswrote it as `theme.OWNER_LSP`; the constant is actually defined in `commandline.py`, and the test imports it from `yate.editor_view.commandline`.


## F.9 Four-Dimension Review Follow-up (2026-09-27)


Two "suggestion-level" fixes from the second review (commit see §F.7 commit message):


1. **`activate()` clears `_message`**: when the prompt opens, discard the previous message's `(text, attr)` residue — the state machine tightens to "prompt and message are mutually exclusive and not held simultaneously", eliminating harmless redundancy (the `display=False` guard would have made it consequence-free anyway).

2. **Unmount test removes shutdown dependency**: `test_terminal_panel_unsubscribes_on_unmount`

   is changed to explicit `await panel.remove()` to trigger unmount (within run_test), no longer depending on Textual shutdown's ordering of `on_unmount` calls; forensics show `TerminalView.shutdown` early-returns when `proc is None` plus Editor-side try/except fallback, so the existing exit path is safe after explicit remove.


Gate re-verification: pyright 0 errors, pytest all green, smoke run 882/882 + compare 932/932 exit 0 zero drift.
