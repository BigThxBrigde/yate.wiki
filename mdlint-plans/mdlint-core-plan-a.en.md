# mdlint core package + custom plugins (plan_a)

**Wave**: wave-1 (runs in parallel with plan_c)

## 1. Inputs

- pymarkdown 0.9.41 Python API (verified usable);

- custom plugin mechanism (verified: ID format `YMnnn`, class name = PascalCase of file name);

- existing tool-package style (`tools/pack/cli.py`, `tools/translate/cli.py`, `tools/_util.py`).

## 2. Exclusively-owned files

**New** (all under `tools/mdlint/`):

| File | Responsibility | Estimated lines |
|---|---|---|
| `tools/mdlint/__init__.py` | lazy package root (no re-export) | ~15 |
| `tools/mdlint/__main__.py` | `python -m tools.mdlint` entry shim | ~10 |
| `tools/mdlint/cli.py` | argparse CLI + exit codes | ~120 |
| `tools/mdlint/lint.py` | `LintEngine` wrapping the pymarkdown API | ~130 |
| `tools/mdlint/rules.py` | rule configuration (en/zh profiles) | ~100 |
| `tools/mdlint/plugins/__init__.py` | lazy package root | ~5 |
| `tools/mdlint/plugins/ym_cjk_spacing.py` | YM001: CJK-Latin spacing | ~50 |
| `tools/mdlint/plugins/ym_fullwidth_punct.py` | YM002: Chinese fullwidth punctuation | ~60 |
| `tools/mdlint/plugins/ym_chinese_quotes.py` | YM003: Chinese quotation marks | ~55 |
| `tools/mdlint/plugins/ym_heading_trailing_punct.py` | YM004: trailing punctuation in headings | ~45 |

**New tests**:

| File | Number of cases |
|---|---|
| `tests/test_mdlint.py` | ~15 |
| `tests/test_mdlint_plugins.py` | ~12 |

**Out of scope**: `yate/`, `tools/pack/`, `tools/translate/`, `.githooks/`, `pyproject.toml`.

## 3. Module design

### 3.1 `tools/mdlint/__init__.py`

```python

"""Markdown lint tool backed by pymarkdownlnt.



The package exposes a CLI via ``python -m tools.mdlint`` and a programmatic

:class:`LintEngine` for embedding (see :mod:`tools.pack.wiki`).

"""



from __future__ import annotations

```

Lazy package root; does not re-export submodule symbols (per `architecture-boundaries.md` §3.5).

### 3.2 `tools/mdlint/__main__.py`

```python

"""Entry shim: ``python -m tools.mdlint``."""



from __future__ import annotations



import sys



from tools.mdlint.cli import main



sys.exit(main())

```

### 3.3 `tools/mdlint/lint.py`

Core wrapper class `LintEngine`:

```python

class LintEngine:

    """Scan and fix Markdown text using pymarkdown with a given rule profile."""



    def __init__(self, lang: str, *, plugin_dir: Path | None = None) -> None:

        """Initialise with *lang* profile ('zh' or 'en').



        *plugin_dir* overrides the default custom plugin directory

        (``tools/mdlint/plugins``).

        """



    def scan(self, text: str) -> list[LintViolation]:

        """Return every violation found in *text*."""



    def fix(self, text: str) -> tuple[str, list[LintViolation]]:

        """Auto-fix what pymarkdown can; return (fixed_text, remaining)."""



    def scan_file(self, path: Path) -> list[LintViolation]:

        """Scan a file on disk."""



    def fix_file(self, path: Path) -> tuple[bool, list[LintViolation]]:

        """Fix a file in place; return (was_fixed, remaining)."""

```

```python

@dataclass(frozen=True)

class LintViolation:

    """One lint violation."""

    rule_id: str

    rule_name: str

    line: int

    column: int

    message: str

```

**Dependency direction**: `lint.py` depends only on `pymarkdown.api` + `rules.py` + `tools/_util.py` (to locate the plugin directory). It does not import `tools/pack` or `yate/`.

**Key implementation details**:

1. Create a `PyMarkdownApi` instance at construction time;

2. Read the rule configuration from `rules.py` based on `lang`, and call `set_boolean_property` / `set_integer_property` / `set_string_property` to configure the built-in rules;

3. If `lang == "zh"`, call `add_plugin_path` to load the custom plugin directory;

4. `scan` calls `api.scan_string(text)` and maps `scan_failures` to a list of `LintViolation`;

5. `fix` first calls `api.fix_string(text)` to obtain `fixed_file`, then `scan(fixed_file)` to obtain the remaining violations.

### 3.4 `tools/mdlint/rules.py`

```python

"""Rule profiles for the en and zh languages.



Each profile is a mapping of pymarkdown rule IDs to their configuration.

Built-in rules are configured via the pymarkdown API; custom plugins

(loaded only for ``zh``) are enabled/disabled via the same mechanism.

"""



from __future__ import annotations



from dataclasses import dataclass

from collections.abc import Mapping



@dataclass(frozen=True)

class RuleProfile:

    """A set of rule configurations for one language."""

    lang: str

    enabled_rules: frozenset[str]

    disabled_rules: frozenset[str]

    properties: dict[str, str | int | bool]



def get_profile(lang: str) -> RuleProfile:

    """Return the rule profile for *lang* ('zh' or 'en')."""



def plugin_dir() -> Path:

    """Return the path to the custom plugins directory."""

```

**en rule set** (based on pymarkdown built-in rules):

| Rule | Meaning | Enabled | Params |
|---|---|---|---|
| MD001 | heading levels increment | Yes | - |
| MD003 | consistent heading style | Yes | `style=atx` |
| MD004 | unordered list marker | Yes | `style=dash` |
| MD005 | consistent list indentation | Yes | - |
| MD007 | unordered list indentation | Yes | `indent=4` |
| MD009 | no trailing spaces | Yes | - |
| MD010 | no hard tabs | Yes | - |
| MD012 | no consecutive blank lines | Yes | `maximum=1` |
| MD013 | line-length limit | Yes | `line_length=100` |
| MD018 | ATX heading needs space after | Yes | - |
| MD019 | ATX heading no multiple spaces | Yes | - |
| MD022 | blank lines before/after headings | Yes | - |
| MD023 | headings start at line start | Yes | - |
| MD024 | no duplicate headings | Yes | `siblings_only=true` |
| MD025 | single H1 | Yes | - |
| MD026 | no trailing punctuation in headings | Yes | `punctuation=".,;:!?"` |
| MD029 | ordered list prefix | Yes | `style=one_or_ordered` |
| MD031 | blank lines around fenced code blocks | Yes | - |
| MD032 | blank lines around lists | Yes | - |
| MD034 | no bare URLs | Yes | - |
| MD035 | horizontal-rule style | Yes | `style=---` |
| MD037 | no space inside emphasis | Yes | - |
| MD038 | no space inside code | Yes | - |
| MD039 | no space inside links | Yes | - |
| MD040 | fenced code block language | Yes | - |
| MD041 | first line is a heading | Yes | - |
| MD042 | no empty links | Yes | - |
| MD046 | code-block style | Yes | `style=fenced` |
| MD047 | single trailing newline at EOF | Yes | - |
| MD048 | fence style | Yes | `style=backtick` |
| MD002 | first heading must be H1 | **No** | - |
| MD006 | UL starts left-aligned | **No** | - |
| MD033 | no inline HTML | **No** | - |
| MD036 | no emphasis as heading | **No** | - |
| MD049 | emphasis style | **No** | - |
| MD050 | strong style | **No** | - |

**zh rule set** (adjustments on top of en + custom plugins):

| Change | Description |
|---|---|
| MD013 disabled | Chinese line length should not be hard-limited (except code blocks/URLs) |
| MD026 adjusted | trailing punctuation includes Chinese punctuation `".;:!?。，；：！？"` |
| MD041 disabled | the first line of a Chinese doc is not necessarily an H1 (may be explanatory text) |
| MD013 replacement | controlled by `code_blocks` / `tables` params |
| + YM001 | CJK-Latin/digit spacing |
| + YM002 | fullwidth punctuation in Chinese context |
| + YM003 | Chinese quotation marks (""'') |
| + YM004 | no Chinese punctuation at heading end |

### 3.5 Custom plugins

Each plugin file follows the pymarkdown naming convention:

#### `plugins/ym_cjk_spacing.py` (YM001)

Detects missing spaces between CJK Unified Ideographs and ASCII letters/digits.

```

你好world  ->  violation at column 3

hello 世界  ->  violation at column 6

你好 world  ->  ok

```

Implementation: in `next_line`, use the regex `[\u4e00-\u9fff\u3400-\u4dbf][A-Za-z0-9]` and its reverse.

Exclusions: inside code fences (```-wrapped lines), inside inline code (``...``).

#### `plugins/ym_fullwidth_punct.py` (YM002)

Detects the use of halfwidth punctuation (comma, period, semicolon, colon, question mark, exclamation mark, parentheses) in a Chinese context.

Implementation: in `next_line`, detect halfwidth punctuation in the neighborhood of CJK characters.

Heuristic: if a CJK character exists on the line, then `,` `.` `;` `:` `?` `!` `(` `)` in the vicinity of CJK (within 1 character on either side) is treated as a violation.

Exclusions: code fences / inline code / URLs.

#### `plugins/ym_chinese_quotes.py` (YM003)

Detects the use of English quotation marks `"..."` / `'...'` in a Chinese context instead of `「...」` / `『...』` or `""` / `''`.

Implementation: in `next_line`, detect ASCII quotation marks in the neighborhood of CJK.

Exclusions: code fences / inline code / code blocks.

#### `plugins/ym_heading_trailing_punct.py` (YM004)

Detects whether an ATX heading line ends with Chinese punctuation (`。，；：！？、`).

Implementation: in `next_line`, match `^#{1,6}\s+.*[。，；：！？、]\s*$`.

### 3.6 CLI contract

```

python -m tools.mdlint [OPTIONS] PATH [PATH ...]



Options:

  --lang {zh,en}     Rule profile (default: en)

  --check            Scan and report violations (default mode)

  --fix              Auto-fix what is fixable, then report remaining

  --list-rules       Print enabled rules and exit

  --quiet            Suppress per-file output, only summary



Exit codes:

  0  Clean (or all fixable in --fix mode)

  1  Remaining violations after fix / scan found violations

  2  Usage error (bad args, missing files, backend failure)



stdout: violation reports (one per line: path:line:col: rule_id message)

stderr: errors and warnings

```

### 3.7 Exit-code mapping (`cli.py`)

```python

def main(argv: Sequence[str] | None = None) -> int:

    """Entry point; return process exit code."""

    # 0 = clean, 1 = violations, 2 = error

```

## 4. Concrete changes

### 4.1 Add `tools/mdlint/__init__.py`

Module docstring + `from __future__ import annotations`. No re-export.

### 4.2 Add `tools/mdlint/__main__.py`

3 lines: import + `sys.exit(main())`.

### 4.3 Add `tools/mdlint/lint.py`

- `LintViolation` dataclass (frozen=True)

- `LintEngine` class

- `_default_plugin_dir()` function (returns `Path(__file__).parent / "plugins"`)

- `_configure_api(api, profile)` internal function

### 4.4 Add `tools/mdlint/rules.py`

- `RuleProfile` dataclass

- `get_profile(lang)` function

- `plugin_dir()` function

- `_EN_PROFILE` / `_ZH_PROFILE` constants

### 4.5 Add `tools/mdlint/cli.py`

- `build_parser()` -> `argparse.ArgumentParser`

- `main(argv=None) -> int`

- `_format_violation(path, violation) -> str`

- `_run_check(engine, paths) -> int`

- `_run_fix(engine, paths) -> int`

- `_list_rules(engine) -> int`

### 4.6 Add 4 plugin files

See §3.5. Each plugin:

- inherits `RulePlugin`

- `get_details()` returns `PluginDetails(plugin_id="YMnnn", ...)`

- `starting_new_file()` empty implementation

- `next_line(context, line)` implements the detection logic

- skip code/fence lines (track internal state)

## 5. Test cases

### 5.1 `tests/test_mdlint.py`

| Case | Setup | Action | Assertion |
|---|---|---|---|
| `test_scan_clean_markdown_returns_empty` | `LintEngine("en")` | `scan("# Title\n\nBody\n")` | `result == []` |
| `test_scan_detects_md013_long_line` | `LintEngine("en")` | `scan("# Title\n" + "x" * 120 + "\n")` | `len(result) >= 1` and `result[0].rule_id == "MD013"` |
| `test_scan_detects_md047_missing_trailing_newline` | `LintEngine("en")` | `scan("# Title\n\nBody")` | violation with `rule_id == "MD047"` exists |
| `test_fix_resolves_trailing_newline` | `LintEngine("en")` | `fix("# Title\n\nBody")` | `fixed == "# Title\n\nBody\n"` and `remaining == []` |
| `test_fix_resolves_multiple_blanks` | `LintEngine("en")` | `fix("# Title\n\n\n\nBody\n")` | `"\n\n\n" not in fixed` |
| `test_zh_profile_loads_custom_plugins` | `LintEngine("zh")` | `scan("# 标题\n\n你好world\n")` | violation with `rule_id == "YM001"` exists |
| `test_zh_profile_skips_md013` | `LintEngine("zh")` | `scan("# 标题\n" + "中" * 120 + "\n")` | `result == []` (MD013 disabled in zh) |
| `test_scan_file_reads_disk` | write a violating md to tmp_path | `engine.scan_file(path)` | returns a non-empty violation list |
| `test_fix_file_writes_disk` | write a fixable md to tmp_path | `engine.fix_file(path)` | `(True, [])` and the file content is fixed |
| `test_list_rules_returns_sorted` | `LintEngine("en")` | call the `_list_rules`-related interface | rule list is non-empty and sorted by ID |
| `test_invalid_lang_raises` | - | `LintEngine("fr")` | `raise ValueError` |
| `test_cli_check_exit_1_on_violation` | write a violating md to tmp_path | `main(["--check", "--lang", "en", str(path)])` | returns 1 |
| `test_cli_check_exit_0_on_clean` | write a valid md to tmp_path | `main(["--check", "--lang", "en", str(path)])` | returns 0 |
| `test_cli_fix_exit_0_when_all_fixable` | write a fixable md to tmp_path | `main(["--fix", "--lang", "en", str(path)])` | returns 0 |
| `test_cli_list_rules_exit_0` | - | `main(["--list-rules"])` | returns 0 |

### 5.2 `tests/test_mdlint_plugins.py`

| Case | Setup | Action | Assertion |
|---|---|---|---|
| `test_ym001_detects_cjk_ascii_adjacency` | `LintEngine("zh")` | `scan("你好world\n")` | YM001 violation exists |
| `test_ym001_clean_with_space` | `LintEngine("zh")` | `scan("你好 world\n")` | no YM001 violation |
| `test_ym001_skips_code_fence` | `LintEngine("zh")` | `scan("```\n你好world\n```\n")` | no YM001 violation |
| `test_ym002_detects_halfwidth_comma_near_cjk` | `LintEngine("zh")` | `scan("你好,世界\n")` | YM002 violation exists |
| `test_ym002_clean_with_fullwidth_comma` | `LintEngine("zh")` | `scan("你好，世界\n")` | no YM002 violation |
| `test_ym003_detects_ascii_quotes_near_cjk` | `LintEngine("zh")` | `scan("他说\"你好\"\n")` | YM003 violation exists |
| `test_ym003_clean_with_chinese_quotes` | `LintEngine("zh")` | `scan("他说\u201c你好\u201d\n")` | no YM003 violation |
| `test_ym004_detects_trailing_cjk_punct` | `LintEngine("zh")` | `scan("## 标题。\n")` | YM004 violation exists |
| `test_ym004_clean_heading_no_trailing_punct` | `LintEngine("zh")` | `scan("## 标题\n")` | no YM004 violation |
| `test_en_profile_has_no_custom_plugins` | `LintEngine("en")` | `scan("你好world\n")` | no YM001 violation (en does not load custom plugins) |
| `test_plugin_dir_exists_and_contains_plugins` | - | `plugin_dir().iterdir()` | at least 4 `.py` files |
| `test_all_plugins_have_valid_id_format` | - | scan plugin files | each `plugin_id` matches `^[A-Z]{2,3}\d{3}$` |

## 6. Acceptance commands

```powershell

# 1. pyright strict, zero diagnostics

pyright --pythonplatform Windows tools/mdlint/ tests/test_mdlint.py tests/test_mdlint_plugins.py



# 2. newly added tests all green

.venv\Scripts\python.exe -m pytest tests/test_mdlint.py tests/test_mdlint_plugins.py -q



# 3. CLI smoke test

.venv\Scripts\python.exe -m tools.mdlint --list-rules

.venv\Scripts\python.exe -m tools.mdlint --check --lang en README.md

.venv\Scripts\python.exe -m tools.mdlint --check --lang zh .trae\rules\architecture-boundaries.md

```

## 7. Risks and rollback

| Risk | Mitigation |
|---|---|
| pymarkdown internal API (`RulePlugin` / `PluginDetails`) changes | pin version `<1.0`; plugins use only public base classes |
| false positives in custom plugins (CJK inside code blocks not skipped) | tests cover the code-fence skip logic |
| plugin ID format violates pymarkdown constraints | `YMnnn` format verified usable |
| rollback | simply delete the entire `tools/mdlint/` directory |

## 8. Execution results and deviation log (2026-10-20)

### 8.1 Deviation: rule configuration switched to an allowlist (original plan was "disable a few rules")

**Symptom**: The original `_configure_api` only called `disable_rule_by_identifier` for 6 rules (MD002/MD006/MD033/MD036/MD049/MD050); the remaining pymarkdown default rules (about 44) were still active, causing:

- The rule set was inconsistent with `RuleProfile.enabled_rules` — in practice the zh profile surfaced `MD028 no-blanks-blockquote` on real documents, even though MD028 never appeared in any profile;

- Performance regression: `fix` on a single 52KB document went from 2.5s to 9.2s (some default rules have super-linear implementations).

**Fix**: `_configure_api` now first calls `disable_rule_by_identifier("*")` and then enables rules one by one with `enable_rule_by_identifier(...)` (custom `YMnnn` are likewise enabled explicitly; verified working); `RuleProfile` drops the `disabled_rules` field, with un-enabled rules recorded in comments.

**Acceptance**: Added `tests/test_mdlint.py::test_zh_profile_ignores_rules_outside_the_allowlist` (the MD028 scenario must yield zero violations); `tests/test_mdlint.py` + `tests/test_mdlint_plugins.py` total 39 cases all green.

### 8.2 Deviation: single-file lint failure no longer bubbles up

**Symptom**: pymarkdown 0.9.41 threw exceptions on its own on 3 documents in the real repo (`AssertionError: Rehydrate index must match up at end of paragraph`, `BadPluginError: Plugin id 'MD031' ... critical failure`); the original CLI let the exception propagate.

**Fix**: `_run_check` / `_run_fix` wrap each file in try/except, print `error: cannot lint <path>: ...` and count it; if any file fails, `main` returns **2** (the module docstring earlier defined 2 as "usage error or lint backend failure").

**Acceptance**: Added `test_cli_backend_failure_on_one_file_exits_2`.

## 9. Incremental: directory PATH and `--parallel` (2026-10-21)

### 9.1 Requirements and semantics

- `PATH` is expanded from "files only" to **file or directory**: directories are recursively collected as `*.md` (`batch.collect_markdown`, sorted then deduplicated); if it is neither a file nor a directory → `error: not a file or directory` + exit code 2.

- `--parallel` **only takes effect when PATH contains a directory**:

  - contains a directory → all files expanded from the directory (including any explicitly given files) enter the process pool;

  - files only → print `mdlint: --parallel needs a directory PATH; running sequentially`, and run single-process in the original order (exit-code semantics unchanged).

### 9.2 Choice: process pool rather than thread pool

`pack wiki` uses `ThreadPoolExecutor` for parallelism because its unit of work is a **blocking external translation command**; whereas mdlint's unit of work is pure-Python pymarkdown parsing, which is CPU-bound, and the GIL makes a thread pool yield almost no speedup. Therefore `--parallel` uses `ProcessPoolExecutor`, shaped consistently with wiki: `BATCH_SIZE = 10` files per task (`batch.chunk`), worker count `min(cpu_count, number_of_batches)` (wiki's `cpu_count * 2` leaves headroom for I/O wait, which CPU-bound work does not need). Each worker process lazily builds and caches the engine by language; the parent passes only `(path, lang)` and collects a picklable `FileOutcome`.

Results are output in input order; the report order is independent of whether parallel execution is used; the parent builds an engine once upfront for backend validation, so a missing dependency reports a single `error: lint backend failure` rather than one per file.

### 9.3 Measured results (local machine, 100% machine load)

`.trae/documents` (293 articles / 2.32MB) `--check --auto-lang`:

| Mode | Time |
|---|---|
| single process | 76.9s |
| `--parallel` (8 workers) | 25.5s (~3×; approaches the core-count ceiling on an unloaded machine) |

### 9.4 New tests

`tests/test_mdlint_parallel.py`, 10 cases total: directory collection/sorting, `chunk`/`worker_count` boundaries, directory expansion, parallel check reporting all violations, parallel fix writing to disk, sequential fallback when no directory is given, missing path exit code 2, process-pool startup failure → 2, worker returning an error value → 2.

## 10. Incremental: error-output discipline and progress bar (2026-10-21)

### 10.1 Problem

When pymarkdown fails internally it prints a full traceback using **its own logger** (`WARNING:pymarkdown.main: ...` plus a whole stack), and the CLI also prints the exception text verbatim to stderr, producing stack noise on the terminal that contradicts the `pack wiki` discipline.

### 10.2 Handling

| Item | Implementation |
|---|---|
| Silence third-party stack traces | `tools/mdlint/lint.py` attaches a `NullHandler` to the `pymarkdown` logger at import time and sets `propagate = False`; the engine embedded in wiki benefits the same way |
| Single-line detailed error | `lint.error_message(exc)`: take the first line of the exception message, collapse whitespace, cap at 300 characters; `PyMarkdownApiException`'s first line is `Unexpected Error(AssertionError): ...`, `BadPluginError`'s first line carries the location and plugin id |
| CLI top-level guard | `cli.main` catches only at the boundary: `KeyboardInterrupt` → 130, other `Exception` → a single line `error: ...` + exit code 2; the `SystemExit` from argument parsing is not intercepted |
| Consistent for parallel workers | `batch._lint_one` uses `error_message` to populate `FileOutcome.error`; the parent prints a single line as well |
| Consistent wiki warning | the "published as-is" warning in `_lint_page_text` switches to the same function |
| Progress bar | `cli._start_progress`: start a rich `Progress` (spinner + file count + elapsed time) only when `sys.stdout.isatty()` and not `--quiet`; per-file reports go through `progress.console.print` stacked above the active region; `_run_parallel` switches to the `batch.iter_batches` generator, advancing as each batch completes in input order |

### 10.3 Acceptance

- Real corpus `--check --auto-lang --parallel .trae/documents`: output has no `WARNING:`, no `Traceback`, only `path:line:col: rule message` and a summary line.

- New tests: `test_cli_failure_reports_one_line_without_traceback`, `test_main_boundary_never_prints_a_traceback`, `test_pymarkdown_logger_is_silenced`, `test_progress_bar_is_not_drawn_without_a_tty`, plus single-line assertion for parallel-worker error values.
