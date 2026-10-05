# fancy-sym Review Issue Fix Plan (review-fixes)


> **Implementation Status**: ✅ Implemented — 2026-10-05 full verification: the document's self-description is consistent with the code artifacts.

`<worktree>`). All three issues were cross-confirmed by two verifiers,

and verified as **introduced by this branch** (master comparison evidence is in the review report).



## I. Goals and Non-Goals


**Goals**


1. F1: Errors for unknown `screen_saver.characters` character names are surfaced in the startup warning banner

   (restoring the same error channel as for unknown themes).

2. F2: Fill in test coverage for the idle auto-trigger chain (on_event poke, `_check_idle`

   polling auto-start, re-trigger guard, interval=0 / enable=False skips).

3. F3: `toggle_screensaver` distinguishes "whitelist not configured" from "all whitelist entries invalid":

   the latter reports an error and refuses to open the screen, no longer silently falling back to the full roster.



**Non-Goals**


- Do not change the `ScreensaverScreen` parade mechanism, sprite data, or renderer;

- Do not refactor the `_ext_messages` snapshot mechanism (existing semantics remain as-is);

- Do not handle review exclusions (`prevent_default`, render caching, and other low-value noise).



## II. Alternative Approaches and Rejection Rationale


### F1 (Error Timing)


| Approach | Description | Conclusion |
|---|---|---|
| A. Move validation block earlier | Move the whitelist validation in app.py:186-196 (along with `_idle` creation) to before `self.editor = Editor(...)` (after the theme fallback block), aligning with the existing pattern for unknown themes | **Adopted**: smallest change, errors naturally enter the snapshot |
| B. Re-read config.errors on Editor mount | Change `Editor.on_mount` to read in real time instead of the init snapshot | Rejected: touches existing snapshot semantics, large blast radius, and `_ext_messages` has subsequent append paths (editor.py:307/1521), semantically entangled |
| C. app directly mutates `editor._ext_messages` | Append to Editor's private list after L4 construction | Rejected: reads/writes internal state from below, violates layering spirit |



### F3 (Whitelist Fallback Semantics)


| Approach | Description | Conclusion |
|---|---|---|
| A. Distinguish two kinds of empty at runtime | Whitelist configured but empty after filtering → `message()` reports error and does not open screen; not configured (empty tuple) → full roster (current semantics) | **Adopted**: precise semantics, localized change |
| B. Keep fallback + warn each time | Silently fall back but message a hint | Rejected: warns on every screen open, too noisy |
| C. Disable screensaver at config-layer validation | Validate roster validity inside `_extract_screen_saver` | Rejected: config.py deliberately does not depend on the sprite package (current design, declared in R4/docs), cannot introduce reverse knowledge |



### F2 (Testing)


- Adopted: extend `tests/test_screensaver.py` (the existing home for this feature's tests),

  using `IdleTracker(clock=lambda: 0.0)` to inject an "always-expired" tracker +

  directly driving the public method `app._check_idle()`, avoiding real waits and monkeypatching.



## III. Step-by-Step Implementation Plan


### Step 1 — F1: Move Validation Block Earlier


- Input: `yate/app.py` `YateApp.__init__` (currently lines 172-196).

- File changed: `yate/app.py`.

- Specific change: Move the block


```python

self._idle = IdleTracker() if self.config.screen_saver.enable else None

known = set(character_names())

for name in self.config.screen_saver.characters:

    if name not in known:

        self.config.errors.append(f"unknown screensaver character: {name!r}")

```


(including comments) to after the theme fallback block (`self.theme = wanted_textual`,

~line 170) and before `self.editor = Editor(...)` (line 172);

delete it from its original position after `register_commands`.

- Output: Unknown character name errors land before the Editor snapshot, entering the startup banner.

- Acceptance: `python -m pytest tests/test_screensaver.py -q` all green;

  new assertion in Step 3 case (f).



### Step 2 — F3: All-Invalid Whitelist Guard


- Input: `yate/editor.py` `toggle_screensaver` (~lines 1454-1477).

- File changed: `yate/editor.py`.

- Specific change:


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


  (docstring updated accordingly: explain "all-invalid whitelist refuses to open screen".)

- Output: A fully-mistyped whitelist no longer silently falls back to the full roster; mixed valid rosters behave unchanged

  (invalid entries already reported at startup by F1).

- Acceptance: Step 3 case (e).



### Step 3 — F2: Auto-Trigger Chain Tests


- Input: `tests/test_screensaver.py` (append cases).

- File changed: `tests/test_screensaver.py`.

- New cases:


  1. `test_idle_poll_auto_starts_screensaver`: default rc enables screensaver,

     `app._idle = IdleTracker(clock=lambda: 0.0)` (always expired),

     call `app._check_idle()` → `isinstance(app.screen, ScreensaverScreen)`;

  2. `test_idle_poll_never_retriggers_while_active`: after auto-open, call

     `app._check_idle()` again, screen still present and screen stack depth unchanged

     (the push/pop one-second loop guard documented in the docstring);

  3. `test_idle_poll_skips_when_interval_zero`: rc `interval = 0` +

     always-expired tracker → screen does not open;

  4. `test_idle_poll_skips_when_disabled`: rc `enable = False` →

     `app._idle is None`, `_check_idle()` does not open screen;

  5. `test_on_event_pokes_idle_tracker`: replace

     `app._idle` with a recording subclass, after `pilot.press("x")` poke count ≥ 1;

  6. `test_all_invalid_whitelist_is_reported_and_refused` (corresponds to F3):

     rc `characters = ["nope1", "nope2"]` → after toggle

     `config.errors` contains two unknown records (F1 timing) and screen not pushed.

- Output: 5 paths of the auto-trigger chain + the F3 guard all have regressible assertions.

- Acceptance: `python -m pytest tests/test_screensaver.py -q` all green.



### Step 4 — Documentation Check


- Files changed (only if hit): `yate/docs/yaterc.en.md`,

  `yate/docs/yaterc.zh.md`.

- Check point: If the docs describe the semantics of "invalid roster fallback / full roster when unconfigured",

  add a sentence "all invalid will refuse to open screen and report an error"; skip this step if no hit.



### Step 5 — Full Gate and Wrap-Up


- Acceptance commands (run inside worktree):


```text

python -m pytest tests/ -q          # all green (incl. 20+ architecture-guard cases)

python -m tools.smoke_test run --fail-only   # smoke all pass (exit 0)

```


- pyright note: The worktree is affected by the venv editable install (`.pth` pointing to the main repo),

  making authoritative reproduction impossible; Step 5 relies on pytest + architecture tests. Before merging,

  the author must run `python -m pyright yate/ tests/ tools/` in a standard environment to confirm.

- Commit: `fix(screensaver): surface unknown character errors and guard

  invalid whitelist` (or 1-2 commits by split granularity).



## IV. Risk List and Rollback


| Risk | Mitigation |
|---|---|
| Moving the validation block changes the `_idle` creation timing (still before any event loop starts) | `_idle` is only read by `on_event`/`_check_idle`, both of which can only trigger after they are mounted |
| F3 guard mistakenly hits "legitimately empty whitelist" | Branch condition distinguishes by whether `configured` is empty; empty tuple keeps full-roster semantics; cases (e)/(f) cover both directions |
| Test injection replacing `_idle` races with the real set_interval | Cases drive `_check_idle()` synchronously, not relying on the real 1s timer; assert after pilot.pause |
| Rollback path | The three changes are mutually independent and all small diffs; a single `git revert` commit rolls back the whole thing |



## V. Interaction Diagram (F1 Post-Fix Timing)


```mermaid

flowchart TB

    subgraph INIT["YateApp.__init__（修复后顺序）"]

        A1["theme 校验（既有）"] --> A2["F1: 白名单校验前移<br/>config.errors.append"]

        A2 --> A3["Editor 构造<br/>快照 _ext_messages（含新报错）"]

        A3 --> A4["_idle 创建"]

    end

    A3 --> B["on_mount: 横幅显示<br/>yaterc: unknown screensaver character"]

    style A2 fill:#c8e6c9,color:#1a5e20

    style B fill:#bbdefb,color:#0d47a1

```



## VI. Execution Result Backfill (2026-09-28)


| Step | Result |
|---|---|
| Step 1 (F1 timing moved earlier) | Done: validation block + `_idle` creation moved before `Editor(...)` (app.py:172-185), comment rewritten accordingly to document the snapshot timing |
| Step 2 (F3 guard) | Done: `configured` empty → full roster; non-empty but filtered empty → `message()` reports error and refuses to open screen (editor.py toggle_screensaver) |
| Step 3 (F2 tests) | Done: added 6 cases (auto-open / re-trigger guard / interval=0 / enable=False / on_event poke / all-invalid whitelist refused), 19 cases in file all green |
| Step 4 (docs) | Hit and modified: yaterc.en.md:385, yaterc.zh.md:346 added "all-invalid whitelist refuses to start, does not fall back to all" |
| Step 5 (gate) | `pytest tests/ -q` all green; `python -m tools.smoke_test run --fail-only` 932/932 checks, 89/89 scenarios, exit 0 |


- Commit: `f5b2769 fix(screensaver): surface unknown character errors and guard whitelist`

- Deviation record: No material deviation. pyright is waived in the worktree as planned (venv editable `.pth`

  pointing to the main repo causes parsing artifacts), must run

  `python -m pyright yate/ tests/ tools/` for final verification in a standard environment before merging.
