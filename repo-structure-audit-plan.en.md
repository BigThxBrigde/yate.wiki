# repo-structure-audit-plan

- Issue: [Gitee IKMCZW](https://gitee.com/jermaine/yate/issues/IKMCZW) (ENHANCE - audit of large modules, project structure, and layering; document updates)

- Branch: `enh/repo-structure-audit` (worktree `../yate-repo-structure-audit`, sandbox self-verified to point to this worktree)

- Date: 2026-10-16

- Status: Unattended execution (22:00–06:00 rule, plan approval treated as passed; this line serves as the approval record)

## I. Goals and Non-Goals

**Goals** (corresponding to the four tasks in the issue):

1. Scan the entire repo for large modules (≥600-line inventory, >800-line threshold reconciliation with exemption list), and produce split/exemption conclusions;

2. Reconcile module and package structure (naming guards, relative imports, misplaced modules, `__init__` lazy convention);

3. Reconcile layering boundaries (R1–R14 violation-signal grep + all-green architecture tests);

4. Update documentation that diverges from the implementation based on actual measurements.

**Non-Goals**:

- Do not split large files such as editor.py (see §IV backlog registration; splitting belongs to big-module-split, a separate initiative);

- Do not modify any product-behavior code (zero changes to `yate/`, `tools/` production logic);

- Do not add new architecture rules; only synchronize the deviations between existing rule documentation and the implementation.

## II. Investigation and Evidence Gathering (main agent personally verified, including cross-evidence from subagents)

Baseline gates (measured in the worktree sandbox):

| Gate | Result |

|---|---|

| `pyright yate/ tests/ tools/` | 0 errors / 0 warnings / 0 informations, exit 0 |

| `pytest tests/ -q` | All green, exit 0 |

Evidence list as measured (guard uses `splitlines()`):

| Evidence point | Measured | Doc record | Conclusion |

|---|---|---|---|

| `yate/editor.py` line count | 1024 | 983 (§III.7) | **Drift +41, needs sync** |

| `yate/keymaps/vim.py` line count | 1184 | 1178 | **Drift +6, needs sync** |

| `yate/editor_core/buffer.py` line count | 1069 | 1062 | **Drift +7, needs sync** |

| `tools/pack/wiki.py` line count | 1495 | 1487 | **Drift +8, needs sync** |

| `yate/editor_syntax/langdefs.py` line count | 813 | 813 | Consistent |

| `yate/logs.py` line count (negative list) | 690 | 686 | **Drift +4, needs sync** |

| `yate/flows/` actual module count | 10 (incl. `mouse_flows.py`, `extension_flows.py`) | R11 enum lists only 8 | **Enum missing 2, needs patch** |

| `UI_FROZEN_FILES` key count (../../tests/test_architecture.py:148) | 9 keys | guard docstring mentions only 2 flows files; block comment L147 references "(R4)" which should be R11 | **Comment inaccurate, needs fix** |

| Architecture test case count | 31 | 31 (§VI) | Consistent |

| Extension facade `__all__` | 14 names | 14 names | Consistent |

| README language count | 30 (`_LANGUAGES` deduplicated by language object) | 30 | Consistent |

| README tree-sitter count | 25 (`BUILTIN_PACKS`) | 25 | Consistent |

| README theme count | 8 (`THEMES`) | 8 | Consistent |

| README screensaver character count | 27 (`character_names()` at runtime) | 27 | Consistent |

| Violation signals (`import yate.app` out of bounds / `TYPE_CHECKING` / `Optional[` / `self.log` / class-level `ScrollBar.renderer` / `X = Callable[` / relative imports) | All 0 (yate/ + tools/) | — | Consistent |

| >800-line files without exemption registration | 0 | — | Consistent |

Structural conclusion: no misplaced modules, no naming violations, package structure compliant; `yate/services/yxp.py` (705 lines) approaches the threshold and is registered for observation only.

## III. Alternative Options and Reasons for Rejection

- **Option A (adopted)**: Pure documentation sync — fix rule-doc drift + guard-comment inaccuracies + land review records + register split backlog. Reason: the issue deliverable is "audit + update divergent docs"; the code side measured fully compliant, the only breach being docs and comments.

- **Option B (rejected)**: Split `editor.py` along the way (1024 lines, multiple responsibility blocks). Rejection reason: splitting would touch the construction factory and patch semantics already nailed down by big-module-split, high risk with zero behavioral benefit, and the rules allow multi-responsibility splitting to be "separately initiated"; it is inappropriate to launch high-risk refactoring during unattended hours.

- **Option C (rejected)**: Pre-register `flows/extension_flows.py` into `UI_FROZEN_FILES`. Rejection reason: the whitelist semantics is "frozen coupling files allowed to import `editor_view`"; `extension_flows.py` measured does not import `editor_view` (extension_flows.py:20-27), pre-registration would instead dilute the whitelist semantics; the scan surface already covers the entire flows/ directory.

## IV. Step-by-Step Implementation Plan

```mermaid

flowchart LR

    A[Plan landed] --> B[Step1 Rule-doc sync]

    B --> C[Step2 Guard-comment fix]

    C --> D[Step3 Review-record landing]

    D --> E[Step4 Full gates]

    E --> F[Step5 pr-review iteration]

    F -->|Has BLOCKER/MAJOR| B

    F -->|None| G[Backfill+commit]

```

### Step 1 — Rule-doc sync (input: §II measured table)

- File changed: `../rules/architecture-boundaries.md`

- Content: §III.7 five line-count syncs (editor.py / vim.py / buffer.py / wiki.py / logs.py negative list), append a 2026-10-16 re-review note to the editor.py entry; §I R11 flows enum add `mouse_flows.py`, `extension_flows.py` (aligned with §I L3 dependency graph)

- Output: docs consistent with measurements

- Acceptance command: `python -m pytest tests/ -q` (rule docs don't affect tests, guard against slips) + manual check of referenced line numbers

### Step 2 — Guard-comment fix (input: §II evidence)

- File changed: `../../tests/test_architecture.py` (comments/docstring only, zero behavior)

- Content: `UI_FROZEN_FILES` block comment L147 "(R4)" → R11; `test_collaborators_keep_widget_coupling_frozen` docstring summarizes the 9-key scan surface

- Acceptance command: `python -m pytest tests/test_architecture.py -q`

### Step 3 — Review-record landing (input: §II all evidence)

- New file: `../reviews/2026-10-16-repo-structure-audit.md` (naming compliant: date prefix + hyphen word separation)

- Content: findings and reconciliation conclusions for the four audits (read-only factual doc), mutually linked with the plan doc; register split backlog: editor.py as the next big-module-split candidate (1024 lines, multiple responsibility blocks, exemption registration persistently stale), `services/yxp.py` 705 lines approaching threshold

- Acceptance command: pure doc, check per `../rules/misc-rules.md` §III (if mixed with Step2, run full gates)

### Step 4 — Full gates (mixed changes, no exemption)

- Acceptance commands (run by main agent personally, all exit codes 0 to pass):

  - `python -m pyright yate/ tests/ tools/`

  - `python -m pytest tests/ -q`

  - `python -m pytest tests/ -q --cov --cov-fail-under=75`

  - `python -m pytest tests/test_architecture.py -q`

### Step 5 — pr-review skill audit iteration

- Run review mode per `pr-review` skill on all branch changes (`git diff master...HEAD`); if BLOCKER/MAJOR exist, return to Step 1 to fix and iterate until no issues are produced

### Step 6 — Backfill and commit

- Backfill this doc with real results and deviation records; commit step-by-step per `../rules/git-commit-message.md` (docs(plan) → docs(rules) → docs(architecture) → docs(reviews)), commit only, no push

## V. Risk List and Rollback Path

| Risk | Mitigation / Rollback |

|---|---|

| Rule-doc line count goes stale again | This round writes the "measured date" into entries, giving a verifiable basis for re-review |

| Comment change accidentally touches architecture-test text assertions | Step 2 only moves docstring/comments, not assertion logic; architecture tests run separately |

| Pure-doc commits miss step separation | Each step is committed separately on completion, git log traceable entry by entry |

| Rollback | All changes are docs and comments, `git revert` the corresponding single commit suffices, no data/behavior risk |

## VI. Execution Record Backfill (2026-10-16)

### Gate measurements (final state, run by main agent personally)

| Gate | Result |

|---|---|

| `pyright yate/ tests/ tools/` | 0 errors / 0 warnings / 0 informations, exit 0 |

| `pytest tests/ -q --cov --cov-fail-under=75` | All green, exit 0; coverage **91.92%** (≥75 passes) |

| `pytest tests/test_architecture.py -q` | 31 passed, exit 0 |

### Step execution vs. commit mapping

| Step | Commit | Result |

|---|---|---|

| Plan landed | `06d224d` docs(plan) | Done |

| Step 1 Rule sync | `2f28377` docs(rules) | Five line counts + R11 enum fix |

| Step 2 Guard comment | `e7cb99c` docs(architecture) | R4→R11, docstring 9-key summary |

| Step 3 Review record | `1da8a2b` docs(reviews) | `../reviews/2026-10-16-repo-structure-audit.md` |

| Step 4 Gates | (first round) | Passed (one timing flake rerun confirmed, see deviation 2) |

| Step 5 pr-review | `ef04d96` docs(plan) | Two iteration rounds, second round zero findings |

| Step 6 Backfill | This commit | This section |

### Deviation records (measured basis)

1. **External merge commit `bd91dc3`**: A merge commit not created by this session appeared on branch `enh/repo-structure-audit`:

   `Merge branch 'master'` (author i77, 2026-10-16 22:41), merging master's

   `d34ee32` (`.codebuddy/rules/yate-rules.md` +21 lines). Unrelated to this task, does not touch this branch's artifacts,

   so it is retained; `git diff master...HEAD` still contains only this task's 4 files after this merge.

2. **`test_run_shell_timeout_kills_the_grandchild_process` failed on first full run**: Passed when run alone,

   all green on full rerun — a timing flake (this branch has zero behavioral code changes, impossible for this task to introduce), concluded

   per `../rules/subagent-workflow.md` §III.3 discipline after rerun confirmation.

3. **pr-review first round found 1 [MINOR]**: In-plan/review docs referenced repo files using repo-root paths,

   violating `../rules/doc-conventions.md` §V; changed to the docs' own relative paths (commit `ef04d96`).

   Second-round re-review (six dimensions: functionality/security/performance/maintainability/architecture/gates + full-text reference scan) found zero new issues,

   ruling `APPROVE`, iteration closed.

### Backlog registration (follow-up issue / separate initiative)

- `yate/editor.py` (1024 lines, multiple responsibility blocks) is the next big-module-split candidate;

- Observation items: `yate/services/yxp.py` (705 lines), `yate/editor_view/panes.py` (694 lines) approaching the 800 threshold.
