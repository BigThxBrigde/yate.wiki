# PR !64 Review Fix Plan (pr64-test-perf-review-fixes) — 2026-10-08


> Source review: [PR !64 note 51468217](https://gitee.com/jermaine/yate/pulls/64#note_51468217_conversation_191486229)

> (AI teammate "PR Observer"; body retrieved via Gitee API); review record:

> [2026-10-08-pr64-test-perf-ai-review.md](../reviews/2026-10-08-pr64-test-perf-ai-review.md).

> Reuse worktree `D:\Programming\yate-test-perf` (branch `enh/test-perf`, its `.venv` sandbox is ready,

> self-verification: `.venv\Scripts\python.exe -c "import yate; print(yate.__file__)"` points to this worktree).


## I. Goals and Non-Goals


**Goal**: Per the review suggestions, fix 1 blocker + 2 improvements, all gates green, commit only without pushing.


**Non-goals**: Do not reorder the existing 3 commits of PR !64; do not change smoke-test scenarios; do not handle the `Path.iterdir/is_dir/is_symlink` global stub not raised by the review (this seam is an existing convention in this file and was not named by the review).


## II. Alternative Options and Rejection Rationale


### B1 (Blocker) `yate/services/shell.py` unbounded second `communicate()` in timeout fallback


Review suggestion: `communicate(timeout=5.0)` + degrade to `proc.kill()` on secondary timeout.


- ✅ Adopt the review suggestion, and wrap the final cleanup after `proc.kill()` with another `timeout=5.0`:
  `kill()` only kills the shell root; when the grandchild process still holds the pipe, an unbounded `communicate()` may still hang,
  so the final cleanup must also be bounded; the output is already discarded (the timeout result carries only fixed text), and discarding is safe.

- Reject "discard output directly, skip cleanup": an un-reaped `Popen` leaves zombie processes that the interpreter falls back to reclaiming,
  and misses log forensics on exception paths; bounded cleanup + `log.error` is cleaner.

- Reject "make 5.0 a parameter": no caller needs to tune it, YAGNI; inline the constant + add a comment.


### M2 (Improvement) `tests/test_app_manual.py::test_manual_command_selects_language` fixed `return_value` loses routing guard


Review suggestion: change to `side_effect` capturing `(kind, lang)` and assert.


- ✅ Adopt: the stub records the call args but still returns `MANUAL_DOC_FIXTURE` (preserving the render-speedup benefit),
  asserting `calls == [("manual", expected_lang)]`, where `expected_lang` = the command argument passed through as-is
  (`bogus` pass-through). The `bogus→en` normalization lives inside the real `load_doc_markdown`
  (`manual.py:65-67`); this test mocks it, so it asserts the "command forwards language argument as-is" routing layer.

- Reject "replicate the bogus→en normalization inside side_effect then assert en": replicating the logic under test inside the test is a hotbed for tautological
  assertions (precedent: the #31 round R-17 lesson); normalization belongs to `load_doc_markdown`'s own unit behavior.


### M3 (Improvement) `tests/test_workspace_filter.py` global monkeypatch of `pathlib.Path.stat/read_text` has too large a blast radius


Review suggestion: narrow down to a more specific seam such as `ws._dir_ignores`.


- ✅ Adopt: remove the global `Path.stat` / `Path.read_text` stub (along with `raise_long_path_error`
  and `import os`), and instead `monkeypatch.setattr(Workspace, "_dir_ignores", stub)`
  returning an empty list directly — semantically equivalent to the original stub's "no ignore file per directory" via the `OSError` branch,
  but no longer touching `pathlib` globally.

- Reject "patch `Path.stat` but filter by path": still on the global seam, and path-matching logic is fragile.


## III. Step-by-Step Implementation Plan


| Step | Changed File | Output | Acceptance Command |
|---|---|---|---|
| S1 | `yate/services/shell.py` | timeout path: `communicate(timeout=5.0)` → degrade to `proc.kill()` → bounded cleanup (on failure `log.error`); add `tracing` module logger (R12) | `.venv\Scripts\python.exe -m pytest tests/test_shell.py -q` |
| S2 | `tests/test_shell.py` | add stub test case `test_run_shell_bounds_the_drain_when_the_tree_survives_the_kill`: stub `Popen` + no-op `_kill_tree`, pinning "the second `communicate` must carry a timeout" (negative: removing the timeout makes the stub raise `AssertionError`) | same as above |
| S3 | `tests/test_app_manual.py` | `test_manual_command_selects_language` changed to `side_effect` capture + routing assertion | `.venv\Scripts\python.exe -m pytest tests/test_app_manual.py -q` |
| S4 | `tests/test_workspace_filter.py` | remove `raise_long_path_error` and `import os`; the 1500-level chain walk test case changed to stub `Workspace._dir_ignores`; docstring/comments synced | `.venv\Scripts\python.exe -m pytest tests/test_workspace_filter.py -q` |
| S5 | Final gates (run by the main agent in person) | pyright / pytest / architecture / coverage | see §V |

Commit split (one commit per step, no push): `fix(shell)` (S1+S2) → `refactor(tests)` (S3+S4) →
`docs(reviews)` (review record + README index) → `docs(plan)` (this plan + backfill).


## IV. B1 Timeout Path Sequence


```mermaid

flowchart TD

    A["communicate(timeout)"] -->|TimeoutExpired| B["_kill_tree(proc)"]

    B --> C{"communicate(timeout=5.0)"}

    C -->|正常返回| D["返回 124 固定文案"]

    C -->|再超时| E["proc.kill()（降级杀 shell 根）"]

    E --> F{"communicate(timeout=5.0)"}

    F -->|返回| D

    F -->|仍超时| G["log.error + 返回 124（管道持有者残存，不再阻塞）"]

```


## V. Risks and Rollback


- **Risk 1**: S1 changes the timeout path; the real subprocess test case `test_run_shell_timeout_kills_the_grandchild_process`
  covers the normal tree-kill path, and the stub test case covers the tree-kill-failure path. Both run, so behavioral-regression risk is low.

- **Risk 2**: After S4 changes the stub layer, the 1500-level-chain test case semantics change — only the "ignore file absent"
  stat/read is removed; the walk's filter-branch input is unchanged (`_is_ignored` receives an empty list).

- **Rollback**: Each commit is independent; a single `git revert` suffices; master is not touched.


## VI. Approval Record


The user instruction "register the comments under reviews, reuse the worktree and branch, fix per the comment suggestions"
(2026-10-08) serves as the approval basis for this plan: the plan = a point-by-point implementation of the review suggestions, with no out-of-scope design.


## VII. Execution Record (backfilled at closeout, 2026-10-08)


| Step | Result |
|---|---|
| S1+S2 (fix(shell)) | ✅ Committed `6578714`: both drain stages bounded (5s) + degrade `proc.kill()` + `log.error` forensics; stub test case in place; negative drill passed (temporarily reverted the unbounded version, stub test turned red then reverted) |
| S3 (manual routing) | ✅ Committed `c733fcb`: `side_effect` captures `(kind, lang)`, asserting pass-through as-is (refinement of the review suggestion: bogus→en normalization is inside the mocked real loader, not replicated in the test — the #31 round R-17 tautological-assertion precedent) |
| S4 (workspace seam) | ✅ Committed `c733fcb`: global `Path.stat/read_text` stub replaced with `Workspace._dir_ignores` empty-list stub; removed `raise_long_path_error` and `import os` |
| Gates | pyright `yate/ tests/ tools/` **0 errors**; pytest full run **1998 passed / 9 skipped** (baseline 1997 + 1 stub); architecture **25 passed**; coverage **91.35%** (≥75%) |
| Performance check | User questioned whether the fix slowed the full run (141.28s → 187.09s). A/B measurement (before/after stash `test_shell.py --durations`): tree-kill case baseline 2.35s / with fix 1.08s, timeout case 0.34s on both sides — **zero regression**; the 187s is wall-clock inflation from gate concurrency (full pyright + two pytest rounds in the same window), and run1 141.28s matches the 143.9s baseline recorded in the plan |
| Deviation | No out-of-scope changes; M1 handling refined per §II rejection rationale (not a deviation) |

Related: review record [2026-10-08-pr64-test-perf-ai-review.md](../reviews/2026-10-08-pr64-test-perf-ai-review.md)
(README index #39 registered).
