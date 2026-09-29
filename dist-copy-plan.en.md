# Implementation Plan for the `--dist` Artifact Collection Option in pack Scripts

> **Implementation status (verified 2026-09-22): ✅ Implemented.**
>
> - `pack/pack.ps1`: The `.venv → system python` fallback has been removed
>   (a missing `.venv` now errors out immediately), and the `-Dist/--dist/-d`
>   parameter plus a collection stage have been added (version directory
>   `yate-<ver>-windows-<arch>`, overwrite-rebuild in place,
>   `SHA256SUMS.txt`, and a `yate.exe --version` smoke test).
> - `pack/pack.sh`: Symmetric `--dist|-d` implementation (including the
>   `--dist=DIR` form) and Linux collection; the `pack/pack.bat` comment
>   has gained examples.
> - `.gitignore` now ignores `release/`; the manual's release appendix
>   documents `--dist` usage (`manual.en.md` / `manual.zh.md`).

> Add a unified `--dist <directory>` option to the three pack scripts
> (pack.ps1 / pack.bat / pack.sh): after a successful PyInstaller build,
> collect the artifacts into a versioned subdirectory of the specified
> directory, organized by **version + platform + architecture**, making it
> easy to grab the package directly for distribution or upload to a Gitee
> Release. Local copy only — no upload, no push.
>
> This also fixes an independent defect: when `.venv` is missing, the pack
> scripts would **silently fall back to the system Python**, and the
> subsequent `pip install -e ".[build,ts]"` would install the `yate` entry
> script into the global `Scripts/`. This plan simultaneously changes the
> fallback to "error out if .venv is not found", eliminating global
> pollution at the mechanism level.

---

## 1. Current State (Based on Code Facts)

| Fact | Evidence |
|------|------|
| Build artifacts in two forms | onedir: `dist/yate/` (whole directory, yate.exe + runtime); onefile: `dist/yate.exe` |
| Main logic in ps1 | [pack.ps1](pack/pack.ps1): pick interpreter → install build extra → choose spec by `-OneFile` → PyInstaller → verify artifact exists → print size |
| bat is a pure pass-through wrapper | [pack.bat](pack/pack.bat): `powershell ... %*`; adding a parameter only requires updating the help comment |
| Linux script is symmetric | [pack.sh](pack/pack.sh): bash implementation of the same flow, parameters `--onefile/-1/-h` |
| Scripts always run at repo root | ps1 `Push-Location $root`; sh `cd "$root"`; relative paths resolve against the root |
| Version readable | `__version__` in `yate/__init__.py` (after the changelog plan, the single source of truth; currently 0.1.0); the build extra install already ran `pip install -e .`, so the build python can import it directly |
| `dist/` already git-ignored | [.gitignore:13](.gitignore#L13); no dedicated release collection directory yet |
| Changelog refresh already runs before packaging | `generate --bundle-only` from the changelog plan (best-effort); this option runs after it |
| Interpreter fallback defect | [pack.ps1:54-57](pack/pack.ps1#L54-L57): falls back to global `python` when `.venv\Scripts\python.exe` does not exist; [pack.sh:55-59](pack/pack.sh#L55-L59) similarly falls back to `python3`. The subsequent `pip install -e ".[build,ts]"` writes the `yate` entry script (pyproject `[project.scripts] yate = "yate.cli:main"`) to the **global** `Scripts/`, causing global pollution |
| Global pollution has occurred | The global Python `Scripts/yate.exe` already exists in the user environment (written by a past packaging run with a missing `.venv` or a manual `pip install -e .`); cleanup guidance is needed |

---

## 2. Frozen Decisions

1. **Option naming**: unified `--dist <directory>` (PowerShell parameter
   `-Dist`; bat passes through as-is). Not `--publish`: publish implies
   uploading/releasing to a remote, while this feature **only does a local
   copy** and performs no network operation.
2. **Value semantics**: the directory is passed explicitly; there is no
   default directory — without `--dist` the behavior is exactly the same
   as today (build only into `dist/`, zero impact).
3. **Relative path base**: relative directories always resolve against the
   **repo root** (the script has already cd'ed to the root).
4. **Collection layout**: artifacts are copied into a versioned
   subdirectory of the target directory — **one self-contained folder per
   build**:

   ```text
   <dist directory>/
     yate-0.1.0-windows-x64/
       yate.exe                 # onefile: a single exe
       SHA256SUMS.txt           # checksum of yate.exe
     yate-0.1.0-windows-x64/    # onedir: whole directory contents flattened
       yate.exe
       _internal/ ...
       SHA256SUMS.txt           # checksum of yate.exe (internal DLLs not
                                #  included; onedir integrity is defined by
                                #  copying the whole directory)
   ```

   Naming rule: `yate-<version>-<os>-<arch>`
   - os: `windows` / `linux` (macOS builds are not supported yet; not
     pre-assumed)
   - arch: x64 / arm64 (Windows reads `PROCESSOR_ARCHITECTURE`,
     AMD64→x64, ARM64→arm64; Linux reads `uname -m`,
     x86_64→x64, aarch64→arm64, anything else kept as-is)
5. **Overwrite policy**: when the target versioned subdirectory already
   exists, delete that subdirectory first, then copy (guaranteeing the
   content matches this build exactly, with no stale leftovers);
   **never delete the target root directory or other version
   subdirectories**.
6. **Failure handling**: if the copy fails (disk full, permissions,
   invalid path) → error with exit code 1, but the original build
   artifacts in `dist/` are left untouched.
7. **Checksum file**: after copying, generate `SHA256SUMS.txt` inside the
   version directory (one line `<sha256>  yate.exe`) for Gitee Release
   attachment verification; each platform computes the hash with its
   native command (PowerShell `Get-FileHash`, Linux `sha256sum`).
8. **Smoke verification**: after copying, run `<version dir>/yate.exe --version`
   once (on Linux `./yate --version`); success requires the output to
   contain the current version; otherwise exit code 1 with a message.
9. **onedir copy method**: on Windows, `Copy-Item -Recurse` on the whole
   directory is sufficient; no environment-divergent dependencies such as
   robocopy/rsync are introduced.
10. **The interpreter must come from `.venv` (fixes global pollution)**:
    pack scripts **no longer** fall back to the system Python. If
    `.venv\Scripts\python.exe` (Windows) or `.venv/bin/python` (Linux) is
    missing, error out immediately with exit code 1 and prompt the user to
    run `python -m venv .venv` first. This mechanically guarantees that
    `pip install -e` only writes the `yate` entry script into `.venv`,
    never polluting the global `Scripts/`.
11. **Cleanup of existing global pollution**: no automatic global
    uninstall inside the scripts (too much risk of collateral damage);
    instead, manual cleanup commands are provided in the error message and
    in Appendix A of this plan (delete the global `Scripts/yate.exe` /
    `yate-script.py`, or use a global `pip uninstall yate`).

---

## 3. Execution Flow

```mermaid
flowchart TD
    A[PyInstaller build succeeded<br/>artifacts in dist/ verified] --> B{--dist passed?}
    B -->|No| C[Keep status quo: print build result, exit 0]
    B -->|Yes| D[Read __version__<br/>resolve os/arch → version directory name]
    D --> E[Create target root directory if missing]
    E --> F[Same-name version subdirectory exists → delete only that subdirectory]
    F --> G{Build mode}
    G -->|onefile| H[Copy dist/yate.exe → version dir/]
    G -->|onedir| I[Copy dist/yate/* → version dir/]
    H --> J[Generate SHA256SUMS.txt]
    I --> J
    J --> K[Run yate --version smoke test]
    K --> L[Print collection path and size, exit 0]
    style B fill:#fff3e0,color:#e65100
    style F fill:#bbdefb,color:#0d47a1
    style K fill:#c8e6c9,color:#1a5e20
```

---

## 4. Implementation Details

### 4.1 `pack/pack.ps1`

**A. Fix the global fallback (required, before `--dist`)**

Replace the existing fallback logic at [pack.ps1:54-57](pack/pack.ps1#L54-L57):

```powershell
$pythonExe = Join-Path $root ".venv\Scripts\python.exe"
if (-not (Test-Path $pythonExe)) {
    $pythonExe = "python"   # ← delete this fallback
}
```

with an immediate error when `.venv` is not found:

```powershell
$pythonExe = Join-Path $root ".venv\Scripts\python.exe"
if (-not (Test-Path $pythonExe)) {
    Stop-WithMessage (
        ".venv not found at '$pythonExe'. " +
        "Run 'python -m venv .venv' and '.\.venv\Scripts\Activate.ps1; pip install -e `"[build,ts]`"' first. " +
        "Falling back to system python is disabled to avoid installing the yate entry script into the global Scripts/ directory."
    )
}
```

**B. Add the `--dist` parameter and collection stage**

Add to the param block:

```powershell
[Alias("d")]
[string]$Dist = ""
```

After a successful build and the existing artifact size print, insert the
collection stage (only when `$Dist -ne ""`):

1. `$distRoot = [System.IO.Path]::GetFullPath((Join-Path $root $Dist))`
   — anchor relative paths to the repo root (do not use `Resolve-Path`;
   the directory may legitimately not exist at this point);
2. Version: `$version = (& $pythonExe -c "from yate import __version__; print(__version__)").Trim()`;
   if unreadable, Stop-WithMessage;
3. Platform triple: `$arch = if ($env:PROCESSOR_ARCHITECTURE -eq 'ARM64') {'arm64'} else {'x64'}`,
   `$name = "yate-$version-windows-$arch"`,
   `$stage = Join-Path $distRoot $name`;
4. `New-Item -ItemType Directory -Force $distRoot`; if `$stage` exists,
   `Remove-Item -Recurse -Force $stage`;
5. onefile: `Copy-Item $artifact $stage\yate.exe`
   ($artifact is already dist\yate.exe);
   onedir: `Copy-Item -Recurse dist\yate\* $stage\` (create $stage first);
6. Checksum:

   ```powershell
   $hash = (Get-FileHash $stage\yate.exe -Algorithm SHA256).Hash.ToLower()
   "$hash  yate.exe" | Set-Content -Encoding ascii $stage\SHA256SUMS.txt
   ```

7. Smoke test: `& $stage\yate.exe --version`, verifying the output contains `$version`;
8. Print the collection result (absolute path, folder size in MB); extend
   the help text (`.SYNOPSIS`/`.EXAMPLE`) with:

   ```text
   .\pack\pack.ps1 -OneFile -Dist release
   .\pack\pack.ps1 --dist D:\releases\yate
   ```

### 4.2 `pack/pack.bat`

Zero logic changes (`%*` already passes through); only add an example to
the header comment:

```bat
rem    pack\pack.bat --onefile --dist release
```

### 4.3 `pack/pack.sh`

**A. Fix the global fallback (required, before `--dist`)**

Replace the existing fallback logic at [pack.sh:55-59](pack/pack.sh#L55-L59):

```bash
if [ -x "$root/.venv/bin/python" ]; then
    py="$root/.venv/bin/python"
else
    py="python3"   # ← delete this fallback
fi
```

with an immediate error when `.venv` is not found:

```bash
py="$root/.venv/bin/python"
if [ ! -x "$py" ]; then
    echo "error: .venv not found at '$py'." >&2
    echo "       Run 'python3 -m venv .venv && . .venv/bin/activate && pip install -e '.[build,ts]' first." >&2
    echo "       Falling back to system python is disabled to avoid installing the yate" >&2
    echo "       entry script into the global bin/ directory." >&2
    exit 1
fi
```

**B. Add the `--dist` parameter and collection stage**

Add `--dist|-d` to the argument-parsing loop (the next argument is the
directory; `--dist=DIR` is also accepted); unknown-argument handling keeps
the existing error. After a successful build, implement symmetrically:

1. `dist_root="$(cd "$root" && realpath -m -- "$dist_arg")"`
   (`realpath -m` allows the target to not exist);
2. `version="$("$py" -c 'from yate import __version__; print(__version__)')"`;
3. `arch="$(uname -m)"`: x86_64→x64, aarch64→arm64;
   `stage="$dist_root/yate-$version-linux-$arch"`;
4. `mkdir -p`; `[ -e "$stage" ] && rm -rf "$stage"`;
5. onefile: copy `dist/yate` → `$stage/yate` (note the Linux artifact has
   no extension; the executable bit is preserved by the copy during the
   smoke test, with an explicit `chmod 0755` as a safety net);
   onedir: `cp -a dist/yate/. "$stage/"`;
6. `(cd "$stage" && sha256sum yate > SHA256SUMS.txt)`;
7. Smoke test: `"$stage/yate" --version | grep -q "$version"`;
8. Add `--dist DIR` usage and examples to the help text (show_help
   comment block).

### 4.4 `.gitignore`

Add one line:

```gitignore
# Local release staging (pack --dist)
release/
```

`release/` serves as the documentation example directory; users passing any
other directory are unaffected.

---

## 5. Edge Cases and Error Scenarios

| Scenario | Behavior |
|------|------|
| `--dist` not passed | Exactly the same as today; no extra directories created |
| Target root directory missing | Created automatically (including multi-level parents) |
| Version subdirectory exists | Only that subdirectory is deleted/recreated; other version directories preserved as-is |
| Target is a file, not a directory | New-Item/mkdir fails → exit 1, error message includes the path |
| Version read fails (broken environment) | Exit 1 with an explicit message that `__version__` cannot be read; dist artifacts preserved |
| `--version` smoke test fails after copy | Exit 1; the stage directory is kept for debugging and its path printed |
| `--dist` together with `-Help` | Existing help takes precedence (exit 0) |
| Target on another drive / UNC path | Copy-Item / cp supports it; smoke test runs via absolute path |
| Path contains spaces / non-ASCII | All variables quoted; ps1 uses `Join-Path`/`GetFullPath` |
| `.venv` missing | Exit code 1 immediately with the venv-creation command; **never** fall back to system python, avoiding global `Scripts/` pollution |
| Existing global pollution | The script does not auto-uninstall the global yate; the error message points to manual cleanup commands (Appendix A) |

---

## 6. Testing and Verification

Script testing is manual + repeatable commands (the repo has no shell test
infrastructure):

```powershell
# 1. No-option regression: behavior unchanged
.\pack\pack.ps1
# Only dist\yate\ appears; no release\ is created

# 2. onedir collection (relative directory)
.\pack\pack.ps1 --dist release
# Expect release\yate-<version>-windows-x64\ to exist
#   - yate.exe is executable: .\release\yate-*\yate.exe --version contains the version
#   - SHA256SUMS.txt exists and the hash verifies:
cd (Get-ChildItem release\yate-* | Select-Object -First 1).FullName
(Get-Content SHA256SUMS.txt).Split(' ')[0]
(Get-FileHash yate.exe).Hash.ToLower()   # the two match

# 3. onefile collection (absolute path + repeated run overwrite)
.\pack\pack.ps1 -OneFile -Dist D:\tmp\yate-releases
.\pack\pack.ps1 -OneFile -Dist D:\tmp\yate-releases
# The same-name version directory is cleanly replaced with no stale files;
# sibling version directories are preserved

# 4. bat pass-through
.\pack\pack.bat --onefile --dist release

# 5. Smoke failure visibility (optional manual check: corrupt the copy by
#    hand afterwards and observe the error message)
```

```bash
# Linux (when an environment is available)
./pack/pack.sh --onefile --dist release
release/yate-*-linux-x64/yate --version
( cd release/yate-*-linux-x64 && sha256sum -c SHA256SUMS.txt )
```

Manual checkpoints:

- Exit codes: 0 on success, 1 on copy/smoke failure;
- Rebuilding into the same-name directory yields content strictly equal to
  this build's artifacts (file-count comparison for onedir);
- Paths with spaces (`--dist "D:\my releases"`) work fine;
- `git status` does not show `release/` (gitignore takes effect).

**Global fallback fix verification (Windows)**:

```powershell
# 1. Temporarily rename .venv and confirm the script errors out instead of
#    using the global python
Rename-Item .venv .venv.bak
.\pack\pack.ps1
# Expect: exit code 1, error message contains ".venv not found", and the
# global Scripts\yate.exe is NOT regenerated
Rename-Item .venv.bak .venv

# 2. Confirm .venv\Scripts\yate.exe exists and the global Scripts\yate.exe does not
Test-Path .venv\Scripts\yate.exe     # True
where.exe yate                        # should not list the global Python path
```

**Manual cleanup of existing global pollution (if where.exe yate still
shows a global path)**:

```powershell
# After locating the global Python installation directory, delete its yate
# entry under Scripts; e.g. global Python at C:\Python311:
del "C:\Python311\Scripts\yate.exe"
del "C:\Python311\Scripts\yate-script.py"
# Or uninstall with the global pip (do NOT use the .venv pip):
py -3.11 -m pip uninstall yate
```

---

## 7. File Change List

| File | Operation | Description |
|------|------|------|
| `pack/pack.ps1` | Modify | (1) Remove the `.venv`→system python fallback; error out if missing; (2) add the `-Dist/--dist/-d` parameter, collection stage (version directory, overwrite, hash, smoke test), help text |
| `pack/pack.sh` | Modify | (1) Remove the `.venv`→system python3 fallback; error out if missing; (2) add `--dist/-d` argument parsing and symmetric collection logic, help comments |
| `pack/pack.bat` | Modify | Header comment examples only (logic remains pass-through) |
| `.gitignore` | Modify | Ignore the `release/` example collection directory |
| `yate/resources/manual.zh.md` / `manual.en.md` | Modify | Release appendix documents `--dist` usage and the collection directory layout; also reminds "package inside .venv" |
| `.trae/documents/dist-copy-plan.md` | Add | This document |

> This plan is independent of the changelog plan and can be implemented on
> its own; if both land together, the execution order is changelog refresh
> → PyInstaller build → `--dist` collection, with no coupling between them.

---

## 8. Possible Future Extensions

- `--zip`: additionally compress the collection into
  `yate-<version>-<os>-<arch>.zip` (Compress-Archive / zip -r), directly
  usable as a Gitee Release attachment;
- When the version carries a `dev`/local-build suffix (e.g.
  `0.2.0.dev3+g<hash>`), automatically append a short hash so repeated dev
  builds do not overwrite each other;
- `--publish` as a real upload action (Gitee Release API + `GITEE_TOKEN`),
  layered above the local `--dist`, which would then be its first step;
- While collecting, also write a `BUILDINFO.txt` (python version, build
  time, commit hash, spec mode), echoing the `--diag` information.

---

## Appendix A: Cleanup Guide for Existing Global Pollution

Symptom: the path listed by `where.exe yate` (Windows) or `which yate`
(Linux) points into the **global** Python's `Scripts/` (or `bin/`) rather
than `.venv`.

Root cause: during some packaging run, `.venv` was missing, the pack
script fell back to the system python and ran
`pip install -e ".[build,ts]"`, and the `pyproject.toml`
`[project.scripts] yate = "yate.cli:main"` wrote the entry script into the
global directory.

**Cleanup steps (Windows)**:

```powershell
# 1. Locate the global Python (the entry in where.exe output that is not .venv)
where.exe yate

# 2a. Delete the global entry scripts directly (assume global Python at C:\Python311)
del "C:\Python311\Scripts\yate.exe"
del "C:\Python311\Scripts\yate-script.py"

# 2b. Or uninstall with the global pip (use the py launcher with a version
#     to avoid accidentally using the .venv pip)
py -3.11 -m pip uninstall yate

# 3. Confirm it is clean
where.exe yate      # should show only .venv paths or nothing
```

**Cleanup steps (Linux)**:

```bash
# 1. Confirm which yate points to the global installation
which yate          # e.g. /usr/local/bin/yate

# 2. Uninstall with the global pip (do NOT use the .venv pip)
/usr/bin/python3 -m pip uninstall yate
# Or delete directly
sudo rm -f /usr/local/bin/yate /usr/local/bin/yate-script.py

# 3. Confirm
which yate          # should show only .venv paths or nothing
```

After cleanup, re-activate `.venv` and install:

```powershell
.\.venv\Scripts\Activate.ps1
pip install -e ".[build,ts]"
# yate now lives only under .venv\Scripts\
```
