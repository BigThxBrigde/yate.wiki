# Crash Diagnostics Integration Plan: faulthandler + excepthook On-Disk Persistence


> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documentation self-description is consistent with code artifacts.

>

> Crash diagnostics now reside in the unified logging module `yate/logs.py::CrashService` (singleton `crash`);

> the thin-shell `yate/crash.py` has been deleted. This module (the "current" description from §2 onward) is essentially consistent with the code;

> the final design and implementation details are governed by `unify-crash-tracing-plan.md`.



> Integrate `faulthandler` and a custom `sys.excepthook` into yate,

> so that on abnormal process exit (native crash / uncaught Python exception),

> diagnostic logs are written to a timestamped `.err` file under `~/.yate/data/`,

> facilitating fast post-mortem troubleshooting.



> **Status: implemented.** A later refactor merged crash diagnostics and runtime logging into a unified module

> `yate/logs.py` (`CrashService` + `TracingService`, two mutually unreferenced singletons);

> this document has been rewritten to reflect the current code; differences from the first draft are in §8.

>

> Sister documents: `logs-impl-plan.md` (runtime logging `YATE_TRACE`),

> `unify-crash-tracing-plan.md` (the design after the two services were unified).



---

## 1. Background and Goals


### 1.1 Status Quo (Before Implementation, Historical Record)


yate originally had **no** crash diagnostics mechanism at all:


- `faulthandler` was not introduced
- `sys.excepthook` was not set
- the `logging` module was not used


When a process exited due to a native crash (segfault, SIGABRT, etc.) or an uncaught Python exception,

the diagnostic information was lost once the terminal closed; users could only describe the symptom and could not provide a traceback.


### 1.2 Goals and Achievement Status


| Goal | How achieved (current code) |
|------|----------------------|
| **native crash**: Python tracebacks of all threads persisted to disk | `faulthandler.enable(file=handle, all_threads=True)`, where the handle is **eagerly opened** at `install()` time (file I/O can no longer be reliably performed during a crash) |
| **uncaught Python exception**: appended to the same file | `sys.excepthook = CrashService._excepthook`, writes `=== uncaught Python exception ===` + a traceback block, then **chains back to the original hook** |
| **file location** | `~/.yate/data/crash-YYYYMMDD-HHMMSS-<pid>.err` (`build_err_path()`) **(verified 2026-09-28: pid suffix added to the filename, see §2.3)** |
| **zero-intrusion**: diagnostic failure must not affect startup | directory/handle unavailable → fall back to `faulthandler.enable(sys.stderr)` and return directly; `excepthook` internally `try/except` swallows all exceptions |
| *(new)* clean exit leaves no junk | `atexit` → `cleanup_on_exit()`: close the handle, and if no exception was ever recorded, delete the report containing only the header |
| *(new)* Windows handle control | `uninstall()`: `faulthandler.disable()` + `cleanup_on_exit()`; `yate --cleanup-defaults --include-data` must call it first, otherwise the open handle will cause deletion of `data/` to fail |


---

## 2. Design


### 2.1 Module Ownership (Current)


The implementation resides in **`yate/logs.py`**: the `CrashService` class + the module-level singleton `crash`.

Callers obtain the singleton directly: `from yate.logs import crash` → `crash.install()`;

module-level pure functions are imported by name (`from yate.logs import crash, crash_data_dir` →

`crash_data_dir()`). The once briefly existing thin-shell `yate/crash.py` has been deleted in the final version (see §8).


| First-draft design (`yate/crash.py` module-level) | Current |
|------------------------------------|------|
| `crash_data_dir()` | still a **module-level pure function** (`yate/logs.py`); `yate/diagnostics.py` and tests import it by name |
| `_err_file_path()` | `CrashService.build_err_path(directory, now=None)` |
| `_write_header()` | `CrashService._write_header(handle)` → reuses `build_session_header(title=f"yate {__version__} crash report")` (same constructor as the trace header, byte-identical output) |
| `install()` | `CrashService.install()` (idempotent, returns `None`), invoked via the singleton |
| module-level `_err_file` / `_err_path` / `_crashed` / `_original_excepthook` | class instance attributes, with public read-only properties `err_file` / `err_path` / `had_crash` / `original_excepthook` |
| `_excepthook` / `_cleanup_on_exit` (closure/private functions) | instance methods `_excepthook()` / `cleanup_on_exit()` (the latter public, for atexit and tests) |
| *(new)* | `uninstall()`, `current_path()` / `current_crash_file()`, `is_enabled()` |


The calling convention follows a single rule: **obtain objects from `yate.logs`** (`from yate.logs import crash`),

**import constants and pure functions by name** (`crash_data_dir`, `LEVEL_NAMES`, `resolve_level` …) —

they are not members of the singleton in the module to begin with (writings like `crash.crash_data_dir()` no longer exist).

After the thin shell was removed, the same API has only one address, eliminating the "sometimes `logs.xxx`, sometimes the thin shell" confusion.


### 2.2 Integration Points


```python
# at the very beginning of main() in yate/cli.py
from yate.logs import crash, tracing


crash.install()          # first thing: the entire process lifecycle (including startup) is covered
tracing.install()        # runtime logging pass 1: env vars only
# ... parse args / load yaterc ...
tracing.configure(yate_trace=..., yate_trace_level=...)   # pass 2
```


Placed on the first line of `main()`, ensuring the **entire process lifecycle** (including startup) is covered.


Another integration point is the `--cleanup-defaults --include-data` branch:


```python
if args.include_data:
    crash.uninstall()    # release the handle first, otherwise data/ cannot be deleted on Windows
    tracing.uninstall()
```


### 2.3 File Naming


```
~/.yate/data/crash-20260913-101530-12345.err
```


Format: **(corrected per 2026-09-28 audit)** `crash-YYYYMMDD-HHMMSS-<pid>.err` — local time +

**process pid**. Reason for adding pid: two yate processes started in the same second would open a same-named report in `"w"` mode,

and the latter's header would truncate the former's content; the timestamp only has second-level granularity and cannot distinguish them.

(`yate/logs.py:424,432-435`; the trace log follows the same rule, see `logs.py:561-564`.)

The generation logic is centralized in `CrashService.build_err_path()`, and tests can inject a fixed time via `now=`.


### 2.4 File Content Structure


```
yate 0.2.4 crash report
time: 2026-09-21T19:20:03
cwd: <worktree>
argv: ['-c']
python: 3.13.2 on win32
------------------------------------------------------------


=== uncaught Python exception ===
Traceback (most recent call last):
  ...
RuntimeError: smoke-boom
```


- **Header**: process metadata (version, time, cwd, argv, Python version), generated by

  `build_session_header()`; isomorphic to the trace log header (same fields, same order,

  same 60-character separator line)
- **native crash**: `faulthandler` writes all-thread tracebacks directly to the fd
- **Python exception**: the custom `excepthook` appends a traceback block, then hands it to the original hook (terminal prints as usual)


---

## 3. Technical Points


### 3.1 The fd Characteristics of faulthandler


`faulthandler` **bypasses the Python buffer** and writes directly to the file descriptor when a fatal signal fires.

Therefore:


1. After writing the header, an explicit `flush()` is required, otherwise buffered content is lost
2. Use **line-buffered text mode** (`buffering=1`) to reduce manual flush frequency
3. The file handle must remain open until the process ends (held by the `CrashService` instance;

   since a crash happens before `atexit`, the report is guaranteed to stay on disk)


### 3.2 Robustness Design


| Risk | Current Mitigation |
|------|--------------|
| data directory creation / open failure | `except (OSError, ValueError)` → fall back to `faulthandler.enable(file=sys.stderr)` → `return` directly (`sys.excepthook` stays as-is, not pretending to be installed) |
| `faulthandler.enable()` fails on stderr (stream without fileno) | inner `except Exception: pass`, `install()` never raises |
| `excepthook` itself raises | inner `try/except` swallows it, **always** calls the original hook, never masks the original fault |
| repeated `install()` calls | guarded by `self._err_file is not None`, idempotent; repeated `install()` will not create a second file nor wrap the hook again |
| clean exit leaves an empty report | `atexit` → `cleanup_on_exit()`: flush + close, `unlink(missing_ok=True)` when `_crashed` is false |
| need to delete `data/` (Windows handle held) | `uninstall()` = `faulthandler.disable()` + `cleanup_on_exit()`; idempotent, best-effort |
| a genuine crash | process terminates before `atexit` → `_crashed` / file preserved, report retained |
| layout changes break reader scripts | header uniformly generated by `build_session_header()`, crash and trace will not drift independently |


### 3.3 Coverage Paths for the Two Crash Types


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
        (fatal signal → write fd)           (uncaught exception → append + original hook)
                |                             |
                +--------------+--------------+
                               |
                    ~/.yate/data/crash-*.err
                               |
        +----------------------+----------------------+
        |                      |                      |
   native crash            uncaught exception        normal exit
   (process terminates at once)      (_crashed = True)      (atexit → cleanup_on_exit)
   report retained              report retained          header only → deleted
```


### 3.4 Boundary with Runtime Logging (tracing)


`excepthook` **no longer** mirrors exceptions into the trace log: an early implementation had a line

`tracing.get_logger("crash").error(...)`, which made crash depend on tracing; the current design requires

the two services to never reference each other (a hard constraint), so that call was removed, and no

`crash → tracing` reference exists inside `yate/logs.py`.


When "crash also enters the timeline" is needed, the coordination logic lives in the caller (`cli.py`): `crash.had_crash` +

`tracing.is_enabled()` are both at hand, and a hook can be added at the cli layer without making the two services depend on each other.


---

## 4. Implementation Steps (Rewritten to Current Implementation)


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


(The complete implementations of `cleanup_on_exit()` / `uninstall()` / `build_err_path()` / the read-only properties are in

`yate/logs.py`. **(verified 2026-09-28)** the original "line numbers approx. 249–407" have drifted: it is now

`logs.py:268`'s `class CrashService`, and the file has **536 lines** in total.)


The singleton is created at the end of the module: `crash = CrashService()`.

**(corrected per 2026-09-28 audit)** The following description — "……`yate/crash.py` imported it as a private alias `_service`,

only re-exporting `crash_data_dir` / `install` / `uninstall` / `current_crash_file`" —

**no longer holds**: the thin-shell `yate/crash.py` was **deleted** in the final version (see §8 item 1; the file does not exist in the repo),

and all call sites uniformly use `from yate.logs import crash`.


### Step 2: Modify `yate/cli.py`


```python
def main(argv=None):
    from yate.logs import crash, tracing
    crash.install()          # crash diagnostics
    tracing.install()        # runtime logging pass 1 (env only)
    # ... original logic; after yaterc loads, tracing.configure(...)
```


### Step 3: Test `tests/test_crash.py` (2026-09-28 audit: now **14 items**, originally recorded as 11)


Coverage list (current):


- `crash_data_dir()` correctly creates `~/.yate/data/`
- `build_err_path()` naming format is correct / uses current time when no time is passed
- `install()` enables faulthandler and creates an `.err` file with the correct header
- `install()` is idempotent (multiple calls do not create the file again nor wrap the hook again)
- `uninstall()` releases the handle and deletes the "healthy" report (`--include-data` scenario)
- `excepthook` appends the traceback and **delegates to the original hook** (`sentinel.assert_called_once_with(...)`)
- normal exit (`cleanup_on_exit()`) deletes the report containing only the header
- after an uncaught exception occurs, the report is retained
- data directory unavailable → fall back to stderr, no exception raised, hook not replaced
- stderr has no fileno (`io.StringIO`) → likewise no exception raised


Key testing semantics:


- **singleton direct connection**: `from yate.logs import crash`, and `crash.install()` /

  `crash.build_err_path(...)` / `crash.cleanup_on_exit()` / `crash.current_crash_file()` in the tests

  are all method calls on the object (same path as the production call sites)
- state attributes are **read-only**, so the fixture resets the underlying attributes directly

  (`crash._err_file` / `_err_path` / `_crashed`; the file header keeps

  `# pyright: reportPrivateUsage=false`), and at the end restores

  `crash._original_excepthook` and `sys.excepthook`, and resets `faulthandler`
- the degradation case patches **`yate.logs.crash_data_dir`** (`install()` resolves this function from `yate.logs`'s

  own module globals, so patching the service object would have no effect)


---

## 5. Verification Plan


### 5.1 Unit Tests


```powershell
python -m pytest tests/test_crash.py -q      # 2026-09-28 audit: 14 items (originally recorded as 11)
python -m pytest tests/                      # 2026-09-28 audit: full run 1354 collected (originally recorded as 612 passed)
pyright                                      # strict, 0 errors
```


### 5.2 Manual Verification of the Python Exception Path


A real `~/.yate` would be dirtied, so a sandboxed HOME is recommended:


```powershell
$home = "$PWD\.smoke-home"
$env:USERPROFILE = $home; $env:HOME = $home
python -c "from yate.logs import crash; crash.install(); raise RuntimeError('test')"
Get-ChildItem -Recurse "$home\.yate\data"            # crash-*.err is retained
Get-Content (Get-ChildItem "$home\.yate\data\crash-*.err")[0]
Remove-Item -Recurse -Force $home
```


Expected: the report contains the header + `=== uncaught Python exception ===` + `RuntimeError: test`.


### 5.3 faulthandler Enabled-State Verification


```powershell
python -c "from yate.logs import crash; crash.install(); import faulthandler; print(faulthandler.is_enabled())"
```


Expected `True`; on subsequent exit, `atexit` will delete this header-only report (a convenient way to verify the cleanup logic).


### 5.4 Notes on Real native crash Verification


> ⚠️ **Note**: Under the CPython interpreter, an access violation manufactured by `ctypes` is caught by ctypes's SEH protection and converted into a Python exception, so it cannot reach the `SetUnhandledExceptionFilter` path.

>

> Verifying a real native crash requires:

> - compiling a small C extension / a standalone crash subprocess to trigger a genuinely unhandled exception; or

> - testing within a PyInstaller-bundled binary

>

> What can be verified in source mode is the **callback logic and the persistence logic**; the real crash path is verified again in compiled mode.


---

## 6. File Change List (Current)


| File | Action | Description |
|------|------|------|
| `yate/logs.py` | added | unified logging module: `CrashService` (this section), `TracingService`, shared pure functions and singletons |
| `yate/crash.py`, `yate/tracing.py` | added then deleted | once served as "thin shells" re-exporting old import paths; deleted in the final version, callers connect directly to `yate.logs` (see §8) |
| `yate/cli.py` | modified | `from yate.logs import crash, tracing`; `crash.install()` on the first line of `main()`; `--include-data` branch calls `crash.uninstall()` first |
| `tests/test_crash.py` | modified | singleton direct connection; patch target changed to `yate.logs` module globals |
| `yate/diagnostics.py` | modified | `from yate.logs import crash, crash_data_dir` |


---

## 7. Future Extensibility Directions


- **crash prompt**: on next startup, detect the `.err` file left by the previous run and prompt the user in the status bar

  (`yate.diagnostics` already has the ability to list reports, reusable)
- **log rotation**: limit the number of `.err` / `.log` files under `~/.yate/data/` to avoid unbounded accumulation
- **env var switch**: `YATE_NO_CRASH_LOG=1` disables diagnostics (CI/container scenarios)
- **minidump**: under Windows, use `MiniDumpWriteDump` to produce a full dump (requires a C extension)
- **coordination hook with tracing**: see §3.4, write the crash event into the trace timeline at the `cli.py` layer


---

## 8. Differences from the First Draft (Rewritten Record)


1. **module ownership**: the first draft placed all logic in module-level functions/variables of `yate/crash.py`;

   the current implementation is folded into `yate/logs.py::CrashService` (singleton + instance state + read-only properties).

   `yate/crash.py` was first changed into a "thin shell" (re-exporting old import paths), then **deleted** in the final version:

   call sites changed from `from yate import crash` to `from yate.logs import crash`,

   method names (`install()` / `current_crash_file()`) unchanged, and the module-level function `crash_data_dir()`

   was changed to be imported by name.

2. **function renames**: `_err_file_path()` → `build_err_path()`;

   `_cleanup_on_exit()` → `cleanup_on_exit()` (public, for atexit/tests).

3. **new behavior**: `atexit` cleanup (deletes the header-only report on clean exit), `uninstall()`

   (release the handle before deleting `data/` on Windows), `is_enabled()`, `current_path()` and the alias

   `current_crash_file()`. The first draft's "no exit interception of any kind" still holds — only an

   `atexit` cleanup is registered, with no interception of any exit path.

4. **header source**: the first draft hand-wrote a five-line header; now it is generated by the shared `build_session_header()`

   (isomorphic for crash and trace), with **byte-identical output** (verified by actual comparison).

5. **removed crash → tracing mirror**: an implementation after the first draft once called

   `tracing.get_logger("crash").error(...)` inside `excepthook`; removed during the unification refactor, so the two services no longer reference each other

   (see §3.4).

6. **test adaptation**: `tests/test_crash.py` was changed to target the singleton and public names, with the degradation case patching

   `yate.logs.crash_data_dir`.
