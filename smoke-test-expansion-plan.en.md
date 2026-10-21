# Smoke Test Expansion Plan (smoke-test-expansion)

> **Implementation status**: ✅ Implemented — 2026-10-05, 14 new scenarios + 65 new unit tests landed,

> command/action coverage brought up to 45/45 and 66/66. Real numbers in "Execution Record" at the end.

>

> **Follow-up**: The AI teammate review of PR !57 (1 blocker + 2 improvements) has been fully cleared; the blocker

> raised the scenario count from 103 to **104** (screensaver rejection path split into two single-app scenarios). See

> [2026-10-05-pr57-smoke-expansion-ai-review.md](../reviews/2026-10-05-pr57-smoke-expansion-ai-review.md)

> and [smoke-review-fixes-plan.md](smoke-review-fixes-plan.md).

## I. Goals and Non-Goals

### 1.1 Goals

1. **Close the last two gaps in smoke coverage**: command coverage `44/45` (missing `diff`), action coverage

   `65/66` (missing `toggle_screensaver`), pushing `--coverage` to `45/45` +

   `66/66` (100% / 100%).

2. **Cover the high-value user paths not yet exercised by the 89 scenarios** (`:diff` view, screensaver, read-only guard,

   unknown command / action, prompt tab completion, explorer navigation, open directory to switch workspace, pane

   resize chord, vim visual / registers), each scenario asserting `app.editor.*` concrete state,

   in a style consistent with existing scenarios.

3. **Add pure-function unit tests for the smoke tool itself**: `baselines.py` (`jsonable` / `serialize` /

   `write_baselines` / `load_baseline` / `diff_baseline`), `cli.py` (`_worse` /

   `build_parser` / `_write_json` / the three exit-code paths of `main`), `harness.py`

   (the counting rules of `Coverage` / determinism of `rng_for` / **positive proof that invariant hooks are non-no-op**)

   — these three areas are currently blank in `tests/test_smoke_tool.py`.

4. **Add structural guards to the scenario registry**: unique scenario names, tags ⊆ `harness.TAGS`, to prevent

   silent mismatches from duplicate names or illegal tags when scenarios are appended later.

### 1.2 Non-Goals

- Do not modify `yate/` product source code (all changes in this round are test / tool / documentation only).

- Do not refactor existing `tools/smoke_test/` modules (`harness.py` / `report.py` /

  `baselines.py` / `cli.py` keep their structure and behavior unchanged, only covered by tests).

- Do not touch the existing 63 baseline JSONs (only write new baselines for the new scenarios in this round).

- Do not chase 100% pytest line coverage (gate stays at `--cov-fail-under=75`).

## II. Current State Inventory (measured, 2026-10-05)

| Fact | Measured value / basis |
|---|---|
| Total scenarios | 89 (`tools/smoke_test/scenarios/__init__.py` aggregates 11 feature modules + `_base`) |
| Full run | `89/89 scenarios passed`, `932/932 checks`, 82–89s, exit 0 |
| Command coverage | `44/45`, missing: `diff` |
| Action coverage | `65/66`, missing: `toggle_screensaver` |
| Baselines | `tools/smoke_test/smoke_baselines/` has 63 `*.json` (excluding SVG rows) |
| Tool's own unit tests | `tests/test_smoke_tool.py` 14 cases, only covering 4 methods of `select_scenarios` / timeout / `extract_svg_rows` / `Reporter` |
| Isolation technique | `harness.py:32` global `YATE_PYTHON_LSP=off`; `harness._speed_up_pilot()` lowers `SLEEP_GRANULARITY` to 0.001; real shell / real PTY scenarios flagged `slow=True` and handed to `--skip-slow`; `integration.py:19` `_FakePty` + `TerminalPanel.view_factory` hook for process-free terminal |
| worktree | `../yate-smoke-scenarios`, branch `enh/smoke-test-scenarios`, sandbox self-proved to point at worktree |

The gap list (read-only investigation by `code-explorer`, 69 tool calls) is graded A/B/C; the C grade

(already covered) is explicitly excluded to avoid duplicate scenarios.

## III. Alternative Options and Rejection Rationale

| Option | Content | Decision |
|---|---|---|
| **A (adopted) Build new scenario modules by feature surface + parallel subagents** | One **new file** per new scenario module (`diffview.py` / `guards.py` / `screensaver.py` / `workspace_nav.py` / `vim_advanced.py`), files non-overlapping, can be dispatched in parallel per `subagent-workflow.md`; the aggregation entry `scenarios/__init__.py` is unified by the main agent in the integration wave | ✅ Adopted. File exclusivity is naturally satisfied, and the existing 13 scenario modules are untouched, minimizing regression surface |
| B Append into existing modules (`files.py` / `view.py` / `panes.py`) | No new files | ❌ Rejected: `files.py` is already 445 lines, `view.py` 350 lines; multiple members in parallel would contend for the same file, violating file exclusivity; and diff / screensaver / pane chord are each independent feature surfaces, mixing them into existing modules is worse for readability |
| C Fill all A/B/C grade gaps at once | ~30 new scenarios | ❌ Rejected: this round only does A-grade (12 scenarios) + tool unit tests. B-grade gaps (vim register细分, terminal复活, in-manual search, etc.) are left for later on-demand, to avoid an oversized single commit and hard-to-locate flakes |
| D Only fill the two coverage gaps (`:diff` + screensaver), no other paths | 2 scenarios | ❌ Rejected: coverage metric is already at 98%, further brushing coverage has low marginal return; the real value is in A-grade gaps (paths that **have errored** like read-only guard, unknown action, prompt completion) |
| E Use pytest instead of smoke scenarios for A-grade gaps | Write `tests/test_app_textual.py` cases | ❌ Rejected: the acceptance surface of these paths is "key sequence + end-to-end state", and similar cases in `tests/` already overlap with smoke (SKILL.md "Suggestion 2"); going through smoke also yields SVG baselines and `--coverage` accounting |
| F New scenarios directly modify `harness.new_app` adding a `readonly=` param to cover the `--readonly` startup path | Extend factory signature | ❌ Rejected: this round's A-grade can cover read-only semantics via `:set readonly=true`; changing the `new_app` signature would affect the common entry of all 89 scenarios, insufficient benefit. Can be listed as a B-grade todo |

## IV. Module Interaction

```mermaid

flowchart LR

    subgraph tools["tools/smoke_test（test infrastructure）"]

        H["harness.py<br/>Scenario/Check/Coverage<br/>invariant_checks"]

        S["scenarios/*.py<br/>5 new modules added this round"]

        I["scenarios/__init__.py<br/>SCENARIOS aggregation (main agent edits)"]

        B["baselines.py<br/>serialize/write/diff"]

        C["cli.py<br/>run/snapshot/compare"]

    end

    subgraph product["yate (read-only, not modified)"]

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

Rules: `subagent-workflow.md` batch size 2~3 (hard cap 6), writing members use explicit

`bypassPermissions`; each subagent only edits its own files, **must not edit `yate/`**; liveness probe and spawn

close in the same round; only acknowledge disk-landed results, main agent reruns gate.

### Wave 0 (main agent) — Plan Landing

- Input: this document.

- Files changed: `.trae/documents/smoke-test-expansion-plan.md` (new).

- Output: plan document.

- Acceptance: `git status` shows only this one new document.

### Wave 1 (3 subagents in parallel, all **new** scenario files)

| Member | Exclusive file | Scenarios | Key assertions (basis) |
|---|---|---|---|
| A | `tools/smoke_test/scenarios/diffview.py` | `diff_two_way_navigate`, `diff_three_way_merge`, `diff_failure_paths` | `:diff a b` successfully opens screen (`overlays.py:118-168`, `diffview.py:520-586`); `alt+down` selects hunk, `alt+right` copies (`diffview.py:842-944`); `esc` two-step confirm closes (`diffview.py:1021-1035`); the four failure branches leave only message: `usage: :diff` / `no such file` / `not a text file` / `--3way needs three files` (`commands.py:342-363`). **Read `diffview.py` first to verify the real private field names before asserting** |
| B | `tools/smoke_test/scenarios/guards.py` | `readonly_refuses_edits`, `unknown_command_and_action`, `prompt_tab_completion`, `search_and_goto_messages` | read-only refuses typing / `:w` (`document_flows.py:303-311`, `editor.py:653-657`); `not an editor command:` (`editor.py:859-863`), `unknown action:` (`keymaps/base.py:281-298`); F5 + `set re` + tab command completion, `set theme=` value enumeration (`prompt_completion.py:30-146`); `no active search` / `no matches for` / `not a line number` (`prompt_flows.py:59-144`) |
| C | `tools/smoke_test/scenarios/screensaver.py` | `screensaver_toggle_key`, `screensaver_idle_message` | `alt+shift+s` opens screen (`editor.py:618-624`), screen_stack 2→1, any key dismisses (`screensaver.py:323-329`), when `config.screen_saver.enable=False` only writes message without opening screen (`overlays.py:201-204`). **Scenario must clean up** (`invariant:no_leftover_modal` requires stack ≤ 1) |

- Each member's acceptance command (run at worktree root):

  ```powershell

  .venv\Scripts\python.exe -m tools.smoke_test run --scenario <NAME> --no-color

  ```

  Before being wired into `scenarios/__init__.py`, `--scenario` cannot run it, **so members must verify via a temporary

  direct-run script** (`_probe_<name>.py` at repo root, `from scenarios module import SCENARIOS`

  then `run_scenarios`, delete after verification), and paste the measured output in their report.

### Wave 2 (3 subagents in parallel)

| Member | Exclusive file | Content |
|---|---|---|
| D | `tools/smoke_test/scenarios/workspace_nav.py` | `explorer_navigate_and_esc` (`j/k/l/h` navigation + `esc` back to editor + typing doesn't pollute buffer, `editor_view/explorer.py:317-376`), `open_directory_switches_workspace` (`:e <subdir>` switches workspace root + shows sidebar + focuses tree, `document_flows.py:192-209`), `pane_resize_chords` (`ctrl+w` + `=` / `+` / `q` / `ctrl+w`, minimum-size warning, `window_flows.py:139-215`) |
| E | `tools/smoke_test/scenarios/vim_advanced.py` | `vim_visual_mode_ops` (`v` / `V` / `>` / `<`, `mode_label()`, `keymaps.get("vim").mode`, `keymaps/vim.py:291-405`), `vim_registers_text_objects` (`"ayy` → `"ap`, `daw`, `3dd`, `ciw`, register and line-count changes, `vim.py:422-484`) |
| F | `tests/test_smoke_baselines.py` (new), `tests/test_smoke_cli.py` (new), `tests/test_smoke_harness.py` (new) | baselines pure functions (`jsonable` Path / container / fallback `repr`; `serialize`; `write_baselines` disk-write and returned count; `load_baseline`; `diff_baseline`'s four output types `-` / `~` / `+` / svg drift); cli (`build_parser` three subcommands and default; `_worse`'s error-priority and failure-count comparison; `_write_json`'s totals / coverage section; `main`'s "filter no match → 2" / "compare no baseline → 2"); harness (`Coverage.note_command` ignores empty string / `!shell` / bare numeric line skip; `Coverage.report` intersection and missing; `set_seed` / `rng_for` determinism; **positive proof of invariant hook**: after running a real scenario, assert `invariant:*` checks are appended and all green; **registry guards**: unique scenario names + tags ⊆ `TAGS`) |

### Wave 3 (main agent) — Integration and Wrap-up

1. `tools/smoke_test/scenarios/__init__.py`: import and concatenate the 5 new modules (append after

   `_*_STRESS`, before `_*_ALIASES`).

2. Full smoke + coverage: `python -m tools.smoke_test run --coverage`, require

   `89 + 12 = 101` scenarios all green, `commands 45/45`, `actions 66/66`.

3. Write baselines **only for new scenarios** (do not overwrite the existing 63):

   `python -m tools.smoke_test snapshot --scenario <new scenario name> ...`.

4. `python -m tools.smoke_test compare` (full) → all MATCH, exit 0.

5. Gate (main agent runs personally, exit code 0 is the criterion):

   ```powershell

   $env:PATH = "$env:LOCALAPPDATA\pyright-python\nodeenv\Scripts;$env:PATH"

   .venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75

   .venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

   ```

6. Documentation backfill: this document's "Execution Record" + numbers; `smoke-test-improvement-plan.md`

   status line and scenario count (59 → 101); `.trae/skills/textual-pilot-smoke/SKILL.md`

   scenario grouping list add 5 new modules.

7. Commit (one step per commit, commit only no push):

   `docs(plans)` → per-wave scenario `test(smoke)` (split by file) → tool unit tests `test(smoke)` →

   documentation backfill `docs(smoke)`.

## VI. Risks and Rollback

| Risk | Probability | Impact | Mitigation | Rollback |
|---|---|---|---|---|
| New scenario flake (pilot timing, worker not landed) | Medium | Medium | Only advance via `pilot.pause()`, always poll async with `wait_until`; full `--repeat 2` recheck; run a single scenario through before handing off | Delete that scenario file and revert the corresponding `__init__.py` lines |
| `:diff` / screensaver private field names differ from investigation → scenario permanently fails | Medium | Low | Member must first read `diffview.py` / `screensaver.py` source to verify field names, copying investigation conclusions verbatim is forbidden | Fix the asserted field name |
| Scenario doesn't clean up (screensaver / diff screen not closed) → invariant FAIL | Medium | Medium | Before cleanup explicitly `execute_action` or press key to close; Wave 3 step 2 full run will immediately expose it | Same as above |
| New scenarios lengthen total time (currently 89s) | Medium | Medium | Single scenario < 3s; 12 new at ~1.5s ≈ +18s; flag heavy scenarios `slow` if needed | Flag `slow` and hand to `--skip-slow` |
| Subagent zero output (no liveness reply / file unchanged) | Medium | Medium | After declared dead, **do not retry verbatim**; at most retry once with different config, otherwise main agent writes the file directly | Main agent does it and labels truthfully in the report |
| Coverage count inflated by duplicate accounting from new scenarios | Low | Medium | Wave 3 recheck `commands 45/45`, `actions 66/66`, and missing list empty | — |
| Full `snapshot` accidentally overwrites the existing 63 baselines causing mass diff | Low | Medium | Only snapshot new scenario names one by one with `--scenario`; `git status` recheck baseline dir only adds not modifies | `git checkout -- tools/smoke_test/smoke_baselines` |

## VII. Execution Record

### 7.1 Measured Numbers (2026-10-05, worktree `enh/smoke-test-scenarios`)

| Item | Before | After |
|---|---|---|
| Scenario count | 89 | **104** (+15) |
| Check count | 932 | **1252** (100% passed) |
| Command coverage | 44/45 (missing `diff`) | **45/45 (100%)** |
| Action coverage | 65/66 (missing `toggle_screensaver`) | **66/66 (100%)** |
| Baseline files | 63 | **77** (only +14 added, existing 63 untouched) |
| Smoke unit tests | 14 | **79** (+65) |
| Full pytest | 1810 passed / 8 skipped | **1875 passed / 8 skipped**, exit 0 |
| Coverage | — | **91%** (`--cov=yate`, gate 75) |
| pyright strict | 0 | **0 errors** (`yate/ tests/ tools/`) |
| Architecture tests | 22 passed | **22 passed** |
| `compare` | — | **all MATCH, exit 0** |
| Full smoke time | 82–89s | 89s (`run`) / 95s (`compare`) |

### 7.2 Deliverables (in commit order)

| Commit | Content |
|---|---|
| `2ba17c5` | This plan document |
| `bf9b197` | `scenarios/diffview.py` (3 scenarios) + wiring |
| `c37c55b` | `scenarios/guards.py` (4 scenarios) + wiring |
| `4a1c636` | `scenarios/screensaver.py` (2 scenarios) + wiring |
| `d186c26` | `scenarios/workspace_nav.py` (3 scenarios) |
| `09c4aa3` | `scenarios/vim_advanced.py` (2 scenarios) + wiring of two modules |
| `e8786aa` | `tests/test_smoke_baselines.py` / `test_smoke_cli.py` / `test_smoke_harness.py` (65 cases) |
| `fdfa2a1` | Baseline JSONs for 14 new scenarios |

### 7.3 Subagent Execution (reported truthfully per `subagent-workflow.md`)

- Wave 1 three members (diff / guards / screensaver), Wave 2 three members (workspace_nav /

  vim_advanced / harness unit tests) **all survived and landed on disk**, zero-output 0 people; all dispatched

  with `bypassPermissions`, spawn and verification closed in the same round.

- All members' **self-reported numbers were independently rechecked by the main agent**: pyright rerun per file, the five new scenarios

  rerun via `--scenario` after wiring, 65 new unit tests rerun, full pytest and compare executed personally

  by the main agent. Member reports are consistent with measurements.

- Wave 2 member F reported the first full pytest was cut short due to two pytest instances contending in parallel; after cleanup

  it was rerun; the main agent's full gate is a single-instance clean run.

### 7.4 Deviations from Plan and Calibration Rationale

1. **Scenario count 12 → 14**: Plan §V Wave 1/Wave 2 totaled 12 scenarios, actual 14. The reason is

   the screensaver member split the two configurations "`enable=False`" and "all-illegal role table" into two apps

   (asserting `screensaver_disabled_message`), covering one more product branch than the original single scenario,

   a net addition with no extra risk.

2. **Scenario name `screensaver_idle_message` → `screensaver_disabled_message`**: the member named it by

   the actual asserted content (that scenario covers "config causes no screen open", not idle polling), baseline filename synced.

3. **`pane_resize_chords` axis is opposite to plan (plan was wrong)**: plan wrote "`:vs` to make two panes

   then `ctrl+w +` to enlarge", but `resize_pane`'s `+` / `-` act on the **horizontal** axis

   (i.e. `:sp` top-bottom split), `:vs` tree `+` does nothing and directly hits the `pane already at its

   minimum size` warning. The scenario asserts both branches per the product's real semantics, instead nailing down this counterintuitive behavior.

4. **`>` / `<` indentation belongs to NORMAL not VISUAL**: plan listed these two keys under the visual section,

   but actually `keymaps/vim.py` goes through NORMAL's `_shift_row` (select whole line → indent → clear selection),

   the scenario implemented per real dispatch and additionally asserts `has_selection() is False` after indenting.

5. **tab completion "value enumeration cycle" doesn't hold (plan was wrong)**: `set theme=` first tab-completes to

   the unique prefix, then candidate filtering excludes that value, the list clears, the value stays put; what actually cycles is the **path

   candidates**. The scenario asserts per measured behavior, docstring explains the cause, to stop later readers from stepping on it literally again.

6. **`message_text()` only substring-matches**: `PromptBar` writes a Rich markup string into `Static`,

   `plain_text()` can't get `.plain`, exact-match assertion would always fail. Existing scenarios already use the `in`

   substring approach, this round follows it.

7. **Private attributes uniformly `getattr` + `cast`**: under pyright strict, cross-module direct reads like `screen._regions`

   report `reportPrivateUsage`. Per the rules `# type: ignore` is forbidden, so use `getattr` as fallback

   with a comment noting the field name source.

8. **Screensaver idle auto-trigger path not covered (actively abandoned)**: `screen_saver.interval` defaults to 120s

   and is reset by every input `poke()`, so it can't naturally expire within a short scenario; to trigger reliably one must replace

   `IdleTracker`'s clock (modify product side or extend `harness.new_app` signature). Plan §III option F already

   rejected extending the factory signature, so this round doesn't cover it; registered as a todo.

9. **Screensaver `disabled` scenario used two apps**: `harness._run_one` only runs invariant scan on the **last**

   app, so the invariant actually checks the second (all-illegal role table) app; neither ever opened a screen, no leftover risk.

   Noted in the scenario docstring and baseline description.

### 7.5 Tool-Side Issues Found This Round (recorded, not fixed this round)

**`invariant:no_leftover_modal` is a no-op for real scenarios.** When `run_test()` exits, Textual

clears `screen_stack` (measured: pilot internal is 2, after exit is 0), and `run_scenarios`'s

invariant scan happens after `asyncio.run`, so this check is always true for real scenarios. To make it truly

effective, the stack-depth snapshot must move inside the scenario's `async with` block (e.g. `harness` provides a

`stack_depth(app)` helper, the scenario asserts it itself at cleanup), or change the call

timing of `invariant_checks`. Impact covers all 103 scenarios, a harness behavior change, out of scope for this round.

**Mitigation**: Of this round's 14 new scenarios, the 6 involving popups (three diff, two screensaver) all

**self-assert** `len(app.screen_stack)`, thus not depending on that invariant. The regression test

`tests/test_smoke_harness.py` reproduces "leftover popup" with the private `_screen_stacks` and asserts the hook

can judge FAIL, proving the hook itself works, just the timing is off.

### 7.6 Todo (next-round candidates)

1. Fix the scan timing of `invariant:no_leftover_modal` (previous item).

2. Fill B-grade gaps: operator细分 of `vim_registers_text_objects`, terminal dead-shell revival,

   in-manual `/` search, `trust` no-extensions-directory branch, breadcrumbs assertion.

3. `--readonly` startup path (first decide whether to extend `harness.new_app` signature).

4. `report.py`'s `note` / `json_written` / `compare` coloring branches still have no unit tests, can be folded into

   the follow-up of §I.1 item 3 this round.
