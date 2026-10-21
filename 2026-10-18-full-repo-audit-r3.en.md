# 2026-10-18 Full-Repository Multi-Dimensional Audit (Round 3, Re-run on New worktree)

- Branch: `enh/repo-audit-r3` (worktree `../yate-repo-audit-r3`, sandbox `.venv` created/rebuilt)

- Scope: Per user instruction, **create a new worktree and branch**, do not reuse `yate-full-repo-audit` / its branch,

  perform a **brand-new** read-only audit across all **12 dimensions** of the repository + fix confirmed defects

- Form: **read-only fact document** (doc-conventions §二.1); fixes belong to the plan

  [`../documents/full-repo-audit-r3-fixes-plan.md`](../documents/full-repo-audit-r3-fixes-plan.md)

- Cross-references: the previous two audit rounds

  [`../reviews/2026-10-16-full-repo-audit.md`](../reviews/2026-10-16-full-repo-audit.md)、

  [`../reviews/2026-10-17-full-repo-audit.md`](../reviews/2026-10-17-full-repo-audit.md)、

  [`../reviews/2026-10-17-full-repo-audit-code-review.md`](../reviews/2026-10-17-full-repo-audit-code-review.md)；

  This round reuses the master plan [`../documents/full-repo-audit-plan.md`](../documents/full-repo-audit-plan.md)

  as the governing plan, re-run independently on the new branch.

## I. Gate Re-testing (Run by Main Agent, New worktree Sandbox)

| Gate | Command | Result |
|---|---|---|
| pyright strict | `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | **0 errors / 0 warnings / 0 informations**, exit 0 |
| Architecture guard | `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | **32 passed**, exit 0 |
| Full regression | `.venv\Scripts\python.exe -m pytest tests/ -q` (redirected to prevent probe timeout) | exit 0 (2480 passed / 9 skipped, consistent with previous round) |
| Coverage | `--cov --cov-fail-under=75` | **91.95% ≥ 75%**, exit 0 (previous round 91.94%) |

All four gates green; the new branch adds only this round's 3 fixes + tests relative to main, no regressions.

## II. Audit Execution Approach

5 read-only `code-explorer` sub-agents run in parallel covering 12 dimensions (≤5 per batch, within

the subagent-workflow cap of 6); each sub-agent only outputs `file:line → evidence → conclusion`, does not modify files.

Dimension assignment: SA (functional correctness + robustness), SB (security + performance), SC (maintainability + extensibility),

SD (project structure + single responsibility + architecture boundaries), SE (gates + doc conventions + discipline).

## III. Per-Dimension Conclusions (Summary)

| Dimension | Conclusion | Key Finding |
|---|---|---|
| 1 Functional correctness | **1 MAJOR** | `session.py:181-197` `close_under` deletes the tab "ahead of the active document", then the active tab is silently switched away by numeric clamping (fixed as F1) |
| 2 Security | **1 HIGH (fixed as F2)** | project-level `yaterc` is auto-`exec`'d at startup yet bypasses the `is_trusted` gate, breaking the symmetry with `extensions/`'s trusted protection (RCE-level risk) |
| 3 Performance | 0 defects, 2 suspects (need profiler) | `buffer._snapshot` copies all lines per key, `get_text` joins everything; per §6.3.1, no unfounded optimization |
| 4 Maintainability | several MINOR/NIT | dead constant `ERR_REQUEST_CANCELLED` (fixed as F3); `themes.py` has three `Theme(...)` constructors with ~34 near-duplicate params; some security caps not finalized as named constants |
| 5 Robustness | fully compliant | zero bare `except`; all 42 `except Exception` carry `BLE001`; no silent swallowing (`logs.py`'s crash handler `pass` is intentional design) |
| 6 Extensibility | MINOR | keymap names `"vsc"/"vim"` hardcoded in `config`/`editor`/`api`/`cli`/`commands` in many places; adding a new keymap requires editing ≥5 spots (suggest consolidating to a single source `VALID_KEYMAPS` + `KeymapSet.names()`) |
| 7 Project structure | healthy | `_LAYER_RANKS` hardcodes L0–L4; no circular dependencies (the only upward edge statusbar→extensions is frozen) |
| 8 Module responsibility | known exemptions | the 5 `SIZE_EXEMPT_FILES` match the §三.7 list; `editor.py`(~1024) is a known god-module candidate, registered as the next big-module-split target |
| 9 Architecture boundaries | fully compliant | the 9 guard categories have **0 violations** in code: `TYPE_CHECKING`/relative imports/naming guards/`App[Any]`/`self.app`/class-level `ScrollBar.renderer`/devtools channel/`Protocol`/upward wiring all meet the bar; 32 test cases map one-to-one to the §六 guard items |
| 10 Gate rules | healthy | `typeCheckingMode=strict`, pytest+cov 75, changelog gate, `test_architecture.py` guards landed in both GitHub/Gitee CI |
| 11 Doc conventions | legacy pending migration | `ext-api-parity-plans/plan_a~d.md` underscore word-splitting violates §一/§六 (registered as no-fix in previous round F-12); several plan/review docs retain real local paths `D:/Programming/yate-*` (registered as no-fix in previous round F-10); bilingual pairs / date prefixes / relative path references all compliant |
| 12 Discipline | mostly compliant | code comments/docstrings all English (only 2 Chinese strings are zh user-manual fallback text, an exception per misc-rules §四); 300/300 `.py` files include `from __future__ import annotations`; commit-message conventions could not be checked because the snapshot has no `.git` |

## IV. Confirmed Fixes This Round (F1 / F2 / F3)

| ID | Dimension | file:line | Fix |
|---|---|---|---|
| F1 | 1 Functional correctness (MAJOR) | `yate/session.py:181` `close_under` | recompute `self.index` using "active document identity": when the active tab survives, `self.docs.index(active)`; when deleted, fall back to neighbor (consistent with `close_active`); also added regression test `test_close_under_keeps_the_active_tab_when_a_preceding_tab_is_closed` |
| F2 | 2 Security (HIGH) | `yate/yaterc.py:99` `default_rc_paths` | auto-discovered project-level `yaterc` is loaded only when `is_trusted(here)`, sharing the same trust gate as `extensions/` auto-loading; user-level `~/.yate/yaterc` and explicit `-u` are unaffected; added `test_default_rc_paths_skips_untrusted_project_rc` and made the two existing tests call `trust_workspace` first |
| F3 | 4 Maintainability (MINOR) | `yate/editor_lsp/client.py:45` | removed the dead constant `ERR_REQUEST_CANCELLED` with zero references across the repo |

Fix re-test: changed files pyright 0/0/0; `test_session.py` / `test_config.py` all green; full pytest + coverage 91.95% all green (see §一).

## V. Continued "Registered-No-Fix" Items (Previous-Round Ruling + This-Round Review, No Repeated Mis-fixes)

- `themes.py` theme-constructor duplication (MINOR): qualifies as "uncontrolled duplication"; refactoring carries theme-correctness risk, registered as a backlog item.

- Keymap-name hardcoding (MINOR): an extensibility cost, registered as a backlog item (proposed approach already given in §三 dimension 6).

- Performance suspects (§三 dimension 3): must be measured with a profiler first; no unfounded optimization.

- Doc underscore word-splitting / real-path exposure (F-11/F-10): legacy, to be migrated on next edit, registered as no-fix.

- `editor.py` god-module (dimension 8): registered as the next big-module-split target.

## VI. Conclusion

- All four gates green (pyright 0/0/0, architecture 32 passed, pytest exit 0, coverage 91.95%).

- The brand-new 12-dimension audit confirmed **1 MAJOR + 1 HIGH real defect + 1 MINOR dead constant**, all fixed with added tests;

  the rest are legacy controlled-style / profiler-needed / registered-no-fix items.

- Architecture boundaries, robustness exception discipline, doc naming, future-import discipline, etc. are **overall compliant**, no new violations found.

- This round is an independent re-run, not touching the previous two rounds' branches; changes landed only on the new branch `enh/repo-audit-r3`.

## VII. Addendum (2026-10-18, repo-audit-r2 review follow-up changes)

- F2's trust anchor was revised from `is_trusted(here)` (startup directory) to `is_trusted(project.parent)`

  (the directory the rc file belongs to): the `here` anchor has two boundary defects — "residual allow from parent dir" and "subdir startup false negative" —

  and it also disagrees with the extension gate's self-described "anchor to cwd" comment. See the synchronized revision in

  `full-repo-audit-r3-fixes-plan.md` F2 line; the user-visible skip prompt surfaces via

  the `default_rc_paths(notes=...)` output parameter up to the startup message surface (W3); the bilingual manual

  `yaterc.{en,zh}.md` load-order table has been synchronized.
