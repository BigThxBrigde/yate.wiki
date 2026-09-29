# Unified Crash & Tracing Log Plan — Implemented Design

> **Status: implemented.** This document is written back against the current code: the implementation is
> concentrated in a single module, **`yate/logs.py`**, and callers import the two singletons directly.
> The two thin shells (`yate/crash.py` / `yate/tracing.py`) that existed at one point mid-way have been
> **deleted** in the final version; see "Differences from the Draft" at the end for history.
>
> Sister documents: `crash-diagnostic-plan.md` (crash diagnostics `crash-*.err`),
> `logs-impl-plan.md` (runtime logs `YATE_TRACE`).
>
> **2026-09-22 re-review confirmation**: this plan still matches the code — `yate/logs.py` is the sole
> implementation, exposing the two singletons `crash` / `tracing`; `yate/crash.py` and `yate/tracing.py`
> do not exist; `yate/logs.py` remains a leaf (depends only on the standard library +
> `yate.__version__`); `tests/test_crash.py` / `tests/test_tracing.py` use the singletons directly, and
> the patch targets in `tests/test_cli.py` are `yate.logs.crash.*`.
>
> **2026-09-28 re-review**: all of the above **still holds**. One addition about the current state — the
> on-disk file names of both services now carry a **pid suffix**: `crash-YYYYMMDD-HHMMSS-<pid>.err`
> (`logs.py:424,432-435`) and `yate-YYYYMMDD-HHMMSS-<pid>.log` (`logs.py:561-564`), because a
> second-granularity timestamp cannot distinguish two processes started within the same second; the
> `crash-*.err` / `yate-*.log` wildcard notation in the examples at the top of this document is
> unaffected. Current line numbers and test file lengths are given in §Final File Layout and
> §Verification Results.

## Goals

Merge the original `yate/crash.py` and `yate/tracing.py` into a single log module,
**`yate/logs.py`**, exposing `crash` and `tracing` as **two singleton objects that do not reference
each other**. Callers simply do:

```python
from yate.logs import crash, tracing

crash.install()                            # ~/.yate/data/crash-*.err
tracing.install(yate_trace=True)           # ~/.yate/data/logs/yate-*.log
log = tracing.get_logger(__name__)
```

Apart from a few module-level helper functions, the two services share nothing: no circular imports,
no cross-references between the two classes, no `TYPE_CHECKING` guards, no `YateConfig` references.

## How to Call It (the Single Rule)

| What you need | How to get it |
|----------|--------|
| **Service objects** (lifecycle + state) | `from yate.logs import crash, tracing` → `crash.install()`, `tracing.get_logger(...)`, `crash.err_file`, `tracing.root_logger` |
| **Module-level constants** | `from yate.logs import LEVEL_NAMES, DEFAULT_LEVEL` (same for `LOGGER_NAME`, `TRUE_VALUES`, `LOG_PREFIX`, etc.) |
| **Module-level pure functions** | `from yate.logs import resolve_level, env_trace, env_level, logs_dir, crash_data_dir` |

The only syntax change that needs getting used to after removing the thin shells: **constants and pure
functions are not members of the singletons**. Spellings like `tracing.LEVEL_NAMES` /
`crash.crash_data_dir()` no longer work; import them by name instead:

```python
from yate.logs import LEVEL_NAMES, crash, crash_data_dir

crash_dir = crash_data_dir()
if config.yate_trace_level not in LEVEL_NAMES: ...
```

Object methods (`install` / `uninstall` / `configure` / `get_logger` / `build_err_path` /
`cleanup_on_exit` / `current_crash_file` / `file_handlers` …) are exactly the same as before and can
be called directly after `from yate.logs import crash, tracing`.

## Hard Constraints — All Satisfied

| # | Constraint | How the implementation satisfies it |
|---|------|--------------|
| 1 | Unified logging — crash and tracing | Both live in `yate/logs.py`; no intermediate module at all |
| 2 | New log module exposing the `crash` / `tracing` objects | At the end of `yate/logs.py`: `crash = CrashService()` / `tracing = TracingService()`; one object, one address |
| 3 | Crash and tracing functionality unchanged | `install()`, `uninstall()`, `get_logger()`, the excepthook chain, `faulthandler` enabling, atexit cleanup, lazy log-file creation, **and both header formats** are all preserved 1:1 (byte-by-byte comparison, see §Verification Results) |
| 4 | No circular dependencies | `yate/logs.py` depends only on the standard library + `yate.__version__` (a leaf module), placed at the top level of the package; see §Why the Module Must Remain a Leaf |
| 5 | Crash and tracing independent of each other | The old `tracing.get_logger("crash").error(...)` call inside the excepthook has been **deleted**; apart from docstrings, neither class mentions the other |
| 6 | Shared logic written as functions | `warn`, `build_session_header`, `resolve_level`, `env_trace`, `env_level`, `logs_dir`, `crash_data_dir` are all module-level functions; no ABCs, no base classes, no `@staticmethod` |
| 7 | `YateConfig` removed entirely — pass two scalars | `install(yate_trace: Optional[bool], yate_trace_level: Optional[str])`; the level string is resolved to an int inside `install()`. `cli.py` passes `config.yate_trace` / `config.yate_trace_level` directly |
| 8 | `tracing` provides `configure()` with the same signature as `install()` | `configure(yate_trace=None, yate_trace_level=None) -> None` — a one-line alias, for reconfiguration at the rc stage |
| 9 | *(derived)* Call sites recognize exactly one source | Everything uses `from yate.logs import ...`; the "shell / implementation module" dual paths no longer exist |
| 10 | *(derived)* Both headers stay byte-identical | `build_session_header(*, title, extra_lines, footer_lines)` reproduces both historical layouts exactly |

## Why the Module Must Remain a Leaf

The draft placed the implementation in `yate/services/log_services.py` and had the thin shells import
it. That created an import cycle, because **importing any submodule initializes its parent package
first**:

```
import yate.tracing                                  # thin shell starts executing
└─ from yate.services.log_services import …
   └─ initializes parent package yate.services first
      └─ yate/services/__init__.py: from yate.services.extensions import …
         └─ yate/services/extensions.py: imports yate.editor_lsp.client
            └─ yate/editor_lsp/__init__.py: from yate.editor_lsp.manager import …
               └─ manager.py: from yate import tracing   ← thin shell still executing
                  log = tracing.get_logger(__name__)     ← AttributeError
```

The actual error (really occurred during the refactor, and deliberately reproduced as well):

```
AttributeError: partially initialized module 'yate.tracing' from '...\yate\tracing.py'
has no attribute 'get_logger' (most likely due to a circular import)
```

There were two final solutions, and both were applied:

1. **Put the module at the top level and keep it a leaf**: `yate/logs.py` depends only on the standard
   library + `yate.__version__`. It can therefore be imported by any module at any time, including
   from inside a package that is currently initializing.
2. **No intermediate layer at all**: the thin shells (which were the modules being "imported
   half-way") have been deleted; callers reference the singletons directly, and the cycle disappears
   structurally.

The following modules were each verified as the **first import** in a fresh interpreter:
`yate.logs`, `yate.config`, `yate.cli`, `yate.app`, `yate.services.extensions`,
`yate.diagnostics` — all clean.

## Final File Layout

```
yate/
├── logs.py                  ← new (2026-09-28 check: now 536 lines) implementation: constants, pure functions,
│                                    _SessionFileHandler, CrashService,
│                                    TracingService, the two singletons
├── cli.py                   ← from yate.logs import crash, tracing
│                               (second phase changed to tracing.configure(...))
├── config.py                ← from yate.logs import DEFAULT_LEVEL, LEVEL_NAMES
├── app.py                   ← from yate.logs import tracing (tracing.get_logger)
├── diagnostics.py           ← from yate.logs import crash, crash_data_dir
├── editor_lsp/manager.py    ← from yate.logs import tracing
└── services/
    ├── __init__.py          ← unchanged
    └── extensions.py        ← from yate.logs import tracing

tests/
├── test_crash.py            ← changed (2026-09-28 check: 209 lines) direct singleton access; patches hit module globals of yate.logs
├── test_tracing.py          ← changed (2026-09-28 check: 225 lines) direct singleton access; constants/functions imported by name
└── test_cli.py              ← changed (2026-09-28 check: 368 lines) patch targets changed to "yate.logs.crash.install" etc.
```

## Dependency Graph (Final)

```
cli.py ─────────────────────┐
config.py ──────────────────┤
app.py ─────────────────────┤
diagnostics.py ─────────────┼──► yate.logs ──► (standard library + yate.__version__ only)
editor_lsp/manager.py ──────┤
services/extensions.py ─────┘

yate/logs.py:
  ├── module level — constants + pure functions (shared by the two classes)
  │     LOGGER_NAME, LEVEL_NAMES, DEFAULT_LEVEL, TRUE_VALUES, FALSE_VALUES
  │     DATA_DIRNAME, LOG_DIRNAME, LOG_PREFIX, LOG_SUFFIX, ERR_PREFIX, ERR_SUFFIX
  │     warn(), build_session_header(), resolve_level(), env_trace(), env_level(),
  │     logs_dir(), crash_data_dir()
  ├── _SessionFileHandler         (module-private — used only by TracingService)
  ├── CrashService                (self-contained, does not reference TracingService)
  ├── TracingService              (self-contained, does not reference CrashService)
  ├── crash = CrashService()      singleton
  └── tracing = TracingService()  singleton

⚠️  No ABC. No TYPE_CHECKING. No YateConfig. No imports between the two classes.
```

## Module-Level Constants and Pure Functions

```python
LOGGER_NAME = "yate"
LEVEL_NAMES: tuple[str, ...] = ("DEBUG", "INFO", "WARNING", "ERROR", "CRITICAL")
DEFAULT_LEVEL = "DEBUG"
TRUE_VALUES = frozenset({"1", "true", "yes", "on"})
FALSE_VALUES = frozenset({"0", "false", "no", "off"})
DATA_DIRNAME = "data"
LOG_DIRNAME = "logs"
LOG_PREFIX = "yate-";  LOG_SUFFIX = ".log"
ERR_PREFIX = "crash-"; ERR_SUFFIX = ".err"


def warn(message: str) -> None:
    """Prints ``yate: <message>`` to stderr. Never raises."""
    print(f"yate: {message}", file=sys.stderr)


def build_session_header(
    *,
    title: str,
    extra_lines: Optional[Mapping[str, str]] = None,
    footer_lines: Optional[Mapping[str, str]] = None,
) -> str:
    """Process metadata header shared by the crash report and the trace log.

    Layout::

        <title>
        time: ...
        [extra_lines]        # the trace log puts pid here (run identity, next to time)
        cwd: ...
        argv: [...]
        python: ... on ...
        [footer_lines]       # the trace log puts the trace level here (session settings)
        ------------------------------------------------------------
    """


def resolve_level(raw: str) -> Optional[int]: ...      # "debug" -> 10, "no" -> None
def env_trace() -> Optional[bool]: ...                 # parses YATE_TRACE
def env_level() -> Optional[str]: ...                  # normalizes YATE_TRACE_LEVEL
def logs_dir() -> Path: ...                            # ~/.yate/data/logs/ (created automatically)
def crash_data_dir() -> Path: ...                      # ~/.yate/data/ (created automatically)
def _trace_header(level: int) -> str: ...              # assembles the header, used by the file handler
```

External consumers (corresponding to "whether call sites exist"):

| Name | Call sites outside the module |
|------|--------------|
| `LEVEL_NAMES` / `DEFAULT_LEVEL` | `yate/config.py` (yaterc level validation, field defaults) |
| `crash_data_dir` | `yate/diagnostics.py`, `tests/test_crash.py` (also a patch target) |
| `logs_dir` | `tests/test_tracing.py` (patch target) |
| `resolve_level` / `env_trace` / `env_level` | `tests/test_tracing.py` |
| Remaining constants / `warn` / `build_session_header` / `_trace_header` | Used only within the module (kept public because they are the module's vocabulary and shared constructors) |

### Why the Signature Is `title` + `extra_lines` + `footer_lines`

The draft proposed `build_session_header(service_name=..., extra_lines=...)` with a fixed body order.
That shape **cannot** reproduce the trace log's header: it carries a decorative title
(`=== yate <version> trace session ===`), and `pid` comes **after the timestamp** while
`trace level` comes **after the environment info** — all three points are asserted by
`tests/test_tracing.py` (`"trace session ==="`, `"trace level: DEBUG"`, `"pid:"`). Passing the title
as `title` and giving the two groups of extra lines explicit positions preserves both the single
shared constructor and the historical bytes:

* Crash → `build_session_header(title=f"yate {__version__} crash report")`
* Trace → `build_session_header(title=f"=== yate {__version__} trace session ===",`
  `extra_lines={"pid": str(os.getpid())},`
  `footer_lines={"trace level": logging.getLevelName(level)})`

## _SessionFileHandler (Module-Private)

Migrated **verbatim** from the old `yate/tracing.py`; only the header call was rerouted through
`_trace_header()`. The name has an underscore: it is internal machinery of `TracingService.install()`
(two references in the whole repo: the definition + the instantiation), so replacing it requires no
external notification.

* `delay=True` — the file is created only on the **first record actually written**, so
  `YATE_TRACE=1 yate --version` leaves no empty husk file in `~/.yate/data/logs`;
* the header is written directly to the stream on first emit (not via the logger), so it appears
  regardless of the configured level;
* `OSError` → `handleError()` (logging must never crash the editor);
* `close()` resets `self._stream`, so subsequent records re-open the file instead of writing to a
  closed handle;
* lazy opening is tracked with our own `_stream` rather than checking `self.stream is None` (the
  stdlib `stream` attribute does not even exist before the first emit, and the stubs of various
  versions disagree about whether it is nullable).

## CrashService — Self-Contained, Zero Dependencies

```python
class CrashService:
    def __init__(self) -> None:
        self._err_file: Optional[TextIO] = None
        self._err_path: Optional[Path] = None
        self._crashed: bool = False
        self._original_excepthook: Callable[..., Any] = sys.excepthook

    # public read-only state
    @property
    def err_file(self) -> Optional[TextIO]: ...           # was module-level _err_file
    @property
    def err_path(self) -> Optional[Path]: ...             # was module-level _err_path
    @property
    def had_crash(self) -> bool: ...                      # was module-level _crashed
    @property
    def original_excepthook(self) -> Callable[..., Any]: ...

    # lifecycle
    def install(self) -> None: ...                        # idempotent, best-effort
    def uninstall(self) -> None: ...                      # faulthandler.disable() + cleanup
    def cleanup_on_exit(self) -> None: ...                # was _cleanup_on_exit

    # helpers
    def build_err_path(self, directory: Path, now: Optional[datetime] = None) -> Path: ...
    def current_path(self) -> Optional[Path]: ...
    def current_crash_file(self) -> Optional[Path]: ...   # alias, used by diagnostics.py
    def is_enabled(self) -> bool: ...

    # private
    def _write_header(self, handle: TextIO) -> None: ...
    def _excepthook(self, exc_type, exc_value, exc_tb) -> None: ...
```

Changes relative to the original `yate/crash.py`:

| Item | Disposition |
|----|------|
| `tracing.get_logger("crash").error(...)` inside the excepthook | **Deleted** (hard constraint #5). The excepthook still writes the traceback into the `.err` and chains back to the original hook |
| Module-level `_err_file` / `_err_path` / `_crashed` / `_original_excepthook` | Became instance attributes of the singleton, exposed via `@property` as **read-only** public state |
| `_err_file_path()` / `_cleanup_on_exit()` / `_excepthook()` | Became instance methods `build_err_path()` / `cleanup_on_exit()` / `_excepthook()` |
| `_write_header(handle)` | Now writes `build_session_header(title=…crash report)`, byte-identical |
| `crash_data_dir()` | Remains a **module-level** function (hard constraint #6), imported by name |
| `install()` return type | Remains `None` (hard constraint #3) |

Behavior preserved bit-for-bit: eager open + header write + flush,
`faulthandler.enable(file=handle, all_threads=True)`, fallback to stderr on `OSError`/`ValueError`,
wrapping `sys.excepthook` and chaining back to the original hook, `atexit` registration,
`_crashed` deciding whether the file is kept, idempotent `install()`/`uninstall()`, deletion of
header-only reports on healthy exit.

## TracingService — Lazy Initialization, Off by Default, Zero Dependencies

```python
class TracingService:
    def __init__(self) -> None:
        self._logger = logging.getLogger(LOGGER_NAME)
        self._logger.addHandler(logging.NullHandler())
        self._logger.propagate = False

    @property
    def root_logger(self) -> logging.Logger: ...          # was module-level _logger

    def install(self, yate_trace: Optional[bool] = None,
                yate_trace_level: Optional[str] = None) -> bool: ...
    def configure(self, yate_trace: Optional[bool] = None,
                  yate_trace_level: Optional[str] = None) -> None: ...   # alias
    def uninstall(self) -> None: ...
    def current_path(self) -> Optional[Path]: ...
    def current_log_path(self) -> Optional[Path]: ...      # alias
    def is_enabled(self) -> bool: ...
    def file_handlers(self) -> list[logging.FileHandler]: ...   # was _file_handlers()
    def get_logger(self, name: Optional[str] = None) -> logging.Logger: ...
```

`install()` performs level resolution inline (the old `_requested_level()` was deleted):

```
YATE_TRACE_LEVEL  →  yate_trace_level parameter  →  DEFAULT_LEVEL
level = resolve_level(name)
level = resolved if resolved is not None else logging.DEBUG   # explicit None check, not `or`,
                                                              # so that NOTSET(0) is preserved
```

Two-phase installation in `cli.py`: phase one `tracing.install()` (environment variables only),
phase two
`tracing.configure(yate_trace=config.yate_trace, yate_trace_level=config.yate_trace_level)`.
The second call keeps the file opened by the first and only adjusts the level, so the two phases
never produce two files or two headers.

Behavior preserved: `NullHandler` attached at construction, `propagate = False`, lazy file creation,
header written on the first record, idempotent two-phase operation, environment variables taking
priority over yaterc, `DEFAULT_LEVEL = "DEBUG"` when no level is given, `OSError` on directory
creation → one stderr warning + return `False` (the editor still starts).

## Private → Public Rename Map

| Old private | Now public | Consumers |
|--------|--------|--------|
| `crash._err_file` | `crash.err_file` (read-only property) | Tests read it; resets go through the underlying attribute (see §Test Changes) |
| `crash._err_path` | `crash.err_path` (read-only property) | No call sites yet (reads go through `current_crash_file()`) |
| `crash._crashed` | `crash.had_crash` (read-only property) | No call sites yet (what really matters is keeping the report after a crash) |
| `crash._original_excepthook` | `crash.original_excepthook` (read-only property) | Tests read it; injecting a fake hook goes through the underlying attribute |
| `crash._cleanup_on_exit()` | `crash.cleanup_on_exit()` | `tests/test_crash.py` |
| `crash._err_file_path()` | `crash.build_err_path()` | `tests/test_crash.py` |
| `tracing._logger` | `tracing.root_logger` (read-only property) | `tests/test_tracing.py` |
| `tracing._file_handlers()` | `tracing.file_handlers()` | `tests/test_tracing.py` |
| `tracing._SessionFileHandler` | `_SessionFileHandler` (still module-private) | No external use; internal machinery of `TracingService.install()` |
| `tracing._requested_level()` | **Deleted** — logic inlined into `install()` | The corresponding test was deleted (patching `resolve_level` would not affect `install()` anyway, since it is a module global) |

## Call-Site Changes

| File | Change |
|------|------|
| `yate/cli.py` | `from yate.logs import crash, tracing` (two places: top of `main()` and the `--include-data` branch); second phase `tracing.install(config)` → `tracing.configure(yate_trace=config.yate_trace, yate_trace_level=config.yate_trace_level)` |
| `yate/config.py` | `from yate.logs import DEFAULT_LEVEL, LEVEL_NAMES`; `_VALID_TRACE_LEVELS = LEVEL_NAMES`, `yate_trace_level: str = DEFAULT_LEVEL` |
| `yate/app.py`, `yate/editor_lsp/manager.py`, `yate/services/extensions.py` | `from yate.logs import tracing` (`tracing.get_logger(__name__)` unchanged) |
| `yate/diagnostics.py` | `from yate.logs import crash, crash_data_dir`; `crash.crash_data_dir()` → `crash_data_dir()`, `crash.current_crash_file()` unchanged |
| `yate/services/__init__.py` | **Unchanged** (no longer re-exports the singletons from the services package) |
| `tests/test_cli.py` | Patch targets: `"yate.crash.install"` / `"yate.crash.uninstall"` → `"yate.logs.crash.install"` / `"yate.logs.crash.uninstall"` (8 places) |

## Test Changes

`tests/test_crash.py`:

* **Direct singleton access**: `from yate.logs import crash`; `crash.install()` /
  `crash.uninstall()` / `crash.current_crash_file()` / `crash.build_err_path(...)` /
  `crash.cleanup_on_exit()` are all object methods (same path as production);
* the module-level function `crash_data_dir()` is used by name / via the module
  (`logs.crash_data_dir()`), because it is also a monkeypatch target;
* `_reset_crash_state()` resets the **underlying attributes** (`crash._err_file` / `_err_path` /
  `_crashed`) — the state is read-only properties with no setters; the top of the file keeps
  `# pyright: reportPrivateUsage=false`, consistent with the fixtures restoring
  `crash._original_excepthook` and `sys.excepthook`;
* the degraded-environment case patches **`yate.logs.crash_data_dir`** (`install()` resolves it from
  `yate.logs`'s own module globals; patching the service object has no effect).

`tests/test_tracing.py`:

* **Direct singleton access**: `from yate.logs import tracing`, plus by-name imports of
  `env_level, env_trace, resolve_level` (they are module functions, not object members);
* removed `from yate.config import YateConfig`; all calls changed to
  `install(yate_trace=..., yate_trace_level="ERROR"|"WARNING"|"DEBUG")` — level names stay strings,
  and ints like `logging.ERROR` no longer appear in test points;
* deleted `_zero_level` and `test_requested_level_keeps_a_falsy_resolution`;
* `tracing.root_logger` / `tracing.file_handlers()` read the singleton directly (no longer going
  through `logs.tracing`);
* **new** `test_configure_is_a_thin_alias_of_install` (otherwise the second-phase path had no unit
  coverage);
* the unwritable log directory case patches **`yate.logs.logs_dir`**.

## Verification Results (Measured)

| # | Verification item | Command / method | Result |
|---|--------|-------------|------|
| 1 | No `TYPE_CHECKING` / `YateConfig` / `from yate.config` (in `logs.py` and `cli.py`) | `grep` | 0 hits |
| 2 | No cross-references between the two classes | grep `tracing.` / `crash.` in `yate/logs.py` | Only usage examples in docstrings |
| 3 | Strict type checking | `pyright` (1.1.414, `typeCheckingMode = "strict"`, covering `yate`, `tools`, `tests`) | **0 errors, 0 warnings** |
| 4 | Full test suite | `python -m pytest tests/` | **612 passed in 137.77s** (2026-09-28 check: `--collect-only` now reports **1354 collected**, exit 0 all green; 612 was the value at the time) |
| 5 | Header bytes | Compared `build_session_header(...)` / `_trace_header(...)` against the historical format strings | Both are **byte-for-byte identical** |
| 6 | Import order | Each of `import yate.logs` / `yate.config` / `yate.cli` / `yate.app` / `yate.services.extensions` / `yate.diagnostics` as the first import | All clean, no cycles |
| 7 | `YATE_TRACE=1 yate --version` | sandboxed HOME | Exits immediately, **no log file generated** (lazy creation), no leftover `.err` |
| 8 | `YATE_TRACE=1 yate --diag` | sandboxed HOME | Produces a `.log` with the exact header + `trace level: DEBUG`; verifies the second-phase `configure` |
| 9 | Uncaught exception | `crash.install(); tracing.install(yate_trace=True); raise RuntimeError` | `.err` is kept (header + `=== uncaught Python exception ===`); **0** lines of `uncaught` in the trace log (mirror removed) |
| 10 | `yate --cleanup-defaults --include-data` | sandboxed HOME | `data/` fully deleted, nothing left over |
| 11 | Old-path leftovers | `grep -r "yate.crash\|yate.tracing\|crash.py\|tracing.py"` (code/docs) | 0 hits (`yate/crash.py`, `yate/tracing.py` deleted) |

## Pitfalls for Future Development

| Pitfall | Why it bites | Correct approach |
|------|------------|----------|
| Adding an in-project dependency to `yate/logs.py` (`config`, `services`…) | It is a leaf module, so any module can import it at any time; once it depends back on upper layers, circular imports reappear at startup | Keep it dependent only on the standard library + `yate.__version__` |
| Trying to reach module-level names through the singletons (`tracing.LEVEL_NAMES`, `crash.crash_data_dir()`) | Constants and pure functions are not on the classes → `AttributeError` | Import by name: `from yate.logs import LEVEL_NAMES, crash_data_dir` |
| Monkeypatching module functions on the service object (`monkeypatch.setattr(crash, "crash_data_dir", …)`) | Module functions are not object members; and `install()` resolves them from `yate.logs`'s **module globals** | Patch using the `logs` module object (or the string `"yate.logs.crash_data_dir"`) |
| Patching the wrong place when testing `cli.py` | `cli.py` does `from yate.logs import crash` inside `main()` and then calls **object methods**; only patching `yate.logs.crash.install` takes effect | `patch("yate.logs.crash.install")` / `patch("yate.logs.crash.uninstall")` |
| Writing read-only state directly (`crash.err_file = None`) | The properties have no setters | In tests, modify the underlying attributes (with a `reportPrivateUsage` exemption), or go through public methods like `cleanup_on_exit()` |
| Forgetting that `_SessionFileHandler` is private | The name has an underscore; it is an implementation detail with no external contract | Design something separate (subclassing or parameterization) when another format is needed; do not treat it as a public API |
| Hand-writing fields in the `.err` header / `.log` header | Both headers are generated by `build_session_header()`; hand-writing lets the format drift | Pass parameters via `title` / `extra_lines` / `footer_lines` |

## Differences from the Draft

1. **Module location and name**: `yate/services/log_services.py` → **`yate/logs.py`** (top level).
   The draft put the implementation under `yate/services/` and had the thin shells import it, which
   triggered the import cycle described above; moving it to the top level (a leaf module) made the
   cycle disappear structurally.
2. **`build_session_header` signature**: `service_name` + fixed line order →
   `title` + `extra_lines` + `footer_lines`, so that the trace log's title decoration and line order
   stay byte-identical.
3. **Thin shells: introduced → shrunk → deleted**. Intermediate versions used `yate/crash.py` /
   `yate/tracing.py` to re-export "names with call sites" (methods were re-exported as bound methods,
   because call sites do a **module attribute lookup** and `patch("yate.crash.install")` depends on
   it). But this produced two sets of paths (`logs.crash.x` and `crash.x`), which was confusing; the
   final decision was to **delete the thin shells** and standardize on
   `from yate.logs import crash, tracing`. Cost: old spellings like
   `from yate import crash/tracing` no longer work (all in-repo call sites were updated in lockstep;
   external extensions relying on it need a one-line import change).
4. **`SessionFileHandler` renamed back and forth once**: originally `_SessionFileHandler` (private) →
   promoted to public during the refactor (intended for the shells/tests, but never had call sites) →
   **reverted to private** after the shells were deleted.
5. **Abandoned re-export from `yate/services/__init__.py`**: 0 call sites repo-wide, and the
   singletons are not under the services package.
6. **Tests**: patch targets changed from `yate.crash.*` to `yate.logs.crash.*`; `test_crash.py`
   switched to direct singleton access; added `test_configure_is_a_thin_alias_of_install`;
   `test_requested_level_keeps_a_falsy_resolution` deleted as planned.
7. **`YateConfig` removed entirely**: `install()` takes two scalars (`yate_trace` /
   `yate_trace_level`), and the level string is resolved inside the service via `resolve_level()`
   (explicit `None` check, preserving `NOTSET(0)`).

## Extensibility Directions

1. **Re-add the crash → tracing mirror at the `cli.py` layer**: once both services are installed,
   register an atexit callback (or wrap `sys.excepthook`) that checks `crash.had_crash` and, if
   `tracing.is_enabled()`, records the last exception via `tracing.get_logger("crash").error(...)`.
   The coordination logic lives in the caller and does not reintroduce a `crash → tracing` import.
2. **Switch the two services to `@dataclass(slots=True)`**: state declarations would be clearer; not
   done now because tests still reset underlying attributes directly (a public reset entry point
   needs to be designed first).
3. **Extract a `LogService` `Protocol`** (not an ABC): if some day they need to be treated
   polymorphically. Nothing does so at present. (Note: `yate/interfaces.py` was deleted in the
   2026-09-22 layering refactor; the current architecture uses no `Protocol`.)
4. **Log rotation / cleanup**: a cap on the number of `.err` and `.log` files under `~/.yate/data/`
   (the file-name prefix constants are already centralized in `logs.py`, making glob-based cleanup
   easy).
5. **Add a `LogServiceRegistry` at the `cli.py` layer**: holding the two singletons and providing
   `install_all()` / `uninstall_all()` — the natural home for cross-service coordination (see
   item 1).
6. **Wire `crash.had_crash` / `tracing.is_enabled()` into `yate.diagnostics`**: let `--diag` report
   "last run crashed" / "tracing is on for this session".
7. **Grow `configure()` into a full state-merging method**: if tracing gains more yaterc switches in
   the future (e.g. `yate_trace_format`), `configure()` is the natural extension point, while
   `install()` keeps focusing on the env-var + rc trace/level.
