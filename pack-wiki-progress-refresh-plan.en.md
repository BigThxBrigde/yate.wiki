# pack wiki Real-Time Progress Refresh Fix Plan (issue IKJPEK comment)



> **Source record** (`doc-conventions.md` §二.2 requires recording the ↔ plan cross-link):

> [2026-10-06-pack-wiki-progress-skill-review.md](../reviews/2026-10-06-pack-wiki-progress-skill-review.md)

> —— All findings, empirical evidence, and item-by-item status from the three review rounds in §6.9/§6.10 of this plan are registered in that record;

> [2026-10-05-pr56-pack-wiki-parallel-ai-review.md](../reviews/2026-10-05-pr56-pack-wiki-parallel-ai-review.md)

> —— AI teammate review of the preceding PR !56 (its P1–P4 were implemented by §6.7 R-03…R-06 of this plan).

>

> Branch: `fix/pack-wiki-progress-refresh` (worktree: sibling directory `../yate-pack-wiki-progress`)

> Issue: <https://gitee.com/jermaine/yate/issues/IKJPEK> comment

> [`note_51450440`](https://gitee.com/jermaine/yate/issues/IKJPEK#note_51450440) (2026-10-05 22:42:11 +08:00)

> Status: **Plan approved, code converged (round 6 wrap-up complete), pending merge**



## I. Problem (User Comment Verbatim and Root Cause)



> **The task progress of each batch is not updated in real time; it only goes from 0 to 100. The progress needs to be refreshed in real time.**



### 1.1 Symptom



`python -m tools.pack wiki --translate-cmd ...` during parallel translation: each batch's progress row **stays at 0%** until the entire batch finishes translating, then jumps to 100% instantly; the overall progress row behaves the same way.

A single page takes ~14–22 s, and `BATCH_SIZE = 10`, so a row may stay frozen for ~200 s before jumping.



### 1.2 Root Cause (evidence: `tools/pack/wiki.py`)



`_translate_pending()` consumes `Future[list[_PageOutcome]]` **batch by batch** via `as_completed()`: page-level results are only traversed by the main thread after the entire batch future completes. `progress.advance(overall)` / `progress.advance(batch_tasks[index])` are both called page by page while traversing outcomes —— i.e., the advancement timing is locked to batch boundaries. The worker only runs `translate_via_cmd` and never touches the progress object.



### 1.3 Incidentally Fulfilled Documentation Promises



The wiki sections of `README.md` / `README.zh.md` both state that the progress bar "shows the current page name and overall progress", but the batch row description is always `batch i/n`, and **the current page name is never shown** —— this round fulfills that as well (the original issue requirement also includes "the task currently executing"). An earlier source of this promise is the progress-bar section of [wiki-translate-progress-plan.md](wiki-translate-progress-plan.md).



## II. Goals and Non-Goals



### Goals



1. **Page-level real-time advancement**: both the batch row and the overall row immediately **+1 on each page completion**, instead of jumping at batch end;

2. **Current page name**: the batch row description shows the page being translated in real time (with markup escaping so page names containing square brackets do not blow up with `MarkupError`);

3. **Invariant preserved**: writing to disk, the permanent failure row, error propagation, and the `Ctrl+C` → 130 path remain **the sole responsibility of the main thread**; the worker only additionally touches one thread-safe progress object.



### Non-Goals



- Do not fix the P1–P4 registered in the PR !56 review (error-code precision, `_emit_mode` global race, duplicate detection): the user only asked for progress refresh this time; P3 involves failure-row cleanup and is registered separately;

- Do not change `BATCH_SIZE` (the issue hard-requires ≤ 10 pages per batch) or the `CPU × 2` concurrency upper bound;

- Do not change the existing behavior where rich does not render under non-TTY (redirected / CI).



## III. Alternatives and Rejection Rationale



| Option | Conclusion | Rationale |
|---|---|---|
| **B. worker page-level callback advances rich progress directly** (selected) | ✅ Adopted | Probe measurement (rich `Progress` internally protected by `RLock` for `update`/`advance`): the batch row `completed` already advanced to 1, 2 while the batch was still running, and the final count was exact; changes are concentrated in the single file `wiki.py`, and the `Ctrl+C` path is untouched |
| A. worker → `queue.Queue` → main thread drain (`wait(timeout=)` polling) | ❌ Rejected | Preserves the strict invariant of "only the main thread touches the terminal", but requires rewriting the `as_completed` main loop and re-verifying the `Ctrl+C` race and queue-close semantics; the benefit does not match the risk |
| C. One task row per page | ❌ Rejected | 162 pages → 162 rows, terminal noise explosion, violating "sparse is better than dense" |
| D. Shrink `BATCH_SIZE` to 1 | ❌ Rejected | Directly violates the issue's hard requirement of "at most 10 pages per batch", and amplifies batch-scheduling overhead |



### 3.1 Probe Measurement Basis



`_probe_progress.py` (one-off, deleted): 2 threads each advancing 3 pages, `sleep(0.05)` per page; the snapshot sequence of `(batch, completed)` was `[(2,0),(1,0),(1,1),(2,1),(2,2),(1,2)]` —— advancement was already visible while the batch was running; `final overall = 6`, each of the two batches `3`, count exact with no duplication.



## IV. Implementation Plan



The working directory is the worktree root, interpreter `.venv\Scripts\python.exe`.



### S1 · `tools/pack/wiki.py` (core)



1. Add `_ProgressBoard` (dataclass: `progress` / `overall` / `batch_tasks` / `batch_count` / `total_pages` / `workers` / `queued`), with three methods:

   - `page_started(index, page)`: change the batch row description to `batch {i}/{n} · {escape(page.en_target)}` (page name escaped);

   - `page_done(index)`: batch row `advance(1)` + overall row `update(advance=1, description=...)`, both rows moving simultaneously;

   - `batch_finished()`: the main thread decrements `queued` and refreshes the overall row text;

2. `_run_batch(...)` adds parameters `index` and `board`: call `page_started` **before** each page starts, call `page_done` **after** completion (failed pages advance too, so the total closes); both callbacks live in the same `try` as the translation, and exceptions uniformly return to the main thread as outcome values;

3. `_translate_pending(...)`: the main loop **removes** the page-level `progress.advance` (now handled by the board), the `queued` count is changed to `board.batch_finished()`; the submit loop iterates over the keys of `batch_tasks`, so the "batch number → task row" mapping has a single source of truth (eliminating index misalignment);

4. Update `_ProgressBoard` / `_run_batch` / `_translate_pending` and the module docstring: truthfully describe "only the main thread touches the terminal and filesystem; page-level progress is advanced by the worker via the rich lock", and correct the erroneous premise in the existing docstring that "an exception escaping would leave the future permanently pending" (measurement shows `_WorkItem.run` always `set_exception`).



Acceptance:



```powershell

.venv\Scripts\python.exe -m pyright tools/pack/wiki.py

.venv\Scripts\python.exe -m pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py -q

```



### S2 · `tests/test_pack_wiki_parallel.py` (regression nails)



1. `test_batch_progress_advances_page_by_page_while_a_batch_runs`: inject a real `Progress`; the fake translation snapshots the overall row and batch-1 row `completed` at the start of each call; assert that by the start of page 2 both are already ≥ 1, and at cleanup assert that the sum of each row's completed == `PAGE_COUNT` and does not exceed total;

2. `test_concurrent_workers_keep_the_progress_rows_consistent`: `jobs=2` + Barrier to prove real concurrency; assert no dropped pages / no double counting;

3. `test_failed_page_still_advances_the_progress_rows`: a page failure still advances (total closes), nailing down the docstring promise;

4. `test_batch_row_names_the_page_in_flight_and_escapes_markup`: assert that the batch row description contains the escaped page name, and that the rendered result restores to the literal (silent name-swallowing risk);

5. `test_batch_row_survives_a_closing_markup_tag_in_the_page_name`: the `bracket[/x]` fixture (`skipif win32`), covering the only form that truly raises `MarkupError`.



Acceptance:



```powershell

.venv\Scripts\python.exe -m pytest tests/test_pack_wiki_parallel.py -q

```



### S3 · Documentation Backfill and Wrap-up



- This plan §VI execution record, real gate numbers;

- `README.md` / `README.zh.md`: align the progress-bar description with the implementation (page name + page-level real-time advancement);

- Full gate (§V) and commit (no push).



## V. Acceptance Gate (wrap-up run personally by the main agent)



| Command | Pass Standard |
|---|---|
| `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | 0 errors |
| `.venv\Scripts\python.exe -m pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py -q` | all green |
| `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | 22 passed |
| `.venv\Scripts\python.exe -m pytest tests/ -q` | all green |
| `.venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov-fail-under=75` | ≥ 75% |
| `.venv\Scripts\python.exe -m pytest tests/test_pack_wiki*.py --cov=tools.pack.wiki --cov-report=term` | This round's changes are in `tools/`, and `--cov=yate` gives zero signal for it, so supplement the tools-side number (measured **95%**) |



## VI. Execution Record (2026-10-05 ~ 2026-10-06, executed and reviewed personally by the main agent)



### 6.1 Deliverables



| Commit | Content |
|---|---|
| `20ff035` | `fix(pack)`: page-level callback `_progress_reporter()` + `_run_batch` new callbacks + main loop removes batch-end advance |
| `73c8cb2` | `tests(pack)`: two regression cases (page-level advancement discrimination / page name and markup escaping) |
| `95ab4fa` | `docs(pack)`: Chinese/English README alignment + remove dead parameter + backfill this document |
| (review round) | `fix(pack)`: `_progress_reporter` → `_ProgressBoard` (single key source, callbacks inside `try`, overall row text synced in real time) |
| (review round) | `tests(pack)`: batch row assertions, concurrency consistency, failed-page counting, `[/x]` markup case |
| (review round) | `docs(pack)`: README wording further tightened + §四/§五/§六/§七 aligned with implementation |



### 6.2 Gate Measurement (worktree sandbox, all exit codes 0)



> The table below is a **historical snapshot**, not the current value; see §6.10 for the latest gate numbers.



| Command | Result |
|---|---|
| `pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| `pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py` | **65 passed** in 11.44s |
| `pytest tests/test_architecture.py` | **22 passed** in 3.45s |
| `pytest tests/ --cov=yate --cov-fail-under=75` | **1845 passed, 8 skipped** in 450.90s; coverage **91.27%** (threshold 75%) |



### 6.3 Deviations from Plan (with empirical basis)



1. **S2's driving method changed to the public entry point**: the plan said "tests drive `_prepare_pages` + `_translate_pending` directly"; measurement showed pyright strict **enables `reportPrivateUsage`** (6 errors: `"_prepare_pages" is private…`, `list[object]` not assignable to `Sequence[_PagePlan]`). Changed to drive via the public `wiki.run()`, injecting the display object via `monkeypatch.setattr(wiki, "Progress", factory)` (a module-level symbol, the same avoidance technique as existing tests), with unchanged case semantics and discrimination. (A review member once reported "calling private functions directly gives pyright 0 errors", contrary to the main agent's measurement; their conclusion was based on a modified code version and did not reproduce the old version — **the main agent's measurement prevails**.)

2. **Removed the `progress` injection parameter of `_translate_pending`**: due to deviation 1, this parameter had no caller on either the production or test side, becoming a dead parameter, so it was removed (to avoid signature rot), and the docstring description was deleted accordingly.

3. **README wording tightened over two rounds**: the first version added the "interactive terminal" qualifier; the review round removed unconditional phrasing like "all refreshed in real time" based on measurement. A third-round correction: under non-TTY, rich **still renders one final frame at `Live.stop()`** (main-agent re-check probe: `translating 25/25 … 100%` + 3 batch rows, after the per-batch rows), so the wording is "not refreshed in real time, prints a final progress bar once at the end" (review R-18).



### 6.4 Negative Drills (discrimination evidence)



| Round | Drill | Result |
|---|---|---|
| First round · before change | Remove `page_done`'s `progress.advance` | `test_batch_progress_advances_page_by_page…` failed: `assert 0 == 1` |
| First round · after change | Same as above | Failed the same way (re-verified after switching the driving method to the public entry point) |
| Review round | Advance only the overall row, remove the batch row `advance` | Case 1 **and** the concurrency case both failed (the original implementation missed this, now closed) |
| Review round | `page_done` set to no-op | First-round case failed (same kind as the table above) |



### 6.5 Review Conclusion (first round, main-agent self-check)



- The main agent checked item by item against `architecture-boundaries.md` §五 and `python-coding-style.md` §五: no new `Protocol` / `TYPE_CHECKING` / `Any`, `tools/` continues the existing `print` convention (not the R12 tracing scope of `yate/`), docstrings are prose-style with correct reference paths;

- Three-path count re-check: translation-failed pages **advance**, worker-exception pages **do not advance**, pages not yet started after an early `stop` break **do not advance**;

- The `Ctrl+C` path is unchanged: both interruption cases passed in the full suite.



### 6.6 Subagent Review (two rounds, read-only review, **zero output**)



> Correction: the first version of this section recorded "two members with zero output", which was a misjudgment of dead-status by the main agent before the reports below were delivered; both reports were actually produced and adopted (see §6.7 disposition table).



- `reviewer-impl` (`tools/pack/wiki.py`): 0 CRITICAL / 2 WARNING / 6 SUGGESTION. Key evidence: rich **15.0.0**'s `Progress.advance`/`update` only modify in-memory fields inside `Progress._lock` and do not trigger rendering; terminal writes happen only in rich's own refresh thread; `_RefreshThread.run` has no `try/except` (rendering exceptions freeze the display); `_WorkItem.run` always `set_exception` ("future permanently pending" premise is wrong).

- `reviewer-tests` (tests / README / plan): 0 CRITICAL / 3 WARNING + README over-promise / 6 SUGGESTION. Key measurement: when mutating "advance only the overall row", the two new cases stayed all green (missed); `bracket[name]` under rich is **silent name-swallowing** rather than `MarkupError`; raising an error requires `[/` (unreachable as a Windows filename); zero rendering under non-TTY during run.



### 6.7 Review-Round Disposition Table



| # | Source | Level | Problem | Disposition |
|---|---|---|---|---|
| 1 | impl | WARNING | `page_started` is outside `try`, so an escaping exception would bypass `stop.set()` and the cancellation logic | ✅ Fixed: callbacks inside `try`, exceptions uniformly go through the outcome channel; single key source (submit iterates `batch_tasks`) |
| 2 | impl | WARNING | The two `advance` calls are non-atomic / progress exceptions are misreported as translation failures | ◑ Partially fixed: after the single key source, this path is only reachable on a rich defect; (ii) independent failure semantics **registered as遗留 (legacy)** (adding a new warning channel would be over-defensive) |
| 3 | impl | SUGGESTION | The overall row text still refreshes per batch, contradicting the real-time bar | ✅ Fixed: `_ProgressBoard._description()` refreshed in real time by `page_done` |
| 4 | impl | SUGGESTION | Failed-page / exception-page counting has no test coverage | ✅ Fixed: `test_failed_page_still_advances_the_progress_rows` |
| 5 | impl | SUGGESTION | The "future permanently pending" premise is wrong; markup failure-mode description is inaccurate | ✅ Fixed: both docstrings rewritten to measured facts |
| 6 | tests | WARNING | Batch row `completed` had no assertion at all (mutation empirically missed) | ✅ Fixed: case 1 added assertion for batch row + cleanup sum of completed / total upper bound; mutation re-verification failed |
| 7 | tests | WARNING | The bracket fixture failure-mode description was wrong | ✅ Fixed: docstring changed to "silent name-swallow / `[/` raises", and added a `[/x]` case (`skipif win32`) |
| 8 | tests | WARNING | The plan document was out of sync with the implementation in 6 places | ✅ Fixed: §四 case names and parameters, §五 supplemented tools coverage, §1.3 line-number reference, §六 this section |
| 9 | tests | WARNING | README over-promised (no real-time bar under non-TTY, overall row text batch granularity) | ✅ Fixed: text rewritten per measurement (Chinese/English synced); overall row text issue same as #3 |
| 10 | tests | SUGGESTION | `refresh()` depends on live already started (failure causality hard to read) | ✅ Fixed: added `assert progress.live.is_started` |
| 11 | impl | SUGGESTION | `_translate_pending([])` → `max_workers=0` → `ValueError` (pre-existing, already guarded in production) | ⏸ Registered as legacy (change exceeds this round's scope) |



### 6.8 Second-Round Fix: `Ctrl+C` Stack-Trace Governance (2026-10-06)



**User report**: after pressing `Ctrl+C` during `wiki --translate-cmd`, the terminal was flooded with `KeyboardInterrupt` stack traces (the same page repeated 4 times), and only then did `tools.pack: interrupted` appear.



**Root cause (two layers, both measured)**:



1. The console's `Ctrl+C` is broadcast to the **entire process group**; the `tools.translate` subprocess receives it together with the `codebuddy-code` it launched, so the subprocess prints a `KeyboardInterrupt` traceback and exits with code `3221225786` (`0xC000013A` = `STATUS_CONTROL_C_EXIT`);

2. The parent's `_run_translate` treats only "non-zero exit" as a **single-page translation failure**, so it pushes the entire traceback into `error[WIKI-0201]` as the detail, and **continues translating pages** —— even though the user has already interrupted, it still prints one error per remaining page.



**Option (alternatives and rejection)**:



| Option | Conclusion | Rationale |
|---|---|---|
| **A. Subprocess clean exit + parent recognizes interrupt code** (selected) | ✅ | One change each in two places, correct semantics: `tools.translate` catches `KeyboardInterrupt` → one-line message + exit code 130; `wiki._run_translate` converts the interrupt code (130 / `0xC000013A` / signed form / `-SIGINT`) **into `KeyboardInterrupt`**, reusing the existing `outcome.error` → `stop.set()` → cancel queue → CLI 130 channel, no new state field added |
| B. Parent filters detail text (truncate traceback) | ❌ Rejected | Only treats the symptom: still fails page by page, still runs through all pages, user still waits minutes |
| C. Parent uses `CREATE_NEW_PROCESS_GROUP` to isolate the subprocess | ❌ Rejected | Only blocks the single-page subprocess's Ctrl+C; the interrupt between `tools.translate` and `codebuddy-code` remains; and the cross-platform branching is complex |



**Implementation**:



1. `tools/translate/cli.py`: `main` catches `KeyboardInterrupt` → one line to stderr `wiki-translate: interrupted` + returns **130** (no stack trace); `SystemExit` (argparse usage error) is unaffected.

2. `tools/pack/wiki.py`: add `_INTERRUPT_EXIT_CODES`; when `_run_translate` hits it, `raise KeyboardInterrupt` (`from None` semantics: not a translation failure); `translate_via_cmd` and `_run_translate` docstrings synced.

3. README's `Ctrl+C` description unchanged (Chinese/English already promised "clean exit 130, no call stack", fulfilled this round).



**Acceptance**: added 3 groups of cases (interrupt code → `KeyboardInterrupt` and no `error[WIKI-0201]` printed; no more page translation after interrupt and CLI returns 130; `tools.translate` side 130 and no `Traceback`) + full gate.



**Implementation result (2026-10-06)**:



- `tools/translate/cli.py`: `main` wrapped in a `try`, `except KeyboardInterrupt` → one line to stderr `wiki-translate: interrupted` + returns **130**;

- `tools/pack/wiki.py`: added `_INTERRUPT_EXIT_CODES = {130, 0xC000013A, 0xC000013A - 2**32, -2}` (constant comment explains the three sources: Windows / POSIX / self-guarding translators), `_run_translate` raises `KeyboardInterrupt` on a hit;

- Tests: `test_pack_wiki_errors.py` parametrizes 4 interrupt codes; `test_pack_wiki_parallel.py` adds "whole-round abort and no error flood" and "CLI 130" two cases; `test_tools_translate.py` adds "130 and no `Traceback`, no `OUT` written" one case. Measured **89 passed, 1 skipped** (`[/x]` case skipped on Windows).



**End-to-end evidence** (one-off probe, deleted): real subprocess + independent console group + real `CTRL_BREAK_EVENT`, measured **returncode = 3221225786 (= `0xC000013A`, `STATUS_CONTROL_C_EXIT`)** —— exactly matching the rc in the user's log, confirming that this code is the console interrupt's exit code, included in the recognition set. (This probe did not reproduce the traceback: `CTRL_BREAK` goes through `SIGBREAK`, which Python terminates by default; the user's traceback came from `tools.translate` receiving `CTRL_C` → `SIGINT` → default handler, consistent with their log. Reproducing `CTRL_C_EVENT` requires sending it to the foreground process group, which would affect the local session, so it was not done.)



### 6.9 `python-code-review` Skill Review Round (from 2026-10-06, iterative loop)



**Review framework source**: the `code-review-expert` playbook requires loading the `python-code-review` skill first. Master has provided a tracked version (`.trae/skills/python-code-review/`), used directly this round; earlier this session had created a copy under `.codebuddy/skills/` via `skill-creator`, which copy has been deleted, and **the skill under `.trae/skills/` was not modified at all** (the user explicitly required no skill changes). The project-specific review experience distilled this round (authoritative rule source, four-layer traps, gate commands, iteration discipline, mutation discipline) is recorded in this plan and the review record for direct reference in future reviews.



**Round 1 conclusion**: 0 CRITICAL / 7 WARNING / 3 SUGGESTION, all registered in [legacy-issues.md](../../reviews/legacy-issues.md) (numbered R-01…R-11, with description, impact scope, status). Among them, R-01 is a defect **introduced by this round's own fix**, empirically confirmed by probe:



```text

(completed, description shows) per page start:

  completed=0 description=-1 delta=1

  completed=1 description=0  delta=1

  completed=2 description=1  delta=1

final: completed=3 description='translating 3/3 page(s) · 0 batch(es) queued · 1 worker(s)'

```



Root cause: `_description()` is evaluated **as an argument** before `update(overall, advance=1, ...)` (`_ProgressBoard.page_done`), reading the pre-advance count; only the batch-end `batch_finished()` catches the text up. R-03…R-07 are pre-existing defects registered by PR !56 but not disposed of, fixed together this round.



> Registration landing point: this round's findings are registered per `doc-conventions.md` §二 in the independent review record [2026-10-06-pack-wiki-progress-skill-review.md](../../reviews/2026-10-06-pack-wiki-progress-skill-review.md), and `legacy-issues.md` keeps only pointers and process risks (R-11).



### 6.10 Round 3 (read-only review subagent) and Final Gate (2026-10-06)



**Round 2** (main agent reviews its own refactor): found `_PageState.COPIED` and the `has_en_source` parameter had no caller (dead members, R-12, removed); registered R-13 (semantic convention for exit code 130, accepted and documented).



**Round 3** (read-only review subagent, 0 CRITICAL / 5 WARNING / 2 SUGGESTION):



| # | Problem | Disposition |
|---|---|---|
| R-14 | `needs_translation` has zero production callers, yet the refactor added a sentinel constant for it | ✅ docstring truthfully annotates the call surface + registered |
| R-15 | The `finally` comment "never blocks the interrupt path" was empirically disproven (CPython joins the pool threads during teardown, measured 0.6s→3.1s) | ✅ Comment changed to measured facts; truly exiting immediately (daemon worker / `os._exit`) exceeds this round's scope, registered as legacy |
| R-16 | R-05 was only half-fixed: `_emit_mode` restoration is **after** drain, so late messages enter the queue with no one left to take them (probe `residue after run: 1`) | ✅ Changed to **restore the serial strategy before drain**, late messages write to stderr on their own (mutation verification turned red) |
| R-17 | `test_a_late_worker_failure_is_not_dropped` was always true (only asserted the queue API, unrelated to "whether it reaches the terminal") | ✅ Changed to inject the report after a real drain, assert stderr visible + queue empty (mutation verification turned red) |
| R-18 | README "only per-batch rows when redirected" did not match measurement (non-TTY still prints a final progress bar at the end) | ✅ Chinese/English README and §6.3 item 3 rewritten per measurement |
| R-19 / R-20 | The plan gate count was stale, and the `wiki.py:837` line-number reference was invalid | ✅ §6.2 marked as historical snapshot + pointed to this section; line numbers changed to function-based references |



Round 3 also re-checked two key conclusions: the `_translation_state()` refactor is **branch-by-branch equivalent** to before the refactor (verified across all combinations); the two-step `page_done` update showed `lag samples: 0` under a 2-thread × 6000-iteration stress test.



**Final gate (run personally by the main agent, exit code 0)**:



| Command | Result |
|---|---|
| `pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| `pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py tests/test_tools_translate.py` | **93 passed, 1 skipped** (`skipif win32`) |
| `pytest tests/ --cov=yate --cov-fail-under=75` | All green; coverage **91.26%** |
| `pytest tests/test_architecture.py` | **22 passed** |



**Legacy limitations** (not defects, registered): real TTY visual inspection absent (an unattended session cannot deliver SIGINT / visually inspect). Two other items recorded in this section have been disposed of: the exit delay see §6.12 (R-15 located and fully fixed), the branch behind master see R-11 (round 5 `merge master`).



### 6.11 Round 4 (confirmation review): code convergence (2026-10-06)



The 5 WARNING + 2 SUGGESTION fixes of round 3 were independently re-checked to be **all true and mutation-locked** (reverting turns red), with no new defects introduced. Four-scenario probes (normal / all-fail / mid-interrupt / worker-throws) had self-consistent end states: the failure row "exactly once", queue residue 0, `_emit_mode` final value `print`.



Round 4's only WARNING was a **structural defect missed in all four rounds**:



| # | Problem | Disposition |
|---|---|---|
| R-21 | `global _emit_mode; _emit_mode = "collect"` together with `progress.start()`, `ThreadPoolExecutor(...)` are all **before** the `try:`; if any throws, `finally` does not execute → the strategy stays permanently at `"collect"`, and thereafter any translation failure in the process is stuffed into an unread queue (silent error) | ✅ All fallible setup moved into `try`, `pool` null-checked; since this defect cannot be activated from external tests, added an **AST structural guard** (asserts the installation statement and `start()` are inside the `try` body) |
| R-22 | The same failure message rendered two ways (collect goes through rich with ANSI highlight, serial goes through bare print) | ✅ `highlight=False` on drain |
| R-23 | The failure stub in a new case contained a branch that would never trigger (fixture has only 1 page) | ✅ Replaced with an honest success stub |
| R-24 | The queue is module-level and never cleared at the entry, so residue after drain would be printed by the next `run()` | ✅ Drain once on entry |
| R-25 | `--translate-all` with no `--translate-cmd` is a no-op; README did not say so, no case | ✅ Added half a sentence each to Chinese/English + a prompt-row case |
| R-26 | `§6.11` reference dangling, index count inconsistent with per-round summary, R-11 missing from the numbered table | ✅ Added this section, corrected count to 13 WARNING / 13 SUGGESTION, overview table supplemented with R-11 note |
| R-27 | R-10's "accepted" rationale lacked empirical basis (non-reentrant and cross-run contamination still unresolved) | ✅ Registered supplementary note |



**Final gate (run personally by the main agent, exit code 0)**:



| Command | Result |
|---|---|
| `pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| `pytest tests/ --cov=yate --cov-fail-under=75` | **1861 passed, 9 skipped**; coverage **91.27%** |
| `pytest tests/test_architecture.py` | **22 passed** |
| `pytest` (wiki four files) `--cov=tools.pack.wiki --cov=tools.translate` | **96 passed, 1 skipped**; tools side **94%** |



**Convergence conclusion**: converged at the code-fix level (round 1's 7 WARNING → round 4's 0 new; R-21 is a structural defect missed in all four rounds, not a regression). Process risks and accepted items see review record §七 and [legacy-issues.md](../../reviews/legacy-issues.md).



### 6.12 Rounds 5–6: Re-review Unsubmitted Draft and Truly Finish R-15 (2026-10-06)



**Starting point**: the previous session changed `tools/pack/wiki.py` and `tests/test_pack_wiki_errors.py` on R-15 (exit delay after interrupt), **left in the working tree uncommitted**; at the start of this round `git status` showed only these two modifications, while [legacy-issues.md](../../reviews/legacy-issues.md)'s pointer had been booked as "fixed".



**Round 5 (re-review draft, main agent)**: 0 CRITICAL / 2 WARNING / 2 SUGGESTION, with item-by-item evidence and measurement in [review record §五之二](../../reviews/2026-10-06-pack-wiki-progress-skill-review.md):



| # | Problem | Disposition |
|---|---|---|
| R-28 | The cancel signal is process-level global and ANDed with the emit strategy, while the phase teardown changes the strategy back to `print` —— workers polling outside the window never see the signal (the true cause of R-15), and this global is visible to any direct in-process call | ✅ The phase publishes the signal via `threading.local` to the worker that owns the translation (`_run_batch` publishes, teardown clears), and the judgment no longer looks at the emit strategy |
| R-29 | The draft was never run: `stop` was used before creation (`UnboundLocalError`), two cases monkeypatched a non-existent `wiki._active_stage_stop`, the large-page case asserted `startswith("# en ")` which also held for empty pages (always true) | ✅ All corrected; the large-page case changed to echo the sha256 + length of the decoded content |
| R-30 | The `stop` field the draft added to `_ProgressBoard` and the parameter of `_run_batch` are the same object (same kind as R-08) | ✅ Removed the field |
| R-31 | The stdin/stdout encoding contract was never written down (parent writes UTF-8, hook decodes by local encoding → garbled) | ⏸ Accepted, supplemented in round 6 docs |



Incidental fix: pipe ownership (`communicate()` closes `Popen.stdin` on the first call with no input, so the writing thread and main thread would share one pipe) changed to the writer setting `proc.stdin = None` immediately after taking the pipe.

**Booking caliber**: A/B measured 3/3 full-page deliveries (224 KB → 233484 bytes, including CRLF expansion); this line is **hardening** rather than fixing an observable truncation; the draft comment's "measured truncation / surrogate appeared" was wrong (the surrogate came from the subprocess decoding by local encoding, a probe artifact), corrected in code and case comments.



**Round 6 (confirmation re-check, main agent)**: 0 CRITICAL / 0 WARNING / 1 SUGGESTION —— R-32 (supplement the UTF-8 encoding contract for `--translate-cmd` in Chinese/English README) was fixed.



**New guard**: `test_a_torn_down_stage_kills_the_child_its_worker_is_waiting_for` is the first end-to-end guard on this chain (a fake subprocess never answers, only the worker kills it itself). Mutation M1 (remove the signal publication) turned red on measurement; mutation M2 (switch back to "global + AND `collect`") **did not turn red** —— the local teardown window is about 100 ms wide, and the worker's 0.2 s polling may still fall into the window; the old design's exposure surface can only be proven by on-site measurement, truthfully registered as legacy.



**Gate (run personally by the main agent, exit code 0)**:



| Command | Result |
|---|---|
| `pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| `pytest tests/ --cov=yate --cov-fail-under=75` | **1933 passed, 9 skipped** in 417.25s; coverage **91.26%** |
| `pytest tests/test_architecture.py` (run together with the wiki four files) | **125 passed, 1 skipped** |
| `pytest` (wiki four files) `--cov=tools.pack.wiki --cov=tools.translate` | **103 passed, 1 skipped**; tools side **94%** (`wiki.py` 96%) |



## VII. Risks and Rollback



| Risk | Mitigation | Rollback |
|---|---|---|
| Worker touches rich progress object → visual tearing (**not a crash**: the writing side holds `Progress._lock`, the rendering side holds `Live._lock`, which are **two different locks**, so a frame may capture a snapshot where one row has advanced and another has not) | rich 15.0.0 source evidence + probe measurement; the concurrency case `test_concurrent_workers_keep_the_progress_rows_consistent` nails down "no dropped pages / no double counting" | `git reset --hard master` |
| Callback double-advancement causes progress > 100% | S1 step 3 removes the main-loop advance; cases assert the sum of each row's completed == total page count and does not exceed total | Same as above |
| Page name containing `[` triggers `MarkupError` | `rich.markup.escape` + S2 bracket fixture | Same as above |
| Real TTY visual inspection absent during unattended periods | Under non-TTY rich does not render, which is existing behavior; page-level advancement is covered by injection assertions | Same as above |



Rollback path: single branch `fix/pack-wiki-progress-refresh`, `git reset --hard master` or delete the branch/worktree.



## VIII. Data Flow (after change)



```mermaid

flowchart TD

    P["_prepare_pages -> plans"] --> C["chunk_pages(<=10)"]

    C --> W["ThreadPoolExecutor(max_workers=resolve_jobs)"]

    W --> R["_run_batch: page_started(i, page) / page_done(i)"]

    R -->|rich RLock| PR["Progress.advance(overall & batch i)"]

    R -->|collect mode| F["_COLLECTED_FAILURES"]

    W --> AC["main thread as_completed(future)"]

    AC -->|outcomes| W2["write en page / manifest digest / permanent failure row"]

    AC --> PR2["progress.update(overall, description=queued/worker)"]

    F --> FIN["finally: stop.set / shutdown / progress.stop / print failure row"]

```



Invariant: writing to disk, the permanent row, and `Ctrl+C` propagation still happen only on the main thread (the `W2` / `FIN` edges).
