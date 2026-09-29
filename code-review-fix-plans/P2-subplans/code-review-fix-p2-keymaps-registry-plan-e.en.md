# SP5 — keymaps and registries (N20 N21 N23 N25)

> Wave 2 · Scale M · The [P2 original](../code-review-fix-nice-to-have-plan-c.md) is the single normative source.

## Exclusive file list

**Product (explicitly authorized per file by the task brief):**
- `yate/keymaps/vim.py` (N20 N21)
- `yate/keymaps/base.py` (N23 N25)

**Tests:** `tests/test_vim_keymap.py`, `tests/test_registries.py` (new cases only)

**Do not touch**: `tests/test_app_textual.py` (exclusive to SP6), `yate/registries.py` (for N25, only the
callable alias in base.py changes; verified to have no cross-file references — see below), or any other file.

## Step 0: Re-verify current state

Check each P2 original anchor one by one (N20: visual `gg` dead code; N21: `if key == "o": pass`; N23: `add_binding`
overwriting `_index` leaves stale bindings behind; N25: base.py:160 `Action = Callable[...]` has the same name as the
dataclass in registries.py). **Verified facts**: `keymaps/__init__.py` does not re-export the `Action` alias, and there
are zero references across `docs/` — N25's blast radius is confined to the single file base.py. If any external
reference is found during implementation, stop and report.

## Item execution

### N20 — Disposal of visual-mode `gg` dead code

1. **Input**: the N20 line in the P2 original (`pending` is always empty and `"g"` ∈ the motion table, so the second
   branch is unreachable; delete the dead branch or fix the condition to make it reachable).
2. **Steps**: read the current state of the visual-mode `gg` branch; by default **delete the dead branch** (minimal
   change; support for visual gg in real vim would be a new feature, out of P2 scope); if inclined to implement visual
   gg jumps instead, report to the main agent for a decision first — do not expand scope on your own.
3. **Output**: dead branch deleted; visual-mode key behavior unchanged (under visual, `gg` remains unreachable/no-op,
   with the actual post-deletion semantics locked in).
4. **Acceptance**: all existing vim cases stay green; a new locking case records the post-deletion behavior (actual
   behavior of `gg` under visual).

### N21 — Delete `if key == "o": pass` dead code

1. **Input**: the N21 line in the P2 original.
2. **Acceptance**: deleted; all existing vim cases stay green.

### N23 — Stale binding left behind after `add_binding` overwrite

1. **Input**: the N23 line in the P2 original (on overwrite, remove the old entry with the same raw key from the
   `bindings` list).
2. **Steps**: read the current dual-write state of `_index` and the `bindings` list in `add_binding`; on the overwrite
   path, clean the stale list entry in sync.
3. **Output**: after repeated `add_binding` with the same key, help (modals iterate `bindings`) shows only one entry.
4. **Acceptance**: add a **Keymap-layer** guard in `test_vim_keymap.py` — after two `add_binding` calls with the same
   raw key, assert that only one entry for that key exists in the `bindings` list. **No app-level assertion** (modal
   rendering tests live in SP6's exclusive file); if app-level verification is deemed necessary, report to the main
   agent for coordination — do not overstep and modify files.

### N25 — Rename the `Action` alias to `ActionFunc`

1. **Input**: the N25 line in the P2 original (rename the callable alias to `ActionFunc`, aligning with the registries'
   `CommandFunc` naming).
2. **Steps**: in base.py change `Action = Callable[...]` to `ActionFunc = Callable[...]`; update all usage sites
   within that file; pyright fully green confirms nothing was missed.
3. **Output**: the name collision between the two is eliminated; the dataclass `Action` in `registries.py` stays
   untouched.
4. **Acceptance**: pyright 0 diagnostics (full-repo re-check handled by the main agent at wrap-up); existing cases in
   `test_registries.py` stay green; the report notes "verified no references in docs/ or keymaps/__init__, no doc
   sync needed".

## Wrap-up checklist

- [ ] `.venv\Scripts\python.exe -m pyright yate/keymaps/vim.py yate/keymaps/base.py tests/test_vim_keymap.py tests/test_registries.py` → 0 diagnostics
- [ ] `.venv\Scripts\python.exe -m pytest tests/test_vim_keymap.py tests/test_registries.py -q` → exit 0
- [ ] Report: change list + actually-run commands and results + N20 disposal choice (delete/implement) + calibration record

## Calibration record

(Implemented 2026-09-25)

- All four anchors still exist, no invalid entries: N20's actual location is vim.py:249 (anchor 240-245, line drift);
  N21's actual location is vim.py:381-382 (anchor 372-373, line drift); N23 (base.py:229-240) and
  N25 (base.py:160/168/232) match their anchors.
- N20 disposal: **delete the dead branch** (condition narrowed to `key in _MOTION_CODES`). Visual gg implementation is
  a new feature and was not done; semantics unchanged after deletion (under visual, `g` hits the motion table and then
  `code == "g"` breaks out directly); locking case `test_visual_gg_presses_change_nothing`.
- N25 blast-radius re-verification (stronger than what the plan recorded): the `docs/` directory **does not exist**
  (grep reported an IO error), and `keymaps/__init__.py` was confirmed to re-export only
  `ActionContext/KeyBinding/KeyUi/Keymap/key_name/parse_key`; a full-repo grep confirmed that references to the keymaps
  alias `Action` are only 3 places inside base.py, so the rename is confined to a single file. If the docs/ directory
  is ever rebuilt, note that the alias has been renamed.
- N23 guard implemented at the Keymap layer as planned (two cases in test_vim_keymap.py); app-level tests untouched.
