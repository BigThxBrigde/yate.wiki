# H-wave: Lua lint tool (`tools/lint_lua.py`)

Parent: [overview.md](overview.md) ｜ Dependencies: None (can start earliest; rerun after C-F lands)｜ Exclusive files:

`tools/lint_lua.py`, `tests/test_lua_lint.py`

## I. Goal

Provide a **reproducible, CI-able, pytest-pinnable** lint channel for the Lua code in the repo:

```powershell

.venv\Scripts\python.exe tools/lint_lua.py            # default scans yate/extensions/**/*.lua

.venv\Scripts\python.exe tools/lint_lua.py path ...   # specify files or directories

```

Exit codes: `0` all pass; `1` has issue; `2` environment problem (lupa unavailable).

> Background: Neither the local machine nor CI has `luacheck` / `stylua` / `lua-language-server` (verified via `Get-Command` — all NOT FOUND),

> but `lupa` belongs to the `dev` extra and is already installed with the tests, so we build a minimal lint with "lupa compile + rule scan",

> ensuring the syntax layer uses a **real Lua parser** rather than regex guessing.

## II. Checks (each can fail independently)

| Rule code | Check | Criterion |
|---|---|---|
| `syntax` | Syntax | `runtime.compile(source)` throws → `file:line syntax error: <msg>` |
| `tab` | Indentation | Line contains `\t` |
| `trailing-space` | Line end | Trailing spaces/tabs at end of line |
| `line-length` | Line length | Displayed character count > 100 (per Python `len`, after UTF-8 decode) |
| `eof-newline` | File end | Does not end with a single `\n` (or more than one blank line) |
| `crlf` | Line break | Contains `\r` |
| `banned-call` | Banned items | Appears `print(` / `io.` / `os.execute` / `os.exit` / `dofile` / `loadfile` (not inside comments: strip `--` first) |
| `global-leak` | Global leak | Top-level (starting at column 1) `function <name>(` or `^[A-Za-z_]\w*\s*=` and the name is not in the whitelist |
| `require` | Module whitelist | The `x` in `require("x")` does not belong to `{"yate"} ∪ stem of lib/*.lua` |

Whitelist (`global-leak`): `yate`, `api`, `mod`, `setup`, `teardown`.

Whitelist (`require`): dynamically generated from the stem of `yate.paths.bundled_extensions_dir()/"lib"/"*.lua"`.

## III. Implementation notes

```python

"""Minimal Lua lint for the bundled game extensions.



Rules are deliberately narrow: a real Lua parse via lupa (the same engine the
extension runtime uses), plus textual style guards the repo already applies to
Python ...

"""

from __future__ import annotations



import importlib

import sys

from collections.abc import Iterator, Sequence

from dataclasses import dataclass

from pathlib import Path

from typing import Any



from yate.paths import bundled_extensions_dir



@dataclass(frozen=True)

class Issue:

    path: Path

    line: int

    rule: str

    message: str

    def format(self) -> str: ...



def _lua_runtime() -> Any: ...          # importlib.import_module("lupa").LuaRuntime(), raises LintUnavailable when missing

def check_source(path: Path, source: str, allowed_modules: set[str]) -> list[Issue]: ...

def check_paths(paths: Sequence[Path]) -> list[Issue]: ...

def main(argv: Sequence[str] | None = None) -> int: ...

```

- Syntax check runs once per file (compiles the whole source); parse the `chunkname:line:` in the error message into `Issue.line`.

- Comment stripping: only used for `banned-call` and `global-leak`, per-line `line.split("--", 1)[0]` (known limitation:

  a `--` inside a string will be misjudged; registered as an acceptable approximation, the rule only applies to **extension files** and is pinned by tests).

- Directory arguments recurse with `rglob("*.lua")`; default argument = `[bundled_extensions_dir()]`.

- Output format: `relative/path.lua:12: [tab] message` (one per line), ending with `N issue(s)`;

  paths printed relative to the repo root (`Path.relative_to(Path.cwd())`, fall back to absolute path on failure).

- In `main`, `print(...)` is **allowed**: `tools/` is not in the `PRINT_EXEMPT_SITES` scan surface

  (`tests/test_architecture.py` only scans `yate/`).

## IV. Test `tests/test_lua_lint.py`

| # | Case | Assertion |
|---|---|---|
| 1 | `test_bundled_lua_files_pass_the_linter` | `check_paths([bundled_extensions_dir()])` is empty (real files 0 issue) |
| 2 | `test_syntax_error_is_reported_with_a_line_number` | Temp file `return (` → has `syntax` issue and `line >= 1` |
| 3 | `test_tabs_and_trailing_space_are_reported` | One each |
| 4 | `test_long_line_is_reported` | 101-character line → `line-length` |
| 5 | `test_missing_final_newline_is_reported` | No `\n` at end |
| 6 | `test_banned_calls_are_reported` | `print("x")` / `io.open` / `os.execute` one each |
| 7 | `test_global_leak_is_reported_and_whitelisted_names_pass` | `foo = 1` errors; `yate = {}` passes |
| 8 | `test_unknown_require_is_reported` | `require("nope")` errors; `require("game_engine")` passes |
| 9 | `test_main_exit_codes` | Clean dir `0`, violating file `1` (`capfd` asserts output) |

Temp files written to `tmp_path`, **must not** pollute the repo.

## V. Acceptance commands

```powershell

.venv\Scripts\python.exe tools/lint_lua.py

.venv\Scripts\python.exe -m pytest tests/test_lua_lint.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

```

Pass criteria: real files 0 issue, all 9 cases green, pyright zero diagnostics.

## VI. Risks

| Risk | Mitigation |
|---|---|
| Regex approximation (comments/strings) false positives | Rule whitelist + only scan extension files; pin behavior with tests |
| lupa not in environment | Exit code `2` + clear hint `pip install yate[lua]`; pytest cases skip with `requires_lupa` |
| Line length by character count rather than display width | Documented; Lua files are mostly ASCII + glyph tables, difference negligible |
