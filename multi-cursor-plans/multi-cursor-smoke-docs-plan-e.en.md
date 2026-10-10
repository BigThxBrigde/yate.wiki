# multi-cursor plan-e: smoke scenarios, bilingual manual, and size-line backfill (wrap-up)


> wave-3. Depends on: plan-a, plan-b, plan-c, plan-d all accepted.

> Input: Master §Nine (master gate and manual verification checklist), §Six (deprecation list).


## I. Input


- Smoke infrastructure: `tools/smoke_test/scenarios/_base.py` (ScenarioResult/Check),
  `vim_advanced.py` (`_vim_state`/`mode_label` assertion pattern :32-139),
  `__init__.py` (scenario registry).

- Manual: `yate/docs/manual.en.md` / `manual.zh.md` (keymap documentation sections).

- Size-exemption list (rule `architecture-boundaries.md` §Three.7 and
  `tests/test_architecture.py` `SIZE_EXEMPT_FILES`, maintained in sync in both places).


## II. Exclusive file list


Only modify the following files; do not touch any other files:


| File | Change |
|---|---|
| `tools/smoke_test/scenarios/multi_cursor.py` (new) | vim/vsc multi-cursor smoke scenarios |
| `tools/smoke_test/scenarios/__init__.py` | register new scenarios |
| `yate/docs/manual.en.md` | multi-cursor keymap section |
| `yate/docs/manual.zh.md` | sync Chinese (bilingual sync hard constraint) |
| `.trae/rules/architecture-boundaries.md` | §Three.7 exemption list line-count backfill (numbers only) |


## III. Specific changes


### 3.1 Smoke scenarios (tools/smoke_test/scenarios/multi_cursor.py)


Two scenario functions, following the same pattern as `_vim_visual_mode_ops` (pilot.press +
`app.editor.mode_label()` + direct buffer read assertion + `snapshot_svg`):


1. `_vim_multi_cursor_ops(tmp)`:

   - Opening buffer `"alpha beta\ngamma delta\nepsilon zeta"`;

   - `pilot.press("alt+c")` ×2 → Check: `extra_cursors == [(1,2),(2,2)]`,
     `mode_label()[0] == "V-COLUMN"`;

   - `pilot.press("i")` + `type_text(pilot, "X")` → Check: X inserted on all three lines,
     chip still `V-COLUMN`;

   - `pilot.press("escape")` → Check: `extra_cursors == []`, label back to
     `"NORMAL"`, one `buffer.undo()` restores all X;

   - motion persistence: after rebuild point, `pilot.press("j")` → Check: `cursor` moves down,
     point set unchanged.

2. `_vsc_multi_cursor_mouse(tmp)`:

   - `MouseDown(meta=True, button=1)` synthesized twice (different rows) → Check: 2 points,
     chip `V-COLUMN`;

   - `pilot.press("x")` → Check: both points insert synchronously; `pilot.press("escape")`
     → settle count;

   - normal click → Check: points cleared + cursor moved;

   - undo one step to restore.


Register: append two entries to the scenario table in `scenarios/__init__.py` (named
`vim_multi_cursor_ops` / `vsc_multi_cursor_mouse`).


### 3.2 Bilingual manual


`manual.en.md` / `manual.zh.md` keymap sections (one subsection each for vim and vsc):


- **Multi-cursor (issue IKKJHH)**: `ALT+C` (vim NORMAL / vsc) adds a cursor on the next line;
  vim `i/a/I/A` for multi-point input; vsc `ALT+click` to add points; printable chars,
  Backspace, Enter coordinated across multiple points (Enter has no auto-indent); arrow keys
  move only the primary cursor; `ESC` to exit; normal click to collapse; entire multi-point
  edit undone with one `Ctrl+Z`/`u`.

- Known limitations (consistent with Master §Two): multi-point Enter no auto-indent, no
  multi-point selection, no bracket completion.

- Bilingual additions **simultaneous**, structurally aligned (doc-conventions §Three).


### 3.3 Size line-count backfill (numbers only, list unchanged)


Per `architecture-boundaries.md` §Three.7 convention (`splitlines()`, including blank lines):


```powershell

.venv\Scripts\python.exe -c "print(len(open('yate/editor_core/buffer.py', encoding='utf-8').read().splitlines()))"

.venv\Scripts\python.exe -c "print(len(open('yate/keymaps/vim.py', encoding='utf-8').read().splitlines()))"

```


Backfill the measured numbers into the two §Three.7 exemption-list texts (`buffer.py` (originally 820 lines) and
`keymaps/vim.py` (originally 1117 lines)); `SIZE_EXEMPT_FILES` set unchanged;
`test_source_files_within_size_threshold` passes naturally.


## IV. Testing and verification


### Verification of new scenarios


```powershell

.venv\Scripts\python.exe -m tools.smoke_test run --no-color

.venv\Scripts\python.exe -m pytest tests/test_smoke_baselines.py -q

```


- Judgment: smoke scenario count (master measured `python -c "from tools.smoke_test.scenarios import SCENARIOS; print(len(SCENARIOS))"` = **107**) increases to 109, all `checks` pass, exit code 0;
  if the snapshot-count assertion in `test_smoke_baselines.py` needs a sync update (scenario registration count),
  change it within this sub-plan (it belongs to the smoke-infra linkage in the spirit of §II's list — if this test
  hard-codes the scenario count, update it; if not in the listed files, report to the main agent first before changing).


### Manual verification


- Pure documentation: no tests; review bilingual structural alignment (paired sections, consistent terminology).


### Wrap-up master gate (executed by main agent after plan-e acceptance, Master §Nine)


```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m tools.smoke_test run --no-color

```


Plus manual verification (Master §Nine checklist: five steps each for vim/vsc), perform and record each item
in Windows Terminal for parts that cannot be automated.


## V. Risks and rollback


| Risk | Mitigation |
|---|---|
| Smoke scenario-count snapshot assertion (test_smoke_baselines) mismatch | Run once to confirm assertion shape before registering; stop and report if a file outside the list needs changing |
| pilot's synthesized key name for `alt+c` differs from real hardware | pilot synthesizes a `Key("alt+c")` event (same name as driver output); hardware differences go to the manual verification checklist |
| Bilingual manual drift | Modify in pairs within the same commit; reference the master glossary |
| Wrong line-count backfill convention | Measure and backfill with `splitlines()` (guard convention); do not estimate |
| Rollback | Separate commits `test(smoke): multi-cursor scenarios` + `docs(manual): multi-cursor keys` (two entries, per `git-commit-message.md`); clean `git revert` |


## VI. Acceptance criteria


1. All 109 smoke scenarios pass, exit code 0;

2. All four master-gate commands exit code 0 (pyright zero diagnostics / pytest all green / architecture 28 cases
   / smoke baseline);

3. Manual bilingual pairs present, no standalone sections;

4. Rule-text line count matches `splitlines()` measurement;

5. Master §Nine manual verification checklist executed and recorded item by item (vim/vsc each step, one-step Ctrl+Z undo,
   single-cursor regression).
