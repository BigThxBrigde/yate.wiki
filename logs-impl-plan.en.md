# Logging System Implementation Plan: Python logging to disk (YATE_TRACE)



> **Implementation status**: ↩️ Superseded — full review on 2026-10-05: the feature has landed, but not in `yate/tracing.py` as described here; it actually lives in `yate/logs.py`.

> ℹ️ This plan **has been superseded** and is kept only as historical record; please refer to the current source specified above.

>

> The runtime logging feature (`YATE_TRACE` / `YATE_TRACE_LEVEL` / `yate_trace` /

> `yate_trace_level`) has landed, but **not** in `yate/tracing.py`: it was unified

> with crash diagnostics into `yate/logs.py`, exposed as the singleton `tracing` (`TracingService`).

> Both thin wrappers `yate/tracing.py` and `yate/crash.py` have been deleted; callers

> now uniformly use `from yate.logs import tracing`.

>

> Therefore, in this document **§2.1 (new `yate/tracing.py`), §2.5 (`tracing.install(config)`),

> §2.7 (`crash.py` instrumentation), and the module names/paths in §6 file list are outdated**;

> the final design is authoritative per `unify-crash-tracing-plan.md`. Config validation,

> two-phase install, `uninstall` releasing handles (`--include-data`), `get_logger` /

> `resolve_level` / `env_trace` / `env_level`, `logs_dir()` and other behavior are

> implemented as described in this plan.



> Implement a debuggable logging system for yate based on Python's built-in `logging` framework.

> Logging is **off by default**, controlled via the environment variables `YATE_TRACE` /

> `YATE_TRACE_LEVEL` or the `yate_trace` / `yate_trace_level` options in yaterc, and when

> enabled, writes timestamped `.log` files under `~/.yate/data/logs/`.



---



## Differences from current implementation (write-back, 2026-09-22)



The tool has been implemented, but the **module ownership and call shape** differ from the main text; this subsection is authoritative:



- **Module**: not `yate/tracing.py`, but the unified module **`yate/logs.py`**:

  the `TracingService` class + module-level singleton `tracing`. Both thin wrappers

  `yate/crash.py` and `yate/tracing.py` have been deleted.

- **Signature**: `TracingService.install(yate_trace: bool | None = None,

  yate_trace_level: str | None = None) -> bool` — **no longer takes `YateConfig`**;

  `cli.py` passes the two scalars explicitly, and the level string is resolved internally

  via `resolve_level()`.

- **Two-phase**: phase 1 `install()` (env only); phase 2

  `tracing.configure(yate_trace=config.yate_trace,

  yate_trace_level=config.yate_trace_level)` — a thin alias that, when a handler already

  exists, only adjusts the level, without rebuilding the file or rewriting the session header.

- **Import style**: all call sites changed to `from yate.logs import crash, tracing`;

  `from yate import tracing` is no longer available.

- **§2.7 instrumentation**: the `log.exception` mirror inside `yate/crash.py`'s `excepthook`

  has been **deleted** (crash and tracing no longer reference each other); the remaining

  instrumentation (cli / app / extensions / LSP manager) is retained.

- **§2.4 / §6**: the module-level `_logger` became `TracingService._logger` (read-only

  property `root_logger`), `_file_handlers()` became the public `file_handlers()`; the

  `yate/tracing.py` and `yate/crash.py` entries in the file list should be replaced with `yate/logs.py`.

- **Test patch targets**: changed from `yate.tracing.*` / `yate.crash.*` to

  `yate.logs.*` (tests `test_tracing.py` / `test_crash.py` connect to the singleton directly).



Unchanged: `YATE_TRACE` / `YATE_TRACE_LEVEL`, yaterc `yate_trace` /

`yate_trace_level`, off by default, level resolution, `~/.yate/data/logs/yate-*.log` naming,

lazy file creation, `uninstall()` releasing handles before `--cleanup-defaults --include-data`,

and the `atexit` safety net. The final design is in `unify-crash-tracing-plan.md`.



---



## 1. Background and Goals



### 1.1 Current state



yate currently only has **crash diagnostics** (`yate/crash.py` → `~/.yate/data/crash-*.err`),

covering native crashes and uncaught exceptions, but **no regular runtime logging**:



- The `logging` module is not used; there are no `log.debug/info/...` instrumentation points within modules.

- Runtime problems (LSP startup failures, extension load exceptions, slow saves, broken completion, etc.)

  can only be reconstructed via `--diag` snapshots or user recollection, lacking a timeline-recovery means.

- crash-*.err is only retained when the process dies; normal runs leave no trace.



### 1.2 Goals



| Goal | Description |
|------|------|
| **Framework** | Python standard library `logging`, no third-party dependencies |
| **Off by default** | With no switch set: zero files, zero output, zero overhead (no handler means no I/O) |
| **Switch** | Environment variable `YATE_TRACE` or yaterc option `yate_trace` |
| **Level** | Environment variable `YATE_TRACE_LEVEL` or yaterc option `yate_trace_level`, aligned with `logging`'s built-in levels (DEBUG/INFO/WARNING/ERROR/CRITICAL) |
| **On-disk location** | `~/.yate/data/logs/yate-YYYYMMDD-HHMMSS-<pid>.log` (**verified 2026-09-28**: the pid suffix is now appended to the filename, see the naming note below) |
| **Zero intrusion** | Logging initialization failure (e.g. unwritable directory) does not affect editor startup (best-effort, same philosophy as `crash.py`) |



### 1.3 Non-goals (future extensibility directions)



- Log rotation / count-limit cleanup

- Structured (JSON) logging

- Command to view logs inside the terminal UI (`:log` / OutputScreen)

- per-module levels (e.g. `YATE_TRACE_LEVEL="yate.lsp=debug"`)



---



## 2. Design



### 2.1 New module: `yate/tracing.py`



On the same level as `crash.py` and `paths.py`, it is startup-time infrastructure and does not depend on the TUI.



| Function/Variable | Responsibility |
|-----------|------|
| `LOGGER_NAME = "yate"` | Application root logger name; all child loggers (`yate.lsp`, etc.) propagate to it |
| `logs_dir()` | Return and create `~/.yate/data/logs/` |
| `get_logger(name=None)` | Return `logging.getLogger("yate" or "yate.<name>")`, for modules to obtain a logger |
| `resolve_level(raw)` | Parse `"debug"`/`"INFO"`/`"WARNING"`... (case-insensitive) into a `logging` numeric level (10/20/30/40/50); illegal values return `None` |
| `env_trace()` | Read `YATE_TRACE`: return `True`/`False`/`None` (unset or unrecognizable value) |
| `env_level()` | Read `YATE_TRACE_LEVEL`: return the level name or `None` |
| `install(config=None)` | Main entry: two-phase call — when no config, only look at env; when `YateConfig` is passed, merge per the §2.2 priority, env explicit values are not overridden by rc; idempotent |
| `uninstall()` | Close and remove handlers (called before `--cleanup-defaults --include-data` deletes `data/`, because on Windows an open handle blocks directory deletion — same reasoning as `crash.uninstall()`) |
| `is_enabled()` | Whether it is currently enabled (idempotent check, for test assertions) |



### 2.2 Configuration sources and priority



Three sources, **priority from high to low** (environment variables are session-level overrides, with the same semantics as CLI flags overriding yaterc):



```

Environment variables YATE_TRACE / YATE_TRACE_LEVEL

        │  if unset ↓

yaterc options yate_trace / yate_trace_level (project rc overrides user rc, same as existing rc merge rules)

        │  if unset ↓

Default: off; if on but no level specified, DEBUG

```



**`YATE_TRACE` values** (case-insensitive):



| Value | Semantics |
|----|------|
| `1` / `true` / `yes` / `on` | On |
| `0` / `false` / `no` / `off` | Explicitly off (overrides `yate_trace = True` in yaterc) |
| Unset / empty string | Leave it to yaterc to decide |
| Other non-empty value | Treated as unset; print a warning to stderr then fall back to yaterc |



**`YATE_TRACE_LEVEL` / `yate_trace_level` values**: aligned with `logging`'s built-in level names

(case-insensitive): `DEBUG`(10) / `INFO`(20) / `WARNING`(30) / `ERROR`(40) / `CRITICAL`(50).

Illegal values do not crash: the env source falls back to default DEBUG and warns; the yaterc

source is recorded in `config.errors` (shown on the message line at startup, consistent with

existing option validation).



### 2.3 File layout



```

~/.yate/data/logs/yate-20260920-101530.log

```



- Naming: `yate-YYYYMMDD-HHMMSS-<pid>.log` (consistent in style with `crash-YYYYMMDD-HHMMSS-<pid>.err`).

  **(verified 2026-09-28)** both have had a **pid suffix** appended (`yate/logs.py:561-564` and `:424,432-435`):

  a second-resolution timestamp cannot distinguish two processes started in the same second, and

  both trace/crash files are opened in `"w"` mode, so a same-name file would let the latter truncate the former.

- Open in **append mode** (`mode="a"`): a second instance started within the same second reuses the file rather than failing/overwriting.

- Each process startup first writes a **session header** (with pid to distinguish multiple sessions in the same file):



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



### 2.4 Logger tree and the off-by-default implementation



```python

_logger = logging.getLogger("yate")

_logger.addHandler(logging.NullHandler())

_logger.propagate = False

# ... function definitions omitted; module end has atexit.register(uninstall) as a safety net ...

```



- Default (off): the `"yate"` logger only has a `NullHandler`; any `log.debug(...)` call

  incurs no I/O, no output, and the TUI display is unaffected.

- On: `install()` attaches a `FileHandler` to the `"yate"` logger and **keeps the root logger at DEBUG**,

  with filtering done entirely on the handler (`handler.setLevel(level)`) — adding a second handler

  (e.g. stderr) later allows each to set its own level without affecting the root.

- Child loggers (`yate.lsp`, `yate.editor_view.editor`...) are obtained via `get_logger(__name__)`,

  automatically propagating to the root logger's handler (root logger `propagate=False`, never

  leaking to root/stderr and polluting the TUI).

- Turning off then on / repeated `install()`: first remove the existing non-Null handler then attach,

  idempotent.



### 2.5 Integration point: `main()` in `yate/cli.py`



Adopt **two-phase initialization**, balancing "observable early in startup" with "yaterc priority":



```python

def main(argv=None):

    from yate import crash

    crash.install()



    from yate import tracing

    tracing.install()          # Phase 1: env vars only (zero config, immediately usable)



    parser = build_parser()

    args = parser.parse_args(argv)

    # ... early-exit commands (--version, etc.) unchanged ...



    # cleanup_defaults branch (cli.py:200-218): tracing.uninstall() is on equal footing with

    # crash.uninstall(), both inside the if args.include_data: block — handlers are only closed

    # when the user explicitly wants to delete data/

    if args.cleanup_defaults:

        if args.include_data:

            crash.uninstall()

            tracing.uninstall()    # release the open handle under logs/, otherwise Windows blocks deletion

        # ... rest of cleanup flow unchanged ...



    config = load_config(rc_paths)

    tracing.install(config=config)   # Phase 2: merge yaterc values (already-decided env not overridden)

```



- Phase 1 lets `YATE_TRACE=1 yate file` also capture logs from the rc parsing and theme loading stages.

- `install()` parameter design: `install(config: YateConfig | None = None)`;

  when `config is None` only env is read; when passed, merge by the §2.2 priority, and **items

  explicitly set by env are not overridden by rc** (the second call only completes/adjusts; a switch

  already decided by env is not flipped).

- `--cleanup-defaults --include-data` path: `tracing.uninstall()` is on equal footing with

  `crash.uninstall()`, same condition (`if args.include_data:`), because tracing only writes

  under `logs/`; non-include-data cleanup does not touch the handler (same philosophy as crash).



### 2.6 Configuration system changes: `yate/config.py`



1. **`_KNOWN_OPTIONS`** (the tuple at config.py:48-51) adds two entries, right after the existing ones:

   ```python

   _KNOWN_OPTIONS = (

       "keymap", "theme", "tab_width", "use_spaces",

       "shell", "terminal_height", "show_hidden",

       "yate_trace", "yate_trace_level",        # ← new

   )

   ```

2. **`YateConfig`** dataclass (config.py:77-110) inserts after the `show_hidden` field, before the extension-path fields:

   ```python

   #: Runtime log switch (off by default). yaterc: yate_trace = True

   yate_trace: bool = False



   #: Runtime log level, aligned with logging's built-in level names (default DEBUG).

   yate_trace_level: str = "DEBUG"

   ```

3. **`_extract_options()`** (from config.py:306) adds two blocks after the `tab_width` validation block, in the same style:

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



### 2.7 Initial log instrumentation (first batch)



Not a full rollout this time; only add the **most debug-value** seed points, extended later as needed:



| Module | Instrumentation content |
|------|----------|
| `cli.py` | Startup argv, rc source list, resolved switches (keymap/theme/trace…) |
| `app.py` | Document open/close/save (path + elapsed time), exit |
| `services/extensions.py` | Each extension's load start/success/failure (exception stack `log.exception`) |
| `editor_lsp/manager.py` | server start/exit, registration and auto-start decisions |
| `crash.py` | On excepthook trigger, also write one `log.exception` (logs and .err back each other up) |



Uniform logger access: `log = tracing.get_logger(__name__)` (yielding `yate.editor_lsp.manager`, etc.).



### 2.8 Documentation and observability配套



- `yate/yaterc.example`: add a commented example section (commented out by default):



```python

# Debug trace log (~/.yate/data/logs/). Off by default; env vars

# YATE_TRACE / YATE_TRACE_LEVEL override these per-session.

# yate_trace = True

# yate_trace_level = "DEBUG"      # DEBUG | INFO | WARNING | ERROR | CRITICAL

```



- `yate/docs/yaterc.en.md` / `yaterc.zh.md`: add option descriptions

- CHANGELOG: add entries per project convention (en/zh)



---



## 3. Technical points



### 3.1 Relationship and differences with crash diagnostics



| | `crash.py` | `tracing.py` |
|---|---|---|
| Trigger | Always installed | Off by default |
| Content | Fatal error traceback | Full runtime timeline |
| File | `~/.yate/data/crash-*.err` (deleted on clean exit) | `~/.yate/data/logs/yate-*.log` (retained) |
| Writer | faulthandler writes fd directly / excepthook | `logging.FileHandler` |



The two complement each other: crash covers "died ugly", trace covers "alive but wrong".

`logs/` sits under `data/` alongside the crash report, and `--cleanup-defaults --include-data`

cleans both up together.



### 3.2 Level alignment details



- Switch and level are **independent**: `YATE_TRACE=1` with level unset → DEBUG;

  only `YATE_TRACE_LEVEL` set but switch off → no-op (level stored but unused).

- Only `setLevel` on the `"yate"` root logger; never set a level on child loggers,

  ensuring `resolve_level` semantics stay unique.

- Use `logging.FileHandler` (not StreamHandler wrapping a file object),

  to ease `close()` releasing the Windows handle.



### 3.3 Robustness design



| Risk | Mitigation |
|------|----------|
| `logs/` creation fails / file unwritable | `try/except OSError` → print one stderr warning, editor starts normally |
| Repeated `install()` | Idempotent: remove old handler first, then decide whether to attach |
| Phase 2 unexpectedly flips a switch already decided by env | When env returns `True/False`, treat as "decided", rc value does not override; only `None` adopts rc |
| Windows handle blocks `data/` deletion | `uninstall()` closes handlers, called first in the cleanup path |
| A log call itself throws and affects editing | `logging` already swallows handler exceptions (except `raiseExceptions` scenarios); don't place instrumentation at critical assertions in hot paths |
| Same-second multi-instance filename conflict | Append mode + session header (with pid) |



### 3.4 Performance



With default off, `log.debug(...)` only undergoes a logger-level check (the `disabled` fast path),

no formatting, no I/O; when on, `FileHandler` is line-buffered, and instrumentation on the editor

interaction path is kept at INFO and below in frequency (no per-keystroke debug).



---



## 4. Implementation steps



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

_logger.addHandler(logging.NullHandler())   # library best practice: quiet by default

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



    # Two-phase idempotency: in phase 2 (config present), if an active handler already

    # exists (phase 1 already turned on), only update the level, without rebuilding the

    # file — to avoid early logs between phase 1 and phase 2 being dropped into an orphan file.

    existing = [h for h in _logger.handlers

                if not isinstance(h, logging.NullHandler)]

    if existing and trace:

        existing[0].setLevel(level)

        return True

    # First install, or previously turned off: rebuild.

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

            path, mode="a", encoding="utf-8", delay=False,  # session header needs to be visible immediately

        )

        handler.setFormatter(logging.Formatter(

            "%(asctime)s %(levelname)-7s %(name)s: %(message)s"

        ))

        handler.setLevel(level)

        _logger.addHandler(handler)

        _logger.setLevel(logging.DEBUG)   # filtering done on the handler

    except (OSError, ImportError) as exc:

        print(f"yate: trace log unavailable: {exc}", file=sys.stderr)

        return False



    # Session header (aligned with §2.3 format) — before any business logs, so that if a

    # crash happens immediately it is already on disk.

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



# Module-level registration (must be after uninstall is defined — a forward reference

# would raise NameError). Idempotent when off by default (iterating an empty list returns);

# the explicit uninstall() in the cleanup path remains the main entry, atexit is just a fallback.

atexit.register(uninstall)

```



Key points:



- Root logger `setLevel(DEBUG)`, **filtering done on the handler** — adding a second

  handler later (e.g. stderr) lets each set its own level without interference.

- `delay=False`: the file must be opened immediately, because multiple lines of the

  **session header** are written right after startup

  (`=== yate x.y.z trace session ===` / pid / cwd / argv / python version / level / separator line).

  After writing, proactively `handler.flush()` to ensure the header is on disk if a crash

  happens immediately (`delay=True` doesn't open the file until close, which cannot achieve this).

- **Two-phase idempotency (cli.py calls twice)**: when an active handler already exists, only

  `handler.setLevel(level)` is updated, **not closed, not rebuilt, not rewritten session header** —

  to avoid early logs between phase 1 and phase 2 being dropped into an orphan file; rebuild only

  on the first install or when the handler has already been uninstalled.

- **atexit auto-close**: module end `atexit.register(uninstall)` (must be after `uninstall`

  is defined — a forward reference would raise NameError); when off by default, uninstall is

  idempotent (iterating an empty list returns); the explicit `uninstall()` in the cleanup path

  remains the main entry.

- **except covers ImportError**: `logs_dir()` lazily imports the crash module; the skeleton's

  try/except catches `(OSError, ImportError)` rather than only OSError, ensuring any crash

  module failure does not block startup (best-effort promise).

- `logs_dir()` internally reuses `yate.crash.crash_data_dir()`, ensuring crash and tracing

  share the `~/.yate/data/` root (cleanup deletes both together).



### Step 2: Modify `yate/config.py`



Per 2.6: two entries in `_KNOWN_OPTIONS`, two fields in `YateConfig`, two validation blocks in

`_extract_options()` (`yate_trace` follows `use_spaces`, `yate_trace_level` follows `keymap`'s

enum validation, case-insensitive and normalized to upper case).



### Step 3: Modify `yate/cli.py`



Per 2.5:



- Insert phase 1 `tracing.install()` after `crash.install()`

- Insert phase 2 `tracing.install(config)` after `load_config()`

- Add `tracing.uninstall()` next to `crash.uninstall()` in the `--cleanup-defaults --include-data` branch



### Step 4: First-batch instrumentation



Per 2.7, add `tracing.get_logger(__name__)` instrumentation in 5 modules

(1–3 lines each; `log.exception` for extension load failures).

In `crash.py`'s `_excepthook`, append `tracing.get_logger().exception(...)`

(wrapped inside the existing `try/except`).



### Step 5: Documentation and配套



Per 2.8: `yaterc.example`, `docs/yaterc.*.md`, CHANGELOG entries.



### Step 6: Write tests `tests/test_tracing.py`



Cover (cooperating with the existing `tests/test_isolation.py` HOME isolation mode, monkeypatch

`Path.home` / env):



- `resolve_level()`: the five level names in mixed case correctly map to numeric values; illegal values return `None`

- `env_trace()`: `1/true/YES/on` → True; `0/false/OFF` → False; unset/empty string → None; garbage value → None + stderr warning (capsys)

- `install()` off path: by default no file, `is_enabled()` is False, no stderr output from `get_logger("x").debug(...)` (capsys)

- `install()` on path: creates `logs/` and the `.log` file; records with a level below the set value are filtered, equal/above are written; filename format is correct

- **Session header format** (aligned with §2.3): right after enabling, read the first line of the file and assert

  `=== yate X.Y.Z trace session ===` exists, and `time:` / `pid:` / `cwd:` /

  `argv:` / `python:` / `trace level:` fields are all present

- **Readable immediately after flush**: right after install returns True, `open(path).read()`

  can see the first line of the session header (proving flush took effect, not waiting for close to land)

- `install()` idempotent: two consecutive calls result in only one file handler (no duplicate records)

- `install(config=...)` priority: env=True + rc=False → on; env=False + rc=True → off;

  env unset + rc=True → on; illegal rc level already intercepted at the config layer

- `uninstall()`: after closing, `is_enabled()` is False, the log file can be deleted

  (Windows handle released)

- **atexit fallback**: monkeypatch `atexit` to trigger it immediately (instead of truly waiting

  for process exit), assert that after atexit registration `is_enabled()` becomes False (the

  `atexit.register(uninstall)` path does not depend on a real process exit)

- `logs_dir()` creation failure (monkeypatch `mkdir` to raise `OSError`) → install returns False,

  no exception raised, one warning on stderr (capsys)

- `logs_dir()` depends on crash.crash_data_dir: monkeypatch `crash.crash_data_dir` to raise

  → install returns False (tracing should not import crash at module level, should lazily import)

- `tests/test_config.py` additions: `yate_trace` / `yate_trace_level` valid/invalid value

  validation and error messages; `yate_trace` accepts `bool`, rejects `str`;

  `yate_trace_level` accepts mixed case, rejects non-enum strings



---



## 5. Verification plan



### 5.1 Unit tests



```powershell

python -m pytest tests/test_tracing.py tests/test_config.py tests/test_cli.py tests/test_crash.py -v

```



### 5.2 Enable via environment variable (manual)



```powershell

$env:YATE_TRACE = "1"; $env:YATE_TRACE_LEVEL = "DEBUG"

python -m yate README.md

# after exit, inspect:

Get-Content "$HOME\.yate\data\logs\yate-*.log" -Tail 20

```



Expected: file contains the session header and startup/document-open records.



### 5.3 Enable via yaterc (manual)



```powershell

# temporary project rc:

Set-Content .\yaterc "yate_trace = True`nyate_trace_level = 'INFO'"

python -m yate .

```



Expected: logs are produced with level INFO (DEBUG records filtered out).



### 5.4 Off-by-default verification



```powershell

Remove-Item Env:YATE_TRACE -ErrorAction SilentlyContinue

python -m yate .   # edit normally, exit

Test-Path "$HOME\.yate\data\logs"

```



Expected: no new log file produced, no abnormal output on the TUI.



### 5.5 Priority verification



```powershell

Set-Content .\yaterc "yate_trace = True"

$env:YATE_TRACE = "0"

python -m yate .   # expected: no logs (env explicit off overrides rc)

```



### 5.6 cleanup path (Windows handle)



```powershell

$env:YATE_TRACE = "1"

python -m yate --cleanup-defaults --include-data --force

```



Expected: `data/` (including `logs/`) deleted successfully, no `PermissionError`.



---



## 6. File change list



| File | Operation | Description |
|------|------|------|
| `yate/tracing.py` | Added | Core logging module (install/uninstall/get_logger/level parsing) |
| `yate/config.py` | Modified | `_KNOWN_OPTIONS` + two `YateConfig` fields + validation |
| `yate/cli.py` | Modified | Two-phase `tracing.install()`; `tracing.uninstall()` in cleanup path |
| `yate/crash.py` | Modified | Write one `logger.exception` synchronously inside excepthook |
| `yate/app.py` | Modified | Document open/close/save instrumentation |
| `yate/services/extensions.py` | Modified | Extension load instrumentation |
| `yate/editor_lsp/manager.py` | Modified | server lifecycle instrumentation |
| `yate/yaterc.example` | Modified | New commented example section |
| `yate/docs/yaterc.en.md` / `yaterc.zh.md` | Modified | Option documentation |
| `tests/test_tracing.py` | Added | Unit tests |
| `tests/test_config.py` | Modified | New option validation tests |
| `CHANGELOG.md` / `CHANGELOG.zh.md` | Modified | Entries |
| `.trae/documents/logs-impl-plan.md` | Added | This document |



---



## 7. Future extensibility directions



- **Retention policy**: clean up old logs at startup, keeping only the most recent N (e.g. 20) files

- **`:log` command / OutputScreen viewing**: tail-follow the current session log inside the TUI

- **per-module level**: `yate_trace_level = {"yate.lsp": "DEBUG"}` or

  `YATE_TRACE_LEVEL="yate.lsp=debug,yate=info"` (logging supports per-logger levels)

- **Rotation**: switch to `logging.handlers.RotatingFileHandler` (by size)

- **Crash-linked hint**: on next startup, if a previous `crash-*.err` is detected, automatically suggest enabling trace
