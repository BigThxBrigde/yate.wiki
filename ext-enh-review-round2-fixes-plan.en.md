# ext-enh-review-round2-fixes-plan.md — Extension System Enhancement Branch Round 2 Review Fixes Plan

> Source review record: [../reviews/2026-10-14-extension-system-enhance.md](../reviews/2026-10-14-extension-system-enhance.md)

> Branch: `enh/extension-system-enhance` (worktree `yate-extension-system-enhance`, HEAD `51ba7a3`)

> Date: 2026-10-14

> Previous round plan: [ext-enh-review-fixes-plan.md](ext-enh-review-fixes-plan.md) (2026-10-13, closed)

## I. Goals and Non-Goals

**Goals**: Fix the 2 Suggestions + 1 Nice to have from the 2026-10-14 Qwen Code review:

1. `events.py` `report_failure` callback does not guard against its own exceptions (the `except` handler inside `emit` calls `_report_failure`; if the callback throws, the exception escapes and interrupts the remaining listeners);

2. Lua `yate.ui` has `add_segment` but lacks `remove_segment` (teardown cannot clean up the status bar segment through the same abstraction layer, and on reload the bridge throws a duplicate id `ValueError`);

3. `tests/test_architecture.py` docstring "13-name facade" does not match the actual 14 names.

**Non-Goals**: Do not change `EventHub` dispatch semantics or `UiExtensionBridge` behavior; do not change the Python bridge method name (`remove_status_segment` stays as-is); do not extend APIs beyond the Lua surface.

## II. Alternative Options and Rejection Rationale

- **Option A (adopted)**: Apply minimal-diff fixes per review suggestion, all within the existing design (listener isolation + A13 rollback of `remove_status_segment` already exists; the Lua wrapper layer fills the gap). Rationale: the review concluded no blocker/major; no changes with zero architectural benefit.

- **Option B (rejected)**: Inside `EventHub`, fold `report_failure` into a generic "callback isolation" helper reused for both the listener and the reporter. Rationale: the two call sites differ in shape (one carries a payload, the other a text string); extracting a common helper is over-engineering.

- **Option C (rejected)**: On the Lua side, do not implement `remove_segment`, only document the fallback of `api.ui.remove_status_segment`. Rationale: breaks the `yate.*` encapsulation consistency (the review's original Fix constraint requirement), and the `LUA_SURFACE` drift guard exists precisely to fill this gap.

## III. Step-by-Step Implementation Plan

### Step 1: `report_failure` self-defense (review 2.1)

- Input: review record §2.1

- Files changed: `yate/services/events.py`

- Approach: Inside `emit`'s `except Exception` handler, wrap the `_report_failure` call in `try/except Exception`, and route exceptions to `log.exception` instead (R12 tracing, lazy `%`).

- Output: A reporter throwing no longer escapes `emit`; subsequent listeners execute as normal.

- Acceptance command: `.venv\Scripts\python.exe -m pytest tests/test_events.py -q`

### Step 2: Lua `yate.ui.remove_segment` (review 2.2)

- Input: review record §2.2 (Fix constraint: Python bridge method name is `remove_status_segment`, `bridges.py:437`)

- Files changed:

  - `yate/extensions/_yate.lua`: add a thin wrapper `yate.ui.remove_segment(id)`
    - Add one line to the header export list;

  - `yate/extensions/_yate.d.lua`: mirror the declaration (`test_lua_defs.py` lockstep);

  - `tests/test_lua_defs.py`: add `ui.remove_segment` to `LUA_SURFACE`;

  - `yate/docs/extensions.en.md` / `extensions.zh.md`: add one row each to the Lua library function table (bilingual sync hard constraint);

  - `yate/extensions/lua.example`: sync the header function list comment.

- Acceptance command: `.venv\Scripts\python.exe -m pytest tests/test_lua_defs.py tests/test_lua_extensions.py -q`

### Step 3: Fix witness tests

- Files changed: `tests/test_events.py`, `tests/test_lua_extensions.py`

- Approach:

  - `test_events.py`: two healthy listeners sandwiching one failing listener, with `report_failure` also throwing, asserting both healthy listeners execute (the witness shape suggested by the review);

  - `test_lua_extensions.py`: the Lua module table script adds a segment in setup and removes it via `yate.ui.remove_segment` in teardown; after teardown_all, reload a copy of the same content (different file name) and assert no duplicate id `ValueError` (reload succeeds).

- Acceptance command: same as Step 1 / Step 2.

### Step 4: docstring "13-name" → "14-name" (review 2.3)

- Files changed: `tests/test_architecture.py`

- Acceptance command: `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q`

### Step 5: Closing gates and backfill (run by main agent in person)

1. `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` (0 diagnostics)

2. `.venv\Scripts\python.exe -m pytest tests/ -q` (all green)

3. `.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term --cov-fail-under=75`

4. `.venv\Scripts\python.exe -m tools.smoke_test run`

5. Iterative review: re-run the review (code-review-expert) against the fix diff; if new issues are found, return to §III for handling until no blocker/major remains; then backfill this plan's §V execution record and commit.

## IV. Risk List and Rollback

- Risk: `_yate.lua` and `_yate.d.lua` drift → guarded by the two lockstep cases in `test_lua_defs.py`; must be run after changes;

- Risk: double-nested `except Exception` swallows real defects → reporter failures still go through `log.exception` for traceability (queryable in tracing files), same semantics as listener isolation;

- Rollback: each step is an independent minimal diff; a single `git revert` can roll it back.

## V. Execution Record (backfill)

- Date: 2026-10-14; Executor: main agent (the code-review-expert subagent spawn returned empty results with zero output; per `subagent-workflow.md` §V death-judgment rule, no retry; the main agent performed the review in person instead — fallback path, recorded truthfully).

- Steps 1–4 all implemented as planned, with no deviation. 10 files changed, +99/-8:

  `yate/services/events.py`, `yate/extensions/_yate.lua` / `_yate.d.lua` /
  `lua.example`, `yate/docs/extensions.en.md` / `extensions.zh.md`,
  `tests/test_events.py` / `test_lua_defs.py` / `test_lua_extensions.py` /
  `test_architecture.py`.

- Gate measurements (worktree `.venv`, sandbox self-attests to this worktree):

  - `pyright yate/ tests/ tools/` → 0 errors, 0 warnings (exit 0);

  - `pytest tests/ -q` → all green (exit 0; includes 2 new witness cases);

  - `pytest tests --cov=yate --cov-branch --cov-fail-under=75` →

    **91.94%** (exit 0). The first run saw 2 timing-related flaky failures

    (`test_vsplit_with_file_and_only` / `test_devtools_bridge_follows_app_lifecycle`),

    which passed on single-run re-test and exited 0 on the full re-run — consistent with the known

    Textual pilot flakiness in `subagent-workflow.md` §III.3; no assertion was changed;

  - `tools.smoke_test run` → 112/112 scenarios passed (exit 0).

- Iterative review: main agent self-checked against the diff + targeted test re-runs; the three fixes match the review suggestions,

  with no new findings; conclusion **Approve** (no blocker / major).
