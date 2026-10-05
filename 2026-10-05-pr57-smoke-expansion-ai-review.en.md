# Gitee PR #57 AI Teammate Review — Smoke Test Expansion — 2026-10-05



> Source: [PR !57 `docs(smoke): backfill the expansion results and the scenario traps`](https://gitee.com/jermaine/yate/pulls/57#note_51450178_conversation_191412657)

>

> - **Round 1**: note 51450178 / conversation 191412657, 2026-10-05 21:46:56

>   —— ⛔ 1 blocker + 2 improvements (see §二, §三), **all closed out**.

> - **Round 2**: note 51450575 / conversation 191414938, 2026-10-05 23:14:55

>   —— ⚠️ 0 blockers + 1 improvement (see §六), **logged for follow-up**.

>

> Reviewer: `pull_review_bot_2f642dd39f557e6f` "PR Observer". Original comments were also retrieved and cross-checked via

> `https://gitee.com/api/v5/repos/jermaine/yate/pulls/57/comments`

> (the page itself does not expand comment bodies; only the API returns the full text). Both rounds were triggered by the user with

> `@pull_review_bot_… /review`.

>

> Remediation plan: [smoke-review-fixes-plan.md](../documents/smoke-review-fixes-plan.md).

>

> This file is a **read-only factual document**: it records findings and cross-check conclusions only, not fix scheduling.



## 一、Four-Dimension Review Conclusions (verbatim from original table)



| Review rule | Review content | Conclusion | Completed |
|---|---|---|---|
| Functionality & logic | Does the code execute as expected? Any logic errors or unhandled edge cases? | ❌ Failed | 2026-10-05 21:46:56 |
| Security | Any risks such as SQL injection, XSS, command injection, sensitive information leakage? | ✅ Passed | 2026-10-05 21:46:56 |
| Performance | Any obvious performance bottlenecks? | ✅ Passed | 2026-10-05 21:46:56 |
| Maintainability | Is the code clear and readable? Are comments adequate? Are names reasonable? | ⚠️ To optimize | 2026-10-05 21:46:56 |



Reviewer summary: ⛔ Found 1 blocker and 2 improvements; risk level medium; impacts **correctness** and **maintainability**; architecture design and isolation strategy are sound, risk is controllable.



## 二、Blocker (1)



### B1 `screensaver.py` `rows` variable overwritten causing snapshot loss



- Category: Functionality & logic

- Location: `tools/smoke_test/scenarios/screensaver.py::_screensaver_disabled_message`

- Reviewer judgment: after the first app's SVG snapshot is assigned to `rows`, it is reassigned and overwritten inside the second app's run block, so the final `ScenarioResult` contains only the second app's snapshot; the first app's data is silently lost; "if intentional it should be commented, otherwise it is a logic defect".



**Cross-check conclusion: true.** Original two lines (at review time):



- `screensaver.py:149` `rows = snapshot_svg(app, tmp)` (app 1)

- `screensaver.py:169` `rows = snapshot_svg(bad, tmp)` (app 2, returned immediately after)



Line 149 is **dead storage**: it goes into `shot.svg` but is then wholesale-overwritten by the next line, so the on-disk SVG also ends up containing only app 2's frame. A same-root issue is attached: `harness._run_one`'s invariant scan only acts on the **last** `new_app` (`harness.py:445` takes `current_app()`), so app 1 was in fact **never covered by the invariant scan**.



Additional facts from this repo (not mentioned by the reviewer): `snapshot_svg` always writes the same `shot.svg` path, so "keeping both apps' snapshots" is **unrecoverable** under the current implementation — app 1's rows are physically lost when app 2 is captured. The reviewer's second suggestion (merging `svg_rows`) is therefore infeasible: the two screens' rows are mixed in one dict by y-coordinate, which is neither distinguishable nor visually meaningful.



### Disposition



Split into two scenarios, each with its own app: `screensaver_disabled_message` (`enable=False`) and the newly added `screensaver_bad_roster_message` (entire roster invalid). The dead storage disappears, and app 1 re-enters the invariant scan scope. Rejected alternatives are in the plan doc §三.



## 三、Improvements (2)



### M1 `guards.py` hardcodes theme candidate count



- Category: Maintainability

- Location: `tools/smoke_test/scenarios/guards.py::_prompt_tab_completion`

- Reviewer judgment: `Check("theme_candidates", 8, ...)` pins the assertion to a fixed value strongly coupled to product configuration; theme additions/removals cause failures, producing noise unrelated to completion logic; suggests deriving it dynamically from the registry instead.



**Cross-check conclusion: true.** The replacement code the reviewer gave used `theme.names()`, **which does not exist**; this repo's real API is `theme.available()` (`yate/editor_view/theme.py:475`, returns `sorted(THEMES)`). Currently `len(theme.THEMES) == 8`, so the literal `8` is indeed just a manifest snapshot.



**This repo extends the finding**: two more same-root couplings exist in the same scenario, unnamed by the reviewer, of the same defect class:



- `Check("first_value", "set theme=frappe", ...)` — `frappe` is `sorted(THEMES)[0]`; adding a theme sorted earlier causes failure;

- `Check("theme_applied", "frappe", ...)` — a derived assertion of the above.



All three are changed to derive from `theme.available()`, so the assertion targets "completion behavior" rather than "manifest contents".



### Disposition



The three assertions are changed to derive from `theme.available()` (see plan §五 step 2).



### M2 `workspace_nav.py` loop bound `12` is a magic number



- Category: Maintainability

- Location: `tools/smoke_test/scenarios/workspace_nav.py::_pane_resize_chords`

- Reviewer judgment: `for _ in range(12)` lacks explanation; its relationship to the minimum pane fraction ratio and the resize step size is unclear; once the step size or minimum ratio is adjusted, the warning may never trigger, producing a **false negative**; suggests extracting it into a commented named constant with the calculation basis explained.



**Cross-check conclusion: true, and the false-negative risk is now quantifiable.** Product constants are `MIN_FRACTION = 0.12`, `RESIZE_STEP = 0.08` (`yate/session.py`); going from the even split `0.5` down to the lower bound needs `ceil((0.5 - 0.12) / 0.08) = 5` iterations; `12` is nearly double that as surplus margin. The surplus itself does not produce a false negative (it just presses a few extra times, and breaks once at the lower bound with the warning text unchanged), but it hides the "enough or not" criterion inside the literal.



### Disposition



Change to a named constant **derived** from `MIN_FRACTION` / `RESIZE_STEP`, annotated with the derivation formula (see plan §五 step 3).



## 四、Facts Not Covered by the Review but Verified This Round



- The review's "26 checks" and the PR's list of 5 commits are both snapshots at review time; within the review window local advanced to 9 commits (`2ba17c5`…`5b93a4c`), and `origin/enh/smoke-test-scenarios` is in sync with local (`git rev-list --count origin/..HEAD` = 0). The three items B1 / M1 / M2 all still hold at the latest HEAD, re-verified line by line against the latest code.

- The review's positive评价 (sound architecture design and isolation strategy) matches this repo's实测: real shell / real PTY scenarios are marked `slow` and handed to `--skip-slow`, terminal interaction goes through `_FakePty` injecting `view_factory`.



## 五、Status



| ID | Summary | Category | Status |
|---|---|---|---|
| B1 | `screensaver.py` two apps share `rows`, first app's snapshot is dead storage and escapes the invariant scan | Blocker | ✅ Fixed (`c7099d0`: split into `screensaver_disabled_message` + `screensaver_bad_roster_message`, one app each, one `snapshot_svg` each) |
| M1 | `guards.py` theme candidate count (and two derived theme names) hardcoded | Improvement | ✅ Fixed (`77475d8`: three expected values now derive from `theme.available()`; `theme.names()` does not exist, reviewer-suggested API replaced) |
| M2 | `workspace_nav.py` loop bound `12` is a magic number | Improvement | ✅ Fixed (`6a95fd8`: changed to `ceil((0.5 - MIN_FRACTION) / RESIZE_STEP) + 2`, measured 7; the warning only triggers on the 6th keypress, the 2-iteration margin is deliberate) |



### Close-out measurements (2026-10-05, HEAD `f9da8d1`)



| Gate | Result |
|---|---|
| Affected 5 scenarios | 77/77 checks, 5/5 scenarios PASS, exit 0 (members each ran three consistent rounds, main agent re-verified one more round) |
| Full smoke | **104/104 scenarios, 1252/1252 checks**, exit 0 |
| Coverage | `commands 45/45`, `actions 66/66` (both 100%, split did not affect) |
| Baseline | Added `screensaver_bad_roster_message.json`; `screensaver_disabled_message.json` lost 3 checks; `prompt_tab_completion.json` and `pane_resize_chords.json` **zero diff** (plan §五 step 4 reconciliation requirement met) |
| `compare` | All MATCH, exit 0 |
| pyright strict | `yate/ tests/ tools/` 0 errors |
| pytest | 1875 passed / 8 skipped, exit 0; coverage **91.27%** (gate 75%) |
| Architecture tests | 22 passed, exit 0 |



> Timing note: the same code took 153s and 94s in two full runs, `pytest` 497s and 264s respectively; the fluctuation comes from local machine load (three subagents ran in parallel consuming CPU during remediation). **Scenario count and check count are the reliable metrics; timing is for reference only**, and no performance regression is judged from it.



Remediation plan and per-site landing points: [smoke-review-fixes-plan.md](../documents/smoke-review-fixes-plan.md).



## 六、Round 2 Review (note 51450575, 2026-10-05 23:14:55)



Trigger: the user re-invoked with `@pull_review_bot_… /review` at 23:10:35. Review time is after this round's remediation was merged (`99ee498` merged master, 104 scenarios).



### 6.1 Four-Dimension Review Conclusions (verbatim from original table)



| Review rule | Review content | Conclusion | Completed |
|---|---|---|---|
| Functionality & logic | Does the code execute as expected? Any logic errors or unhandled edge cases? | ✅ Passed | 2026-10-05 23:14:55 |
| Security | Any risks such as SQL injection, XSS, command injection, sensitive information leakage? | ✅ Passed | 2026-10-05 23:14:55 |
| Performance | Any obvious performance bottlenecks? | ✅ Passed | 2026-10-05 23:14:55 |
| Maintainability | Is the code clear and readable? Are comments adequate? Are names reasonable? | ⚠️ To optimize | 2026-10-05 23:14:55 |



Summary: ⚠️ **No blockers, 1 improvement suggestion, mergeable after optimization**; risk level **low**. The reviewer's summary of the change surface: added 5 scenario modules (scenarios 89 → 104), command and action coverage brought up to `45/45` and `66/66`, added 3 harness unit-test files, previous round's three items fixed, baseline and docs synced.



### 6.2 Improvement M3: CLI test global-state isolation and harness unit-test asymmetry



- Category: Maintainability

- Location: `tests/test_smoke_cli.py` (related to `tests/test_smoke_harness.py`)

- Reviewer judgment: `test_smoke_harness.py` uses an autouse fixture to protect global state, while `test_smoke_cli.py` calling `main()` to actually run scenarios lacks equivalent protection; if a scenario mutates the global random seed or theme, it pollutes later tests, causing order-dependent or intermittent failures. Suggests adding the same restoration fixture, or confirming the called scenarios have no global side effects.



**Cross-check conclusion: the asymmetry is real, but its nature is "potential" not "present", and the reviewer's description of the fixture is inaccurate.**



Verified item by item (read-only evidence):



1. **Asymmetry does exist**: `tests/test_smoke_cli.py` has **no fixtures at all** (not even non-autouse ones), yet it calls `main()` in three places. Two of them (`:167` tag/scenario-name mismatch, `:177` baseline directory missing) are in `cmd_run` / `cmd_compare`'s `return 2` early-exit branches, which **never execute a scenario**; only `:184` actually runs a scenario (`main(["run", "--scenario", "keymap_toggle", "--quiet", "--no-color"])`).

2. **The reviewer's fixture description is inaccurate**: `test_smoke_harness.py` has only **one** autouse fixture — `restore_fuzz_seed` (`:52`); `restore_theme` (`:61`) is **not** autouse, but a parametrized fixture explicitly requested on demand by two test cases (`test_note_registries_*`, `:136` / `:148`). The reviewer called both autouse.

3. **No evidence of current pollution**: the only scenario actually run is `keymap_toggle` (core.py), which switches keymaps twice then returns to `vsc` (self-restoring); the CLI passes no `--seed`, and `cmd_run` only calls `set_seed` when `args.seed is not None`, so the global seed is unchanged; the theme is validated by the harness's `invariant:theme_restored` and force-restored at `_run_one` teardown (`harness.py:445-453`). None of the three paths rely on test-side fixture fallback.

4. **The risk is potential**: if a new scenario is later added to this module that switches theme or calls `set_seed`, the missing isolation becomes a real order dependency; not fixing this round leaves the constraint verbal only.



**Disposition: logged for follow-up; per user instruction this round only logs, no change.** If fixed later, between the two paths the reviewer itself gave, **importing a fixture from another test module** (`from tests.test_smoke_harness import restore_fuzz_seed, restore_theme`) carries test-module coupling and duplicate-collection risk (the reviewer flagged this itself); safer is to lift both restoration fixtures into `tests/conftest.py` or a dedicated test-helper module, shared by both.



### 6.3 Three Numeric/Descriptive Deviations in the Review Itself (recorded as-is)



| Reviewer statement | Measured |
|---|---|
| "used autouse `restore_fuzz_seed` and `restore_theme` Fixtures" | Only `restore_fuzz_seed` is autouse; `restore_theme` is on-demand fixture (see 6.2 point 2) |
| "14 newly added scenario JSON baseline files" | vs master, measured **15** baseline files, all newly added (`A`), none modified (`git diff --name-status master...HEAD` count) |
| scenario total 89 → 104 | ✅ matches measured (+15: 14 expansion + 1 net from splitting the screensaver scenario) |



### 6.4 Status



| ID | Summary | Category | Status |
|---|---|---|---|
| M3 | `tests/test_smoke_cli.py` lacks global-state isolation, asymmetric with `test_smoke_harness.py` | Improvement | 👀 Logged for follow-up (2026-10-05; potential risk not present, 0 blockers, mergeable) |



### 6.5 Round Summary



| Round | Conclusion | Blocker / Improvement | Disposition |
|---|---|---|---|
| Round 1 (21:46:56) | ⛔ Failed | 1 blocker / 2 improvements | ✅ All fixed (`c7099d0` / `77475d8` / `6a95fd8`) |
| Round 2 (23:14:55) | ⚠️ No blockers, mergeable after optimization | 0 blockers / 1 improvement | 👀 Logged for follow-up (M3, see §6.2 safer fix suggestion) |
