# PR !59 Review Fix Plan (pack wiki progress refresh branch)

> **Source record** (`doc-conventions.md` §二.2 requires recording ↔ plan cross-links):

> [2026-10-06-pr59-pack-wiki-refresh-ai-review.md](../reviews/2026-10-06-pr59-pack-wiki-refresh-ai-review.md)

> —— The original summary, evidence collection, and item-by-item adjudication of this round's 1 blocker + 3 improvements are registered in that record.

>

> Branch: `fix/pack-wiki-progress-refresh` (worktree: sibling directory `../yate-pack-wiki-progress`, reuses the existing worktree and its `.venv`, no new one created)

> PR: [!59](https://gitee.com/jermaine/yate/pulls/59), comments

> [`note_51456136`](https://gitee.com/jermaine/yate/pulls/59#note_51456136_conversation_191435254)

> Issue: <https://gitee.com/jermaine/yate/issues/IKJPEK>

> Status: **Implemented and gate passed (2026-10-06; B1 judged as false positive, 3 improvements fixed)**

>

> Approval method: On 2026-10-06 the user explicitly requested "unattended, bypass all permissions"; per `.trae/rules/yate-rules.md` §二 point 5, plan approval and step confirmation are all treated as approved.

## I. Goals and Non-Goals

**Goals**

1. Address the 3 improvement items (maintainability) from the PR !59 review, each paired with an executable guard;

2. Provide a **reproducible adjudication** (fix / don't fix + rationale) for the 1 blocker, and close the test gap the review raised at the same time;

3. The gate (pyright + full pytest + architecture tests + coverage ≥ 75) must be run to green by the main agent personally.

**Non-Goals**

- Do not change parallelism, `BATCH_SIZE`, `--jobs` semantics, or the page collection/write logic;

- Do not touch `README` / Chinese-English manuals (no contract change this round; I3 only changes code comments);

- Do not merge or push (`task-orchestration.md` §二: `git push` forbidden within the closed loop).

## II. Findings → Disposition (item-by-item adjudication)

| # | Level | Location | Problem described in review | Adjudication | Change |
|---|---|---|---|---|---|
| B1 | ⛔ | `_run_translate` polling | Repeated `communicate(timeout=)` causes it to stop reading the pipe from the second call on, output becomes `(None, None)`, successful translation falsely reported as failed | ❌ **Don't change implementation (false positive)**: CPython 3.13.2 `communicate` has no such short-circuit branch; a slow child-process probe (1 s + 200 KB output + 4 timeouts) produced complete output | ✅ **Adopt its test suggestion**: add a slow real child-process case that pins down "output spanning multiple polling intervals must be reproduced verbatim" |
| I1 | ⚠️ | `_terminate` | `proc.wait()` has no timeout; when the child process is uninterruptible the worker hangs | ✅ Fix | Add `_TERMINATE_WAIT_S = 5.0`, `wait(timeout=...)` + `TimeoutExpired` warning; `_FakeProc.wait` gains a `timeout` parameter; add a kill-resistant case |
| I2 | ⚠️ | `_translate_pending` entry drain | `console.print(message, markup=False)` misses `highlight=False`, inconsistent with the render in the `finally` block | ✅ Fix | Add `highlight=False`; add an AST guard requiring both drain sites' `console.print` to carry this argument |
| I3 | ⚠️ | `_run_translate.finally` | Comment promised "Never let the writer outlive the call", but `join(timeout=…)` silently gives up after timeout | ✅ Fix (comments only) | Comment changed to truthfully describe "wait at most one polling interval, then leave it to the daemon thread to exit on its own", and explain that the pipe has been handed off and the thread will no longer touch the process object |

## III. Alternatives and Reasons for Rejection

| Option | Conclusion | Reason |
|---|---|---|
| **A. Keep polling implementation + add slow-pinning case** (B1 chosen) | ✅ Adopt | Evidence shows current implementation is correct; smallest change surface, and turns "if the interpreter really short-circuits and returns" into a change the suite can catch |
| B. Per review suggestion, move `communicate()` into a separate reader thread, main thread `join(timeout)` polling | ❌ Reject | One more thread and one more layer of result forwarding; the judgment logic of `_stage_stop_requested()` / timeout budget must be rewritten, while the "defect" being "fixed" does not exist; and existing cases (stage teardown kills its own child process) already cover the reachable behavior of this path |
| C. Accept B1's suggestion wholesale to change implementation, while keeping polling | ❌ Reject | Same as B; a "fix" for a non-defect would re-expose already-verified cancellation semantics to risk |
| I1 alternative: move `_terminate` wholesale into a daemon thread (align with `pty_proc`) | ❌ Reject | `wait` already provides bounded waiting after kill; introducing a thread again would make "child process already reaped" an indeterminate state, and this module explicitly assumes "only the main/worker thread does termination" as a precondition |

## IV. Step-by-Step Implementation and Acceptance Commands

| Step | File changed | Output | Acceptance command (run inside worktree, interpreter `.venv\Scripts\python.exe`) |
|---|---|---|---|
| 1 | `tools/pack/wiki.py` (`_terminate` / entry drain / `feeder.join` comment), `tests/test_pack_wiki_errors.py` (3 places) | Three improvements landed + guards | `.venv\Scripts\python.exe -m pytest tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py tests/test_pack_wiki.py -o addopts= -q` |
| 2 | Same as above (no new change, review only) | — | `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` |
| 3 | Full gate + architecture tests + coverage | Real numbers backfilled into §V | `.venv\Scripts\python.exe -m pytest tests/ -o addopts= -q --cov=yate --cov-fail-under=75`; `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -o addopts= -q` |

## V. Execution and Gate Record (backfilled 2026-10-06)

- **Commits**: `f4fa387` (this plan + review registration) → `6f036cd` (first version of the three improvements) → `23f536a` (post-review fixes: stub signature + contract + comments).

- **Gate measured** (worktree `.venv`, interpreter `.venv\Scripts\python.exe`):

| Command | Result |
|---|---|
| `pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations |
| `pytest tests/ -o addopts= -q --cov=yate --cov-fail-under=75` | 1950 passed, 9 skipped (456 s), coverage 91.25% |
| `pytest tests/test_architecture.py -o addopts= -q` | 22 passed |
| `pytest` (wiki four files) | 106 passed, 1 skipped |

- **Deviation record**:

  1. **B1 not changed per review suggestion** (adjudicated in §II): reason for rejection with measured evidence — the `communicate` short-circuit mechanism described in the review does not exist in CPython 3.13.2, and a slow real child-process probe produced complete output; only its test suggestion was adopted. This is an **explicit deviation** from the review suggestion in this plan.

  2. **I1's warning channel changed from "direct stderr" to "merged into failure message"**: an independent review round pointed out that worker writing directly to stderr would interleave into rich's live redraw region, violating the existing invariant "only the main thread prints during the parallel stage", so `_terminate` was changed to return an annotation. This fits the module's channel contract better than the review suggestion (log a record).

  3. **The silent regression of the first-version fix has been fixed**: two process stubs in `tests/test_pack_wiki_parallel.py` did not synchronize the `wait(timeout=...)` signature, so the worker raised `TypeError` at teardown; because the main thread had already left the thread pool, the exception was swallowed and the first-version full suite still went all green. The stubs have been given the budget parameter and a torn-down-stage case now asserts the budget is used (this path previously had no observer). This is the only instance this round of "gate green ≠ correct".

  4. **Pre-existing issues beyond the review scope handled per registration** (`shell=True` can't reach grandchild processes, daemon writer thread and `ResourceWarning`, rich line-wrapping causing the two render channels to not be perfectly identical), see review record §V O-1…O-3; not fixed this round.

## VI. Risks and Rollback

| Risk | Mitigation | Rollback |
|---|---|---|
| Child process not reaped after `_terminate` timeout (very low probability) | Warning line informs the user; the `TRANSLATE_TIMEOUT_S` path already errors out | Restore the single `proc.wait()` line |
| Slow pinning case depends on a real child process, occasionally slow on CI | Child process only `sleep`s 0.6 s, assertion has no upper time bound; failure directly indicates a pipe-behavior change | Delete the case (keep the record) |
| I1 change touches existing fake stubs (`wait()` signature) | `_FakeProc.wait` adds a default parameter, backward compatible | Restore the signature |

## VII. Handoff to Follow-up Work

- This branch's reviews index has one divergence from master (this branch's #31 is a skill review round, absent on master), registered in [README.md](../reviews/README.md) §一; renumber by date when merging back to master.

- If B1 is re-reviewed by a bot, the reply material: review record §三 (stdlib source citation + probe output).
