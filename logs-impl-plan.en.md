# Logging System Implementation Plan: Python logging to Disk (YATE_TRACE)

> **Implementation status (verified 2026-09-22): ✅ Feature implemented, but module ownership superseded.**
>
> The runtime trace logging feature (`YATE_TRACE` / `YATE_TRACE_LEVEL` / `yate_trace` /
> `yate_trace_level`) has landed, but it is **not** in `yate/tracing.py`: it was unified with
> crash diagnostics into `yate/logs.py`, exposed as the singleton `tracing`
> (`TracingService`).
> Both thin shims `yate/tracing.py` and `yate/crash.py` have been deleted; all call sites use
> `from yate.logs import tracing`.
>
> Therefore, the module names/paths in **§2.1 (new `yate/tracing.py`), §2.5
> (`tracing.install(config)`), §2.7 (`crash.py` instrumentation), and the §6 file list are outdated**;
> the final design is governed by `unify-crash-tracing-plan.md`. The option validation,
> two-phase install, `uninstall` releasing handles (`--include-data`),
> `get_logger` / `resolve_level` / `env_trace` /
> `env_level`, `logs_dir()`, and similar behaviors are all implemented per this plan.

> Implements a debuggable logging system for yate based on Python's built-in `logging` framework.
> Logging is **off by default**, controlled via the environment variables
> `YATE_TRACE` / `YATE_TRACE_LEVEL` or the `yate_trace` / `yate_trace_level` options in yaterc;
> once enabled, it writes timestamped `.log` files under `~/.yate/data/logs/`.

---

## Differences from the Current Implementation (written back, 2026-09-22)

The tool has been implemented, but the **module ownership and calling form** differ from the
main text; this subsection prevails:

- **Module**: not `yate/tracing.py`, but the unified module **`yate/logs.py`**:
  the `TracingService` class + module-level singleton `tracing`. The two thin shims
  `yate/crash.py` and `yate/tracing.py` have both been deleted.
- **Signature**: `TracingService.install(yate_trace: bool | None = None,
  yate_trace_level: str | None = None) -> bool` — **no longer takes a `YateConfig`**;
  `cli.py` passes the two scalars explicitly, and level strings are resolved inside the
  service via `resolve_level()`.
- **Two phases**: Phase 1 `install()` (reads env only); Phase 2
  `tracing.configure(yate_trace=config.yate_trace,
  yate_trace_level=config.yate_trace_level)` — a thin alias; when a handler already exists it
  only adjusts the level, does not recreate the file, and does not rewrite the session header.
- **Import form**: all call sites changed to `from yate.logs import crash, tracing`;
  `from yate import tracing` is no longer available.
- **§2.7 instrumentation**: inside `yate/crash.py`'s `excepthook`, the mirrored
  `log.exception` entry has been **deleted** (crash and tracing no longer reference each other);
  the remaining instrumentation (cli / app / extensions / LSP
  manager) is retained.
- **§2.4 / §6**: the module-level `_logger` became `TracingService._logger` (read-only property
  `root_logger`), and `_file_handlers()` became the public `file_handlers()`; in the file list,
  `yate/tracing.py` and `yate/crash.py` should be replaced by `yate/logs.py`.
- **Test patch targets**: changed from `yate.tracing.*` / `yate.crash.*` to
  `yate.logs.*` (`tests/test_tracing.py` / `test_crash.py` connect to the singleton directly).

Unchanged: `YATE_TRACE` / `YATE_TRACE_LEVEL`, yaterc `yate_trace` /
`yate_trace_level`, off by default, level resolution, the
`~/.yate/data/logs/yate-*.log` naming, lazy file creation, `uninstall()` releasing handles
before `--cleanup-defaults --include-data`, and the `atexit`
fallback. See `unify-crash-tracing-plan.md` for the final design.

---

## 1. Background and Goals

### 1.1 Current State

yate currently only has **crash diagnostics** (`yate/crash.py` → `~/.yate/data/crash-*.err`),
covering native crashes and uncaught exceptions, but **no regular runtime log**:

- The `logging` module is unused; there are no `log.debug/info/...` call sites in modules
- Runtime issues (LSP startup failure, extension loading exceptions, slow saves, broken
  completion, etc.) can only be captured via `--diag` snapshots or user recollection;
  there is no way to reconstruct a timeline
- crash-*.err files are only kept when the process dies; normal runs leave no trace at all

### 1.2 Goals

| Goal | Description |
|------|------|
| **Framework** | Python standard library `logging`; no third-party dependencies |
| **Off by default** | Zero files, zero output, zero overhead when the switch is unset (no handler means no I/O) |
| **Switch** | Environment variable `YATE_TRACE` or yaterc option `yate_trace` |
| **Level** | Environment variable `YATE_TRACE_LEVEL` or yaterc option `yate_trace_level`, aligned with `logging`'s built-in levels (DEBUG/INFO/WARNING/ERROR/CRITICAL) |
| **Disk location** | `~/.yate/data/logs/yate-YYYYMMDD-HHMMSS-<pid>.log` (**verified 2026-09-28**: a pid suffix has been appended to the file name; see the naming notes below) |
| **Zero intrusion** | Logging initialization failure (unwritable directory, etc.) does not affect editor startup (best-effort, same philosophy as `crash.py`) |

### 1.3 Non-Goals (possible future extensions)

- Log rotation / count-capped cleanup
- Structured (JSON) logs
- Commands to view logs inside the terminal UI (`:log` / OutputScreen)
- per-module levels (e.g. `YATE_TRACE_LEVEL="yate.lsp=debug"`)

---

## 2. Design

### 2.1 New Module: `yate/tracing.py`

At the same level as `crash.py` and `paths.py`; it is startup-time infrastructure and does not
depend on the TUI.

| Function/Variable | Responsibility |
|-----------|------|
| `LOGGER_NAME = "yate"` | Application root logger name; all child loggers (`yate.lsp` etc.) propagate to it |
| `logs_dir()` | Returns and creates `~/.yate/data/logs/` |
| `get_logger(name=None)` | Returns `logging.getLogger("yate" or "yate.<name>")` for modules to obtain loggers |
| `resolve_level(raw)` | Resolves `"debug"`/`"INFO"`/`"WARNING"`… (case-insensitive) to a `logging` numeric level (10/20/30/40/50); returns `None` for invalid input |
| `env_trace()` | Reads `YATE_TRACE`: returns `True`/`False`/`None` (unset or unrecognized value) |
| `env_level()` | Reads `YATE_TRACE_LEVEL`: returns the level name or `None` |
| `install(config=None)` | Main entry point: two-phase calls — without a config it reads env only; when given a `YateConfig` it merges per the §2.2 priority, and explicit env values are not overridden by rc; idempotent |
| `uninstall()` | Closes and removes handlers (called before `--cleanup-defaults --include-data` deletes `data/`; open handles on Windows block directory deletion — same rationale as `crash.uninstall()`) |
| `is_enabled()` | Whether currently enabled (for idempotence checks and test assertions) |

### 2.2 Configuration Sources and Priority

Three sources, **priority from high to low** (environment variables are session-level
overrides, same semantics as CLI flags overriding yaterc):

```
Environment variables YATE_TRACE / YATE_TRACE_LEVEL
        │  when unset, fall through ↓
yaterc options yate_trace / yate_trace_level (project rc overrides user rc, same as the existing rc merge rules)
        │  when unset, fall through ↓
Default: off; DEBUG when enabled but no level specified
```

**`YATE_TRACE` values** (case-insensitive):

| Value | Meaning |
|----|------|
| `1` / `true` / `yes` / `on` | Enable |
| `0` / `false` / `no` / `off` | Explicitly disable (overrides `yate_trace = True` in yaterc) |
| Unset / empty string | Let yaterc decide |
| Any other non-empty value | Treated as unset; print one warning to stderr and fall back to yaterc |

**`YATE_TRACE_LEVEL` / `yate_trace_level` values**: aligned with `logging`'s built-in level
names (case-insensitive): `DEBUG`(10) / `INFO`(20) / `WARNING`(30) / `ERROR`(40) / `CRITICAL`(50).
Invalid values do not crash: env-sourced input falls back to the DEBUG default with a warning;
yaterc-sourced input is recorded in `config.errors`
(displayed on the message line at startup, consistent with existing option validation).

### 2.3 File Layout

```
~/.yate/data/logs/yate-20260920-101530.log
```

- Naming: `yate-YYYYMMDD-HHMMSS-<pid>.log` (consistent with the
  `crash-YYYYMMDD-HHMMSS-<pid>.err` style).
  **(Verified 2026-09-28)** Both have had a **pid suffix** appended (`yate/logs.py:561-564` and `:424,432-435`):
  a second-level timestamp cannot distinguish two processes started in the same second, and
  trace/crash files are opened in `"w"` mode, so identical names would have the later one
  truncate the earlier one.
- Opened in **append mode** (`mode="a"`): a second instance started within the same second
  reuses the file rather than failing/overwriting
- Each process start first writes a **session header** (including pid to distinguish multiple
  sessions sharing a file):

```
=== yate 0.2.4 session ===
time: 2026-09-20T10:15:30
pid: 12345
cwd: /home/user/project
argv: ['yate', 'main.py']
python: 3.11.5 on win32
trace level: DEBUG
------------------------
2026-09-20 10:15:30.123 INFO  yate.cli: startup: rc sources=[...]
```

- Record format: `%(asctime)s %(levelname)-7s %(name)s: %(message)s`

### 2.4 Logger Tree and the Off-by-Default Implementation

```python
_logger = logging.getLogger("yate")
_logger.addHandler(logging.NullHandler())
_logger.propagate = False
# ... function definitions omitted; atexit.register(uninstall) sits at the end of the module as a fallback ...
```

- Default (off): the `"yate"` logger has only a `NullHandler`; any `log.debug(...)` call
  performs no I/O and produces no output; the TUI display is unaffected
- Enabled: `install()` attaches a `FileHandler` to the `"yate"` logger and **keeps the root
  logger at DEBUG**, with filtering done entirely on the handler (`handler.setLevel(level)`) — a
  second handler (e.g. stderr) added in the future can have its own level without affecting the root
- Child loggers (`yate.lsp`, `yate.editor_view.editor`…) are obtained via
  `get_logger(__name__)`, automatically propagating to the root logger's handlers
  (the root logger has `propagate=False`, so records never leak to root/stderr and pollute the TUI)
- Disable then re-enable / repeated `install()`: remove existing non-Null handlers before
  attaching; idempotent

### 2.5 Integration Point: `main()` in `yate/cli.py`

Uses **two-phase initialization**, balancing "observable early in startup" with
"yaterc priority":

```python
def main(argv=None):
    from yate import crash
    crash.install()

    from yate import tracing
    tracing.install()          # Phase 1: reads environment variables only (zero config, immediately usable)

    parser = build_parser()
    args = parser.parse_args(argv)
    # ... early-exit commands (--version etc.) unchanged ...

    # cleanup_defaults branch (cli.py:200-218): tracing.uninstall() sits alongside
    # crash.uninstall(), both inside the if args.include_data: block — handlers are
    # closed only when the user explicitly asks to delete data/
    if args.cleanup_defaults:
        if args.include_data:
            crash.uninstall()
            tracing.uninstall()    # Releases open handles under logs/, otherwise Windows blocks deletion
        # ... rest of the cleanup flow unchanged ...

    config = load_config(rc_paths)
    tracing.install(config=config)   # Phase 2: merges yaterc values (env-decided ones are not overridden)
```

- Phase 1 lets `YATE_TRACE=1 yate file` also capture logs from rc parsing and theme loading
- Parameter design of `install()`: `install(config: YateConfig | None = None)`;
  when `config is None` it reads env only; when given, values merge per the 2.2 priority, and
  **options explicitly set by env are not overridden by rc** (the second call only fills in or
  adjusts; a switch already decided by env does not flip)
- `--cleanup-defaults --include-data` path: `tracing.uninstall()` sits alongside
  `crash.uninstall()` under the same condition (`if args.include_data:`), because tracing only
  writes under `logs/`; non-include-data cleanup does not touch handlers (same philosophy as crash)

### 2.6 Configuration System Changes: `yate/config.py`

1. **`_KNOWN_OPTIONS`** (the tuple at config.py:48-51) gains two entries, right after the
   existing ones:
   ```python
   _KNOWN_OPTIONS = (
       "keymap", "theme", "tab_width", "use_spaces",
       "shell", "terminal_height", "show_hidden",
       "yate_trace", "yate_trace_level",        # ← new
   )
   ```
2. **`YateConfig`** dataclass (config.py:77-110): insert after the `show_hidden` field and
   before the extension path fields:
   ```python
   #: Runtime trace log switch (off by default). yaterc: yate_trace = True
   yate_trace: bool = False
   #: Runtime trace log level, aligned with logging's built-in level names (default DEBUG).
   yate_trace_level: str = "DEBUG"
   ```
3. **`_extract_options()`** (config.py:306 onward): add two blocks after the `tab_width`
   validation, in the same style:
   ```python
   yate_trace_val = options.get("yate_trace")
   if yate_trace_val is not None:
       if isinstance(yate_trace_val, bool):
           config.yate_trace = yate_trace_val
       else:
           config.errors.append(
               f"yate_trace must be True or False, got {yate_trace_val!r}"
           )

   yate_trace_level_val = options.get("yate_trace_level")
   if yate_trace_level_val is not None:
       if isinstance(yate_trace_level_val, str) and (
           yate_trace_level_val.strip().upper()
       ) in {"DEBUG", "INFO", "WARNING", "ERROR", "CRITICAL"}:
           config.yate_trace_level = yate_trace_level_val.strip().upper()
       else:
           config.errors.append(
               "yate_trace_level must be one of "
               "DEBUG/INFO/WARNING/ERROR/CRITICAL, "
               f"got {yate_trace_level_val!r}"
           )
   ```

### 2.7 Initial Log Instrumentation (First Batch)

Not a full rollout this time; only the **highest-debug-value** seed points, to be expanded
later as needed:

| Module | Instrumentation content |
|------|----------|
| `cli.py` | Startup argv, rc source list, resolved switches (keymap/theme/trace…) |
| `app.py` | Document open/close/save (path + duration), exit |
| `services/extensions.py` | Per-extension load start/success/failure (exception stack via `log.exception`) |
| `editor_lsp/manager.py` | Server start/exit, registration and autostart decisions |
| `crash.py` | On excepthook trigger, also write a `log.exception` copy (log and .err back each other up) |

Uniform way to obtain a logger: `log = tracing.get_logger(__name__)` (yielding
`yate.editor_lsp.manager` etc.).

### 2.8 Documentation and Observability Accompaniments

- `yate/yaterc.example`: new commented-out example section (commented out by default):

```python
# Debug trace log (~/.yate/data/logs/). Off by default; env vars
# YATE_TRACE / YATE_TRACE_LEVEL override these per-session.
# yate_trace = True
# yate_trace_level = "DEBUG"      # DEBUG | INFO | WARNING | ERROR | CRITICAL
```

- `yate/docs/yaterc.en.md` / `yaterc.zh.md`: add option descriptions
- CHANGELOG: add entries per project convention (en/zh)

---

## 3. Technical Notes

### 3.1 Relationship and Difference from Crash Diagnostics

| | `crash.py` | `tracing.py` |
|---|---|---|
| Trigger | Always installed | Off by default |
| Content | Fatal error tracebacks | Full runtime timeline |
| File | `~/.yate/data/crash-*.err` (deleted on healthy exit) | `~/.yate/data/logs/yate-*.log` (kept) |
| Writer | faulthandler writes fd directly / excepthook | `logging.FileHandler` |

The two are complementary: crash covers "ugly deaths", trace covers "alive but wrong".
`logs/` lives under `data/` alongside crash reports, so `--cleanup-defaults --include-data`
can clean both up together.

### 3.2 Level Alignment Details

- Switch and level are **independent**: `YATE_TRACE=1` with no level set → DEBUG;
  setting only `YATE_TRACE_LEVEL` without enabling the switch → no-op (level stored but unused)
- `setLevel` only on the `"yate"` root logger; no per-child-logger levels, guaranteeing
  a single `resolve_level` semantic
- Use `logging.FileHandler` (not a StreamHandler wrapping a file object),
  making it easy to `close()` and release Windows handles

### 3.3 Robustness Design

| Risk | Mitigation |
|------|----------|
| `logs/` creation fails / file not writable | `try/except OSError` → print one stderr warning; editor starts normally |
| Repeated `install()` | Idempotent: remove old handlers first, then decide whether to attach |
| Phase 2 accidentally flips a switch already decided by env | When env returns `True/False` it counts as "decided"; rc values do not override; only `None` adopts rc |
| Windows handles blocking `data/` deletion | `uninstall()` closes handlers; cleanup path calls it first |
| Logging call throwing an exception and affecting editing | `logging` already swallows handler exceptions (except in `raiseExceptions` scenarios); instrumentation is not placed at critical assertions on hot paths |
| Multiple instances started in the same second collide on file names | Append mode + session header (with pid) |

### 3.4 Performance

When off by default, `log.debug(...)` only passes the logger-level check (the `disabled`
fast path) — no formatting, no I/O; when enabled, `FileHandler` is line-buffered, and
instrumentation on editor interactive paths is capped at INFO and below in frequency
(no per-keystroke debug).

---

## 4. Implementation Steps

### Step 1: Create `yate/tracing.py`

Core skeleton:

```python
"""Runtime trace logging for yate (off by default).

Enabled via the YATE_TRACE / YATE_TRACE_LEVEL environment variables or
the yate_trace / yate_trace_level yaterc options; writes timestamped
files under ~/.yate/data/logs/. Best-effort like yate.crash: a broken
logs directory never blocks startup.
"""

from __future__ import annotations

import atexit
import logging
import os
import sys
from datetime import datetime
from pathlib import Path
from typing import Optional

from yate import __version__

LOGGER_NAME = "yate"
LOG_PREFIX = "yate-"
LOG_SUFFIX = ".log"
DEFAULT_LEVEL = "DEBUG"
_LEVEL_NAMES = ("DEBUG", "INFO", "WARNING", "ERROR", "CRITICAL")

_ON_VALUES = {"1", "true", "yes", "on"}
_OFF_VALUES = {"0", "false", "no", "off"}

_logger = logging.getLogger(LOGGER_NAME)
_logger.addHandler(logging.NullHandler())   # library best practice: silent by default
_logger.propagate = False                   # never leak to root/stderr and pollute the TUI


def logs_dir() -> Path:
    """Return (creating if needed) ~/.yate/data/logs/.

    Reuses :func:`yate.crash.crash_data_dir` so tracing lives under the
    same root as crash reports (``--cleanup-defaults --include-data``
    removes both; user-setup creates ``data/``).
    """
    from yate import crash as _crash  # imported only on first call

    directory = _crash.crash_data_dir() / "logs"
    directory.mkdir(parents=True, exist_ok=True)
    return directory


def get_logger(suffix: Optional[str] = None) -> logging.Logger:
    """The shared 'yate' logger, or a child like 'yate.editor_lsp'."""
    if suffix:
        return logging.getLogger(f"{LOGGER_NAME}.{suffix.lstrip('.')}")
    return _logger


def resolve_level(raw: str) -> Optional[int]:
    """Map a level name (case-insensitive) to its logging value."""
    name = raw.strip().upper()
    if name in _LEVEL_NAMES:
        return getattr(logging, name)
    return None


def env_trace() -> Optional[bool]:
    value = os.environ.get("YATE_TRACE", "").strip().lower()
    if not value:
        return None
    if value in _ON_VALUES:
        return True
    if value in _OFF_VALUES:
        return False
    print(f"yate: ignoring unrecognized YATE_TRACE={value!r}", file=sys.stderr)
    return None


def env_level() -> Optional[str]:
    value = os.environ.get("YATE_TRACE_LEVEL", "").strip()
    if not value:
        return None
    if resolve_level(value) is None:
        print(
            f"yate: ignoring unrecognized YATE_TRACE_LEVEL={value!r}",
            file=sys.stderr,
        )
        return None
    return value.upper()


def is_enabled() -> bool:
    return any(
        not isinstance(h, logging.NullHandler) for h in _logger.handlers
    )


def install(config=None) -> bool:
    """(Re)configure tracing from env vars plus an optional YateConfig."""
    trace = env_trace()
    if trace is None and config is not None:
        trace = config.yate_trace
    level_name = env_level() or (
        config.yate_trace_level if config is not None else DEFAULT_LEVEL
    ) or DEFAULT_LEVEL
    level = resolve_level(level_name) or logging.DEBUG

    # Two-phase idempotence: in phase 2 (config available) if an active handler
    # already exists (enabled in phase 1), only update the level and do not
    # recreate the file — avoiding early logs between phase 1 and phase 2 being
    # dropped into an orphan file.
    existing = [h for h in _logger.handlers
                if not isinstance(h, logging.NullHandler)]
    if existing and trace:
        existing[0].setLevel(level)
        return True
    # First install or previously disabled: recreate.
    for handler in existing:
        _logger.removeHandler(handler)
        handler.close()
    if not trace:
        return False
    try:
        path = logs_dir() / (
            f"{LOG_PREFIX}{datetime.now():%Y%m%d-%H%M%S}{LOG_SUFFIX}"
        )
        handler = logging.FileHandler(
            path, mode="a", encoding="utf-8", delay=False,  # the session header must be visible immediately
        )
        handler.setFormatter(logging.Formatter(
            "%(asctime)s %(levelname)-7s %(name)s: %(message)s"
        ))
        handler.setLevel(level)
        _logger.addHandler(handler)
        _logger.setLevel(logging.DEBUG)   # filtering is done on the handler
    except (OSError, ImportError) as exc:
        print(f"yate: trace log unavailable: {exc}", file=sys.stderr)
        return False

    # Session header (aligned with the §2.3 format) — written before any business
    # log so the header is already on disk if a crash follows immediately.
    _logger.info("=== yate %s trace session ===", __version__)
    _logger.info("time: %s", datetime.now().isoformat(timespec='seconds'))
    _logger.info("pid: %d", os.getpid())
    _logger.info("cwd: %s", os.getcwd())
    _logger.info("argv: %r", sys.argv)
    _logger.info("python: %s on %s", sys.version.split()[0], sys.platform)
    _logger.info("trace level: %s", logging.getLevelName(level))
    _logger.info("-" * 48)
    try:
        handler.flush()
    except Exception:
        pass
    return True


def uninstall() -> None:
    """Close and remove file handlers (pre-deletion of ~/.yate/data)."""
    for handler in [h for h in _logger.handlers
                    if not isinstance(h, logging.NullHandler)]:
        _logger.removeHandler(handler)
        handler.close()

# Module-level registration (must come after uninstall's definition — a forward
# reference would raise NameError). Uninstall is idempotent when off by default
# (iterating an empty list returns immediately); the explicit uninstall() on the
# cleanup path remains the main entry point; atexit is only a fallback.
atexit.register(uninstall)
```

Key points:

- The root logger is `setLevel(DEBUG)`, with **filtering done on the handler** — a second
  handler (e.g. stderr) added in the future can have its own level without mutual interference
- `delay=False`: the file must be opened immediately, because a **multi-line session
  header** is written right after startup (`=== yate x.y.z trace session ===` / pid / cwd /
  argv / python version / level / separator line). After writing, `handler.flush()` is called
  proactively so the header is already on disk if a crash follows immediately
  (with `delay=True` the file is not opened until close, which cannot guarantee this)
- **Two-phase idempotence (cli.py calls it twice)**: when an active handler already exists,
  only `handler.setLevel(level)` is updated — **no close, no recreate, no session header
  rewrite** — avoiding early logs between phase 1 and phase 2 being dropped into an orphan
  file; only the first install or after handlers were uninstalled does it rebuild
- **atexit auto-close**: `atexit.register(uninstall)` at the end of the module (must come
  after `uninstall`'s definition — a forward reference would raise NameError); when off by
  default, uninstall is idempotent (iterating an empty list returns immediately); the explicit
  `uninstall()` on the cleanup path remains the main entry point
- **except covers ImportError**: `logs_dir()` lazily imports the crash module; the skeleton's
  try/except catches `(OSError, ImportError)` rather than only OSError, ensuring any crash
  module failure never blocks startup (the best-effort promise)
- `logs_dir()` internally reuses `yate.crash.crash_data_dir()`, ensuring crash and tracing
  share the `~/.yate/data/` root (uniformly deleted by cleanup)

### Step 2: Modify `yate/config.py`

Per 2.6: two entries in `_KNOWN_OPTIONS`, two `YateConfig` fields, and two validation blocks
in `_extract_options()` (`yate_trace` modeled on `use_spaces`, `yate_trace_level` modeled on
`keymap`'s enum validation, case-insensitive and normalized to uppercase).

### Step 3: Modify `yate/cli.py`

Per 2.5:

- After `crash.install()`, insert phase 1 `tracing.install()`
- After `load_config()`, insert phase 2 `tracing.install(config)`
- In the `--cleanup-defaults --include-data` branch, add `tracing.uninstall()` next to
  `crash.uninstall()`

### Step 4: First-Batch Instrumentation

Per 2.7, add `tracing.get_logger(__name__)` instrumentation in the 5 modules
(1–3 lines each; `log.exception` for extension load failures).
In `crash.py`'s `_excepthook`, append `tracing.get_logger().exception(...)`
(wrapped inside the existing `try/except`).

### Step 5: Documentation and Accompaniments

Per 2.8: `yaterc.example`, `docs/yaterc.*.md`, CHANGELOG entries.

### Step 6: Write Tests `tests/test_tracing.py`

Coverage (using the HOME isolation pattern of the existing `tests/test_isolation.py`,
monkeypatching `Path.home` / env):

- `resolve_level()`: the five level names in mixed case map correctly to numeric values;
  invalid values return `None`
- `env_trace()`: `1/true/YES/on` → True; `0/false/OFF` → False; unset/
  empty string → None; garbage values → None + stderr warning (capsys)
- `install()` off path: no file by default, `is_enabled()` is False,
  no stderr output whatsoever for `get_logger("x").debug(...)` (capsys)
- `install()` on path: creates `logs/` and the `.log` file; written records below the
  configured level are filtered, at/above are written; file name format is correct
- **Session header format** (aligned with §2.3): right after enabling, read the file's first
  line and assert `=== yate X.Y.Z trace session ===` exists and the `time:` / `pid:` / `cwd:` /
  `argv:` / `python:` / `trace level:` fields are all present
- **Readable immediately after flush**: right after install returns True, `open(path).read()`
  can see the session header's first line (proving the flush took effect; the header is not
  written only at close)
- `install()` idempotence: two consecutive calls yield only one file handler (no duplicate records)
- `install(config=...)` priority: env=True + rc=False → on; env=False +
  rc=True → off; env unset + rc=True → on; invalid rc levels are already intercepted at the
  config layer
- `uninstall()`: after closing, `is_enabled()` is False and the log file can be deleted
  (Windows handle release)
- **atexit fallback**: monkeypatch `atexit` to trigger immediately (rather than waiting for
  real process exit) and assert that `is_enabled()` becomes False after the atexit registration
  (testing that the `atexit.register(uninstall)` path does not depend on real process exit)
- `logs_dir()` creation failure (monkeypatch `mkdir` to raise `OSError`) → install returns False,
  no exception raised, one stderr warning (capsys)
- `logs_dir()` depends on crash.crash_data_dir: monkeypatch `crash.crash_data_dir` to raise →
  install returns False (tracing should not import crash at module level; it should lazy-import)
- `tests/test_config.py` additions: valid/invalid value validation and error messages for
  `yate_trace` / `yate_trace_level`; `yate_trace` accepts `bool` and rejects `str`;
  `yate_trace_level` accepts mixed case and rejects non-enum strings

---

## 5. Verification Plan

### 5.1 Unit Tests

```powershell
python -m pytest tests/test_tracing.py tests/test_config.py tests/test_cli.py tests/test_crash.py -v
```

### 5.2 Enabling via Environment Variables (Manual)

```powershell
$env:YATE_TRACE = "1"; $env:YATE_TRACE_LEVEL = "DEBUG"
python -m yate README.md
# After exiting, inspect:
Get-Content "$HOME\.yate\data\logs\yate-*.log" -Tail 20
```

Expected: the file contains the session header and startup/document-open records.

### 5.3 Enabling via yaterc (Manual)

```powershell
# Temporary project rc:
Set-Content .\yaterc "yate_trace = True`nyate_trace_level = 'INFO'"
python -m yate .
```

Expected: a log is produced with level INFO (DEBUG records filtered out).

### 5.4 Verifying Off by Default

```powershell
Remove-Item Env:YATE_TRACE -ErrorAction SilentlyContinue
python -m yate .   # edit normally, exit
Test-Path "$HOME\.yate\data\logs"
```

Expected: no new log files are produced and the TUI shows no anomalies.

### 5.5 Priority Verification

```powershell
Set-Content .\yaterc "yate_trace = True"
$env:YATE_TRACE = "0"
python -m yate .   # Expected: no log (explicit env off beats rc)
```

### 5.6 Cleanup Path (Windows Handles)

```powershell
$env:YATE_TRACE = "1"
python -m yate --cleanup-defaults --include-data --force
```

Expected: `data/` (including `logs/`) deleted successfully with no `PermissionError`.

---

## 6. File Change List

| File | Action | Description |
|------|------|------|
| `yate/tracing.py` | Add | Core logging module (install/uninstall/get_logger/level resolution) |
| `yate/config.py` | Modify | `_KNOWN_OPTIONS` + two `YateConfig` fields + validation |
| `yate/cli.py` | Modify | Two-phase `tracing.install()`; cleanup-path `tracing.uninstall()` |
| `yate/crash.py` | Modify | Write a `logger.exception` entry inside excepthook |
| `yate/app.py` | Modify | Document open/close/save instrumentation |
| `yate/services/extensions.py` | Modify | Extension loading instrumentation |
| `yate/editor_lsp/manager.py` | Modify | Server lifecycle instrumentation |
| `yate/yaterc.example` | Modify | New commented example section |
| `yate/docs/yaterc.en.md` / `yaterc.zh.md` | Modify | Option documentation |
| `tests/test_tracing.py` | Add | Unit tests |
| `tests/test_config.py` | Modify | New option validation tests |
| `CHANGELOG.md` / `CHANGELOG.zh.md` | Modify | Entries |
| `.trae/documents/logs-impl-plan.md` | Add | This document |

---

## 7. Future Extension Directions

- **Retention policy**: clean up old logs at startup, keeping only the most recent N
  (e.g. 20) files
- **`:log` command / OutputScreen viewer**: tail-follow the current session log inside the TUI
- **per-module levels**: `yate_trace_level = {"yate.lsp": "DEBUG"}` or
  `YATE_TRACE_LEVEL="yate.lsp=debug,yate=info"` (logging supports per-logger levels)
- **Rotation**: switch to `logging.handlers.RotatingFileHandler` (by size)
- **Crash-linked prompt**: on next startup, detect the previous `crash-*.err` and
  automatically suggest enabling trace
