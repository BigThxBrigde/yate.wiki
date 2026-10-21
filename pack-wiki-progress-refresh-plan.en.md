# pack wiki progress real-time refresh fix plan (issue IKJPEK comments)

> **Source record** (`doc-conventions.md` §二.2 requires recording ↔ plan cross-links):

> [2026-10-06-pack-wiki-progress-skill-review.md](../reviews/2026-10-06-pack-wiki-progress-skill-review.md)

> —— The three rounds of review findings, empirical evidence, and item-by-item status in §6.9/§6.10 of this plan are all registered in that record;

> [2026-10-05-pr56-pack-wiki-parallel-ai-review.md](../reviews/2026-10-05-pr56-pack-wiki-parallel-ai-review.md)

> —— The AI teammate review of the prior PR !56 (its P1–P4 are implemented by §6.7 R-03…R-06 of this plan).

>

> Branch: `fix/pack-wiki-progress-refresh` (worktree: repo sibling directory `../yate-pack-wiki-progress`)

> Issue: <https://gitee.com/jermaine/yate/issues/IKJPEK> comments

> [`note_51450440`](https://gitee.com/jermaine/yate/issues/IKJPEK#note_51450440) (2026-10-05 22:42:11 +08:00)

> Status: **Plan approved, code converged (round 6 wrap-up complete), pending merge**

## I. Problem (user's verbatim comment and root cause)

> **The task progress of each batch does not refresh in real time; it only goes from 0 to 100, and the progress needs to be refreshed in real time.**

### 1.1 Symptom

When running `python -m tools.pack wiki --translate-cmd ...` for parallel translation, each batch's progress line **stays at 0%** until the entire batch finishes translating, then jumps instantly to 100%; the overall progress line behaves the same way.

A single page takes ~14–22 s, with `BATCH_SIZE = 10`, so a line may sit still for ~200 s before changing.

### 1.2 Root cause (evidence: `tools/pack/wiki.py`)

`_translate_pending()` consumes `Future[list[_PageOutcome]]` **batch by batch** using `as_completed()`: page-level results are only traversed by the main thread after the entire batch future completes. `progress.advance(overall)` / `progress.advance(batch_tasks[index])` are both called per page while traversing the outcomes — i.e. the advancement timing is locked by the batch boundary. The worker only runs `translate_via_cmd` and never touches the progress object.

### 1.3 Incidentally fulfilled documentation promise

Both `README.md` / `README.zh.md` state in the wiki section that the progress bar "shows the current page name and overall progress", but the batch line description is always `batch i/n` — **the current page name was never shown**. This round fulfills it together (the original issue requirement also includes "the task currently being executed"). The earlier source of this promise is in the progress bar section of [wiki-translate-progress-plan.md](wiki-translate-progress-plan.md).

## II. Goals and non-goals

### Goals

1. **Page-level real-time advancement**: the batch line and the overall line **immediately +1 on each page completion**, no longer jumping at batch end;

2. **Current page name**: the batch line description shows in real time the page being translated (markup-escaped, so page names containing square brackets don't crash with `MarkupError`);

3. **Invariant preserved**: writing to disk, the permanent failure line, error propagation, and the `Ctrl+C` → 130 path remain **the sole responsibility of the main thread**; the worker only additionally touches one thread-safe progress object.

### Non-goals

- Not fixing the P1–P4 registered in the PR !56 review (error code precision, `_emit_mode` global race, duplicate judgment):

  the user only asked for progress refresh this time; P3 involves failure-line wrap-up and is registered separately;

- Not changing `BATCH_SIZE` (the issue hard-requires ≤ 10 pages per batch) nor the `CPU × 2` concurrency ceiling;

- Not changing the existing behavior where rich does not render under non-TTY (redirected / CI).

## III. Alternative approaches and rejection reasons

| Approach | Conclusion | Reason |
|---|---|---|
| **B. worker page-level callback directly advances rich progress** (selected) | ✅ Adopted | Probe empirical test (rich `Progress` internally guards `update`/`advance` with `RLock`): while the batch is still running, the batch line `completed` already advances to 1, 2, and the final count is exact; changes are confined to the single file `wiki.py`, and the `Ctrl+C` path is untouched |
| A. worker → `queue.Queue` → main thread drain (`wait(timeout=)` polling) | ❌ Rejected | Preserves the strict invariant of "only the main thread touches the terminal", but requires rewriting the `as_completed` main loop and re-verifying the `Ctrl+C` race and queue-close semantics — the benefit doesn't match the risk |
| C. one task line per page | ❌ Rejected | 162 pages → 162 lines, terminal noise explosion, violating "sparse is better than dense" |
| D. shrink `BATCH_SIZE` to 1 | ❌ Rejected | Directly violates the issue's hard requirement of "at most 10 pages per batch", and amplifies batch-scheduling overhead |

### 3.1 Probe empirical basis

`_probe_progress.py` (one-off, deleted): 2 threads each advancing 3 pages, each page `sleep(0.05)`, the `(batch, completed)` snapshot sequence was `[(2,0),(1,0),(1,1),(2,1),(2,2),(1,2)]` — advancement is seen while the batch is still running; `final overall = 6`, each of the two batches `3`, the count is exact with no duplication.

## IV. Implementation plan

The working directory is always the worktree root, interpreter `.venv\Scripts\python.exe`.

### S1 · `tools/pack/wiki.py` (core)

1. Add `_ProgressBoard` (dataclass: `progress` / `overall` / `batch_tasks` / `batch_count` / `total_pages` / `workers` / `queued`), with three methods:

   - `page_started(index, page)`: change the batch line description to

     `batch {i}/{n} · {escape(page.en_target)}` (page name escaped);

   - `page_done(index)`: batch line `advance(1)` + overall line

     `update(advance=1, description=...)`, moving both lines simultaneously;

   - `batch_finished()`: the main thread decrements `queued` and refreshes the overall line text;

2. `_run_batch(...)` adds params `index` and `board`: call `page_started` **before** each page starts, and `page_done` **after** completion (a failed page also advances, closing the total count); both callbacks share the same `try` with the translation, and any exception is uniformly returned as the outcome value to the main thread;

3. `_translate_pending(...)`: the main loop **removes** the page-level `progress.advance` (now the board's responsibility), the `queued` count is changed to `board.batch_finished()`; the submit loop is changed to iterate over the keys of `batch_tasks`, so the "batch number → task line" mapping has a single source (eliminating index misalignment);

4. Update the docstrings of `_ProgressBoard` / `_run_batch` / `_translate_pending` and the module: faithfully describe "only the main thread touches the terminal and file system; page-level progress is advanced by the worker via the rich lock", and correct the wrong premise in the existing docstring that "an exception escaping would leave the future permanently pending" (empirically `_WorkItem.run` always does `set_exception`).

Acceptance:

```powershell

.venv\Scripts\python.exe -m pyright tools/pack/wiki.py

.venv\Scripts\python.exe -m pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py -q

```

### S2 · `tests/test_pack_wiki_parallel.py` (regression nails)

1. `test_batch_progress_advances_page_by_page_while_a_batch_runs`: inject a real `Progress`, fake translation snapshots the overall line and batch-1 line's `completed` at the start of each call; assert that both are already ≥ 1 when the 2nd page starts, and at wrap-up assert that the sum of each line's `completed` == `PAGE_COUNT` and does not exceed total;

2. `test_concurrent_workers_keep_the_progress_rows_consistent`: `jobs=2` + Barrier to prove genuine concurrency, assert no dropped pages / no duplicate counting;

3. `test_failed_page_still_advances_the_progress_rows`: a failed page still advances (total count closed), nailing the docstring promise;

4. `test_batch_row_names_the_page_in_flight_and_escapes_markup`: assert the batch line description contains the escaped page name, and that the rendered result restores to a literal (risk of silently swallowing the name);

5. `test_batch_row_survives_a_closing_markup_tag_in_the_page_name`: `bracket[/x]` fixture (`skipif win32`), covering the only form that truly raises `MarkupError`.

Acceptance:

```powershell

.venv\Scripts\python.exe -m pytest tests/test_pack_wiki_parallel.py -q

```

### S3 · Documentation backfill and wrap-up

- This plan §VI execution record, real gate numbers;

- `README.md` / `README.zh.md`: align the progress bar description with the implementation (page name + page-level real-time advancement);

- Full gate (§V) and commit (no push).

## V. Acceptance gate (wrap-up run personally by the main agent)

| Command | Pass criteria |
|---|---|
| `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | 0 errors |
| `.venv\Scripts\python.exe -m pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py -q` | all green |
| `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | 22 passed |
| `.venv\Scripts\python.exe -m pytest tests/ -q` | all green |
| `.venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov-fail-under=75` | ≥ 75% |
| `.venv\Scripts\python.exe -m pytest tests/test_pack_wiki*.py --cov=tools.pack.wiki --cov-report=term` | this round's changes are in `tools/`, `--cov=yate` gives zero signal for it, hence supplement the tools-side number (empirically **95%**) |

## VI. Execution record (2026-10-05 ~ 2026-10-06, executed and reviewed personally by the main agent)

### 6.1 Deliverables

| Commit | Content |
|---|---|
| `20ff035` | `fix(pack)`: page-level callback `_progress_reporter()` + `_run_batch` new callback + main loop removes end-of-batch advance |
| `73c8cb2` | `tests(pack)`: two regression cases (page-level advancement discrimination / page name and markup escaping) |
| `95ab4fa` | `docs(pack)`: Chinese & English README aligned + removed dead param + this doc backfilled |
| (review round) | `fix(pack)`: `_progress_reporter` → `_ProgressBoard` (single key source, callback in try, overall line text synced in real time) |
| (review round) | `tests(pack)`: batch line assertion, concurrency consistency, failed-page counting, `[/x]` markup case |
| (review round) | `docs(pack)`: README wording tightened again + §IV/§V/§VI/§VII aligned with implementation |

### 6.2 Gate empirical test (worktree sandbox, all exit codes 0)

> The table below is a **historical snapshot**, not the current value; see §6.10 for the latest gate numbers.

| Command | Result |
|---|---|
| `pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| `pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py` | **65 passed** in 11.44s |
| `pytest tests/test_architecture.py` | **22 passed** in 3.45s |
| `pytest tests/ --cov=yate --cov-fail-under=75` | **1845 passed, 8 skipped** in 450.90s; coverage **91.27%** (threshold 75%) |

### 6.3 Deviations from plan (with empirical basis)

1. **S2's driving method changed to the public entry point**: the plan said "tests drive `_prepare_pages` + `_translate_pending` directly"; empirically pyright strict **enables `reportPrivateUsage`** (6 errors: `"_prepare_pages" is private…`, `list[object]` not assignable to `Sequence[_PagePlan]`). Changed to drive via the public `wiki.run()`, injecting the display object via `monkeypatch.setattr(wiki, "Progress", factory)` (module-level symbol, same avoidance technique as existing tests); the case semantics and discrimination are unchanged.

   (A review member once reported "directly calling private functions gives pyright 0 errors", contradicting the main agent's empirical test; their conclusion was based on a modified code version and did not reproduce the old version — **the main agent's empirical test prevails**.)

2. **Removed the `progress` injection param of `_translate_pending`**: due to deviation 1, this param has no caller on either the production or test side, becoming a dead param, so it was removed (to avoid signature rot), and the docstring was updated to delete the corresponding description.

3. **README wording tightened in two rounds**: the first version added an "interactive terminal" qualifier; the review round removed unconditional phrasing like "all refreshes in real time" per empirical evidence. A third-round correction: under non-TTY, rich **still renders one final frame at `Live.stop()`** (main-agent re-verification probe: `translating 25/25 … 100%` — 3 batch lines, after the per-batch lines), so the wording is "no real-time refresh, prints one final progress bar at the end" (review R-18).

### 6.4 Negative演练 (discrimination evidence)

| Round | Drill | Result |
|---|---|---|
| First round · pre-change | removed `page_done`'s `progress.advance` | `test_batch_progress_advances_page_by_page…` failed: `assert 0 == 1` |
| First round · post-change | same as above | also failed (re-verified after changing the driving method to the public entry point) |
| Review round | only advance the overall line, removed batch-line `advance` | case 1 **and** the concurrency case failed simultaneously (the original implementation missed this, now closed) |
| Review round | `page_done` set to no-op | first-round case failed (same kind as above) |

### 6.5 Review conclusion (first round, main-agent self-check)

- Main agent checked item by item against `architecture-boundaries.md` §五 and `python-coding-style.md` §五: no new `Protocol` / `TYPE_CHECKING` / `Any`, `tools/` keeps the existing `print` convention (not the R12 tracing scope of `yate/`), docstrings are prose-style and reference paths correctly;

- Re-checked the three counting paths: a translation-failed page **advances**, a worker-exception-throwing page **does not advance**, and an unstarted page after an early `stop` break **does not advance**;

- The `Ctrl+C` path is unchanged: both interruption cases pass in the full suite.

### 6.6 Sub-agent review (two rounds of read-only review, **non-zero output**)

> Correction: the first version of this section recorded "two members with zero output", which was a misjudged death by the main agent before the reports below were delivered; both reports were actually produced and adopted (see §6.7 disposition table).

- `reviewer-impl` (`tools/pack/wiki.py`): 0 CRITICAL / 2 WARNING / 6 SUGGESTION.

  Key evidence: rich **15.0.0**'s `Progress.advance`/`update` only modify in-memory fields inside `Progress._lock`, do not trigger rendering; terminal writes only happen in rich's own refresh thread; `_RefreshThread.run` has no `try/except` (rendering exceptions freeze the display); `_WorkItem.run` always does `set_exception` (the "future permanently pending" premise is wrong).

- `reviewer-tests` (tests / README / plan): 0 CRITICAL / 3 WARNING + README over-promise / 6 SUGGESTION. Key empirical test: when mutating "only advance the overall line", the two new cases were still all green (missed judgment); `bracket[name]` under rich is **silently swallowing the name** rather than `MarkupError`, raising requires `[/` (Windows filenames unreachable); rich does zero rendering during non-TTY runs.

### 6.7 Review-round disposition table

| # | Source | Level | Problem | Disposition |
|---|---|---|---|---|
| 1 | impl | WARNING | `page_started` is outside the `try`, an escaping exception would bypass `stop.set()` and the cancellation logic | ✅ Fixed: callbacks moved into `try`, exceptions uniformly go through the outcome channel; single key source (submit iterates `batch_tasks`) |
| 2 | impl | WARNING | the two `advance` calls are non-atomic / progress exceptions are misreported as translation failures | ◑ Partially fixed: after single key source this path is only reachable on rich defects; (ii) independent failure semantics **registered as legacy** (adding a new warning channel is over-defensive) |
| 3 | impl | SUGGESTION | overall line text still refreshes by batch, contradicting the real-time bar | ✅ Fixed: `_ProgressBoard._description()` refreshed in real time by `page_done` |
| 4 | impl | SUGGESTION | failed-page / exception-page counting has no test coverage | ✅ Fixed: `test_failed_page_still_advances_the_progress_rows` |
| 5 | impl | SUGGESTION | "future permanently pending" premise wrong; markup failure-mode description inaccurate | ✅ Fixed: both docstrings rewritten to empirical facts |
| 6 | tests | WARNING | batch-line `completed` has no assertion at all (mutation empirical test missed it) | ✅ Fixed: case 1 adds assertion on batch line + wrap-up completed sum/upper bound of total; mutation re-test fails |
| 7 | tests | WARNING | bracket fixture failure-mode description wrong | ✅ Fixed: docstring changed to "silently swallows name / `[/` raises", and added `[/x]` case (`skipif win32`) |
| 8 | tests | WARNING | plan doc out of sync with implementation in 6 places | ✅ Fixed: §IV case names and params, §V supplements tools coverage, §1.3 line-number references, §VI this section |
| 9 | tests | WARNING | README over-promise (no real-time bar under non-TTY, overall-line text batch granularity) | ✅ Fixed: wording rewritten per empirical evidence (zh/en synced); overall-line text issue same as #3 |
| 10 | tests | SUGGESTION | `refresh()` depends on live already started (failure causality hard to read) | ✅ Fixed: added `assert progress.live.is_started` |
| 11 | impl | SUGGESTION | `_translate_pending([])` → `max_workers=0` → `ValueError` (pre-existing, already blocked in production) | ⏸ Registered as legacy (change exceeds this round's scope) |

### 6.8 Second-round fix: `Ctrl+C` stack trace governance (2026-10-06)

**User report**: after pressing `Ctrl+C` while `wiki --translate-cmd` is running, the terminal is flooded with `KeyboardInterrupt` stack traces (the same page repeated 4 times), and only then does `tools.pack: interrupted` appear.

**Root cause (two layers, both empirically evidenced)**:

1. The console's `Ctrl+C` is broadcast to **the entire process group**; the `tools.translate` subprocess receives it together with the `codebuddy-code` it started, so the subprocess prints a `KeyboardInterrupt` traceback and exits with code `3221225786` (`0xC000013A` = `STATUS_CONTROL_C_EXIT`);

2. The parent's `_run_translate` only treats "non-zero exit" as **a single-page translation failure**, so it prints the entire traceback as the detail into `error[WIKI-0201]`, and **continues translating pages** — the user has already interrupted, yet an error is still printed for each of the remaining pages.

**Approach (alternatives and rejection)**:

| Alternative | Conclusion | Reason |
|---|---|---|
| **A. subprocess clean exit + parent recognizes interrupt code** (selected) | ✅ | change one place in each of two spots, semantics correct: `tools.translate` catches `KeyboardInterrupt` → one-line hint + exit code 130; `wiki._run_translate` converts the interrupt code (130 / `0xC000013A` / signed form / `-SIGINT`) **into `KeyboardInterrupt`**, reusing the existing `outcome.error` → `stop.set()` → cancel queue → CLI 130 channel, no new state field added |
| B. parent filters detail text (truncates traceback) | ❌ Rejected | only treats the symptom: still fails per page, still runs all pages, user still waits minutes |
| C. parent uses `CREATE_NEW_PROCESS_GROUP` to isolate the subprocess | ❌ Rejected | only blocks the single-page subprocess's `Ctrl+C`; the interrupt between `tools.translate` and `codebuddy-code` remains; and cross-platform branching is complex |

**Implementation**:

1. `tools/translate/cli.py`: `main` catches `KeyboardInterrupt` → one line on stderr `wiki-translate: interrupted` + returns **130** (no stack); `SystemExit` (argparse usage error) unaffected.

2. `tools/pack/wiki.py`: add `_INTERRUPT_EXIT_CODES`, `_run_translate` raises `KeyboardInterrupt` on a hit (`from None` semantics: not a translation failure); docstrings of `translate_via_cmd` and `_run_translate` synced.

3. README's `Ctrl+C` description unchanged (zh/en already promised "clean exit 130, no call stack", fulfilled this round).

**Acceptance**: added 3 groups of cases (interrupt code → `KeyboardInterrupt` and does not print `error[WIKI-0201]`; no further page translation after interrupt and CLI returns 130; `tools.translate` side 130 and no `Traceback`)

- Full gate.

**Implementation result (2026-10-06)**:

- `tools/translate/cli.py`: `main` wrapped entirely in `try`, `except KeyboardInterrupt` → one line on stderr `wiki-translate: interrupted` + returns **130**;

- `tools/pack/wiki.py`: added `_INTERRUPT_EXIT_CODES = {130, 0xC000013A, 0xC000013A - 2**32, -2}` (constant comments explain the three sources: Windows / POSIX / self-guarding translators), `_run_translate` raises `KeyboardInterrupt` on a hit;

- Tests: `test_pack_wiki_errors.py` parametrizes 4 interrupt codes; `test_pack_wiki_parallel.py` adds "whole-round abort and no error flooding" and "CLI 130" two cases; `test_tools_translate.py` adds one "130 and no `Traceback`, does not write `OUT`". Empirically **89 passed, 1 skipped** (`[/x]` case skipped on Windows).

**End-to-end evidence** (one-off probe, deleted): real subprocess + independent console group + real `CTRL_BREAK_EVENT`, empirically **returncode = 3221225786 (= `0xC000013A`, `STATUS_CONTROL_C_EXIT`)** — exactly matching the rc in the user's log, confirming this code is the console interrupt's exit code, included in the recognition set. (This probe did not reproduce the traceback: `CTRL_BREAK` goes through `SIGBREAK`, which Python terminates directly by default; the user's traceback came from `tools.translate` receiving `CTRL_C` → `SIGINT` → default handler, consistent with their log. Reproducing `CTRL_C_EVENT` requires sending it to the foreground process group, which would affect the local session, so it was not done.)

### 6.9 `python-code-review` skill review round (from 2026-10-06, iterative loop)

**Review framework source**: the `code-review-expert` playbook requires loading the `python-code-review` skill first. master has provided a tracked version (`.trae/skills/python-code-review/`), used directly this round; earlier in this session a copy was once created under `.codebuddy/skills/` via `skill-creator`, which copy has been deleted, **the skill under `.trae/skills/` was not modified at all** (the user explicitly required not modifying skills).

The project-specific review experience distilled this round (authoritative rule source, four-layer traps, gate commands, iteration discipline, mutation discipline) is recorded in this plan and the review record, for direct reference in subsequent reviews.

**Round 1 conclusion**: 0 CRITICAL / 7 WARNING / 3 SUGGESTION, all registered to [legacy-issues.md](../../reviews/legacy-issues.md) (numbered R-01…R-11, with description, impact scope, status). Among them R-01 is a defect **introduced by this round's own fix**, empirically evidenced by probe:

```text

(completed, description shows) per page start:

  completed=0 description=-1 delta=1

  completed=1 description=0  delta=1

  completed=2 description=1  delta=1

final: completed=3 description='translating 3/3 page(s) · 0 batch(es) queued · 1 worker(s)'

```

Root cause: `_description()` is evaluated **as an argument** before `update(overall, advance=1, ...)` (`_ProgressBoard.page_done`), reading the count before advancement; only the end-of-batch `batch_finished()` catches the text up. R-03…R-07 are original defects registered by PR !56 but not disposed of, fixed together this round.

> Registration landing point: this round's findings are registered per `doc-conventions.md` §二 in the independent review record [2026-10-06-pack-wiki-progress-skill-review.md](../../reviews/2026-10-06-pack-wiki-progress-skill-review.md), `legacy-issues.md` keeps only pointers and process risks (R-11).

### 6.10 Round 3 (read-only review sub-agent) and final gate (2026-10-06)

**Round 2** (main agent reviews its own refactor): found `_PageState.COPIED` and the `has_en_source` param have no caller (dead members, R-12, removed); registered R-13 (semantic convention of exit code 130, accepted and documented).

**Round 3** (read-only review sub-agent, 0 CRITICAL / 5 WARNING / 2 SUGGESTION):

| # | Problem | Disposition |
|---|---|---|
| R-14 | `needs_translation` has zero production callers, yet the refactor added a sentinel constant for it | ✅ docstring honestly marks the call surface + registered |
| R-15 | the `finally` comment "never blocks the interrupt path" is empirically falsified (CPython joins pool threads on teardown, empirically 0.6s→3.1s) | ✅ comment changed to empirical facts; truly exiting immediately (daemon worker / `os._exit`) exceeds this round's scope, registered as legacy |
| R-16 | R-05 only half-fixed: `_emit_mode` restoration is **after** the drain, late messages enter the queue with no one fetching them (probe `residue after run: 1`) | ✅ changed to **restore serial strategy before drain**, late messages self-write to stderr (mutation verification turns red) |
| R-17 | `test_a_late_worker_failure_is_not_dropped` is always true (only asserts queue API, unrelated to "whether it reaches the terminal") | ✅ changed to inject the report after a real drain, assert stderr visible + queue empty (mutation verification turns red) |
| R-18 | README "only per-batch lines when redirected" contradicts empirical evidence (non-TTY still prints one final progress bar at end) | ✅ zh/en README and §6.3 item 3 rewritten per empirical evidence |
| R-19 / R-20 | plan gate count outdated, `wiki.py:837` line-number reference stale | ✅ §6.2 marked as historical snapshot + points to this section; line numbers changed to function-based references |

Round 3 also re-verified two key conclusions: the `_translation_state()` refactor is **branch-equivalent** to before the refactor (full combination check); the `page_done` two-step update under 2 threads × 6000 iterations stress test had `lag samples: 0`.

**Final gate (run personally by main agent, exit code 0)**:

| Command | Result |
|---|---|
| `pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| `pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py tests/test_tools_translate.py` | **93 passed, 1 skipped** (`skipif win32`) |
| `pytest tests/ --cov=yate --cov-fail-under=75` | all green; coverage **91.26%** |
| `pytest tests/test_architecture.py` | **22 passed** |

**Legacy limitations** (not defects, registered): real-TTY visual verification absent (an unattended session cannot deliver SIGINT / visually verify). Two other items disposed of in this section: exit delay see §6.12 (R-15 located and fully fixed), branch behind master see R-11 (round 5 `merge master`).

### 6.11 Round 4 (confirmatory review): code convergence (2026-10-06)

Round 3's 5 WARNING + 2 SUGGESTION fixes, independently re-reviewed, are **all genuine and mutation-locked** (reverting turns red), introducing no new defects. The four-scenario probe (normal / all-fail / mid-interrupt / worker-throws-exception) end states are self-consistent: failure line "exactly once", queue residue 0, `_emit_mode` final value `print`.

Round 4's only WARNING is a **structural defect missed in all four rounds**:

| # | Problem | Disposition |
|---|---|---|
| R-21 | `global _emit_mode; _emit_mode = "collect"` along with `progress.start()`, `ThreadPoolExecutor(...)` are all **before** the `try:`; if any throws, `finally` doesn't execute → strategy permanently stuck at `"collect"`, after which any translation failure in the process gets stuffed into an unread queue (silent error) | ✅ all fallible setup moved into `try`, `pool` null-checked; since this defect can't be activated by an external test, added an **AST structural guard** (asserts the install statement and `start()` are inside the `try` body) |
| R-22 | same failure message rendered two ways (collect goes through rich with ANSI highlight, serial goes through bare print) | ✅ `highlight=False` on drain |
| R-23 | the failing stub in the new case contains a branch that never triggers (fixture has only 1 page) | ✅ replaced with an honest success stub |
| R-24 | the queue is module-level and never cleared at the entry, residue after drain gets printed by the next `run()` | ✅ drain once on entry |
| R-25 | `--translate-all` with no `--translate-cmd` is a no-op, README doesn't say so, no case | ✅ half a sentence added to zh/en + a hint-line case |
| R-26 | `§6.11` reference dangling, index count inconsistent with per-round summary, R-11 missing from the numbered table | ✅ added this section, count corrected to 13 WARNING / 13 SUGGESTION, overview table supplemented with R-11 note |
| R-27 | R-10 "accept" rationale lacks empirical basis (non-reentrancy and cross-run flavor contamination still unresolved) | ✅ registered supplementary note |

**Final gate (run personally by main agent, exit code 0)**:

| Command | Result |
|---|---|
| `pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| `pytest tests/ --cov=yate --cov-fail-under=75` | **1861 passed, 9 skipped**; coverage **91.27%** |
| `pytest tests/test_architecture.py` | **22 passed** |
| `pytest` (wiki four files) `--cov=tools.pack.wiki --cov=tools.translate` | **96 passed, 1 skipped**; tools side **94%** |

**Convergence conclusion**: converged at the code-fix level (round 1's 7 WARNING → round 4's 0 new; R-21 is a structural defect missed in all four rounds, not a regression). Process risks and accepted items see review record §七 and [legacy-issues.md](../../reviews/legacy-issues.md).

### 6.12 Rounds 5–6: re-review uncommitted draft and truly finish R-15 (2026-10-06)

**Starting point**: the previous session changed `tools/pack/wiki.py` and `tests/test_pack_wiki_errors.py` on R-15 (exit delay after interrupt), **left in the working tree uncommitted**; at the start of this round `git status` showed only these two modifications, while [legacy-issues.md](../../reviews/legacy-issues.md)'s pointer had already been accounted as "fixed".

**Round 5 (re-review draft, main agent)**: 0 CRITICAL / 2 WARNING / 2 SUGGESTION, per-item evidence and empirical tests see [review record §五之二](../../reviews/2026-10-06-pack-wiki-progress-skill-review.md):

| # | Problem | Disposition |
|---|---|---|
| R-28 | the cancellation signal is process-level global and ANDed with the emit strategy, while phase wrap-up switches the strategy back to `print` — workers polling outside the window never see the signal (the true cause of R-15), and this global is visible to any direct call within the process | ✅ phase publishes the signal via `threading.local` to the worker that owns that translation (`_run_batch` publishes, wrap-up clears), judgment no longer looks at the emit strategy |
| R-29 | the draft was never run: `stop` used before creation (`UnboundLocalError`), two cases monkeypatched a non-existent `wiki._active_stage_stop`, the large-page case asserting `startswith("# en ")` also holds for empty pages (always true) | ✅ all fixed; large-page case changed to echo the sha256 + length of the decoded content |
| R-30 | the `stop` field the draft added to `_ProgressBoard` is the same object as `_run_batch`'s param (same kind as R-08) | ✅ removed field |
| R-31 | the stdin/stdout encoding contract was never documented (parent writes UTF-8, the hook decodes by local encoding → garbled) | ⏸ Accepted, documented in round 6 |

Incidental fix: pipe ownership (`communicate()` closes `Popen.stdin` on first call with no input, so the writer thread and main thread would share one pipe) changed so the writer sets `proc.stdin = None` immediately after taking the pipe.

**Accounting caliber**: A/B empirically delivered 3/3 full pages (224 KB → 233484 bytes, including CRLF expansion); this line is **hardening** rather than fixing observable truncation; the draft comment's "empirically truncated / surrogate appears" was wrong (the surrogate came from the subprocess decoding by local encoding, a probe artifact), corrected in code and case comments.

**Round 6 (confirmatory re-review, main agent)**: 0 CRITICAL / 0 WARNING / 1 SUGGESTION — R-32 (zh/en README's `--translate-cmd` supplements the UTF-8 encoding contract) fixed.

**New guard**: `test_a_torn_down_stage_kills_the_child_its_worker_is_waiting_for` is the first end-to-end guard on this chain (a fake subprocess never answers, only the worker itself kills it). Mutation M1 (remove signal publishing) empirically turns red; mutation M2 (switch back to "global + AND `collect`") **does not turn red** — the local wrap-up window is about 100 ms wide, and the worker's 0.2 s polling may still fall into the window; the old design's exposure surface can only be proven by on-site measurement, honestly registered as legacy.

**Gate (run personally by main agent, exit code 0)**:

| Command | Result |
|---|---|
| `pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| `pytest tests/ --cov=yate --cov-fail-under=75` | **1933 passed, 9 skipped** in 417.25s; coverage **91.26%** |
| `pytest tests/test_architecture.py` (run together with the wiki four files) | **125 passed, 1 skipped** |
| `pytest` (wiki four files) `--cov=tools.pack.wiki --cov=tools.translate` | **103 passed, 1 skipped**; tools side **94%** (`wiki.py` 96%) |

## VII. Risks and rollback

| Risk | Mitigation | Rollback |
|---|---|---|
| worker touching the rich progress object → visual tearing (**not a crash**: the write side holds `Progress._lock`, the render side holds `Live._lock`, which are **two different locks**, so a frame may capture a snapshot where one line has advanced and another hasn't) | rich 15.0.0 source evidence + probe empirical test; the concurrency case `test_concurrent_workers_keep_the_progress_rows_consistent` nails "no dropped pages / no duplicate counting" | `git reset --hard master` |
| callback double-advancement causing progress over 100% | S1 step 3 removes main-loop advance; case asserts sum of each line's `completed` == total page count and does not exceed total | same as above |
| page name containing `[` triggers `MarkupError` | `rich.markup.escape` + S2 bracket fixture | same as above |
| real-TTY visual verification absent during unattended period | under non-TTY rich does not render, which is existing behavior; page-level advancement is covered by injected assertions | same as above |

Rollback path: single branch `fix/pack-wiki-progress-refresh`, `git reset --hard master` or delete the branch/worktree.

## VIII. Data flow (after changes)

```mermaid

flowchart TD

    P["_prepare_pages -> plans"] --> C["chunk_pages(<=10)"]

    C --> W["ThreadPoolExecutor(max_workers=resolve_jobs)"]

    W --> R["_run_batch: page_started(i, page) / page_done(i)"]

    R -->|rich RLock| PR["Progress.advance(overall & batch i)"]

    R -->|collect mode| F["_COLLECTED_FAILURES"]

    W --> AC["main thread as_completed(future)"]

    AC -->|outcomes| W2["write en page / manifest digest / permanent failure line"]

    AC --> PR2["progress.update(overall, description=queued/worker)"]

    F --> FIN["finally: stop.set / shutdown / progress.stop / print failure line"]

```

Invariant: writing to disk, permanent lines, and `Ctrl+C` propagation still happen only on the main thread (the `W2` / `FIN` two edges).
