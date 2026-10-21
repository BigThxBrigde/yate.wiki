# repo-audit-r2 · plan_d: Closing the Architecture Guardian Gaps (Add 3 Cases + Rule Sync)

- Wave: **wave-2** (parallel with `plan_c`, files do not overlap)

- Source dimension: 9 (architecture boundary rules R1–R14 and §six 32 guardian cases)

- Triggering clauses: **R12** (unified logging tracing), `architecture-boundaries.md` §six (regression prevention),

  `doc-conventions.md` §five, `misc-rules.md` §four

- Status: **Pending approval** (no code or test changes at this stage)

---

## I. Input

- Overview: [`overview.md`](overview.md) §six A-1 / A-2 / A-3

- Current-state basis (verified by main agent running it personally):

  - `tests/test_architecture.py` §six comparison table (`:446-481`) checked line by line: **32 cases**,

    none of which covers "`print()` debugging", "non-ASCII comments/docstrings", or "real document paths"

  - A-2's gap is **proven by measurement**: `tests/test_cells.py:68` and

    `tests/test_lua_extensions.py:470` — two non-ASCII comments **passed all existing gates**

    (pyright strict zero diagnostics, pytest all green, 32 architecture cases all green) —

    i.e. "the gap genuinely exists" rather than "presumed to exist"

  - A-3 is the same: `tools/probes/win32im_probe.py:7`'s real local-machine path also passes all gates

- Prerequisite: wave-1 (`plan_a` ∥ `plan_b`) acceptance passed

  (**Note**: `plan_a` has eliminated the two negative samples above; once this sub-plan lands they become

  living positive samples for the guardian; `plan_a`/`plan_b` and this sub-plan **do not modify the same files**,

  so the guardian and samples do not interfere with each other)

## II. Exclusive File List (only these 2 files change)

1. `tests/test_architecture.py` (add 3 cases)

2. `.trae/rules/architecture-boundaries.md` (§six add 3 guardian registrations + 32 → 35 case count sync)

> **Constraint**: Guardian tests **must not** bypass via exemption comments (`architecture-boundaries.md` §six last line).

> The scan surface of the three new cases **must exclude** their legitimate existing forms (see each item's "exemption surface" section),

> otherwise existing compliant code would be judged as violations.

---

## III. Specific Changes

### A-1 · New guardian `test_no_debug_prints_in_library_modules`

**Why it is a problem**: `python-coding-style.md` §4.6 explicitly states "use the `logging` module (see

`yate/logs.py`'s `tracing` service), **`print()` is forbidden for debugging**"; §five's quick-check list

also lists logging discipline as a hard requirement. Measured `yate/` contains 14 `print` calls, **all legitimate**:

| Location | Nature | Verdict |
|---|---|---|
| `yate/cli.py` (12 places: `:266,:272,:274,:277,:308,:319,:329,:331,:350,:370,:372` etc.) | CLI user-facing stdout output | Legitimate exemption |
| `yate/diagnostics.py:125` | `print_report()`'s sole responsibility is printing reports | Legitimate exemption |
| `yate/logs.py:104` | `warn()`'s sole responsibility is printing `yate: <msg>` to stderr | Legitimate exemption |

Not a single guardian prevents later contributors from stuffing `print("debug ...")` debug leftovers into L0/L1/L2 — measured

`tools/` has 60+ `print` (CLI output); once the guardian surface is written too broadly it will cause false positives.

**How to change**: Add a case in `tests/test_architecture.py`, with scan surface and exemption surface **precise to file+function**:

```python

def test_no_debug_prints_in_library_modules() -> None:

    """``print()`` is banned outside the modules whose job is CLI output.



    ``python-coding-style.md`` 4.6 requires every runtime log line to go

    through :mod:`yate.logs`' tracing service, so a stray ``print()`` in a

    library module would bypass both the ``YATE_TRACE`` switch and the

    devtools bridge (R12) and corrupt the TUI.  Three modules legitimately

    own stdout/stderr output -- the CLI front door and the two reporting

    helpers -- and they are exempted by module path plus function name so a

    new ``print()`` anywhere else, including inside those files, still fails.

    """



```

**Scan surface**: AST `ast.Call` of all `.py` in `yate/`, `func` is `ast.Name(id="print")`.

**Exemption surface** (whitelist, must be registered by individual name, not loosely by directory):

| Module | Allowed host | Basis |
|---|---|---|
| `cli.py` | `main` and its directly called private helpers (`_manage_extensions`, `_validate_diff_args`) | CLI's stdout is product output (`cli.py:350` setup report, `:372` cleanup report) |
| `diagnostics.py` | `print_report` | Function docstring states its responsibility (`diagnostics.py:120-121`) |
| `logs.py` | `warn` | Function docstring states its responsibility (`logs.py:95-101`) |

**Assertions**:

1. For each `.py`, every `print()` call's `lineno` must map to a `(module, host function name)` that is in the exemption table;

2. On violation, report `file:line` and the host function name;

3. **Reverse drill** (executor must verify by measurement): temporarily insert a line `print("x")` into `yate/editor_core/words.py` → this case **must fail**; then revert.

> **Negative drill is a hard requirement**: consistent with `subagent-workflow.md` §three.2 and `architecture-boundaries.md`

> §six's tradition of "negative drill passed" — a guardian that has not been drilled is not considered landed.

### A-2 · New guardian `test_comments_and_docstrings_stay_ascii`

**Why it is a problem**: `misc-rules.md` §four explicitly states "all comment and in-code annotation documents in code files within the repo must use English", because "code (including bundled templates) is distributed to internationalized users".

Measured `tests/test_cells.py:68` (full-width brackets) and `tests/test_lua_extensions.py:470`

(section-sign residue) **passed all gates**.

**How to change**: Add a case, using `tokenize` to take `COMMENT` and `STRING` (docstring segment) per token,

rejecting CJK and full-width punctuation.

**Scan surface**: all `.py` in `yate/` + `tools/` + `tests/`.

**Exemption surface** (must be verified by measurement one by one; executor fills back the measured results into this section at this step):

1. Non-ASCII characters in **test assertion data** (`tests/test_cells.py:69`'s `cell_to_char("ab（cd", 4)`)

   — it is **the data under test**, not a comment/docstring; the scanner only looks at `COMMENT` tokens and

   the **first-line docstring** of `STRING` tokens (i.e. the `ast.get_docstring` path), not other string literals;

2. The wording of **quoting rule numbers inside docstrings**: if a docstring needs to refer to `§三.5`, it should write

   `section 3.5` (`plan_a` has already closed this at `tests/test_lua_extensions.py:470`);

   this guardian does not open an exemption for this.

**Assertions**:

1. In the text of each `COMMENT` token and the first-line docstring text of each module/class/function,

   there must be no **punctuation/symbol**-class characters in `U+0080–U+FFFF` (CJK Unified Ideographs, full-width punctuation,

   section sign `§`);

2. On violation, report `file:line` and the offending character's `U+XXXX`;

3. **Reverse drill**: insert a Chinese character into a comment in `yate/logs.py` → must fail; then revert.

> **Implementation note**: using `str.isascii()` is an **overly broad** implementation — it would falsely hit the pixel data

> in `editor_sprites/chars/*.py` (`megaman.py` etc. are all ASCII, safe) and the explanations on the `yate/docs/` side.

> The implementation should precisely be "reject CJK Unified Ideographs (`U+4E00–U+9FFF`) and full-width punctuation (`U+FF00–U+FFEF`)

> and typesetting symbols like `§`(U+00A7) / `°`(U+00B0)", and **allow** ASCII and other Latin/Greek letters.

### A-3 · New guardian `test_repository_documents_contain_no_real_machine_paths`

**Why it is a problem**: `doc-conventions.md` §five paragraph 2 "desensitizing real paths (environment info)" explicitly

forbids drive-letter paths, user directories, and repo-root absolute paths, and "**applies equally to command-example code blocks**".

Measured `tools/probes/win32im_probe.py:7`'s

`<original worktree absolute path>\\.venv\\Scripts\\python.exe` passed all gates.

**How to change**: Add a case, scanning `.trae/**/*.md` + `yate/docs/**/*.md` + `README*.md`

- `CHANGELOG*.md` + `tools/**/*.py`'s docstrings and comments.

**Patterns and exemption surface**:

| Pattern | Hit example | Disposition |
|---|---|---|
| `[A-Za-z]:[\\/]{1,2}` drive-letter absolute path | `<worktree>\yate\...` | **Forbidden** (unless written as placeholder form like `C:\Users\<user>\`) |
| `/home/<user>/` `/Users/<user>/` | — | **Forbidden** |
| `https://…` `http://…` | hundreds of places across the repo | **Not matched** (`doc-conventions.md` §five paragraph 3 explicitly exempts external URLs) — implementation must use negative assertions to ensure URLs are not hit |
| `C:\Users\xxx\` `C:\...` `D:\tmp\...` placeholder | `diag-command-plan.md:99-156` uses heavily | **Exempt** (`2026-10-05-doc-review-sweep` established placeholder convention: contains at least one of `xxx` / `...` / `<user>`) |

**Assertions**:

1. For each line of each scanned file, if it hits the drive-letter/home-directory pattern, that line must also contain

   a placeholder marker (`xxx` / `...` / `<user>` / `<checkout>`); otherwise report `file:line`;

2. **Negative assertion**: a line starting with `https://` **must not** be judged as a violation (otherwise the guardian mis-reports itself);

3. **Reverse drill**: insert a line `cd ../<sibling-worktree>-fake` into `.trae/rules/misc-rules.md` → must fail; then revert.

### A-4 · Rule text sync (`.trae/rules/architecture-boundaries.md`)

**Why sync is mandatory**: `architecture-boundaries.md` §six is the **authoritative comparison table** for the 32 cases

(`:446-481`), and declares "**32 cases** have landed in `tests/test_architecture.py`".

If not synced after adding 3 guardians, the rule text and guardian surface will immediately drift — this is exactly the shape of the cause of C-6 (`2026-10-17` audit MAJOR), and must not be repeated.

**How to change** (three places):

1. The count sentence at `:368-369`: `已落地 **32 个用例**（2026-10-17 实测复核：... →`32 passed`；`

   → change to `已落地 **35 个用例**（2026-10-18 新增三条非 ASCII / print / 真实路径守卫；`

   `此前 2026-10-17 实测复核：... →`32 passed`；`

2. Append three entries to the end of the §six guardian entry list (format consistent with existing entries, including guardian item labels):

```markdown

- **ASCII discipline for code comments and docstrings** (`misc-rules.md` §four, added 2026-10-18):

  `test_comments_and_docstrings_stay_ascii` scans ``yate/`` + ``tools/`` + ``tests/``

  `COMMENT` tokens and docstring first lines, rejecting CJK Unified Ideographs, full-width punctuation, and typesetting symbols;

  non-ASCII string literals inside tested data are not intercepted (they are assertion inputs, not comments);

- **No ``print()`` in library modules** (`python-coding-style.md` §4.6, added 2026-10-18):

  `test_no_debug_prints_in_library_modules` does an AST scan of ``yate/``, exempting only

  ``cli.py``'s CLI output path and the two self-described-responsibility reporting functions ``diagnostics.py::print_report`` /

  ``logs.py::warn``; all CLI packages in ``tools/`` are outside the scan surface

  (their ``print`` is product output);

- **Desensitizing real paths in documents** (`doc-conventions.md` §five paragraph 2, added 2026-10-18):

  `test_repository_documents_contain_no_real_machine_paths` scans ``.trae/**/*.md`` /

  ``yate/docs/**/*.md`` / root-level README and CHANGELOG / ``tools/``'s comments and docstrings,

  rejecting drive-letter and home-directory absolute paths, exempting placeholder forms like ``C:\Users\xxx\``, and explicitly not matching

  external URLs (§five paragraph 3).

```

1. Append three rows (`| 33 |` / `| 34 |` / `| 35 |`) to the end of the "32 cases line-by-line comparison" table at `:446-481`,

   and change the table header `**32 个用例逐条对照**（2026-10-17 实测`32 passed`）` to

   `**35 个用例逐条对照**（2026-10-18 实测`35 passed`；2026-10-17 为`32 passed`）`.

---

## IV. Alternatives and Rejection Reasons

| Alternative | Rejection reason |
|---|---|
| A-1 scanning "all `print` in `yate/`" without opening exemptions | Measured: all 14 `print` in `yate/` are **legitimate** (CLI output / two self-described-responsibility reporting functions). Without exemptions the guardian goes red the moment it lands; the executor would either write an exemption or delete the CLI output — the latter is behavioral regression. |
| A-1 also including `tools/` in the scan surface | All 8 sub-packages in `tools/` are build/release CLIs; `print` is product output (measured 60+ places). Including it means permanently red, equivalent to having no guardian. |
| A-2 using `str.isascii()` as a blunt cut | Would falsely hit **legitimate** non-ASCII comment needs (e.g. Latin accents quoting third-party doc titles) and the evidence-attachment comments in `tools/probes/`; and would blur the boundary with `doc-conventions.md` §three (user docs may be bilingual). The precise pattern (reject CJK/full-width/typesetting symbols) is the true semantics of §four. |
| A-2 scanning only `yate/`, not `tests/` | This round's two negative samples are **both in `tests/`** (`test_cells.py:68`, `test_lua_extensions.py:470`). Scanning only `yate/` equals not closing this gap. |
| A-3 scanning only `.trae/**/*.md` | `misc-rules.md` §four's scope includes "all code files", and the measured negative sample |
| | `tools/probes/win32im_probe.py:7` **is in `tools/`**. Scanning only documents equals not closing this gap. |
| A-3 also judging existing placeholder forms (`C:\Users\xxx\`) as violations | `2026-10-05-doc-review-sweep` has established placeholders as a **compliant** desensitization form |
| | (`.trae/documents/doc-review-sweep-plan.md:170` explicitly lists `C:\Users\xxx` / |
| | `C:\...` / `C:\my` / `D:\tmp\...` as correct examples). Judging them as violations would cause large-scale meaningless rework. |
| Merging the three into one guardian case | The three guard three **different rules** (§4.6 logging / misc §four comments / doc-conventions §five paths). After merging, any single sub-item failure is hard to locate, and it violates the existing form of "one case guards one regressible contract" (§six's 32 items map one-to-one). |

---

## V. New Test Cases (detailed three elements)

The three new cases are themselves "cases"; here the three elements are written in full per the guardian-test spec.

**Implementation order**: A-2 → A-3 → A-1 (land the two pure document/comment guardians first, then the AST-scan guardian last,

because the AST scan has the highest implementation complexity, and leaving it last lets `plan_a`/`plan_b`'s changes serve as living validation samples).

### Case 33

- **File**: `tests/test_architecture.py`

- **Case name**: `test_comments_and_docstrings_stay_ascii`

- **Precondition / fixture**: none (pure file scan, does not import the module under test — same shape as existing

  `test_no_relative_imports` / `test_callable_aliases_use_type_statements`)

- **arrange**: enumerate all `.py` in `yate/` + `tools/` + `tests/`; for each file

  use `tokenize.generate_tokens` to get `COMMENT` tokens; for each module/class/function use

  `ast` to get the docstring first line

- **act**: run `_BANNED_COMMENT_CHARS` judgment on each text segment

- **Assertions**:

  1. No hits; on a hit the failure message contains `file:line` and character `U+XXXX`;

  2. **Reverse drill**: after inserting a Chinese character into a `yate/logs.py` comment, this case must fail;

  3. **Positive sample retention**: `tests/test_cells.py:69`'s `cell_to_char("ab（cd", 4)` must **not** trigger

     (string literal is neither comment nor docstring)

### Case 34

- **File**: `tests/test_architecture.py`

- **Case name**: `test_repository_documents_contain_no_real_machine_paths`

- **Precondition / fixture**: none

- **arrange**: enumerate `.trae/**/*.md`, `yate/docs/**/*.md`,

  `README.md` / `README.zh.md` / `CHANGELOG.md` / `CHANGELOG.zh.md`;

  additionally enumerate `tools/**/*.py`'s `COMMENT` tokens and docstring first lines

- **act**: run `_REAL_PATH_RE` (drive-letter + `/home/<u>/` + `/Users/<u>/`) on each line;

  after a hit, check whether that line contains a placeholder marker (`xxx` / `...` / `<user>` / `<checkout>`)

- **Assertions**:

  1. The count of lines "hit and without placeholder marker" is 0; failure message contains `file:line` and the original line;

  2. **Negative assertion**: the count of lines where `https://` and `http://` appear **must be > 0** (proving the filter

      did not mis-judge external URLs — `doc-conventions.md` §five paragraph 3); if 0, the regex is written too broadly and needs fixing;

  3. **Reverse drill**: after inserting `cd ../<sibling-worktree>-fake` into `.trae/rules/misc-rules.md`,

      this case must fail

### Case 35

- **File**: `tests/test_architecture.py`

- **Case name**: `test_no_debug_prints_in_library_modules`

- **Precondition / fixture**: none (AST scan, no import)

- **arrange**: enumerate all `.py` in `yate/`; use `ast.parse` to find

  `ast.Call(func=ast.Name(id="print"))`; for each hit find its host function name

  (walk up to the nearest `FunctionDef` / `AsyncFunctionDef`; module top-level recorded as `<module>`)

- **act**: assert each `(module relative path, host function name)` falls within the `PRINT_EXEMPT_SITES` whitelist

- **Assertions**:

  1. Violation count is 0; failure message contains `file:line` and host function name;

  2. **Positive sample retention**: the existing 14 `print` in `cli.py` / `diagnostics.py` / `logs.py` are all

      in the whitelist (guardian landing proves the exemption surface is complete);

  3. **Reverse drill**: insert `print("x")` at top level of `yate/editor_core/words.py` →

      this case must fail (host recorded as `<module>`, not in whitelist)

---

## VI. Verification Plan

| Verification goal | Command (PowerShell, repo root) | Pass criterion |
|---|---|---|
| Three new guardians effective and not causing false positives | `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | Exit code 0, **35 passed** |
| Count sync correct (rules vs guardians) | `.venv\Scripts\python.exe -c "import re,pathlib;t=pathlib.Path('.trae/rules/architecture-boundaries.md').read_text(encoding='utf-8');print(len(re.findall(r'^\| \d+ \| ',t,re.M)))"` | Output `35` |
| Rule text reference integrity | `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q -k "ascii or real_machine or debug_prints"` | Exit code 0, 3 passed |
| Changed file type zero diagnostics | `.venv\Scripts\python.exe -m pyright tests/test_architecture.py` | 0/0/0, exit code 0 |
| Repo-wide zero regression | `.venv\Scripts\python.exe -m pytest tests/ -q` | Exit code 0 |
| **Negative drills executed** (each of the three once) | Manual steps see §seven | All three drills observed the hand-written case fail and were reverted |
| **Charge** | `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | Exit code 0 |

## VII. Manual Verification (negative drills, not automatable)

Each of the three guardians does one negative drill, **each drill must record the four elements "inserted content → case name → failure output → revert confirmation" in the report**:

1. **A-2 drill**: append a Chinese character to the end of some `#` comment in `yate/logs.py` →

   `pytest tests/test_architecture.py -q -k ascii` must fail and the error must name that line →

   `git checkout -- yate/logs.py` to revert → rerun must pass;

2. **A-3 drill**: append a line ``cd ../<sibling-worktree>-fake`` to the end of `.trae/rules/misc-rules.md` →

   `pytest tests/test_architecture.py -q -k real_machine` must fail →

   revert → rerun passes;

3. **A-1 drill**: append `print("probe")` to the end of `yate/editor_core/words.py` →

   `pytest tests/test_architecture.py -q -k debug_prints` must fail →

   revert → rerun passes.

> **Discipline**: if any drill is not done or not recorded, that guardian is treated as "not landed",

> and the closing report must not claim the guardian is in effect (`subagent-workflow.md` §three.2 "only trust persisted results").

## VIII. Risks and Rollback

| Risk | Probability | Mitigation |
|---|---|---|
| A-1 exemption surface written too narrowly; a newly added `_validate_diff_args` in `cli.py` printing causes false red | Medium | Exemption table registered by "module + host function name", and rule text states new CLI helpers must be registered — making maintenance cost explicit rather than relaxing to directory level |
| A-2 falsely hits evidence-attachment comments in `tools/probes/` (containing quoted Chinese, existing F-10 convention) | Medium | Executor must measure the repo-wide hit list in Phase 1, exempt each existing hit in `tools/probes/` **one by one** in the guardian and register the reason in rule text; if measured hits are too many, the executor must propose in the report a deviation of "narrowing the scan surface to `yate/` + `tests/`" with measured evidence |
| A-3 falsely hits existing placeholders (`C:\Users\xxx\`) causing large-scale rework | Medium | Placeholder whitelist already listed line by line in §three; the acceptance command "`pytest tests/test_architecture.py -q -k real_machine`" must first run a **read-only dry run** before landing (temporarily changing the scan range does not affect the repo) to confirm existing hits are 0 |
| The three "32 → 35" count syncs in rule text are inconsistent | Medium | §five's "count sync correct" command directly asserts the comparison table row count is 35; `overview.md` §five dimension 9 also needs to be filled back with measured `35 passed` after execution |
| The three guardians and `plan_c`'s changes mask each other | Low | The two have no file intersection (`plan_c` changes `yate/` business modules, `plan_d` only changes guardians and rules); and `plan_c`'s M-2 is exactly another class of problem outside A-2 (silently swallowing exceptions), covered by `plan_c`'s own acceptance command |

**Rollback**: `git revert <commit>` (guardian and rule text in the same commit; after rollback returns to 32 cases,

count and comparison table sync restored, no residue). If only the guardian is rolled back but rule text left, it would reproduce C-6-type drift —

**must be the same commit**.

---

## Execution Record (2026-10-18, plan-executor ran personally)

- **Landed**: A-1, A-2 two guardians + A-4 rule sync → `tests/test_architecture.py` from 32 → **34**

  cases, all green (exit code 0), `pyright tests/test_architecture.py` zero diagnostics, comparison table row count 34.

- **A-3 not landed**: before landing, read-only dry run measured existing **42 places / 21 files**, conflicting with §eight's

  premise of "existing hits are 0"; cleanup would require changing 21 historical documents (all outside the exclusive list) →

  stopped and reported per discipline, did not widen the scan surface, did not pad with exemptions to force green.

  Hit distribution and line-by-line list see

  [`.trae/reviews/2026-10-18-repo-audit-r2.md`](../../reviews/2026-10-18-repo-audit-r2.md) §four.

- **Measured backfill (overriding §three's estimates)**: `yate/`'s `print()` measured **14 places**, hosts are

  `cli.py::main`(7) / `cli.py::_manage_extensions`(5) / `diagnostics.py::print_report`(1) /

  `logs.py::warn`(1) — matching §three A-1 table line by line; A-2's non-ASCII comment/docstring measured **6 places**

  hits (quantity not estimated by the plan), each registered in `NON_ASCII_COMMENT_EXEMPT` with reason stated in §six.

- **Negative drills**: A-2 done twice (comment branch + docstring branch, the latter a supplement not listed in the plan,

  used to cover the new line-number-fetching path added after the pyright fix), A-1 once, all three observed case failure and were

  `git checkout --` reverted, rerun exit code 0. Four-element records see review record §three.
