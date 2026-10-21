# repo-audit-r2 · plan_e: closing the gate-bypassable weaknesses (local coverage fallback + smoke tests wired into CI)

- Wave: **wave-3** (serial, depends on wave-2 passing)

- Source dimension: 10 (gate rules)

- Status: **pending approval** (this stage changes no code and no tests)

---

## I. Inputs

- Master plan: [`overview.md`](overview.md) §五 dimension 10, §六 M-3 / M-4

- Current-state basis (measured directly by the lead agent):

  - `pyproject.toml:120-132`: `[tool.pytest.ini_options]` only has

    `testpaths` / `addopts = "-q"` / `filterwarnings`; the comment at lines 127-130 states plainly

    that "coverage is opt-in (`pytest --cov`) and the fail-under gate lives in the CI workflow,

    **not in addopts**"

  - `pyproject.toml:150-154`: `[tool.coverage.report]` also has **no** `fail_under`

    (comment explains: coverage.py applies `report.fail_under` to **every** `--cov` run,

    so partial runs would fail spuriously)

  - `.github/workflows/test.yml:82`: the CI command line explicitly carries

    `--cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75`

  - `.github/workflows/test.yml` checked line by line across all 125 lines: **no smoke job/step exists**

- Relationship to prior conclusions:

  - M-3 is **brand new** (no prior audit ever examined coverage's local fallback from the angle of "can the gate be bypassed")

  - M-4 is **brand new** (`2026-10-16-full-repo-audit.md` §二 dimension 10 only checked "all four gates green",

    not whether the gates themselves had coverage)

- Prerequisite: wave-2 (`plan_c` ∥ `plan_d`) accepted

  (at that point the architecture guards number **35 cases**; all gate commands in this plan are written against the 35 baseline)

## II. Exclusive file list (only these 3 files are changed)

1. `pyproject.toml`

2. `.github/workflows/test.yml`

3. `tests/test_gate_config.py` (**new** — see §五; rationale: the gate config itself must be regression-tested,

   otherwise the next time someone moves `--cov-fail-under` out of CI, no test will go red)

---

## III. Specific changes

### M-3 · `pyproject.toml` — local fallback for the coverage gate

**Current state** (verbatim as measured, `pyproject.toml:127-132`):

```toml

# NOTE: coverage is opt-in (`pytest --cov`) and the fail-under gate lives in the
# CI workflows, not in addopts.  A ``--cov-fail-under`` in addopts would fail
# every partial run (e.g. `pytest tests/test_config.py`, which covers a fraction
# of the package) even when all selected tests pass.
# Reproduce the CI gate locally:
#   python -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75

```

**Why this is a problem** (this is the core reasoning of the item and must be written out in full):

1. `python -m pytest tests/ -q` (the closing gate from `task-orchestration.md` §二 step 7,

   the "`pytest tests/` all pass" rule from `python-coding-style.md` §五 item 5,

   and the local habit command of the vast majority of developers) **triggers no coverage at all**;

2. Developer runs locally all-green → pushes to PR → the CI coverage gate goes red → this is the **only** barrier

   that can stop coverage regressions, and its feedback exists only remotely;

3. A weaker point still: `--cov-fail-under` is hung entirely on the **CI command-line string**

   (`test.yml:82`), not in any config file. Anyone editing the CI command line (changing params, tweaking the matrix,

   copy-pasting) could **silently drop** this gate, while nothing in `pyproject.toml` asserts

   that "the gate threshold is 75";

4. In other words: the gate threshold is **neither locally reproducible** (no config) nor **protected by regression tests**.

**Fix (two complementary parts)**:

**(a) Add `fail_under` to `[tool.coverage.report]` and make the "partial-run exemption" explicit**

Append to the `[tool.coverage.report]` section at `pyproject.toml:143-149`:

```toml

# The gate threshold lives HERE (not only on the CI command lines) so a local
# ``pytest tests --cov`` reproduces CI exactly and the value itself is
# regression-tested by tests/test_gate_config.py.  coverage.py applies
# fail_under to *every* ``--cov`` run, so a partial run must opt out with
# ``--cov-fail-under=0`` -- which is why ``--cov`` itself stays opt-in and is
# NOT in addopts (adding it there would tax every keystroke-speed test loop).
fail_under = 75

```

**(b) Update the "reproduce CI" command in the `[tool.pytest.ini_options]` comment to the new wording**

Replace the comment block at `pyproject.toml:127-132` with:

```toml

# Coverage is opt-in (``pytest --cov``) and stays OUT of addopts: a partial run
# must not pay for instrumentation.  The gate threshold itself is
# ``[tool.coverage.report] fail_under`` (single source of truth, asserted by
# tests/test_gate_config.py), so a bare ``--cov`` reproduces the CI gate.
# Reproduce the CI gate locally:
#   python -m pytest tests --cov=yate --cov-branch --cov-report=term-missing
#   python -m pytest tests/test_config.py --cov=yate --cov-fail-under=0   # partial run

```

> **Why not just stuff `--cov-fail-under=75` into `addopts`**: would that make

> `pytest tests/test_config.py` (without `--cov`) also try to apply the threshold? No —

> but it would make **any partial run that carries `--cov`** fail, which is exactly what the existing comment at lines 128-130

> explicitly seeks to avoid. `[tool.coverage.report] fail_under` plus the documented `--cov-fail-under=0`

> escape hatch is the only point that satisfies both "single source of truth" and "partial runs stay usable".

### M-4 · `.github/workflows/test.yml` — wire smoke tests into CI

**Current state** (measured, all 125 lines):

- job `test` (`:23-82`): Changelog gate + `pip install -e ".[dev]"` + full pytest;

- job `lint` (`:87-119`): pyright strict;

- **no** invocation of `tools.smoke_test` anywhere.

**Why this is a problem**: `tools/smoke_test` is the repo's only **Textual UI end-to-end verification surface**

(`tools/smoke_test/scenarios/` measured at 21 scenario modules, covering explorer / panes / diff /

find-replace / screensaver / terminal etc.). It is **outside** pytest's `testpaths`

(`pyproject.toml:121` = `["tests"]`) and **outside** any CI job — meaning

**all UI smoke scenarios never execute on CI**; regression can only rely on manually running locally

`.venv\Scripts\python.exe -m tools.smoke_test run`.

Multiple rounds of review such as `2026-10-12-full-review.md` rely on smoke tests as acceptance evidence, yet CI does not run them.

**Fix**: add an independent `smoke` job after the `test` job (do not cram it into the `test` job — smoke needs

real terminal dimensions and interaction timing; mixing it into the matrix would let the `test` job's `timeout-minutes: 15`

confuse the two classes of failure):

```yaml

  smoke:

    name: ui smoke (pilot, ${{ matrix.os }})

    runs-on: ${{ matrix.os }}

    timeout-minutes: 20

    strategy:

      fail-fast: false

      matrix:

        os: [ubuntu-latest, windows-latest]

    steps:

      - uses: actions/checkout@v4

        with:

          fetch-depth: 0





      - name: Set up Python

        uses: actions/setup-python@v5

        with:

          python-version: '3.12'

          cache: pip

          cache-dependency-path: pyproject.toml





      - name: Upgrade pip

        run: python -m pip install --upgrade pip





      - name: Install package and dependencies

        run: python -m pip install -e ".[dev]"





      - name: UI smoke scenarios

        # Not covered by pytest: tools/smoke_test is outside testpaths, so no
        # CI job exercised the Textual end-to-end scenarios at all.  Pilot
        # drives a headless app, so TERM is set for the Linux leg only.

        env:

          TERM: xterm-256color

          PYTHONDONTWRITEBYTECODE: '1'

        run: python -m tools.smoke_test run --json smoke-report.json --report smoke-report.txt





      - name: Upload smoke report

        if: always()

        uses: actions/upload-artifact@v4

        with:

          name: smoke-report-${{ matrix.os }}

          path: smoke-report.json

          if-no-files-found: warn

```

**Verified fact 1 (CLI args, measured in Phase 1, no need for the executor to re-confirm)**:

- `tools/smoke_test/cli.py:336` defines the subcommand `run`;

- `:339` `run` accepts `--coverage` (flag); among the common args `:66` is `--json PATH`,

  `:68` is `--report PATH` (both are **file paths**, there is **no** `--report-format` /

  `--out` option — the executor **must not** follow the common convention of other tools).

**Two facts for the executor to verify (this plan does not fabricate)**:

1. Whether the smoke scenarios' **baseline snapshots** (`tools/smoke_test/baselines/`, measured to exist) need

   regeneration as the scenario count changes. If the baseline is a fixed asset and platform-dependent (Windows and Linux render differently),

   then this job should specify the baseline directory per `matrix.os`, or **first wire in only the Linux leg**

   (narrow `matrix.os` to `[ubuntu-latest]` and note in a yml comment "Windows leg to be added after baselines are completed") —

   the executor must choose one of the two after measuring in Phase 1 and explain the trade-off in the report.

---

## IV. Alternatives and rejection reasons

| Alternative | Rejection reason |
|---|---|
| M-3 writes `--cov=yate --cov-branch --cov-fail-under=75` directly into `addopts` | `addopts` applies to **every** pytest invocation, including `pytest tests/test_config.py`. Once `--cov` is on, the threshold is necessarily applied to partial runs (coverage ~5%), so every local one-line change goes red — exactly the path the existing comment `:128-130` rejects, and it is the **only** explicitly argued alternative, so it must not be overturned. |
| M-3 only writes a line in `tests/README.md` saying "remember to add `--cov-fail-under=75` locally" | Documentation is not a gate. The spirit of `subagent-workflow.md` §四 "report only verifiable facts" is: the convention must land in an executable config, not rely on human memory. Documentation is already done in §三(b), but it is **supplementary**, not a replacement. |
| M-3 uses `[tool.coverage.report] fail_under = 75` but **does not change** the command line at `test.yml:82` | Explicitly passing `--cov-fail-under=75` on the command line will **override** the config value (same value, no conflict), but makes the "single source of truth" hollow — a reader who changes config but not the command line will be confused. The executor should **also** remove `--cov-fail-under=75` from `test.yml:82` so CI and local share one config source. |
| M-4 crams smoke into the `test` job after the pytest step | Smoke and unit tests run serially within the `test` job's `timeout-minutes: 15`, so the two failure signals contaminate each other; and the report-snapshot upload on smoke failure needs an independent `if: always()` step, which mixed in makes the `test` job's YAML hard to read. An independent job is the YAML equivalent of `subagent-workflow.md` §一 "file/responsibility exclusivity". |
| M-4 only wires smoke on the Linux leg (no matrix) | Allowed, but it must be **explicitly chosen in the plan** rather than taken as default. I wrote both options into §三's "fact 2 to be verified" and require the executor to decide after measuring the baseline — if the baseline is platform-independent, use the matrix (broader coverage); if platform-dependent, start with one leg and register a to-do. **Skipping the smoke wiring without a decision is not allowed**. |

---

## V. New test cases (detailed three elements)

### Case 1 — the gate threshold is a config fact and is regression-tested

- **File**: `tests/test_gate_config.py` (**new**)

- **Case name**: `test_coverage_fail_under_is_declared_in_pyproject`

- **Precondition / fixture**: `pathlib.Path` (repo root derived by walking up two levels from `__file__`,

  same shape as the `PROJECT` constant in `tests/test_architecture.py`)

- **arrange**: read `pyproject.toml` with `tomllib` (stdlib, 3.11+);

  take `tool.coverage.report.fail_under`

- **act**: read that value

- **assert**: `fail_under == 75` (same value as the CI threshold — if someone changes the threshold to 60 or deletes the key,

  this case immediately goes red)

**Case name**: `test_coverage_threshold_is_not_hardcoded_on_the_ci_command_line`

- **arrange**: read the full text of `.github/workflows/test.yml`

- **act**: search whether the `pytest` command line still carries `--cov-fail-under`

- **assert**: `--cov-fail-under` **does not appear** (the threshold is now carried at a single point by `pyproject.toml`;

  the CI command line no longer repeats it, guaranteeing "change one place, change everywhere")

**Case name**: `test_pytest_addopts_does_not_enable_coverage`

- **arrange**: read `[tool.pytest.ini_options].addopts`

- **act**: search whether it contains `--cov`

- **assert**: it **does not contain** `--cov` (protects the invariant decided in §三: coverage stays opt-in,

  partial runs are not instrumented — this is the most easily "casually optimized away" part of `plan_e` by later readers)

### Case 2 — smoke scenario-list completeness (regression protection for the gate surface)

- **Case name**: `test_smoke_scenarios_are_discovered_by_the_harness`

- **Precondition / fixture**: none (pure structural check, unrelated to the `__init__` of `tools/smoke_test/scenarios/`)

- **arrange**: enumerate `tools/smoke_test/scenarios/*.py` (excluding `_base.py`)

- **act**: for each, use `ast.parse` to find a module-level `SCENARIOS` assignment

- **assert**:

  1. every scenario module has a module-level `SCENARIOS` assignment (otherwise it will never run — this is

     the second silent-failure surface beyond "CI does not run smoke");

  2. the number of scenario modules is **≥ 21** (measured baseline: `findstr` measured `tools/smoke_test/scenarios/`

     as 21 modules; this lower bound prevents someone from accidentally deleting the whole directory without CI reporting it)

- **Reverse path**: assert that `tools/smoke_test/cli.py` exists and its module docstring is non-empty

  (the entry point called by the CI job must really exist, otherwise the command in yml is first exposed on CI)

### Case 3 — the smoke CI step exists (the most direct regression protection)

- **Case name**: `test_ci_workflow_runs_the_ui_smoke_suite`

- **arrange**: read the full text of `.github/workflows/test.yml`

- **act**: search whether it contains `tools.smoke_test`

- **assert**:

  1. hit (CI really calls smoke — this case is the "must not delete again" fuse for M-4);

  2. within 5 lines of context of the hit there is a `run:` key (confirming it is in a run step, not in a comment)

---

## VI. Verification plan

| Verification target | Command (PowerShell, repo root) | Pass criterion |
|---|---|---|
| Gate config regression | `.venv\Scripts\python.exe -m pytest tests/test_gate_config.py -q` | Exit code 0, all 5 cases green |
| New threshold locally reproducible | `.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term-missing` | Exit code 0, coverage ≥ 75% (this is the **executor's** gate command; not run during the planning stage) |
| Partial-run escape hatch works | `.venv\Scripts\python.exe -m pytest tests/test_config.py --cov=yate --cov-fail-under=0 -q` | Exit code 0 (proves the §三 partial-run escape hatch is real) |
| Partial run **without** escape hatch goes red (reductio) | `.venv\Scripts\python.exe -m pytest tests/test_config.py --cov=yate -q` | **expected non-zero exit code** (proves `fail_under` truly takes effect, not an empty config) |
| Smoke CLI arg check | `.venv\Scripts\python.exe -m tools.smoke_test --help` and `python -m tools.smoke_test run --help` | Exit code 0, output **verbatim consistent** with the args written in §三 yml |
| Smoke locally runnable (baseline fact check) | `.venv\Scripts\python.exe -m tools.smoke_test run --json probe.json --report probe.txt` | Exit code 0; if it fails due to baseline/environment, record the **real** failing scenario name and explain in the report |
| Whole-repo zero regression | `.venv\Scripts\python.exe -m pytest tests/ -q` | Exit code 0 |
| Zero type diagnostics | `.venv\Scripts\python.exe -m pyright tests/test_gate_config.py` | 0/0/0, exit code 0 |
| CI config syntax valid | `.venv\Scripts\python.exe -c "import pathlib,sys;p=pathlib.Path('.github/workflows/test.yml');print('present' if 'smoke:' in p.read_text(encoding='utf-8') else 'missing')"` | Output `present` |
| **yml syntax** (optional, needs yamllint) | Manually confirm on the PR page that the new job has no syntax errors | CI can start the new job |

## VII. Manual verification

1. **Smoke job first goes live on CI**: on the PR confirm that the `smoke` job appears on both

   ubuntu / windows legs and **really executes scenarios** (not a 0-scenario instant pass —

   if the report shows `scenarios: 0`, the scenario discovery is broken; go back to Case 2 to troubleshoot);

2. **Coverage threshold locally equivalent**: run §六's "new threshold locally reproducible" and

   "partial run without escape hatch goes red" locally, and backfill the **real exit codes and coverage percentages**

   of both into the master plan §五 dimension 10.

## VIII. Risks and rollback

| Risk | Probability | Mitigation |
|---|---|---|
| `fail_under` makes **developers' partial runs** (`pytest tests/x.py --cov`) suddenly red | Medium | §三(b) already gives the `--cov-fail-under=0` escape hatch in the `pyproject.toml` comment; Case 1's `test_pytest_addopts_does_not_enable_coverage` guarantees `--cov` never enters addopts, so **pure partial runs that do not carry `--cov` are unaffected** |
| Smoke fails on the Windows leg on CI due to baseline differences, blocking merge | Medium | §三's "fact 2 to be verified" already lists "first wire only the Linux leg" as an explicit option; the executor must decide after measuring — **not allowed to wire both legs first then delete the Windows leg due to failure** (that turns the gate into a decoration) |
| Smoke is slower on CI than locally (headless render timing) | Medium | Independent job's `timeout-minutes: 20` (higher than the `test` job's 15); `if: always()` uploads the report for easy diagnosis |
| After removing `--cov-fail-under` from `test.yml:82`, if `pyproject.toml`'s `fail_under` fails to take effect for some reason, the gate silently disappears | Low | §六's "partial run without escape hatch goes red (reductio)" is the **empirical refutation command** for this — it proves `fail_under` truly takes effect; Case 1 again locks the threshold at 75 |
| New `tests/test_gate_config.py` conflicts with existing test file naming/style | Low | Naming conforms to `python-coding-style.md` §4.7 (`test_<module>.py` means "gate config"); must `from __future__ import annotations` (verified repo-wide 0 missing, this file must not break the rule) |

**Rollback**: `git revert <commit>`.

- Roll back only M-3: `pyproject.toml`'s `fail_under` disappears → back to "threshold only on the CI command line",

  the gate **still works** (`test.yml:82` unchanged), no residue;

- Roll back only M-4: the `smoke` job disappears → back to "CI does not run smoke", no residue;

- **Note**: if you roll back only `pyproject.toml` but keep the `test.yml` change (removed the command-line `--cov-fail-under`),

  the coverage gate will **disappear completely** — this is the most dangerous intermediate state. Therefore §三's (a) and the

  `test.yml:82` change **must be in the same commit**, and the Case 1 tests in `tests/test_gate_config.py` are its fuse.

---

## IX. Execution log (plan-executor measured, 2026-10-18)

Workspace: worktree `ref/repo-audit-r2`; interpreter `.venv/Scripts/python.exe`

(measured Python 3.13.2 / textual 8.2.8 / rich 15.0.0 / platform Windows).

### 9.1 Phase 1 measured: smoke is runnable on this platform (exit code 0)

Command (§六 "smoke locally runnable"):

```text

.venv\Scripts\python.exe -m tools.smoke_test run --json probe.json --report probe.txt

```

Measured result (Windows local): `112/112 scenarios passed`, `1354/1354 checks (100%)`,

`105.33s total`, **exit code 0**.

### 9.2 Phase 1 decision: smoke job uses a **dual-platform matrix** (including the Windows leg)

Basis (measured, not inferred):

1. **The `run` subcommand reads no baseline at all**: `run` at `tools/smoke_test/cli.py:336-341` only calls

   `cmd_run`; the whole body (`:172-212`) has no `baselines.load_baseline` / `default_baseline_dir`

   call (only `baselines.jsonable` at `:108-109` is used to clean values for the `--json` report);

   only `compare` (`:257-322`) and `snapshot` (`:215-254`) touch baselines. Therefore the "baseline platform drift"

   feared in §三's "fact 2 to be verified" **does not hold for this job** — the feared failure surface

   does not exist on the `run` path.

2. **The real baseline directory path is `tools/smoke_test/smoke_baselines/`** (not the `tools/smoke_test/baselines/`

   written in §三), measured at 81 per-scenario JSONs; the baseline contract contains only checks

   (`tools/smoke_test/baselines.py:1-8` states "no absolute paths, no timing"),

   consumed only by `compare`.

3. **The Windows leg measured all-green locally** (9.1), so per §四's criterion "if baseline is platform-independent, use the matrix

   (broader coverage)" the two-leg matrix is chosen, **not** narrowed to a Linux-only leg.

### 9.3 Deviations from the plan text (measured basis)

| Deviation | Plan text | Measured | Disposition |
|---|---|---|---|
| Baseline directory name | §三 fact 2 to verify wrote `tools/smoke_test/baselines/` | Actually `tools/smoke_test/smoke_baselines/` (81 JSONs) | Documentation erratum, no impact on yml (`run` uses no baseline) |
| Scenario scale | §五 Case 2 asserts "scenario modules ≥ 21", basis wrote "findstr measured 21 modules" | `scenarios/*.py` totals 21 files = 19 scenario modules + `__init__.py` + `_base.py`; runtime scenario count is **112** | Lower bound changed per measurement to "scenario modules (excluding `_base.py` / `__init__.py`) ≥ 19", and the measured base is noted in the case comment |
| `--report` artifact suffix | §三 yml wrote `--report smoke-report.txt` | `cli.py:68-69` + `cli.py:83-92`: `--report PATH` exports an **independent HTML report**; measured `probe.txt` first line `<!DOCTYPE html>` | yml **kept as planned original** `smoke-report.txt` (no unilateral design change), escalated to the lead agent to decide whether to rename to `.html` |

### 9.4 Changes landed (file:line)

| File | Location | Change |
|---|---|---|
| `pyproject.toml` | `:127-132` → new 6 lines | `[tool.pytest.ini_options]` comment block replaced per §三(b): wording changed to "threshold is in `[tool.coverage.report] fail_under`", and the `--cov-fail-under=0` partial-run escape hatch is given |
| `pyproject.toml` | `:150-159` → new 8 lines | §三(a): added `fail_under = 75` + English comment; the original comment block "threshold deliberately placed on the CI command line" (contradicting the new wording) deleted, keeping the 2026-09-23 historical measured block |
| `.github/workflows/test.yml` | `:9` | The `--cov-fail-under=75` in the header "Reproduce locally" line removed (Case 2 asserts the string appears nowhere in the file) |
| `.github/workflows/test.yml` | `:75-84` | pytest step comment changed to "threshold not on command line, single source in pyproject", `run:` removes `--cov-fail-under=75` |
| `.github/workflows/test.yml` | `:86-135` | New `smoke` job added (§三 M-4 original, dual-platform matrix), placed between the `test` and `lint` jobs |
| `tests/test_gate_config.py` | new | §五's 5 cases |

### 9.5 Acceptance commands completed (measured exit codes)

| Command | Exit code | Result |
|---|---|---|
| `pytest tests/test_gate_config.py -q` | 0 | 5 passed (first round pyright reported 1 `reportUnnecessaryCast`, re-run after fix 0/0/0) |
| `pyright tests/test_gate_config.py` | 1 → 0 | Before fix `1 error` (`:55` redundant cast), after fix `0 errors, 0 warnings, 0 informations` |
| `python -m tools.smoke_test --help` | 0 | Subcommands `{run,snapshot,compare}` |
| `python -m tools.smoke_test run --help` | 0 | Verbatim contains `--json PATH` / `--report PATH`; **no** `--report-format` / `--out` |
| `python -c "... 'smoke:' in test.yml ..."` | 0 | Output `present` |

> Exit-code collection convention: cmd's `%ERRORLEVEL%` expands early during whole-line parsing (early records unreliable),

> switched to `cmd /v:on /c "... & echo !ERRORLEVEL!"` or directly taking the tool's returned `exitCode`.

> The smoke exit code 0 in 9.1 is corroborated by the harness's self-reported summary line `exit 0`, and still needs one re-run with a reliable convention (see 9.6).

### 9.6 Phase 1 coverage baseline (before changes, threshold still holds)

Command (prerequisite check convention specified by the lead agent):

```text

.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75

```

Measured: `2500 passed, 9 skipped in 604.64s`,

`Required test coverage of 75% reached. Total coverage: 91.99%`,

`TOTAL 15387 995 4940 465 92%`, **exit code 0**.

→ Threshold 75 **still holds** after other waves added code this round, with about 17 percentage points of margin;

**do not lower the threshold**.

### 9.7 Two empirical proofs of the partial-run escape hatch (sub-plan §六 rows 3 and 4)

| Command | Exit code | Key output |
|---|---|---|
| `pytest tests/test_config.py --cov=yate --cov-fail-under=0 -q` | 0 | `TOTAL ... 24%` (escape hatch works, partial run not wrongly killed by threshold) |
| `pytest tests/test_config.py --cov=yate -q` | **1** | `ERROR: Coverage failure: total of 24 is less than fail-under=75` / `FAIL Required test coverage of 75.0% not reached. Total coverage: 24.38%` |

→ The second row is the **empirical refutation** that "`[tool.coverage.report] fail_under` truly takes effect, not an empty config":

after removing `--cov-fail-under` from the CI command line, the gate did not disappear.

### 9.8 Smoke re-run (reliable exit-code convention)

Command: `.venv\Scripts\python.exe -m tools.smoke_test run --json probe.json --report probe.txt --quiet`

(same command as yml, only adding `--quiet` to compress logs; yml does not carry this argument)

Measured: harness summary `exit 0`, **process exit code 0**.

### 9.9 Full gate after changes (§六 row 2 "new threshold locally reproducible")

Command (**without** `--cov-fail-under`, threshold comes only from `[tool.coverage.report]`):

```text

.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term-missing

```

Measured: `2505 passed, 9 skipped in 546.40s`,

`Required test coverage of 75.0% reached. Total coverage: 91.98%`,

`TOTAL 15387 996 4940 466 92%`, **exit code 0**.

Case count rose from 2500 to 2505 (= the 5 newly added gate-config cases).

> This command's test selection is identical to §六 row 7 `pytest tests/ -q` (`testpaths = ["tests"]`),

> and all pass with exit code 0, so this single run also serves as the evidence for "whole-repo zero regression", avoiding a redundant

> uninstrumented full run (conclusions equivalent, saving one full-gate duration).

### 9.10 Closing status

- One-off probe artifacts `probe.json` / `probe.txt` deleted; the temporary output left mid-way at

  `.trae/probe_e_cov.txt` due to tool timeout also deleted.

- Workspace changes fall only within the exclusive list: `pyproject.toml`, `.github/workflows/test.yml`,

  `tests/test_gate_config.py` (new) + this document's execution log.

- Did not run `git add` / `commit` / `push`.
