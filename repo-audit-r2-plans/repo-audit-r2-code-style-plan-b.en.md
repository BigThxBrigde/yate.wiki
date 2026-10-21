# repo-audit-r2 · plan_b: Line Width, Maintainability Residue, and Naming Discipline

- Wave: **wave-1** (parallel with `plan_a`, files non-overlapping)

- Source dimensions: 4 (maintainability), 11 (code and documentation conventions), 12 (other rule discipline)

- Status: **Pending approval** (no code or test changes at this stage)

---

## I. Input

- Overview: [`overview.md`](overview.md) §V dimensions 4/11/12, §VI m-3, m-4

- Normative basis:

  - `python-coding-style.md` §1.1 (line width limit **100 characters**; when exceeding, split function signature/call parameters onto separate lines with 4-space hanging indent)

  - `python-coding-style.md` §2.2 (module docstring first line immediately follows `"""`; single-line docstring closes on the same line as it opens)

  - `doc-conventions.md` §I (sub-plan file naming `<task>-<subtask>-plan-<a|b|c...>.md`; "**no underscore word separation**" (existing counter-examples already renamed with the branch); directory names uniformly use hyphens)

- Relationship to prior conclusions: m-4 is **residue of F-12** (`2026-10-16-full-repo-audit.md` §II dimension 12);

  m-3 is **entirely new** (prior audit did not perform line-width scanning)

## II. Exclusive File List (only these 5 paths will be changed)

1. `tools/smoke_test/scenarios/files.py`

2. `tools/smoke_test/scenarios/workspace_nav.py`

3. `tests/test_app_find.py`

4. `.trae/documents/ext-api-parity-plans/plan_a.md` (rename)

5. `.trae/documents/ext-api-parity-plans/plan_b.md` (rename)

6. `.trae/documents/ext-api-parity-plans/plan_c.md` (rename)

7. `.trae/documents/ext-api-parity-plans/plan_d.md` (rename)

> Items 4–7 are `git mv` renames (content unchanged); they are listed in the exclusive list because renaming rewrites git index entries.

> **Line 7 of `tools/probes/win32im_probe.py` is NOT in this list** — its line-width violation is eliminated together with `plan_a`'s

> path-desensitization rework (see overview m-3 description).

---

## III. Specific Changes

### m-3a · `tools/smoke_test/scenarios/files.py:12` (measured 104 characters)

**Current state**:

```python

from tools.smoke_test.scenarios._base import message_text, run_command, type_path, type_text, wait_until

```

**Why it is a problem**: exceeds the 100-character limit of `python-coding-style.md` §1.1. The fix follows the isomorphic form of that rule's "function signature/call: split parameters onto separate lines aligned to the first parameter or with 4-space hanging indent" (the same applies to import lists):

**Fix**:

```python

from tools.smoke_test.scenarios._base import (

    message_text,

    run_command,

    type_path,

    type_text,

    wait_until,

)

```

(trailing comma retained — §1.1 requires trailing commas in lists/tuples.)

### m-3b · `tools/smoke_test/scenarios/workspace_nav.py:30` (measured 106 characters)

**Current state**:

```python

from tools.smoke_test.scenarios._base import cursor_path, message_text, run_command, type_text, wait_until

```

**Fix** (same form as above):

```python

from tools.smoke_test.scenarios._base import (

    cursor_path,

    message_text,

    run_command,

    type_text,

    wait_until,

)

```

### m-3c · `tests/test_app_find.py:1` (measured 112 characters)

**Current state** (module docstring first line):

```python

"""Prompt bar, command line, goto and completion headless Textual UI tests (run via pilot, no real terminal)."""

```

**Why it is a problem**: module docstring first line too wide. `python-coding-style.md` §2.2 permits multi-line docstrings (first-line summary + blank line + detailed description, closing `"""` on its own line); this file already has continuation content from line 3 onward, so simply wrap the first line into the §2.2 multi-line form without changing semantics.

**Fix**:

```python

"""Prompt bar, command line, goto and completion headless Textual UI tests.



Run via pilot, no real terminal.

"""

```

### m-4 · `.trae/documents/ext-api-parity-plans/` four underscore-separated filenames

**Current state** (measured via `dir /b`):

```

overview.md

plan_a.md

plan_b.md

plan_c.md

plan_d.md

```

**Why it is a problem**: violates `doc-conventions.md` §I — sub-plan files must be named `<task>-<subtask>-plan-<a|b|c...>.md` (the "**no underscore word separation**" entry lists `vim_keymap_review_plan.md` as a counter-example and notes that counter-example was already renamed to `vim-keymap-review-plan.md` with the branch). The 4 existing underscore files are the same-shaped residual from before (`2026-10-16-full-repo-audit.md` §II dimension 12 F-12 registered as "residual to migrate with next modification").

This change is exactly that "next modification," so it is closed out per the convention.

**Fix**: `git mv` to hyphenated form (`task` segment = directory name `ext-api-parity`):

| Before | After |
|---|---|
| `ext-api-parity-plans/plan_a.md` | `ext-api-parity-plans/ext-api-parity-plan-a.md` |
| `ext-api-parity-plans/plan_b.md` | `ext-api-parity-plans/ext-api-parity-plan-b.md` |
| `ext-api-parity-plans/plan_c.md` | `ext-api-parity-plans/ext-api-parity-plan-c.md` |
| `ext-api-parity-plans/plan_d.md` | `ext-api-parity-plans/ext-api-parity-plan-d.md` |

`overview.md` is **not renamed** (§I explicitly states "sub-plan directory overview `overview.md`, the only compliant fixed name").

### m-4 collateral-link verification (mandatory, otherwise renaming leaves broken links)

After renaming, all references pointing to these four files must be synchronized. **Verification method** (read-only, Phase 1 mandatory):

```powershell

.venv\Scripts\python.exe -c "import pathlib;print([f'{p.as_posix()}:{i}:{l.strip()}' for p in pathlib.Path('.').rglob('*.md') if '.venv' not in p.parts for i,l in enumerate(p.read_text(encoding='utf-8',errors='replace').splitlines(),1) if 'ext-api-parity-plans/plan_' in l])"

```

**Handling rules** (Phase 2 execute item-by-item per measured results):

- Matched items may **only** change the link target filename; **must not** alter any other content of the document containing the link;

- References must be written as **relative paths** (`doc-conventions.md` §V item 1); if somewhere an absolute path or repo-root absolute path was used, **conveniently fix it to a relative path per §V** and note it in the report;

- This round's `p3.py` probe has confirmed that within `.trae/documents/` there are **no** `ext-api-parity-plans/plan_` matches truncated, so every line of Phase 1 output must be processed individually — no sampling.

---

## IV. Alternatives and Rejection Rationale

| Alternative | Rejection rationale |
|---|---|
| m-3 use `# noqa: E501` style exemption for the three spots | `python-coding-style.md` §6.1 explicitly maps to PEP 20 "Special cases aren't special enough to break the rules," and §V quick-check list lists "line width ≤ 100" as a hard item; exemption comments are a bypass form explicitly forbidden by the rules (`plan-before-execute.md` §III "no vague steps allowed," architecture rules §VI last line "must not bypass via exemption comments" — same spirit). |
| m-3c keep single-line docstring, only move the over-wide part to a second line (no blank line) | Violates `python-coding-style.md` §2.2 "multi-line docstring: first-line summary + **blank line** + detailed description"; would produce a docstring form inconsistent with the rest of the repo (§6.3 item 2 "readability > style consistency" cannot be used to violate §2.2's explicit structural requirement). |
| m-4 only rename `plan_a.md`, keep the rest | The convention is directory-level: `doc-conventions.md` §I's naming table is a unified-form requirement for sub-plan files; changing only one would split the form within the directory, worse than not changing. |
| m-4 also rename `overview.md` to `ext-api-parity-overview.md` | `doc-conventions.md` §I hard-requires "sub-plan directory overview `overview.md` (**not** README.md")"; renaming would instead violate the rule. |

---

## V. New Test Cases (detailed three elements)

### m-3 gate self-proof (not added as a test, executed as an acceptance assertion)

Line width is a style gate; the project currently has **no** line-width guard (`tests/test_architecture.py` has 32 cases with no corresponding item).

This sub-plan **does not add** a line-width guard case — that gap is decided by `plan_d` whether to fill (`plan_d` has registered three guard gaps A-1~A-3; line width is not among them, because §1.1 already has `.editorconfig`-side constraints).

This round uses a **one-off probe** for self-proof:

- **Verification target**: after m-3's three changes, all >100-character lines in `tools/` + `tests/` repo-wide drop to zero

- **Command**: `.venv\Scripts\python.exe -c "import pathlib;print([f'{p.as_posix()}:{i}' for b in ('yate','tools','tests') for p in pathlib.Path(b).rglob('*.py') for i,l in enumerate(p.read_text(encoding='utf-8').splitlines(),1) if len(l)>100])"`

- **Pass criterion**: output `[]`

### m-3b import form behavior regression

- **File**: `tests/test_smoke_tool.py` (existing, **no new file**)

- **Case name**: `test_smoke_scenarios_import_and_register` (existing, covers discovery and registration of `tools.smoke_test.scenarios`; line-wrapping is a purely syntactically equivalent change, this case is its regression anchor)

- **Precondition / fixture**: none

- **arrange**: `importlib` import `tools.smoke_test.scenarios.files` and `tools.smoke_test.scenarios.workspace_nav`

- **act**: read the `SCENARIOS` of both modules

- **assert**: both modules' `SCENARIOS` are **non-empty lists**, and each element is a `Scenario` instance

  (proves all 5 names are correctly bound after `from ... import (...)` wrapping — if one name is dropped, the module body raises `NameError` on first access to that name and this case fails)

> **Verification target**: line-wrapping did not drop binding of any `_base` symbol.

### m-3c docstring wrapping behavior regression

- **File**: `tests/test_app_find.py` (**existing**, no new case)

- **Case name**: all existing `test_prompt_*` / `test_completion_*` cases in that file

- **Verification target**: module docstring first-line wrapping does not affect any collection/fixture behavior

- **Command**: `.venv\Scripts\python.exe -m pytest tests/test_app_find.py -q`

- **Pass criterion**: exit code 0, case count **exactly identical** to before the change (no case added or removed)

### m-4 rename link-integrity regression

- **Verification target**: the four new filenames in `ext-api-parity-plans/` are correctly pointed to by all reference points in the repo, no broken links

- **Command** (run once before and once after renaming; result must be empty):

```powershell

.venv\Scripts\python.exe -c "import pathlib;print([f'{p.as_posix()}:{i}:{l.strip()}' for p in pathlib.Path('.').rglob('*.md') if '.venv' not in p.parts for i,l in enumerate(p.read_text(encoding='utf-8',errors='replace').splitlines(),1) if 'ext-api-parity-plans/plan_' in l])"

```

- **Pass criterion**: exit code 0 and output `[]` (before renaming should match several lines and be fixed one by one; after renaming drops to zero)

---

## VI. Verification Plan

| Verification target | Command (PowerShell, repo root) | Pass criterion |
|---|---|---|
| Wrapped import did not drop symbols | `.venv\Scripts\python.exe -m pytest tests/test_smoke_tool.py -q` | exit code 0 |
| docstring wrapping zero regression | `.venv\Scripts\python.exe -m pytest tests/test_app_find.py -q` | exit code 0, case count unchanged |
| Repo-wide test zero regression | `.venv\Scripts\python.exe -m pytest tests/ -q` | exit code 0 |
| Changed file types zero diagnostics | `.venv\Scripts\python.exe -m pyright tools/smoke_test/ tests/test_app_find.py` | 0/0/0, exit code 0 |
| Line width to zero (self-proof) | see §V m-3 command | output `[]` |
| Rename no broken links | see §V m-4 command | output `[]` |
| Naming compliance (self-proof) | `.venv\Scripts\python.exe -c "import pathlib,re;print([p.as_posix() for p in pathlib.Path('.trae/documents').rglob('*.md') if '_' in p.name and p.name!='legacy-issues.md'])"` | output `[]` (`legacy-issues.md` is an explicitly retained residual name per `doc-conventions.md` §II.1, registered as exempt) |

## VII. Risks and Rollback

| Risk | Probability | Mitigation |
|---|---|---|
| Dropping some `_base` symbol when wrapping | Medium | §V m-3b `test_smoke_tool.py` regression anchor + Phase 2 discipline of "run tests once before changing" |
| Rename leaves reference points unupdated, leaving broken-link docs | Medium | §III m-4 Phase 1 mandatory verification command + run once before and after rename for comparison |
| Rename referenced by downstream index like `.trae/reviews/README.md` and undetected | Low | Phase 1 command scans **repo-wide** `.md` (not limited to `.trae/`), covering README index |
| Line-width change accidentally harms pixel data in `editor_sprites/chars/*.py` | Zero | probe measured these files have no >100 lines (`megaman.py`'s long lines are pixel strings but length <100); §V line-width command covers `yate/`, will fail immediately if wrongly changed |

**Rollback**: `git revert <commit>` (m-3 portion is pure formatting, zero-risk rollback);

m-4's `git mv` rollback is also `git revert`, git restores the filename and index entry,

but **already-changed reference points roll back with it** (within the same commit), no extra action needed.

---

## VIII. Execution Log (2026-10-18, plan-executor ran)

### 8.1 Change List

| Item | Location | Original content | New content |
|---|---|---|---|
| m-3a | `tools/smoke_test/scenarios/files.py:12` | `from tools.smoke_test.scenarios._base import message_text, run_command, type_path, type_text, wait_until` (measured 104 chars) | parenthesized wrapping 7 lines (incl. trailing comma), 5 import names unchanged |
| m-3b | `tools/smoke_test/scenarios/workspace_nav.py:30` | same form (measured 106 chars) | parenthesized wrapping 7 lines (incl. trailing comma), 5 import names unchanged |
| m-3c | `tests/test_app_find.py:1` | single-line module docstring (measured 112 chars) | §2.2 multi-line form: summary + blank line + `Run via pilot, no real terminal.` |
| m-4 | `ext-api-parity-plans/plan_a.md`…`plan_d.md` | underscore word separation | `ext-api-parity-plan-a.md`…`ext-api-parity-plan-d.md` (`git mv`, history preserved via `git log --follow`; `overview.md` not renamed per §I) |
| m-4 collateral | this directory `overview.md:87,106,114,136` | 4 old filenames | only replaced filename, rest of the line text untouched (§III handling rule) |

### 8.2 Acceptance Command Measurements (repo root, `.venv\Scripts\python.exe`)

| Command | Result | Exit code |
|---|---|---|
| `python -m pytest tests/test_smoke_tool.py -q` | 15 passed (same as pre-change baseline) | 0 |
| `python -m pytest tests/test_app_find.py -q` | 45 passed (same as pre-change baseline 45, case count not added/removed) | 0 |
| `python -m pytest tests/ -q` | all green, 2501 collected | 0 |
| `python -m pyright tools/smoke_test/ tests/test_app_find.py` | `0 errors, 0 warnings, 0 informations` | 0 |
| §V m-3 line-width probe (`yate`+`tools`+`tests`) | `[]` | 0 |
| §VI naming-compliance probe (`.trae/documents/**.md` containing `_`) | `[]` | 0 |
| §V m-4 broken-link probe | 13 matches, **all within this file itself** (see 8.3) | 0 |

> `pyproject.toml:122`'s `addopts = "-q"` combined with command-line `-q` into `-qq`, hence output has no

> `N passed` summary line; case count is based on `--collect-only` summary (2501).

### 8.3 Deviations from Plan (per measured evidence)

1. **§V m-4 broken-link probe cannot output `[]`**: matched lines are **all within this plan document itself** —

   `:26-29` (pre-rename source names in the exclusive list), `:128-131` (before→after mapping table), `:140`/`:206`

   (acceptance command body contains the search literal `ext-api-parity-plans/plan_`), `:148` (handling-rule description),

   plus 2 lines newly added by this execution log itself (`:249`, `:271`, faithfully registering pre-rename names).

   Rewriting the first four categories would simultaneously destroy the "before" record and the acceptance command itself, so they are kept as-is per "the plan document is the sole normative source, must not be tampered in place." References to old names **outside the plan document** have all been disposed of (judgment criterion:

   probe output containing no `repo-audit-r2-code-style-plan-b.md` is treated as zeroed).

2. **m-4's `git mv` and m-3's landing were committed by the main agent during wave-1** (commit

   `1365845` includes 4 renames + plan_a's 3 files; `3e3b284` includes m-3's three changes +

   `ext-api-parity-plan-d.md`'s interpreter-path desensitization). This executor made no commits per the task brief.

3. **`.trae/reviews/2026-10-16-full-repo-audit.md:139-140` (F-12) not changed**: that place references the old name as

   evidence of the "underscore word separation" **finding**, and `doc-conventions.md` §2.1 stipulates review records

   are read-only factual documents; changing it would make the historical record self-contradictory. Left for the main agent to decide.

4. `tests/test_lua_defs.py:1`, `tests/test_lua_extensions.py:594`'s `(plan_b, ext-api-parity)`

   are **wave labels**, not filename references, and neither file is in this plan's exclusive list, so unchanged.

5. **Workspace concurrency**: during this execution, other members' uncommitted changes appeared in the same worktree

   (`tests/test_architecture.py`, `tests/test_lsp.py`, `tests/test_fonts.py`,

   `tests/test_user_setup.py`, `yate/editor_view/manual.py`, `yate/editor_lsp/manager.py`,

   `yate/services/fonts.py`, `yate/services/user_setup.py`, `pyproject.toml`,

   `.github/workflows/test.yml`, `.trae/rules/architecture-boundaries.md`,

   this directory's `overview.md` / `plan-d` / `plan-e`). The full pytest measurements in the table above obtained exit code 0 in the same workspace where these changes existed; this executor did not re-run (out of this sub-plan's verification scope,

   full gate executed uniformly by the main agent at closing).

6. **§V m-3b referenced regression-anchor case name does not exist**: measured `tests/test_smoke_tool.py`'s 15 cases are

   `test_select_scenarios_*` (5), `test_extract_svg_rows_*` (4),

   `test_reporter_*` (4), `test_run_scenarios_timeout_*`, `test_summary_counts_*`,

   **no** `test_smoke_scenarios_import_and_register` (that file does not cover module import surface).

   Per §V's arrange/act/assert intent, a one-off probe was used instead (no new test file added):

   all 5 import names of both modules bind as `True`, `SCENARIOS` are 17 / 3 items respectively and all elements are

   `Scenario` instances, exit code 0.
