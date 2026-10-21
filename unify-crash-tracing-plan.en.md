# Unified Crash and Tracing Logs Plan — Implemented Design

> **Implementation status**: ↩️ Superseded — full audit on 2026-10-05: functionality implemented, concentrated in the single module `yate/logs.py`.

> ℹ️ This plan has been **superseded** and is retained only as historical record; defer to the current source indicated above.

> Callers import the two singletons directly. The two thin shells (`yate/crash.py` / `yate/tracing.py`) that appeared mid-way

> have been **removed** in the final version; history in "Differences from the initial draft" at the end.

>

> Sister documents: `crash-diagnostic-plan.md` (crash diagnostics `crash-*.err`),

> `logs-impl-plan.md` (runtime logs `YATE_TRACE`).

>

> **2026-09-22 review confirmation**: this plan still matches the code — `yate/logs.py` is the sole implementation,

> exposing `crash` / `tracing` singletons; `yate/crash.py`, `yate/tracing.py` do not exist;

> `yate/logs.py` remains a leaf (depends only on the standard library + `yate.__version__`);

> `tests/test_crash.py` / `tests/test_tracing.py` connect to the singletons directly, `tests/test_cli.py`

> patches `yate.logs.crash.*`.

>

> **2026-09-28 review**: all the above points **still hold**. One addition to the current state — both services'

> on-disk file names now carry a **pid suffix**: `crash-YYYYMMDD-HHMMSS-<pid>.err` (`logs.py:424,432-435`) and

> `yate-YYYYMMDD-HHMMSS-<pid>.log` (`logs.py:561-564`); second-level timestamps cannot distinguish two processes

> started in the same second; the `crash-*.err` / `yate-*.log` glob notation in the header examples is unaffected.

> Current line numbers and test file lengths are in §Final File Layout and §Verification Results.

## Goal

Merge the former `yate/crash.py` and `yate/tracing.py` into a single log module

**`yate/logs.py`**, exposing `crash` and `tracing` — two **singleton objects that do not reference each other** —

callers do directly:

```python

from yate.logs import crash, tracing



crash.install()                            # ~/.yate/data/crash-*.err

tracing.install(yate_trace=True)           # ~/.yate/data/logs/yate-*.log

log = tracing.get_logger(__name__)

```

Apart from a few module-level helper functions, the two services share nothing: no circular import, no mutual references between the two classes,

no `TYPE_CHECKING` guard, no `YateConfig` reference.

## Calling convention (the one and only rule)

| What you need | How to get it |
|----------|--------|
| **Service object** (lifecycle + state) | `from yate.logs import crash, tracing` → `crash.install()`, `tracing.get_logger(...)`, `crash.err_file`, `tracing.root_logger` |
| **Module-level constants** | `from yate.logs import LEVEL_NAMES, DEFAULT_LEVEL` (likewise `LOGGER_NAME`, `TRUE_VALUES`, `LOG_PREFIX`, etc.) |
| **Module-level pure functions** | `from yate.logs import resolve_level, env_trace, env_level, logs_dir, crash_data_dir` |

The only syntax change to adapt to after removing the thin shells: **constants and pure functions are not members of the singletons**,

so `tracing.LEVEL_NAMES` / `crash.crash_data_dir()` no longer work; import them by name instead:

```python

from yate.logs import LEVEL_NAMES, crash, crash_data_dir



crash_dir = crash_data_dir()

if config.yate_trace_level not in LEVEL_NAMES: ...

```

Object methods (`install` / `uninstall` / `configure` / `get_logger` / `build_err_path` /

`cleanup_on_exit` / `current_crash_file` / `file_handlers` …) are exactly the same as before,

callable directly after `from yate.logs import crash, tracing`.

## Hard constraints — all satisfied

| # | Constraint | How the implementation satisfies it |
|---|------|--------------|
| 1 | Unified logging — crash and tracing | Both live in `yate/logs.py`, no intermediate module |
| 2 | Add a log module exposing `crash` / `tracing` objects | End of `yate/logs.py`: `crash = CrashService()` / `tracing = TracingService()`; one object has a single address |
| 3 | Crash and tracing functionality unchanged | `install()`, `uninstall()`, `get_logger()`, excepthook chain, `faulthandler` enable, atexit cleanup, lazy file creation, **and both header formats** are preserved 1:1 (byte-for-byte comparison, see §Verification Results) |
| 4 | No circular dependency | `yate/logs.py` depends only on the standard library + `yate.__version__` (leaf module), located at the top-level package directory; see §Why the module must stay a leaf |
| 5 | Crash and tracing independent | The old `tracing.get_logger("crash").error(...)` call inside the excepthook **has been removed**; the two classes do not mention each other except in docstrings |
| 6 | Common logic as functions | `warn`, `build_session_header`, `resolve_level`, `env_trace`, `env_level`, `logs_dir`, `crash_data_dir` are all module-level functions; no ABC, no base class, no `@staticmethod` |
| 7 | Remove `YateConfig` entirely — pass two scalars | `install(yate_trace: Optional[bool], yate_trace_level: Optional[str])`; the level string is parsed to int inside `install()`. `cli.py` passes `config.yate_trace` / `config.yate_trace_level` directly |
| 8 | `tracing` provides `configure()` with the same signature as `install()` | `configure(yate_trace=None, yate_trace_level=None) -> None` — a one-line alias, for re-configuration during the rc phase |
| 9 | *(derived)* Call sites recognize only one source | All changed to `from yate.logs import ...`; no longer two paths ("shell / implementation module") |
| 10 | *(derived)* Both headers stay byte-for-byte identical | `build_session_header(*, title, extra_lines, footer_lines)` precisely reproduces both historical layouts |

## Why the module must stay a leaf

The initial draft put the implementation in `yate/services/log_services.py` and had the thin shell import it. This formed an import cycle,

because **importing any submodule first initializes its parent package**:

```

import yate.tracing                                  # thin shell begins executing

└─ from yate.services.log_services import …

   └─ first initialize parent package yate.services

      └─ yate/services/__init__.py: from yate.services.extensions import …

         └─ yate/services/extensions.py: imports yate.editor_lsp.client

            └─ yate/editor_lsp/__init__.py: from yate.editor_lsp.manager import …

               └─ manager.py: from yate import tracing   ← the thin shell is still executing

                  log = tracing.get_logger(__name__)     ← AttributeError

```

Actual error (genuinely occurred during the refactor, and was deliberately reproduced):

```

AttributeError: partially initialized module 'yate.tracing' from '...\yate\tracing.py'

has no attribute 'get_logger' (most likely due to a circular import)

```

There were two final solutions, both applied:

1. **Module at top level and kept a leaf**: `yate/logs.py` depends only on the standard library + `yate.__version__`.

   Thus it can be imported by any module at any time, including from within a package that is still initializing.

2. **No intermediate layer at all**: the thin shell (the module that was "half-imported") was deleted,

   callers reference the singleton directly, and the cycle disappears structurally.

The following modules each passed verification as the **first import** in a fresh interpreter:

`yate.logs`, `yate.config`, `yate.cli`, `yate.app`, `yate.services.extensions`,

`yate.diagnostics` — all clean.

## Final file layout

```

yate/

├── logs.py                  ← added (2026-09-28 check: now 536 lines) implementation: constants, pure functions,

│                                    _SessionFileHandler, CrashService,

│                                    TracingService, two singletons

├── cli.py                   ← from yate.logs import crash, tracing

│                               (changed to tracing.configure(...) in phase two)

├── config.py                ← from yate.logs import DEFAULT_LEVEL, LEVEL_NAMES

├── app.py                   ← from yate.logs import tracing (tracing.get_logger)

├── diagnostics.py           ← from yate.logs import crash, crash_data_dir

├── editor_lsp/manager.py    ← from yate.logs import tracing

└── services/

    ├── __init__.py          ← no change

    └── extensions.py        ← from yate.logs import tracing



tests/

├── test_crash.py            ← changed (2026-09-28 check: 209 lines) singleton direct connect; patch the module globals of yate.logs

├── test_tracing.py          ← changed (2026-09-28 check: 225 lines) singleton direct connect; constants/functions imported by name

└── test_cli.py              ← changed (2026-09-28 check: 368 lines) patch targets changed to "yate.logs.crash.install" etc.

```

## Dependency graph (final)

```

cli.py ─────────────────────┐

config.py ──────────────────┤

app.py ─────────────────────┤

diagnostics.py ─────────────┼──► yate.logs ──► (standard library + yate.__version__ only)

editor_lsp/manager.py ──────┤

services/extensions.py ─────┘



yate/logs.py:

  ├── module level — constants + pure functions (shared by both classes)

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

## Module-level constants and pure functions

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

    """Print ``yate: <message>`` to stderr. Never raises."""

    print(f"yate: {message}", file=sys.stderr)





def build_session_header(

    *,

    title: str,

    extra_lines: Optional[Mapping[str, str]] = None,

    footer_lines: Optional[Mapping[str, str]] = None,

) -> str:

    """Process metadata header shared by crash reports and trace logs.



    Layout::



        <title>

        time: ...

        [extra_lines]        # trace log puts pid here (run identifier, next to time)

        cwd: ...

        argv: [...]

        python: ... on ...

        [footer_lines]       # trace log puts trace level here (session settings)

        ------------------------------------------------------------

    """





def resolve_level(raw: str) -> Optional[int]: ...      # "debug" -> 10, "no" -> None

def env_trace() -> Optional[bool]: ...                 # parse YATE_TRACE

def env_level() -> Optional[str]: ...                  # normalize YATE_TRACE_LEVEL

def logs_dir() -> Path: ...                            # ~/.yate/data/logs/ (auto-created)

def crash_data_dir() -> Path: ...                      # ~/.yate/data/ (auto-created)

def _trace_header(level: int) -> str: ...              # assemble header, for the file handler

```

External consumers (corresponding to "whether there is a call site"):

| Name | Call site outside the module |
|------|--------------|
| `LEVEL_NAMES` / `DEFAULT_LEVEL` | `yate/config.py` (yaterc level validation, field defaults) |
| `crash_data_dir` | `yate/diagnostics.py`, `tests/test_crash.py` (also a patch target) |
| `logs_dir` | `tests/test_tracing.py` (patch target) |
| `resolve_level` / `env_trace` / `env_level` | `tests/test_tracing.py` |
| Other constants / `warn` / `build_session_header` / `_trace_header` | Module-internal use only (kept public because they are this module's vocabulary and shared constructors) |

### Why the signature is `title` + `extra_lines` + `footer_lines`

The initial draft proposed `build_session_header(service_name=..., extra_lines=...)` with a fixed body order.

That shape **cannot** reproduce the trace log's header: it has a decorative title

(`=== yate <version> trace session ===`), and `pid` comes **after the timestamp**,

`trace level` comes **after the environment info** — all three are asserted by `tests/test_tracing.py`

(`"trace session ==="`, `"trace level: DEBUG"`, `"pid:"`). Passing the title as `title`,

and giving the two groups of extra lines explicit positions, preserves both the single shared constructor and the historical bytes:

- crash → `build_session_header(title=f"yate {__version__} crash report")`

- trace → `build_session_header(title=f"=== yate {__version__} trace session ===",`

  `extra_lines={"pid": str(os.getpid())},`

  `footer_lines={"trace level": logging.getLevelName(level)})`

## _SessionFileHandler (module-private)

Migrated verbatim from the old `yate/tracing.py`, only changing the header call to go through `_trace_header()`.

The underscore-prefixed name: it is an internal part of `TracingService.install()` (only two references in the whole library:

definition + instantiation), so replacing it requires no external notification.

- `delay=True` — the file is created only on the **first actually-written record**, so

  `YATE_TRACE=1 yate --version` leaves no empty shell file in `~/.yate/data/logs`;

- the header is written directly to the stream on first emit (not via the logger), so it appears regardless of the configured level;

- `OSError` → `handleError()` (logging must never crash the editor);

- `close()` resets `self._stream`, so subsequent records reopen the file rather than writing into a closed handle;

- lazy opening tracks via our own `_stream`, not by checking `self.stream is None` (stdlib's

  `stream` attribute doesn't even exist before the first emit, and stubs across versions disagree on whether it is nullable).

## CrashService — self-contained, zero dependencies

```python

class CrashService:

    def __init__(self) -> None:

        self._err_file: Optional[TextIO] = None

        self._err_path: Optional[Path] = None

        self._crashed: bool = False

        self._original_excepthook: Callable[..., Any] = sys.excepthook



    # public read-only state

    @property

    def err_file(self) -> Optional[TextIO]: ...           # former module-level _err_file

    @property

    def err_path(self) -> Optional[Path]: ...             # former module-level _err_path

    @property

    def had_crash(self) -> bool: ...                      # former module-level _crashed

    @property

    def original_excepthook(self) -> Callable[..., Any]: ...



    # lifecycle

    def install(self) -> None: ...                        # idempotent, best-effort

    def uninstall(self) -> None: ...                      # faulthandler.disable() + cleanup

    def cleanup_on_exit(self) -> None: ...                # former _cleanup_on_exit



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
| `tracing.get_logger("crash").error(...)` inside the excepthook | **Removed** (hard constraint #5). The excepthook still writes the traceback into `.err` and chains back to the original hook |
| Module-level `_err_file` / `_err_path` / `_crashed` / `_original_excepthook` | Become instance attributes of the singleton, exposed as **read-only** public state via `@property` |
| `_err_file_path()` / `_cleanup_on_exit()` / `_excepthook()` | Become instance methods `build_err_path()` / `cleanup_on_exit()` / `_excepthook()` |
| `_write_header(handle)` | Changed to write `build_session_header(title=…crash report)`, byte-identical |
| `crash_data_dir()` | Kept as a **module-level** function (hard constraint #6), imported by name |
| `install()` return type | Kept `None` (hard constraint #3) |

Behaviors preserved bit-for-bit: eager open + write header + flush,

`faulthandler.enable(file=handle, all_threads=True)`, fallback to

stderr on `OSError`/`ValueError`, wrapping `sys.excepthook` and chaining back to the original hook, registering `atexit`, `_crashed` determining whether the file is kept,

`install()`/`uninstall()` idempotent, deleting header-only reports on a healthy exit.

## TracingService — lazy initialization, off by default, zero dependencies

```python

class TracingService:

    def __init__(self) -> None:

        self._logger = logging.getLogger(LOGGER_NAME)

        self._logger.addHandler(logging.NullHandler())

        self._logger.propagate = False



    @property

    def root_logger(self) -> logging.Logger: ...          # former module-level _logger



    def install(self, yate_trace: Optional[bool] = None,

                yate_trace_level: Optional[str] = None) -> bool: ...

    def configure(self, yate_trace: Optional[bool] = None,

                  yate_trace_level: Optional[str] = None) -> None: ...   # alias

    def uninstall(self) -> None: ...

    def current_path(self) -> Optional[Path]: ...

    def current_log_path(self) -> Optional[Path]: ...      # alias

    def is_enabled(self) -> bool: ...

    def file_handlers(self) -> list[logging.FileHandler]: ...   # former _file_handlers()

    def get_logger(self, name: Optional[str] = None) -> logging.Logger: ...

```

`install()` inlines the level resolution (the old `_requested_level()` was removed):

```

YATE_TRACE_LEVEL  →  yate_trace_level argument  →  DEFAULT_LEVEL

level = resolve_level(name)

level = resolved if resolved is not None else logging.DEBUG   # explicit None check, not `or`,

                                                              # so NOTSET(0) is preserved

```

The two-phase install in `cli.py`: phase one `tracing.install()` (environment variables only), phase two

`tracing.configure(yate_trace=config.yate_trace, yate_trace_level=config.yate_trace_level)`.

The second call keeps the file opened by the first and only adjusts the level, so the two phases produce neither two files nor two headers.

Behaviors preserved: attach `NullHandler` at construction, `propagate = False`, lazy file creation, write header on the first record,

two-phase idempotent, environment variables take precedence over yaterc, `DEFAULT_LEVEL = "DEBUG"` when no level, directory creation

`OSError` → one stderr warning + return `False` (editor starts normally anyway).

## Private → public rename map

| Former private | Now public | Consumer |
|--------|--------|--------|
| `crash._err_file` | `crash.err_file` (read-only property) | tests read; reset via the underlying attribute (see §Test changes) |
| `crash._err_path` | `crash.err_path` (read-only property) | No call site yet (reads go through `current_crash_file()`) |
| `crash._crashed` | `crash.had_crash` (read-only property) | No call site yet (what actually matters is keeping the report on crash) |
| `crash._original_excepthook` | `crash.original_excepthook` (read-only property) | tests read; inject a fake hook via the underlying attribute |
| `crash._cleanup_on_exit()` | `crash.cleanup_on_exit()` | `tests/test_crash.py` |
| `crash._err_file_path()` | `crash.build_err_path()` | `tests/test_crash.py` |
| `tracing._logger` | `tracing.root_logger` (read-only property) | `tests/test_tracing.py` |
| `tracing._file_handlers()` | `tracing.file_handlers()` | `tests/test_tracing.py` |
| `tracing._SessionFileHandler` | `_SessionFileHandler` (still module-private) | No external use; internal part of `TracingService.install()` |
| `tracing._requested_level()` | **Removed** — logic inlined into `install()` | corresponding test deleted (patching `resolve_level` also can't reach `install()` because it is a module global) |

## Call-site changes

| File | Change |
|------|------|
| `yate/cli.py` | `from yate.logs import crash, tracing` (two places: top of `main()` and the `--include-data` branch); phase two `tracing.install(config)` → `tracing.configure(yate_trace=config.yate_trace, yate_trace_level=config.yate_trace_level)` |
| `yate/config.py` | `from yate.logs import DEFAULT_LEVEL, LEVEL_NAMES`; `_VALID_TRACE_LEVELS = LEVEL_NAMES`, `yate_trace_level: str = DEFAULT_LEVEL` |
| `yate/app.py`, `yate/editor_lsp/manager.py`, `yate/services/extensions.py` | `from yate.logs import tracing` (`tracing.get_logger(__name__)` unchanged) |
| `yate/diagnostics.py` | `from yate.logs import crash, crash_data_dir`; `crash.crash_data_dir()` → `crash_data_dir()`, `crash.current_crash_file()` unchanged |
| `yate/services/__init__.py` | **No change** (no longer re-exports singletons from the services package) |
| `tests/test_cli.py` | patch targets: `"yate.crash.install"` / `"yate.crash.uninstall"` → `"yate.logs.crash.install"` / `"yate.logs.crash.uninstall"` (8 places) |

## Test changes

`tests/test_crash.py`:

- **Singleton direct connect**: `from yate.logs import crash`; `crash.install()` /

  `crash.uninstall()` / `crash.current_crash_file()` / `crash.build_err_path(...)` /

  `crash.cleanup_on_exit()` are all object methods (same path as production);

- module-level function `crash_data_dir()` used by name/via module (`logs.crash_data_dir()`),

  because it is also a monkeypatch target;

- `_reset_crash_state()` resets the **underlying attributes** (`crash._err_file` / `_err_path` /

  `_crashed`) — state is a read-only property, no setter; the file header keeps

  `# pyright: reportPrivateUsage=false`, consistent with the fixture restoring

  `crash._original_excepthook`, `sys.excepthook`;

- degraded-environment cases patch **`yate.logs.crash_data_dir`** (`install()` resolves it from `yate.logs`'s

  own module globals, patching the service object has no effect).

`tests/test_tracing.py`:

- **Singleton direct connect**: `from yate.logs import tracing`, plus by-name imports

  `env_level, env_trace, resolve_level` (they are module functions, not object members);

- removed `from yate.config import YateConfig`; all calls changed to

  `install(yate_trace=..., yate_trace_level="ERROR"|"WARNING"|"DEBUG")` — level names

  stay strings, no `logging.ERROR` int appears in the test points;

- removed `_zero_level` and `test_requested_level_keeps_a_falsy_resolution`;

- `tracing.root_logger` / `tracing.file_handlers()` read the singleton directly (no need to go through `logs.tracing`);

- **Added** `test_configure_is_a_thin_alias_of_install` (otherwise the phase-two path has no unit-test coverage);

- unwritable log-directory cases patch **`yate.logs.logs_dir`**.

## Verification results (measured)

| # | Verification item | Command / method | Result |
|---|--------|-------------|------|
| 1 | No `TYPE_CHECKING` / `YateConfig` / `from yate.config` (in `logs.py` and `cli.py`) | `grep` | 0 hits |
| 2 | No mutual references between the two classes | grep `tracing.` / `crash.` in `yate/logs.py` | Only usage examples inside docstrings |
| 3 | Strict type checking | `pyright` (1.1.414, `typeCheckingMode = "strict"`, incl. `yate`, `tools`, `tests`) | **0 errors, 0 warnings** |
| 4 | Full test suite | `python -m pytest tests/` | **612 passed in 137.77s** (2026-09-28 check: `--collect-only` now **1354 collected**, exit 0 all green; 612 was the value then) |
| 5 | Header bytes | Compared `build_session_header(...)` / `_trace_header(...)` against historical format strings | Both **byte-for-byte identical** |
| 6 | Import order | Each of `import yate.logs` / `yate.config` / `yate.cli` / `yate.app` / `yate.services.extensions` / `yate.diagnostics` as the first import | All clean, no cycle |
| 7 | `YATE_TRACE=1 yate --version` | sandbox HOME | Exits immediately, **no log file generated** (lazy creation), no leftover `.err` |
| 8 | `YATE_TRACE=1 yate --diag` | sandbox HOME | Generates `.log` with exact header + `trace level: DEBUG`; verifies phase-two `configure` |
| 9 | Uncaught exception | `crash.install(); tracing.install(yate_trace=True); raise RuntimeError` | `.err` kept (header + `=== uncaught Python exception ===`); `uncaught` **0 lines** in trace log (mirror removed) |
| 10 | `yate --cleanup-defaults --include-data` | sandbox HOME | `data/` fully removed, no residue |
| 11 | Old-path residue | `grep -r "yate.crash\|yate.tracing\|crash.py\|tracing.py"` (code/docs) | 0 hits (`yate/crash.py`, `yate/tracing.py` deleted) |

## Future development pitfalls

| Pitfall | Why it bites | Correct approach |
|------|------------|----------|
| Adding an in-project dependency (`config`, `services`…) to `yate/logs.py` | It is a leaf module, so any module can import it at any time; once it depends back on upper layers, circular imports reappear at startup | Keep dependency on standard library + `yate.__version__` only |
| Trying to reach module-level names via the singleton (`tracing.LEVEL_NAMES`, `crash.crash_data_dir()`) | Constants and pure functions are not on the class, `AttributeError` | Import by name: `from yate.logs import LEVEL_NAMES, crash_data_dir` |
| Monkeypatching module functions on the service object (`monkeypatch.setattr(crash, "crash_data_dir", …)`) | Module functions are not object members; and `install()` resolves them from `yate.logs`'s **module globals** | Patch with the `logs` module object (or the string `"yate.logs.crash_data_dir"`) |
| Patching the wrong location when testing `cli.py` | `cli.py` does `from yate.logs import crash` inside `main()`, then calls **object methods**; patching `yate.logs.crash.install` is what takes effect | `patch("yate.logs.crash.install")` / `patch("yate.logs.crash.uninstall")` |
| Directly mutating read-only state (`crash.err_file = None`) | property has no setter | In tests, mutate the underlying attribute (with `reportPrivateUsage` exemption), or go through a public method like `cleanup_on_exit()` |
| Forgetting `_SessionFileHandler` is private | Underscore-prefixed name, an implementation detail; no public contract | Design separately (subclass or parameterize) when another format is needed; don't treat it as a public API |
| Hand-writing fields in the `.err` header / `.log` header | Both headers are generated by `build_session_header()`; hand-writing makes the format drift | Pass parameters via `title` / `extra_lines` / `footer_lines` |

## Differences from the initial draft

1. **Module location and name**: `yate/services/log_services.py` → **`yate/logs.py`** (top level).

   The initial draft put the implementation under `yate/services/` and had the thin shell import it, triggering the import cycle above;

   moving it to the top level (leaf module) made the cycle disappear structurally.

2. **`build_session_header` signature**: `service_name` + fixed line order →

   `title` + `extra_lines` + `footer_lines`, to keep the trace log's title decoration and line order byte-for-byte unchanged.

3. **Thin shell: introduced → shrunk → deleted**. An intermediate version used `yate/crash.py` / `yate/tracing.py`

   to re-export "the names with call sites" (methods re-exported as bound methods, because call sites are **module attribute lookups**,

   and `patch("yate.crash.install")` depends on it). But this produced two paths (`logs.crash.x` and

   `crash.x`), easily confusing; the final decision was to **delete the thin shell** and unify on

   `from yate.logs import crash, tracing`. Cost: old forms like `from yate import crash/tracing`

   no longer work (all in-repo call sites synced; external extensions depending on it need a one-line import change).

4. **`SessionFileHandler` flipped once**: originally `_SessionFileHandler` (private) → promoted to public during refactor (intended for the shell/tests, but never had a call site) → **reverted to private** after the shell was deleted.

5. **Dropped the re-export from `yate/services/__init__.py`**: 0 call sites library-wide, and the singletons aren't under the services package.

6. **Tests**: patch targets changed from `yate.crash.*` to `yate.logs.crash.*`; `test_crash.py`

   changed to singleton direct connect; added `test_configure_is_a_thin_alias_of_install`; removed as planned

   `test_requested_level_keeps_a_falsy_resolution`.

7. **`YateConfig` removed entirely**: `install()` takes two scalars (`yate_trace` / `yate_trace_level`),

   the level string parsed inside the service via `resolve_level()` (explicit `None` check, preserves `NOTSET(0)`).

## Extensible directions

1. **Re-add the crash → tracing mirror at the `cli.py` layer**: after both services are installed, register an

   atexit callback (or wrap `sys.excepthook`), check `crash.had_crash`, and if

   `tracing.is_enabled()` then log the last exception with `tracing.get_logger("crash").error(...)`.

   Coordination logic lives in the caller and does not re-introduce a `crash → tracing` import.

2. **Both services switch to `@dataclass(slots=True)`**: state declarations would be clearer; not done now because

   tests still reset the underlying attributes directly (a public reset entry point must be designed first).

3. **Extract a `LogService` `Protocol`** (not an ABC): if one day they need to be treated polymorphically.

   Nothing does so currently. (Note: `yate/interfaces.py` was deleted in the

   2026-09-22 layering refactor; the current architecture does not use `Protocol`.)

4. **Log rotation / cleanup**: cap on the count of `.err` and `.log` files under `~/.yate/data/` (the filename-prefix

   constants are already centralized in `logs.py`, convenient for glob-based cleanup).

5. **Add a `LogServiceRegistry` at the `cli.py` layer**: holds both singletons and provides

   `install_all()` / `uninstall_all()` — the natural home for cross-service coordination (see item 1).

6. **Wire `crash.had_crash` / `tracing.is_enabled()` into `yate.diagnostics`**: let `--diag`

   report "crashed on last run" / "tracing on this session".

7. **Grow `configure()` into a full state-merge method**: if tracing later gains more yaterc switches

   (e.g. `yate_trace_format`), `configure()` is the natural extension point, while `install()` keeps focusing on

   environment variables + rc trace/level.
