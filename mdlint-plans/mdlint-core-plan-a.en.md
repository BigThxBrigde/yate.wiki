# mdlint core package + custom plugins (plan_a)

**Wave**: wave-1 (in parallel with plan_c)

## 1. Input

- pymarkdown 0.9.41 Python API (verified usable);

- custom plugin mechanism (verified: ID format `YMnnn`, class name = filename in PascalCase);

- existing tool package style (`tools/pack/cli.py`, `tools/translate/cli.py`, `tools/_util.py`).

## 2. Exclusive File List

**Added** (all under `tools/mdlint/`):

| File | Responsibility | Estimated Lines |
|---|---|---|
| `tools/mdlint/__init__.py` | Lazy package root (does not re-export) | ~15 |
| `tools/mdlint/__main__.py` | `python -m tools.mdlint` entry shim | ~10 |
| `tools/mdlint/cli.py` | argparse CLI + exit codes | ~120 |
| `tools/mdlint/lint.py` | `LintEngine` wraps pymarkdown API | ~130 |
| `tools/mdlint/rules.py` | Rule configuration (en/zh profile) | ~100 |
| `tools/mdlint/plugins/__init__.py` | Lazy package root | ~5 |
| `tools/mdlint/plugins/ym_cjk_spacing.py` | YM001: CJK-Latin spacing | ~50 |
| `tools/mdlint/plugins/ym_fullwidth_punct.py` | YM002: Chinese fullwidth punctuation | ~60 |
| `tools/mdlint/plugins/ym_chinese_quotes.py` | YM003: Chinese quotation marks | ~55 |
| `tools/mdlint/plugins/ym_heading_trailing_punct.py` | YM004: heading trailing punctuation | ~45 |

**Added tests**:

| File | Number of Cases |
|---|---|
| `tests/test_mdlint.py` | ~15 |
| `tests/test_mdlint_plugins.py` | ~12 |

**Not touched**: `yate/`, `tools/pack/`, `tools/translate/`, `.githooks/`, `pyproject.toml`.

## 3. Module Design

### 3.1 `tools/mdlint/__init__.py`

```python

"""Markdown lint tool backed by pymarkdownlnt.



The package exposes a CLI via ``python -m tools.mdlint`` and a programmatic

:class:`LintEngine` for embedding (see :mod:`tools.pack.wiki`).

"""



from __future__ import annotations

```

Lazy package root that does not re-export submodule symbols (in compliance with `architecture-boundaries.md` §3.5).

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

**Dependency direction**: `lint.py` depends only on `pymarkdown.api` + `rules.py` + `tools/_util.py` (to locate the plugin directory). Does not import `tools/pack`, `yate/`.

**Key implementation details**:

1. Create a `PyMarkdownApi` instance at construction;

2. Fetch the rule configuration from `rules.py` by `lang`, call `set_boolean_property` / `set_integer_property` / `set_string_property` to configure built-in rules;

3. If `lang == "zh"`, call `add_plugin_path` to load the custom plugin directory;

4. `scan` calls `api.scan_string(text)` and maps `scan_failures` to a `LintViolation` list;

5. `fix` first calls `api.fix_string(text)` to obtain `fixed_file`, then `scan(fixed_file)` to obtain remaining violations.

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

| Rule | Meaning | Enabled | Parameter |
|---|---|---|---|
| MD001 | Heading level increments | Yes | - |
| MD003 | Consistent heading style | Yes | `style=atx` |
| MD004 | Unordered list marker | Yes | `style=dash` |
| MD005 | Consistent list indentation | Yes | - |
| MD007 | Unordered list indentation | Yes | `indent=4` |
| MD009 | No trailing spaces | Yes | - |
| MD010 | No hard tabs | Yes | - |
| MD012 | No multiple consecutive blank lines | Yes | `maximum=1` |
| MD013 | Line length limit | Yes | `line_length=100` |
| MD018 | No space after ATX heading | Yes | - |
| MD019 | No multiple spaces in ATX heading | Yes | - |
| MD022 | Blank lines around headings | Yes | - |
| MD023 | Headings start at the beginning of the line | Yes | - |
| MD024 | No duplicate headings | Yes | `siblings_only=true` |
| MD025 | Single H1 | Yes | - |
| MD026 | No trailing punctuation in heading | Yes | `punctuation=".,;:!?"` |
| MD029 | Ordered list prefix | Yes | `style=one_or_ordered` |
| MD031 | Blank lines around fenced code blocks | Yes | - |
| MD032 | Blank lines around lists | Yes | - |
| MD034 | No bare URLs | Yes | - |
| MD035 | Horizontal rule style | Yes | `style=---` |
| MD037 | No spaces inside emphasis | Yes | - |
| MD038 | No spaces inside code | Yes | - |
| MD039 | No spaces inside links | Yes | - |
| MD040 | Fenced code block language | Yes | - |
| MD041 | First line heading | Yes | - |
| MD042 | No empty links | Yes | - |
| MD046 | Code block style | Yes | `style=fenced` |
| MD047 | Single trailing newline at file end | Yes | - |
| MD048 | Fence style | Yes | `style=backtick` |
| MD002 | First heading must be H1 | **No** | - |
| MD006 | UL start left-aligned | **No** | - |
| MD033 | No inline HTML | **No** | - |
| MD036 | No emphasis used as heading | **No** | - |
| MD049 | Emphasis style | **No** | - |
| MD050 | Strong style | **No** | - |

**zh rule set** (adjusted on top of en + custom plugins):

| Change | Description |
|---|---|
| MD013 disabled | Chinese line length should not be hard-limited (except code blocks/URLs) |
| MD026 adjusted | Trailing punctuation includes Chinese punctuation `".;:!?。，；：！？"` |
| MD041 disabled | The first line of a Chinese document is not necessarily an H1 (may be descriptive text) |
| MD013 alternative | Controlled by `code_blocks` / `tables` parameters |
| + YM001 | CJK-Latin/digit spacing |
| + YM002 | Chinese-context fullwidth punctuation |
| + YM003 | Chinese quotation marks (""'') |
| + YM004 | No Chinese punctuation at heading end |

### 3.5 Custom Plugins

Each plugin file follows the pymarkdown naming convention:

#### `plugins/ym_cjk_spacing.py` (YM001)

Detects missing spaces between CJK Unified Ideographs and ASCII letters/digits.

```

你好world  ->  violation at column 3

hello 世界  ->  violation at column 6

你好 world  ->  ok

```

Implementation: in `next_line`, use the regex `[\u4e00-\u9fff\u3400-\u4dbf][A-Za-z0-9]` and its reverse.

Exclusions: inside code fences (``` wrapped lines), inside inline code (`...`).

#### `plugins/ym_fullwidth_punct.py` (YM002)

Detects the use of halfwidth punctuation (comma, period, semicolon, colon, question mark, exclamation mark, parentheses) in Chinese context.

Implementation: in `next_line`, detect halfwidth punctuation in the vicinity of CJK characters.

Heuristic: if a CJK character exists in the line, then `,` `.` `;` `:` `?` `!` `(` `)` in the vicinity of CJK (within 1 character before/after) are treated as violations.

Exclusions: code fences / inline code / URLs.

#### `plugins/ym_chinese_quotes.py` (YM003)

Detects the use of English quotation marks `"..."` / `'...'` instead of `「...」` / `『...』` or `""` / `''` in Chinese context.

Implementation: in `next_line`, detect ASCII quotation marks in the vicinity of CJK.

Exclusions: code fences / inline code / code blocks.

#### `plugins/ym_heading_trailing_punct.py` (YM004)

Detects whether an ATX heading line ends with Chinese punctuation (`。，；：！？、`).

Implementation: in `next_line`, match `^#{1,6}\s+.*[。，；：！？、]\s*$`.

### 3.6 CLI Contract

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

### 3.7 Exit Code Mapping (`cli.py`)

```python

def main(argv: Sequence[str] | None = None) -> int:

    """Entry point; return process exit code."""

    # 0 = clean, 1 = violations, 2 = error

```

## 4. Specific Changes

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

- `next_line(context, line)` implements detection logic

- skip code/fence lines (internal state tracking)

## 5. Test Cases

### 5.1 `tests/test_mdlint.py`

| Case | Setup | Action | Assertion |
|---|---|---|---|
| `test_scan_clean_markdown_returns_empty` | `LintEngine("en")` | `scan("# Title\n\nBody\n")` | `result == []` |
| `test_scan_detects_md013_long_line` | `LintEngine("en")` | `scan("# Title\n" + "x" * 120 + "\n")` | `len(result) >= 1` and `result[0].rule_id == "MD013"` |
| `test_scan_detects_md047_missing_trailing_newline` | `LintEngine("en")` | `scan("# Title\n\nBody")` | There is a violation with `rule_id == "MD047"` |
| `test_fix_resolves_trailing_newline` | `LintEngine("en")` | `fix("# Title\n\nBody")` | `fixed == "# Title\n\nBody\n"` and `remaining == []` |
| `test_fix_resolves_multiple_blanks` | `LintEngine("en")` | `fix("# Title\n\n\n\nBody\n")` | `"\n\n\n" not in fixed` |
| `test_zh_profile_loads_custom_plugins` | `LintEngine("zh")` | `scan("# 标题\n\n你好world\n")` | There is a violation with `rule_id == "YM001"` |
| `test_zh_profile_skips_md013` | `LintEngine("zh")` | `scan("# 标题\n" + "中" * 120 + "\n")` | `result == []` (MD013 disabled in zh) |
| `test_scan_file_reads_disk` | Write a violating md to tmp_path | `engine.scan_file(path)` | Returns a non-empty violation list |
| `test_fix_file_writes_disk` | Write a fixable md to tmp_path | `engine.fix_file(path)` | `(True, [])` and the file content is fixed |
| `test_list_rules_returns_sorted` | `LintEngine("en")` | Call the `_list_rules`-related interface | The rule list is non-empty and sorted by ID |
| `test_invalid_lang_raises` | - | `LintEngine("fr")` | `raise ValueError` |
| `test_cli_check_exit_1_on_violation` | Write a violating md to tmp_path | `main(["--check", "--lang", "en", str(path)])` | Returns 1 |
| `test_cli_check_exit_0_on_clean` | Write a valid md to tmp_path | `main(["--check", "--lang", "en", str(path)])` | Returns 0 |
| `test_cli_fix_exit_0_when_all_fixable` | Write a fixable md to tmp_path | `main(["--fix", "--lang", "en", str(path)])` | Returns 0 |
| `test_cli_list_rules_exit_0` | - | `main(["--list-rules"])` | Returns 0 |

### 5.2 `tests/test_mdlint_plugins.py`

| Case | Setup | Action | Assertion |
|---|---|---|---|
| `test_ym001_detects_cjk_ascii_adjacency` | `LintEngine("zh")` | `scan("你好world\n")` | There is a YM001 violation |
| `test_ym001_clean_with_space` | `LintEngine("zh")` | `scan("你好 world\n")` | No YM001 violation |
| `test_ym001_skips_code_fence` | `LintEngine("zh")` | `scan("```\n你好world\n```\n")` | No YM001 violation |
| `test_ym002_detects_halfwidth_comma_near_cjk` | `LintEngine("zh")` | `scan("你好,世界\n")` | There is a YM002 violation |
| `test_ym002_clean_with_fullwidth_comma` | `LintEngine("zh")` | `scan("你好，世界\n")` | No YM002 violation |
| `test_ym003_detects_ascii_quotes_near_cjk` | `LintEngine("zh")` | `scan("他说\"你好\"\n")` | There is a YM003 violation |
| `test_ym003_clean_with_chinese_quotes` | `LintEngine("zh")` | `scan("他说\u201c你好\u201d\n")` | No YM003 violation |
| `test_ym004_detects_trailing_cjk_punct` | `LintEngine("zh")` | `scan("## 标题。\n")` | There is a YM004 violation |
| `test_ym004_clean_heading_no_trailing_punct` | `LintEngine("zh")` | `scan("## 标题\n")` | No YM004 violation |
| `test_en_profile_has_no_custom_plugins` | `LintEngine("en")` | `scan("你好world\n")` | No YM001 violation (en does not load custom plugins) |
| `test_plugin_dir_exists_and_contains_plugins` | - | `plugin_dir().iterdir()` | At least 4 `.py` files |
| `test_all_plugins_have_valid_id_format` | - | Scan plugin files | Each `plugin_id` matches `^[A-Z]{2,3}\d{3}$` |

## 6. Acceptance Commands

```powershell

# 1. pyright strict zero diagnostics

pyright --pythonplatform Windows tools/mdlint/ tests/test_mdlint.py tests/test_mdlint_plugins.py



# 2. all new tests green

.venv\Scripts\python.exe -m pytest tests/test_mdlint.py tests/test_mdlint_plugins.py -q



# 3. CLI smoke test

.venv\Scripts\python.exe -m tools.mdlint --list-rules

.venv\Scripts\python.exe -m tools.mdlint --check --lang en README.md

.venv\Scripts\python.exe -m tools.mdlint --check --lang zh .trae\rules\architecture-boundaries.md

```

## 7. Risks and Rollback

| Risk | Mitigation |
|---|---|
| pymarkdown internal API (`RulePlugin` / `PluginDetails`) changes | Lock version `<1.0`; plugins use only public base classes |
| Custom plugin false positives (CJK inside code blocks not skipped) | Tests cover code-fence skip logic |
| Plugin ID format violates pymarkdown constraints | `YMnnn` format verified usable |
| Rollback | Simply delete the entire `tools/mdlint/` directory |

## 8. Execution Results and Deviation Log (2026-10-20)

### 8.1 Deviation: rule configuration changed to an allowlist (original plan was "disable a few rules")

**Symptom**: the original `_configure_api` only `disable_rule_by_identifier` for 6 rules (MD002/MD006/MD033/MD036/MD049/MD050); the remaining pymarkdown default rules (~44) still took effect, causing:

- The rule set was inconsistent with `RuleProfile.enabled_rules` — in practice the zh profile surfaced `MD028 no-blanks-blockquote` on real documents, while MD028 never appeared in any profile;

- Performance regression: `fix` on a single 52KB document went from 2.5s to 9.2s (some default rules have superlinear implementations).

**Fix**: `_configure_api` now first `disable_rule_by_identifier("*")` then enables rules one by one via `enable_rule_by_identifier(...)` (custom `YMnnn` are also explicitly enabled, verified usable); `RuleProfile` dropped the `disabled_rules` field, and unenabled rules are recorded in comments.

**Acceptance**: added `tests/test_mdlint.py::test_zh_profile_ignores_rules_outside_the_allowlist` (the MD028 scenario must have zero violations); `tests/test_mdlint.py` + `tests/test_mdlint_plugins.py` all 39 cases pass.

### 8.2 Deviation: per-file lint failures no longer bubble up

**Symptom**: pymarkdown 0.9.41 threw exceptions on its own on 3 documents in the real repo (`AssertionError: Rehydrate index must match up at end of paragraph`, `BadPluginError: Plugin id 'MD031' ... critical failure`); the original CLI let the exception propagate.

**Fix**: `_run_check` / `_run_fix` wrap each file in try/except, print `error: cannot lint <path>: ...` and count; as long as any file fails, `main` returns **2** (the module docstring earlier defined 2 as "usage error or lint backend failure").

**Acceptance**: added `test_cli_backend_failure_on_one_file_exits_2`.

## 9. Incremental: directory PATH and `--parallel` (2026-10-21)

### 9.1 Requirements and Semantics

- `PATH` is extended from "files only" to **file or directory**: recursively collect `*.md` from a directory (`batch.collect_markdown`, sorted then deduplicated); if it is neither a file nor a directory → `error: not a file or directory` + exit code 2.

- `--parallel` **only takes effect when PATH contains a directory**:

  - Contains a directory → all files expanded from the directory (including explicitly given files) enter the process pool;

  - Files only → print `mdlint: --parallel needs a directory PATH; running sequentially`, execute single-process in the original order (exit code semantics unchanged).

### 9.2 Choice: process pool instead of thread pool

`pack wiki` uses `ThreadPoolExecutor` for parallelism because its work unit is a **blocking external translation command**; whereas mdlint's work unit is pure-Python pymarkdown parsing, which is CPU-bound, and the GIL makes a thread pool provide almost no speedup. Therefore `--parallel` uses `ProcessPoolExecutor`, with the same shape as wiki: `BATCH_SIZE = 10` files per task (`batch.chunk`), worker count `min(cpu_count, number_of_batches)` (wiki's `cpu_count * 2` leaves headroom for I/O waits, which CPU-bound work does not need). Inside each worker process, the engine is lazily built and cached by language; the parent process only passes `(path, lang)` and collects back `FileOutcome` (picklable).

Results are output in input order; the report order is independent of whether parallel execution is used; the parent process first constructs an engine once for backend validation, and when a dependency is missing it reports only one `error: lint backend failure` rather than one per file.

### 9.3 Measured (local machine, 100% load)

`.trae/documents` (293 docs / 2.32MB) `--check --auto-lang`:

| Mode | Time |
|---|---|
| Single process | 76.9s |
| `--parallel` (8 workers) | 25.5s (~3×; near the core-count ceiling on an unloaded machine) |

### 9.4 Added Tests

`tests/test_mdlint_parallel.py` has 10 cases in total: directory collection/sorting, `chunk`/`worker_count` boundaries, directory expansion, parallel check reporting all violations, parallel fix writing to disk, sequential fallback when no directory, missing path exit code 2, process pool startup failure → 2, worker returns error value → 2.

## 10. Incremental: Error Output Discipline and Progress Bar (2026-10-21)

### 10.1 Problem

When pymarkdown fails internally it uses **its own logger** to print a full traceback (`WARNING:pymarkdown.main: ...` plus an entire stack), and the CLI then prints the exception text verbatim to stderr, producing stack-trace noise on the terminal that contradicts the pack wiki discipline.

### 10.2 Handling

| Item | Implementation |
|---|---|
| Silence third-party stack traces | When importing `tools/mdlint/lint.py`, attach a `NullHandler` to the `pymarkdown` logger and set `propagate = False`; wiki embedding this engine benefits too |
| Single-line detailed error | `lint.error_message(exc)`: take the first line of the exception message, collapse whitespace, cap at 300 characters; `PyMarkdownApiException`'s first line is `Unexpected Error(AssertionError): ...`, `BadPluginError`'s first line includes location and plugin id |
| CLI top-level safety net | `cli.main` catches only at boundaries: `KeyboardInterrupt` → 130, other `Exception` → one line `error: ...` + exit code 2; `SystemExit` from argument parsing is not intercepted |
| Consistent parallel worker | `batch._lint_one` records `FileOutcome.error` via `error_message`, and the parent process also prints a single line |
| Consistent wiki warning | `_lint_page_text`'s "published as-is" warning uses the same function |
| Progress bar | `cli._start_progress`: only start rich `Progress` (spinner + file count + elapsed time) when `sys.stdout.isatty()` and not `--quiet`; per-file reports are printed above the active area via `progress.console.print`; `_run_parallel` switches to the `batch.iter_batches` generator, advancing as each completes in input order |

### 10.3 Acceptance

- Real corpus `--check --auto-lang --parallel .trae/documents`: output has no `WARNING:`, no `Traceback`, only `path:line:col: rule message` and a summary line.

- Added tests: `test_cli_failure_reports_one_line_without_traceback`, `test_main_boundary_never_prints_a_traceback`, `test_pymarkdown_logger_is_silenced`, `test_progress_bar_is_not_drawn_without_a_tty`, and a single-line assertion for parallel worker error values.

## 11. Incremental: Second Round of Review Fixes (2026-10-22)

This round executed `python-code-review`, then `TRAE-code-review` in the order specified by the user, fixed all findings, and then ran `pr-review`. The fix branch `fix/mdlint-review` was cut from master; the mdlint code is consistent with the final commit `d6d7865` of `feat/mdlint`, so the baseline behavior is the same.

### 11.1 Findings and Handling

| # | Level | Finding | Handling |
|---|---|---|---|
| 1 | warning | Empty/whitespace-only documents are rejected by pymarkdown with a parameter exception, and the CLI falsely reports `cannot lint` and exits 2 | `scan` / `fix` in [lint.py](../../tools/mdlint/lint.py) short-circuit and return for empty documents; added `test_scan_empty_document_is_clean`, `test_fix_empty_document_is_unchanged`, `test_cli_check_empty_file_exits_0` |
| 2 | warning | `mask_code_spans` does not recognize backslash-escaped backticks, so real body text is masked as a code span, causing YM001 to be missed | [fences.py](../../tools/mdlint/fences.py) added `_is_escaped`, skipping escaped runs for both opening and closing backtick strings; added `test_ym001_scans_past_an_escaped_backtick` |
| 3 | warning | `--quiet` also swallows the summary, which contradicts the CLI contract "only summary" | The summary in [cli.py](../../tools/mdlint/cli.py) is printed unconditionally; added `test_cli_quiet_prints_only_the_summary` |
| 4 | warning | Sequential mode outputs grouped by language, so the report order for `--auto-lang` mixed directories deviates from input order | `_run_sequential` in [cli.py](../../tools/mdlint/cli.py) lints file by file in `files` order, and `_run_check` / `_run_fix` are merged into `_lint_path`; added `test_cli_auto_lang_reports_in_input_order` |
| 5 | suggestion | When `pymarkdownlnt` is missing, the entry point throws an import traceback before the CLI error boundary | [__main__.py](../../tools/mdlint/__main__.py) defers the import and catches `ModuleNotFoundError`, prints one line and exits 2; added `test_module_entry_reports_a_missing_backend` |
| 6 | suggestion | Continuation lines of cross-line inline code spans are not masked, so YM001-YM003 may produce false positives | Recorded as a known limitation: the module docstring of [fences.py](../../tools/mdlint/fences.py) states that inline masking is line-local; the streaming `next_line` cannot reliably pair across lines, and forcibly masking would turn false positives into false negatives |

### 11.2 Acceptance Results

| Command | Result |
|---|---|
| `python -m pytest tests/test_mdlint.py tests/test_mdlint_plugins.py tests/test_mdlint_parallel.py tests/test_pack_wiki_lint.py -q -n auto` | 74 passed |
| `python -m pyright yate/ tests/ tools/` | 0 errors, 0 warnings |
| `python -m pytest tests/ -q -n auto` | All green |
| `python -m pytest tests/test_architecture.py -q` | 36 passed |
| `python -m pytest tests/ --cov=yate --cov-branch -n auto` | 91.94% (threshold 75%) |
| `python -m tools.smoke_test run --jobs 4` | 112/112 scenarios, 1354/1354 checks, exit 0 |
| `pr-review` (this round's fix diff) | APPROVE, no blocker / major |
