# Smoke Test Expansion Plan (smoke-test-expansion)


> **Implementation status**: ✅ Implemented —— 2026-10-05, 14 new scenarios + 65 new unit tests landed,

> command/action coverage brought up to 45/45 and 66/66. Real numbers see "Execution Record" at end.

>

> **Follow-up**: The AI teammate review of PR !57 (1 blocker + 2 improvements) has been fully resolved, where the blocker

> raised the scenario count from 103 to **104** (the screensaver rejection path split into two single-app scenarios). See

> [2026-10-05-pr57-smoke-expansion-ai-review.md](../reviews/2026-10-05-pr57-smoke-expansion-ai-review.md)

> and [smoke-review-fixes-plan.md](smoke-review-fixes-plan.md).



## I. Goals and Non-Goals



### 1.1 Goals



1. **Close the last two gaps in smoke coverage**: command coverage `44/45` (missing `diff`), action coverage

   `65/66` (missing `toggle_screensaver`), pushing `--coverage` to `45/45` +

   `66/66` (100% / 100%).

2. **Close the high-value user paths not covered by the 89 scenarios** (`:diff` view, screensaver, readonly guard,

   unknown command / action, prompt tab completion, explorer navigation, opening a directory to switch workspace, pane

   resize chord, vim visual / registers), each scenario asserting the concrete state of `app.editor.*` with a style

   consistent with existing scenarios.

3. **Add pure-function unit tests for the smoke tool itself**: `baselines.py` (`jsonable` / `serialize` /

   `write_baselines` / `load_baseline` / `diff_baseline`), `cli.py` (`_worse` /

   `build_parser` / `_write_json` / `main` three exit-code paths), `harness.py`

   (`Coverage` counting rules / `rng_for` determinism / **positive proof that the invariant hook is not a no-op**)

   —— these three areas are currently blank in `tests/test_smoke_tool.py`.

4. **Add structural guards to the scenario registry**: scenario names unique, tags ⊆ `harness.TAGS`, to prevent

   silent mismatches from duplicate names or illegal tags when appending scenarios later.



### 1.2 Non-Goals



- Do not modify `yate/` product source (all changes this round are test / tool / doc changes).

- Do not refactor the existing `tools/smoke_test/` modules (`harness.py` / `report.py` /

  `baselines.py` / `cli.py` keep their structure and behavior unchanged, only covered by tests).

- Do not touch the existing 63 baseline JSONs (only write new baselines for the newly added scenarios this round).

- Do not chase 100% pytest line coverage (the gate stays `--cov-fail-under=75`).



## II. Current State Inventory (measured, 2026-10-05)



| Fact | Measured value / basis |
|---|---|
| Total scenarios | 89 (`tools/smoke_test/scenarios/__init__.py` aggregates 11 feature modules + `_base`) |
| Full run | `89/89 scenarios passed`, `932/932 checks`, 82–89s, exit 0 |
| Command coverage | `44/45`, missing: `diff` |
| Action coverage | `65/66`, missing: `toggle_screensaver` |
| Baselines | `tools/smoke_test/smoke_baselines/` has 63 `*.json` total (excluding SVG lines) |
| Tool's own unit tests | `tests/test_smoke_tool.py` 14 cases, only covering `select_scenarios` / timeout / `extract_svg_rows` / 4 methods of `Reporter` |
| Isolation technique | `harness.py:32` global `YATE_PYTHON_LSP=off`; `harness._speed_up_pilot()` lowers `SLEEP_GRANULARITY` to 0.001; real shell / real PTY scenarios flagged `slow=True` and handed to `--skip-slow`; `integration.py:19` `_FakePty` + `TerminalPanel.view_factory` hook for process-free terminal |
| worktree | `../yate-smoke-scenarios`, branch `enh/smoke-test-scenarios`, sandbox self-proved to point at worktree |



The gap list (`code-explorer` read-only investigation, 69 tool calls) is graded A/B/C, with grade C

(already covered) explicitly excluded to avoid adding duplicate scenarios.



## III. Alternative Approaches and Rejection Rationale



| Approach | Content | Ruling |
|---|---|---|
| **A (adopted) Create new scenario modules by feature surface + parallel subagents** | One **new file** per new scenario module (`diffview.py` / `guards.py` / `screensaver.py` / `workspace_nav.py` / `vim_advanced.py`), files non-overlapping, can be dispatched in parallel per `subagent-workflow.md`; the aggregation entry `scenarios/__init__.py` is changed by the main agent in the integration wave | ✅ Adopted. File exclusivity is naturally satisfied, and the existing 13 scenario modules are untouched, minimizing regression surface |
| B Append to existing modules (`files.py` / `view.py` / `panes.py`) | No new files | ❌ Rejected: `files.py` is already 445 lines, `view.py` 350 lines; multiple members working in parallel would contend for the same file, violating file exclusivity; and diff / screensaver / pane chord are each independent feature surfaces, mixing them into existing modules hurts readability further |
| C Fill all A/B/C grade gaps at once | ~30 new scenarios | ❌ Rejected: this round only does grade A (12 scenarios) + tool unit tests. Grade B gaps (vim register细分, terminal revival, in-manual search, etc.) are left for later on-demand, to avoid an oversized single commit and difficult flake localization |
| D Only fill the two coverage gaps (`:diff` + screensaver), no other paths | 2 scenarios | ❌ Rejected: coverage metric already at 98%, further brushing coverage has low marginal return; the real value is in grade A gaps (readonly guard, unknown action, prompt completion — paths that **have errored before**) |
| E Use pytest instead of smoke scenarios to cover grade A gaps | Write `tests/test_app_textual.py` cases | ❌ Rejected: the acceptance surface of these paths is "key sequence + end-to-end state", and similar cases in `tests/` already overlap with smoke (SKILL.md "follow-up suggestion 2"); going through smoke also gains SVG baselines and `--coverage` accounting |
| F New scenarios directly modify `harness.new_app` to add a `readonly=` parameter to cover the `--readonly` launch path | Extend factory signature | ❌ Rejected: this round grade A can cover readonly semantics with `:set readonly=true`; changing the `new_app` signature would affect the common entry of all 89 scenarios, with insufficient benefit. Can be listed as a grade B todo |



## IV. Module Interaction



```mermaid

flowchart LR

    subgraph tools["tools/smoke_test（test infrastructure）"]

        H["harness.py<br/>Scenario/Check/Coverage<br/>invariant_checks"]

        S["scenarios/*.py<br/>5 new modules this round"]

        I["scenarios/__init__.py<br/>SCENARIOS aggregation (main agent changes)"]

        B["baselines.py<br/>serialize/write/diff"]

        C["cli.py<br/>run/snapshot/compare"]

    end

    subgraph product["yate (read-only, unchanged)"]

        E["editor.py handle_key"]

        OV["overlays.py<br/>open_diff / toggle_screensaver"]

        DV["editor_view/diffview.py<br/>DiffScreen"]

        SS["editor_view/screensaver.py<br/>ScreensaverScreen"]

        PC["prompt_completion.py<br/>prompt_completions"]

        EX["editor_view/explorer.py"]

        WF["window_flows.py<br/>resize / chords"]

        VK["keymaps/vim.py<br/>visual / registers"]

    end

    S -->|by real key| E

    E --> OV

    OV --> DV

    OV --> SS

    E --> PC

    E --> EX

    E --> WF

    E --> VK

    I --> S

    C --> I

    C --> B

    B -->|baseline JSON| smoke_baselines["smoke_baselines/*.json"]

    H -->|append invariant after each scenario| S

    style tools fill:#bbdefb,color:#0d47a1

    style product fill:#c8e6c9,color:#1a5e20

```



## V. Step-by-Step Implementation Plan



Rule: `subagent-workflow.md` batch size 2~3 (hard cap 6), disk-writing members with explicit

`bypassPermissions`; each subagent only modifies its own files, **must not modify `yate/`**; liveness probe and spawn

close in the same round; only trust disk-written results, main agent re-runs the gate.



### Wave 0 (main agent) —— Plan on disk



- Input: this document.

- Changed file: `.trae/documents/smoke-test-expansion-plan.md` (new).

- Output: plan document.

- Acceptance: `git status` shows only this document as the one new file.



### Wave 1 (3 parallel subagents, all **new** scenario files)



| Member | Exclusive file | Scenarios | Key assertions (basis) |
|---|---|---|---|
| A | `tools/smoke_test/scenarios/diffview.py` | `diff_two_way_navigate`, `diff_three_way_merge`, `diff_failure_paths` | `:diff a b` opens screen successfully (`overlays.py:118-168`, `diffview.py:520-586`); `alt+down` select hunk, `alt+right` copy (`diffview.py:842-944`); `esc` second-confirm close (`diffview.py:1021-1035`); four failure branches leave only message: `usage: :diff` / `no such file` / `not a text file` / `--3way needs three files` (`commands.py:342-363`). **Read `diffview.py` first to verify the real private field names before asserting** |
| B | `tools/smoke_test/scenarios/guards.py` | `readonly_refuses_edits`, `unknown_command_and_action`, `prompt_tab_completion`, `search_and_goto_messages` | readonly refuses typing / `:w` (`document_flows.py:303-311`, `editor.py:653-657`); `not an editor command:` (`editor.py:859-863`), `unknown action:` (`keymaps/base.py:281-298`); F5 + `set re` + tab command completion, `set theme=` value enumeration (`prompt_completion.py:30-146`); `no active search` / `no matches for` / `not a line number` (`prompt_flows.py:59-144`) |
| C | `tools/smoke_test/scenarios/screensaver.py` | `screensaver_toggle_key`, `screensaver_idle_message` | `alt+shift+s` opens screen (`editor.py:618-624`), screen_stack 2→1, any key dismisses (`screensaver.py:323-329`), `config.screen_saver.enable=False` writes only message without opening screen (`overlays.py:201-204`). **Scenario must end cleanly** (`invariant:no_leftover_modal` requires stack ≤ 1) |



- Acceptance command for each member (run at worktree root):

  ```powershell

  .venv\Scripts\python.exe -m tools.smoke_test run --scenario <NAME> --no-color

  ```

  Before being wired into `scenarios/__init__.py`, `--scenario` cannot run it, **so members uniformly verify with a temporary

  direct-run script** (`_probe_<name>.py` at repo root, `from scenarios module import SCENARIOS`

  then `run_scenarios`, delete after verification), and paste the measured output in the report.



### Wave 2 (3 parallel subagents)



| Member | Exclusive file | Content |
|---|---|---|
| D | `tools/smoke_test/scenarios/workspace_nav.py` | `explorer_navigate_and_esc` (`j/k/l/h` navigation + `esc` back to editor + typing does not pollute buffer, `editor_view/explorer.py:317-376`), `open_directory_switches_workspace` (`:e <subdir>` switches workspace root + shows sidebar + focuses tree, `document_flows.py:192-209`), `pane_resize_chords` (`ctrl+w` + `=` / `+` / `q` / `ctrl+w`, minimum-size warning, `window_flows.py:139-215`) |
| E | `tools/smoke_test/scenarios/vim_advanced.py` | `vim_visual_mode_ops` (`v` / `V` / `>` / `<`, `mode_label()`, `keymaps.get("vim").mode`, `keymaps/vim.py:291-405`), `vim_registers_text_objects` (`"ayy` → `"ap`, `daw`, `3dd`, `ciw`, register and line-count changes, `vim.py:422-484`) |
| F | `tests/test_smoke_baselines.py` (new), `tests/test_smoke_cli.py` (new), `tests/test_smoke_harness.py` (new) | baselines pure functions (`jsonable`'s Path / container / fallback `repr`; `serialize`; `write_baselines` disk write and return count; `load_baseline`; `diff_baseline`'s `-` / `~` / `+` / svg drift four output kinds); cli (`build_parser` three subcommands and default; `_worse`'s error-priority and failure-count comparison; `_write_json`'s totals / coverage section; `main`'s "filter no match → 2" / "compare no baseline → 2"); harness (`Coverage.note_command` ignores empty string / `!shell` / bare-number line skip; `Coverage.report` intersection and missing; `set_seed` / `rng_for` determinism; **positive proof of invariant hook**: after running a real scenario assert `invariant:*` checks were appended and all green; **registry guards**: scenario name unique + tags ⊆ `TAGS`) |



### Wave 3 (main agent) —— Integration and wrap-up



1. `tools/smoke_test/scenarios/__init__.py`: import and concatenate the 5 new modules (appended after

   `_*_STRESS`, before `_*_ALIASES`).

2. Full smoke + coverage: `python -m tools.smoke_test run --coverage`, require

   `89 + 12 = 101` scenarios all green, `commands 45/45`, `actions 66/66`.

3. Write baselines for **new scenarios only** (do not overwrite the existing 63):

   `python -m tools.smoke_test snapshot --scenario <new scenario name> ...`.

4. `python -m tools.smoke_test compare` (full) → all MATCH, exit 0.

5. Gate (main agent runs personally, exit code 0 is the criterion):

   ```powershell

   $env:PATH = "$env:LOCALAPPDATA\pyright-python\nodeenv\Scripts;$env:PATH"

   .venv\Scripts\python.exe -m pyright yate/ tests/ tools/

   .venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75

   .venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

   ```

6. Doc backfill: this document's "Execution Record" + numbers; `smoke-test-improvement-plan.md`'s

   status line and scenario count (59 → 101); `.trae/skills/textual-pilot-smoke/SKILL.md`'s

   scenario grouping list add the 5 new modules.

7. Commit (one step per commit, commit only, no push):

   `docs(plans)` → per-wave scenario `test(smoke)` (split by file) → tool unit tests `test(smoke)` →

   doc backfill `docs(smoke)`.



## VI. Risks and Rollback



| Risk | Probability | Impact | Mitigation | Rollback |
|---|---|---|---|---|
| New scenario flake (pilot timing, worker not landed) | Medium | Medium | Only advance via `pilot.pause()`, poll asynchronously with `wait_until`; full `--repeat 2` recheck; get single scenario passing before handing in | Delete that scenario file and revert the corresponding `__init__.py` line |
| `:diff` / screensaver private field names inconsistent with investigation → scenario always fails | Medium | Low | Member must first read `diffview.py` / `screensaver.py` source to verify field names; copying investigation conclusions verbatim is forbidden | Fix assertion field name |
| Scenario does not end cleanly (screensaver / diff screen not closed) → invariant FAIL | Medium | Medium | Explicitly `execute_action` or key-close before ending; Wave 3 step 2 full run will immediately expose it | Same as above |
| New scenarios lengthen total time (currently 89s) | Medium | Medium | Single scenario < 3s; 12 new scenarios estimated ~+18s at 1.5s each; flag heavy scenarios `slow` if necessary | Flag `slow` and hand to `--skip-slow` |
| Subagent zero output (no liveness reply / file unchanged) | Medium | Medium | After judging dead, **do not retry as-is**; at most retry once with different config, otherwise main agent writes the file directly | Main agent does it and flags it honestly in the report |
| Coverage count inflated by duplicate accounting from new scenarios | Low | Medium | Wave 3 recheck `commands 45/45`, `actions 66/66` and empty missing list | — |
| Full `snapshot` accidentally overwrites the existing 63 baselines causing widespread diff | Low | Medium | Snapshot only new scenario names one by one via `--scenario`; `git status` recheck baseline dir only added, not modified | `git checkout -- tools/smoke_test/smoke_baselines` |



## VII. Execution Record



### 7.1 Measured Numbers (2026-10-05, worktree `enh/smoke-test-scenarios`)



| Item | Before | After |
|---|---|---|
| Scenario count | 89 | **104** (+15) |
| Check count | 932 | **1252** (100% passed) |
| Command coverage | 44/45 (missing `diff`) | **45/45 (100%)** |
| Action coverage | 65/66 (missing `toggle_screensaver`) | **66/66 (100%)** |
| Baseline files | 63 | **77** (added 14 only, existing 63 zero changes) |
| Smoke unit tests | 14 | **79** (+65) |
| Full pytest | 1810 passed / 8 skipped | **1875 passed / 8 skipped**, exit 0 |
| Coverage | — | **91%** (`--cov=yate`, gate 75) |
| pyright strict | 0 | **0 errors** (`yate/ tests/ tools/`) |
| Architecture tests | 22 passed | **22 passed** |
| `compare` | — | **all MATCH, exit 0** |
| Full smoke duration | 82–89s | 89s (`run`) / 95s (`compare`) |



### 7.2 Deliverables (in commit order)



| Commit | Content |
|---|---|
| `2ba17c5` | This plan document |
| `bf9b197` | `scenarios/diffview.py` (3 scenarios) + wiring |
| `c37c55b` | `scenarios/guards.py` (4 scenarios) + wiring |
| `4a1c636` | `scenarios/screensaver.py` (2 scenarios) + wiring |
| `d186c26` | `scenarios/workspace_nav.py` (3 scenarios) |
| `09c4aa3` | `scenarios/vim_advanced.py` (2 scenarios) + two modules' wiring |
| `e8786aa` | `tests/test_smoke_baselines.py` / `test_smoke_cli.py` / `test_smoke_harness.py` (65 cases) |
| `fdfa2a1` | 14 new scenarios' baseline JSON |



### 7.3 Subagent Execution (honest report per `subagent-workflow.md`)



- Wave 1's three members (diff / guards / screensaver), Wave 2's three members (workspace_nav /

  vim_advanced / harness unit tests) **all alive and on disk**, zero-output 0 people; all dispatched with

  `bypassPermissions`, spawn and verification closed in the same round.

- All members' **self-reported numbers were independently re-checked by the main agent**: pyright re-run file by file, the five new scenarios re-run via `--scenario` after wiring, the 65 new unit tests re-run, full pytest and compare executed personally by the main agent.

  Member reports match the measured results.

- Wave 2 member F reported the full pytest was first cut short due to two pytest instances contending in parallel; re-run after cleanup; the main agent's full gate is a single-instance clean run.



### 7.4 Deviations from Plan and Calibration Rationale



1. **Scenario count 12 → 14**: Plan §V Wave 1/Wave 2 totals 12 scenarios, actually 14. Reason is

   the screensaver member split "enable=False" and "all characters illegal in the role table" into two app

   assertions (`screensaver_disabled_message`) at delivery, covering one more product branch than the original single scenario,

   a net addition with no extra risk.

2. **Scenario name `screensaver_idle_message` → `screensaver_disabled_message`**: The member named it by

   the actual assertion content (this scenario covers "config prevents screen opening", not idle polling), and the

   baseline filename was synced accordingly.

3. **`pane_resize_chords` axis is opposite to the plan (plan was wrong)**: The plan wrote "`:vs` to make two panes

   then `ctrl+w +` to enlarge", but `resize_pane`'s `+` / `-` act on the **horizontal** axis

   (i.e. `:sp` top-bottom split); on a `:vs` tree `+` does nothing and directly hits the `pane already at its

   minimum size` warning. The scenario asserts both branches per the product's real semantics, nailing down this counterintuitive behavior.

4. **`>` / `<` indentation belongs to NORMAL not VISUAL**: The plan listed these two keys under the visual section,

   but `keymaps/vim.py` actually goes through NORMAL's `_shift_row` (select whole line → indent → clear selection),

   so the scenario implements per the real dispatch and additionally asserts `has_selection() is False` after indentation.

5. **Tab completion "value enumeration loop" does not hold (plan was wrong)**: `set theme=` first tab-completes to the

   unique prefix, then candidate filtering excludes that value and empties the list, leaving the value in place; what really loops is **path

   candidates**. The scenario asserts per measured behavior, with docstring explaining the cause, to prevent later readers from stepping on it again by literal expectation.

6. **`message_text()` can only do substring matching**: `PromptBar` writes a Rich markup string into `Static`,

   `plain_text()` cannot get `.plain`, and an equality assertion would always fail. Existing scenarios already use `in`

   substring matching, continued this round.

7. **Private attributes uniformly `getattr` + `cast`**: Under pyright strict, cross-module direct reads like `screen._regions`

   report `reportPrivateUsage`. Per rules, `# type: ignore` is forbidden, so `getattr` with a fallback is used

   and the field-name source is commented.

8. **Screensaver idle auto-trigger path not covered (actively abandoned)**: `screen_saver.interval` defaults to 120s

   and is reset on every input `poke()`, so it cannot naturally expire within a short scenario; to trigger stably one must replace

   `IdleTracker`'s clock (modify product side or extend `harness.new_app` signature). Plan §III approach F already

   rejected extending the factory signature, so this round does not cover it; logged as a todo.

9. **Screensaver `disabled` scenario uses two apps**: `harness._run_one` only runs the invariant scan on the **last**

   app, so the invariant actually checks the second (all-illegal role table) app; neither ever opened a screen, so no leftover risk.

   Noted in the scenario docstring and baseline description.



### 7.5 Tool-side Issues Found This Round (logged, not fixed this round)



**`invariant:no_leftover_modal` is a no-op for real scenarios.** When `run_test()` exits, Textual clears the

`screen_stack` (measured: 2 inside pilot, 0 after exit), while `run_scenarios`'s invariant scan happens

after `asyncio.run`, so this check is always true for real scenarios. To make it actually

take effect, the stack-depth snapshot must be moved inside the scenario's `async with` block (e.g. `harness` provides a

`stack_depth(app)` helper that the scenario asserts on at teardown), or change the call

timing of `invariant_checks`. The impact covers all 103 scenarios and is a harness behavior change, outside this round's scope.



**Mitigation**: Of the 14 new scenarios this round, the 6 involving overlays (3 diff, 2 screensaver) each

**assert** `len(app.screen_stack)` themselves, thus not relying on that invariant. The regression test

`tests/test_smoke_harness.py` reproduces "leftover overlay" using the private `_screen_stacks` and asserts the hook

can judge FAIL, proving the hook itself is effective, just mistimed.



### 7.6 Todo (next-round candidates)



1. Fix the scan timing of `invariant:no_leftover_modal` (previous item).

2. Fill grade B gaps: `vim_registers_text_objects` operator细分, terminal dead-shell revival,

   in-manual `/` search, `trust` no-extensions-directory branch, breadcrumbs assertion.

3. `--readonly` launch path (decide first whether to extend `harness.new_app` signature).

4. `report.py`'s `note` / `json_written` / `compare` coloring branches still have no unit tests, can be merged into

   this round's §I.1 item 3 follow-up.
