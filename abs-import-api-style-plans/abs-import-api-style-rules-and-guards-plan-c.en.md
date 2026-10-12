# plan-c: Rule codification + architecture guard + Issue 2/3 review record (wave-2)



> Subordinate to [main plan](../abs-import-api-style-plan.md). **Serial dependency**: execute only after wave-1 (plan-a ∥ plan-b) has fully passed acceptance -- the new guard covers the entire `yate/` + `tests/` + `tools/` scope; adding it earlier would turn red mid-flight.

> Exclusive file scope: `../rules/python-coding-style.md`, `tests/test_architecture.py` (zero overlap with wave-1).



## I. Inputs



- wave-1 completion state: relative imports in `yate/` and `tools/` have been reduced to zero (each acceptance command exits with code 0).

- Main plan §II Issue 2 / Issue 3 evidence and rulings; §III.2 exception screening.



## II. Change 1: python-coding-style.md §1.3 rewrite (Issue 1 codification)



File: [../../rules/python-coding-style.md](../../rules/python-coding-style.md)



**Rewrite location**: §1.3 item 5 (currently line 55) "absolute imports preferred (`from yate.logs import tracing`), relative imports used only inside sub-packages" → replace with:



```markdown

- **Always use absolute imports within a package** (issue IKKS4C): module-to-module references within the same package also use fully-qualified paths

  (`from yate.editor_view.icons import CHECK`, not `from .icons import CHECK`);

  `from .X` / `from ..X` forms are forbidden anywhere in `yate/`, `tools/`, `tests/`.

  Registered exceptions: none.

```



And immediately follow with positive/negative example code blocks:



```python

# Good: intra-package references also use fully-qualified absolute paths

from yate.editor_view import theme

from yate.editor_view.icons import CHECK



# Bad: relative imports (not allowed even within the same package)

from . import theme

from .icons import CHECK

from .._util import repo_root

```



Also add an item to the §V quick checklist: `- [ ] No relative imports (from . / from ..); always use absolute imports within a package`.



## III. Change 2: python-coding-style.md §1.2 additions (Issue 2 + Issue 3 #2 codification)



### 3a. Fix the package-name row (currently line 37)



Current text "packages | `snake_case` (single underscore or no prefix) | `yate.editor_lsp`" is ambiguous ("single underscore or no prefix" is unclear) → change to:



```markdown

| packages | `snake_case`, words separated by underscores, no CamelCase | `yate.editor_lsp`, `yate.editor_view` |

```



### 3b. Add an "open API naming" clause (appended at end of §1.2)



```markdown

**Open API naming (issue IKKS4C)**: public members of open APIs must not use an underscore prefix; private implementations must carry an underscore. Open API means the union of the following three surfaces (matching any one marks it as an open API):

1. Limited re-exports from a pure L0 leaf package `__init__.py` (`__all__` declared, see

   architecture-boundaries.md §III.5);

2. Public members of `ExtensionAPI` / `ExtensionContext` in `yate/services/extensions.py`

   and their bridge classes;

3. Member names referenced by the plugin manual `yate/docs/extensions.en.md` / `extensions.zh.md`.



Registered exceptions (internal private, not open API, keep underscore):

`_TsPoint` / `_TsNode` (`editor_syntax/ts_backend/backend.py`, R2 frozen whitelist

private structured types), `_from_utf16` / `_to_utf16` (`editor_lsp/parsing.py` intra-package

parse helpers), `_shared` (`editor_sprites/chars/` intra-package private data module),

`_WelcomeRow` (`editor_view/welcome.py`, L2 component internal).

```



### 3c. Remaining Issue 3 fixes



§1.3 has no other text problems; Issue 3 table #4 (extensions.py import ordering) already completed by plan-a; #5-#8 observations unchanged (main plan §II table is a review record, archived together with this plan).



## IV. Change 3: test_architecture.py new guard (regression prevention)



File: [tests/test_architecture.py](../../../tests/test_architecture.py)



### 4a. Module docstring bullet addition (insert after the R12 bullet)



```python

* **Absolute imports** (issue IKKS4C): packages import absolutely -- no

  ``from .X`` / ``from ..X`` anywhere in ``yate/`` / ``tools/`` / ``tests/``

  (python-coding-style 1.3); intra-package references spell the full path.

```



### 4b. New test case (appended after `test_no_type_checking`)



```python

def test_no_relative_imports() -> None:

    """Packages import absolutely: ``from .X`` / ``from ..X`` is banned

    everywhere (issue IKKS4C, python-coding-style 1.3) -- intra-package

    references spell the full path, so import intent is greppable and the

    rule text cannot drift from the code."""

    offenders: list[tuple[str, int]] = []

    for path in _python_files():

        tree = _parsed_tree(path)

        rel = path.relative_to(PROJECT).as_posix()

        for node in ast.walk(tree):

            if isinstance(node, ast.ImportFrom) and node.level > 0:

                offenders.append((rel, node.lineno))

    assert not offenders, offenders

```



**Test case three elements**:



- **Precondition**: wave-1 has already cleared relative imports in `yate/` (72 occurrences) and `tools/` (94 occurrences); `tests/` currently has 0 (`tests/` main plan §II). `_python_files()` (`tests/test_architecture.py:239-247`) covers the three directories and excludes the guard file itself; `_parsed_tree` (:651-658) caches AST by (path, mtime).

- **Operation**: AST-walk every `ast.ImportFrom` node; `node.level > 0` means a relative import (`from .` and `from ..` are both caught; `import .x` is not valid syntax and needs no handling).

- **Assertion**: `offenders == []`; failure message contains the file's relative path + line number.

- **Negative verification (one-time drill, following the IKJB0Q pattern)**: temporarily add `from . import os` to any file (e.g. `yate/paths.py`) → run the test to confirm it turns red → revert → confirm it turns green. Leave no trace after the drill.



### 4c. Counting note



After the test lands, the architecture tests total **29**; the test-count cross-reference table in architecture rules doc §VI ([../../rules/architecture-boundaries.md](../../rules/architecture-boundaries.md)) will be synced with an added row the next time that file is touched (this plan does not change architecture-rule text, to avoid unrelated diffs -- registered as a TODO rather than silently omitted).



## V. Issue 2 review conclusion (zero remediation, record archived)



Three-source cross-check (main plan §II Issue 2) conclusion: the existing open APIs have **no** public members with underscore prefixes, and no "no-underscore-but-actually-internal" mis-exposures; the 6 underscore members were screened as internal-private and registered in the §III.3b exception list (of which `_shared` is a private data module, the other 5 are class/function members). **No code changes, no bilingual-manual changes** -- the manual's `api.*` surface is consistent with the code (so the bilingual-sync constraint is not triggered).



## VI. Output and acceptance commands (run from worktree root)



```powershell

# 1. Type gate, zero diagnostics

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/



# 2. Architecture guard all green (incl. new test case, 29 total)

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q



# 3. Negative drill (manual, revert after drill): see §IV.4b, expect red after adding one relative import, green after revert



# 4. Full regression

.venv\Scripts\python.exe -m pytest tests/ -q

```



Pass criteria: pyright zero diagnostics; `test_no_relative_imports` passes and the negative drill intercepts effectively; the existing 28 guards show zero regression.



## VII. Risks and rollback



- Risk: the guard scope includes `tests/` -- if a pytest plugin or conftest needs relative imports in the future (no known scenario; `tests/` is not an `__init__.py` package) it would be blocked; then the rule text must be changed before adjusting the guard (two places in sync, main plan §VI #3).

- Rule-text changes are pure docs + tests, following doc-conventions (relative-path references); the architecture-rules §VI cross-reference table row addition is registered as a TODO (§IV.4c).

- Rollback: this plan is committed separately; `git revert` restores both the rule text and the guard test case at once (same commit guarantees the two places don't drift).



## VIII. Execution result backfill (wave-2 wrap-up, 2026-10-10)



- **Changes**: only two exclusive files (python-coding-style.md +34/-2, test_architecture.py +19),

  verbatim consistent with the target text in §II/§III/§IV; `_python_files()` / `_parsed_tree` / `PROJECT`

  actual names, signatures, and line numbers exactly match the plan annotations; test code landed as sketched, zero adaptation.

- **Guard**: `pytest tests/test_architecture.py -q` → **29 passed** (28 existing zero regression + new test),

  exit 0 (run once each by the executing agent and the main agent).

- **Negative drill**:

  - Executing agent: injected `from . import os` into `yate/paths.py`. Running the test directly, the conftest import chain

    first blew up at that line with a runtime ImportError (exit 4, collection failure, not assertion-red) → switched to

    `--noconftest` (the test depends only on ast/pathlib, no fixture dependency) to obtain assertion-level red

    `AssertionError: [('yate/paths.py', 29)]` → `git checkout -- yate/paths.py` to revert

    (porcelain produced no output) → green again, exit 0;

  - Reviewing agent's independent second drill (temporary file injected `from .paths import load_tcss`):

    red `[('yate/_tmp_guard_drill.py', 1)]` → green again, exit 0 after deletion. Guard interception capability doubly proven.

- **Type gate**: `pyright yate/ tests/ tools/` → 0 errors / 0 warnings / 0 informations, exit 0.

- **Full regression**: see main plan §VIII final-gate measured results (single source of numbers, not duplicated in this file).

- **Commit**: `6abd1db chore(rules): ban relative imports and codify open-api naming`.

- **Deviation register**: negative-drill execution adapted to `--noconftest` (execution-method deviation, not design deviation,

  rationale above); §V checklist item placed after "no `import *`" (plan did not specify a position, semantically grouped);

  pytest terminal summary line is not echoed in this workspace environment; count was authoritatively obtained via `--junitxml`.

  The TODO registered in §IV.4c (architecture-boundaries.md §VI cross-reference table row 28→29) remains in TODO state.
