# smoke-perf Plan: Fix Smoke Failures + Speed Up pytest / Smoke Tests

> Task source: 2026-10-20 CI (GitHub Actions / windows-latest / Python 3.12.10) smoke task exited 1,
>
> User request: "Fix the smoke failures, and check whether there are performance issues during pytest and smoke test execution, and whether test speed can be improved."
>
> Branch: `fix/smoke-perf`; worktree: `../yate-smoke-perf` (the sandbox `.venv` was rebuilt inside the worktree and self-verified:
>
> `.venv\Scripts\python.exe -c "import yate; print(yate.__file__)"` → points to the worktree).
>
> Local measured environment: Windows, 8 logical cores, `Python 3.13.2` (system interpreter), textual 8.2.8, rich 15.0.0.
> CI environment is Python 3.12.10 / windows-latest (4 vCPU); the difference only affects absolute seconds, not relative gains.

## I. Goals and Non-Goals

### Goals

1. **Fix the CI smoke failures**: the 6 stale assertions in `vim_registers_text_objects`, restoring 112/112 and 1354/1354.

2. **Provide measured performance conclusions**: the time composition, hot spots, and optimizable boundaries of pytest and smoke tests respectively.

3. **Implement two speedups**: pytest parallelism + tighter Textual wait granularity; smoke test process-level sharding (`--jobs`).

4. All closing gates green: pyright strict with zero diagnostics, pytest all green, coverage ≥ 75, 35 architecture guards, smoke 112/112.

### Non-Goals (not done this time, logged as separate follow-up tasks)

- **Do not rewrite the rendering approach of `MarkdownDocScreen`** (see §II.3 Hot Spot 1): it is the inherent form of the Textual `Markdown` component where one block is one widget; reworking it is a product-level refactor whose risk does not match this task.

- **Do not adjust the column semantics of line-wise paste** (see §III.1 Option A2): this is a product behavior change that requires prior review aligned with vim conventions.

- Do not reduce any number of checks, do not relax any assertions, do not introduce `--skip-slow`-style "run fewer tests" speedups.

## II. Investigation Facts (all measured, with evidence)

### II.1 Root Cause of Smoke Failure: Scenario Assertions Stale Since `148fa4a`

| Fact | Evidence |
|---|---|
| Failing scenario source | `tools/smoke_test/scenarios/vim_advanced.py:142-238` |
| Failing assertion | same file `:183` (`paste_cursor_row` expects 3), `:188` (`line_start` expects (3,0)) |
| Product change | `148fa4a fix(editor-core): close the w-a review findings`: line-wise paste cursor changed from "one line after the block + `move_line_end`/`move_left`" to "**last pasted line**, column taken as `len(line)-1`" — `yate/editor_core/buffer.py:1061-1066` |
| New contract pinned by unit tests | `tests/test_editor_core.py:1141-1148` (expects `(2, 2)`), `:1151-1158` (expects `(3, 0)`), `:1161-1168` (count paste consecutive) |
| Reproduction | `.venv\Scripts\python.exe -m tools.smoke_test run --scenario vim_registers_text_objects --no-color` → exit 1, same 6 failures, 1.18s |

**Causal chain**: `"ayy` stores "alpha beta\n" → `j` to (1,0) → `"ap` line-wise paste inserted after row 2,

cursor lands on **pasted row** row 2 (old behavior landed on row 3) → `paste_cursor_row` / `line_start` fail →

subsequent `daw` (after line 188) acts on row 2 "alpha beta" instead of row 3 "epsilon zeta" →

`daw_line`/`daw_register` fail → `3dd` deletes three rows starting from row 2 → `dd_lines`/`dd_register` fail.

The 6 failures form **one causal chain**, not 6 independent defects.

### II.2 pytest Baseline

| Scope (full `tests/`) | Measured wall time | Notes |
|---|---|---|
| Serial (current) | **308.04s** | all green |
| Serial + `textual._wait.SLEEP_GRANULARITY = 0.001` | **264.43s** (−14.1%) | all green |
| Granularity + `-n 4` (pytest-xdist) | **95.08s** (3.24×) | all green |
| Granularity + `-n 4` + `--cov=yate --cov-branch` | **192.49s**, TOTAL 91.98% (gate 75 passed) | 1 flake (see below) |

- **Principle of granularity benefit**: `textual/_wait.py::wait_for_idle` always does `await sleep(SLEEP_GRANULARITY)` each time, with a default of `0.02` (actually ~15–31ms on Windows). `Pilot._press_keys` / `pilot.pause()` go through it every time, accumulating thousands of times across the full suite. The smoke side already did this (`tools/smoke_test/harness.py:40-62`), but **the pytest side `tests/conftest.py` has not to this day** — this is the cheapest gain in this task.

- **Principle of parallelism benefit**: serial pytest uses only one core; xdist with 4 workers is near-linear on 8 cores (CI 4 vCPU).

- **Coverage compatible with xdist**: measured coverage still aggregates to 91.98% under 4 workers, and `--cov-fail-under` logic works normally.

- **Discovered flake (must be fixed together)**:
  `tests/test_manual.py::test_dismiss_within_debounce_window_leaves_no_pending_timer`
  failed once under `-n 4` + coverage load, the assertion was `assert calls == []`, actual `['exit']`.
  Mechanism: this test asserts "the debounce callback after cancel never fires within 0.12s", but under high load `escape` → pop stack →
  `on_unmount` cancel this path itself may exceed 0.12s, the timer fires first (at which point the screen is still mounted,
  the `is_mounted` guard lets it through) → this is a **test's implicit assumption about timing**, not a product defect.
  The repo already has a deterministic-writing precedent: `tests/test_app_render.py:274` / `:329`
  `monkeypatch.setattr(screen, "_SEARCH_DEBOUNCE_S", 30.0)`.

- Slow test distribution: fastest/slowest individual tests take 1–5s each (`tests/test_app_manual.py::test_manual_search_step_lands_on_exact_rendered_row` 5.3s),
  with no single extremely slow test, indicating total time is **per-test amortized** wait overhead — granularity + parallelism is exactly the right remedy.

### II.3 Smoke Baseline

Full single process: **150.76s** wall clock / `148.06s` (sum of 112 scenarios), 111/112 passed (i.e., the failure in §II.1).

The slowest 18 scenarios total 90.76s (61%), top four:

| Scenario | Time | Share |
|---|---|---|
| `manual_changelog_modals` | 30.05s | 20.3% |
| `view_manual_command` | 21.44s | 14.5% |
| `stress_key_fuzz` | 7.93s | 5.4% |
| `stress_rapid_toggles` | 4.55s | 3.1% |

**Hot Spot 1 (a real performance problem, product side)**: the `markdown-doc` overlay.

Probe measurement (`_probe_manual.py`, deleted after verification):

```

base: Screen widgets=21

manual open press+pause: 11.010s  MarkdownDocScreen widgets=1788

manual close:             2.043s

changelog open:           3.473s  MarkdownDocScreen widgets=3733

changelog close:          8.440s

```

`cProfile` (`manual_changelog_modals`, 67.5s sampling) hot spots all fall in Textual styling/layout:
`textual/css/stylesheet.py:470(apply)` 26274 calls totaling 23.3s, `widget.py:1736(_get_box_model)` 16.5s,
`_resolve.py:218(resolve_box_models)` 17.4s. That is: **the `Markdown` component uses one block per widget**
(manual 1788 / changelog 3733) → every mount/unmount re-runs CSS matching and box-model resolution for thousands of widgets.

This is a **real, user-perceptible product performance problem** (opening the manual takes ~11s), but in this task it is only logged as a hot spot;
the rework plan is established separately (Non-Goal 1). The test side can only work around it via parallelism: a single scenario at 30s is the **lower bound** after parallelism.

**Hot Spot 2 (not a hot spot, excluded)**: `snapshot_svg` screenshot 6ms; with `--svg` off, clearing `svg_rows` is just
discarded afterwards (`tools/smoke_test/harness.py:443-444`); screenshot overhead is negligible and not an optimization target.

**Measured sharding speedup** (`_probe_shard.py`, 40 slowest scenarios sharded into 4 groups by LPT and run concurrently):

```

scenarios=40 groups=4 serial_sum=113.0s wall=37.0s speedup=3.06x

```

That is, 4-way concurrency is near-linear on an 8-core machine; 4-way concurrency also holds on CI's 4 vCPU (scenario processes are independent of each other,
with no shared mutable state: the `_apps` module-level list, the monkeypatch of `track_coverage()`, and the `theme` singleton are all in-process).

## III. Alternative Options and Rejection Rationale

### III.1 Smoke Failure: Fix Scenario vs Change Product

| Option | Content | Decision |
|---|---|---|
| **A1 (adopted)** | Only align the scenario expectations with the **already-pinned contract** after `148fa4a`: `paste_cursor_row` 3→2, `line_start` (3,0)→(2,0), and add a `j` before `daw` to move the cursor back to row 3, keeping the `daw` / `3dd` assertion semantics unchanged | Adopted. Changes 1 file, semantics unchanged, zero product risk |
| A2 (rejected) | Also align line-wise paste column position with vim (vim `do_put` line-wise lands at the "**first non-empty column** of the last pasted row"; current implementation is `len(line)-1`, e.g. (2,9)) | Rejected: this is a **product behavior change** that requires synchronously changing the 3 unit tests just pinned by review (`tests/test_editor_core.py:1141-1158`); the benefit (column-position consistency) is unrelated to this task, logged as a to-do |
| A3 (rejected) | Revert the paste landing point of product commit `148fa4a` | Rejected: that commit is a review conclusion; reverting would reintroduce the inconsistency of "cursor lands one row after the block" |

### III.2 pytest Speedup

| Option | Decision |
|---|---|
| **B1 (adopted) tighten `SLEEP_GRANULARITY`** (one-time conftest setting) | Adopted: −14.1%, zero behavior change, same source as the existing smoke-side practice |
| **B2 (adopted) pytest-xdist `-n auto`** | Adopted: 3.24×, coverage gate verified harmless; cost is a new dev dependency + need to fix 1 timing flake |
| B3 (rejected) prune/merge tests, `--skip-slow` | Rejected: weakens coverage, violates the user's original intent of "improve test speed" |
| B4 (rejected) aggressive grouping beyond `--dist loadfile`, tweaks like `-p no:cacheprovider` | Rejected: benefit < 5%, `loadfile` kept as an implementation-phase comparison item |
| B5 (rejected) only do CI-side cache (pip cache already exists) | Rejected: cannot solve the per-test wait overhead |

### III.3 Smoke Speedup

| Option | Decision |
|---|---|
| **C1 (adopted) process-level sharding `--jobs N`** | Adopted: measured 3.06×; `--jobs 1` keeps the current behavior as default, zero behavior change |
| C2 (rejected) split CI matrix into 4 jobs each running a `--scenario` subset | Rejected: coverage / total check count / report aggregation all need manual stitching across jobs, and 4 jobs each install dependencies once; net benefit lower than C1 |
| C3 (rejected) optimize the manual overlay (Hot Spot 1) | Rejected this time: it is a product refactor, established as a separate plan; after parallelism it is only the 30s parallel lower bound |
| C4 (rejected) turn off `snapshot_svg` | Rejected: measured 6ms, and asserting "rendered row" is one of the smoke test's values |
| C5 (rejected) only increase `--timeout` / reuse a single App to run multiple scenarios | Rejected: App reuse would break scenario isolation (invariant scanning depends on "a new App per scenario"), benefit uncertain |

## IV. Step-by-Step Implementation Plan

Execution waves: **W1 → W2 (2a, 2b in parallel) → W2c → W3 → W4**.

Each step's output is committed separately (in `git-commit-message.md` format), not pushed.

### W1 (serial) Fix smoke failure

- **Input**: §II.1 causal chain.

- **Changed file**: `tools/smoke_test/scenarios/vim_advanced.py` (only `_vim_registers_text_objects`).

- **Action**:

  1. `paste_cursor_row` expected `3` → `2`, comment changed to "cursor lands on the last pasted row" (referencing the `buffer.py` contract).

  2. `line_start` expected `(3, 0)` → `(2, 0)`.

  3. Before `daw`, add `await pilot.press("j")` + `await pilot.pause()` to move the cursor to row 3
     `epsilon zeta`, so that the subsequent `daw_line` / `daw_register` / `3dd` three assertions **hold as-is**.

- **Output**: that scenario 38/38 passes.

- **Acceptance command**:

  ```powershell

  .venv\Scripts\python.exe -m tools.smoke_test run --scenario vim_registers_text_objects --no-color

  .venv\Scripts\python.exe -m pytest tests/test_editor_core.py -q



  ```

Both exit 0.

### W2a (parallel with W2b) pytest wait granularity

- **Changed file**: `tests/conftest.py`.

- **Action**: at conftest import time, lower `textual._wait.SLEEP_GRANULARITY` to `0.001`,
  written homomorphically with `tools/smoke_test/harness.py:40-62` (same try/ImportError fallback + docstring
  explaining the mechanism and measured benefit of "fixed sleep per key"); comments all in English ASCII (architecture guard 33).

- **Acceptance command**:

  ```powershell

.venv\Scripts\python.exe -m pytest tests/ -q

  ```

exit 0, and `pytest-base.txt` (308.04s) compared to the new record should show a ≥ 10% drop.

### W2b (parallel with W2a) timing flake hardening + xdist dependency

- **Changed files**: `tests/test_manual.py`, `pyproject.toml`.

- **Action**:

  1. `test_dismiss_within_debounce_window_leaves_no_pending_timer`: inside `run_test`
     `monkeypatch.setattr(screen, "_SEARCH_DEBOUNCE_S", 30.0)` (following the
     precedent of `tests/test_app_render.py:274`), change the ending
     `await pilot.pause(MarkdownDocScreen._SEARCH_DEBOUNCE_S * 5)` to a fixed small pause
     (the timer can no longer fire; "no longer fires after cancel" is directly proven by `_search_timer is None` +
     `calls == []`).

  2. `pyproject.toml` `[project.optional-dependencies].dev` add `pytest-xdist>=3.6`.

- **Acceptance command**:

  ```powershell

.venv\Scripts\python.exe -m pytest tests/test_manual.py -q

  .venv\Scripts\python.exe -m pytest tests/ -q -n 4 --cov=yate --cov-branch

  ```

The latter exits 0, TOTAL ≥ 75% (expected ~92%); no flake for 3 consecutive runs.

### W2c (serial, after W2a/W2b) pytest commands for the two CI pipelines

- **Changed files**: `.github/workflows/test.yml`, `.workflow/test.yml`.

- **Action**: append `-n auto` to the pytest command (`auto` degrades to 1 on single-core runners, safe).
  During implementation compare the time/stability of `--dist load` and `--dist loadfile`, and hard-code the better one.
  Note that `tests/test_gate_config.py::test_coverage_threshold_is_not_hardcoded_on_the_ci_command_line`
  forbids `--cov-fail-under` on the command line — this step does not introduce it.

- **Acceptance command**:

  ```powershell

.venv\Scripts\python.exe -m pytest tests/test_gate_config.py -q

  ```

exit 0.

### W3 (serial) smoke `--jobs` process sharding

- **Changed files**: `tools/smoke_test/harness.py`, `tools/smoke_test/cli.py`,
  `tests/test_smoke_harness.py`, `tests/test_smoke_cli.py`, `.github/workflows/test.yml`.

- **Action**:

  1. `harness.py`: add a module-level worker function `run_shard(names, tmp_root, svg, invariants, timeout)`
     (**only pass scenario names**; the worker internally calls `select_scenarios` to look up the table; because Windows `spawn` cannot pass
     closures like `RunOptions.progress`), returning `list[ScenarioResult]` + that process's command/action counts;
     add `run_scenarios_parallel(...)` using `concurrent.futures.ProcessPoolExecutor`
     to balance shards by LPT (heavy scenarios fill the emptiest shard first), with results placed back in `selected` order.

  2. `Coverage` add `merge(other)`, the parent process aggregates child-process counts; `note_registries` is completed inside the worker.

  3. `cli.py`: the `run` subcommand adds `--jobs N` (default 1 = existing serial path; `snapshot` / `compare`
     are not parallelized this round); the progress callback is driven by the parent process when results are collected. If a worker throws,
     degrade to serial re-run of that shard and report truthfully (must not silently swallow exceptions, `python-coding-style.md` §4.5).

  4. `.github/workflows/test.yml` smoke step adds `--jobs 4`.

  5. Add/extend unit tests: determinism of the sharding function (same input, same shards), `--jobs 1` equivalent to serial,
     and `--jobs 2` having the same check count as serial.

- **Output**: under `--jobs 4`, total smoke time drops from 150.8s to ≤ 60s (estimated 45–55s; the lower bound is set by the 30.05s
  `manual_changelog_modals`).

- **Acceptance command**:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_smoke_harness.py tests/test_smoke_cli.py -q

.venv\Scripts\python.exe -m tools.smoke_test run --no-color --quiet --json smoke-j1.json

  .venv\Scripts\python.exe -m tools.smoke_test run --no-color --quiet --json smoke-j4.json --jobs 4

  ```

Both runs 112/112, 1354/1354; the two JSON `totals` are completely identical; `--jobs 4` wall clock is significantly lower.

### W4 (serial) Closing gates and documentation backfill

- Commands (run by the main agent personally, all exit 0):

  ```powershell

  .venv\Scripts\python.exe -m pyright yate/ tests/ tools/ pack/

  .venv\Scripts\python.exe -m pytest tests/ -q

  .venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov-branch

  .venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

  .venv\Scripts\python.exe -m tools.smoke_test run --no-color --jobs 4

  ```

- Backfill this file: real before/after seconds table, deviation records (e.g., `--dist` value, final `--jobs` value, flake fix details).

- Clean up temporary probes (`_probe_*.py`, `_speedplug.py`, `pytest-base.txt`, `smoke-base.json`, etc. must not be committed).

## V. Risks and Rollback

| Risk | Impact | Mitigation |
|---|---|---|
| Textual timing test flake under xdist | Occasional CI red | W2b fixes the 1 already-located one first; W2 acceptance requires 3 consecutive `-n 4 + cov` all green; if still unstable, fall back to `--dist loadfile` or CI serial on Windows only, parallel on Ubuntu |
| Cross-process serialization failure of `--jobs` (Check payload not picklable) | Smoke crash | Only pass scenario names; `ProcessPoolExecutor` degrades to serial on exception and reports explicitly; unit test covers `--jobs 2` |
| Windows `spawn` recursive re-entry | Child processes spawn infinitely | `tools/smoke_test/__main__.py` already has the `if __name__ == "__main__"` guard (`:7-8`); the worker function is module-level |
| Coverage statistics lost in child processes | Gate numbers distorted | Coverage statistics only on the pytest side; smoke's `Coverage` is `merge`d after the worker returns it, with added unit tests |
| Local Python 3.13.2 vs CI 3.12.10 difference | Different absolute seconds | Conclusions use only relative multiples; W4 uses command exit code as the sole criterion |
| Any step deviates from this plan | Design drift | Deviation must be explicitly recorded in this file with measured evidence (`plan-before-execute.md` §II.4) |

Rollback: each wave is committed separately; if a problem occurs, `git revert <that wave's sha>`; `--jobs` defaults to 1 and pytest `-n` can be removed —
both speedups are **optional parameters**, and rollback does not affect functional correctness.

## VI. Structure Diagrams

### 6.1 pytest Speedup Chain

```mermaid

flowchart LR

    A["pytest 收集 tests/"] --> B["conftest: SLEEP_GRANULARITY=0.001<br/>（等待粒度，-14%）"]

    B --> C{"-n N ?"}

    C -->|"-n 1"| D["单 worker 串行"]

    C -->|"-n auto / 4"| E["xdist 分发到 N worker<br/>（近线性 3.24x）"]

    D --> F["coverage 汇总"]

    E --> F

    F --> G{"TOTAL >= 75% ?"}

    G -->|是| H["gate 通过"]

    G -->|否| I["gate 失败"]

```

### 6.2 Smoke Sharding Data Flow (`--jobs N`)

```mermaid

flowchart TD

    CLI["cli.cmd_run(--jobs N)"] --> SEL["select_scenarios（全量 112）"]

    SEL --> PLAN["LPT 分片：按历史耗时均衡到 N 片"]

    PLAN --> POOL["ProcessPoolExecutor(N)"]

    POOL --> W1["worker 1：run_shard(names, tmp, ...)"]

    POOL --> W2["worker 2：run_shard(...)"]

    POOL --> WN["worker N：run_shard(...)"]

    W1 --> MERGE["父进程按 selected 顺序归位"]

    W2 --> MERGE

    WN --> MERGE

    MERGE --> COV["Coverage.merge(子进程计数)"]

    MERGE --> REP["Reporter：表格 / JSON / HTML"]

```

## VII. Acceptance Criteria (Summary)

| Item | Criterion |
|---|---|
| Smoke function | `run` 112/112 scenarios, 1354/1354 checks, exit 0 (single process consistent with `--jobs 4`) |
| pytest | `pytest tests/ -q` exit 0; `--cov=yate --cov-branch` TOTAL ≥ 75% |
| pyright | `pyright yate/ tests/ tools/ pack/` 0 diagnostics |
| Architecture guards | `pytest tests/test_architecture.py -q` 35 passed |
| Speedup (pytest) | serial 308.04s → granularity 264.43s → granularity+`-n 4` 95.08s |
| Speedup (smoke) | 15x.xx s single process → `--jobs 4` target ≤ 60s (filled in from W3 measurement) |
| Coverage | Number of checks and scenarios **must not decrease** (1354 / 112) |

## VIII. Implementation Results and Deviation Records (backfilled 2026-10-20)

### 8.1 Final Gate State (run by the main agent personally, commands and exit codes)

| Gate | Command | Result |
|---|---|---|
| pyright strict | `.venv\Scripts\python.exe -m pyright` | `0 errors, 0 warnings, 0 informations`, exit 0 |
| Full pytest (parallel) | `pytest tests/ -q -n auto` | **69.64s** (also measured 86.76s), `2666 passed, 9 skipped`, exit 0 |
| Coverage (parallel) | `pytest tests/ --cov=yate --cov-branch -n auto` | **142.21–155.86s** (three consecutive greens), TOTAL **92%** (gate 75), exit 0 |
| Coverage (serial reference) | `pytest tests/ --cov=yate --cov-branch` | **402.86s**, `2666 passed, 9 skipped`, **identical item-by-item** to parallel |
| Architecture + gate guards | `pytest tests/test_architecture.py tests/test_gate_config.py -q` | **41 passed** (36 + 5), exit 0 |
| Smoke (parallel) | `tools.smoke_test run --jobs 4` | **39.30–47.55s** (re-tested 42.80s three times), 112/112, 1354/1354, exit 0 |
| Smoke (serial reference) | `tools.smoke_test run` | **121.06 / 123.86s**, 112/112, 1354/1354, exit 0 |

### 8.2 Before/After Speedup (real seconds)

| Scope | Before | After | Multiple |
|---|---|---|---|
| pytest no coverage, serial → `-n auto` (8 cores local) | 308.04s | **69.64–86.76s** | 3.5–4.4x |
| pytest with coverage, serial → `-n auto` | **401.99 / 402.86s** | **142.21–155.86s** | 2.6–2.8x |
| smoke serial → `--jobs 4` | 121.06 / 123.86s | **39.30–47.55s** (re-tested 42.80s) | 2.6–3.1x |
| smoke `--jobs 4` (first test, before fixing the fallback path) | — | 47.74s | 2.54x |

The wall-clock lower bound of smoke after parallelism is determined by the longest single scenario: `manual_changelog_modals` alone takes 31.5s
(a product-side widget explosion hot spot, see §II.3), which parallelism can no longer compress.

### 8.3 Deviation Records (relative to the §IV original plan)

1. **Sharding strategy changed to "one scenario per task"** (original plan: static LPT sharding).
   Measured static round-robin 4 shards at 65.84s, with the slow shard becoming the wall clock; changed to submit each scenario individually to
   `ProcessPoolExecutor`, and after the pool self-balances it dropped to 47.74s (re-tested 39.30s). `plan_shards()`
   was deleted accordingly, and `run_shard()` is kept as the worker entry point (its parameter is still "a sequence of scenario names").

2. **`Check` gained an `ok_override` field** (not foreseen in the original plan).
   The first 4-process measurement reported `TypeError: cannot pickle 'weakref.ReferenceType' object`,
   traced to two checks in `diff_three_way_merge` that used the `DiffPane` widget directly as payload;
   Textual widgets hold weakrefs and cannot cross processes. Handling: before the worker returns, downgrade the unpicklable
   payload to `repr`, and **freeze the judgment first** — the reprs of two widgets may be identical,
   and without freezing a red check would turn green. Unit tests see `tests/test_smoke_harness.py` (3 new).

3. **Worker failure fallback switched to an independent temp directory** (not foreseen in the original plan).
   In the first batch of measurements the fallback path reused the same `tmp_root`, causing three scenarios to hit `FileExistsError`
   (they use bare `mkdir()` to build fixtures), and made `vim_modal_editing` read the previous round's
   `saved` content and produce a false failure `hellosaved`. Changed to `tmp_root / "retry"`.

4. **Parallelism exposed a second timing flake**: `tests/test_app_panes.py::test_split_independent_cursors_and_navigation`
   failed once under `-n auto + --cov` (`assert (0, 0) == (1, 0)`): after `sp` the new pane
   had not yet gained focus, and `j` landed on the old pane. Per this task's discipline (flakes must be fixed in the test), added
   `wait_until(pilot, lambda: app.focused is panes.active_view)`.

5. **Parallelism exposed a third flake**: `tests/test_shell.py::test_run_shell_timeout_kills_the_grandchild_process`
   failed once on the second re-run under `-n auto + --cov`. That test asserts the entire `run_shell`
   returns within 3s; under parallel load, two interpreter startups + process-tree kills can exceed 3s. Changed to a 10s budget
   (the parked grandchild process sleeps 20s, and any budget <20s still catches historical regressions), with the liveness polling window 2s→5s.
   Subsequently two consecutive `-n auto + --cov` runs were all green (113.82s / 103.96s).

6. **Rules and subagent commands synchronized** (user-added requirement): `task-orchestration.md` §II.7 closing gates,
   `python-coding-style.md` §4.7/§V, `architecture-boundaries.md` §V,
   `misc-rules.md` §II, `code-review-expert.md` verification commands all changed to the parallel scope
   (`pytest -n auto` / `smoke_test run --jobs 4`), and added wording forbidding assertions that depend on real sleep durations.

7. **Two front-end CIs synchronized**: `.github/workflows/test.yml` pytest step adds `-n auto`,
   smoke step adds `--jobs 4`; `.workflow/test.yml` (Gitee) pytest step adds `-n auto`.
   `-n auto` automatically degrades to 1 on single-core runners and will not slow down low-spec machines.

### 8.4 Review Remediation (first round code-review-expert)

Review conclusion BLOCKED: 3 of 6 full parallel runs were red. Disposition item by item:

| Review item | severity | Disposition |
|---|---|---|
| `test_vim_keymap::test_yf_yanks_through_the_found_char` reads `"hi"` written by another worker | blocker | `tests/conftest.py` adds an autouse `isolated_os_clipboard`: under xdist, replace `pyperclip.copy/paste` with an in-process dict; serial still uses the real backend, and `tests/test_clipboard.py` monkeypatches pyperclip itself so it is unaffected |
| `test_shell::test_run_shell_timeout_kills_the_grandchild_process` liveness probing | blocker | Split into two: the real process only asserts "returns within 15s after a 5s timeout" + "the grandchild process did start" (a historical bug would block 20s, budget still <20s); "kill the whole tree with `taskkill /F /T`" becomes a deterministic test asserted via spy (`_kill_tree`). The original `_pid_alive` / ctypes probes are removed |
| `test_panes::test_split_close_restores_scroll_for_focus_and_inactive_leaves` (`:550`) | blocker | The two `scroll_row == saved` assertions changed to first `wait_until(pilot, ...)` poll, then keep the original assertion |
| Fallback re-run has no `try` protection; a second failure loses all results | warning | The fallback branch is wrapped in `try/except`: on another failure, synthesize a `ScenarioResult(error=...)` (with tags) per scenario, and already-completed results are returned as usual |
| Review measured `--jobs` with no benefit (128s → 150s) | warning | Re-assessed as measurement overlap: on an idle machine, sequential measurement `--jobs 1` **123.86s** vs `--jobs 4` **47.55s** (2.6×). CI uses the actual run as the basis |
| `progress` text has mismatched semantics under parallelism | minor | Keep the existing text (the callback means "this scenario completed", and total progress is still monotonically increasing); logged as a to-do |
| `--jobs` validation order / help text / `except Exception` basis | minor | Move validation tightening before filtering; help notes "only for `run`"; `_picklable_payload` docstring states pickle only raises `Exception` |
| Rules record 35 vs measured 36 | info | Already stale; not touched this time (the change would involve the §VI item-by-item comparison table) |

After remediation, the gates (all exit 0): `-n auto + --cov` three consecutive greens (155.86 / 143.89 / 142.21s,
2666 passed); serial `--cov` **402.86s** also `2666 passed` (serial and parallel scopes consistent);
`pytest -n auto` 69.64s; architecture + gate guards 41 passed; smoke `--jobs 4` 42.80s,
112/112, 1354/1354; pyright `0/0/0`.
