# review-vscode-keymap-plan



> **Implementation Status**: ✅ Implemented — 2026-10-05 full audit: the document's self-description matches the code artifacts.

① Review whether the vscode keymap works fully as expected; ② Detect conflicts with / silent overwrites by the vim keymap; fix any issues found.



Branch/worktree: `enh/review-vscode-keymap` @ `../../yate-review-vscode-keymap` (based on master 24fed04).



## I. Goals and Non-Goals



**Goals**



1. Forensically verify the entire table in `yate/keymaps/vsc.py`: whether each binding's action is registered, and whether its raw key is reachable.

2. Investigate conflicts / coverage between vsc and vim, and record conclusions on disk (read-only forensics).

3. Fix any confirmed defects + add regression-prevention tests.



**Non-Goals**



- **Do not modify any vim keymap related modules** (`keymaps/vim.py`, `window_flows.py`, etc. are all off-limits;

  regression tests also target only VscKeymap, and introduce no assertions against VimKeymap) — a hard user constraint;

- Do not modify parse_key / the driver layer (do not introduce distinguishing encodings for ctrl+shift+letter);

- Do not touch the bilingual manual (no user-visible behavioral changes).



## II. Investigation Findings (file:line)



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



- The Textual built-in ctrl+p command palette has been disabled by `ENABLE_COMMAND_PALETTE = False` (app.py:82-83), so no preemption.

- A single active keymap (`KeymapSet.active`), vim/vsc are not dispatched simultaneously.



### ① vsc Full-Table Verification Conclusion



- All 62 bindings' action names cross-checked against the `actions.py::populate` registry: **all registered, 0 unknown actions**.

- Raw key reachability: except `<ctrl-1>` (\x1b[49;5u, not producible by legacy terminals, intercepted by name at editor.py:610; the keymap line serves only as help display), all can be produced by `event_to_raw`.

- **Defect D1 (the only substantive defect)**: vsc.py:104-105 `<ctrl-e>` and `<ctrl-shift-e>` both resolve via `parse_key` to the same

  `\x05` (ctrl+shift+letter is the same byte on legacy terminals, parse_key makes no distinction). The

  `_index` in `Keymap.__init__` (base.py:224, the latter wins in the dict comprehension) **silently overwrites** the former; the help overlay iterates the `bindings` list

  (overlays.py:85 `HelpScreen`) showing two rows with the same label `<ctrl-e>` but different descriptions — exactly the

  "same-key mutual overwrite" shape this issue requires eliminating.

  Functionality is unaffected (both rows are focus_explorer), but the help is misleading.

- Harmless aliases (retained): `\x1b[H`/`\x1b[1~` both <home>, `\x1b[F`/`\x1b[4~` both <end> — real terminal encoding differences, each occupies a help row.



### ② vim/vsc Conflict Investigation Conclusion (no conflicts at all)



| Surface | Conclusion | Evidence |

|---|---|---|

| ctrl+w | vim NORMAL only arms the pane chord; vsc ctrl+w → close_tab; vim INSERT → delete_word_back | window_flows.py:172-174 |

| ctrl+/ (\x1f) | both keymaps can toggle: vsc via `_index`; vim handles at top of handle_key (all modes) | vsc.py:103; vim.py:172-175 |

| 5 shell name-intercepted chords | ctrl+p/ctrl+1/ctrl+shift+e/alt+shift+p/alt+shift+s have no binding in vim, no overwrite | editor.py:591-614 |

| extended bind_key | target keymap is explicit (vsc/vim/both), unnamed warns, no implicit overwrite of the other | services/extensions.py:294-311 |

| vim pseudo-action rows ("move left" etc.) | help-only labels, never dispatched; dispatchable rows (F keys, \x1f) all have registered action names | vim.py:176-185 |



The vim-side `<alt-shift-s>` row (vim.py:158-161) is a help-only row; actual dispatch is intercepted by name at editor.py:602 and takes effect under both keymaps — not a defect, retained.



## III. Alternative Approaches and Rejection Rationale



- **A. Keep both rows, deduplicate in the help overlay** — rejected: treats the symptom only; the `_index` silent-overwrite semantics remain, and `add_binding`

  (base.py:231) relies on the "same key replaces" semantics, so touching the presentation layer introduces a special case.

- **B. parse_key/driver layer distinguishes ctrl+shift+letter (kitty CSI-u)** — rejected: a major protocol-layer change; legacy terminals physically produce the same byte, beyond this issue's scope.

- **C. Delete vim's alt-shift-s row** — rejected: this row is the only display source for that shortcut in vim's F1 help; the shell interception continues to work regardless.



## IV. Implementation Steps



### Step 1: vsc Deduplication (Fix D1)



- File changed: `yate/keymaps/vsc.py`

- Delete the duplicate `<ctrl-shift-e>` row (105); merge the `<ctrl-e>` description into the vscode alias:

  `"Focus file explorer (ctrl+e / vscode ctrl+shift+e)"`.

  Both chords' behavior is unchanged: the legacy driver uses the same byte on the raw path; chord driver is intercepted by name by the shell (editor.py:607).

- Output: vsc bindings 62 → 61 rows, no duplicate raw keys.

- Acceptance: the new test in Step 2 + `python -m pytest tests/test_vsc_keymap.py -q` all green.



### Step 2: Regression-Prevention Tests (new `tests/test_vsc_keymap.py`)



Test cases (purely vsc-side, do not import / do not assert VimKeymap, respecting the hard user constraint):



1. `test_vsc_has_no_duplicate_raw_keys`: VscKeymap's `bindings` keys have no duplicates

   (regression guard against the `_index` silent-overwrite class of defects).

2. `test_vsc_bindings_use_registered_actions`: after `populate(ActionRegistry(), cast("Editor", None))`

   (populate does not touch editor attributes during registration, lambda lazy reference), every vsc str action ∈ `registry.names()`.

3. `test_ctrl_w_in_vsc_closes_tab`: `vsc.lookup("\x17").action == "close_tab"` —

   pins down the vsc-side ctrl+w semantics (keymap-layer contract; the vim-side chord condition lives in window_flows, outside this task's change surface).



- File changed: `tests/test_vsc_keymap.py` (new, this single test file only)

- Acceptance: `python -m pytest tests/test_vsc_keymap.py tests/test_keymap_set.py -q`



### Step 3: Full Gate + Wrap-up



- `python -m pytest tests/ -q` all green; `python -m pyright yate/ tests/ tools/` zero diagnostics

  (environment note: the main repo's `.venv` is broken — missing pyvenv.cfg and Lib; when running, first probe the system python 3.13's

  pytest/pyright availability, record any environment deviation truthfully if necessary, do not fix the venv within this task).

- Architecture test `tests/test_architecture.py` runs with the full suite.

- Backfill this document with real results; commit per `git-commit-message.md` (`fix(keymaps): ...`, commit only, do not push).



## V. Risks and Rollback



- Very low risk: the only product change is deleting one redundant binding row + description text, no behavioral change.

- Rollback: a single commit revert suffices.



## VI. Execution Log (backfilled 2026-09-29)



- [x] Step 1: `yate/keymaps/vsc.py` removed the redundant `<ctrl-shift-e>` row (62 → 61 bindings),

  `<ctrl-e>` description merged into the vscode alias with a reason comment; behavior unchanged (legacy driver same byte, chord driver intercepted by shell by name).

- [x] Step 2: added `tests/test_vsc_keymap.py` (3 cases: no duplicate raw key / all actions registered /

  ctrl+w=close_tab). Targeted keymap tests all green: `pytest tests/test_vsc_keymap.py tests/test_keymap_set.py

  tests/test_vim_keymap.py -q` → 127 passed.

- [x] Step 3 full gate (final re-run with the project venv interpreter, junitxml measured):

  - `pytest tests/` (`.venv`, Python 3.13.2 + textual 8.2.8):

    **1458 items = 1451 passed + 7 skipped + 0 failed + 0 errors**, exit code 0, no deselect needed.

  - `pyright yate/ tests/ tools/` (strict): **0 errors / 0 warnings / 0 informations**.

  - Architecture test `tests/test_architecture.py` passed with the full suite.

- Deviation records:

  - **Correction (2026-09-29 evening)**: the earlier "project `.venv` broken (missing pyvenv.cfg / Lib)" diagnosis in this session was erroneous

    (caused by distorted tool output that round); measured venv is healthy (Python 3.13.2, textual 8.2.8, pytest 9.1.1,

    yate editable install complete). An intermediate run used system Python 3.13 for the gate (figure: 1457 items 0 failures after 1 deselect); the venv re-run figure above is authoritative.

  - `tests/test_app_textual.py::test_syntax_highlight_and_theme_switch` is a **load-sensitive flaky test**

    (Textual pilot timing: under high load, after `pilot.pause()` the highlight segment is not yet ready): intermittently fails in full/mixed runs,

    stable when run in isolation (multiple measured rounds across master and this branch, venv and system interpreter combinations), unrelated to this change;

    fixing that flake is a separate task, not included in this plan.

  - The worktree does not share untracked directories (no `.venv`, pyright reports "venv .venv subdirectory not found"):

    patched with a **directory junction** `.venv → .venv` (`.gitignore:101` already covers it, no git pollution;

    measured `import yate` still resolves to the worktree source), so pyright's `venvPath/venv` config takes effect directly.
