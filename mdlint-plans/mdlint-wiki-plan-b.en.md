# mdlint wiki integration (plan_b)

**Wave**: wave-2 (depends on wave-1's plan_a + plan_c all passing acceptance)

## I. Inputs

- `tools.mdlint.lint.LintEngine` produced by plan_a;

- the three output paths of `tools/pack/wiki.py` (line numbers located);

- the `Code` enum of `tools/pack/errors.py`.

## II. Exclusive file list

**Modified**:

| File | Change type | Change volume |
|---|---|---|
| `tools/pack/wiki.py` | add `_lint_page_text` function + 4 call insertions | ~50 lines added |
| `tools/pack/errors.py` | add `Code.WIKI_LINT_FAILED` enum value | ~3 lines added |

**New tests**:

| File | Case count |
|---|---|
| `tests/test_pack_wiki_lint.py` | ~8 |

**Not touched**: `tools/translate/`, `yate/`, `tools/mdlint/`, `.githooks/`, `pyproject.toml`.

## III. lint insertion points in the wiki output chain

### 3.1 Path overview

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

### 3.2 Insertion points one by one (file:line)

#### Insertion point 1: original Chinese page written to disk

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

`_lint_page_bytes` is a new helper function that internally decodes -> fixes -> encodes.

#### Insertion point 2: bilingual twin English page copy written to disk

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

#### Insertion point 3: translated English page written to disk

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

#### Insertion point 4: navigation page written to disk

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

### 3.3 New helper functions

Add in `tools/pack/wiki.py` (after `_write_page_text`, around L224):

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








def _lint_page_bytes(data: bytes, lang: str) -> bytes:

    """Decode *data* as UTF-8, lint, and re-encode."""

    text = data.decode("utf-8", errors="replace")

    fixed = _lint_page_text(text, lang)

    return fixed.encode("utf-8")








_LINT_ENGINES: dict[str, LintEngine] = {}








def _get_lint_engine(lang: str) -> LintEngine:

    """Return a cached :class:`LintEngine` for *lang*."""

    if lang not in _LINT_ENGINES:

        from tools.mdlint.lint import LintEngine

        _LINT_ENGINES[lang] = LintEngine(lang)

    return _LINT_ENGINES[lang]

```

### 3.4 `Code` enum extension

Add after `tools/pack/errors.py` L55:

```python

WIKI_LINT_FAILED = "WIKI-0109"

```

This code is used for the extreme scenario where the lint engine itself is unavailable (import failure, plugin loading failure, etc.).

Normal lint violations (still remaining after fix) are only logged as warnings, not reported as errors.

### 3.5 Multi-thread constraints

- `_get_lint_engine` is called on the main thread (the write loops of `_prepare_pages` and `_translate_pending` are both on the main thread);

- `LintEngine` instances are thread-safe (the pymarkdown API creates independent internal state on each `scan_string` / `fix_string` call);

- worker threads (`_run_batch`) do not touch the lint engine — they only translate, they do not write to disk.

### 3.6 manifest digest unaffected

- the digest is computed at `_prepare_pages` L1181 from `zh_bytes` (**original source bytes**);

- lint runs after L1182, modifying the written content but not the `zh_bytes` variable;

- therefore the freshness check (the next run compares the digest recorded in the manifest against the source bytes) is unaffected.

## IV. Specific modifications

### 4.1 `tools/pack/errors.py`

Add a line after `WIKI_GIT_FAILED = "WIKI-0108"` in the `Code` enum:

```python

WIKI_LINT_FAILED = "WIKI-0109"

```

### 4.2 `tools/pack/wiki.py`

1. **Add import** (top of file, around L76):

```python

from tools.mdlint.lint import LintEngine, LintViolation

```

Note: this is a deferred import (inside `_get_lint_engine`), not at the module top.

Reason: `tools.mdlint` depends on `pymarkdownlnt` (an optional dependency); the wiki should not force its installation at import time.

1. **Add helper functions** (around L224, after `_write_page_text`):

```python

_LINT_ENGINES: dict[str, LintEngine] = {}








def _lint_page_text(text: str, lang: str) -> str:

    ...








def _lint_page_bytes(data: bytes, lang: str) -> bytes:

    ...








def _get_lint_engine(lang: str) -> LintEngine:

    ...

```

1. **Insertion point 1** (L1182): add `zh_bytes = _lint_page_bytes(zh_bytes, "zh")` before the `_write_page_bytes` call

2. **Insertion point 2** (L1195): add `en_bytes = _lint_page_bytes(en_bytes, "en")` before `_write_page_bytes(en_path, en_bytes)`

3. **Insertion point 3** (L1361): change `_write_page_text(target / page.en_target, outcome.english)` to `_write_page_text(target / page.en_target, _lint_page_text(outcome.english, "en"))`

4. **Insertion point 4** (L1472-1475): wrap the 4 `_write_page_text` calls with `_lint_page_text`

## V. Test cases

### 5.1 `tests/test_pack_wiki_lint.py`

| Case | Precondition | Action | Assertion |
|---|---|---|---|
| `test_zh_page_written_with_lint_fix` | repo fixture contains CJK-Latin source without spaces | `wiki.run(target, None, repo_root=repo)` | CJK-Latin in the written zh page has spaces added |
| `test_en_twin_page_written_with_lint_fix` | repo fixture contains an en twin page with trailing spaces | `wiki.run(target, None, repo_root=repo)` | trailing spaces cleared in the written en page |
| `test_translated_en_page_linted` | mock translate_cmd returns a translation with an MD047 violation | `wiki.run(target, cmd, repo_root=repo)` | the written en page ends with a newline |
| `test_nav_pages_linted` | normal repo | `wiki.run(target, None, repo_root=repo)` | Home.md / _Sidebar.md are valid |
| `test_lint_does_not_affect_manifest_digest` | repo containing a source with lint violations | two runs of `wiki.run` | the digest in the manifest is consistent (computed from source bytes) |
| `test_lint_engine_import_error_reported` | mock `tools.mdlint.lint` import failure | `wiki.run(...)` | reports `WIKI-0109` error or degrades gracefully |
| `test_lint_violations_logged_not_aborting` | source containing unfixable violations | `wiki.run(...)` | run returns 0 (does not abort), warning log contains violation info |
| `test_existing_wiki_tests_unaffected` | the original test_pack_wiki.py fixture | all original tests run | all green (lint makes zero changes to valid Markdown) |

## VI. Acceptance commands

```powershell

# 1. pyright strict zero diagnostics

pyright --pythonplatform Windows tools/pack/wiki.py tools/pack/errors.py tests/test_pack_wiki_lint.py



# 2. wiki-related tests all green (existing + new; -n auto depends on pytest-xdist)

.venv\Scripts\python.exe -m pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py tests/test_pack_wiki_lint.py -q -n auto



# 3. architecture tests no regression

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

## VII. Risks and rollback

| Risk | Mitigation |
|---|---|
| lint modifies wiki output, causing desync from source | source is unchanged; output is the "published state"; users see the fixed version |
| lint engine import failure crashes the wiki run | try/except inside `_get_lint_engine`; on failure logs a warning and returns the original text |
| existing wiki tests change behavior due to lint intervention | test fixtures are all valid Markdown, lint makes zero changes |
| Rollback | remove the 4 insertion points + helper functions + the `WIKI-0109` enum value |

## VIII. Execution results and deviation log (2026-10-20)

### 8.1 Measured: full lint cost and profile leak fix

- This repo's `.trae/documents` totals **293 pages / 2.32MB**; running `fix` over the zh files with the corrected allowlist config (see plan_a §8.1) measured **184s** (≈ 630ms/page, of which about 50ms is the fixed overhead of each pymarkdown call). Before the fix, the same batch of documents, due to the stacking of 44 default rules, took on the order of 20~30 minutes.

- Conclusion: a full wiki publish (zh pages + English twins + translated pages + navigation pages) adds about **4~6 minutes** of CPU time, acceptable compared to the translation stage (external LLM command, seconds to minutes per page), so **the 4 insertion points originally planned in plan_b are retained**, with no compromise on coverage.

### 8.2 Deviation: single-page lint crash degradation (added)

pymarkdown throws exceptions on 3 real documents by itself (see plan_a §8.2). `_lint_page_text` catches the exception outside `engine.fix()`, logs a `wiki lint: <page> could not be linted (...)；published as-is` warning and returns the original text:

- engine **construction** failure (missing dependency / plugin load failure) still reports `error[WIKI-0109]` per the original plan (environment issue);

- **single-page** processing failure only degrades to a warning, never blocking publication.

Acceptance: added `tests/test_pack_wiki_lint.py::test_lint_backend_crash_publishes_page_as_is`.

### 8.3 Deviation: adaptation of two existing tests

| Test | Problem | Handling |
|---|---|---|
| `test_pack_wiki.py::test_keyboard_interrupt_maps_to_exit_130` | did not isolate `_util.repo_root`, so running against the real repo would lint 293 real documents (minutes, actually hung) | added `monkeypatch.setattr("tools._util.repo_root", lambda: repo)`, consistent with the existing style in `test_pack_wiki_parallel.py` / `test_pack_wiki_errors.py` |
| `test_pack_wiki_parallel.py::test_interrupt_leaves_the_queued_batches_untranslated` | the 1.6s wall-clock threshold was blown by lint's fixed overhead (25 pages × 2 API calls) (measured 2.2s) | this case concerns interrupt latency, not lint throughput: inside the test, replace `wiki._lint_page_text` with a passthrough; threshold and assertions unchanged |

### 8.4 Final acceptance

| Command | Result |
|---|---|
| `python -m pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py tests/test_pack_wiki_lint.py tests/test_mdlint.py tests/test_mdlint_plugins.py tests/test_githook.py -q` | all green (see final report for details) |
| `python -m pyright --pythonplatform Windows tools/pack/wiki.py tools/pack/errors.py tools/mdlint tests/test_pack_wiki_lint.py` | 0 errors |

### 8.5 Review fixes (code-review-expert, 2026-10-20)

| Finding | Handling |
|---|---|
| `fix_file` writes LF as CRLF on Windows (bypassing `core.autocrlf=false`, committing the fix content as CRLF) | [lint.py](../../tools/mdlint/lint.py) changed to `write_text(..., newline="")`; added `test_fix_file_keeps_lf_line_endings` and a `b"\r" not in stored` assertion to the hook integration case |
| CLI exit-code priority: any single file's backend failure returns 2, swallowing other files' violations | [cli.py](../../tools/mdlint/cli.py) changed to "violations first (1), use 2 for failure only when no violations"; added `test_cli_violations_win_over_a_failed_file` |
| the thread-safety premise of `functools.cache` sharing the engine was not pinned down | `_get_lint_engine` docstring explicitly states "all lint calls happen on the main thread" |
| `plugin_dir` defined twice in `rules.py` / `lint.py` | `LintEngine` now uses `rules.plugin_dir()` and the private copy is removed; the parameter is renamed to `custom_plugin_dir` to avoid clashing with the function name |
| the `README/CHANGELOG` branch in `lang_for_path` is dead code, and the `.trae` check precedes `.en.md` | removed the dead branch, `.en.md` is checked earlier; added `test_lang_for_path_en_suffix_wins_inside_trae` |
| known limitation (fixed in review round 2): YM001/YM002 track fences with regex, misreporting 4-space indented fences inside lists, interleaved `~~~`, and double-backtick code spans | extracted `tools/mdlint/fences.py` (`FenceTracker` + `mask_code_spans`), pairing/closing by fence character and length, matching code spans by backtick-string length; the four plugins share this implementation, added 4 regression cases |
| YM004 only matches ATX headings at column 0, missing valid headings indented by 1–3 spaces | regex changed to `^ {0,3}#{1,6}\s+...`, added `test_ym004_detects_indented_atx_heading` |
| the `--auto-lang` help text contradicts the `lang_for_path` contract (`.trae/**/*.en.md` actually uses en) | help text supplemented with the three routing rules |
| two language lists `_LANG_CHOICES` and `rules._VALID_LANGS` | `rules.LANGS` defined at a single point, directly reused by the CLI |
| the `--fix` backend-failure branch has no test | added `test_cli_fix_backend_failure_exits_2` |
| hook comment still points to the removed grep filter | comment changed to `case` filtering |

## IX. Incremental: full wiki lint parallelization (2026-10-27)

### 9.1 Requirements

The lint stage of `python -m tools.pack wiki --translate-cmd ... --push` was originally **per-page serial** (`_prepare_pages` calls `_lint_page_bytes` immediately after reading each page from disk, and translation results are also linted page by page in the `as_completed` loop). The full run measured about 660s, disproportionate to the parallelized mdlint CLI (plan_a §9), so the requirement is to reuse the same process pool for parallel fix within the wiki.

### 9.2 Approach: two phases + pooled fix

| Item | Implementation |
|---|---|
| Pool API | `tools/mdlint/batch.py` adds `TextOutcome` / `fix_texts` (takes `(lang, text)`, returns results in **input order**), sharing `_engine`'s lazy cache and worker-count strategy with `iter_batches` |
| Task granularity | `TEXT_BATCH_SIZE = 1` ("longest processing time" scheduling), because pymarkdown's `fix` is **super-linear** per page (measured 67s for a 78 KiB manual, tens of ms for small pages), so coarse granularity would bundle several large pages into the same task |
| Scheduling | parent process dispatches in descending text-length order, then restores order by original index after collection |
| wiki read phase | `_prepare_pages` changed to two phases: first read all sources + collect lint requests, then fix in parallel in one go, then write to disk uniformly; `_PagePlan` and manifest semantics unchanged |
| wiki translate phase | `_publish_translations` does one parallel fix + write for all landed pages after the translation pool drains (previously per-page lint, equivalent but not parallelizable); the interrupt branch publishes already-landed pages first, then raises, to avoid losing completed translated pages on Ctrl+C |
| Small batches | dual thresholds: page count `PARALLEL_LINT_MIN_TEXTS = 2 * BATCH_SIZE` (20) and text volume `PARALLEL_LINT_MIN_CHARS = 128 KiB`. Pool startup is about 0.5s (spawn + backend import), single page about 75ms, so small repos still use in-process `_lint_page_text`; but `fix` is super-linear per page (67s for a 78 KiB manual), so a few large documents already cross the text threshold for parallelization |
| Failure semantics | fully reused from the serial path: engine construction failure → `error[WIKI-0109]`; single-page lint crash → `published as-is` warning; remaining violations → at most 5 warnings per page. Worker-side exceptions collapse into a `TextOutcome.error` value, not crashing the pool |

Rejected approaches: ① thread pool — pymarkdown is pure-Python CPU-bound, no speedup under the GIL; ② one pool per page — startup cost exceeds single-page lint; ③ parallelize only the translation phase — Chinese pages are already fully linted in `_prepare_pages`, which is where the real time goes.

### 9.3 Measured (8 logical cores local machine, 454 text documents corpus)

| Mode | Time |
|---|---|
| Serial (extrapolated from 35 stratified samples by page length) | ≈660s |
| Pooled (`TEXT_BATCH_SIZE = 4`, no LPT) | 330s |
| Pooled (LPT, one task per page) | **252s** (≈2.6×; limited by the 67s per-page floor and physical core count) |

Conclusion: the lint stage of a full wiki publish dropped from "about 11 minutes" to "about 4 minutes"; the super-linear overhead of a single huge document is the remaining floor, a pymarkdown characteristic itself, out of scope for this round.

### 9.4 Test adaptation and additions

| Case | Handling |
|---|---|
| `test_pack_wiki_parallel.py::test_interrupt_leaves_the_queued_batches_untranslated` | this case only cares about interrupt latency; 25 pages would trigger pooled lint (about +1s), so changed to replace `tools.mdlint.batch.fix_texts` with a passthrough (previously it replaced `wiki._lint_page_text`) |
| `test_pack_wiki_lint.py::test_bulk_lint_runs_through_the_process_pool` | added: widen the repo past the threshold, assert requests actually enter the pool and the pool's fix results are written to disk |
| `test_pack_wiki_lint.py::test_pool_lint_failure_publishes_page_as_is` | added: when a worker errors (`TextOutcome.error`), the single page is published as-is + one warning |

`test_lint_backend_crash_publishes_page_as_is` still covers the serial path (fixture 4 pages < threshold).

### 9.5 Final acceptance

| Command | Result |
|---|---|
| `python -m pyright yate/ tests/ tools/` | 0 errors |
| `python -m pytest tests/test_pack_wiki_lint.py tests/test_pack_wiki_parallel.py tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_mdlint.py tests/test_mdlint_parallel.py tests/test_mdlint_plugins.py tests/test_architecture.py -q` | all green (1 skip is a pre-existing case) |

### 9.6 Review fixes (2026-10-27, pr-review pre-review)

| Severity | Finding | Handling |
|---|---|---|
| MAJOR | translated pages changed to unified write after pool drain, so Ctrl+C would discard this round's completed translated pages | the interrupt branch first calls `_publish_translations(landed, target)` (best-effort, failure only logged as warning) then `raise outcome.error`; added `test_interrupt_publishes_the_pages_that_already_landed` |
| MAJOR | the parallelization threshold only looked at page count, so a few large documents stayed serial (67s per page → minutes) | added text threshold `PARALLEL_LINT_MIN_CHARS = 128 KiB` (serial only when **both** page count and text volume are below the floor); added `test_text_size_floor_lints_in_the_pool_below_the_count_floor` |
| MAJOR | `fix_texts` used `with ProcessPoolExecutor(...)`, so Ctrl+C during lint waits for the queue to drain (minutes) | changed to an explicit `shutdown(wait=False, cancel_futures=True)` in the `except BaseException` branch (same shape as translation pool R-15); added `test_fix_texts_cancels_queued_work_when_the_pool_fails` |
| MINOR | `translated = 0` / `digests = {}` in `_translate_pending` are dead initializations | removed (return value is assigned only once inside `try`) |
| MINOR | `_landed_pages` returns a `(page, digest, english)` positional tuple | changed to the frozen dataclass `_LandedPage` |
| MINOR | this file had typos in §8.5 case names, `_PagedPlan` typo, and residual duplicate table rows at the end | corrected |

Residual trade-off: publishing on interrupt still runs one lint pass, so after Ctrl+C you may wait up to "one lint pass of the landed pages" (full-run ceiling about 4 minutes). This is to preserve the quality line "published pages are always linted" — if interrupt skipped lint and wrote directly, the manifest would not record these pages, and the next run would keep them as adopted (`FRESH`), silently leaving un-linted content in the pushed wiki. The console prints `publishing N finished page(s) before the interrupt propagates` first to explain this wait.

### 9.7 Incremental: progress display, interrupt silence, pool injection (2026-10-28)

Three user requirements (with a screenshot of subprocess stack printing after Ctrl+C):

1. **lint within the wiki needs a progress bar and info output consistent with the standalone CLI**. Added `_LintBar` (rich `Progress`, with the same column layout as the standalone CLI: Spinner/description/Bar/percentage/elapsed; TTY gating matches the standalone CLI, non-TTY only emits a summary line), the serial path calls `step()` per page, and the pool path replays the real completion count via the `progress` callback of `fix_texts`; each lint round ends with a line `wiki lint: N page(s) in X.Xs`. Salvage publishing (interrupt recovery) passes `show_bar=False` — the translation bar is still on that console, and two live Progress bars would conflict; the tail publishing is moved after `finally`, so the lint bar and translation bar exclusively own the console in turn.

2. **Ctrl+C must not print error stack traces**. Three sources of noise and their handling:

   - each subprocess worker prints its own `KeyboardInterrupt` stack (Windows sends CTRL_C_EVENT to the whole process group) → `tools.mdlint.batch.worker_initializer()` (`ProcessPoolExecutor(initializer=...)`, with `signal.signal(SIGINT, SIG_IGN)` inside the worker): the worker ignores the signal and finishes the current task, and the parent process owns the interrupt semantics;

   - queued tasks draining → the `except BaseException` branch of `fix_texts` with `cancel_futures=True` (already in 9.6);

   - `Exception ignored on threading shutdown` at exit → disappears once the pool is cleanly closed.

   Measured (smoke script: create 40 large documents in TEMP, run wiki with the real CLI, then 8s later `GenerateConsoleCtrlEvent(0, 0)` broadcasts to the whole group): output was only `tools.pack: interrupted`, exit 130, no Traceback / SpawnProcess stack / threading noise. Note on script details: a child process created with `CREATE_NEW_PROCESS_GROUP` disables Ctrl+C by default, so the smoke test needs `SetConsoleCtrlHandler(None, False)` to restore the real foreground scenario.

3. **the lint tool exposes a thread-pool (actually process-pool) API**: `fix_texts(items, *, pool=None, progress=None)` — `pool=None` creates and closes its own (standalone CLI and one-shot calls); an injected pool belongs to its owner, and `fix_texts` only cancels this round's pending work and never shuts down. The wiki side adds `_LintPool` (lazy `ensure()`: the `ProcessPoolExecutor` object is created without spawning, so serial small runs cost nothing; `shutdown(wait=False, cancel_futures=True)`), and `run()` creates one instance spanning all lint phases of rebuild / salvage / publish, with unified teardown in `try/finally`. The `submit` phase is also covered by `except BaseException` protection (so interrupting during submit does not leak already-submitted futures).

Tests: `test_fix_texts_pool_ownership_contract` (injected pool not closed / self-created pool closed), `test_progress_reports_each_landed_document` (callback reaches `(total, total)` per document), `test_worker_initializer_ignores_sigint`, `test_one_lint_pool_serves_the_whole_run` (rebuild and publish phases receive the same pool object), `test_main_thread_interrupt_salvages_the_landed_pages` (Ctrl+C received directly on the main thread also salvages landed pages); the three existing fakes (`recording` / `failing` / `passthrough_fix`) had their signatures extended with the `pool` / `progress` parameters. `wiki.py` was re-reviewed at 2149 lines (`splitlines()` basis), the exemption is maintained.
