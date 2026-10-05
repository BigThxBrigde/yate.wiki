# SP5 — keymaps and registries (N20 N21 N23 N25)



> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: the documentation's self-description is consistent with the code artifacts.



## Exclusive file list



**Product (explicitly authorized file-by-file in the task brief):**

- `yate/keymaps/vim.py` (N20 N21)

- `yate/keymaps/base.py` (N23 N25)



**Tests:** `tests/test_vim_keymap.py`, `tests/test_registries.py` (additions only)



**Must not touch**: `tests/test_app_textual.py` (SP6 exclusive), `yate/registries.py` (N25 only changes base.py's

callable alias; verified to have no cross-file references — see below), and any other files.



## Step 0: Current-state review



Verify each P2 original anchor line by line (N20: visual `gg` dead code; N21: `if key == "o": pass`; N23: `add_binding`

leaving old binding residue after overwriting `_index`; N25: base.py:160 `Action = Callable[...]` shares its name with the

dataclass in registries.py). **Verified facts**: `keymaps/__init__.py` does not re-export the `Action` alias, and `docs/`

has zero references — N25's blast radius is confined to the single file base.py. If any external reference is found during

implementation, stop and report it.



## Item execution



### N20 — visual mode `gg` dead-code handling



1. **Input**: P2 original N20 line (`pending` is always empty and `"g"` ∈ motion table, making the second branch

   unreachable; remove the dead branch or fix the condition to make it reachable).

2. **Step**: Read the current state of the visual-mode `gg` branch; default to **removing the dead branch** (minimal

   change; supporting visual gg in real vim is a new feature, outside the scope of P2); if you prefer to implement visual

   gg jumping, report to the lead agent for a decision first — do not expand functionality on your own.

3. **Output**: dead branch removed, visual-mode key behavior unchanged (`gg` under visual remains unreachable/no-op,

   solidified per the actual post-removal semantics).

4. **Acceptance**: existing vim test cases all green; add a solidified test case recording the post-removal behavior

   (the actual behavior of `gg` under visual).



### N21 — delete `if key == "o": pass` dead code



1. **Input**: P2 original N21 line.

2. **Acceptance**: removed; existing vim test cases all green.



### N23 — old binding residue after `add_binding` overwrite



1. **Input**: P2 original N23 line (when overwriting, remove the old entry with the same raw key from the `bindings` list).

2. **Step**: Read the current dual-write state of `add_binding` against `_index` and the `bindings` list; the overwrite

   path should also clean up the old entry in the list.

3. **Output**: after repeating `add_binding` with the same key, help (modals iterating over `bindings`) shows only one entry.

4. **Acceptance**: add a **Keymap-layer** guard in `test_vim_keymap.py` — after two `add_binding` calls with the same raw

   key, assert that `bindings` has only one entry for that key. **No app-level assertions** (modals rendering tests live in

   SP6's exclusive file); if you believe app-level verification is necessary, report to the lead agent for coordination —

   do not cross boundaries and modify files.



### N25 — rename `Action` alias to `ActionFunc`



1. **Input**: P2 original N25 line (rename the callable alias to `ActionFunc`, aligning with registries' `CommandFunc` naming).

2. **Step**: within base.py, `Action = Callable[...]` → `ActionFunc = Callable[...]`; update all usage sites in that file;

   a fully green pyright confirms nothing was missed.

3. **Output**: both name collisions eliminated; the dataclass `Action` in `registries.py` is left untouched.

4. **Acceptance**: pyright 0 diagnostics (full-repo recheck done by the lead agent at closeout); existing

   `test_registries.py` cases all green; report notes "verified docs/ and keymaps/__init__ have no references, no doc

   sync needed".



## Closeout checklist



- [ ] `.venv\Scripts\python.exe -m pyright yate/keymaps/vim.py yate/keymaps/base.py tests/test_vim_keymap.py tests/test_registries.py` → 0 diagnostics

- [ ] `.venv\Scripts\python.exe -m pytest tests/test_vim_keymap.py tests/test_registries.py -q` → exit 0

- [ ] Report: change list + actually-run commands and results + N20 handling choice (delete/implement) + calibration record



## Calibration record



(Implemented 2026-09-25)



- All four anchors still exist, no expired items: N20 actually lands at vim.py:249 (anchor 240-245, line drift);

  N21 actually lands at vim.py:381-382 (anchor 372-373, line drift); N23 (base.py:229-240),

  N25 (base.py:160/168/232) match the anchors.

- N20 handling: **removed the dead branch** (condition collapsed to `key in _MOTION_CODES`). Implementing visual gg is a

  new feature and was not done; post-removal semantics unchanged (under visual, after `g` hits the motion table,

  `code == "g"` directly breaks), solidified test case `test_visual_gg_presses_change_nothing`.

- N25 blast-radius recheck (stronger than the plan recorded): the `docs/` directory **does not exist** (grep reports IO

  error), `keymaps/__init__.py` confirmed to re-export only `ActionContext/KeyBinding/KeyUi/Keymap/key_name/

  parse_key`; full-repo grep confirmed keymaps alias `Action` references are only 3 sites within base.py, the rename

  confined to a single file. If docs/ is later rebuilt, note the alias has already been renamed.

- N23 guard landed at the Keymap layer as planned (two cases in test_vim_keymap.py), without touching app-level tests.
