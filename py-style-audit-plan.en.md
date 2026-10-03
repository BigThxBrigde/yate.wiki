# py-style-audit-plan



Repository-wide Python code style audit and normalization (`yate/` + `tools/` + `tests/`).

Style sources: `../../rules/python-coding-style.md` (PEP 8 + PEP 20 dual-track) + project architecture boundary rules.

Execution branch: `ref/py-style-audit` (worktree `../yate-py-style-audit`, sandbox rebuilt and self-verified).



## I. Goals and Non-Goals



**Goals**



1. Fix all fixable violations per the probe's measured list (see §II metrics), driving category rechecks to zero;

2. Keep all gating checks green: pyright strict with zero diagnostics, pytest fully green, architecture tests all 22 cases green;

3. Produce an audit report: category counts of issues, changes made, and unhandled special cases with reasons.



**Non-Goals**



- Do not change any runtime behavior (docstring/comment/annotation/import reordering/line wrapping are all zero-behavior changes; the only near-behavior changes `%`→f-string and lambda→def are also semantically equivalent);

- Do not introduce new toolchains like ruff/isort/black (see §III rejection 1);

- Do not perform refactors beyond the style spec (no function restructuring, no eliminating Any itself — only add justification comments).



## II. Investigation Findings (probe v3 measured, 205 .py files)



The probe is an AST + line-scan read-only script (full text in Appendix A); each category has been sampled and manually verified.



| # | Category | Count | Verdict |
|---|---|---|---|
| 1 | Module-level constants missing type annotations (§3.1) | 333 | Fix: add annotations |
| 2 | yate/tools public functions/methods missing docstring (§2.1) | 222 | Fix: add prose-style docstring |
| 3 | tests helper functions/fake methods missing docstring | 137 | Fix: add one-line docstring |
| 4 | `print()` | 77 | **Do not fix**: CLI output/crash reports (cli.py, tools, diagnostics.print_report, logs warnings), not for debugging |
| 5 | Broken blank lines inside import block (§1.3) | 36 | Fix: merge groups (`collections.abc` breakage is a systematic pattern) |
| 6 | `\` line continuation (§1.1 forbidden) | 43 | Fix ~37 real continuations (switch to parentheses); ~6 `"""\` triple-quoted string starts **not fixed** (string semantics) |
| 7 | `Any` missing reason comment (§3.3) | 42 | Fix: add `# noqa: Any - <reason>` (LSP JSON-RPC, rc exec() namespace, test stubs, all permitted scenarios under §3.3) |
| 8 | Alphabetical order within import group (§1.3) | 35 | Fix: reorder |
| 9 | Classes missing docstring | 20 | Fix |
| 10 | `# type/pyright: ignore` (§4.2) | 19 | Per-location verdict: 13 have established reasons (platform conditional imports fcntl/termios, optional ts dependency, theme user-input validation, test deliberately passing wrong types, textual `_wait` private import) **kept** and reason confirmed in comment; 6 in-tests `Theme(**d)`/`ctypes.WinDLL`/`list_dir` arg-type similarly registered and kept |
| 11 | Missing `from __future__ import annotations` (§4.1) | 18 | Fix: add (mostly lazy `__init__.py`) |
| 12 | `except Exception/BaseException` without BLE001 reason (§4.5) | 15 | Fix: first verify per-location that logging/feedback exists (sampled theme.py appends problems, logs.py has stderr feedback), then add `# noqa: BLE001 - <reason>`; do not change control flow |
| 13 | Line width >100 (§1.1) | 8 | Fix: wrap lines |
| 14 | Functions with CamelCase naming (§1.2) | 6 | **Do not fix**: win32 registry API mocks like `OpenKey` in tests/test_fonts.py, mirroring the mocked API |
| 15 | EOF blank line (§1.1) | 4 | Fix |
| 16 | `TYPE_CHECKING` text hit | 2 | **False positive**: text describing R6 inside test_architecture.py module docstring |
| 17 | `%` formatting non-log (§1.4) | 1 | Fix: terminal.py `_hex` changed to f-string |
| 18 | lambda assignment | 2 | Fix: change to `def` (also remove the `# noqa: E731` hack) |
| 19 | Module missing docstring | 1 | Fix: tools/smoke_test/\_\_main\_\_.py |
| — | The remaining 25 probe items (group order, bare except, `*` import, Tab, trailing whitespace, log f-string, devtools log, `== None`, mutable default args, legacy typing, TYPE_CHECKING code, single-line compound statements, top-level/method spacing, etc.) | 0 | No violations, baseline healthy |



Total to fix ≈ 940 locations across ≈ 150 files; kept/false-positive ≈ 106 locations.



## III. Alternatives and Rejection Rationale



1. **Introduce ruff/isort automated reordering** — Rejected: ruff format would reorder the whole repo producing a giant diff, violating "only fix measured violations, do not restyle compliant code"; adding tool dependencies exceeds the scope of this task.

2. **Report only, no code changes** — Rejected: the task explicitly requires "necessary refactoring and optimization of non-conforming code".

3. **Main agent fixes 205 files sequentially single-threaded** — Rejected: context is unbearable; dispatch subagents per wave with mutually-exclusive file lists per `../../rules/subagent-workflow.md`.



## IV. Step-by-Step Implementation Plan



Overall flow:



```mermaid

flowchart LR

    A["Wave A<br/>机械微修"] --> G1{"探针归零<br/>pyright+pytest"}

    B["Wave B<br/>yate/tools 注释与 docstring"] --> G2{"同上"}

    C["Wave C<br/>tests/ 专项"] --> G3{"同上"}

    D["Wave D<br/>常量注解"] --> G4{"同上"}

    G4 --> E["主代理全量门禁<br/>+覆盖率+冒烟"]

    E --> F["回填报告+提交"]

    style A fill:#bbdefb,color:#0d47a1

    style B fill:#c8e6c9,color:#1a5e20

    style C fill:#fff9c4,color:#f57f17

    style D fill:#ffe0b2,color:#e65100

    style E fill:#f8bbd0,color:#880e4f

```



General discipline for executors: first read `../../agents/plan-executor.md`; at the start of each wave, run the Appendix A probe to obtain that wave's precise file list (category × file), and only touch files within the list; within a wave, 2~3 subagents may run in parallel per mutually-exclusive file list; at the end of each wave run that wave's acceptance command (probe category zeroed + pyright zero diagnostics + pytest fully green), and commit separately once.



### Wave A — Mechanical micro-fixes (imports/EOF/line-width/misc/docstring categories)



- Input: probe categories `future-missing`, `eof-newline`, `line-length>100`, `pct-format`, `lambda-assign`, `doc-missing-module`, `doc-missing-class`, `import-alpha`, `import-stray-blank`.

- Changes: ~70 files. Unify import blocks to the canonical form (§1.3 example): future → standard library group (straight imports first, from imports after, each alphabetical) → third-party group → `yate` absolute import group → relative import subgroup (with a blank line before); merge broken blank lines within groups.

- Output: the above categories zeroed.

- Acceptance: probe 9 categories zeroed; `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` zero diagnostics; `.venv\Scripts\python.exe -m pytest tests/ -q` fully green.

- Commit: `refactor(style): normalize imports, eof newlines, and small style fixes`



### Wave B — yate/ + tools/ comments and docstrings



- Input: probe categories `doc-missing-func`(222), `any-no-reason`(42), `except-broad-no-ble001`(15), `ignore-comment`(13 confirmed in yate/tools).

- Changes: ~40 files. Docstrings per §2.3 prose style (verb-led summary + Sphinx cross-references); Textual overrides (compose/on_mount, etc.) get a one-line responsibility summary; `Any` gets inline reasons; except gets BLE001 reason (do not change control flow).

- Output: categories zeroed.

- Acceptance: same as Wave A commands + `log`-related architecture cases remain green.

- Commit: `docs(style): add docstrings and justification comments across yate and tools`



### Wave C — tests/ special



- Input: probe categories `doc-missing-test`(137), `backslash-eol`(~37 real continuations in tests), `const-unannotated` in tests (~80), `any-no-reason`/`ignore-comment` tests side.

- Changes: ~45 test files. Switch continuations to parentheses (parenthesized form for `with` multiple contexts, supported in 3.12); fake methods get a one-line docstring.

- Output: categories zeroed.

- Acceptance: same as Wave A commands (pytest must be fully green, zero semantic changes).

- Commit: `test(style): normalize test style - docstrings, continuations, annotations`



### Wave D — constant annotations (yate/ + tools/)



- Input: probe category `const-unannotated` on the yate/tools side (~253).

- Changes: ~30 files. Add PEP 526 annotations for module-level constants (frozenset[str], dict[str, str], tuple[str, ...], str, etc.); when uncertain, defer to pyright verification; for `_BLOCKED_TS = _blocked_ts_version()` style, align with the function's return type.

- Output: category zeroed.

- Acceptance: same as Wave A commands.

- Commit: `refactor(style): annotate module-level constants`



### Wrap-up — Main Agent Full Gating and Report



- `python -m pyright yate/ tests/ tools/` (exit code 0);

- `python -m pytest tests/ -q` (fully green) + `--cov-fail-under=75` coverage gate;

- Smoke test: `.venv\Scripts\python.exe -m yate --version` outputs normally;

- Backfill this document with real before/after numbers and deviation records (§V);

- Present the audit report (issue categories, changes made, unhandled special cases) to the user within the session.



## V. Risks and Rollback



| Risk | Mitigation | Rollback |
|---|---|---|
| Adding wrong annotation type introduces pyright diagnostics | Each wave's pyright zero-diagnostic as backstop | Single-wave `git revert` or restore that wave's commit |
| `\`→parentheses rewrite touches test semantics | Only change continuation form, not the expression; pytest fully green as backstop | Same as above |
| Import reordering breaks lazy loading | Never touch in-function lazy imports (probe only scans top-level blocks); architecture tests as backstop | Same as above |
| docstring too wide introduces new line-width violations | Keep within 100 columns when writing; re-check `line-length` with probe after Wave A | Same as above |
| except comment masks a real silently-swallowed exception | Verify per-location that logging/feedback already exists before adding comment (§II #12 already sampled) | Revert per location |



Branch-level rollback: the whole branch is not merged into master; to discard, just `git worktree remove`.



## VI. Relationship with Other Rules



- Architecture boundaries (`../../rules/architecture-boundaries.md`) remain in force throughout: this task makes zero behavior changes, and the 22 architecture cases are verified green with pytest each wave;

- Commit conventions follow `../../rules/git-commit-message.md`; commit separately each wave, commit only without pushing.



## VII. Execution Log (backfilled after completion, 2026-10-02)



### 7.1 Wave Execution Results



| Wave | Commit | Files | Add/Del | Summary |
|---|---|---|---|---|
| Plan | c5476f8 → da6ba8a | 1 | — | Plan written to disk and revised |
| A Mechanical micro-fix | eec9572 | 62 | +134/−85 | Import normalization (future/group order/alphabetical order/broken blank lines), EOF newlines, line wrapping, `%`→f-string, lambda→def, module/class docstrings |
| B yate/tools comments | 52b22e3 | 53 | +337/−43 | function/method docstrings 221, `Any` reasons 23, BLE001 reasons 11, ignore reasons 10 |
| C tests special | feaae60 | 31 | +290/−117 | test docstrings 125, `\` continuation to parentheses ~40, constant annotations 54, `Any` 8, ignore reasons 6 |
| D constant annotations | 3a4d7da | 54 | +300/−284 | 281 module-level constants PEP 526 annotations; `emulator.py`'s RGB converted to PEP 695 `type RGB = tuple[int, int, int]` |



Midway, a user instruction "merge master into current branch" was inserted (merge commit `6e8d20a`, no conflicts); the four waves continued on the merged baseline.



### 7.2 Gate Final State



- Probe recheck: all fixable categories zeroed (4 import categories, future, EOF, line-width, `%`, lambda, doc-missing-module/class/func/test, const-unannotated, any-no-reason, except-broad-no-ble001, real continuation violations);

- Kept categories final state: `print-call` 77 (CLI output/crash reports), `ignore-comment` 19 (13 in yate/tools + 6 in tests, all reason comments confirmed/completed), `func-naming` 9 (win32 registry and tree-sitter API mocks mirroring the mocked API), `type-checking` 2 (test_architecture.py docstring text false positive), `backslash-eol` 1 (test_cli.py `"""\` triple-quoted string start, backslash is string semantics);

- pyright strict: `0 errors, 0 warnings, 0 informations`;

- pytest: fully green, coverage 79.06% (threshold 75%, TOTAL 15970 stmts / 3462 miss; low coverage concentrated in tools/smoke_test scenarios and win32 drivers, a pre-existing fact not a regression from this work);

- Smoke test: `python -m yate --version` → `yate 0.2.6 — yet another terminal editor (Textual based)`.



### 7.3 Deviation Records



1. **4 "truly silent" excepts ruled as explicitly silent** (manual.py×2, terminal.py, logs.py): verified all are in-design best-effort fallbacks (render failure falls back to empty text, teardown best-effort, faulthandler backstop), do not change control flow, per Zen "errors should never pass silently — unless explicitly silenced" add `# noqa: BLE001 - <reason>` annotation;

2. **Some constant annotation types aligned to measured reality**: `_THEME_FIXTURES: tuple[object, ...]`, `_FUZZ_KEYS: Sequence[str]`, `_BACK` / `_BAR` / `REMOTE` annotated by actual type, not the narrow types preset in the plan;

3. **Wave D introduced 3 over-long annotation line regressions** (regex_backend.py `_PY_CONSTANTS`, commandline.py `MESSAGE_COLORS`, gitee.py `_SCP_RE` split into two implicitly-concatenated raw strings), line-wrapping fix zeroed then committed with Wave D;

4. **Subagent omissions and main-agent unpacking oversights**: Wave B missed buffer.py:701 `paste` docstring, Wave C missed test_workspace_filter.py:36 `list_names` docstring (subagent omissions), test_lsp.py:29 `PY_CONFIG` annotation and test_pty_proc.py `Any` annotation (main-agent unpacking oversight) — all filled in by the main agent during each wave's end-of-wave probe recheck;

5. **Commit discipline**: commit separately each wave, never pushed throughout.



## Appendix A — Probe Script (read-only AST + line scan, temporary tooling)



Executors can copy the script below to Temp and run it with .venv\Scripts\python.exe to reproduce the precise file:line-number list for each category.



```python

"""Read-only style probe for the yate worktree (v2, refined).





Measures violations per .trae/rules/python-coding-style.md across yate/,

tools/, tests/. Temp tooling living outside the repo -- delete after use.

"""



from __future__ import annotations





import ast

import sys

from collections import Counter

from pathlib import Path





ROOT = Path(r"D:\Programming\yate-py-style-audit")

TARGET_DIRS = [ROOT / "yate", ROOT / "tools", ROOT / "tests"]





STDLIB = set(sys.stdlib_module_names)

GROUP_ORDER = {"stdlib": 0, "third": 1, "first": 2}

LOG_METHODS = {"debug", "info", "warning", "error", "critical", "exception", "log"}





counts: Counter[str] = Counter()

per_dir: Counter[tuple[str, str]] = Counter()

examples: dict[str, list[str]] = {}









def bucket(rel: Path) -> str:

    parts = rel.parts

    if len(parts) == 1:

        return parts[0]

    return "/".join(parts[:2])











def add(cat: str, path: Path, line: int, detail: str) -> None:

    counts[cat] += 1

    rel = path.relative_to(ROOT)

    per_dir[(cat, bucket(rel))] += 1

    lst = examples.setdefault(cat, [])

    if len(lst) < 12:

        lst.append(f"{rel.as_posix()}:{line}: {detail}")











def classify_top(module: str) -> str:

    top = module.split(".")[0]

    if top in STDLIB:

        return "stdlib"

    if top == "yate":

        return "first"

    return "third"











def start_line(stmt: ast.stmt) -> int:

    decs = getattr(stmt, "decorator_list", [])

    return min([stmt.lineno] + [d.lineno for d in decs])











def end_line(stmt: ast.stmt) -> int:

    return stmt.end_lineno if stmt.end_lineno is not None else stmt.lineno











def check_import_block(tree: ast.Module, path: Path) -> None:

    body = tree.body

    idx = 0

    if (

        body

        and isinstance(body[0], ast.Expr)

        and isinstance(body[0].value, ast.Constant)

        and isinstance(body[0].value.value, str)

    ):

        idx = 1

    stmts: list[ast.stmt] = []

    for s in body[idx:]:

        if isinstance(s, (ast.Import, ast.ImportFrom)):

            stmts.append(s)

        elif isinstance(s, ast.Expr) and isinstance(s.value, ast.Constant) and s.value.value is Ellipsis:

            continue

        else:

            break

    has_future = False

    for pos, s in enumerate(stmts):

        if isinstance(s, ast.ImportFrom) and s.module == "__future__":

            has_future = True

            if pos != 0:

                add("future-position", path, s.lineno, "future import not first in block")

            break

    if not has_future:

        add("future-missing", path, 1, "no `from __future__ import annotations`")

    prev_group = -1

    prev_key = ""

    prev_straight: bool | None = None

    prev_end = 0

    for s in stmts:

        if isinstance(s, ast.ImportFrom) and s.module == "__future__":

            g, key, straight = -1, "__future__", False

        elif isinstance(s, ast.Import):

            names = [a.name for a in s.names]

            key = names[0] if names else ""

            g = GROUP_ORDER[classify_top(key)]

            straight = True

        else:

            key = "." * s.level + (s.module or "")

            g = GROUP_ORDER["first"] if s.level > 0 else GROUP_ORDER[classify_top(s.module or "")]

            straight = False

        if g >= 0 and g == prev_group:

            boundary = key.startswith(".") != prev_key.startswith(".")

            if s.lineno > prev_end + 1 and not boundary:

                add("import-stray-blank", path, s.lineno, f"blank line inside `{key}` group")

            if straight and prev_straight is False:

                add("import-form-order", path, s.lineno, f"straight `{key}` after from-import")

        if g < prev_group:

            add("import-group-order", path, s.lineno, f"group regression at `{key}`")

        if (

            g == prev_group

            and straight == prev_straight

            and key < prev_key

            and prev_key != "__future__"

            and not (g == GROUP_ORDER["first"] and (key.startswith(".") != prev_key.startswith(".")))

        ):

            add("import-alpha", path, s.lineno, f"`{key}` after `{prev_key}`")

        prev_group, prev_key, prev_straight = g, key, straight

        prev_end = s.end_lineno or s.lineno









def has_docstring(node: ast.stmt) -> bool:

    body = getattr(node, "body", None)

    return bool(

        body

        and isinstance(body[0], ast.Expr)

        and isinstance(body[0].value, ast.Constant)

        and isinstance(body[0].value.value, str)

    )











def spacing_ok(prev: ast.stmt, nxt: ast.stmt, lines: list[str], expected: int) -> bool:

    pe, ns = end_line(prev), start_line(nxt)

    for i in range(pe, ns - 1):

        if i < len(lines) and lines[i].lstrip().startswith("#"):

            return True

    return ns - pe - 1 == expected









def check_function(

    node: ast.FunctionDef | ast.AsyncFunctionDef,

    path: Path,

    rel: Path,

    lines: list[str],

    in_tests: bool,

) -> None:

    name = node.name

    if name[0].isupper() and not name.startswith("__"):

        add("func-naming", path, node.lineno, name)

    private = name.startswith("_") or (in_tests and name.startswith("test"))

    if not private and not name.startswith("__") and not has_docstring(node):

        cat = "doc-missing-test" if in_tests else "doc-missing-func"

        add(cat, path, node.lineno, name)

    for d in node.args.defaults + [d for d in node.args.kw_defaults if d is not None]:

        if isinstance(d, (ast.List, ast.Dict, ast.Set)):

            add("mutable-default", path, node.lineno, name)

        elif isinstance(d, ast.Call) and isinstance(d.func, ast.Name) and d.func.id in {"list", "dict", "set"}:

            add("mutable-default", path, node.lineno, name)

    for ann in (

        [a.annotation for a in node.args.args + node.args.kwonlyargs if a.annotation]

        + [node.returns]

        + [a.annotation for a in node.args.posonlyargs if a.annotation]

    ):

        for sub in ast.walk(ann) if ann else []:

            if isinstance(sub, ast.Name) and sub.id == "Any":

                ln = lines[node.lineno - 1] if node.lineno <= len(lines) else ""

                if "Any" not in ln.split("#", 1)[-1]:

                    add("any-no-reason", path, node.lineno, name)

                break









def check_tree(tree: ast.Module, path: Path, rel: Path, lines: list[str]) -> None:

    in_tests = rel.parts[0] == "tests"

    if not has_docstring(tree):

        add("doc-missing-module", path, 1, "module lacks docstring")

    for stmt in tree.body:

        if isinstance(stmt, ast.Assign):

            for t in stmt.targets:

                if isinstance(t, ast.Name) and t.id.isupper():

                    add("const-unannotated", path, stmt.lineno, t.id)

            if isinstance(stmt.value, ast.Lambda):

                add("lambda-assign", path, stmt.lineno, "lambda assigned to name")

    for node in ast.walk(tree):

        if isinstance(node, ast.ClassDef):

            if not node.name.startswith("_") and not node.name[0].isupper():

                add("class-naming", path, node.lineno, node.name)

            if not has_docstring(node) and not node.name.startswith("_"):

                add("doc-missing-class", path, node.lineno, node.name)

            methods = [

                s

                for s in node.body

                if isinstance(s, (ast.FunctionDef, ast.AsyncFunctionDef))

            ]

            for a, b in zip(methods, methods[1:]):

                if not spacing_ok(a, b, lines, 1):

                    add("spacing-method", path, b.lineno, f"gap={start_line(b) - end_line(a) - 1} want 1")

            for m in methods:

                check_function(m, path, rel, lines, in_tests)

        if isinstance(node, (ast.If, ast.For, ast.While, ast.With)) and node.body:

            first = node.body[0]

            if not isinstance(first, (ast.If, ast.For, ast.While, ast.With)) and first.lineno == node.lineno:

                kind = type(node).__name__

                if not (isinstance(first, ast.Pass) or isinstance(first, ast.Expr) and isinstance(first.value, ast.Constant) and first.value.value is Ellipsis):

                    add("one-line-compound", path, node.lineno, kind)

        if isinstance(node, (ast.Compare,)):

            lefts = [node.left] + list(node.comparators)

            for op, comp in zip(node.ops, node.comparators):

                for a, b in zip(lefts, lefts[1:]):

                    if isinstance(op, (ast.Eq, ast.NotEq)) and (

                        (isinstance(a, ast.Constant) and a.value is None and isinstance(b, ast.Name) and b.id == "None")

                        or (isinstance(b, ast.Constant) and b.value is None and isinstance(a, ast.Name) and a.id == "None")

                        or (isinstance(a, ast.Constant) and a.value is None and isinstance(b, ast.Constant) and b.value is None)

                    ):

                        add("none-compare", path, node.lineno, "==/!= None")

        if isinstance(node, ast.Call):

            f = node.func

            if isinstance(f, ast.Name) and f.id == "print":

                add("print-call", path, node.lineno, "print()")

            if isinstance(f, ast.Attribute) and f.attr in LOG_METHODS:

                if isinstance(f.value, ast.Name) and f.value.id == "log":

                    if node.args and isinstance(node.args[0], ast.JoinedStr):

                        add("log-fstring", path, node.lineno, f.attr)

                elif isinstance(f.value, ast.Attribute) and f.value.attr == "log":

                    add("devtools-log", path, node.lineno, f.attr)

            if (

                isinstance(f, ast.Attribute)

                and f.attr == "format"

                and isinstance(f.value, ast.Constant)

                and isinstance(f.value.value, str)

            ):

                add("str-format", path, node.lineno, "literal .format()")

        if isinstance(node, ast.BinOp) and isinstance(node.op, ast.Mod):

            if isinstance(node.left, ast.Constant) and isinstance(node.left.value, str):

                add("pct-format", path, node.lineno, node.left.value[:30])

        if isinstance(node, ast.ExceptHandler):

            if node.type is None:

                add("bare-except", path, node.lineno, "bare `except:`")

            else:

                tname = ""

                if isinstance(node.type, ast.Name):

                    tname = node.type.id

                elif isinstance(node.type, ast.Attribute):

                    tname = node.type.attr

                if tname in {"Exception", "BaseException"}:

                    ln = lines[node.lineno - 1] if node.lineno <= len(lines) else ""

                    if "BLE001" not in ln:

                        add("except-broad-no-ble001", path, node.lineno, tname)

        if isinstance(node, ast.ImportFrom):

            if any(a.name == "*" for a in node.names):

                add("star-import", path, node.lineno, node.module or "")

            if node.module == "typing" or (node.module or "").startswith("typing."):

                legacy = {

                    a.name

                    for a in node.names

                    if a.name in {"Optional", "Union", "Dict", "List", "Tuple", "Set", "TypeVar", "Generic", "TypeAlias"}

                }

                if legacy:

                    add("legacy-typing", path, node.lineno, ",".join(sorted(legacy)))

    top_defs = [s for s in tree.body if isinstance(s, (ast.FunctionDef, ast.AsyncFunctionDef, ast.ClassDef))]

    for a, b in zip(top_defs, top_defs[1:]):

        ia, ib = tree.body.index(a), tree.body.index(b)

        if ib - ia != 1:

            continue

        if not spacing_ok(a, b, lines, 2):

            add("spacing-toplevel", path, b.lineno, f"gap={start_line(b) - end_line(a) - 1} want 2")

    for fn in [s for s in tree.body if isinstance(s, (ast.FunctionDef, ast.AsyncFunctionDef))]:

        check_function(fn, path, rel, lines, in_tests)











def check_lines(path: Path, src: str, lines: list[str]) -> None:

    for i, raw in enumerate(lines, 1):

        if len(raw) > 100:

            add("line-length>100", path, i, f"len={len(raw)}: {raw[:60]}...")

        if raw != raw.rstrip():

            add("trailing-ws", path, i, "trailing whitespace")

        stripped = raw.lstrip()

        indent = raw[: len(raw) - len(stripped)]

        if "\t" in indent:

            add("tab-indent", path, i, "tab in indent")

        if raw.endswith("\\") and not raw.endswith("\\\\"):

            add("backslash-eol", path, i, raw[-40:])

        if "# type: ignore" in raw or "# pyright: ignore" in raw:

            add("ignore-comment", path, i, "ignore comment")

        if "TYPE_CHECKING" in raw:

            add("type-checking", path, i, "TYPE_CHECKING")

    run = 0

    for i, ln in enumerate(lines, 1):

        if not ln.strip():

            run += 1

        else:

            if run >= 3:

                add("blank-runs>=3", path, i - 1, f"run={run}")

            run = 0

    if src and not src.endswith("\n"):

        add("eof-newline", path, len(lines), "no trailing newline")

    elif src.endswith("\n\n"):

        add("eof-newline", path, len(lines), "extra blank line at EOF")











def main() -> None:

    files = []

    for d in TARGET_DIRS:

        if d.exists():

            files.extend(sorted(p for p in d.rglob("*.py") if ".venv" not in p.parts))

    print(f"scanned {len(files)} files")

    for path in files:

        rel = path.relative_to(ROOT)

        try:

            src = path.read_text(encoding="utf-8")

        except UnicodeDecodeError:

            add("decode-error", path, 0, "not utf-8")

            continue

        lines = src.splitlines()

        check_lines(path, src, lines)

        try:

            tree = ast.parse(src)

        except SyntaxError as exc:

            add("syntax-error", path, exc.lineno or 0, str(exc.msg))

            continue

        check_import_block(tree, path)

        check_tree(tree, path, rel, lines)

    print(f"\n{'category':<28}{'total':>6}  per-dir")

    for cat, n in counts.most_common():

        dirs = Counter({d: c for (c2, d), c in per_dir.items() if c2 == cat})

        breakdown = " ".join(f"{k}={v}" for k, v in dirs.most_common())

        print(f"{cat:<28}{n:>6}  {breakdown}")

    print("\n--- examples ---")

    for cat, _ in counts.most_common():

        print(f"\n[{cat}]")

        for e in examples.get(cat, []):

            print(f"  {e}")











if __name__ == "__main__":

    main()

```
