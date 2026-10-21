# full-repo-audit-continue-fixes-plan

- Branch: `enh/full-repo-audit` (worktree `../yate-full-repo-audit`, reusing sandbox `.venv`)

- Date: 2026-10-18

- Status: Unattended execution (22:00–06:00 rule; plan approval treated as passed; this line serves as the approval registration)

- Sole normative source: all 8 rule documents under [`../rules/`](../rules/); review facts

  [`../reviews/2026-10-18-full-repo-audit.md`](../reviews/2026-10-18-full-repo-audit.md)

- Related master plan: [`full-repo-audit-plan.md`](full-repo-audit-plan.md) (continuation, not a new dimension rollout)

## I. Goals and Non-Goals

**Goal**: Close the only genuine code defect **F-7** registered in the previous audit round (4 instances of substantial silent exception swallowing, violating python-coding-style §4.5 clause 3), and re-run the four gates so that the final state of the continuation round's gates is verifiable.

**Non-goals**:

- No full 12-dimension re-review — `git diff merge-base..HEAD -- yate/ tools/` is empty; the fixes from the previous two audit rounds have been merged into main, and the code has not changed (see review record §I);

- Do not touch the "registered but not fixed" items from the previous round (F-3 / F-10 / F-11 / F-12 / P-1~P-5);

- Do not add new architecture rules, and do not refactor along the way;

- Within the closed loop, only commit, do not push (whether to push at the end is subject to the user's later instructions).

## II. Fix Items (the single item, with exclusive file list)

| ID | File:Line | Change |
|---|---|---|
| F-7a | `yate/editor_lsp/manager.py:367` | `except (LspError, OSError): pass` → `log.debug("didClose notify failed for %s", uri)` |
| F-7b | `yate/editor_lsp/manager.py:446` | `except (LspError, OSError): pass` → `log.debug("didSave notify failed for %s", state.uri)` |
| F-7c | `yate/services/user_setup.py:279` | `except OSError: pass` → `log.debug("could not remove empty base dir %s", base)`; add `from yate.logs import tracing` + `log = tracing.get_logger(__name__)` at the top of the module |
| F-7d | `yate/services/fonts.py:226` | `except OSError: pass` → `log.debug("could not remove duplicate font %s", dup)` |

Exclusive file list (4 files, non-overlapping, single commit):

- `yate/editor_lsp/manager.py`

- `yate/services/user_setup.py`

- `yate/services/fonts.py`

## III. Acceptance Commands (worktree sandbox interpreter)

After each file change:

```powershell

.venv\Scripts\python.exe -m pyright yate/editor_lsp/manager.py yate/services/user_setup.py yate/services/fonts.py

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

Final full-scope gate (run by the main agent in person):

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q --cov --cov-fail-under=75

```

Criteria: passes only when pyright is 0/0/0, architecture shows 32 passed, pytest exit code is 0, and coverage ≥75%; fix and re-run on any red gate.

## IV. Risks and Rollback

| Risk | Mitigation / Rollback |
|---|---|
| New `log.debug` changes behavior | Only adds log lines, does not change control flow; all four are fire-and-forget / best-effort paths, with zero behavioral impact |
| `user_setup.py` adding a logger import causes a circular import | `yate.logs` is a stdlib-only import surface (R12), does not depend on `services`, so there is no circular-import risk; pyright + full pytest verified zero regressions |
| Accidentally fixing a "registered but not fixed" item | This plan's non-goals explicitly exclude F-3/F-10/F-11/F-12/P-1~P-5; the file change list covers only 3 files, with no scope creep |

## V. Step-Commit Mapping (filled in after execution)

| Step | Commit | Content |
|---|---|---|
| Step 1 | `ffc15cf` | `fix(robustness): log swallowed notification/cleanup exceptions (F-7)` —— 3 files |
| Step 2 | `42524b8` | `docs(reviews): add 2026-10-18 continuation audit record` |
| Step 3 | `9e2b324` | `docs(plan): add full-repo-audit continue fixes plan` |

## VI. Deviation Record

- No full re-review this round: based on `git diff merge-base..HEAD -- yate/ tools/` being empty (review record §I), consistent with the incremental discipline in the previous master plan §IV, without repeating the rollout.

- Push within the closed loop: this plan does not authorize pushing; if a push is needed at the end, it requires an explicit user instruction (distinct from the unified push authorization in the previous round's Step 9).
