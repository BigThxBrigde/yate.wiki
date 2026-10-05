# pack wiki Tool Enhancement Plan (issue IKJPEK)


> Branch: `enh/pack-wiki-parallel` (worktree: sibling directory `../yate-pack-wiki`)

> Issue: <https://gitee.com/jermaine/yate/issues/IKJPEK> (ENHANCE - PACK WIKI TOOL enhancement)

> Status: **Execution complete** (waves 1-8 all done; review found no blocker/major left)



## 1. Goals and Non-Goals



### Goals



1. **Unified exception output**: No error prints a traceback to the terminal; instead emit

   `error[<CODE>]: <message>` (stderr) + optional `hint:` line; the traceback only goes to

   the debug channel (shown only with `--debug`, always written via logging).

2. **Parallel translation**:

   - Split pages to be translated into a task pool, **at most 10 documents per batch**;

   - Use a thread pool to pull tasks from the pool for execution (the bottleneck is the external
     translation subprocess, so threads suffice and `translate_via_cmd` has no process-level
     shared state);

   - Concurrency cap **CPU cores × 2** (`--jobs` can lower it; the upper bound is hard-clamped);

   - Report queued / running / succeeded / failed status and overall progress in real time.

3. Also fix a real defect reproduced by the issue: `wiki.py:618` reads `zh_source` without
   protection, so if the source file disappears after collection it raises a bare
   `FileNotFoundError` (the stack in the issue).



### Non-Goals



- Do not change the I/O protocol of `translate_via_cmd` (stdin Chinese → stdout English) or its
  900s timeout semantics (explicitly listed as non-goals in the prior
  `wiki-translate-progress-plan.md`).

- Do not change the trust model of `translate-cmd` passed as a shell parameter (`shell=True`
  is retained).

- Do not introduce new third-party dependencies into `tools/` (`rich` is already a transitive
  dependency of textual and is already used by `wiki.py`; concurrency uses stdlib
  `concurrent.futures`).

- Do not use a process pool (see §3 for the rejection rationale).



## 2. Fact Baseline (verified, with file:line)



| Fact | Location |
|---|---|
| CLI only catches `WikiError`; everything else prints a bare traceback | `tools/pack/cli.py:183-185`、`:196-207` |
| Error output has no error code; three styles of prefix (`tools.pack:` / `wiki:` / `wiki-translate:`) | `cli.py:147,160,184`；`wiki.py:315,379,383` |
| `zh_source` read without protection → `FileNotFoundError` in the issue | `wiki.py:618`；pre-scan likewise unprotected `wiki.py:411` |
| `_assert_unique` raises a bare `ValueError` | `wiki.py:206-215` |
| `run_git` not in PATH → bare `FileNotFoundError` (no fallback) | `wiki.py:269-280` |
| Translation is serial: single `for page in pages` + blocking `translate_via_cmd` | `wiki.py:617`、`:665-667` |
| Progress bar: single overall task, rich `Progress` with manual `start()`/`stop()` | `wiki.py:603-614`、`:660-662`、`:681,686`、`:687-689` |
| Failed permanent line format `[k/N] <page> failed (X.Xs)` (relied on by test assertions) | `wiki.py:672-676`；`tests/test_pack_wiki.py:586-609` |
| **Zero** pooled-concurrency precedent in the whole repo (`concurrent.futures` / `ThreadPoolExecutor` 0 hits) | repo-wide search |
| `tools/translate` is a package (`tools/translate/cli.py` + `runner.py`), not a single file | `tools/translate/__init__.py` |
| pyright strict, zero-diagnostic gate, includes `tools` | `pyproject.toml:100-107` |
| Existing tests assert target conflict with `pytest.raises(ValueError)` | `tests/test_pack_wiki.py:67-70` |



## 3. Option Selection



### 3.1 Exception Output (requirement A)



**Chosen**: new module `tools/pack/errors.py` + single-point fallback at the CLI layer.



- `@dataclass`-free `class Code(StrEnum)`: a stable error-code enum (`WIKI_*` / `ICON_*` /
  `ROSTERS_*`), whose values are exactly the codes printed in the terminal, e.g.
  `WIKI_ZH_SOURCE_MISSING = "WIKI-0101"`.

- `class PackError(RuntimeError)`: carries `code` + optional `hint`; `str(exc)` is the
  human-readable message; `wiki.WikiError` becomes a subclass of `PackError` (name preserved,
  so existing references and `except wiki.WikiError` all keep working).

- CLI layer: `except PackError` → `error[CODE]: msg` + `hint:`; the fallback
  `except Exception` (`# noqa: BLE001`, the only allowed broad catch, and it must log) →
  `error[PKG-0001]`. With `--debug` it additionally prints the traceback, and the traceback is
  always recorded via module-level `logging` (`logging.getLogger("yate.pack")`, DEBUG level,
  blocked by `lastResort` threshold when there is no handler, and never reaches the terminal).

- The library layer no longer `print`s bare error lines: the failure points involved are
  changed to raise `PackError` (zh/en read-write, manifest read-write, git missing, target
  conflict); **a failed translation page still degrades to `None` without raising** (preserving
  the behavior that a single page failure does not interrupt the whole run), but the message
  carries an error code.



**Rejected alternatives**:



| Alternative | Rejection reason |
|---|---|
| Reuse `yate.logs.tracing` | `tools/` currently has 0 logging usages, and tracing is bound to the yate app lifecycle and file handlers; coupling a dev tool to it is not worth it; stdlib `logging` + `--debug` already satisfies the issue |
| Only add `except Exception` fallback in `main()`, no code table | The issue explicitly requires "the corresponding **error code** and error message"; without a code table users cannot search or document it |
| Let exceptions `sys.exit` directly from the library layer | Explicitly forbidden by the `wiki.py:101-108` docstring; tests call `wiki.run()` directly and depend on the return code |
| Treat `zh_source` missing as "skip this page" | `prune_orphan_pages` prunes based on this round's collection result; silently skipping would cascade-delete en pages / leave an inconsistent state; aborting is safer |



### 3.2 Parallel Translation (requirement B)



**Chosen**: thread pool + explicit batching + main-thread merge.



```

prepare(serial, existing logic unchanged)

  → produce _TranslationTask list (each batch ≤ BATCH_SIZE=10 pages)

  → ThreadPoolExecutor(max_workers=resolve_jobs(jobs)) submits batch tasks

  → main thread consumes via as_completed: write en page / record manifest / update progress / collect exceptions

```



- `BATCH_SIZE: Final[int] = 10` (hard requirement of the issue, directly a constant + unit-test assertion).

- `resolve_jobs(jobs: int | None, *, cpu_count: int | None = None) -> int`:
  `None` → `cpu_count * 2`; an explicit value is clamped to `[1, cpu_count*2]`, and a one-time
  notice is printed when exceeded. **The hard concurrency cap = CPU×2 is guaranteed at this
  single point.**

- A worker only does "pure translation": `translate_via_cmd(text, cmd) -> str | None`,
  returning `None` means failure; **a `BaseException` (including `KeyboardInterrupt`) must be
  brought back to the main thread as a value and re-raised there**, otherwise the Future hangs
  forever and `Ctrl+C` cannot map to 130.

- Progress: still uses rich `Progress` (single overall task, total=pending page count),
  `description` is updated in real time to `running N · queued M · <page name running…>`,
  and the failed permanent line keeps `[k/N] <page> failed (X.Xs)` (not breaking existing assertions).

- Batch results are decoupled from page order: completion order does not affect the manifest
  (each page has its own independent key), nor the pruning set (still based on this round's
  collected `pages`).



**Rejected alternatives**:



| Alternative | Rejection reason |
|---|---|
| `ProcessPoolExecutor` | Translation is an external CLI subprocess; a process pool only adds Windows spawn/re-serialization overhead; and it would require passing `WikiPage`/callbacks across processes, with complexity that buys no benefit |
| asyncio + `to_thread` | Equivalent to `concurrent.futures`, but this scenario is purely blocking IO and needs no event loop |
| One Future per page (no batching) | The issue explicitly says "each task contains at most 10 documents"; and one Future per page would make the progress/status lines explode with noise |
| Let `--jobs` be unlimited (user can set any value) | Violates the issue's hard constraint of "at most CPU×2" |
| Print permanent lines on success too (149 pages flooding) | Terminal readability regresses; success status is conveyed by the progress line + summary line |



## 4. Interface Contract (the sole basis for sub-agent task briefs)



### 4.1 `tools/pack/errors.py` (new)



```python

class Code(StrEnum):

    """稳定错误码（终端输出与文档共用同一取值）。"""

    UNEXPECTED = "PKG-0001"

    GIT_MISSING = "PKG-0002"

    WIKI_TARGET_COLLISION = "WIKI-0101"

    WIKI_ZH_SOURCE_MISSING = "WIKI-0102"

    WIKI_SOURCE_UNREADABLE = "WIKI-0103"

    WIKI_MANIFEST_READ = "WIKI-0104"

    WIKI_MANIFEST_WRITE = "WIKI-0105"

    WIKI_PAGE_WRITE = "WIKI-0106"

    WIKI_TRANSLATE_FAILED = "WIKI-0201"

    WIKI_TRANSLATE_TIMEOUT = "WIKI-0202"

    WIKI_PRUNE_FAILED = "WIKI-0107"

    ICON_BUILD = "ICON-0301"

    ROSTERS_RENDER = "ROSTERS-0302"



class PackError(RuntimeError):

    def __init__(self, code: Code, message: str, *, hint: str | None = None) -> None: ...



def report(exc: BaseException, *, debug: bool = False) -> None:

    """把异常渲染成 ``error[CODE]: message``（+ hint）到 stderr，并记日志。"""

```



- `log = logging.getLogger("yate.pack")` at module level; inside `report()`
  `log.debug("unhandled", exc_info=exc)`; when `debug=True` it additionally
  `traceback.print_exception` to stderr.

- `PackError.__str__` is the message (without the code; the code is rendered uniformly by `report()`).



### 4.2 `tools/pack/wiki.py` (modified)



- `class WikiError(PackError)`, default `code=Code.WIKI_SOURCE_UNREADABLE`?
  → No: existing `raise WikiError(f"manifest read error: ...")` positional-argument form must
  stay compatible. Decision: `WikiError(message, *, code=..., hint=...)`? Unified as
  `WikiError(message: str, *, code: Code = Code.WIKI_SOURCE_UNREADABLE,
  hint: str | None = None)`, `str(exc)` = message. Call sites pass code explicitly.

- `_assert_unique` raises `WikiError(..., code=Code.WIKI_TARGET_COLLISION)`.

- New additions:

  - `BATCH_SIZE: Final[int] = 10`

  - `def cpu_count() -> int`

  - `def resolve_jobs(jobs: int | None, *, cpu_count: int | None = None) -> int`

  - `def chunk_pages(items: Sequence[_T], size: int = BATCH_SIZE) -> list[list[_T]]`
    (generic: `def chunk_pages[T](items: Sequence[T], size: int = BATCH_SIZE) -> list[list[T]]`)

  - `@dataclass(frozen=True) class _TranslationTask`: `pages: tuple[WikiPage, ...]`,
    `texts: tuple[str, ...]`, method `translate(translate_cmd) -> tuple[_PageResult, ...]`
    — not put in the dataclass (keep "use a function if you can, don't invent a class"), but
    instead a module function
    `def _run_task(task: _TranslationTask, translate_cmd: str) -> list[_PageOutcome]`

  - `@dataclass(frozen=True) class _PageOutcome`: `page`, `english: str | None`,
    `error: BaseException | None`, `elapsed: float`

- `run()` gets new keyword argument `jobs: int | None = None` (default → auto CPU×2),
  with all other signatures and semantics unchanged; `translate_via_cmd` failure message becomes
  `error[WIKI-0201]: translate-cmd failed (rc=...): ...` / `[WIKI-0202]` timeout.

- All page read-write go through `_read_bytes(path, code)` / `_write_bytes(path, data)` /
  `_write_text(path, text, code)` wrappers → raise `WikiError` (with the corresponding code),
  eliminating bare OSError.



### 4.3 `tools/pack/cli.py` (modified)



- Global option `--debug` (no need for the parents trick shared by the top-level parser and the
  three subcommands; just add it to the top level and each subcommand? → only add top-level
  `--debug`, but argparse top-level options must be written before the subcommand. Decision: add
  `--debug` to all three places (`icon`/`rosters`/`wiki` all have it), and `_icon`/`_rosters`/`_wiki`
  gain a `debug: bool` parameter, minimizing depth. → Simplified: only the `wiki` subcommand
  needs it (long-running + issue scenario); `icon`/`rosters` also uniformly print `error[CODE]`
  but without `--debug`. Decision: add `--debug` to the `wiki` subcommand.)

- `wiki` gains `--jobs N` (`type=int`, `default=None`, help stating default = CPU×2, and that
  exceeding the cap will be clamped).

- `_icon` / `_rosters`: `except (OSError, RuntimeError, ValueError)` →
  `except errors.PackError` + `except OSError` (mapped to `Code.ICON_BUILD` /
  `Code.ROSTERS_RENDER`), uniformly routed through `errors.report()`.

- `main()`:

  ```python

  except KeyboardInterrupt: ... return 130

  except errors.PackError as exc: errors.report(exc, debug=debug); return 1

  except Exception as exc:  # noqa: BLE001 - CLI 边界兜底，绝不吐 traceback

      errors.report(exc, debug=debug); return 1

  ```

  `debug` is taken from `getattr(args, "debug", False)` (False when the top level lacks that attribute).



### 4.4 Tests (two new files, with mutually exclusive file boundaries)



- `tests/test_pack_wiki_errors.py`: error-code rendering / traceback only with `--debug` /
  zh_source disappearing → `error[WIKI-0102]` and exit code 1 and **no traceback** /
  target conflict → `WikiError` / git missing → `PKG-0002` / `_icon` `_rosters` error codes.

- `tests/test_pack_wiki_parallel.py`: batch splitting ≤10 per batch / `resolve_jobs` default and
  clamp / concurrency peak ≤ cap (via counter) / real-time status line contains running/queued/
  failed-line format preserved / `KeyboardInterrupt` raised inside a worker still maps to 130 /
  manifest only written after success.



## 5. Step-by-Step Implementation Plan



One commit per step (`git-commit-message.md`, subject fully in English).



| Wave | Step | Input | Changed files | Output | Acceptance command (run in worktree) |
|---|---|---|---|---|---|
| 1 | Plan on disk | issue + research | `.trae/documents/pack-wiki-parallel-translate-plan.md` | This document | — |
| 2 | Error-code system | §4.1 | `tools/pack/errors.py` | Code table + `report()` | `.venv\Scripts\python.exe -m pyright tools/pack/errors.py` |
| 3 | wiki layer adopts error codes | §4.2 | `tools/pack/wiki.py` | `PackError` conversion + parallel executor | `.venv\Scripts\python.exe -m pyright tools/pack/wiki.py` |
| 4 | CLI integration + `--debug`/`--jobs` | §4.3 | `tools/pack/cli.py` | Unified output | `.venv\Scripts\python.exe -m pyright tools/pack/cli.py` |
| 5 | Adapt existing tests | Conflict assertions changed from `ValueError` to `WikiError` | `tests/test_pack_wiki.py` | Green | `.venv\Scripts\python.exe -m pytest tests/test_pack_wiki.py -q` |
| 6 | New tests (parallelizable, sub-agents A/B) | §4.4 | `tests/test_pack_wiki_errors.py`、`tests/test_pack_wiki_parallel.py` | Green | `.venv\Scripts\python.exe -m pytest tests/ -q` |
| 7 | Review (code-review-expert) | All changes | — | Severity list | pyright + pytest + architecture tests |
| 8 | Closing gate + backfill + commit | — | This document backfilled | Exit code 0 | See §6 |



Waves 2-4 are executed serially by the main agent (same feature surface, interdependent, high
file-overlap risk); the two test files of wave 6 do not overlap and are dispatched to 2
sub-agents in parallel (`acceptEdits`).



## 6. Closing Gate (run personally by the main agent, exit code must be 0)



```powershell

# Run at the worktree root (this branch's isolated sandbox):

.venv\Scripts\python.exe -m pyright yate\ tests\ tools\

.venv\Scripts\python.exe -m pytest tests\ -q

.venv\Scripts\python.exe -m pytest tests\test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests\ -q --cov=yate --cov-fail-under=75

```



Smoke test (real library, read-only semantics safe):



```powershell

.venv\Scripts\python.exe -m tools.pack wiki --target .tmp-smoke-wiki --check

.venv\Scripts\python.exe -m tools.pack wiki --target .tmp-smoke-wiki --jobs 4 --debug

```



## 7. Risks and Rollback



| Risk | Mitigation | Rollback |
|---|---|---|
| Thread-pool workers not finished on `Ctrl+C` causes delayed exit | Workers catch `BaseException` and bring it back to the main thread; `shutdown(cancel_futures=True)`; document notes that running subprocesses terminate with the console event | Fall back to serial (`--jobs 1` is the serial path) |
| rich multi-thread refresh tearing | Only the main thread calls `progress.update/advance` (workers only translate) | — |
| Parallel write-disk race | Each page's target path is unique; the main thread writes serially | — |
| Existing tests' assertions on `ValueError` / failed-line format | Explicitly listed in wave 5 and §4.4; `WikiError` keeps its original name | — |
| Error codes break downstream scripts' dependency on the `tools.pack:` prefix | Prefix upgraded to `error[CODE]:`; no in-repo script depends on that prefix (confirmed by search) | — |



Rollback path: single branch `enh/pack-wiki-parallel`, `git reset --hard eb64cf4` or delete the whole branch.



## 8. Flowchart



```mermaid

flowchart TD

    A["main(argv)"] --> B["parse_args"]

    B --> C{"command"}

    C -->|wiki| D["_wiki -> wiki.run"]

    C -->|icon| E["_icon"]

    C -->|rosters| F["_rosters"]

    D --> G["collect_sources (target conflict -> WikiError/WIKI-0101)"]

    G --> H["prepare: read zh write zh -> decide fresh/stale/missing"]

    H --> I{"pending translation > 0 ?"}

    I -->|否| M["prune + navigation + manifest + summary"]

    I -->|是| J["chunk_pages(size=10) -> resolve_jobs(CPU*2)"]

    J --> K["ThreadPoolExecutor submits batch tasks"]

    K --> L["main thread as_completed: write en / record manifest / progress / failed line"]

    L --> M

    E --> Z["errors.report -> error[CODE]"]

    F --> Z

    D --> Z

    Z --> Y{"PackError ?"}

    Y -->|是| R["return 1"]

    Y -->|否 (fallback)| S["return 1 + no traceback"]



    style J fill:#bbdefb,color:#0d47a1

    style K fill:#bbdefb,color:#0d47a1

    style L fill:#c8e6c9,color:#1a5e20

    style Z fill:#fff3e0,color:#e65100

```



## 9. Execution Record (2026-10-05, closing backfill)



### 9.1 Wave → Commit



| Wave | Content | Commit |
|---|---|---|
| 1 | Plan on disk | `72a247f` |
| 2 | Error-code system `tools/pack/errors.py` | `7e8432f` |
| 3 | wiki layer: parallel executor + full PackError conversion | `625d443` |
| 4 | CLI boundary: `--jobs` / `--debug` / fallback | `b16952c` |
| — | Constant placement style fix | `e9aefbc` |
| 5 | Adapt existing tests (`ValueError` → `WikiError`) | `033f530` |
| 6 | New tests `tests/test_pack_wiki_errors.py` (15) + `tests/test_pack_wiki_parallel.py` (16, produced by parallel sub-agents) | `f2fbd81` |
| 7 | Review → iterate: cancellation semantics (M1/B1) + error-output convergence | `042a3ac`、`4c7ed16` |



### 9.2 Closing Gate Measured (run personally by main agent, all exit codes 0)



| Command | Result |
|---|---|
| `pyright yate\ tests\ tools\` | 0 errors, 0 warnings |
| `pytest tests\ -o addopts= -q` | **1843 passed, 8 skipped** (246.53s) |
| `pytest tests\test_architecture.py -o addopts= -q` | **22 passed** |
| `pytest tests\ -q --cov=yate --cov-fail-under=75` | **91.25%** (threshold 75%) |



Real-machine smoke test (inside worktree, artifacts cleaned up):



| Scenario | Measured |
|---|---|
| `wiki --jobs 999 --check` (no translator) | 198 pages / 193 missing / `--check` exit code **1** |
| `wiki --translate-cmd <stub> --jobs 8` | 193 pages → **20 batches** (10 pages each) → 8 workers, **6.8s**, exit code 0, stderr real-time output `batch n/20 done (10/10 ok, 0 failed)` |
| `rosters --output <dir>` | `error[ROSTERS-0302]: [Errno 13] Permission denied`, exit code 1, **no stack** |
| `wiki --target <existing file>` | `error[WIKI-0106]` + `hint:`, exit code 1, stack lines **0** |
| Same as above + `--debug` | Error line unchanged, with additional `Traceback` (2 occurrences) |



### 9.3 Review Conclusion and Iteration (code-review-expert, baseline `eb64cf4..f2fbd81`)



Initial verdict **needs iteration** (1 blocker / 2 major / 5 minor), handled item by item as follows:



| ID | Issue | Handling |
|---|---|---|
| **B1** | `shutdown(wait=True)` after `Ctrl+C` waits for all submitted batches (measured 25 pages ran full 42.37s) | Fixed: workers hold a `stop` event and check before each page, `shutdown(wait=False, cancel_futures=True)`, queued futures `cancel()`; a negative drill (restoring `wait=True` + removing the stop check) made the new case fail with `assert 18 <= 8`, proving the guard works |
| **M1** | Worker printed directly to stderr, competing with the rich live region | Fixed: added `_run_translate` + `_emit_translate_failure` collection mode; during the parallel phase the main thread uniformly does `console.print`; serial-path behavior unchanged |
| **M2** | `--jobs` semantics could be misread (task concurrency × 10 pages) | Fixed: `--jobs` help and module docstring clarify "≤ 10 articles per task, at most jobs×10 translation processes" |
| **M3** | `--jobs 0/negative` silently raised to 1 | Fixed: same notice as exceeding the cap |
| m1 | Library-layer `print` bypassed `errors.report` | Fixed: manifest corruption / non-object (two spots) and `push_wiki` (three git-failure spots) uniformly route through `report()` (added `WIKI_GIT_FAILED = "WIKI-0108"`) |
| m2 | `missing` / `stale` output in completion order | Fixed: print sorted by name |
| m5 | `_rosters` only caught `OSError`, exceptions degraded to `PKG-0001` | Fixed: expanded to `(OSError, ValueError, KeyError, IndexError)` → `ROSTERS-0302` |
| m4 | Coverage only counted `yate/`, `tools/` had no coverage endorsement | **Not changed** (registered as a leftover, see §9.5) |



Supplementary self-check (not listed in the first review, found by main agent during smoke test):
`target.mkdir` was unprotected and would degrade to `PKG-0001` → now wrapped as
`WIKI_PAGE_WRITE` + `hint:`.



### 9.4 Deviations from the Plan (all with measured evidence)



1. The keyword argument of `resolve_jobs` / `job_ceiling` is named `cores` (plan wrote
   `cpu_count`): conflicts with the homonymous function, renamed for clearer semantics, clamp
   behavior unchanged (`cores=4` → cap 8, locked by the test case).

2. `tests/test_pack_wiki.py::test_collect_rejects_duplicate_targets` changed from
   `pytest.raises(ValueError)` to `pytest.raises(wiki.WikiError)` with an added
   `code == WIKI_TARGET_COLLISION` assertion — **tightened**, not loosened.

3. `_translate_pending` gained a `target` parameter (not listed in the plan): writing to disk
   needs the target root; workers do not touch the filesystem.

4. After review, added the `PAGE_DELAY_S` (0.2s) test constant and a negative drill: the first
   version of the case could not catch B1 (restoring `wait=True` still gave 18 passed); only
   after changing to "only page03 raises interrupt, the rest translate normally" did it gain
   discriminating power.

5. Sub-agents found the local session shell fell to `cmd.exe` (`Select-String` / `wait`
   unavailable); acceptance commands switched to cmd-compatible syntax, conclusion unaffected.



### 9.5 Leftover Items (not done this round, registered as todos)



| Item | Reason |
|---|---|
| Coverage does not include `tools/` (`pyproject.toml:124` `source = ["yate"]`) | Changing the CI measurement scope exceeds this issue's boundary; the 33 new cases this round are effectively valid |
| Real `Ctrl+C` end-to-end smoke test | Requires delivering an interrupt event to the console process group, not automatable; the worker-side path is already locked by the test case (exit code 130, no stack, queue cancelled) |
| Termination of in-flight translation subprocesses depends on console event broadcast | Windows behavior, beyond the tool's control; worst case degrades to per-page `TRANSLATE_TIMEOUT_S` |
| Chinese in `OSError` messages shows as mojibake in the Windows console | Pre-existing issue (`translate` side already has dedicated `_force_utf8_pipes`), unrelated to this issue |
