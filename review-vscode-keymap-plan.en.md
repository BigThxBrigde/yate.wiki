# review-vscode-keymap-plan

Source: Gitee issue IKJ2V1 "Review vscode keymap" —
① review whether the vscode keymap is fully functional; ② check that it does not conflict with or override the vim keymap; fix any issues found.

Branch/worktree: `enh/review-vscode-keymap` @ `../../yate-review-vscode-keymap` (based on master 24fed04).

## I. Goals and Non-Goals

**Goals**

1. Gather evidence across the entire table of `yate/keymaps/vsc.py`: whether each bound action is registered, and whether the raw key is reachable.

2. Investigate conflicts/overlap between vsc and vim, and record the conclusions (read-only evidence gathering).

3. Fix the confirmed defects + add regression tests.

**Non-Goals**

- **Do not modify any vim keymap related modules** (`keymaps/vim.py`, `window_flows.py`, etc. are all off-limits;
  regression tests also target only VscKeymap and introduce no assertions about VimKeymap) — a hard user constraint;

- Do not modify parse_key/the driver layer (no distinguishing encoding introduced for ctrl+shift+letter);

- Do not touch the bilingual manual (no user-visible behavior change).

## II. Investigation Facts (file:line)

### Dispatch Chain

```
Textual Key

  → App.on_event: priority bindings checked first (ctrl+q → App.action_quit → registry, app.py:321)

  → Editor.handle_key (editor.py:521) intercepts by name:

      ctrl+space/ctrl+@ completion (556) → TOGGLE_KEYS terminal (560) → ctrl+w vim pane chord

      (vim NORMAL only, window_flows.py:172) → alt+shift+p (591) → alt+shift+s (602)

      → ctrl+shift+e (607) → ctrl+1 (610) → ctrl+p (613)

  → event_to_raw (keyproto/legacy.py:52) → handle_raw_key → keymaps.active.handle_key (editor.py:630)

```

- Textual's built-in ctrl+p command palette is already disabled by `ENABLE_COMMAND_PALETTE = False` (app.py:82-83), so there is no preemption.

- A single active keymap (`KeymapSet.active`); vim/vsc are never dispatched simultaneously.

### ① Conclusions of the Full vsc Table Review

- The 62 bound action names were each checked against the `actions.py::populate` registry: **all are registered, 0 unknown actions**.

- Raw key reachability: all except `<ctrl-1>` (`\x1b[49;5u`, which legacy terminals cannot produce; intercepted by name at editor.py:610, with the keymap row serving only for help display) can be produced by `event_to_raw`.

- **Defect D1 (the only substantive defect)**: vsc.py:104-105 `<ctrl-e>` and `<ctrl-shift-e>` both parse to
  `\x05` via `parse_key` (ctrl+shift+letter is the same byte on legacy terminals, parse_key does not distinguish). The
  `_index` in `Keymap.__init__` (base.py:224, dict comprehension where the later entry wins) **silently overrides** the former; the help overlay iterates the `bindings` list
  (overlays.py:85 `HelpScreen`) showing two rows with the same label `<ctrl-e>` but different descriptions — exactly the
  "same key overriding each other" pattern the issue asks to eliminate. No functional loss (both rows are focus_explorer), but the help is misleading.

- Harmless aliases (kept): `\x1b[H`/`\x1b[1~` are both <home>, `\x1b[F`/`\x1b[4~` are both <end>; these are genuine terminal encoding differences, each occupying its own help row.

### ② Conclusions of the vim/vsc Conflict Investigation (no conflicts at all)

| Area | Conclusion | Evidence |
|---|---|---|
| ctrl+w | The pane chord is armed only in vim NORMAL; vsc ctrl+w → close_tab; vim INSERT → delete_word_back | window_flows.py:172-174 |
| ctrl+/ (\x1f) | Both keymaps can toggle: vsc goes through `_index`; vim handles it at the top of handle_key (all modes) | vsc.py:103; vim.py:172-175 |
| 5 chords intercepted by name in the shell | ctrl+p/ctrl+1/ctrl+shift+e/alt+shift+p/alt+shift+s have no bindings in vim, no override | editor.py:591-614 |
| Extension bind_key | Targets an explicit keymap (vsc/vim/both), warns on unknown names, never implicitly overrides the other one | services/extensions.py:294-311 |
| vim pseudo-action rows ("move left" etc.) | Help labels only, never dispatched; dispatchable rows (F keys, \x1f) all have registered action names | vim.py:176-185 |

The vim-side `<alt-shift-s>` row (vim.py:158-161) is a help-only row; actual dispatch is intercepted by name at editor.py:602 and takes effect under both keymaps — not a defect, kept.

## III. Alternatives and Reasons for Rejection

- **A. Keep both rows, dedupe in the help overlay** — rejected: treats the symptom; the `_index` silent-override semantics remain, and `add_binding`
  (base.py:231) relies on the "same key replaces" semantics, so touching the presentation layer introduces a special case.

- **B. Distinguish ctrl+shift+letter in parse_key/the driver layer (kitty CSI-u)** — rejected: a major protocol-layer change; legacy terminals are physically
  the same byte, beyond the scope of this issue.

- **C. Delete vim's alt-shift-s row** — rejected: this row is the only place that shortcut is displayed in vim's F1 help; shell interception still works.

## IV. Implementation Steps

### Step 1: vsc deduplication (fix D1)

- File to change: `yate/keymaps/vsc.py`

- Delete the duplicate `<ctrl-shift-e>` row (105), and merge the `<ctrl-e>` description into the vscode alias:
  `"Focus file explorer (ctrl+e / vscode ctrl+shift+e)"`.
  Both chords behave unchanged: the legacy driver uses the same byte via the raw path; the chord driver is intercepted by name in the shell (editor.py:607).

- Output: vsc bindings 62 → 61 rows, no duplicate raw keys.

- Acceptance: the new tests in Step 2 + `python -m pytest tests/test_vsc_keymap.py -q` all green.

### Step 2: Regression tests (new `tests/test_vsc_keymap.py`)

Cases (purely vsc-side, no import / no assertions on VimKeymap, honoring the user's hard constraint):

1. `test_vsc_has_no_duplicate_raw_keys`: VscKeymap's `bindings` keys have no duplicates
   (guards against regressions of the `_index` silent-override class of defect).

2. `test_vsc_bindings_use_registered_actions`: after `populate(ActionRegistry(), cast("Editor", None))`
   (populate does not touch editor attributes during registration, lambdas reference lazily), every str action in vsc ∈ `registry.names()`.

3. `test_ctrl_w_in_vsc_closes_tab`: `vsc.lookup("\x17").action == "close_tab"` —
   pins down the vsc-side ctrl+w semantics (a keymap-layer contract; the vim-side chord condition lives in window_flows, outside this task's change surface).

- File to change: `tests/test_vsc_keymap.py` (new, this test file only)

- Acceptance: `python -m pytest tests/test_vsc_keymap.py tests/test_keymap_set.py -q`

### Step 3: Full gate + wrap-up

- `python -m pytest tests/ -q` all green; `python -m pyright yate/ tests/ tools/` zero diagnostics
  (environment note: the main repo's `.venv` is broken — missing pyvenv.cfg and Lib; when running, first probe the availability of pytest/pyright on system python 3.13, and if necessary record the environment deviation honestly; fixing the venv is out of scope for this task).

- The architecture test `tests/test_architecture.py` runs with the full suite.

- Backfill this document with the real results; commit per `git-commit-message.md` (`fix(keymaps): ...`, commit only, no push).

## V. Risks and Rollback

- Risk is very low: the only product change is deleting one redundant binding row plus description text, with no behavior change.

- Rollback: a single commit revert suffices.

## VI. Execution Log (backfilled 2026-09-29)

- [x] Step 1: `yate/keymaps/vsc.py` deleted the redundant `<ctrl-shift-e>` row (62 → 61 bindings),
  merged the `<ctrl-e>` description into the vscode alias and added an explanatory comment; behavior unchanged (legacy driver uses the same byte, chord driver is intercepted by name in the shell).

- [x] Step 2: added `tests/test_vsc_keymap.py` (3 cases: no duplicate raw keys / all actions registered /
  ctrl+w=close_tab). Targeted keymap tests all green: `pytest tests/test_vsc_keymap.py tests/test_keymap_set.py
  tests/test_vim_keymap.py -q` → 127 passed.

- [x] Step 3 full gate (finally re-run with the project venv interpreter, measured via junitxml):

  - `pytest tests/` (`D:\Programming\yate\.venv`, Python 3.13.2 + textual 8.2.8):
    **1458 items = 1451 passed + 7 skipped + 0 failed + 0 errors**, exit code 0, no deselect needed.

  - `pyright yate/ tests/ tools/` (strict): **0 errors / 0 warnings / 0 informations**.

  - The architecture test `tests/test_architecture.py` passed with the full run.

- Deviation log:

  - **Correction (evening of 2026-09-29)**: the earlier diagnosis in this session that the project `.venv` was broken (missing pyvenv.cfg / Lib) was wrong
    (caused by distorted tool output in that round); the venv is in fact healthy (Python 3.13.2, textual 8.2.8, pytest 9.1.1,
    yate editable install all present). In between, the gate was run with system Python 3.13 (numbers: after deselecting 1 case,
    1457 items, 0 failures); the venv re-run numbers above are authoritative.

  - `tests/test_app_textual.py::test_syntax_highlight_and_theme_switch` is a **load-sensitive flaky case**
    (Textual pilot timing: under high load the highlight segment is not ready after `pilot.pause()`): it fails occasionally in full/mixed runs but
    passes reliably when re-run standalone (multiple measurements across master and this branch, venv and system interpreter combinations), unrelated to this change;
    fixing that flake is a separate task and was not included in this plan.

  - The worktree does not share untracked directories (no `.venv`, pyright reports "venv .venv subdirectory not found"):
    fixed by adding a **directory junction** `.venv → D:\Programming\yate\.venv` (already covered by `.gitignore:101`, no git pollution;
    verified that `import yate` still resolves to the worktree source), so pyright's `venvPath/venv` config takes effect directly.
