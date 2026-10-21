# full-repo-audit-review-fixes-plan

- Source review record: [`../reviews/2026-10-16-full-repo-audit.md`](../reviews/2026-10-16-full-repo-audit.md) (cross-linked)

- Master plan: [`full-repo-audit-plan.md`](full-repo-audit-plan.md) (Step 5 → Step 6 project deliverable)

- Branch: `enh/full-repo-audit` (worktree `../yate-full-repo-audit`)

- Date: 2026-10-16

- Status: Unattended execution (22:00–06:00 rule, plan approval treated as granted, this line serves as the approval registration)

## I. Goals and Non-Goals

**Goal**: Fix the 3 review-confirmed MAJOR issues (F-1 / F-2 / F-4) plus documentation-drift-level compliance items (F-5 / F-6 / F-8 / F-9), all of which are review-confirmed real problems; no incidental refactoring allowed.

**Non-Goals**:

- MINOR registered items (F-3 / F-7 / F-10 / F-11 / F-12 / P-1~P-5 / lua runtime observations / pb6 Popen) are out of scope for this round of fixes and remain registered in the review record;

- No splitting of large files, no new architecture rules, no performance changes without profiler-backed measurements.

## II. Alternative Approaches and Rejection Rationale

- **Fix-C Option A (Adopted)**: Concentrate the gating point in `yate/cli.py` (L4 shell), with workspace determination uniformly using `Path.cwd()` (same root semantics as the `cwd_extensions` gating in loader.py:279-293 and the `:trust` command (extension_flows.py:77-81 records cwd)): project rc and `cwd/themes` are loaded only when `is_trusted(cwd)`; when skipped, register a readable hint following the loader message pattern. Rationale: single determination root, single UX verb (`:trust`), no change to the pure-discovery semantics of `default_rc_paths` (existing test_config.py contract preserved), minimal change surface.

- **Fix-C Option B (Rejected)**: Determine trust per rc file based on its containing directory (`rc.parent`). Rejection rationale: `:trust` only records cwd (extension_flows.py:78-79), so ancestor-directory rc (monorepo form) would hit a deadlock of "cannot be trusted through any UX verb"; also diverges from the loader's cwd root semantics, leaving two coexisting trust-determination roots.

- **Fix-C Option C (Rejected)**: Push the trust determination down into `yaterc.py` (L0). Rejection rationale: the L0 leaf would need a new dependency on the trust service plus skip semantics, changing the pure-execution contract of `load_config`; the CLI layer already owns rc path resolution (`-u` / `NONE` branches), so gating is a shell-level policy.

## III. Step-by-Step Implementation Plan

```mermaid

flowchart LR

    A[Fix-A/B emulator two items] --> D[Full gate]

    B[Fix-C trust gating] --> D

    C[Fix-D doc/comment compliance] --> D

    D --> E[pr-review iteration]

    E -->|BLOCKER/MAJOR| A

    E -->|none| F[backfill+split commits]

```

### Fix-A — emulator EL1 pen-state out-of-bounds (review F-1, MAJOR)

- Exclusive files: `yate/editor_term/emulator.py`, `tests/test_terminal_emulator.py`

- Change: `_erase_line` clamps `col` once (`min(col, self.cols - 1)`); under pending pen state (`col == self.cols`) EL0/EL1/EL2 are all safe; add a pending-state guard test case (`feed(b"0123456789")` followed by `feed(b"\x1b[1K")` does not crash and the whole line is cleared).

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_terminal_emulator.py -q` exit 0; reproduction script no longer raises IndexError.

- Commit: `fix(terminal): clamp EL erase against pending autowrap column`

### Fix-B — emulator S/T count unbounded (review F-2, MAJOR)

- Exclusive files: `yate/editor_term/emulator.py`, `tests/test_terminal_emulator.py` (same files as Fix-A, merged into one wave of execution with split commits)

- Change: clamp `count` inside `_scroll_region_up` / `_scroll_region_down` (`min(count, self.rows)`, consistent with the existing clamping style of `_insert_lines`/`_delete_lines`); add an oversized-count guard test case (`feed(b"\x1b[999999999S")` returns immediately).

- Acceptance: same-file tests exit 0; reproduction script no longer hangs.

- Commit: `fix(terminal): clamp scroll region count from escape params`

### Fix-C — project rc and cwd/themes trust gating (review F-4, MAJOR)

- Exclusive files: `yate/cli.py`, `yate/docs/yaterc.en.md`, `yate/docs/yaterc.zh.md`, `tests/test_cli.py` (if the themes docs declare default-directory behavior, also sync `yate/docs/themes.*.md`, verify at execution time)

- Changes (Option A):

  1. `cli.py` default rc branch: among the results of `default_rc_paths(target)`, non-user rc paths (i.e., project rc) are kept only when `is_trusted(Path.cwd().resolve())`, otherwise skipped and registered as a hint following the loader message pattern (form `yaterc: skipped untrusted project rc <path> (run :trust in the workspace to load it)`, surfaced via `config.errors`); the `-u <file>` explicit path and `NONE` branch are unchanged (deliberate user action);

  2. `cli.py` default theme directory: `Path.cwd()/themes` is loaded only when `is_trusted(cwd)`, `~/.yate/themes` unchanged; when cwd themes exist but the workspace is untrusted, register `themes: skipped untrusted <path> (run :trust to load them)` (isomorphic to loader.py:290-293);

  3. The gating logic is consolidated into a unit-testable pure function (input paths/workspace, output retained paths and hints), `tests/test_cli.py` adds cases: skip + hint when untrusted, load when trusted, `-u` explicit path unaffected;

  4. Bilingual docs sync: `yaterc.en.md` / `yaterc.zh.md` add a section "project rc and cwd/themes are subject to workspace trust gating (`:trust`)" (both languages updated simultaneously, doc-conventions §三).

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_cli.py tests/test_config.py -q` exit 0; `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` exit 0 (cli importing `yate.services.trust` is a legal L4→L0 direction, verified by architecture tests).

- Commit: `fix(trust): gate project yaterc and cwd themes behind workspace trust`

### Fix-D — documentation drift and comment-level compliance (review F-5 / F-6 / F-8 / F-9)

- Exclusive files: `tests/test_workspace_filter.py`, `tools/yxp/__init__.py`, `yate/services/extensions/lua/__init__.py`, `yate/docs/extensions.en.md`

- Changes:

  1. `tests/test_workspace_filter.py:56` comment rewritten to remove the `Optional[Path]` wording (F-5);

  2. `tools/yxp/__init__.py` add `from __future__ import annotations` (F-6, pure docstring module adds a line, zero behavioral change);

  3. `yate/services/extensions/lua/__init__.py:10` docstring `§三.5` changed to English wording (F-8);

  4. `yate/docs/extensions.en.md:373` SCSS/LESS rationale aligned with zh semantics (restricted to PyPI, F-9).

- Acceptance: `.venv\Scripts\python.exe -m pyright yate/ tools/ tests/` exit 0 (comment-level changes guard against slips); pure-doc portions verified against misc-rules §三 (mixed changes not exempt, covered by the Step 4 full gate).

- Commit: `chore(style): align comments and docs with coding conventions`

### Step 4 — Full gate (run in person by main agent; all exit codes must be 0 to pass)

- `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/`

- `.venv\Scripts\python.exe -m pytest tests/ -q` (output redirected, long run)

- `.venv\Scripts\python.exe -m pytest tests/ -q --cov --cov-fail-under=75`

- `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q`

### Step 5 — pr-review skill audit iteration

- Run review mode per `../skills/pr-review/SKILL.md` against all changes in `git diff master...HEAD`; presence of BLOCKER/MAJOR → return to the corresponding Fix for iterative repair until `Overall: APPROVE`.

### Step 6 — Backfill and commit

- Master plan §七 and review record backfilled with real results; split commits (one per Fix + one backfill commit); after all complete and pr-review shows no BLOCKER/MAJOR, push once in a batch (explicitly authorized by the master task instruction).

## IV. Risk List and Rollback Paths

| Risk | Mitigation / Rollback |
|---|---|
| Fix-C changes legitimate user behavior (project rc / cwd themes in untrusted workspaces no longer auto-load) | This is exactly the invariant that trust.py self-declares must hold; on skip, provide a readable hint pointing to `:trust`; sync bilingual docs; existing unit-test contract (default_rc_paths pure discovery) not broken |
| Fix-C touching cli affects architecture guards or smoke | L4→L0 import direction is legal; architecture tests run separately; test_cli main() cases all go through `-u NONE` / explicit rc, unaffected by gating |
| emulator clamping changes legitimate escape-sequence behavior | EL clamping only changes the result under pending pen state (col==cols) — the original behavior was a crash, so no legitimate semantic loss; S/T clamping is consistent with the four primitives in the same file; guard cases anchor it |
| comment-level changes accidentally touch architecture text assertions | After Fix-D, run pyright + architecture tests to verify |
| Rollback | Each Fix is a separate commit, `git revert` rolls back a single commit, no data risk |

## V. Execution Record Backfill (2026-10-16 final state)

- Fix-A/B: complete (executed in parallel with Fix-C/D; A/B merged into one commit `5601a7b` due to adjacent regions in the same file, deviating from registered master plan §七); 4 guard cases landed, 81 passed.

- Fix-C: complete (`7bc9c4c`); gating function landed as `gate_project_rc` (no underscore, based on pyright reportPrivateUsage measurement, deviating from registration); 8 new test cases (3 pure functions + 5 main() integration), test_cli/test_config 153 passed.

- Fix-D: complete (`243afef`), 4 comment/doc-level compliance fixes.

- Gate final state: pyright 0/0/0; full pytest exit 0; architecture tests 31 passed; coverage 91.98% (≥75%). pr-review: **Overall: APPROVE** (no BLOCKER/MAJOR).

- Step-to-commit mapping and all deviation records are in the master plan [`full-repo-audit-plan.md`](full-repo-audit-plan.md) §七.

## VI. Fix-C Reversal Registration (2026-10-17 user ruling)

The repository owner ruled: **trust's responsibility domain is limited to extensions only**; project yaterc is a vimrc-style deliberate design (`yate/docs/yaterc.*.md` already registers this model), and no workspace trust gating applies.

The commit `7bc9c4c` corresponding to this plan's Fix-C (Option A along with its rejected Options B/C all invalidated) has been fully reverted (`2cb30cc`, including gating tests and bilingual docs); `trust.py` keeps its extensions-only responsibility unchanged. After reversal, the full gate re-test is all green: pyright 0/0/0, full pytest exit 0, architecture tests 31 passed (2026-10-17 verified in person by main agent). The review record [`../reviews/2026-10-16-full-repo-audit.md`](../reviews/2026-10-16-full-repo-audit.md) §三 has re-registered F-4 as "user ruled not to fix". Fix-A/B/D remain in effect.
