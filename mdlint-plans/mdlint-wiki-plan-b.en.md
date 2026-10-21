# mdlint wiki Integration (plan_b)

**Wave**: wave-2 (depends on wave-1's plan_a + plan_c being fully accepted/verified)

## I. Inputs

- `tools.mdlint.lint.LintEngine` produced by plan_a;

- The three output paths of `tools/pack/wiki.py` (line numbers already located);

- The `Code` enum of `tools/pack/errors.py`.

## II. Exclusively Owned File List

**Modified**:

| File | Change Type | Change Size |

|---|---|---|

| `tools/pack/wiki.py` | New `_lint_page_text` function + 4 call insertion points | ~50 lines added |

| `tools/pack/errors.py` | New `Code.WIKI_LINT_FAILED` enum value | ~3 lines added |

**New tests**:

| File | Number of Cases |

|---|---|

| `tests/test_pack_wiki_lint.py` | ~8 |

**Untouched**: `tools/translate/`, `yate/`, `tools/mdlint/`, `.githooks/`, `pyproject.toml`.

## III. Lint Insertion Points in the wiki Output Chain

### 3.1 Path Overview

```mermaid

flowchart TD

    S["collect_sources()"] --> P["_prepare_pages()"]

    P -->|"zh_bytes 读源"| ZH["写中文页<br/>L1182: _write_page_bytes"]

    P -->|"en_bytes 拷贝孪生"| EN_COPY["写双语孪生英文页<br/>L1195: _write_page_bytes"]

    P -->|"plans 进入翻译"| T["_translate_pending()"]

    T -->|"主线程写盘"| EN_TRANS["写翻译英文页<br/>L1361: _write_page_text"]

    T -->|"导航页"| NAV["写 Home/Sidebar<br/>L1472-1475: _write_page_text"]



    ZH -.->|"插入 lint zh"| LZH["_lint_page_text(zh_text, 'zh')"]

    EN_COPY -.->|"插入 lint en"| LEN1["_lint_page_text(en_text, 'en')"]

    EN_TRANS -.->|"插入 lint en"| LEN2["_lint_page_text(en_text, 'en')"]

    NAV -.->|"插入 lint"| LNAV["_lint_page_text(nav_text, lang)"]

```

### 3.2 Insertion Points One by One (file:line)

#### Insertion Point 1: Chinese Page Written As-Is

**Location**: `tools/pack/wiki.py` L1180-1182

**Current state**:

```python

zh_bytes = _read_source_bytes(page.zh_source)

digest = hashlib.sha256(zh_bytes).hexdigest()

_write_page_bytes(target / page.zh_target, zh_bytes)

```

**After change**:

```python

zh_bytes = _read_source_bytes(page.zh_source)

digest = hashlib.sha256(zh_bytes).hexdigest()

zh_bytes = _lint_page_bytes(zh_bytes, "zh")

_write_page_bytes(target / page.zh_target, zh_bytes)

```

`_lint_page_bytes` is a new helper function that decodes -> fixes -> encodes internally.

#### Insertion Point 2: Bilingual Twin English Page Copied and Written

**Location**: `tools/pack/wiki.py` L1191-1195

**Current state**:

```python

try:

    en_bytes = page.en_source.read_bytes()

except OSError:

    en_bytes = None

if en_bytes is not None:

    _write_page_bytes(en_path, en_bytes)

```

**After change**:

```python

try:

    en_bytes = page.en_source.read_bytes()

except OSError:

    en_bytes = None

if en_bytes is not None:

    en_bytes = _lint_page_bytes(en_bytes, "en")

    _write_page_bytes(en_path, en_bytes)

```

#### Insertion Point 3: Translated English Page Written to Disk

**Location**: `tools/pack/wiki.py` L1361

**Current state**:

```python

_write_page_text(target / page.en_target, outcome.english)

```

**After change**:

```python

linted_english = _lint_page_text(outcome.english, "en")

_write_page_text(target / page.en_target, linted_english)

```

Here `_lint_page_text` (text version) is used because `outcome.english` is already a `str`.

#### Insertion Point 4: Navigation Page Written to Disk

**Location**: `tools/pack/wiki.py` L1472-1475

**Current state**:

```python

_write_page_text(target / "Home.md", home_zh)

_write_page_text(target / "_Sidebar.md", sidebar_zh)

_write_page_text(target / "Home.en.md", home_en)

_write_page_text(target / "_Sidebar.en.md", sidebar_en)

```

**After change**:

```python

_write_page_text(target / "Home.md", _lint_page_text(home_zh, "zh"))

_write_page_text(target / "_Sidebar.md", _lint_page_text(sidebar_zh, "zh"))

_write_page_text(target / "Home.en.md", _lint_page_text(home_en, "en"))

_write_page_text(target / "_Sidebar.en.md", _lint_page_text(sidebar_en, "en"))

```

### 3.3 New Helper Functions

Newly added in `tools/pack/wiki.py` (located after `_write_page_text`, around L224):

```python

def _lint_page_text(text: str, lang: str) -> str:

    """Run the mdlint fix pass on *text* and return the cleaned version.





    Remaining violations (not auto-fixable) are logged as warnings;

    they do not abort the wiki run.  The lint engine is created lazily

    and cached for the process lifetime (one per *lang*).

    """

    engine = _get_lint_engine(lang)

    fixed, remaining = engine.fix(text)

    if remaining:

        for v in remaining[:5]:  # cap warning noise

            errors.log.warning(

                "wiki lint: %s:%d:%d %s %s",

                "<page>", v.line, v.column, v.rule_id, v.message,

            )

    return fixed





_LINT_ENGINES: dict[str, LintEngine] = {}





def _lint_page_bytes(data: bytes, lang: str) -> bytes:

    """Decode *data* as UTF-8, lint, and re-encode."""

    text = data.decode("utf-8", errors="replace")

    fixed = _lint_page_text(text, lang)

    return fixed.encode("utf-8")





def _get_lint_engine(lang: str) -> LintEngine:

    """Return a cached :class:`LintEngine` for *lang*."""

    if lang not in _LINT_ENGINES:

        from tools.mdlint.lint import LintEngine

        _LINT_ENGINES[lang] = LintEngine(lang)

    return _LINT_ENGINES[lang]

```

### 3.4 `Code` Enum Extension

Newly added after `tools/pack/errors.py` L55:

```python

WIKI_LINT_FAILED = "WIKI-0109"

```

This code is for extreme scenarios where the lint engine itself is unavailable (import failure, plugin loading failure, etc.).

Regular lint violations (residual after fix) are only logged as warnings, not reported as errors.

### 3.5 Multi-threading Constraints

- `_get_lint_engine` is called on the main thread (the write loops of `_prepare_pages` and `_translate_pending` are both on the main thread);

- `LintEngine` instances are thread-safe (the pymarkdown API creates independent internal state on each `scan_string` / `fix_string` call);

- Worker threads (`_run_batch`) do not touch the lint engine — they only do translation, not writing to disk.

### 3.6 Manifest Digest Unaffected

- The digest is computed in `_prepare_pages` L1181 from `zh_bytes` (**the original source bytes**);

- Lint runs after L1182, modifying the written content but not the `zh_bytes` variable;

- Therefore freshness determination (comparing the digest recorded in the manifest with the source bytes on the next run) is unaffected.

## IV. Specific Changes

### 4.1 `tools/pack/errors.py`

Add a line after `WIKI_GIT_FAILED = "WIKI-0108"` in the `Code` enum:

```python

WIKI_LINT_FAILED = "WIKI-0109"

```

### 4.2 `tools/pack/wiki.py`

1. **New import** (near the top of the file, around L76):

```python

from tools.mdlint.lint import LintEngine, LintViolation

```

Note: this is a deferred import (inside `_get_lint_engine`), not at the module top.

Reason: `tools.mdlint` depends on `pymarkdownlnt` (an optional dependency), and wiki should not force its installation at import time.

1. **New helper functions** (around L224, after `_write_page_text`):

```python

_LINT_ENGINES: dict[str, LintEngine] = {}





def _lint_page_text(text: str, lang: str) -> str:

    ...





def _lint_page_bytes(data: bytes, lang: str) -> bytes:

    ...





def _get_lint_engine(lang: str) -> LintEngine:

    ...

```

1. **Insertion Point 1** (L1182): add `zh_bytes = _lint_page_bytes(zh_bytes, "zh")` before the `_write_page_bytes` call

2. **Insertion Point 2** (L1195): add `en_bytes = _lint_page_bytes(en_bytes, "en")` before `_write_page_bytes(en_path, en_bytes)`

3. **Insertion Point 3** (L1361): change `_write_page_text(target / page.en_target, outcome.english)` to

   `_write_page_text(target / page.en_target, _lint_page_text(outcome.english, "en"))`

4. **Insertion Point 4** (L1472-1475): wrap the 4 `_write_page_text` calls with `_lint_page_text`

## V. Test Cases

### 5.1 `tests/test_pack_wiki_lint.py`

| Case | Precondition | Action | Assertion |

|---|---|---|---|

| `test_zh_page_written_with_lint_fix` | repo fixture contains CJK-Latin no-space source | `wiki.run(target, None, repo_root=repo)` | CJK-Latin spacing added in the written zh page |

| `test_en_twin_page_written_with_lint_fix` | repo fixture contains en twin page with trailing spaces | `wiki.run(target, None, repo_root=repo)` | trailing spaces removed in the written en page |

| `test_translated_en_page_linted` | mock translate_cmd returns translation containing MD047 violation | `wiki.run(target, cmd, repo_root=repo)` | written en page ends with a newline |

| `test_nav_pages_linted` | normal repo | `wiki.run(target, None, repo_root=repo)` | Home.md / _Sidebar.md are valid |

| `test_lint_does_not_affect_manifest_digest` | repo containing lint-violating source | two rounds of `wiki.run` | digest in manifest is consistent (computed from source bytes) |

| `test_lint_engine_import_error_reported` | mock `tools.mdlint.lint` import failure | `wiki.run(...)` | reports `WIKI-0109` error or degrades gracefully |

| `test_lint_violations_logged_not_aborting` | source containing unfixable violations | `wiki.run(...)` | run returns 0 (not aborted), warning log contains violation info |

| `test_existing_wiki_tests_unaffected` | original fixture of test_pack_wiki.py | all original tests run | all green (lint performs zero intervention on valid Markdown) |

## VI. Acceptance Commands

```powershell

# 1. pyright strict zero diagnostics

pyright --pythonplatform Windows tools/pack/wiki.py tools/pack/errors.py tests/test_pack_wiki_lint.py



# 2. all wiki-related tests green (existing + new; -n auto depends on pytest-xdist)

.venv\Scripts\python.exe -m pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py tests/test_pack_wiki_lint.py -q -n auto



# 3. architecture tests no regression

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

## VII. Risks and Rollback

| Risk | Mitigation |

|---|---|

| lint modifies wiki output causing desync from source | source unchanged, output is the "published state"; users see the fixed version |

| lint engine import failure crashes wiki run | try/except inside `_get_lint_engine`, logs warning and returns original text on failure |

| existing wiki tests change behavior due to lint involvement | test fixtures are all valid Markdown, lint performs zero intervention |

| rollback | remove the 4 insertion points + helper functions + `WIKI-0109` enum value |

## VIII. Execution Results and Deviation Record (2026-10-20)

### 8.1 Measured: Full Lint Cost and Profile Leak Correction

- This repo's `.trae/documents` totals **293 files / 2.32MB**; running one pass of `fix` on zh files per the corrected allowlist config (see plan_a §8.1) measured **184s** (≈ 630ms/file, of which ~50ms is the fixed overhead of each pymarkdown call). Before the correction, the same batch of documents took a magnitude of 20~30 minutes due to the stacking of 44 default rules.

- Conclusion: a wiki full publish (zh pages + English twins + translated pages + navigation pages) adds about **4~6 minutes** of CPU time, which is acceptable compared to the translation stage (external LLM command, ranging from seconds to minutes per page), so **the originally planned 4 insertion points of plan_b are retained** without compromising coverage.

### 8.2 Deviation: Single-page Lint Crash Degradation (newly added)

pymarkdown throws exceptions on its own on 3 real documents (see plan_a §8.2 for details). `_lint_page_text` catches the exception at the outer layer of `engine.fix()`, logs the warning `wiki lint: <page> could not be linted (...)；published as-is` and returns the original text:

- Engine **construction** failure (missing dependency / plugin loading failure) still reports `error[WIKI-0109]` per the original plan (an environment issue);

- **Single-page** processing failure only degrades to a warning and never blocks publishing.

Acceptance: newly added `tests/test_pack_wiki_lint.py::test_lint_backend_crash_publishes_page_as_is`.

### 8.3 Deviation: Adaptation of Two Existing Tests

| Test | Problem | Handling |

|---|---|---|

| `test_pack_wiki.py::test_keyboard_interrupt_maps_to_exit_130` | did not isolate `_util.repo_root`, so running against the real repo would lint all 293 real documents (minutes-level, measured hang) | added `monkeypatch.setattr("tools._util.repo_root", lambda: repo)`, consistent with the existing writing in `test_pack_wiki_parallel.py` / `test_pack_wiki_errors.py` |

| `test_pack_wiki_parallel.py::test_interrupt_leaves_the_queued_batches_untranslated` | the 1.6s wall-clock threshold was blown out by lint's fixed overhead (25 pages × 2 API calls) (measured 2.2s) | this case concerns interrupt latency rather than lint throughput: replace `wiki._lint_page_text` inside the test with a pass-through, keeping the threshold and assertions unchanged |

### 8.4 Closing Acceptance

| Command | Result |

|---|---|

| `python -m pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py tests/test_pack_wiki_lint.py tests/test_mdlint.py tests/test_mdlint_plugins.py tests/test_githook.py -q` | all green (see closing report for details) |

| `python -m pyright --pythonplatform Windows tools/pack/wiki.py tools/pack/errors.py tools/mdlint tests/test_pack_wiki_lint.py` | 0 errors |

### 8.5 Review Fixes (code-review-expert, 2026-10-20)

| Finding | Disposition |

|---|---|

| `fix_file` writes LF as CRLF on Windows (bypassing `core.autocrlf=false`, the fixed content enters the repo as CRLF) | [lint.py](../../tools/mdlint/lint.py) changed to `write_text(..., newline="")`; added `test_fix_file_keeps_lf_line_endings` and the `b"\r" not in stored` assertion for the hook integration case |

| CLI exit code priority: any single file backend failure returns 2, swallowing other files' violations | [cli.py](../../tools/mdlint/cli.py) changed to "violations first (1), only use 2 for failure when there are no violations"; added `test_cli_violations_win_over_a_failed_file` |

| `functools.cache` sharing engine thread-safety premise not pinned | `_get_lint_engine` docstring states explicitly "all lint calls are on the main thread" |

| `plugin_dir` defined in duplicate in `rules.py` / `lint.py` | `LintEngine` switched to `rules.plugin_dir()`, removed the private copy; renamed the parameter to `custom_plugin_dir` to avoid name clash with the function |

| dead branch for `README/CHANGELOG` in `lang_for_path`, and `.trae` check precedes `.en.md` | removed the dead branch, `.en.md` check moved earlier; added `test_lang_for_path_en_suffix_wins_inside_trae` |

| known limitation (fixed in review round 2): YM001/YM002 use regex to track fences, 4-space indented fences inside lists, intermixed `~~~`, and double-backtick code spans cause false positives | extracted `tools/mdlint/fences.py` (`FenceTracker` + `mask_code_spans`), pairing close by fence char and length, matching code spans by backtick string length; the four plugins share this implementation, added 4 regression cases |

| YM004 only matches ATX headings at column 0, missing valid headings indented by 1–3 spaces | regex changed to `^ {0,3}#{1,6}\s+...`, added `test_ym004_detects_indented_atx_heading` |

| `--auto-lang` help text inconsistent with the `lang_for_path` contract (`.trae/**/*.en.md` actually goes to en) | help text supplemented with the three routing rules |

| two language lists: `_LANG_CHOICES` and `rules._VALID_LANGS` | single definition `rules.LANGS`, CLI reuses it directly |

| no test for the `--fix` backend failure branch | added `test_cli_fix_backend_failure_exits_2` |

| hook comment still points to the deleted grep filter | comment changed to `case` filter |
