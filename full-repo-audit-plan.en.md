# full-repo-audit-plan

- Issue: [Gitee IKMD0E](https://gitee.com/jermaine/yate/issues/IKMD0E) (ENH - full-repo multi-dimensional audit, created 2026-10-16 21:52)

- Branch: `enh/full-repo-audit` (worktree `../yate-full-repo-audit`, sandbox `.venv` confirmed to point at this worktree)

- Date: 2026-10-16

- Status: Unattended execution (22:00–06:00 rule, plan approval treated as passed, this line is the approval registration)

- Sole normative source: All 8 rule documents under [`../rules/`](../rules/) (each read in full before drafting this plan); format template [`repo-structure-audit-plan.md`](repo-structure-audit-plan.md) (homologous audit, already completed)

## I. Goals and Non-Goals

**Goals** (aligned with the issue's 12 dimensions, each dimension given an audit method and judgment basis, see §III matrix):

1. **Functional correctness** (dim 1): Boundary spot-checking of kernel hot paths (buffer / emulator / keymaps / flows); findings must be reproducible (test or manual steps);

2. **Security** (dim 2): Inventory attack surface such as `subprocess` / `shell=True` / `exec` / secrets / path concatenation; verify input sources and sandbox boundaries;

3. **Performance** (dim 3): Suspicion investigation premised on profiler measurements (no pre-optimization, see python-coding-style §6.3.1);

4. **Maintainability** (dim 4): Mechanical check against the python-coding-style §V checklist (docstring / magic numbers / nesting / duplicated logic);

5. **Robustness** (dim 5): Scan exception-handling surface (bare `except`, silently swallowed exceptions, missing BLE001 annotation);

6. **Extensibility** (dim 6): Consistency of extension API facade, registry/callback access points (architecture-boundaries §III.8 access list) and plugin manual;

7. **Project structure soundness** (dim 7): Cross-reference IKMCZW conclusions + incremental re-review (no re-expansion);

8. **Module single-responsibility** (dim 8): Cross-reference IKMCZW conclusions + incremental re-review (no re-expansion);

9. **Architecture boundary rules** (dim 9): R1–R14 violation signals + all architecture tests green;

10. **Gate rules** (dim 10): Measured four gates (pyright / pytest / architecture tests / coverage ≥75%);

11. **Code documentation conventions** (dim 11): doc-conventions (naming / relative paths / bilingual sync) + misc-rules §IV (code comments in English);

12. **Other rule discipline** (dim 12): git-commit-message, misc-rules (here-string / probe scripts), exemption-list two-place sync, and other scattered discipline.

Deliverable form (hard requirements):

- Review findings landed in [`../reviews/2026-10-16-full-repo-audit.md`](../reviews/2026-10-16-full-repo-audit.md) — a **read-only facts document** (doc-conventions §II.1: records only findings and verification conclusions, no fix schedule);

- Issues requiring fixes are filed per doc-conventions §II.2 as `<task>-plan.md`, task name containing the `review` root (compliant form e.g. `full-repo-audit-review-fixes-plan.md`), with review record and fix plan cross-linked;

- Modifications to product source (`yate/`, `tools/`) are **limited to "audit-confirmed genuine problem fixes"**, no incidental refactoring; documentation drift (rule docs inconsistent with implementation) is fixable per repo convention.

**Non-goals**:

- No splitting of large files such as `editor.py` (IKMCZW has registered it as the next big-module-split candidate, to be filed separately);

- No new architecture rules added, only sync of existing rule docs vs implementation deviations;

- Dims 7/8 do not repeat IKMCZW's already-completed expansive checks, only cross-reference + incremental re-review;

- No profiler-unbacked performance "optimizations";

- No push within the closed-loop flow (push only executed once uniformly at wrap-up per this task's instruction).

## II. Investigation and Evidence Gathering (performed by plan author, 2026-10-16, worktree `enh/full-repo-audit` @ `b36f9b3`)

### 2.1 Baseline Gates

| Probe | Result | Source |
|---|---|---|
| `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | 0 errors / 0 warnings / 0 informations, exit 0 | **Verified by plan author** |
| `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | 31 passed, exit 0 | **Verified by plan author** |
| `.venv\Scripts\python.exe -m pytest tests/ -q` | Ran to 14% within probe time limit (100% passed with no failure points) then timed out; full baseline draws on branch's existing execution record (HEAD is that task's backfill commit): all green exit 0, `--cov --cov-fail-under=75` measured **91.92%** | Probe + [repo-structure-audit-plan.md §VI](repo-structure-audit-plan.md) |
| `git status --porcelain` | Working tree clean | **Verified by plan author** |
| `git log --format=%s -40` | All 40 entries in `type(scope): subject` English conventional form (`!85`/`!84` prefixes are Gitee push reference markers, not commit message bodies) | **Verified by plan author** |

### 2.2 Code-Side Evidence

| Evidence point | Measurement | Basis clause | Conclusion |
|---|---|---|---|
| `yate/` module count / lines | 139 `.py` / 33,170 lines (guard口径 `splitlines()`) | — | Audit scope baseline |
| `tools/` module count / lines | 60 `.py` / 11,875 lines | — | Audit scope baseline |
| `tests/` module count / lines | 99 `.py` / 44,996 lines (tests have no size threshold, architecture-boundaries §III.7) | §III.7 | Compliant |
| `yate/` + `tools/` files >800 lines | `editor.py` 1024, `buffer.py` 1069, `langdefs.py` 813, `vim.py` 1184, `tools/pack/wiki.py` 1495 — **item-by-item consistent with rule §III.7 exemption list registration, zero drift** | §III.7 | Consistent (after IKMCZW sync) |
| Bare `except:` (no type) | 0 occurrences (yate/ + tools/ + tests/) | python-coding-style §4.5 | Compliant |
| `import subprocess` surface | `services/shell.py:43,72`, `services/fonts.py:113,281`, `editor_term/pty_proc.py:255` (with `# noqa: S603 - argv from config/user` note), `editor.py:421` (callback forwarding) | pr-review §3.2 | Verify input sources during execution |
| `shell=True` | `services/shell.py:74`, `tools/pack/wiki.py:629` | pr-review §3.2 | **Suspicion**: verify during execution whether user-controllable string can reach command line |
| `exec()` / `eval()` | `yaterc.py:170`, `editor_view/theme_files.py:70` (both with `# noqa: S102 - intentional ...` note); `services/extensions/lua/runtime.py:67,131,143-146` (extension sandbox API surface) | pr-review §3.2 | **Suspicion**: verify namespace sandbox boundary during execution |
| Hardcoded secrets (password/secret/api_key/token assignment literals) | 0 occurrences | pr-review §3.2 | Compliant |
| `# type: ignore` / `# pyright: ignore` | yate/ totals 13: `editor_view/themes.py:483,485,490,511` (reportUnnecessaryIsInstance ×4), `editor_term/pty_proc.py:228-232,430,577` (platform imports + ctypes ×7), `editor_syntax/engine.py:83` (no-any-return ×1), `tools/smoke_test/harness.py:56` ×1; several in tests/ | python-coding-style §4.2 | **Suspicion**: §4.2 requires review approval with stated reason in very special cases — verify per-occurrence completeness of annotation reason during execution |
| Bilingual manual pairing (`yate/docs/`) | extensions / lsp / themes / yaterc total 4 pairs `.en.md`/`.zh.md` + `README.md`, **all paired** | doc-conventions §III | Compliant |
| Absolute paths in `.trae/` docs | 32 hits, all in legacy docs (historical audit records / old plans) | doc-conventions §V ("legacy migrated gradually on next edit, no special cleanup") | Legacy exemption; no new ones added in this round's new docs |
| Commit discipline | Most recent 40 all conventional (see 2.1) | git-commit-message | Compliant |
| Architecture guard surface | `tests/test_architecture.py` 31 cases all green (verified); R6 `TYPE_CHECKING`, relative imports, naming guards and other static items guaranteed by guards | architecture-boundaries §VI | Compliant |

### 2.3 Existing Audit Background (avoid duplicate work)

- **Dim 7 (project structure) / Dim 8 (single responsibility)**: IKMCZW just audited, conclusions in [`../reviews/2026-10-16-repo-structure-audit.md`](../reviews/2026-10-16-repo-structure-audit.md) — structure without misplacement, naming without violations, >800-line exemptions without omissions, exemption line counts synced. This round does only incremental re-review (line drift and new files).

- Other cross-referenceable recent reviews: `../reviews/2026-10-12-full-review.md` (full review), `../reviews/2026-10-12-perf-profiling.md` (performance), `../reviews/2026-10-16-find-replace.md` (find-replace multiple rounds), `../reviews/2026-10-13-extension-system-enhance.md` (extension system) — findings duplicate with existing reviews are cited, not re-reported.

- `.trae/reviews/legacy-issues.md` is the historical-legacy summary; audit findings must not be duplicate-registered with it.

## III. Dimension × Method Matrix (12-dimension audit design)

| # | Dimension | Audit target & evidence method | Judgment basis (rule clause) | Cross-reference |
|---|---|---|---|---|
| 1 | Functional correctness | Boundary spot-check of kernel hot paths (`editor_core/buffer.py`, `editor_term/emulator.py`, `keymaps/vim.py`, `flows/*`): empty input / `None` / zero / oversized values / mutable default args; findings must include reproduction steps | pr-review SKILL §3.1 | 2026-10-12-full-review |
| 2 | Security | Confirm each §2.2 suspicion: `shell=True` input source (shell.py:74 / wiki.py:629), `exec` namespace (yaterc.py:170 / theme_files.py:70), lua runtime sandbox, `tools/yxp` unpack path traversal (existing fix regression re-check) | pr-review SKILL §3.2 | ext-enh-review series |
| 3 | Performance | O(n²) loops / I/O inside loops / repeated computation / string concatenation — **register only suspicions**, fixes require profiler measurement first | pr-review SKILL §3.3; python-coding-style §6.3.1 | 2026-10-12-perf-profiling |
| 4 | Maintainability | Mechanical check against python-coding-style §V checklist: public symbol docstring, complete type annotations (pyright already 0), magic numbers, nesting >3, duplicated logic, `from __future__` position | python-coding-style §I/§II/§V | 2026-10-03-python-code-review |
| 5 | Robustness | Full scan of `except` surface: bare except (already 0), `except Exception` missing BLE001 note, silent except blocks (no log, no feedback), resource leaks (open / Popen without with) | python-coding-style §4.5 | — |
| 6 | Extensibility | 14 frozen extension facade names (guard #31), registry / callback / `*Flows` access list (§III.8 six steps), bilingual plugin manual referenced import paths vs implementation verified name-by-name | architecture-boundaries §III.8, §IV | extension-system-enhance |
| 7 | Project structure soundness | Incremental re-review: package structure / `__init__` laziness (§III.5 three-layer form) / near-empty modules / new-file misplacement | architecture-boundaries §III.5, §III.7 | **IKMCZW (2026-10-16)** |
| 8 | Module single-responsibility | Incremental re-review: exemption list line drift + single-responsibility argument re-check + near-threshold watch items (`services/yxp.py` 705, `editor_view/panes.py` 694) | architecture-boundaries §III.7 | **IKMCZW (2026-10-16)** |
| 9 | Architecture boundary rules | R1–R14 signal grep (R1/R2/R3/R4/R5/R6/R10/R11/R12/R14) + architecture tests 31 cases all green (already verified) | architecture-boundaries §I/§VI | 2026-10-07-repo-architecture-audit |
| 10 | Gate rules | Four-gate terminal measurement: pyright (verified 0/0/0) + full pytest + architecture tests (verified 31) + `--cov-fail-under=75` (branch record 91.92%) | pr-review SKILL §3.6; misc-rules §III | — |
| 11 | Code documentation conventions | `.trae/` new doc relative paths (§V), doc naming (§I/§II), bilingual manual sync (§III, verified 4 aligned), code comments English (misc-rules §IV), `#:` constant comments (python-coding-style §2.5) | doc-conventions; misc-rules §IV | 2026-10-05-doc-review-sweep |
| 12 | Rule discipline | git-commit-message (verified compliant), misc-rules §I/§II (PowerShell here-string / verification Python scripts), §III gate exemption judgment, SIZE_EXEMPT_FILES and §III.7 two-place sync (verified consistent), `# type: ignore` per-occurrence approval reason completeness | misc-rules; git-commit-message; python-coding-style §4.2 | — |

> Finding severity follows pr-review SKILL: `[BLOCKER]` (security / architecture violation / red gate) / `[MAJOR]` (boundary bug / significant perf / swallowed exception) / `[MINOR]` (style readability, registered without blocking). Confirmed genuine problems (BLOCKER/MAJOR) fixed; MINOR registered as todo.

## IV. Alternative Options and Rejection Rationale

- **Option A (adopted)**: Evidence-led three-wave execution — wave-1 parallel domain-separated evidence gathering (read-only probes), wave-2 main agent summarizes and lands review record + genuine-problem classification, wave-3 confirmed fixes + gates + pr-review iteration. Rationale: the issue's deliverable is "multi-dimensional audit", audit is evidence-led; fix scope unknown, land facts first then file per doc-conventions §II.2, avoiding baseless arbitrary changes.

- **Option B (rejected)**: Audit and fix integrated (fix while auditing). Rejection: unattended period has no human adjudication, changing product source on unconfirmed "suspected problems" is high-risk; violates this task's hard constraint "only confirmed genuine-problem fixes, no incidental refactoring"; review record is a read-only facts document, mixing in fix actions breaks doc-conventions §II.1 form convention.

- **Option C (rejected)**: Fully re-audit all 12 dimensions. Rejection: dims 7/8 were just audited by IKMCZW (same day) with measured zero drift, re-expanding is pure waste; per this task's constraint changed to cross-reference + incremental re-review.

- **Option D (rejected)**: Split sub-plan directory `.trae/documents/full-repo-audit-plans/`. Rejection: this task assigns a single plan document as landing path (exclusive-file-list hard constraint); fix-phase artifacts land per doc-conventions §II.2 as `<task>-review-fixes-plan.md` at documents root (existing compliant precedent `repo-audit-fixes-plan.md`), no sub-plan directory.

## V. Step-by-Step Implementation Plan

### 5.0 Execution Flowchart

```mermaid
flowchart LR
    A[Plan landed + commit] --> B
    subgraph B[wave-1 parallel evidence 2~3 per batch]
        B1[Step1 correctness+robustness]
        B2[Step2 security+perf]
        B3[Step3 maintainability+extensibility+doc-conventions]
    end
    B --> C[Step4 structure/responsibility/boundary incremental re-review main agent]
    C --> D[Step5 summarize land review record + genuine-problem classification]
    D -->|needs fix| E[Step6 fix execution separate commit]
    D -->|zero genuine problem| G
    E --> G[Step7 full gates main agent runs personally]
    G --> H[Step8 pr-review iteration]
    H -->|BLOCKER/MAJOR| E
    H -->|none| I[Step9 backfill+stepwise commit+unified push]
```

### 5.1 Subagent Task-Brief Essentials (wave-1 common, per subagent-workflow §II)

- **Sole normative source**: This plan document + all 8 files in `../rules/`, declaring "this is authoritative, don't guess from common sense";

- **Permission mode**: Explicit `bypassPermissions` (subagent-workflow §V.1); **batch size 2~3, hard cap 6**; probe liveness same turn after spawn, on death judgment main agent takes over;

- **Report format**: Change list + actually executed commands and results (incl. exit codes) + unresolved items and reasons;

- **Trust only landed results**: Findings claimed by members must be independently re-verified by main agent (re-run grep / probes / tests) before writing into review record;

- **Model scheduling**: Per subagent-workflow §VI time-of-day table, not re-written line by line.

### 5.2 Waves and Steps Table

| Wave | Step | Executor | Exclusive file list |
|---|---|---|---|
| wave-1 | Step 1 ∥ Step 2 ∥ Step 3 | Subagent ×3 (read-only evidence, may split 2+1) | Each produces only a report (no disk write); findings reported as "file:line → evidence → reproduction command" list, landed by main agent after re-verification |
| wave-2 | Step 4 → Step 5 | Main agent | `../reviews/2026-10-16-full-repo-audit.md` (new) |
| wave-3 | Step 6 → Step 7 → Step 8 | Main agent (when fix surface large, dispatch plan-executor subagent, exclusive file list split by fix item) | Temporarily demarcated by fix item; no cross-item |
| wave-4 | Step 9 | Main agent | This plan document backfill section |

Wave discipline: Files within same wave don't overlap and may run in parallel; next wave only after previous wave fully accepted (exit code 0); once a wave is approved no ad-hoc reordering, adjustments require backfilling this section with measured basis.

---

### Step 0 — Plan landed (completed, this commit)

- Input: §II evidence + §III matrix design;

- Changed file: `.trae/documents/full-repo-audit-plan.md` (new, this file);

- Output: Reviewable, executable multi-dimensional audit plan;

- Acceptance: Under unattended rule this line is the approval registration; commit message `docs(plan): add full-repo-audit plan for Gitee IKMD0E`.

### Step 1 — (wave-1) Functional correctness + robustness evidence (dims 1, 5)

- Input: §III matrix rows 1, 5; `../reviews/2026-10-12-full-review.md` de-duplication list;

- Probe commands (read-only):

  - `.venv\Scripts\python.exe -m pytest tests/ -q --tb=no` (full regression baseline, redirect output to file to avoid probe timeout)

  - grep: `except Exception` (verify BLE001 note), `except\s*(Exception)?\s*:\s*pass` (silent swallow), `open\(` without adjacent `with`, mutable default arg `def\s+\w+\([^)]*=\s*(\[\]|\{\})`

- Output: Findings list (file:line → evidence → reproduction command/test → severity);

- Acceptance: Each BLOCKER/MAJOR finding must attach reproducible evidence (failing test or minimal repro script run output); re-verification command exit codes recorded truthfully.

### Step 2 — (wave-1) Security + performance evidence (dims 2, 3)

- Input: §II.2 suspicion list (shell=True ×2, exec ×2, lua runtime, yxp unpack);

- Probe commands (read-only):

  - Read closely `yate/services/shell.py:43-90`, `tools/pack/wiki.py:600-650`: verify source and escaping of user-controllable fragments in command string construction;

  - Read closely `yate/yaterc.py:150-180`, `yate/editor_view/theme_files.py:30-80`: namespace construction (whether `__builtins__` is restricted, whether path source is user config dir);

  - grep: `requests|urlopen|http` (tools external-call surface), `shutil.rmtree|unlink|rename` (dangerous file-op input sources);

  - Performance: register only suspicions (O(n²) / I/O in loop / repeated computation), no optimization;

- Output: Security-surface confirmation conclusion (each suspicion: reachable / unreachable + basis) + performance suspicion registration;

- Acceptance: Security conclusion must describe the "input source → propagation path → sink" chain, not guess by name.

### Step 3 — (wave-1) Maintainability + extensibility + doc-conventions evidence (dims 4, 6, 11)

- Input: §III matrix rows 4, 6, 11;

- Probe commands (read-only):

  - grep: public function missing docstring (after `^def [a-z]` next 3 lines no `"""`, sampling method), `Optional\[|Union\[|Dict\[|List\[` (legacy style regression), `from .` (relative import, outside-guard tests/tools surface), Chinese comments (misc-rules §IV: `# [\u4e00-\u9fa5]` scan `yate/ tools/`);

  - Verify `yate/docs/extensions.en.md` / `extensions.zh.md` referenced API names against `services/extensions/__init__.py` 14 names one-by-one aligned (bilingual diff);

- Output: Findings list (same format as Step 1);

- Acceptance: Each finding tagged with corresponding rule clause number; MINOR level registered only, not filed.

### Step 4 — (wave-2) Structure / responsibility / architecture-boundary incremental re-review (dims 7, 8, 9, main agent)

- Input: `../reviews/2026-10-16-repo-structure-audit.md` full text + §II.2 measurements;

- Probe commands (read-only):

  - `git diff master...HEAD --stat` (this branch zero code changes, prevent contamination);

  - Line-drift re-measure (`splitlines()`口径, for exemption list 5 files);

  - `pytest tests/test_architecture.py -q` (verified 31 passed);

- Output: Incremental re-review conclusion (expected: zero drift, zero new violations; if drift, treat as fixable doc-drift item);

- Acceptance: Don't repeat IKMCZW already-audited conclusions, only cite + increment.

### Step 5 — (wave-2) Summarize land review record + genuine-problem classification (main agent)

- Input: All re-verified findings from Steps 1–4;

- Changed file: New `../reviews/2026-10-16-full-repo-audit.md` (read-only facts document: baseline gate table + 12-dimension per-dimension findings and verification conclusions + cross-references to existing reviews), and cross-link with this plan document; if reviews index `../reviews/README.md` needs entry registration, supplement too;

- Output: Confirmed genuine-problem list (BLOCKER/MAJOR, each with fix suggestion) → small fix surface goes to Step 6, large fix surface (expected ≥3 files or multiple approaches) filed per doc-conventions §II.2 as `full-repo-audit-review-fixes-plan.md` (review record → fix plan cross-linked);

- Acceptance: Doc naming compliant (date prefix + hyphen word separation), all in-repo references relative paths (doc-conventions §V), pure-doc changes exempt from tests per misc-rules §III (mixed changes run full gates).

### Step 6 — (wave-3) Confirmed genuine-problem fix

- Input: Step 5 genuine-problem list (limited to audit-confirmed BLOCKER/MAJOR + doc drift, no incidental refactoring);

- Changed file: Exclusive list demarcated by fix item (specified to file:line in Step 5 output during execution; expected form reference: `# pyright: ignore` note-reason completion is comment-level, `shell=True` suspicion if confirmed is local change in `services/shell.py`); when touching architecture boundaries, sync `tests/test_architecture.py` guard cases (new guard must attach negative drill: backfill confirming violation is intercepted then revert);

- Output: Each fix item separate commit (`git-commit-message.md` convention, e.g. `fix(security): ...` / `docs(rules): ...`), commit only, no push;

- Acceptance command: Each fix item runs its impact-surface tests + `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q`;

- Rollback: Single item `git revert <commit>`.

### Step 7 — (wave-3) Full gates (main agent runs personally, all exit codes 0 to pass)

- Acceptance commands (worktree sandbox interpreter):

  - `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/`

  - `.venv\Scripts\python.exe -m pytest tests/ -q` (long run: redirect output, avoid probe-timeout misjudgment)

  - `.venv\Scripts\python.exe -m pytest tests/ -q --cov --cov-fail-under=75`

  - `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q`

- Judgment: Any red gate = BLOCKER, back to Step 6; timing-type flaky failures re-run to confirm per subagent-workflow §III.3 before concluding, don't directly change assertions.

### Step 8 — (wave-3) pr-review skill audit iteration

- Input: `git diff master...HEAD` all changes;

- Method: `../skills/pr-review/SKILL.md` `review` mode (six dimensions + four gates, real exit codes);

- Judgment: BLOCKER/MAJOR exists → back to Step 6 fix iteration; only MINOR → register todo; iteration unlimited, until `Overall: APPROVE`.

### Step 9 — (wave-4) Backfill and commit, unified push

- Input: All gate measured numbers, deviation records, pr-review conclusion;

- Changed file: This plan document §VI backfill (real before/after numbers, step-commit mapping, deviation records and measured basis);

- Commit discipline: Each step artifact separate commit (`docs(reviews)` / `fix(...)` / `docs(plan)` separately, multi-line commit message in PowerShell use here-string, misc-rules §I);

- **Push**: After all steps complete and pr-review has no BLOCKER/MAJOR, per this task instruction **unified single `git push`** (this line is this task's explicit authorized deviation from task-orchestration §II "no push within closed loop", registered in §VI deviation record).

## VI. Risk List and Rollback Paths

| Risk | Mitigation / rollback |
|---|---|
| Security suspicion false positive leading to wrong product-code change | Step 2 mandates "input source → propagation → sink" chain evidence; unreachable registered as "verified pass", no code change |
| Fix introduces regression | Fix limited to confirmed genuine problems + each item separate commit + impact-surface test + full-gate backstop; rollback `git revert` single commit |
| Full pytest long run triggers probe timeout | Step 7 specifies redirect-output long run; verified zero failure points within 14%, timeout is not a quality signal |
| Subagents running pytest concurrently interfere (timing flaky) | subagent-workflow §III.3: re-run to confirm before concluding; evidence-gathering subagents don't run same test file concurrently |
| pr-review iteration non-convergent | Iteration unlimited but each round's findings must degrade-converge; MINOR registered to `legacy-issues.md` or todo, don't block wrap-up |
| Dims 7/8 conflict with IKMCZW conclusions | Cross-reference is sole fact source; register only when incremental re-review finds new drift, note "increment on IKMCZW" |
| Doc-drift fix scope out of control (incidental cleanup) | Doc fixes limited to measured drift of "rule docs inconsistent with implementation"; legacy absolute paths (32 occurrences, §2.2) exempt per §V "migrate on next edit", no special cleanup |
| Push deviates from closed-loop discipline | Only once at end of Step 9, authorized by this task instruction, registered in deviation record |

## VII. Execution Record Backfill (2026-10-16 terminal state)

### Gate Measurements (main agent ran personally, worktree sandbox)

| Gate | Baseline (§2.1) | Terminal |
|---|---|---|
| `pyright yate/ tests/ tools/` | 0/0/0, exit 0 | **0/0/0, exit 0** |
| `pytest tests/ -q` | All green (branch record) | **All green, exit 0** |
| `pytest tests/test_architecture.py -q` | 31 passed | **31 passed, exit 0** |
| `pytest tests/ -q --cov --cov-fail-under=75` | 91.92% (branch record) | **91.98% ≥ 75%, exit 0** |

### Step-Commit Mapping

| Step | Commit | Content |
|---|---|---|
| Step 0 | `852b08b` | This plan landed |
| Step 5 | `fa88bd6` | Review record landed (12 dims: 3 MAJOR / 11 MINOR registered / 1 false-positive rejected) |
| Step 5 | `dff0644` | Fix plan filed (full-repo-audit-review-fixes-plan.md) |
| Step 6 Fix-A+B | `5601a7b` | emulator EL clamp + S/T count clamp + 4 guard cases (81 passed) |
| Step 6 Fix-C | `7bc9c4c` | Project rc and cwd/themes trust gating + tests + bilingual docs (**entirely reverted on 2026-10-17**, see deviation record 6) |
| Step 6 Fix-D | `243afef` | Comment/doc-level compliance 4 places (F-5/F-6/F-8/F-9) |
| Step 7 | — | Full four gates all green (see table above) |
| Step 8 | — | pr-review (review mode, six dims + four gates real exit codes): **Overall: APPROVE**, no BLOCKER/MAJOR; 2 MINOR only registered (`is_trusted` startup double store read overhead negligible; new bilingual subsection line asymmetry, content already aligned) |
| Step 9 | This commit + unified push | Backfill and push (push explicitly authorized by total-task instruction, see deviation record 4) |

### Deviation Records (all with measured basis)

1. **Fix-A and Fix-B merged into one commit** (plan originally one commit per Fix): Both changes fall in adjacent regions of the same pair of files (emulator.py + test_terminal_emulator.py); under unattended conditions splitting by hunk has risk > benefit; commit body names F-1/F-2 separately, rollback granularity loss acceptable.

2. **Fix-C gate function named `gate_project_rc` (public, no underscore)**: Task brief suggested name `_gate_project_rc` was judged 1 error by pyright strict's reportPrivateUsage (tests importing private name) (§4.2 forbids ignore exemption); renamed to 0 diagnostics, semantics and signature unchanged (executor measured).

3. **wave-1 evidence subagents have no shell execution capability**: Three probe commands (full pytest / pyright / repro script) independently supplemented by main agent (A-1 IndexError repro, A-2 hang repro, baseline gates all green), consistent with "trust only landed results, main-agent re-verify" discipline.

4. **Push within closed loop**: task-orchestration §II specifies commit-only-no-push within closed loop; this task's user instruction item 8 explicitly requires "after all tasks complete, push", executed once uniformly at end of Step 9 per instruction `git push`.

5. **Subagent report false positive rejected 1 item**: In F-8 "architecture-boundaries.md:10 reference count drift" re-verified by main agent as false positive (that line references app-layering-refactoring-plans/ which actually has plan_a–g and is compliant), recorded in review record §III.

6. **Fix-C reverted (2026-10-17 user adjudication)**: Owner ruled trust responsibility domain limited to extensions, project yaterc is vimrc-style deliberate design, no workspace trust gating (cwd/themes same); `7bc9c4c` reverted (`2cb30cc`, incl. tests and bilingual docs), F-4 in review record §III changed to register "user adjudication no fix". Post-revert re-test: pyright 0/0/0, full pytest exit 0, architecture 31 passed.

   Also: During Fix-C landing, per user instruction attempted to migrate the gate function to yaterc.py / adjust call host, both discarded without commit; the same-named functions `gate_project_rc` / `gate_cwd_themes` naming and call host discussion invalidated with the revert, trust.py restored to original state (extensions-only).

### Registered Todos (MINOR, don't block wrap-up)

F-3 (vim count no upper bound), F-7 (4 silent-swallow exceptions), P-1~P-5 (performance suspicions, fixes require profiler first), F-10 (verify_matrix.ps1 Chinese comments / quotative Chinese rule blanks), F-11 (`*-feature` legacy naming), F-12 (ext-api-parity-plans underscore word-separation legacy), lua runtime lupa closure watch item, pb6 probe Popen backstop — details in [`../reviews/2026-10-16-full-repo-audit.md`](../reviews/2026-10-16-full-repo-audit.md) §II/§III.
