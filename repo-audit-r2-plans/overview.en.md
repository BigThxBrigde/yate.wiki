# repo-audit-r2 Overview: Full-Repository Multi-Dimensional Deep Audit and Remediation Plan

- Branch: `ref/repo-audit-r2` (worktree `../yate-repo-audit-r2`)

- Phase: **Plan only** (no changes to `yate/`, no changes to `tests/`); all documents in this directory are to be executed only after approval

- Sole source of truth: `.trae/rules/` (8 rule files), `.trae/agents/plan-architect-designer.md`

- Evidence gathering: read-only probes run personally by the main agent (one-off scripts placed in `.tmp_probe/`, deleted after verification, **not committed to the repo** —

  per `misc-rules.md` §二)

---

## I. Goals and Non-Goals

### Goals

Run a **new** round of multi-dimensional audit across the entire yate repository (12 dimensions, see §V coverage matrix), and produce for each new finding a

**directly executable remediation plan** (located to `file:line`, with detailed test cases and executable acceptance commands),

and split it into non-overlapping sub-plans + strict waves per the scaling discipline of `plan-architect-designer.md`.

### Non-Goals (hard boundaries)

- **No** structural refactoring (`editor_view/` sub-domaining, `tools/pack` rename, `editor.py` split) —

  the prior audit [`2026-10-17-repo-structure-layering-audit.md`](../../reviews/2026-10-17-repo-structure-layering-audit.md)

  §IV already ruled these as "separate project filing", not reopened in this round.

- **No** workspace trust gating — F-4 has been finally ruled by the repo owner (`2026-10-16-full-repo-audit.md`

  §III "2026-10-17 addendum": `2cb30cc` already reverted); this round only **records it as a known trade-off**.

- **No** performance optimization without profiler measurement (`python-coding-style.md` §6.3 item 1).

- **No new** `Protocol` / `TYPE_CHECKING` / `Any` abuse / `EventBus` (R2 / R6 / §III.1).

---

## II. Relationship to Prior Audits (No Duplication of Prior Conclusions)

Items already fixed, verified as **zero drift** in this round, and no longer listed as pending:

| Prior ID | Content | This round's verification |
|---|---|---|
| F-1 | `editor_term/emulator.py` EL1 pen out of bounds | Fixed: `emulator.py:597` `col = min(col, self.cols - 1)` |
| F-2 | `S`/`T` count has no upper bound | Fixed: `emulator.py:676,681` clamped `min(count, bottom - top + 1)` |
| C-1 | §I dependency graph missing L2→L3 exception | Fixed: `architecture-boundaries.md:102` already has `EV -.-> EXTF` dashed line |
| C-2 | R12 UI-free list missing `dist_meta.py` | Fixed: `architecture-boundaries.md:402` already listed |
| C-3 | `tests/README.md` module count outdated | Fixed (commit `a9fbebf`) |
| C-4 | emulator S/T clamping semantics | Fixed (commit `cab9fa3`) |
| C-5 | `keymaps/keys.py` trailing blank line | Fixed (commit `6c92695`) |
| C-6 | §I list missing 3 names | Fixed (commit `b4df3d8`, `__main__.py`/`yaterc*` added) |
| S-1/S-2 | keymaps layer rank / L2→L3 registration | Fixed (commit `c525d70`/`e13cce3`) |

**This round's measured verification (architecture guard surface)**: `_LAYER_RANKS` + AST import graph measured **3** upward edges —

`editor_view/statusbar.py → yate.services.extensions` (including `.bridges`, 2 edges, within

`UPWARD_EDGES_FROZEN`, compliant) and `extensions/python_lsp.py → yate.services.extensions`

(1 edge, **plugin exempted per §I plugin item**, and `tests/test_architecture.py`

`test_no_unregistered_upward_imports` explicitly skips `extensions/`, guard consistent with rule text).

---

## III. Sub-Plan Index

| Wave | Sub-plan | Topic | Dimensions touched | Exclusive file count |
|---|---|---|---|---|
| wave-1 | [`repo-audit-r2-doc-hygiene-plan-a.md`](repo-audit-r2-doc-hygiene-plan-a.md) | Doc/comment conventions and real-path desensitization | 11, 12 | 3 |
| wave-1 | [`repo-audit-r2-code-style-plan-b.md`](repo-audit-r2-code-style-plan-b.md) | Line width, maintainability residue, naming discipline | 4, 11, 12 | 5 |
| wave-2 | [`repo-audit-r2-robustness-plan-c.md`](repo-audit-r2-robustness-plan-c.md) | Silent exception swallowing, timer lifecycle | 1, 5 | 4 |
| wave-2 | [`repo-audit-r2-architecture-plan-d.md`](repo-audit-r2-architecture-plan-d.md) | Architecture guard gaps (3 new cases + rule sync) | 9 | 3 |
| wave-3 | [`repo-audit-r2-telemetry-plan-e.md`](repo-audit-r2-telemetry-plan-e.md) | Gate-bypass weaknesses (coverage/smoke integration) | 10 | 3 |

## IV. Execution Wave Table (sole basis for scheduling)

```mermaid

flowchart TD

    W1["wave-1 (parallel, files non-overlapping)<br/>plan_a doc conventions ∥ plan_b code style"]

    W2["wave-2 (serial: depends on wave-1 acceptance)<br/>plan_c robustness ∥ plan_d architecture guard"]

    W3["wave-3 (serial: depends on wave-2 acceptance)<br/>plan_e gate closure"]

    W1 --> W2 --> W3

```

| Wave | Parallel unit | Entry condition | Exit condition (all must be met to advance) |
|---|---|---|---|
| wave-1 | `plan_a ∥ plan_b` | Plan approved | Acceptance commands of both sub-plans **exit code 0** |
| wave-2 | `plan_c ∥ plan_d` | wave-1 exit condition met | Acceptance commands of both sub-plans **exit code 0** |
| wave-3 | `plan_e` | wave-2 exit condition met | Full gate (pyright + pytest + architecture + coverage + smoke) **exit code 0** |

**File non-overlap check** (wave-1):

- `plan_a`: `tools/probes/win32im_probe.py`, `tests/test_cells.py`,

  `tests/test_lua_extensions.py`

- `plan_b`: `tools/smoke_test/scenarios/files.py`,

  `tools/smoke_test/scenarios/workspace_nav.py`, `tests/test_app_find.py`,

  `.trae/documents/ext-api-parity-plans/ext-api-parity-plan-a.md`…`ext-api-parity-plan-d.md` (rename)

wave-2's `plan_c` and `plan_d` exclusive files have no intersection (see each sub-plan's "Exclusive File List" section).

**The wave table, once approved, must not be reordered mid-execution**; if adjustment is truly needed, backfill this file and document the measured basis

(`task-orchestration.md` §II step 6).

---

## V. Dimension Coverage Matrix (12 dimensions, each logged)

> Each cell gives: scope of check / conclusion (zero findings also logged, stating what was checked and on what basis).

> All based on read-only probe output run personally by the main agent, see §VII.

| # | Dimension | Check scope (command/file) | Conclusion |
|---|---|---|---|
| 1 | Functional correctness | `editor_term/emulator.py:586-682` (erase/scroll/insert-delete full clamp check), `editor_core/buffer.py:196-260` (undo stack/bounds clamp/MAX_UNDO_STEPS), `editor_core/search.py:42-102`, `project_search.py:44-130`, `editor_lsp/manager.py:355-411` (timer pop + bg task tracking + shutdown cleanup), `editor_view/find_replace.py:342-402`, `diffview.py:157-181`, `manual.py:333-362` | **1 MAJOR new finding**: 3 `call_later` debounce points **missing teardown cleanup** (`plan_c`). Rest zero findings: count/bounds/empty input all clamped; LSP `shutdown_all` already cancels all `_change_timers` (`manager.py:621-623`) |
| 2 | Security | `services/yxp.py:1-120` (`_DRIVE_RE`/zip-slip/digest double-check), `editor_view/theme_files.py:52-102` (exec boundary + `_loaded_theme_files` dedup), `extensions/loader.py:34-235` (A13 rollback scope + shadow report + trust gating `loader.py:287-293`), `services/extensions/lua/runtime.py:39-97` (chunkname constant, no user interpolation), `services/shell.py:41-80` (shell=True but cwd not in command string), `cli.py:375-400` (rc execution path) | **Zero new defects**. 7 items confirmed one-by-one as **known trade-offs or already mitigated** via "input source → propagation → sink": project rc unconditional exec (repo owner ruling, §II non-goal); rc-declared extension paths loaded unconditionally (`loader.py:282-286` comment explicitly writes deliberate user action); lua runtime not yet wrapping lupa sandbox (existing MINOR observation, no change in this round's review) |
| 3 | Performance | `editor_core/search.py:50-64` (per-key full-buffer `finditer`), `project_search.py:88-130` (`max_file_bytes=2MB` / `max_matches=2000` cap + `progress` callback), `workspace.py:112-181` (`_dir_ignore_cache` mtime key + upper-bound clear), `editor_term/emulator.py:630-682` (per-line shift), `editor_core/buffer.py:234-240` (undo cap 1000) | **Zero new**. P-1~P-5 existing MINOR all still present and **already capped/cached**, no optimization without profiler measurement (`python-coding-style.md` §6.3 item 1). New checkable point: `project_search.py:121`'s `max_matches - total` may go negative after `total` hits cap — but `:128`'s `if total >= max_matches: break` already exits first, **measured unreachable**, recorded as "checked, no issue" |
| 4 | Maintainability | `services/events.py:120-152` (`unsubscribe` no dedup, VS Code disposables semantics, docstring explicit), `theme.py:128-158` (subscribe dedup + idempotent unsubscribe), `editor_core/search.py:42-48` (`_compile` pure delegation to `project_search.compile_query`, single semantic source) | **Zero new structural duplication**. `plan_b` handles 3 line-width + 1 naming-discipline residue (`ext-api-parity-plans/ext-api-parity-plan-a.md` etc. 4 underscore filenames, doc-conventions §I hard requirement) |
| 5 | Robustness | Repo-wide `except` handler AST scan (bare `except` **0**), 44 `body=[Pass]` silent blocks read one-by-one, `editor_view/manual.py:175-230` (`MarkdownDocScreen`), `diffview.py:157`, `find_replace.py:210` | **2 MAJOR new findings**: (a) `MarkdownDocScreen` **has no `on_unmount`**, its `_search_timer` (`manual.py:219`) still fires after the screen is dismissed (`plan_c`); (b) 4 silent exception-swallowing spots of existing F-7 **still not fixed** (`manager.py:367`, `manager.py:446`, `user_setup.py:279`, `fonts.py:226`) — a **residue of an existing issue**, closed in this round (`plan_c`) |
| 6 | Extensibility | `architecture-boundaries.md` §III.8 integration checklist 6 steps checked one-by-one (`editor.py` class attribute declarations / `_build_*` factory construction / assembly comments / `UI_FROZEN_FILES` registration), `services/extensions/__init__.py` facade 14 names, `flows/__init__.py` callback alias table | **Zero findings**. Measured `flows/` has **zero** `yate.editor`/`yate.app`/`yate.actions`/`yate.commands` imports (probe p4), integration checklist holds |
| 7 | Project structure reasonableness | `yate/` 140-module directory tree, `tools/` 8 subpackages, `tests/` flat, `pack/` vs `tools/pack/` same name | **Zero new**. S-3 (`editor_view` flat) / S-5 (`pack` same name) are existing "separate project filings", not reopened this round (§I non-goal) |
| 8 | Module single-responsibility | `splitlines()` caliber repo-wide sort, `SIZE_EXEMPT_FILES` (`tests/test_architecture.py:335-341`) vs rule §III.7 list item-by-item | **Zero drift**. Measured >800 lines exactly 5: `keymaps/vim.py` 1184, `editor_core/buffer.py` 1069, `editor.py` 1023, `editor_syntax/langdefs.py` 813, `tools/pack/wiki.py` 1495 — **item-by-item consistent** with exemption list. Near-threshold observations `services/yxp.py` 705 / `editor_view/panes.py` 694 (existing registration, re-verified consistent this round) |
| 9 | Architecture boundaries R1–R14 | Measured upward edges (probe p4), `_LAYER_RANKS` / `UPWARD_EDGES_FROZEN` / `UI_FREE_PACKAGES` / `UI_FREE_FILES` / `UI_FROZEN_FILES` / `EXTENSION_SUBMODULE_FROZEN` six tables full comparison, R1–R14 each grepped | **Zero violations**, but found **3 guard gaps** (`plan_d`): see §VI A-1~A-3 |
| 10 | Gate rules | `.github/workflows/test.yml` all 125 lines, `pyproject.toml:120-159`, `tests/test_architecture.py` 32-case list | **1 MAJOR new finding**: coverage gate `--cov-fail-under=75` **exists only in CI command line**, local `pytest tests/ -q` **entirely does not trigger coverage** (`pyproject.toml:127-132` comment explicitly states this is deliberate design); with `--cov-fail-under` absent there is no local fallback (`plan_e`). Smoke `tools.smoke_test` **not inside any CI job** (`plan_e`) |
| 11 | Code and doc conventions | `from __future__` full coverage (**0** missing), line width >100 scan, `# type/pyright: ignore` 20 spots read reason notes one-by-one, bare `except`/`import *`/`== None`/mutable default arg scan, Chinese comment scan (misc-rules §IV) | **3 new findings**: `tools/probes/win32im_probe.py:7` **local real path** (doc-conventions §V explicitly forbidden, `plan_a`); `tests/test_cells.py:68` + `tests/test_lua_extensions.py:470` **comments contain non-ASCII full-width chars** (misc-rules §IV, `plan_a`); 4 line-width >100 (`plan_b`). `editor_syntax/engine.py:83` etc. 20 type-ignore **reason notes all complete** (checked one-by-one), check passed |
| 12 | Other rule discipline | `git log` latest 40 all conventional English, `.trae/agents` and `.trae/skills` sole source, relative import scan (**0**), PEP 695 `type` statement guard, no `*Feature/*Host/*Ops/*Delegate/*Controller` | **1 residue**: `.trae/documents/ext-api-parity-plans/ext-api-parity-plan-a.md`…`ext-api-parity-plan-d.md` four underscore-word sub-plan filenames violate doc-conventions §I ("no new underscore style"; existing to be migrated on next edit, `plan_b`). 2026-10-16 audit F-11 (`readonly-feature` filename) re-verified still present, registered as not-fixed (existing evidence attachment, same caliber as F-10) |

---

## VI. Findings Summary (all **new** or **residue of existing issues**, each with `file:line`)

### MAJOR

| ID | Finding | Location | Relation |
|---|---|---|---|
| M-1 | `MarkdownDocScreen` missing `on_unmount`, `_search_timer` still fires after screen dismiss | `yate/editor_view/manual.py:219`, `:333-345`; compare `find_replace.py:210-213`, `diffview.py:157-161` | **Brand new** |
| M-2 | F-7's 4 substantive silent exception swallowings still not fixed (no log, no feedback, literally violates `python-coding-style.md` §4.5 item 3) | `yate/editor_lsp/manager.py:367`, `:446`; `yate/services/user_setup.py:279`; `yate/services/fonts.py:226` | **Residue of existing issue** (`2026-10-16-full-repo-audit.md` §II dimension 5 F-7) |
| M-3 | Coverage gate only in CI command line; local `pytest tests/ -q` has no coverage fallback | `pyproject.toml:127-132`, `.github/workflows/test.yml:82` | **Brand new** (caliber gap) |
| M-4 | Smoke `tools.smoke_test` entirely outside CI gate surface | `.github/workflows/test.yml` all 125 lines (no smoke job) | **Brand new** |

### MINOR

| ID | Finding | Location | Relation |
|---|---|---|---|
| m-1 | Probe script contains **local real path** (local interpreter absolute path, desensitized) | `tools/probes/win32im_probe.py:7` | **Brand new** (doc-conventions §V) |
| m-2 | Comments contain non-ASCII full-width chars (misc-rules §IV requires all-English comments) | `tests/test_cells.py:68` (contains full-width parentheses `（）`), `tests/test_lua_extensions.py:470` (contains full-width `§` in `§三.5` reference residual as ASCII `??.5`) | **Brand new** |
| m-3 | 4 line-width >100 chars | `tools/smoke_test/scenarios/files.py:12`(104), `workspace_nav.py:30`(106), `tests/test_app_find.py:1`(112), `tools/probes/win32im_probe.py:7`(107) | **Brand new** (`python-coding-style.md` §1.1 line width 100) |
| m-4 | `.trae/documents/ext-api-parity-plans/` 4 underscore-word sub-plan filenames | `ext-api-parity-plan-a.md`…`ext-api-parity-plan-d.md` | **Existing residue** (F-12) |

### Architecture guard gaps (MAJOR, assigned to `plan_d`)

| ID | Gap | Basis |
|---|---|---|
| A-1 | No guard covering **`print()` used for debugging**. Measured 2 spots in `yate/` (`cli.py:266-372` 12 spots are normal CLI output, `diagnostics.py:125`, `logs.py:104`), all legitimate; but `python-coding-style.md` §4.6 explicitly "forbid `print()` for debugging", and no AST guard prevents regression | `python-coding-style.md` §4.6; `tests/test_architecture.py` §VI 32-case list has no corresponding item |
| A-2 | No guard covering **misc-rules §IV "comments and in-code annotation docs must be English"**. Measured 2 non-ASCII comments passing all gates (see m-2), proving the gap is real | `misc-rules.md` §IV |
| A-3 | No guard covering **doc-conventions §V "real-path desensitization"**. Measured m-1 passing all gates, proving the gap is real | `doc-conventions.md` §V |

---

## VII. Evidence Commands (read-only, run by main agent)

```powershell

# Gate baseline (coverage/smoke not re-run this round — forbidden in plan phase; below are read-only probes)

.venv\Scripts\python.exe -c "import pathlib;print(len(list(pathlib.Path('yate').rglob('*.py'))))"   # → 140

.venv\Scripts\python.exe .tmp_probe\p1.py excepts      # bare except / silent block scan

.venv\Scripts\python.exe .tmp_probe\p1.py ignore       # type ignore points

.venv\Scripts\python.exe .tmp_probe\p1.py future       # from __future__ coverage

.venv\Scripts\python.exe .tmp_probe\p2.py               # line width/mutable default arg/==None/import *

.venv\Scripts\python.exe .tmp_probe\p3.py               # absolute path scan

.venv\Scripts\python.exe .tmp_probe\p4.py               # upward edges + flows cross-layer imports

```

`.tmp_probe/` is a temporary directory, **deleted after plan approval and before execution begins** (`misc-rules.md` §II).

---

## VIII. Dependency Graph

```mermaid

flowchart LR

    R["Rules (.trae/rules/)"] --> O["This overview"]

    REV["Prior audit records<br/>.trae/reviews/"] --> O

    O --> PA["plan_a doc conventions<br/>wave-1"]

    O --> PB["plan_b code style<br/>wave-1"]

    PA --> PC["plan_c robustness<br/>wave-2"]

    PB --> PC

    PA --> PD["plan_d architecture guard<br/>wave-2"]

    PB --> PD

    PC --> PE["plan_e gate closure<br/>wave-3"]

    PD --> PE

```

## IX. Approval and Rollback

- **Approval**: This overview + 5 sub-plans, after user confirmation, enter execution per `task-orchestration.md` §II step 3.

- **Rollback**: Each sub-plan committed independently (`git-commit-message.md`: `type(scope): subject`, all English),

  rollback = `git revert <commit>`; `plan_a`~`plan_d` are pure additions (new guard cases + comment/line-width fixes +

  new logs), no change to runtime behavior, zero-risk rollback; `plan_e` changes `pyproject.toml` and CI config,

  rollback requires re-running the full gate once to confirm.
