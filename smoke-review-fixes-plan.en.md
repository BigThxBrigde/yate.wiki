# Smoke Expansion Review Remediation Plan (smoke-review-fixes)



> **Implementation status**: ✅ Completed — 2026-10-05, 1 blocker + 2 improvements all closed out.

> Review record: [2026-10-05-pr57-smoke-expansion-ai-review.md](../reviews/2026-10-05-pr57-smoke-expansion-ai-review.md) (Gitee PR !57, note 51450178).

> Measured figures are in §7.



## I. Goals and Non-Goals



### 1.1 Goals



1. Close out **B1 (blocker)**: the dead storage caused by two apps sharing `rows` in `screensaver.py`, and bring the first app back into invariant scan coverage.

2. Close out **M1 (improvement)**: `guards.py` hard-codes the theme list snapshot (`8` / `"frappe"`) as assertion expectations; change it to derive them from the registry.

3. Close out **M2 (improvement)**: the loop upper bound `12` in `workspace_nav.py` becomes a named constant derived from the product constants `MIN_FRACTION` / `RESIZE_STEP`.

4. Sync the baselines and statistics of three existing scenarios to the new facts, and get `compare` to pass re-validation.



### 1.2 Non-Goals



- Do not change `yate/` product source code (all three items are test-side issues).

- Do not change `tools/smoke_test/harness.py` (the timing of invariant scans is a separate topic, see §5 note).

- Do not touch the list coupling beyond M1: the completion assertions for the `:set` option list only cover the two cases `set re` / `set theme=`, and are not expanded into a full matrix.

- Do not reorder or rewrite the three scenario files; only make targeted modifications (no drive-by refactoring).



## II. Current State Inventory (measured, 2026-10-05, HEAD `5b93a4c`)



| Fact | Measured value / basis |
|---|---|
| Branch sync | `origin/enh/smoke-test-scenarios` is consistent with local (0 commits ahead) |
| B1 dead storage | `screensaver.py:149` is fully overwritten by `screensaver.py:169`; `snapshot_svg` always writes the same `shot.svg` (`harness.py:174-178`), so app 1's rows are physically unrecoverable |
| Invariant covers only the last app | `harness.py:445` takes `current_app()` (`_apps[-1]`) |
| M1 hard-coding | `guards.py:240` `Check("theme_candidates", 8, ...)`; additionally `:246` `"set theme=frappe"`, `:250` `"frappe"` |
| Real theme API | `theme.available()` (`yate/editor_view/theme.py:475`, = `sorted(THEMES)`); **the review-suggested `theme.names()` does not exist** |
| Current list | `len(theme.THEMES) == 8`, `available()[0] == "frappe"` |
| M2 magic number | `workspace_nav.py:245` `for _ in range(12)` |
| resize constants | `MIN_FRACTION = 0.12`, `RESIZE_STEP = 0.08` (`yate/session.py`); `ceil((0.5-0.12)/0.08) = 5` |



## III. Alternative Options and Rejection Rationale



| Option | Content | Decision |
|---|---|---|
| **A1 (adopted) B1: split into two scenarios** | `screensaver_disabled_message` is kept for `enable=False`; a new `screensaver_bad_roster_message` carries the all-invalid roster branch | ✅ Adopted. Dead storage disappears directly (each scenario assigns only once); app 1 re-enters invariant scan; each scenario has a single app, consistent with the shape of all 104 scenarios repo-wide. Cost: scenario count 103 → 104, one extra baseline, about +1.3s |
| A2 | Per review suggestion "keep only the last app's snapshot, with a comment explaining it" | ❌ Rejected: writing the defect as a comment; app 1 still escapes invariant scan; the comment explains a behavior that could simply be deleted |
| A3 | Per review suggestion "merge the two apps' `svg_rows`" | ❌ **Not feasible**: `snapshot_svg` writes the same `shot.svg` twice; app 1's rows are already overwritten at the second screenshot, so there is nothing to merge; even if forcibly merged by y, the two screens' rows would pollute each other and the baseline would lose meaning |
| A4 | Use `harness`'s full `_apps` for invariant scan | ❌ Rejected: changing `harness.py` is a §1.2 non-goal, and would affect the judgment baseline of all 104 scenarios |
| B1 | M1: only change `8` to `len(theme.available())` | ❌ Rejected: `"set theme=frappe"` (`:246`) and `"frappe"` (`:250`) are the same defect class; changing only the count leaves the same noise source. The review only named the most obvious one |
| B2 | M1: derive all three expectations from `theme.available()` | ✅ Adopted. The assertion object returns from "list content" to "completion behavior": `theme_candidates` compares the candidate count with the registry, `first_value` / `theme_applied` compare the first candidate and the finally applied theme |
| C1 | M2: extract a named constant `12`, comment "good enough" | ❌ Rejected: still a literal; after a step-size change it would still yield false negatives |
| C2 | M2: derive from `MIN_FRACTION` / `RESIZE_STEP` | ✅ Adopted. When the product constant changes, the count follows automatically |



```mermaid

flowchart LR

    R["评审记录<br/>2026-10-05-pr57-smoke-expansion-ai-review.md"]

    P["本方案<br/>smoke-review-fixes-plan.md"]

    S1["步骤 1 screensaver.py<br/>拆两个场景"]

    S2["步骤 2 guards.py<br/>主题期望值派生"]

    S3["步骤 3 workspace_nav.py<br/>常量推导"]

    B["基线重生成<br/>screensaver_*"]

    G["门禁<br/>pyright / pytest / 架构 / compare"]

    D["索引与状态回填<br/>reviews/README.md"]

    R --> P

    P --> S1

    P --> S2

    P --> S3

    S1 --> B

    S2 --> B

    S3 --> B

    B --> G

    G --> D

    D --> R

    style R fill:#fff3e0,color:#e65100

    style P fill:#bbdefb,color:#0d47a1

    style G fill:#c8e6c9,color:#1a5e20

```



## IV. Working Branch



The reviewed object is the source branch of PR !57 itself (`enh/smoke-test-scenarios`, synced locally and with origin), and the remediation must land on that branch to be visible to the PR. Therefore **reuse the existing worktree** `../yate-smoke-scenarios` and its `.venv` (`task-orchestration.md` §II.1 "for continuation tasks, first `git worktree list` and reuse the existing worktree (with its existing `.venv`; do not recreate)")`; do not open a new worktree or rebuild the sandbox.



**Deviation note**: the normal "new task" should create a new worktree + branch. This time we do not create one, because this round of remediation is a continuation of the same PR (the PR is unmerged and the changes have not yet entered master); switching worktrees would only produce one meaningless extra branch and one 290MB virtual environment.



## V. Step-by-Step Implementation Plan



The three steps are split into three files by exclusive ownership, and **dispatched to subagents in parallel** (`subagent-workflow.md`: explicit `bypassPermissions`, each owns 1 file, writes do not overlap). Wiring and baselines are done by the main agent.



### Step 1 — `tools/smoke_test/scenarios/screensaver.py` (close out B1)



- Change: split `_screensaver_disabled_message` into `_screensaver_disabled_message` (app 1: `ScreenSaverConfig(enable=False)`) and `_screensaver_bad_roster_message` (app 2: `characters=("no-such-sprite",)`); each calls `snapshot_svg` only once and each `return ScenarioResult(...)`. The `SCENARIOS` registry accordingly becomes 3 entries; the module docstring is synced.

- Preserve: `_screensaver_toggle_key` **untouched, line for line**.

- Acceptance:

  ```powershell

  .venv\Scripts\python.exe -m tools.smoke_test run --scenario screensaver_toggle_key --scenario screensaver_disabled_message --scenario screensaver_bad_roster_message --no-color

  ```

  → 3/3 scenarios PASS, exit 0; `.venv\Scripts\python.exe -m pyright

  tools/smoke_test/scenarios/screensaver.py` → 0 diagnostics.



### Step 2 — `tools/smoke_test/scenarios/guards.py` (close out M1)



- Change: add `import` of `from yate.editor_view import theme` (if not already imported); the three expectation values become derived — `theme_candidates` compares `len(theme.available())`, `first_value` compares `f"set theme={theme.available()[0]}"`, `theme_applied` compares `theme.available()[0]`; the teardown still resets to `mocha` (the existing `theme_restored` assertion is left untouched). Update the scenario docstring accordingly: change the `frappe` literal wording in the "measured behavior" paragraph to "the first theme after sorting".

- Acceptance:

  ```powershell

  .venv\Scripts\python.exe -m tools.smoke_test run --scenario prompt_tab_completion --no-color

  ```

  → PASS, exit 0; pyright 0 diagnostics.



### Step 3 — `tools/smoke_test/scenarios/workspace_nav.py` (close out M2)



- Change: add to the module constants area

  ```python

  #: ``ctrl+w`` ``-`` presses needed to drive the active pane from an even

  #: share down to :data:`yate.session.MIN_FRACTION`, plus two presses of

  #: slack for the step that is clamped by the guard.

  _MAX_SHRINK_PRESSES: int = math.ceil((0.5 - MIN_FRACTION) / RESIZE_STEP) + 2

  ```

  (`import math`, and `RESIZE_STEP` are both imported from `yate.session`); the loop uses this constant instead.

- Acceptance:

  ```powershell

  .venv\Scripts\python.exe -m tools.smoke_test run --scenario pane_resize_chords --no-color

  ```

  → PASS, exit 0; pyright 0 diagnostics.



> **Note**: `_MAX_SHRINK_PRESSES` takes a `+2` margin because the last `-` is clamped by the minimum fraction (0.5 − 5×0.08 = 0.10 < 0.12), and in practice the 6th press is needed to trigger the warning; the 2-press margin guarantees triggering even when the clamping behavior changes. This is intentional redundancy, documented in the comment.



### Step 4 — Main agent integration: baselines and statistics



```powershell

.venv\Scripts\python.exe -m tools.smoke_test snapshot --quiet --no-color --scenario screensaver_disabled_message --scenario screensaver_bad_roster_message --scenario prompt_tab_completion --scenario pane_resize_chords

.venv\Scripts\python.exe -m tools.smoke_test run --coverage --no-color

.venv\Scripts\python.exe -m tools.smoke_test compare --no-color --quiet

```



Expected: `screensaver_bad_roster_message.json` is added; `screensaver_disabled_message.json` loses 3 checks; `prompt_tab_completion.json` and `pane_resize_chords.json` are **unchanged in content** (the literals computed after the expectation rewrite are identical to the originals) — if either of these two baselines shows a diff, it means the derived form is not equal to the original value, and you must investigate before continuing. The other 100 baselines have zero changes.



### Step 5 — Gate (run by the main agent in person)



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov-fail-under=75

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```



### Step 6 — Documentation backfill and commit



1. `.trae/reviews/2026-10-05-pr57-smoke-expansion-ai-review.md` §5 status table backfilled with the commit number (the document was already written to disk in step 0; here only status and measurements are added).

2. `.trae/reviews/README.md`: add row #29 to the quick-view table, and add one row to the review-rounds summary table.

3. `.trae/documents/smoke-test-expansion-plan.md` §7.1 number correction (scenarios 103 → 104, check counts backfilled by measurement).

4. `.trae/skills/textual-pilot-smoke/SKILL.md` scenario grouping unchanged (splitting scenarios adds no module).

5. Commit (one commit per step, commit only, do not push): `docs(reviews)` registration → `test(smoke)` × 3 (three fixes) → `chore(smoke)` baseline → `docs(reviews)` status and index backfill.



## VI. Risks and Rollback



| Risk | Probability | Impact | Mitigation | Rollback |
|---|---|---|---|---|
| Splitting scenarios makes 103 → 104, plan doc / SKILL numbers go stale | High (certain) | Low | Step 6 backfills uniformly, measured figures are authoritative | — |
| `prompt_tab_completion` derived value differs from original literal → baseline diff | Low | Medium | Step 4 explicitly requires "these two baselines must be zero-diff", stop and investigate on appearance | Revert to literal and re-review M1 |
| The split new scenario is wrongly skipped by `--skip-slow` | Low | Low | New scenario is not marked `slow` | — |
| `RESIZE_STEP` derived value is too small to trigger the warning (false-negative regression) | Low | Medium | `+2` margin + comment documenting clamping behavior | Increase margin and change the basis in the comment |
| Three subagents modifying the same module in parallel cause conflict | Low | High | Exclusive file ownership (one file per person); wiring and baselines done by main agent | A dead member is done by the main agent instead |
| More scenarios cause full smoke test to time out | Low | Low | New scenario +1.3s, total ~90s, still far below 60s/scenario budget | Mark new scenario `slow` |



## VII. Execution Record



### 7.1 Closure Conclusions



| Item | Disposition | Commit |
|---|---|---|
| B1 (blocker) | Screensaver rejection path split into two single-app scenarios (`screensaver_disabled_message` + `screensaver_bad_roster_message`), dead storage gone, app 1 back under invariant coverage | `c7099d0` |
| M1 (improvement) | Three expectation values now derived from `theme.available()` (the review-suggested `theme.names()` does not exist) | `77475d8` |
| M2 (improvement) | Loop upper bound changed to `ceil((0.5 - MIN_FRACTION) / RESIZE_STEP) + 2`, measured **7** | `6a95fd8` |
| Baseline | Two screensaver baselines changed as expected | `f9da8d1` |
| Docs | Review status table + `reviews/README.md` quick-view #29 and round summary table | Final commit of this round |



### 7.2 Measured Figures (HEAD `f9da8d1`)



| Gate | Result |
|---|---|
| 5 affected scenarios | 77/77 checks, 5/5 scenarios PASS, exit 0 |
| Full smoke test | **104/104 scenarios, 1252/1252 checks**, exit 0 |
| Coverage | `commands 45/45`, `actions 66/66` (split did not affect, still 100%) |
| Baseline reconciliation | Added `screensaver_bad_roster_message.json`; `screensaver_disabled_message.json` lost 3 checks; **`prompt_tab_completion.json` and `pane_resize_chords.json` zero diff** (step 4 reconciliation requirement met) |
| `compare` | All MATCH, exit 0 |
| pyright strict | `yate/ tests/ tools/` **0 errors** |
| pytest | **1875 passed / 8 skipped**, exit 0; coverage **91.27%** (gate 75%) |
| Architecture tests | **22 passed**, exit 0 |



### 7.3 Subagent Execution



Members for steps 1/2/3 (one file each, explicit `bypassPermissions`) **all survived and wrote to disk, zero produced 0 people**. The main agent line-by-line reviewed the three `git diff`s (confirming no scope creep: `_screensaver_toggle_key` and the other checks of the three scenarios were all untouched), and independently re-ran the affected scenarios, pyright, full smoke test, `compare`, `pytest` and architecture tests — **member-reported figures were never trusted directly**.



### 7.4 Deviations from Plan and Calibration Rationale



1. **No new worktree (deviation from §IV)**: reused `../yate-smoke-scenarios` and its `.venv`. The rationale is in §IV — the remediation target is the unmerged PR on that branch; a new worktree would only add a meaningless branch and one virtual environment.

2. **B1's actual fix surface is one item larger than the review**: besides eliminating the dead storage, the split simultaneously brought the first app back into invariant scan coverage (`harness.py:445` only scans the last app). This is a defect the review did not mention but shares the same root as the blocker, so it was fixed together.

3. **M1's fix surface is two items larger than the review**: the review only named the candidate count `8`; within the same scenario `"set theme=frappe"` and `"frappe"` are the same defect class and were derived together (anticipated in plan §III B1).

4. **M2's margin is `+2` rather than exactly 5**: measured that the 5th key press is clamped by the minimum fraction (0.10 < 0.12), and the warning only triggers on the 6th press, so `5 + 2 = 7` leaves 1 press of margin. The basis is documented in the constant comment.



### 7.5 Unresolved Items



None. The `invariant:no_leftover_modal` timing issue mentioned in the §V note remains an existing topic (see [smoke-test-expansion-plan.md](smoke-test-expansion-plan.md) §7.5), and was out of scope this round.



### 7.6 Re-verification after Merging master (2026-10-05, commit `99ee498`)



master advanced 13 commits (`d691bfb`, the pack wiki hardening for issue IKJPEK) and then merged into this branch. The two sides' changes hardly overlap; **the only conflicting file is `.trae/reviews/README.md`**: both rounds appended rows to the end of the same two tables and both claimed #29. The resolution is in the commit body; the gist is to keep master's #29 (PR !56), defer this branch's PR !57 to #30, and recompute the total (30 = 13 open + 16 closed + 1 partially closed, **which incidentally fixed the off-by-one left before 7.1**: the previous version wrote "16 closed" but only listed 16 items).



| Gate (post-merge) | Result |
|---|---|
| pyright strict | `yate/ tests/ tools/` **0 errors** |
| Architecture tests | **22 passed**, exit 0 |
| Smoke `compare` | **104/104 scenarios, 1252/1252 checks**, all MATCH, exit 0 |
| pytest + coverage | **1908 passed / 8 skipped**, exit 0; coverage **91.25%** (gate 75%) |
| File integrity on master side | `git diff master HEAD` against `tools/pack/*`, 3 `tests/test_pack_wiki*`, PR !56 review and plan docs = **empty** (zero changes) |
| Repo-wide conflict markers | 0 |



> The test count rose from 1875 to 1908 (+33), all from master's new `tests/test_pack_wiki_errors.py` / `tests/test_pack_wiki_parallel.py` and additions to `tests/test_pack_wiki.py`; the slight coverage drop from 91.27% → 91.25% likewise comes from this batch of new code, not from this round's changes.
