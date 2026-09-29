# Plan F — Legacy Theme Gap Remediation: TerminalPanel Subscription + PromptBar Dynamic Color Re-render

> Source: two **pre-existing** gaps from the 2026-09-27 second-round review.
> Both are old debts that existed before the refactoring and fall outside the scope of
> plan_A–E (see F1/F7), not introduced by this round of refactoring; this plan
> brings them under unified governance.

## F.1 Factual Baseline (measured 2026-09-27)

| # | Fact | Location |
|---|---|---|
| F1 | `TerminalPanel.on_mount` flushes header/view colors once, **with no subscription**; after switching themes, stale colors linger | `yate/editor_view/terminal.py:421-426` |
| F2 | TerminalPanel is mounted at startup and hidden with `display=False` (not unmounted) → `on_mount` runs only once per lifetime, so the gap inevitably shows | `yate/editor.py:246,255`; `terminal.py:447,461` |
| F3 | `Vertical` MRO has **no public `on_mount`** (measured probe: `textual.containers.Vertical` → none) → adding `on_mount` does not constitute shadowing; no `super()` needed, no `@override` | Probe output 2026-09-27 |
| F4 | `TerminalView.render_line` reads `theme.active()` live for each line; it self-heals as soon as there is output, but **there is no redraw while idle**, so the background lingers | `terminal.py:290` |
| F5 | `PromptBar._apply_theme` only refreshes 4 backgrounds; the active prompt prefix color is written once into `styles.color` at `activate()` time | `yate/editor_view/commandline.py:264-269,300` |
| F6 | Message line color is burned into content as Rich markup at `_show_message` time (`[{color}]text[/]`); after switching themes, the old color lingers until the next message | `commandline.py:327` |
| F7 | The old L3 `apply_theme` never covered terminal — the gap is inherited (the 8 flush points in `046fcff^:yate/editor.py` contain no terminal) | git forensics `046fcff^` |
| F8 | `write`/`idle` are the only callers of `_show_message`; `owner` semantics are independent of color | `commandline.py:310-318` |

## F.2 Goals and Non-Goals

**Goals**

- G1: `TerminalPanel` completes the component self-contained trio (`_apply_theme` + `on_mount` subscription + `on_unmount` unsubscription); theme switches take effect immediately.
- G2: `PromptBar` on theme switch: ① the active prompt prefix color is re-fetched per the new theme; ② the current message line is re-rendered per the new theme (text and `owner` unchanged).
- G3: Unit tests cover both behaviors; full gate + smoke compare show zero drift.

**Non-Goals**

- ANSI 256/truecolor in the terminal content area does not follow the theme (emulator semantics, same as VS Code; `TerminalView` reading active live is sufficient).
- No new broadcast mechanism/protocol/events — reuse `theme.subscribe` (plan_A infrastructure).
- Does not handle `CommandInput` placeholder/cursor coloring (driven by Textual design tokens, already follows automatically via the `to_textual_theme` bridge).

## F.3 Alternatives and Rejection Rationale

| Option | Description | Verdict |
|---|---|---|
| **1. Component self-contained trio (adopted)** | Both TerminalPanel and PromptBar subscribe to the broadcast inside the component, self-refresh and self-draw | Fully consistent with plan_C's seven-component pattern; architectural direction unchanged |
| 2. L3 manual flush (rejected) | Append `terminal_panel._apply_theme()` inside `Editor.set_theme` | Violates the component self-containment principle; a regression against the T2 remediation direction; the PromptBar case would likewise fall back to L3, effectively reviving the deleted `apply_theme` |
| 3. Message color via Textual design tokens (rejected) | Stop burning color into the message line via markup; use CSS variables like `$text` instead | Messages are rendered via `Static.update(Rich markup)`, so the retrofit cost is high; and it introduces a second mapping surface from "yate Theme fields → Textual variables", duplicating the existing `to_textual_theme` bridge |

## F.4 Step-by-Step Implementation Plan

### Step 1 — TerminalPanel trio

- **Input**: F1/F2/F3/F4.
- **Files changed**: `yate/editor_view/terminal.py`.
- **Output**:
  - `_theme_unsubscribe: Callable[[], None] | None = None` class attribute;
  - `_apply_theme()`: header `background=t.panel` / `color=t.fg_dim`, view `background=t.bg`, `refresh_header()` (rebuilds the cached header text, identical item-by-item to the F1 current values);
  - `on_mount`: `_apply_theme()` + `theme.subscribe(self._apply_theme)` (**no `super()`**, F3 measured no shadowing; no `@override`);
  - `on_unmount`: unsubscribe + set to `None` (same as chrome.py).
- **Acceptance commands**:
  ```
  $env:PYRIGHT_PYTHON_FORCE_VERSION='latest'; .venv\Scripts\python.exe -m pyright yate/ tests/ tools/
  .venv\Scripts\python.exe -m pytest tests/test_theme_subscribe.py -q
  ```

### Step 2 — PromptBar dynamic color re-render

- **Input**: F5/F6/F8.
- **Files changed**: `yate/editor_view/commandline.py`.
- **Output**:
  - Module-level small helper `prefix_attr(mode: str) -> str`: returns `PREFIXES.get(mode, (":", "yellow"))[1]` (shared by `activate` and `_apply_theme`, avoiding default-value drift);
  - `_show_message` signature changes from `(text, color: str | None)` to `(text, attr: str)` (a Theme attribute name rather than a burned-in hex); internally a new `_render_message()` that only does `self.message.update(...)` (resolving `theme.active()` at parse time);
  - New `_message: tuple[str, str] | None` (`(text, attr)`), written by `write`/`idle`;
  - `_apply_theme` appends at the end: when `active_mode is not None`, reset `prompt.styles.color` per `prefix_attr`; when `message.display`, call `_render_message()` to re-render (**does not touch `owner`/`active_mode`/callback state**, F8).
- **Acceptance commands**: same as Step 1 (also run `tests/test_commandline.py` if it exists).

### Step 3 — Unit tests

- **Files changed**: `tests/test_theme_subscribe.py` (extended; test files do not count toward the file-count criterion).
- **New cases**:
  1. `test_terminal_panel_follows_theme_change`: switch theme inside run_test → `terminal_panel.header.styles.background` becomes the new theme's `panel` color;
  2. `test_terminal_panel_unsubscribes_on_unmount`: after `remove()`, a subsequent `set_theme` does not touch the unmounted panel (unsubscription hook set to `None`);
  3. `test_promptbar_prompt_color_follows_theme_change`: after `activate("find")`, switch theme → `prompt.styles.color` == new theme `accent`;
  4. `test_promptbar_message_rerendered_on_theme_change`: after `write("...", kind="warn")`, switch theme → message content contains the new `yellow` color value;
  5. `test_promptbar_message_owner_survives_theme_change`: after theme switch, `owner` and text unchanged.
- **Acceptance command**: `.venv\Scripts\python.exe -m pytest tests/test_theme_subscribe.py -q`

### Step 4 — Full gate + documentation backfill

- **Files changed**: `.trae/documents/theme-ownership-refactoring-plans/overview.md` (§5 index adds F row, §10 audit appends, §11 commit log backfilled with real results).
- **Acceptance commands (full)**:
  ```
  .venv\Scripts\python.exe -m pytest tests/ -q
  .venv\Scripts\python.exe -m tools.smoke_test run --skip-slow
  .venv\Scripts\python.exe -m tools.smoke_test compare        # expect exit 0, zero drift
  ```

## F.5 Risk Register and Rollback Path

| Risk | Mitigation | Rollback |
|---|---|---|
| A future Textual release adds a public `on_mount` to `Container`/`Vertical`, causing shadowing (same class as 29eeb52) | F3 already measured: none today; if upstream changes, a one-line `super()` suffices (probe conclusion noted in comments) | Single-commit revert |
| Message re-render accidentally damages the `owner` semantics of LSP echo | `_render_message` is a purely visual function that never touches `owner`/callbacks; case 5 pins this down | Single-commit revert |
| smoke compare drift | Zero visual change on the startup path (only "on-switch" behavior is added); if drift appears, attribute it via the existing process first — never edit assertions directly | Re-shoot baseline per the baseline process |
| `_show_message` signature change affects external callers | F8 forensics: only `write`/`idle` internal callers, no external dependencies | Revert signature |

## F.6 Interaction Diagram

```mermaid
sequenceDiagram
    participant U as :theme command
    participant T as theme.py (L2 infra)
    participant P as TerminalPanel
    participant B as PromptBar
    U->>T: set_theme(name)
    T->>T: _active = THEMES[name]
    T->>P: _notify() → _apply_theme()
    P->>P: header bg/color + view bg + refresh_header()
    T->>B: _notify() → _apply_theme()
    B->>B: 4 backgrounds (existing)
    B->>B: active state → prompt.styles.color = prefix_attr(mode)
    B->>B: message.display → _render_message() (re-render in new colors, owner unchanged)
    T-->>U: return Theme
```

## F.7 Commit Plan

- Single commit: `fix(ui): close legacy theme gaps in TerminalPanel and PromptBar`
- Lands on `ref/theme-ownership` (worktree `D:/Programming/yate-theme-own-wt`); **commits are not pushed** (established constraint).

## F.8 Execution Results (backfilled 2026-09-27)

| Step | Result |
|---|---|
| Step 1 TerminalPanel | Trio landed (`_theme_unsubscribe` / `on_mount` subscription / `on_unmount` unsubscription / `_apply_theme` with `refresh_header()`); no `super()` (F3 measured) |
| Step 2 PromptBar | `prefix_spec` + `_show_message(text, attr)` signature refactor + `_render_message` re-render + two `_apply_theme` tail segments; all `write`/`idle` callers converged |
| Step 3 Unit tests | `test_theme_subscribe.py` 4 → 9 passed (5 new cases) |
| Step 4 Gate | pyright strict **0 errors**; pytest full suite all green; smoke run **882/882**, compare **932/932 exit 0 zero drift** |

### Deviations from Plan (all verified as improvements during implementation)

1. **`prefix_attr(mode) -> str` → `prefix_spec(mode) -> tuple[str, str]`**: `activate`
   needs both prefix and attr; the tuple version lets both sites share the same default,
   eliminating a `PREFIXES.get` default-literal duplication the plan did not cover
   (the plan's intent, "avoid default-value drift", is fully realized).
2. **Case 2 assertion style**: the plan said "assert the unsubscription hook is set to None",
   but pyright strict `reportPrivateUsage` blocks external access to `_theme_unsubscribe`
   → replaced with a behavioral assertion (after unmount, switching theme keeps the dock
   style at its original value), which touches no private surface and is closer to the
   real contract.
3. **`OWNER_LSP` import source**: the plan erroneously wrote `theme.OWNER_LSP`; the
   constant is actually defined in `commandline.py`, and the test imports it from
   `yate.editor_view.commandline`.

## F.9 Four-Dimension Review Follow-up (2026-09-27)

Two "suggestion-level" remediations from the second-round review (commit message see §F.7):

1. **`activate()` clears `_message`**: when the prompt opens, discard leftover
   `(text, attr)` from the previous message — the state machine is tightened to
   "prompt and message are mutually exclusive and never held simultaneously",
   removing harmless redundancy (the `display=False` guard already made it inconsequential).
2. **Unmount test drops the shutdown dependency**: `test_terminal_panel_unsubscribes_on_unmount`
   now triggers unmount explicitly via `await panel.remove()` (inside run_test),
   no longer relying on Textual's shutdown ordering to invoke `on_unmount`;
   forensics show `TerminalView.shutdown` early-returns when `proc is None` plus an
   Editor-side try/except fallback, so the existing exit path stays safe after an
   explicit remove.

Gate re-verification: pyright 0 errors, pytest all green, smoke run 882/882 + compare
932/932 exit 0 zero drift.
