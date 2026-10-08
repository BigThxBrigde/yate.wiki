# PR !60 Review Fix Plan (ctrlp-preview review fixes)


- **Source**: [2026-10-07-pr60-ctrlp-preview-ai-review.md](../reviews/2026-10-07-pr60-ctrlp-preview-ai-review.md)

  (PR !60 first round of AI peer review: ⛔ 1 blocker B1 + ⚠️ 1 improvement I1, both verified as accurate).

- **Execution site**: reuse the existing worktree `D:/Programming/yate-ctrlp-preview`

  (branch `feat/ctrlp-preview`, starting HEAD `2e138a8`, clean working tree; `.venv` already exists and self-verifies that

  `import yate` points to this worktree, complying with task-orchestration §二.1 "reuse continuation tasks, do not rebuild").

- **Commit discipline**: commit each step's artifact separately, commit only without pushing (task-orchestration §二).


## I. Goals and Non-Goals


**Goals**


1. B1: after the tokenize exception fallback, the preview still renders all lines as plain text (no longer all blank);

2. I1: `_update_preview` passes a callable (`partial`) to `run_worker`, instead of creating a coroutine in advance;

3. Two regression tests lock in the above behavior (`tests/test_palette_preview.py` 13 → 15 cases);

4. All gate checks pass and the measured numbers are backfilled.


**Non-Goals**


- Do not touch the preview's normal rendering path, cache strategy, or worker thread splitting;

- Do not refactor the `_PreviewData` structure or the assembly logic of `_preview_text`;

- Do not address items not registered in the review (e.g., the pre-existing failure of `test_pack_wiki_parallel`);

- Do not push the branch or modify the PR description.


## II. Alternative Approaches and Rejection Rationale


### B1 (tokenize exception → blank preview)


| Option | Description | Verdict |
|---|---|---|
| A (adopted) | inside the except block `tokens = [[] for _ in lines]`, restoring the line-count invariant at the **root cause** (the invariant of `_PreviewData` is that token lines align with line lines) | Minimal change; directly fulfills the design intent already declared in the comment at `palette.py:416-417`; zero impact on the normal path |
| B (rejected) | change `_preview_text` to `enumerate(data.lines)` + look up tokens by index | Modifies the main rendering path, making all callers pay for one exception path; moreover, the documented semantics of `_preview_text` (truncating the token column to line width) would be mixed with the responsibility of length alignment |
| C (rejected) | `zip_longest` rendering | when tokens are longer than lines, extra blank lines are rendered, with unclear reversed semantics; and it hides the data-layer responsibility that "the fallback path should produce an aligned payload" |


### I1 (run_worker passing a coroutine expression)


| Option | Description | Verdict |
|---|---|---|
| A (adopted) | `partial(self._load_preview_worker, path)` + add `from functools import partial` at the top | Fully consistent with the existing precedent of `on_mount` in the same file (`palette.py:525-530` passes `self._index_files` + leak comment); Textual accepts a callable and schedules it itself |
| B (rejected) | pass `self._load_preview_worker` (bare method reference) instead + set up a separate path-parameter channel | Breaks the existing signature of `_load_preview_worker(path)`, implicating the cache/rendering logic |
| C (rejected) | top-level async wrapper function | Adding a module-level symbol merely to avoid `partial` yields no benefit (violates the dual of "prefer functions over classes" — prefer `partial` over wrapper functions) |


## III. Post-Fix Data Flow


```mermaid

sequenceDiagram

    participant K as on_key 光标移动

    participant S as PaletteScreen._update_preview

    participant W as worker 线程 (asyncio.to_thread)

    participant P as PreviewLog 预览窗格

    K->>S: _update_preview()

    S->>S: cache miss → pop 旧条目 → _show_loading()

    S->>W: run_worker(partial(_load_preview_worker, path))  ← I1：传可调用，不建协程

    W->>W: _load_preview：stat / 读文件 / tokenize

    alt tokenize 抛异常（B1 修复点）

        W->>W: log.warning + tokens = [[] for _ in lines]（行数对齐）

    end

    W->>S: _cache_store(data) → 仍选中才 _render_preview(data)

    S->>P: _preview_text：zip 行行对齐 → 空 token 行走 t.fg 纯文本

```


## IV. Step-by-Step Implementation


> The following commands are all executed in the worktree directory (`D:/Programming/yate-ctrlp-preview`) using its `.venv`;
> Line numbers are based on the starting HEAD `2e138a8`.


### Step 1 — B1 fix (`yate/editor_view/palette.py`)


- **Input**: the except block of `_load_preview` (`:412-418`).

- **Change**: after `log.warning`, add `tokens = [[] for _ in lines]` in the except block, and change the comment to an accurate description ("align to empty token lines, `zip` proceeds with plain-text rendering").

- **Output**: the fallback payload satisfies the invariant `len(data.tokens) == len(data.lines)`.

- **Acceptance**: `test_preview_renders_plain_lines_when_tokenize_fails` from Step 3 passes.


### Step 2 — I1 fix (`yate/editor_view/palette.py`)


- **Input**: the stdlib import group (`:15-20`) and the `run_worker` call in `_update_preview` (`:354-357`).

- **Change**:
  - Add `from functools import partial` to the import group in alphabetical order (between `dataclasses` and `itertools`);
  - Change `:354-357` to `partial(self._load_preview_worker, path)`, with the same leak comment as `:525-530`.

- **Output**: `run_worker` receives a callable; no coroutine is created at call time.

- **Acceptance**: `test_update_preview_passes_worker_callable` from Step 3 passes.


### Step 3 — Regression Tests (`tests/test_palette_preview.py`)


- **Input**: existing test infrastructure (`_Host` / `_palette` / `_preview_plain` / `wait_until`, Pilot headless driver mode).

- **Change**: append 2 test cases (13 → 15):

  1. `test_preview_renders_plain_lines_when_tokenize_fails`: monkeypatch `yate.editor_view.palette.tokenize_document` to raise `RuntimeError` (patch applied in the palette module namespace — `palette.py:30` is a from-import, so the patch must land in the using module); Pilot opens the file, and after `wait_until` cache fill, assert that `_preview_plain(screen)` contains the first line of `ALPHA_SOURCE` (`"def hello():`) — i.e., the fallback renders the real line rather than blank.

  2. `test_update_preview_passes_worker_callable`: after `pilot.pause()`, monkeypatch `PaletteScreen.run_worker` to a recorder (at this point the indexing worker of `on_mount` has finished and is unaffected), drive the cursor to switch to an uncached file to trigger `_update_preview`, and assert that the captured first positional argument is `callable(...)` and `asyncio.iscoroutine(...) is False` (actually a bound `partial`).

- **Acceptance command**: `.venv\Scripts\python.exe -m pytest tests/test_palette_preview.py -q` → 15 passed.


### Step 4 — Full Gate Checks (closure run personally by the main agent)


| Gate | Command | Pass Criteria |
|---|---|---|
| Type | `.venv\Scripts\python.exe -m pyright yate tests tools` | 0 errors |
| Unit + arch | `.venv\Scripts\python.exe -m pytest tests/ -q` | All green (known pre-existing exception: `test_pack_wiki_parallel` environmental failure, also fails on master, zero change surface with this branch, registered truthfully and not blocking) |
| Coverage | `.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75` | ≥ 75% (per the specification recorded at `pyproject.toml:124`) |
| Smoke | `.venv\Scripts\python.exe -m tools.smoke_test --scenario palette_preview` (the entry name is subject to the actual `tools/smoke_test/cli.py` at execution time) | All scenarios pass |


The architecture guard `tests/test_architecture.py` (22 cases) is included in the full pytest run.


### Step 5 — Backfill and Closure


- Backfill this document: the real numbers of each gate (before/after comparison), deviation records (if any), and smoke-test conclusions;

- Update the status table (§VI) to its final state.


## V. Risks and Rollback


| Risk | Mitigation |
|---|---|
| monkeypatching `run_worker` interferes with the indexing worker of `on_mount` | The patch is applied after `pilot.pause()`, by which time `on_mount` has finished executing; monkeypatch auto-restores |
| `tokenize_document` patch lands in the wrong namespace, causing the patch to have no effect | Explicitly patch `yate.editor_view.palette.tokenize_document` (the using side of the from-import); if the test is not triggered it is exposed (the blank assertion failure is visible) |
| Pre-existing failure of `test_pack_wiki_parallel` interferes with interpretation | Compare with master behavior (pre-existing environmental issue, registered in memory and in the previous round of this branch), listed separately and not blocking |
| Worker behavior changes after the coroutine patch | `partial` merely defers coroutine creation; Textual's scheduling of the callable is equivalent to a coroutine; the existing 13 cases such as `test_preview_follows_cursor` provide full regression coverage |


**Rollback**: the branch is not pushed; `git reset --hard 2e138a8` inside the worktree can roll back entirely to the review baseline.


## VI. Status Table (backfilled, 2026-10-07)


| Step | Status | Result / Deviation |
|---|---|---|
| 1 B1 fix | ✅ Done | Added `tokens = [[] for _ in lines]` to the except block of `palette.py`, changed the comment to an accurate description ("align empty token lines, zip still iterates each line with t.fg plain text") |
| 2 I1 fix | ✅ Done | Added `from functools import partial` to the stdlib group; changed the `run_worker` argument in `_update_preview` to `partial(self._load_preview_worker, path)` + the same leak comment |
| 3 Regression tests | ✅ Done | `tests/test_palette_preview.py` 13 → 15, target file **15 passed** |
| 4 Full gate | ✅ Done | Numbers see §VIII |
| 5 Backfill closure | ✅ Done | §VI / §VIII of this document are the backfill artifacts |
| 6 TERM=dumb hardening re-run (added by user) | ✅ Done | Root cause: rich dumb-terminal gating; `cc4ebd6` test hardening; full run 1976 passed, 0 failed, see §VIII |


## VII. Commit Plan (commit only, no push)


| # | Content | Message |
|---|---|---|
| 1 | Review record registration | `docs(reviews): register the pr 60 first ai review round` |
| 2 | This plan | `docs(plans): add pr 60 review fixes plan` |
| 3 | Two fixes + 2 regression tests | `fix(palette): keep plain-line preview when tokenizing fails` |
| 4 | Gate-result backfill | `docs(plans): record pr 60 review fix gate results` |


## VIII. Measured Results (closure backfill, 2026-10-07)


Execution-site self-proof: worktree `.venv` `import yate` →
`D:\Programming\yate-ctrlp-preview\yate\__init__.py` (sandbox points to this worktree).


| Gate | Command | Measured Result | Verdict |
|---|---|---|---|
| Target test | `python -m pytest tests/test_palette_preview.py -q` | **15 passed** | ✅ |
| Type | `python -m pyright yate tests tools` | **0 errors, 0 warnings, 0 informations** (measured in both rounds) | ✅ |
| Unit + arch | `python -m pytest tests/ --tb=no` | First round **1 failed, 1975 passed, 9 skipped** (301.63s); hardened re-run (merged coverage, see below) **1976 passed, 9 skipped, 0 failed** (461.62s) | ✅ |
| Coverage | `python -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75` | Hardened re-run TOTAL **91.40%** (13313 stmts / 4432 branches, branch mode), gate 75% reached (the 0.01pp difference from the first round's 91.41% stems from one extra branch executed after the originally failing case was fixed) | ✅ |
| Smoke | `python -m tools.smoke_test run --scenario palette_preview_renders --scenario palette_preview_truncates --scenario palette_preview_disabled` | renders 13/13 · truncates 9/9 · disabled 12/12 → **3/3 scenarios, 34/34 checks, exit 0** (1.49s) | ✅ |


**Root cause and hardening of the "only failure" (2026-10-07 user-added closure)**:
`tests/test_pack_wiki_parallel.py::test_batch_row_names_the_page_in_flight_and_escapes_markup`
failed in both the agent environment of this repo and the master checkout (`D:/Programming/yate`, `7ab124a`) in the first round, and was registered at the time as a "pre-existing environmental issue"; after root-cause analysis, **the two failures share the same source and are unrelated to the code** —


1. The Trae agent shell exports **`TERM=dumb`** (along with `CI=true`);

2. The test's `Console(file=stream, force_terminal=True, width=120)` only suppresses `is_terminal`; rich's `Live.refresh()` has an additional independent gate: `is_terminal and not is_dumb_terminal` (rich `live.py:269`), and `is_dumb_terminal` directly reads the host environment `TERM ∈ {"dumb", "unknown"}` (rich `console.py:986-988`);

3. Therefore, under `TERM=dumb`, `progress.refresh()` is a **deterministic silent no-op**, `stream.getvalue()` is always `''`, and `assert "bracket[name].en.md" in ''` must fail; it passes when the user runs it manually in a normal terminal.


**Controlled evidence** (same worktree, same venv, same test case): `TERM=dumb` → FAILED;
removing `TERM` → passed.


**Hardening** (`cc4ebd6`, test-only, zero behavioral surface): inject `_environ={"TERM": "xterm-256color"}` into the Console of `_live_display` (the injection point rich provides for tests), decoupling Live rendering from the host environment. After hardening, under `TERM=dumb` this case, the entire `test_pack_wiki_parallel.py` (25 passed, 1 skipped), and the full pytest all pass — the "hardened re-run" numbers in the table above were produced in the agent environment. The architecture guard `tests/test_architecture.py` (22 cases) is included within the 1976 passed.


**Review conclusion** (task-orchestration §二.5): small change surface (2 files, +67/-2); reviewed personally by the main agent per the code-review-expert playbook and truthfully annotated: dependency direction (only L2 + stdlib imports), lazy `%` placeholder logging (R12), `except Exception` with `noqa: BLE001` and logged degradation, pyright strict zero diagnostics, tests reuse existing Pilot infrastructure — no blocker / major.


**Deviation records** (all execution details, not design changes):


1. As pre-noted in the plan, the smoke command "subject to the actual `tools/smoke_test/cli.py`" revealed two differences: a `run` subcommand is required; the scenario names are three named scenarios (`palette_preview_renders/_truncates/_disabled`), and there is no aggregate name `palette_preview`.

2. During gate-number collection it was found that `pyproject.toml`'s `addopts = "-q"` combined with the explicit `-q` on the command line becomes `-qq`, which swallows pytest's trailing `N failed, M passed` summary line — the explicit `-q` should be omitted when collecting numbers.

3. The command template for Step 4 in §IV, once the explicit `-q` is omitted, is the actually-measured command, with no other deviations.

4. (User-added closure) The "pre-existing environmental issue" registered in the first round was root-caused as the host `TERM=dumb` triggering rich's dumb-terminal gating, and has been fundamentally fixed via test hardening (`cc4ebd6`); the registration wording was upgraded from "pre-existing, not blocking" to "fundamentally fixed and fully green re-run", see §VIII "Root cause and hardening".
