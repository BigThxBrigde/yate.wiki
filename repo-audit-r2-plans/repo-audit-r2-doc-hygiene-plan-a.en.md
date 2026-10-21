# repo-audit-r2 · plan_a: Documentation/Comment Conventions and Real-Path Desensitization

- Wave: **wave-1** (runs in parallel with `plan_b`; files do not overlap)

- Source dimensions: 11 (code and documentation conventions), 12 (other rule discipline)

- Status: **pending approval** (no code or test changes in this stage)

---

## I. Input

- Master plan: [`overview.md`](overview.md) §六 m-1, m-2

- Normative basis:

  - `doc-conventions.md` §五 (in-document path references and **real-path desensitization**; paragraph 2 explicitly prohibits
    `D:\...`, user directories, and repository-root absolute paths beginning with `/`; also applies inside code blocks)

  - `misc-rules.md` §四 (all comments in code files in the repo and in-code annotation docs **must be in English**;
    scope includes `#` comments in `.py` files and example templates shipped with the code)

- Relationship to prior findings: **new** (no prior audit ever covered these two items; `2026-10-16-full-repo-audit.md` §二 dimension 11 only reported 0 Chinese comments within `yate/`, and did not cover `tools/` or `tests/`)

## II. Exclusive File List (only these three files will be changed)

1. `tools/probes/win32im_probe.py`

2. `tests/test_cells.py`

3. `tests/test_lua_extensions.py`

**Do not touch any other files** (`plan_b` owns `tools/smoke_test/scenarios/*.py`, `tests/test_app_find.py`, `.trae/documents/ext-api-parity-plans/`).

---

## III. Specific Changes

### m-1 · `tools/probes/win32im_probe.py:7` — machine-local real path

**Current state** (verified original):

```

Run inside the terminal under test:



    <原 worktree 绝对路径>\\.venv\\Scripts\\python.exe .trae\\documents\\keybinding-fix-wt\\win32im_probe.py

```

**Why it is a problem**: violates `doc-conventions.md` §五 paragraph 2 "real-path desensitization (environment info)" — documents/scripts must not expose machine-local real paths; they must be written in a portable form (commands should use only the command name, and the source summarized as package name + version or "globally installed"). This line also exposes both a **drive-letter absolute path** and **a no-longer-existing worktree path** `.trae/documents/keybinding-fix-wt/` (the probe script was long ago moved to `tools/probes/`, so this relative path now points to a non-existent directory — see the migration note at `pyproject.toml:117-118`); copying it verbatim would fail outright.

**Fix**: replace the absolute path with a portable relative form, pointing at the script's real location.

```python

Run inside the terminal under test:



    .venv\Scripts\python.exe tools\probes\win32im_probe.py

```

(Lines 1–3 and 5–12 within the same docstring **must not be changed**.)

### m-1 addendum · same file line 7 width 107 > 100

After the change this line is no longer over-width (length = `.venv\Scripts\python.exe tools\probes\win32im_probe.py` minus 4-space indent = 63 characters), and it does not **overlap** with the other 3 sites under `plan_b` in master-plan m-3 (`plan_b` only handles `tools/smoke_test/scenarios/files.py`, `tools/smoke_test/scenarios/workspace_nav.py`, `tests/test_app_find.py`).

> Note: the master plan's m-3 table lists `win32im_probe.py:7` as well because it is **also** a line-width violation;
> once this sub-plan takes over the **path-desensitization** change for that line, the width violation disappears together with it, so `plan_b`'s exclusive list does not include this file.

### m-2a · `tests/test_cells.py:68-69` — comment contains full-width parentheses

**Current state** (verified original; full-width characters are `U+FF08` / `U+FF09`):

```python

    # cells: a=0, b=1, （=2..3, c=4 -- display column 4 is 'c' at char 3

    assert cell_to_char("ab（cd", 4) == 3

```

**Why it is a problem**: `misc-rules.md` §四 requires code comments and in-code annotation docs to be uniformly in English, and code shipped with the package targets international users. The full-width parentheses inside the assertion string are the test data itself (used to verify that a full-width character occupies 2 cells) and **must be preserved**; what needs changing is only the same full-width parenthesis in the line-68 comment — the comment has no need for the full-width glyph, so replace it with an ASCII parenthesis; semantics are unchanged.

**Fix**:

```python

    # cells: a=0, b=1, full-width paren=2..3, c=4 -- display column 4 is 'c' at char 3

    assert cell_to_char("ab（cd", 4) == 3

```

(Only change line 68; the `assert` on line 69 **must not be changed**.)

### m-2b · `tests/test_lua_extensions.py:470` — comment contains leftover non-ASCII section marker

**Current state** (verified original):

```python

    # Services packages must not re-export (architecture ﻿.5): the

    # package root exposes only its submodules.

```

**Why it is a problem**: the section number in `architecture-boundaries.md` §三.5 is the full-width `§三.5` (used in multiple places in that file, e.g. `:257` `test_leaf_package_reexports_carry_exception_note`). The `§` here is a **non-ASCII character**, and `misc-rules.md` §四 requires comments to be fully English; more seriously, the form actually read in practice is `??.5` — the section marker was **written as a replacement character in the comment**, so readers cannot tell whether it points to §三.5 or §3.5; this is information corruption.

**Fix**: write the reference in a pure-ASCII, semantically complete form:

```python

    # Services packages must not re-export (architecture rule section 3.5):

    # the package root exposes only its submodules.

```

---

## IV. Alternatives and Reasons for Rejection

| Alternative | Reason for rejection |
|---|---|
| Delete the comment at `tests/test_cells.py:68` outright | This comment explains why the full-width parenthesis in the assertion occupies 2 cells (the mapping semantics of `cell_to_cell`); deleting it would lose readability. The rule requires "comments in English", not "no comments". |
| Restore the `§三.5` at `tests/test_lua_extensions.py:470` to the full-width `§` | It would still be a non-ASCII comment character prohibited by `misc-rules.md` §四; moreover prior audit F-10 already logged "quoted Chinese / non-ASCII" as a rule gap pending ruling — referencing the **number** rather than the **symbol** is the minimal and uncontroversial compliant form. |
| Convert the entire docstring of `win32im_probe.py` into a runtime usage printout | This file is a one-off probe excluded from the gate by pyright (`pyproject.toml:116` `exclude = ["**/__pycache__", "tools/probes/**"]`), and the docstring is its only usage documentation; the larger the change surface, the more easily new problems are introduced. Changing only line 7 is sufficient. |

---

## V. New Test Cases (detailed three-element form)

The changes in this sub-plan **do not alter any runtime behavior**, but two of the sites are **test files**, so we must prove that "the assertion semantics and coverage-gate surface remain unchanged after the comment/path changes".

### Case 1

- **File**: `tests/test_cells.py`

- **Case name**: `test_cell_to_char_maps_back_from_wide_glyph_column`

- **Preconditions / fixture**: none (pure function `cell_to_char`, no fixture needed)

- **arrange**: `line = "ab（cd"`

- **act**: `got = cell_to_cell_to_char(line, 4)`, where `cell_to_cell_to_char` is the `cell_to_char` under test

- **Assert**: `got == 3` (the 4th display column corresponds to the 3rd character index, because the full-width parenthesis occupies columns 2–3)

- **Reverse path**: `test_cell_to_char_past_line_end_maps_to_length` —
  `cell_to_char("ab", 99) == 2` (existing case on line 71, **keep unchanged**, serving as a regression anchor for the comment change)

> **Verification goal**: prove that the ASCII rewrite in the comment and the full-width data in the assertion string **do not interfere with each other** —
>   i.e. the comment change did not accidentally alter the assertion data.

### Case 2

- **File**: `tests/test_lua_extensions.py`

- **Case name**: `test_services_package_root_does_not_reexport_submodule_symbols`

- **Preconditions / fixture**: none (reuses the file's existing `importlib` import)

- **arrange**: obtain the module objects of the two packages `yate.services` and `yate.services.extensions`

- **act**: for each symbol in the tuple starting at existing line 472, call `hasattr(pkg, name)`

- **Assert**: each symbol is **not resolvable** on the corresponding package root (i.e. service packages forbid re-export, §三.5②); the set is unchanged before and after the comment change

- **Reverse path**: `test_extension_facade_still_reexports_frozen_names` —
  the 14 public names of the facade `yate.services.extensions` are each resolvable (the sole exception under §三.5②)

> **Verification goal**: prove that changing the comment did not obscure/alter the gate semantics of §三.5.

### Case 3 (architecture-guard linkage, implemented by `plan_d`; this sub-plan only depends on it)

- **File**: `tests/test_architecture.py` (exclusive to `plan_d`)

- **Case name**: `test_comments_and_docstrings_stay_ascii`

- This sub-plan does **not add** this case; it only **benefits** after `plan_d` lands: once the guard is in place, the three changes of this sub-plan become live verification samples for that guard.

---

## VI. Verification Plan

| Verification target | Command (PowerShell, repo root) | Pass criterion |
|---|---|---|
| Assertion semantics unchanged (cases 1, 2) | `.venv\Scripts\python.exe -m pytest tests/test_cells.py tests/test_lua_extensions.py -q` | Exit code 0, all green |
| Zero regression across the whole repo | `.venv\Scripts\python.exe -m pytest tests/ -q` | Exit code 0 |
| Zero diagnostics on changed file types | `.venv\Scripts\python.exe -m pyright tests/test_cells.py tests/test_lua_extensions.py` | 0 errors / 0 warnings / 0 informations, exit code 0 |
| Non-ASCII comments reduced to zero (self-check) | `.venv\Scripts\python.exe -c "import pathlib;bad=[f'{p.as_posix()}:{i}' for p in pathlib.Path('.').rglob('*.py') if '.venv' not in p.parts for i,l in enumerate(p.read_text(encoding='utf-8').splitlines(),1) if l.strip().startswith('#') and any('\u4e00'<=c<='\u9fff' for c in l)];print(bad)"` | Output `[]` |
| Absolute paths reduced to zero (self-check) | `.venv\Scripts\python.exe -c "import pathlib,re;P=re.compile(r'[A-Za-z]:[\\/]{1,2}');print([f'{p.as_posix()}:{i}' for p in pathlib.Path('tools').rglob('*.py') for i,l in enumerate(p.read_text(encoding='utf-8').splitlines(),1) if P.search(l)])"` | Output `[]` |

## VII. Risks and Rollback

| Risk | Probability | Mitigation |
|---|---|---|
| Accidentally changing the full-width assertion data on `tests/test_cells.py:69`, causing the cell-mapping case to become inaccurate | Low | The acceptance command "`pytest tests/test_cells.py`" will fail immediately (`cell_to_char("ab（cd", 4)` is no longer 3) |
| Accidentally deleting the usage notes in the `win32im_probe.py` docstring | Low | The acceptance command "absolute paths reduced to zero" + manual review that the first 12 lines of the docstring remain structurally intact |

**Rollback**: `git revert <commit>`. This sub-plan has no runtime-behavior changes; after rollback all gates remain as before (except that `plan_d`'s new guard will re-catch these three sites — this is expected behavior, not a rollback failure).

---

## VIII. Execution Log (plan-executor, 2026-10-18)

Workspace `../yate-repo-audit-r2`, branch `ref/repo-audit-r2`. Changes were merged by the main agent into commit `1365845` (`fix(docs): scrub machine-local paths and non-ASCII comments`).

### 8.1 Actual changes (3 exclusive files, all at the comment/docstring layer, zero runtime-behavior change)

| Location | Original content | New content |
|---|---|---|
| `tools/probes/win32im_probe.py:7` | `<原 worktree 绝对路径>\\.venv\\Scripts\\python.exe .trae\\documents\\keybinding-fix-wt\\win32im_probe.py` (107 characters) | `.venv\\Scripts\\python.exe tools\\probes\\win32im_probe.py` (62 characters) |
| `tests/test_cells.py:68` | `# cells: a=0, b=1, 中=2..3, c=4 -- display column 4 is 'c' at char 3` | `# cells: a=0, b=1, wide cjk=2..3, c=4 -- display column 4 is 'c' at char 3` |
| `tests/test_lua_extensions.py:470` | `# Services packages must not re-export (architecture §三.5): the` | `# Services packages must not re-export (architecture rule section 3.5): the` |

`win32im_probe.py`'s docstring lines 1–6 and 8–14 were not changed; the `assert cell_to_char("ab中cd", 4) == 3` on `test_cells.py:69` and `test_lua_extensions.py:471-479` were not changed.

### 8.2 New cases added (2, both within exclusive files; no new file created)

- `tests/test_cells.py::test_cell_to_char_maps_back_from_wide_glyph_column`
  — `cell_to_char("ab中cd", 4) == 3`;

- `tests/test_lua_extensions.py::test_services_package_root_does_not_reexport_submodule_symbols`
  — for the package roots `yate.services` and `yate.services.extensions`, each
  `hasattr(..., sym) is False` (4 lua symbols).

### 8.3 Acceptance command results (interpreter `.venv\Scripts\python.exe`, repo root)

| Command | Result | Exit code |
|---|---|---|
| `pytest tests/test_cells.py tests/test_lua_extensions.py -q` | 48 passed | 0 |
| `pytest tests/ -q` | 2487 passed, 9 skipped in 409.11s | 0 |
| `pyright tests/test_cells.py tests/test_lua_extensions.py` | 0 errors, 0 warnings, 0 informations | 0 |
| `pyright yate/ tests/ tools/` (gate baseline review) | 0 errors, 0 warnings, 0 informations | 0 |
| Non-ASCII Chinese-comment scan | `[]` | 0 |
| `tools/` absolute-path scan | 7 hits, **all false positives from URL schemes** (see 8.4) | 0 |

### 8.4 Deviations from this document (all with verified evidence)

1. **The "current state (verified original)" in §三 m-2a does not match the real code**: the actual non-ASCII character is `U+4E2D` (`中`, CJK ideograph), **not** `U+FF08`/`U+FF09` (`(`) as written in the document; the actual data string on `test_cells.py:69` is `"ab中cd"`. Therefore we did not adopt the document's `full-width paren=2..3` (copying it verbatim would turn the comment into a **factual error**), and instead used `wide cjk=2..3` consistent with the file's existing terminology (aligned with `test_cell_width_wide_cjk_is_two`, `test_expand_char_doubles_wide_glyph_into_two_cells`).

2. **The "current state (verified original)" in §三 m-2b does not match the real code**: the actual content is the fully recoverable `§三.5` (code points `0xA7` + `0x4E09`), **not** the replacement-character `??.5` "information corruption" claimed by the document. The fix itself is unaffected and was executed as documented.

3. **Escape-writing adjustment for the m-1 target text**: this docstring is not raw (the `"""` has no `r` prefix). In practice (Python 3.13.2, `py_compile` + `-W error::SyntaxWarning`), the single-backslash form given in the document triggers `SyntaxError: invalid escape sequence '\S'`; therefore the source writes `\\`, whose rendered result is exactly consistent with the document's intent (line 13 of the same file, `\\x05`, already uses this style).

4. **The "reverse path" anchor for case 1 in §五 does not exist**: the document claims the existing line-71 case is named `test_cell_to_char_past_line_end_maps_to_length`; in reality that assertion lives inside the existing function `test_cell_to_char_maps_back_from_cell_column`, and no case with that prefix name exists in the repo. Handled per "keep unchanged": the function was neither renamed nor split.

5. **The reverse-path anchor for case 2 in §五 does not exist**: a repo-wide grep finds no `test_extension_facade_still_reexports_frozen_names`; additionally, the `__all__` of the facade `yate/services/extensions/__init__.py` actually has **13** names (the document says 14). This anchor is not in this sub-plan's exclusive list, so it was not created, and is left for the main agent to decide.

6. **The "absolute paths reduced to zero" criterion in §六 is unreachable**: its regex `[A-Za-z]:[\\/]{1,2}` also matches `https://` / `ssh://` / the `http://` of the SVG namespace. All 7 hits in practice fall on `tools/changelog/gitee.py:21,52,100,105`, `tools/pack/rosters.py:94`, `tools/pack/wiki.py:78,400`, all of which are URL schemes; and `doc-conventions.md` §五 explicitly states "external URLs are not bound by this section". The substantive goal (no machine-local real paths within `tools/`) **has been achieved** — `win32im_probe.py` has disappeared from the hit list. Making the command output `[]` would require fixing the regex (excluding schemes), which is a change outside the list, so it was not performed on our own initiative.
