# PR !59 Review Fix Plan (pack wiki progress refresh branch)



> **Source record** (per `doc-conventions.md` §二.2, record ↔ plan cross-link required):

> [2026-10-06-pr59-pack-wiki-refresh-ai-review.md](../reviews/2026-10-06-pr59-pack-wiki-refresh-ai-review.md)

> —— The original summary, evidence, and per-item rulings for this round's 1 blocker + 3 improvements are registered in that record.

>

> Branch: `fix/pack-wiki-progress-refresh` (worktree: sibling directory `../yate-pack-wiki-progress`,

> reusing the existing worktree and its `.venv`; no new one created)

> PR: [!59](https://gitee.com/jermaine/yate/pulls/59), comments

> [`note_51456136`](https://gitee.com/jermaine/yate/pulls/59#note_51456136_conversation_191435254)

> Issue: <https://gitee.com/jermaine/yate/issues/IKJPEK>

> Status: **Implemented and gating passed (2026-10-06; B1 ruled a false positive, 3 improvements fixed)**

>

> Approval method: On 2026-10-06 the user explicitly required "unattended, bypass all permissions"; per

> `.trae/rules/yate-rules.md` §二 item 5, plan approval and step confirmation are treated as approved.



## I. Goals and Non-Goals



**Goals**



1. Address the 3 improvement items (maintainability) from the PR !59 review, each with an executable guard;

2. Provide a **reproducible ruling** for the 1 blocker (fix / don't fix + basis), and close the test gap

   raised by the review at the same time;

3. The main agent must personally run the gating (pyright + full pytest + architecture tests + coverage ≥ 75).



**Non-Goals**



- Do not change parallelism, `BATCH_SIZE`, `--jobs` semantics, or the page collection/write logic;

- Do not touch `README` / the Chinese/English manuals (no contract change this round; I3 only edits code comments);

- Do not merge or push (`task-orchestration.md` §二: `git push` forbidden within the closed loop).



## II. Finding → Disposition (per-item ruling)



| # | Level | Location | Issue described in review | Ruling | Change |
|---|---|---|---|---|---|
| B1 | ⛔ | `_run_translate` polling | Repeated `communicate(timeout=)` causes it to stop reading the pipe after the second call, output becomes `(None, None)`, successful translations falsely reported as failed | ❌ **No implementation change (false positive)**: CPython 3.13.2 `communicate` has no such short-circuit branch; a slow subprocess probe (1 s + 200 KB output + 4 timeouts) outputs completely | ✅ **Adopt its test suggestion**: add a slow real-subprocess case that pins down "output across multiple poll intervals must be reproduced verbatim" |
| I1 | ⚠️ | `_terminate` | `proc.wait()` has no timeout; worker hangs when subprocess is uninterruptible | ✅ Fix | Add `_TERMINATE_WAIT_S = 5.0`, `wait(timeout=...)` + `TimeoutExpired` warning; add `timeout` param to `_FakeProc.wait`; add a kill-resistant case |
| I2 | ⚠️ | `_translate_pending` entry drain | `console.print(message, markup=False)` misses `highlight=False`, inconsistent with the `finally` render | ✅ Fix | Add `highlight=False`; add an AST guard requiring both drain `console.print` calls to carry this param |
| I3 | ⚠️ | `_run_translate.finally` | Comment promises "Never let the writer outlive the call", but silently gives up after `join(timeout=…)` times out | ✅ Fix (comments only) | Comment changed to faithfully describe "wait at most one poll interval, then hand off to the daemon thread to exit on its own", and explain that the pipe has been handed over and the thread will no longer touch the process object |



## III. Alternatives and Rejection Rationale



| Option | Conclusion | Rationale |
|---|---|---|
| **A. Keep polling implementation + add slow pinning case** (B1 selected) | ✅ Adopted | Evidence shows the current implementation is correct; smallest change surface, and turns "if the interpreter really short-circuits" into a change the suite can catch |
| B. Per review, move `communicate()` into a separate reader thread, main thread `join(timeout)` polls | ❌ Rejected | One more thread and a layer of result forwarding; the `_stage_stop_requested()` / timeout-budget logic must be rewritten, while the "bug" being "fixed" does not exist; and the existing case (stage teardown killing its own subprocess) already covers the reachable behavior of this path |
| C. Accept B1's change wholesale + keep polling | ❌ Rejected | Same as B; a "fix" for a non-existent defect re-exposes already-verified cancellation semantics to risk |
| I1 alternative: move `_terminate` entirely into a daemon thread (align with `pty_proc`) | ❌ Rejected | `wait` already provides bounded wait after kill; introducing a thread would make "subprocess already reaped" an uncertain state, and this module explicitly assumes "only the main/worker thread performs termination" |



## IV. Step-by-Step Implementation and Acceptance Commands



| Step | Files changed | Output | Acceptance command (run inside worktree, interpreter `.venv\Scripts\python.exe`) |
|---|---|---|---|
| 1 | `tools/pack/wiki.py` (`_terminate` / entry drain / `feeder.join` comment), `tests/test_pack_wiki_errors.py` (3 places) | 3 improvements landed + guards | `.venv\Scripts\python.exe -m pytest tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py tests/test_pack_wiki.py -o addopts= -q` |
| 2 | Same as above (no new changes, review only) | — | `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` |
| 3 | Full gating + architecture tests + coverage | Real numbers backfilled into §五 | `.venv\Scripts\python.exe -m pytest tests/ -o addopts= -q --cov=yate --cov-fail-under=75`；`.venv\Scripts\python.exe -m pytest tests/test_architecture.py -o addopts= -q` |



## V. Execution and Gating Record (backfilled 2026-10-06)



- **Commits**: `f4fa387` (this plan + review registration) → `6f036cd` (first version of 3 improvements) →

  `23f536a` (post-review fixes: stub signature + contract + comments).

- **Gating measured** (worktree `.venv`, interpreter `.venv\Scripts\python.exe`):



| Command | Result |
|---|---|
| `pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations |
| `pytest tests/ -o addopts= -q --cov=yate --cov-fail-under=75` | 1950 passed, 9 skipped (456 s), coverage 91.25% |
| `pytest tests/test_architecture.py -o addopts= -q` | 22 passed |
| `pytest` (wiki four files) | 106 passed, 1 skipped |



- **Deviation record**:

  1. **B1 implementation not changed per review suggestion** (ruled in §二): rejection rationale with measured evidence — the `communicate` short-circuit mechanism described by the review does not exist in CPython 3.13.2, and the slow real-subprocess probe outputs completely;

     only its test suggestion was adopted. This is an **explicit deviation** from the review suggestion in this plan.

  2. **I1's warning channel changed from "direct stderr" to "merged into failure message"**: a separate review round pointed out that the worker writing directly to

     stderr would interleave into rich's live redraw region, violating the existing invariant "only the main thread prints during the parallel phase",

     so `_terminate` was changed to return an annotation instead. This fits this module's channel contract better than the review suggestion (logging).

  3. **Silent regression from the first-version fix has been fixed**: the two process stubs in `tests/test_pack_wiki_parallel.py` did not

     sync the `wait(timeout=...)` signature, so the worker raised `TypeError` at teardown; because the main thread had already left the thread pool,

     the exception was swallowed and the first-version full suite still went all green. The budget param was added to the stub and asserted to be used in the torn-down-stage case (this path had no observer before). This is the only instance of "gating green ≠ correct" this round.

  4. **Pre-existing issues beyond the review scope handled per registration** (`shell=True` can't kill grandchild processes, daemon writer thread

     and `ResourceWarning`, rich line-wrapping causing the two render channels to not be perfectly identical), see review record §五

     O-1…O-3; not fixed this round.



## VI. Risks and Rollback



| Risk | Mitigation | Rollback |
|---|---|---|
| Subprocess not reaped after `_terminate` timeout (very low probability) | Warning line informs the user; the `TRANSLATE_TIMEOUT_S` path already errors out | Revert the `proc.wait()` line |
| Slow pinning case depends on a real subprocess, occasionally slow on CI | Subprocess only `sleep`s 0.6 s, assertions contain no upper time bound; failure means pipe behavior changed | Delete the case (keep the record) |
| I1 change touches existing fake stub (`wait()` signature) | `_FakeProc.wait` adds default param, backward compatible | Revert the signature |



## VII. Handoff to Follow-up Work



- This branch's reviews index numbering diverges from master by one entry (this branch #31 is a skill-review round,

  master has no such row), registered in [README.md](../reviews/README.md) §一; renumber by date when merging back to master.

- If B1 is re-reviewed by a bot, the reply material: review record §三 (stdlib source citation + probe output).
