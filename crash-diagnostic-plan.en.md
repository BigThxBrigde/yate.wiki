# Crash Diagnostics Integration Plan: faulthandler + excepthook to Disk

> **Implementation status (re-checked 2026-09-22): ✅ Implemented.**
>
> Crash diagnostics now live in the unified logging module `yate/logs.py::CrashService`
> (singleton `crash`); the `yate/crash.py` thin shell has been deleted. This document
> (the "current" descriptions from §2 onward) is essentially consistent with the code;
> for the final design and implementation details, refer to `unify-crash-tracing-plan.md`.

> Integrate `faulthandler` and a custom `sys.excepthook` into yate so that when the
> process exits abnormally (native crash / uncaught Python exception), diagnostic logs
> are written to timestamped `.err` files under `~/.yate/data/`, making it easy to
> quickly locate problems after the fact.

> **Status: Implemented.** A subsequent refactor merged crash diagnostics and run
> logging into a unified module `yate/logs.py` (two mutually non-referencing singletons,
> `CrashService` + `TracingService`); this document has been rewritten against the
> current code; for differences from the first draft, see §8.
>
> Sister documents: `logs-impl-plan.md` (run logging `YATE_TRACE`),
> `unify-crash-tracing-plan.md` (the design after unifying the two services).

---

## 1. Background and Goals

### 1.1 Starting state (before implementation, historical record)

At the time, yate had **no** crash diagnostic mechanism at all:

- `faulthandler` was not imported
- `sys.excepthook` was not set
- The `logging` module was not used

When the process exited due to a native crash (segfault, SIGABRT, etc.) or an uncaught
Python exception, diagnostic information was lost as soon as the terminal closed; the
user could only describe symptoms and had no traceback to provide.

### 1.2 Goals and how they were met

| Goal | How it was met (current code) |
|------|----------------------|
| **native crash**: Python tracebacks of all threads written to disk | `faulthandler.enable(file=handle, all_threads=True)`; the handle is **eagerly opened** at `install()` time (reliable file I/O is impossible during a crash) |
| **uncaught Python exception**: appended to the same file | `sys.excepthook = CrashService._excepthook`, which writes `=== uncaught Python exception ===` + a traceback block, then **chains back to the original hook** |
| **file location** | `~/.yate/data/crash-YYYYMMDD-HHMMSS-<pid>.err` (`build_err_path()`) **(verified 2026-09-28: the file name now has a pid suffix appended, see §2.3)** |
| **zero intrusion**: diagnostic failures do not affect startup | If the directory/handle is unusable → fall back to `faulthandler.enable(sys.stderr)` and return directly; the `excepthook` swallows all exceptions internally with `try/except` |
| *(new)* healthy exits leave no garbage | `atexit` → `cleanup_on_exit()`: closes the handle and deletes a header-only report if no exception was ever recorded |
| *(new)* Windows handles can be released | `uninstall()`: `faulthandler.disable()` + `cleanup_on_exit()`; `yate --cleanup-defaults --include-data` calls it first, otherwise the open handle makes deleting `data/` fail |

---

## 2. Design

### 2.1 Module placement (current)

The implementation lives in **`yate/logs.py`**: the `CrashService` class + the module-level
singleton `crash`. Callers take the singleton directly: `from yate.logs import crash` →
`crash.install()`; module-level pure functions are imported by name
(`from yate.logs import crash, crash_data_dir` → `crash_data_dir()`). The
`yate/crash.py` thin shell, which existed briefly, was deleted in the final version (see §8).

| First-draft design (`yate/crash.py` module-level) | Current |
|------------------------------------|------|
| `crash_data_dir()` | Still a **module-level pure function** (`yate/logs.py`); `yate/diagnostics.py` and tests import it by name |
| `_err_file_path()` | `CrashService.build_err_path(directory, now=None)` |
| `_write_header()` | `CrashService._write_header(handle)` → reuses `build_session_header(title=f"yate {__version__} crash report")` (the same constructor as the trace header, byte-identical output) |
| `install()` | `CrashService.install()` (idempotent, returns `None`), invoked via the singleton |
| module-level `_err_file` / `_err_path` / `_crashed` / `_original_excepthook` | Instance attributes of the class, paired with public read-only properties `err_file` / `err_path` / `had_crash` / `original_excepthook` |
| `_excepthook` / `_cleanup_on_exit` (closures/private functions) | Instance methods `_excepthook()` / `cleanup_on_exit()` (the latter is public, for atexit and tests) |
| *(new)* | `uninstall()`, `current_path()` / `current_crash_file()`, `is_enabled()` |

There is only one rule for how to call things: **objects come from `yate.logs`**
(`from yate.logs import crash`), while **constants and pure functions are imported by
name** (`crash_data_dir`, `LEVEL_NAMES`, `resolve_level` …) —
they were never members of the singleton in the module to begin with
(`crash.crash_data_dir()` no longer exists). With the thin shell deleted, each API has
exactly one address, eliminating the "sometimes `logs.xxx`, sometimes the thin shell"
confusion.

### 2.2 Integration points

```python
# at the very top of main() in yate/cli.py
from yate.logs import crash, tracing

crash.install()          # first thing: the entire process lifetime (including startup) is covered
tracing.install()        # run-logging pass 1: environment variables only
# ... parse args / load yaterc ...
tracing.configure(yate_trace=..., yate_trace_level=...)   # pass 2
```

Placed on the first lines of `main()`, this ensures the **entire process lifetime**
(including startup) is covered.

The other integration point is the `--cleanup-defaults --include-data` branch:

```python
if args.include_data:
    crash.uninstall()    # release the handle first, otherwise data/ cannot be deleted on Windows
    tracing.uninstall()
```

### 2.3 File naming

```
~/.yate/data/crash-20260913-101530-12345.err
```

Format: **(corrected, verified 2026-09-28)** `crash-YYYYMMDD-HHMMSS-<pid>.err` —
local time + the **process pid**. The reason for the pid: two yate processes started
in the same second would open same-named reports in `"w"` mode, and the latter's header
would truncate the former's content; the timestamp only has second-level granularity
and cannot distinguish them.
(`yate/logs.py:424,432-435`; likewise for trace logs, see `logs.py:561-564`.)
Generation is centralized in `CrashService.build_err_path()`, and tests can inject a
fixed time via `now=`.

### 2.4 File content structure

```
yate 0.2.4 crash report
time: 2026-09-21T19:20:03
cwd: D:\Programming\yate
argv: ['-c']
python: 3.13.2 on win32
------------------------------------------------------------

=== uncaught Python exception ===
Traceback (most recent call last):
  ...
RuntimeError: smoke-boom
```

- **Header**: process metadata (version, time, cwd, argv, Python version), generated by
  `build_session_header()`; isomorphic with the trace log's header (same fields, same order,
  the same 60-character separator line)
- **native crash**: `faulthandler` writes all thread tracebacks directly to the fd
- **Python exception**: the custom `excepthook` appends the traceback block, then hands off to the original hook (the terminal still prints as usual)

---

## 3. Technical Points

### 3.1 faulthandler's fd behavior

On a fatal signal, `faulthandler` writes directly to the file descriptor, **bypassing
Python's buffering**. Therefore:

1. The header must be **explicitly `flush()`ed** after writing, or buffered content is lost
2. Use **line-buffered text mode** (`buffering=1`) to reduce the frequency of manual flushes
3. The file handle must stay open until the process ends (held by the `CrashService`
   instance; a crash happens before `atexit`, so the report is guaranteed to be on disk)

### 3.2 Robustness design

| Risk | Current countermeasure |
|------|--------------|
| Data directory creation / open failure | `except (OSError, ValueError)` → fall back to `faulthandler.enable(file=sys.stderr)` → `return` directly (`sys.excepthook` left untouched, no pretending it was installed) |
| `faulthandler.enable()` fails on stderr (a stream without fileno) | Inner `except Exception: pass`; `install()` never raises |
| The `excepthook` itself raises | Swallowed by an inner `try/except`; the original hook is **always** called, never masking the original failure |
| `install()` called repeatedly | Guarded by `self._err_file is not None`, idempotent; a repeated `install()` neither creates a second file nor re-wraps the hook |
| Healthy exit leaves an empty report | `atexit` → `cleanup_on_exit()`: flush + close; `unlink(missing_ok=True)` when `_crashed` is false |
| Need to delete `data/` (Windows handle held) | `uninstall()` = `faulthandler.disable()` + `cleanup_on_exit()`; idempotent, best-effort |
| An actual crash | The process terminates before `atexit` → `_crashed` / the file persist, the report is kept |
| Layout changes breaking reading scripts | The header is uniformly generated by `build_session_header()`, so crash and trace never drift apart |

### 3.3 Coverage paths for the two crash types

```
                    +----------------------+
                    |   crash.install()    |   ← first line of main()
                    +----------+-----------+
                               |
              open crash-*.err + write header + flush()
                               |
                +--------------+--------------+
                |                             |
        faulthandler.enable()        sys.excepthook = _excepthook
        (fatal signal → write fd)    (uncaught exception → append + original hook)
                |                             |
                +--------------+--------------+
                               |
                    ~/.yate/data/crash-*.err
                               |
        +----------------------+----------------------+
        |                      |                      |
   native crash           uncaught exception          normal exit
   (process terminates      (_crashed = True)        (atexit → cleanup_on_exit)
   immediately)             report kept             header-only → deleted
   report kept
```

### 3.4 Boundary with run logging (tracing)

The `excepthook` **no longer** mirrors exceptions into the trace log: an early
implementation had a `tracing.get_logger("crash").error(...)` line, which made crash
depend on tracing; the current design requires the two services to not reference each
other (a hard constraint), so that call was deleted — no `crash → tracing` reference
exists in `yate/logs.py`.

When "crashes should also appear in the timeline" is needed, the coordination logic
belongs to the caller (`cli.py`): both `crash.had_crash` and `tracing.is_enabled()` are
at hand, so a hook can be added at the cli layer instead of making the two services
depend on each other.

---

## 4. Implementation Steps (rewritten as the current implementation)

### Step 1: `CrashService` in `yate/logs.py`

```python
class CrashService:
    def __init__(self) -> None:
        self._err_file: Optional[TextIO] = None
        self._err_path: Optional[Path] = None
        self._crashed: bool = False
        self._original_excepthook: Callable[..., Any] = sys.excepthook

    def install(self) -> None:
        """Enable on-disk crash diagnostics. Idempotent and best-effort."""
        if self._err_file is not None:
            return
        try:
            path = self.build_err_path(crash_data_dir())
            handle = open(path, "w", encoding="utf-8", buffering=1)
            self._write_header(handle)
            handle.flush()
            faulthandler.enable(file=handle, all_threads=True)
        except (OSError, ValueError):
            try:
                faulthandler.enable(file=sys.stderr, all_threads=True)
            except Exception:
                pass
            return

        self._err_file = handle
        self._err_path = path
        atexit.register(self.cleanup_on_exit)
        sys.excepthook = self._excepthook

    def _excepthook(self, exc_type, exc_value, exc_tb) -> None:
        self._crashed = True
        handle = self._err_file
        if handle is not None:
            try:
                handle.write("\n=== uncaught Python exception ===\n")
                traceback.print_exception(exc_type, exc_value, exc_tb, file=handle)
                handle.flush()
            except Exception:
                pass
        self._original_excepthook(exc_type, exc_value, exc_tb)
```

(For the full implementation of `cleanup_on_exit()` / `uninstall()` / `build_err_path()` /
the read-only properties, see `yate/logs.py`. **(Verified 2026-09-28)** The original text's
"roughly lines 249–407" has drifted: it is now the `class CrashService` starting at
`logs.py:268`, and the file is **536 lines** in total.)

The singleton is created at the end of the module: `crash = CrashService()`.
**(Corrected, verified 2026-09-28)** The following description — "……`yate/crash.py` imports
it as a private alias `_service` and only re-exports
`crash_data_dir` / `install` / `uninstall` / `current_crash_file`" — **no longer holds**:
the `yate/crash.py` thin shell was **deleted** in the final version (see §8 item 1; the
file does not exist in the repository), and call sites uniformly do
`from yate.logs import crash`.

### Step 2: modify `yate/cli.py`

```python
def main(argv=None):
    from yate.logs import crash, tracing
    crash.install()          # crash diagnostics
    tracing.install()        # run-logging pass 1 (env only)
    # ... existing logic; after yaterc is loaded, tracing.configure(...)
```

### Step 3: tests `tests/test_crash.py` (verified 2026-09-28: now **14 cases**, previously recorded as 11)

Coverage list (current):

- `crash_data_dir()` correctly creates `~/.yate/data/`
- `build_err_path()` naming format is correct / uses the current time when no time is given
- `install()` enables faulthandler and creates a `.err` file with the correct header
- `install()` is idempotent (repeated calls do not re-create the file or re-wrap the hook)
- `uninstall()` releases the handle and deletes a "healthy" report (the `--include-data` scenario)
- The `excepthook` appends the traceback and **delegates to the original hook** (`sentinel.assert_called_once_with(...)`)
- A normal exit (`cleanup_on_exit()`) deletes the header-only report
- After an uncaught exception, the report is kept
- Data directory unusable → fall back to stderr, no exception raised, hook not replaced
- stderr has no fileno (`io.StringIO`) → likewise no exception raised

Key points of test semantics:

- **Direct access to the singleton**: `from yate.logs import crash`; the
  `crash.install()` / `crash.build_err_path(...)` / `crash.cleanup_on_exit()` /
  `crash.current_crash_file()` calls in tests are all method calls on the object
  (the same path as production call sites)
- The state properties are **read-only**, so fixtures reset the underlying attributes
  directly (`crash._err_file` / `_err_path` / `_crashed`; the file header keeps
  `# pyright: reportPrivateUsage=false`), and at the end restore
  `crash._original_excepthook` and `sys.excepthook` and reset `faulthandler`
- The degradation cases patch **`yate.logs.crash_data_dir`** (`install()` resolves that
  function from `yate.logs`'s own module globals; patching the service object has no effect)

---

## 5. Verification Plan

### 5.1 Unit tests

```powershell
python -m pytest tests/test_crash.py -q      # verified 2026-09-28: 14 cases (previously recorded as 11)
python -m pytest tests/                      # verified 2026-09-28: 1354 collected in full (previously recorded 612 passed)
pyright                                      # strict, 0 errors
```

### 5.2 Manual verification of the Python exception path

The real `~/.yate` would get dirty; it is recommended to use a sandboxed HOME:

```powershell
$home = "$PWD\.smoke-home"
$env:USERPROFILE = $home; $env:HOME = $home
python -c "from yate.logs import crash; crash.install(); raise RuntimeError('test')"
Get-ChildItem -Recurse "$home\.yate\data"            # crash-*.err is kept
Get-Content (Get-ChildItem "$home\.yate\data\crash-*.err")[0]
Remove-Item -Recurse -Force $home
```

Expected: the report contains the header + `=== uncaught Python exception ===` + `RuntimeError: test`.

### 5.3 Verifying faulthandler's enabled state

```powershell
python -c "from yate.logs import crash; crash.install(); import faulthandler; print(faulthandler.is_enabled())"
```

Expected `True`; on the subsequent exit, `atexit` deletes this header-only report
(which incidentally verifies the cleanup logic).

### 5.4 Note on verifying real native crashes

> ⚠️ **Note**: Under the CPython interpreter, access violations created via `ctypes` are
> caught by ctypes' SEH protection and converted into Python exceptions, never reaching
> the `SetUnhandledExceptionFilter` path.
>
> Verifying a real native crash requires:
> - compiling a small C extension / standalone crashing subprocess to trigger a truly unhandled exception; or
> - testing inside a PyInstaller-packaged binary
>
> In source mode, what can be verified is the **callback logic and disk-write logic**;
> the real crash path is verified in compiled mode.

---

## 6. File Change List (current)

| File | Operation | Notes |
|------|------|------|
| `yate/logs.py` | added | Unified logging module: `CrashService` (this section), `TracingService`, shared pure functions and singletons |
| `yate/crash.py`, `yate/tracing.py` | added then deleted | Existed briefly as "thin shells" re-exporting the old import paths; deleted in the final version, callers go directly to `yate.logs` (see §8) |
| `yate/cli.py` | modified | `from yate.logs import crash, tracing`; `crash.install()` on the first line of `main()`; the `--include-data` branch calls `crash.uninstall()` first |
| `tests/test_crash.py` | modified | Direct singleton access; patch targets changed to `yate.logs`'s module globals |
| `yate/diagnostics.py` | modified | `from yate.logs import crash, crash_data_dir` |

---

## 7. Possible Future Extensions

- **Crash notification**: on next startup, detect `.err` files left behind by the previous
  run and notify the user in the status bar
  (`yate.diagnostics` can already list reports; reusable)
- **Log rotation**: cap the number of `.err` / `.log` files under `~/.yate/data/` to avoid unbounded accumulation
- **Environment-variable switch**: `YATE_NO_CRASH_LOG=1` disables diagnostics (CI/container scenarios)
- **minidump**: on Windows, generate a full dump via `MiniDumpWriteDump` (requires a C extension)
- **Coordination hook with tracing**: see §3.4 — write crash events into the trace timeline at the `cli.py` layer

---

## 8. Differences from the First Draft (rewrite record)

1. **Module placement**: the first draft put all logic in module-level functions/variables of
   `yate/crash.py`; the current implementation consolidates it into `yate/logs.py::CrashService`
   (singleton + instance state + read-only properties).
   `yate/crash.py` was first turned into a "thin shell" (re-exporting the old import paths) and
   **deleted** in the final version: call sites changed from `from yate import crash` to
   `from yate.logs import crash`; the method names (`install()` / `current_crash_file()`)
   are unchanged, and the module-level function `crash_data_dir()` is now imported by name.
2. **Function renames**: `_err_file_path()` → `build_err_path()`;
   `_cleanup_on_exit()` → `cleanup_on_exit()` (public, for atexit/tests).
3. **New behaviors**: `atexit` cleanup (a healthy exit deletes the header-only report),
   `uninstall()` (release the handle before deleting `data/` on Windows), `is_enabled()`,
   `current_path()` and the alias `current_crash_file()`. The first draft's "no exit
   interception whatsoever" still holds — only an `atexit` cleanup is registered; no exit
   path is intercepted.
4. **Header source**: the first draft hand-wrote the five-line header; it is now generated by
   the shared `build_session_header()` (crash and trace are isomorphic), with **byte-identical
   output** (verified by comparison).
5. **Removed the crash → tracing mirror**: the implementation after the first draft called
   `tracing.get_logger("crash").error(...)` in the `excepthook`; this was removed during the
   unification refactor, and the two services do not reference each other (see §3.4).
6. **Test adaptation**: `tests/test_crash.py` was converted to target the singleton and public
   names, and the degradation cases patch `yate.logs.crash_data_dir`.
