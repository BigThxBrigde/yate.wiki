# test-perf Implementation Plan (issue IKJVL6: Unit Test Performance and Execution Speed)


## 1. Goals and Non-Goals


**Goals**


1. Profile the full test suite and locate slow tests (completed, see §2 Baseline);

2. Optimize the top slow tests to significantly compress the full-suite duration from **265.7s** (expected reduction ≥ 90s);

3. As a side fix, repair the real product defect in the `run_shell` timeout path (orphaned grandchild process + fixed 5s delay).


**Non-Goals**


- Do not change test assertion semantics (guardian behavior remains unchanged);

- Do not perform global Textual / pytest-level reworks (e.g., xdist parallelism);

- For LSP 3s-level slow tests, if the root cause is an inherent protocol wait, only register them and do not force optimization.


## 2. Baseline and Root Causes (profiling measurements)


Full suite: `pytest tests/ -q` → **265.7s** (Measure-Command measured, Windows, worktree sandbox).

Top slow tests total ≈ **143.7s**:


| Test | Baseline (s) | Root Cause (cProfile / source evidence) |
|---|---|---|
| `test_workspace_filter.py::test_walk_files_survives_a_1500_level_chain` | 21.16 | Test stub `path.relative_to(root)` is O(depth) each call (3.13 pathlib goes through `_collections_abc.__contains__`, constructing Path level by level, 1500 levels → O(n²) ≈ 24.5s hotspot); `_dir_ignores` does 2 real stat ×/directory for over-long paths ≈ 8.3s |
| `test_workspace_filter.py::test_visible_tree_survives_a_1500_level_chain` | 16.38 | Same `relative_to` O(n²) (≈24.4s hotspot, amplified by profiler) |
| `test_app_manual.py` 8 manual/doc tests | 66.8 total | Each F8/`:manual` makes the Textual Markdown widget parse and render the entire manual (large document), CPU-intensive |
| `test_app_render.py` 2 doc-search tests | 18.3 total | Same as above |
| `test_app_find.py::test_overlay_commands_clear_stale_message[files]` | 7.88 | When no root, `PaletteScreen._collect_file_entries` goes through `_walk(Path.cwd())`, cwd=worktree root walks together with `.venv` (5000 cap) + `resolve()` per file |
| `test_shell.py::test_run_shell_times_out_with_a_message` | 5.12 | **Product defect**: `subprocess.run(timeout=0.2)` on timeout kills cmd.exe, but grandchild `python -c sleep(5)` holds the output pipe, run internally waits for the pipe to close → actually waits 5s and the orphan process survives |
| `test_lsp.py::test_server_request_and_publish_notification` | 3.01 | Protocol handshake + stop cleanup inherent wait, magnitude acceptable (registered as P2) |


## 3. Alternative Approaches and Rejection Rationale


1. **[Adopted] Per-test targeted stub fix / shrink test data + one product fix** — root cause is clear, change surface is small, guardian semantics unchanged.

2. [Rejected] pytest-xdist parallelism: large benefit but introduces test-isolation risks (Textual pilot / tracing / env vars), exceeds the scope of this issue "find slow tests and optimize", to be tracked separately.

3. [Rejected] Reduce 1500-level depth: S11 guardian point is precisely "exceeds Python default recursion limit 1000", reducing depth weakens guardian semantics.

4. [Rejected] Add depth cache to product `Workspace.walk_files`: profiler shows product code is linear on the real tree (O(n²) comes from the test stub), product change yields no benefit.


## 4. Step-by-Step Implementation


### Wave A — workspace_filter test stub O(1)-ification (tests/test_workspace_filter.py)


- Input: §2 root causes 1/2.

- Changes:

  1. The two 1500-chain tests use a `dict[Path, int]` depth map to replace `path.relative_to(root)` (iterdir recursion O(1)/level);

  2. Walk test appends `monkeypatch.setattr("pathlib.Path.stat", raises)` to eliminate the real stat on over-long paths by `_dir_ignores` (OSError → stamps=-1.0, consistent with the "no ignore file" semantics).

- Acceptance: `pytest tests/test_workspace_filter.py -q` all green; both cases take < 2s.


### Wave B — run_shell timeout kills process tree (yate/services/shell.py + tests/test_shell.py, product fix)


- Input: §2 root cause 7.

- Change: `run_shell` switches to `Popen` + `communicate(timeout=...)`; on timeout, Windows uses `taskkill /F /T /PID` to kill the process tree, POSIX uses `start_new_session=True` + `os.killpg(SIGKILL)` (fallback `proc.kill()`); then `communicate()` to finalize, returning synthetic 124 and the original message format.

- Test: existing assertions unchanged; append "no child process lingering" assertion (timeout scenario).

- Acceptance: `pytest tests/test_shell.py -q` all green; `test_run_shell_times_out_with_a_message` < 1.5s.


### Wave C — manual/doc test small fixture-ization (tests/test_app_manual.py + tests/test_app_render.py + new file tests/manual_doc_fixture.py)


- Input: §2 root causes 3/4.

- Changes:

  1. Add `tests/manual_doc_fixture.py`: a small markdown constant (containing ≥2 blocks containing "yate", ≥12 lines each containing "ctrl" in a code block, 1 table with a cell containing "item"), satisfying all search-assertion data needs;

  2. manual/doc-family tests (test_app_manual 8 + test_app_render 2) uniformly `patch("yate.editor_view.manual.load_doc_markdown", return_value=FIXTURE)` (test_manual_paints_before_content_loads already has a patch for slow_load, change it to be fixture-based);

  3. Assertion `md.source == load_manual_markdown(...)` changed to compare against the fixture constant (semantics unchanged: the loaded doc is the injected doc).

- Acceptance: all 10 tests green and each < 4s; layout assertions like `moved > 0` hold on the fixture (if a layout assertion genuinely cannot be reproduced on a small document, keep that test using the real manual and register the deviation here).


### Wave D — palette test isolation + lsp registration (tests/test_app_find.py + tests/test_lsp.py)


- Input: §2 root causes 5/6.

- Change: `test_overlay_commands_clear_stale_message` before `run_command(command)` calls `app.editor.workspace.set_root(empty tmp subdirectory)`, files/palette index finishes instantly; lsp 3s case only registered in documentation, not changed.

- Acceptance: `pytest tests/test_app_find.py -q` all green; `[files]` parameter < 3s.


### Execution Method


- A / C / D files do not overlap → spawn 3 parallel members per subagent workflow (acceptEdits), task briefs point to this plan + exclusive file list; **Wave B touches product source, done by the main agent personally**.

- No dependency between Waves, B and the subagent batches start simultaneously; after collection the main agent re-runs each member's tests for review.


## 5. Closing Gate


```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```


- Re-measure full-suite duration (Measure-Command) and backfill comparison against baseline 265.7s;

- Architecture tests 25 cases stay all green; coverage ≥ 75% must not regress.


## 6. Risks and Rollback


| Risk | Handling |
|---|---|
| Wave C layout assertion (multi-line scroll delta of same widget) unstable on small fixture | Adjust fixture by measurement; if not reproducible, keep that case with the real manual, register deviation |
| Wave B POSIX branch cannot be measured on local machine | Code review + Windows branch test coverage; POSIX semantics keep standard subprocess usage, CI (Linux) regression as safety net |
| Coverage regression (shell.py change shrinks / fixture shrinks coverage) | Gate `--cov-fail-under=75` enforced; if not met, add tests |


Rollback: each Wave is an independent commit, can be reverted individually.


## 7. Execution Record (backfilled at closing)


- Status: Completed (branch `enh/test-perf`, unattended bypass mode, no approval requested from user).


### Implementation and Deviation Record


| Wave | Executor | Result | Deviation |
|---|---|---|---|
| A workspace_filter stub optimization | Subagent wave-a (alive, with persisted output) | Main agent review all green | Main agent appended patch: `Path.read_text` also stubbed (cProfile second evidence: after `_dir_ignores` cache miss, real `open` on over-long paths 3002 times ≈ ~4s; after patch walk chain 4.80s → **0.28s**) |
| B run_shell process tree fix | Main agent (touches product source) | 5.12s → **0.34s**, all green, pyright zero diagnostics | No design deviation; test assertion design corrected once: grandchild process writes marker within the 0.2s window before kill, so "marker not appearing" cannot prove non-survival — changed to record PID + liveness probe (ctypes OpenProcess / `os.kill(pid,0)`) + call duration <3s assertion; taskkill /T effectiveness confirmed by an independent probe (SUCCESS terminated grandchild PID) |
| C manual/doc fixture-ization | Subagent wave-c (alive, with persisted output) | 10 cases all green, each 0.4–2.0s | `test_manual_search_step_lands_on_exact_rendered_row` already fixture-ized (6.90s → 5.47s), the rest is inherent cost of its scroll assertion, accepted and registered |
| D palette isolation | Subagent wave-d (alive, with persisted output) | `[files]` 7.88s → <0.4s | Main agent appended patch: `[changelog]` (same parametrized test) still rendered real CHANGELOG (6.91s), after unified fixture injection <0.7s |
| LSP 3s case | Unchanged | Maintained 3.01s | Registered per §1 Non-Goals (inherent protocol wait) |


### Member Survival and Output Truthful Report


- wave-a / wave-c / wave-d all spawned successfully, all with persisted output, zero false-deaths; liveness messages did not get per-message receipts (members focused on execution), output recognized by file changes + main agent re-running tests.

- Closing: shutdown_request ×3 → team deletion succeeded.


### Gate Measurements (run by main agent personally)


| Gate | Result |
|---|---|
| `pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations** (exit code 0) |
| `pytest tests/test_architecture.py -q` | **25 passed** |
| `pytest tests/ -q --cov=yate --cov-fail-under=75` | All green, coverage **91.37%** (≥75%) |
| Full-suite duration (Measure-Command, no cov) | **265.7s → 143.9s (-45.9%)** |


### Top Slow Tests Before/After Comparison (measured)


| Case | Before (s) | After (s) |
|---|---|---|
| test_walk_files_survives_a_1500_level_chain | 21.16 | 0.28 |
| test_visible_tree_survives_a_1500_level_chain | 16.38 | 0.30 |
| test_manual_search_filters_and_cycles_matches | 12.83 | 1.70 |
| test_doc_search_enter_flushes_pending_query_immediately | 9.49 | 0.88 |
| test_manual_search_no_matches_then_slash_reopens | 9.07 | 1.98 |
| test_doc_search_debounce_merges_rapid_typing | 8.81 | 0.84 |
| test_manual_command_selects_language[en] | 8.28 | 0.44 |
| test_overlay_commands_clear_stale_message[files] | 7.88 | <0.4 |
| test_overlay_commands_clear_stale_message[changelog] | 6.91 (measured at review) | <0.7 |
| test_f8_opens_manual_and_esc_closes | 7.67 | 0.63 |
| test_manual_paints_before_content_loads | 7.62 | 0.49 |
| test_manual_command_selects_language[bogus] / [zh] | 7.44 / 6.98 | 0.43 / ≈0.5 |
| test_manual_search_step_lands_on_exact_rendered_row | 6.90 | 5.47 (inherent cost, registered) |
| test_run_shell_times_out_with_a_message | 5.12 | 0.34 |
| test_lsp test_server_request_and_publish_notification | 3.01 | 3.01 (unchanged, registered) |
