# fancy-sym Review Issue Fix Plan (review-fixes)

Source: code review of the feat/fancy-sym branch (2026-09-28, worktree
`E:\Jermaine\yate-fancy-sym-review`). All three issues were cross-confirmed by two verifiers
and verified as **introduced by this branch** (master comparison evidence in the review report).

## 1. Goals and Non-Goals

**Goals**

1. F1: Errors for unknown `screen_saver.characters` role names enter the startup warning banner
   (restoring the same error channel as unknown themes).
2. F2: Add test coverage for the idle auto-trigger chain (on_event poke, `_check_idle`
   polling auto-start, re-trigger prevention guard, interval=0 / enable=False skips).
3. F3: `toggle_screensaver` distinguishes "no whitelist configured" from "whitelist entirely invalid":
   the latter reports an error and refuses to start the screensaver, no longer silently falling back to the full roster.

**Non-Goals**

- No changes to the `ScreensaverScreen` parade mechanism, sprite data, or renderer;
- No refactoring of the `_ext_messages` snapshot mechanism (existing semantics stay as-is);
- No handling of review exclusions (`prevent_default`, render caching, and other low-value noise).

## 2. Alternatives and Rejection Rationale

### F1 (error timing)

| Option | Description | Verdict |
|---|---|---|
| A. Move the validation block earlier | Move the whitelist validation at app.py:186-196 (together with `_idle` creation) to before `self.editor = Editor(...)` (after the theme fallback block), colocated with the existing unknown-theme pattern | **Adopted**: smallest change; errors naturally enter the snapshot |
| B. Re-read config.errors at Editor mount | Change `Editor.on_mount` to read live instead of the init snapshot | Rejected: touches existing snapshot semantics, large blast radius, and `_ext_messages` also has later append paths (editor.py:307/1521) — entangled semantics |
| C. app directly mutates `editor._ext_messages` | L4 appends to the Editor private list after construction | Rejected: reads/writes internal state downward, violating layering spirit |

### F3 (whitelist fallback semantics)

| Option | Description | Verdict |
|---|---|---|
| A. Distinguish the two empty cases at runtime | Whitelist configured but empty after filtering → `message()` error, no screensaver; not configured (empty tuple) → full roster (current semantics) | **Adopted**: precise semantics, localized change |
| B. Keep fallback + warn every time | Silent fallback but with a message hint | Rejected: a warning on every screensaver start, too noisy |
| C. Disable screensaver at config validation | Validate roster validity in `_extract_screen_saver` | Rejected: config.py deliberately does not depend on the sprite package (current design, declared in R4/docs); reverse knowledge must not be introduced |

### F2 (tests)

- Adopted: extend `tests/test_screensaver.py` (the existing home for this feature's tests),
  injecting an "always-expired" tracker via `IdleTracker(clock=lambda: 0.0)` +
  directly driving the public method `app._check_idle()`, avoiding real waiting and monkeypatching.

## 3. Step-by-Step Implementation Plan

### Step 1 — F1: Move the validation block earlier

- Input: `yate/app.py` `YateApp.__init__` (currently lines 172-196).
- Files changed: `yate/app.py`.
- Concrete change: move the block

  ```python
  self._idle = IdleTracker() if self.config.screen_saver.enable else None
  known = set(character_names())
  for name in self.config.screen_saver.characters:
      if name not in known:
          self.config.errors.append(f"unknown screensaver character: {name!r}")
  ```

  wholesale (including comments) to after the theme fallback block (`self.theme = wanted_textual`,
  ~line 170) and before `self.editor = Editor(...)` (line 172);
  delete the original location after `register_commands`.
- Output: unknown role-name errors land before the Editor snapshot and enter the startup banner.
- Acceptance: `python -m pytest tests/test_screensaver.py -q` all green;
  new assertion in Step 3 case (f).

### Step 2 — F3: Fully-invalid whitelist guard

- Input: `yate/editor.py` `toggle_screensaver` (~lines 1454-1477).
- Files changed: `yate/editor.py`.
- Concrete change:

  ```python
  configured = self.config.screen_saver.characters
  known = set(character_names())
  if configured:
      wanted = tuple(name for name in configured if name in known)
      if not wanted:
          self.message("screensaver: no valid screen_saver.characters entry")
          return
  else:
      wanted = ()
  self.push_overlay(ScreensaverScreen(wanted or character_names(),
                                      self.config.screen_saver.switch))
  ```

  (docstring updated in sync: explains that "a fully invalid whitelist refuses to start the screensaver".)
- Output: a fully misspelled whitelist no longer silently falls back to the full roster; mixed valid lists behave unchanged
  (invalid entries are already reported at startup by F1).
- Acceptance: Step 3 case (e).

### Step 3 — F2: Auto-trigger chain tests

- Input: `tests/test_screensaver.py` (appended cases).
- Files changed: `tests/test_screensaver.py`.
- New cases:

  1. `test_idle_poll_auto_starts_screensaver`: default rc enables the screensaver,
     `app._idle = IdleTracker(clock=lambda: 0.0)` (always expired),
     call `app._check_idle()` → `isinstance(app.screen, ScreensaverScreen)`;
  2. `test_idle_poll_never_retriggers_while_active`: after auto-start, call
     `app._check_idle()` again; the screensaver remains on top and the screen stack depth is unchanged
     (the anti push/pop one-second-loop guard stated in the docstring);
  3. `test_idle_poll_skips_when_interval_zero`: rc `interval = 0` +
     always-expired tracker → no screensaver;
  4. `test_idle_poll_skips_when_disabled`: rc `enable = False` →
     `app._idle is None`, `_check_idle()` does not start the screensaver;
  5. `test_on_event_pokes_idle_tracker`: replace `app._idle` with a
     recording subclass; after `pilot.press("x")`, the poke count is ≥ 1;
  6. `test_all_invalid_whitelist_is_reported_and_refused` (corresponds to F3):
     rc `characters = ["nope1", "nope2"]` → after toggle,
     `config.errors` contains two unknown records (F1 timing) and the screen is not pushed.
- Output: all 5 auto-trigger chain paths + the F3 guard have regression assertions.
- Acceptance: `python -m pytest tests/test_screensaver.py -q` all green.

### Step 4 — Documentation check

- Files changed (only if matched): `yate/docs/yaterc.en.md`,
  `yate/docs/yaterc.zh.md`.
- Check point: if the docs describe the "invalid roster falls back / unconfigured means full" semantics,
  add a sentence "a fully invalid list refuses to start the screensaver and reports an error"; if no match, skip this step.

### Step 5 — Full gate and wrap-up

- Acceptance commands (run inside the worktree):

  ```text
  python -m pytest tests/ -q          # all green (including 20+ architecture guard cases)
  python -m tools.smoke_test run --fail-only   # smoke all pass (exit 0)
  ```

- pyright note: the worktree is affected by the venv editable install (`.pth` pointing to the main repo),
  so results cannot be reproduced authoritatively; Step 5 relies on pytest + architecture tests; before merging, the
  author runs `python -m pyright yate/ tests/ tools/` in the standard environment to confirm.
- Commit: `fix(screensaver): surface unknown character errors and guard
  invalid whitelist` (or 1-2 commits by split granularity).

## 4. Risk Register and Rollback

| Risk | Mitigation |
|---|---|
| Moving the validation block earlier changes `_idle` creation timing (still before any event loop starts) | `_idle` is only read by `on_event`/`_check_idle`, both of which can only fire after mount |
| The F3 guard accidentally hitting a "legitimately empty whitelist" | The branch condition distinguishes by whether `configured` is empty; an empty tuple keeps full-roster semantics; cases (e)/(f) cover both directions |
| Test injection replacing `_idle` racing the real set_interval | Cases call `_check_idle()` directly, synchronously driven, not relying on the real 1s timer; assert after pilot.pause |
| Rollback path | The three changes are independent of each other and all small diffs; a single `git revert` reverts everything |

## 5. Interaction Sketch (timing after the F1 fix)

```mermaid
flowchart TB
    subgraph INIT["YateApp.__init__ (post-fix order)"]
        A1["theme validation (existing)"] --> A2["F1: whitelist validation moved earlier<br/>config.errors.append"]
        A2 --> A3["Editor construction<br/>snapshot _ext_messages (incl. new errors)"]
        A3 --> A4["_idle creation"]
    end
    A3 --> B["on_mount: banner shows<br/>yaterc: unknown screensaver character"]
    style A2 fill:#c8e6c9,color:#1a5e20
    style B fill:#bbdefb,color:#0d47a1
```

## 6. Execution Results Backfill (2026-09-28)

| Step | Result |
|---|---|
| Step 1 (F1 timing moved earlier) | Done: the validation block + `_idle` creation moved to before `Editor(...)` (app.py:172-185), comments rewritten in sync as snapshot-timing notes |
| Step 2 (F3 guard) | Done: `configured` empty → full roster; non-empty but empty after filtering → `message()` error and refuses to start (editor.py toggle_screensaver) |
| Step 3 (F2 tests) | Done: 6 new cases added (auto-start / re-trigger prevention / interval=0 / enable=False / on_event poke / fully invalid whitelist refusal), 19 cases in the file all green |
| Step 4 (docs) | Matched and modified: yaterc.en.md:385, yaterc.zh.md:346 add "fully invalid whitelist refuses to start, no fallback to all" |
| Step 5 (gate) | `pytest tests/ -q` all green; `python -m tools.smoke_test run --fail-only` 932/932 checks, 89/89 scenarios, exit 0 |

- Commit: `f5b2769 fix(screensaver): surface unknown character errors and guard whitelist`
- Deviation record: no substantive deviations. pyright was waived in the worktree as planned
  (the venv editable `.pth` pointing to the main repo causes resolution artifacts); before merging,
  `python -m pyright yate/ tests/ tools/` must be run in the standard environment for final verification.
