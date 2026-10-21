# repo-audit-r2 review fixes plan (pr-review findings registry and fixes)

- Task: register the findings from the pr-review (2026-10-18) of the `ref/repo-audit-r2` branch and fix them

- Source review record: [`../reviews/2026-10-18-pr-review-ref-repo-audit-r2.md`](../reviews/2026-10-18-pr-review-ref-repo-audit-r2.md) (a P1 deliverable of this task, cross-linked with this document)

- Workspace: continue reusing the worktree `../yate-repo-audit-r2` (branch `ref/repo-audit-r2`, sandbox `.venv` already self-verified to point to this worktree); do not create a new one

- Routing criterion: changes spanning ≥3 files → follow the closed-loop process (task-orchestration §一.2)

## 一、Goals and Non-Goals

**Goals**

1. Register all 1 MAJOR + 5 MINOR findings from the pr-review as a read-only review record (R0);

2. Fix the 5 items (F1–F5) that can be verified locally in a closed loop, plus register the index supplement (F6).

**Non-Goals**

- Do not verify the GitHub Actions Linux leg in this round (no remote trigger permission); F4 is handled via a temporary downgrade + TODO registration;

- Do not sweep the 42 legacy historical paths in `.trae/` documents (existing ruling: migrate on next modification);

- Do not change other already-reviewed behaviors of `ref/repo-audit-r2` (trust gating / close_under / LSP, etc.).

## 二、Findings List (numbers consistent with the review record)

| ID | Severity | Location | Issue |

|---|---|---|---|

| F1 | MAJOR | `yate/app.py:262` | `poll_idle` accesses `self.screen` on an empty screen stack (teardown race) and raises `ScreenStackError`; under coverage instrumentation, 1–2 of 3 full runs failed each time (the failures were all pilot timing cases in unmodified files), while the full run without `--cov` passed |

| F2 | MINOR | `.trae/rules/task-orchestration.md` §二.7 | After `fail_under=75` became a single source of truth, local `--cov` runs must use `--cov-fail-under=0`; this convention is only written in a pyproject comment |

| F3 | MINOR | `.workflow/test.yml:69` | The comment still says `fail-under stays identical`, contradicting the new convention |

| F4 | MINOR | `.github/workflows/test.yml:91` | The newly added smoke job's `ubuntu-latest` leg has never been verified; a red light would block merges |

| F5 | MINOR | 3 newly added plan documents | Carry the local machine's real paths `d:\Programming\yate\...` (violates doc-conventions §五) |

| F6 | MINOR | `.trae/reviews/README.md` | 3 review records from 2026-10-18 are missing from the index |

## 三、Alternatives and Rejection Rationale

**F4 (smoke job Linux leg)**

- Option A (rejected): keep the two-leg hard gate. —— The first CI run could go red immediately, and the Linux leg cannot be reproduced locally, effectively deferring the verification cost until "after it blocks the merge".

- Option B (adopted): add `continue-on-error` to the `ubuntu-latest` leg, with a comment noting "provisional, remove after the first fully green CI round", and register "remove the downgrade" as a TODO (this plan §五).

- Option C (rejected): cut the Linux leg outright. —— Dual-platform coverage is one of the smoke job's founding goals; cutting a leg is irreversible.

**F1 (regression test shape)**

- Option A (adopted): directly construct `YateApp()` headless (without `run_test`) and call `poll_idle()` —— it has been verified that an unmounted instance has `_screen_stack == []`, `_idle` ready, and `interval=120`; today it raises directly, so the negative-path surface exists naturally; additionally add a live `run_test` path (`due` always true → `execute_action("toggle_screensaver")` exactly once) to prove the guard does not break normal scheduling.

- Option B (rejected): clear `_screen_stack` inside `run_test` to simulate the race. —— This interferes with the Textual message pump, is fragile, and does not match the real race shape.

## 四、Step-by-Step Implementation Plan (waves run serially, files within a wave are exclusive)

### P0 【Plan】 (this document)

- Input: review findings (table above) + verified facts (`app.py:247-265`, unmounted empty-stack probe, `execute_action(name: str) -> bool`)

- Output: this document → **await user approval**

### P1 【Registry】 lead agent personally: review record + README index

- Exclusive files: `.trae/reviews/2026-10-18-pr-review-ref-repo-audit-r2.md` (new), `.trae/reviews/README.md`

- Output: read-only facts document (1 MAJOR + 5 MINOR, including measured gate numbers and the 3-run failure table), cross-linked with this document; append 4 rows to the README table (3 existing 2026-10-18 records + this one)

- Acceptance: `Select-String -Path .trae/reviews/README.md -Pattern '2026-10-18'` hits ≥4; both documents cross-link correctly

### P2 【Execute·Wave 1】 subagent A: poll_idle guard + regression test

- Exclusive files: `yate/app.py`, `tests/test_app_idle.py` (new)

- Changes:

  - Add a guard statement to `poll_idle` after the `self._idle`/interval checks and before the `self.screen` access:

    ```python

    if not self.screen_stack:

        # Teardown race: the 1 s poll timer can fire after the last

        # screen is popped; there is nothing to inspect then.

        return

    ```

    (append one sentence to the docstring explaining this race and the measured failure shape under coverage instrumentation)

  - Create `tests/test_app_idle.py` (all-English comments, file header `# pyright: reportPrivateUsage=false`, obey `from __future__ import annotations`):

    1. `test_poll_idle_survives_an_empty_screen_stack`: construct `YateApp()` directly (no run_test), keep `app._idle` at default, call `app.poll_idle()` without raising; first `assert app._screen_stack == []` to lock the precondition, preventing the guard surface from drifting after a Textual upgrade;

    2. `test_poll_idle_still_toggles_when_due`: after mounting via `run_test`, monkeypatch `app._idle` with a double whose `due()` is always true, and `app.editor.execute_action` with a recorder; call `app.poll_idle()` and assert exactly one `"toggle_screensaver"`.

- Acceptance commands:

  - `.venv\Scripts\python.exe -m pyright yate/app.py tests/test_app_idle.py` → 0 diagnostics

  - `.venv\Scripts\python.exe -m pytest tests/test_app_idle.py -q` → 2 passed

  - Negative drill: temporarily revert the guard statement → case 1 must go red (`ScreenStackError`) → revert

  - `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q -k "ascii or comments"` → new file comments all ASCII

### P3 【Execute·Wave 1】 subagent B: CI comments and downgrade + document desensitization

- Exclusive files: `.github/workflows/test.yml`, `.workflow/test.yml`,

  `.trae/rules/task-orchestration.md`,

  `.trae/documents/repo-audit-r2-plans/repo-audit-r2-architecture-plan-d.md`,

  `.trae/documents/repo-audit-r2-plans/repo-audit-r2-doc-hygiene-plan-a.md`,

  `.trae/documents/repo-audit-r2-plans/overview.md`

- Changes (each old→new per this plan, not guessed from common sense):

  1. `.github/workflows/test.yml` smoke job matrix: add `continue-on-error: ${{ matrix.os == 'ubuntu-latest' }}` to the `ubuntu-latest` leg, with a comment noting "provisional: the Linux leg has never run; drop this once one CI round is green on both legs";

  2. `.workflow/test.yml:69` comment changed to `# --cov uses the [tool.coverage.*] config in pyproject; the threshold lives in [tool.coverage.report] fail_under`;

  3. `.trae/rules/task-orchestration.md` §二.7 gate sentence append a half-sentence: local (single-file/directory) coverage runs must add `--cov-fail-under=0`, otherwise they will be judged red by `[tool.coverage.report] fail_under`;

  4. `repo-audit-r2-architecture-plan-d.md`: `:126` quote changed to `<original worktree absolute path>\.venv\Scripts\python.exe`; `:135` example changed to `<worktree>\yate\...`; `:145` / `:238` / `:278` drill commands `cd d:\Programming\fake` changed to `cd ../<sibling-worktree>-fake` (repo-relative shape, pointing to no local drive letter);

  5. `repo-audit-r2-doc-hygiene-plan-a.md`: `:40` quote block and `:202` table "original content" column desensitized the same way to `<original worktree absolute path>\.venv\...` (keep the quantitative conclusions "107 chars / 62 chars" unchanged);

  6. `overview.md:133`: m-1 row's hit example changed to "local interpreter absolute path (desensitized)", no longer rewriting the path body.

- Acceptance commands:

  - `Select-String -Path <6 files> -Pattern '(?-i)[A-Za-z]:[\\/]+Programming'` → zero hits

  - `.venv\Scripts\python.exe -m pytest tests/test_architecture.py tests/test_gate_config.py -q` → 40 passed (`test_ci_workflow_runs_the_ui_smoke_suite` still green, proving the smoke call was not broken by the comment change; `test_coverage_threshold_is_not_hardcoded_on_the_ci_command_line` still green)

### P4 【Review】 lead agent closes out

- Lead agent re-runs all subagents' acceptance commands (only trust persisted results + independent re-check);

- Full gate: `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/`; `.venv\Scripts\python.exe -m pytest tests/ -q`; `.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-branch` (≥75)

- Smoke: `.venv\Scripts\python.exe -m tools.smoke_test run --skip-slow --quiet` → exit 0

- This document backfills real numbers and deviation records

### P5 【Wrap-up】 commit (commit only, do not push; message per git-commit-message.md)

| # | scope | content |

|---|---|---|

| 1 | `docs(reviews)` | review record + README index 4 rows |

| 2 | `fix(app)` | poll_idle empty-stack guard + `tests/test_app_idle.py` |

| 3 | `chore(ci)` | smoke ubuntu leg temporary downgrade + Gitee comment sync |

| 4 | `docs(rules)` | task-orchestration local coverage opt-out convention |

| 5 | `docs(audit)` | 3 plan documents local path desensitization |

## 五、Risk List and Rollback

| Risk | Mitigation | Rollback |

|---|---|---|

| `screen_stack` attribute semantics change with a Textual upgrade, guard fails | Case 1 explicitly `assert app._screen_stack == []` to lock the precondition; upgrade will go red here first | Revert the single guard statement in `app.py` |

| `continue-on-error` masks real Linux regressions | Comment states the temporariness and removal condition; P1 review record registers the TODO | Delete 1 line to restore the hard gate |

| Document desensitization breaks "evidence traceability" | Quantitative conclusions (char counts, line numbers) preserved, only the path body changed to a placeholder | git revert the corresponding commit |

| New test and pilot cases interfere with each other concurrently (subagent-workflow §三.3) | Case 1 is purely synchronous with no pilot; case 2 uses a separate run_test; if a full run fails occasionally, re-run to confirm before concluding | Delete the test file |

## 六、TODO Registry (out of scope for this round)

1. After the smoke job's two-leg first CI round is fully green, remove the ubuntu leg `continue-on-error` (F4 follow-up);

2. Migrate the 42 legacy historical paths in `.trae/` documents on next modification (existing ruling, unchanged).

## 七、Execution Record Backfill (2026-10-18, lead agent)

**Waves and deliverables**: P1 lead agent personally (review record + README index 4 rows); P2 subagent `wave-code`,

P3 subagent `wave-docs` ran in parallel (`acceptEdits`, exclusive non-overlapping files, both members reported normally with zero hangs);

P4 lead agent independent re-check + full gate; P5 committed in 5 separate commits.

**Acceptance re-check (lead agent re-ran, not citing members' self-reported numbers)**

| Item | Command | Measured |

|---|---|---|

| P2 pyright | `python -m pyright yate/app.py tests/test_app_idle.py` | `0 errors, 0 warnings, 0 informations`, exit 0 |

| P2 cases | `python -m pytest tests/test_app_idle.py -q` | 2 passed, exit 0 (negative drill member-verified: remove guard → case 1 red `ScreenStackError`, green again after revert) |

| P3 path scan | `Select-String … '(?-i)[A-Za-z]:[\\/]+Programming'` (6 files) | zero hits |

| P3 architecture + gate | `pytest tests/test_architecture.py tests/test_gate_config.py -q` | 40 passed, exit 0 |

| Full pyright | `python -m pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations`, exit 0 |

| Full pytest (no instrumentation) | `python -m pytest tests/ -q` | all green (35 progress dots to 100%), exit 0 |

| Coverage | `python -m pytest tests/ -q --cov=yate --cov-branch` | **exit 0, 92.01%, 0 failures** |

| Smoke | `python -m tools.smoke_test run --skip-slow --quiet` | 107/107 scenarios, 1304/1304 checks, exit 0 |

**F1 fix qualitative**: before the fix, under coverage instrumentation the full run failed 1–2 cases in 3/3 runs (see review record §二 F1 each time);

after the fix, the same-condition full run passed 1/1 with 0 failures. The causal relationship between root cause and guard holds within the locally observable surface

(CI still needs one round of observation, see TODO 1).

**Deviation records (none are design deviations)**

1. P2 member's first version used a lambda recorder triggering 3 pyright `reportUnknown*` cases; after switching to a named function with `name: str` annotation, they went to zero (required by pyright strict, consistent with python-coding-style);

2. P3 member dropped the command-line `-q` in the acceptance command (pyproject `addopts = "-q"` stacking into `-qq` would hide the summary line), confirmed 40 progress dots + exit code 0 first, then dropped it to get the `40 passed` summary line, result consistent;

3. Coverage total 92.00% → 92.01% (the new `tests/test_app_idle.py` adds no statements, fluctuation from line-number drift).
