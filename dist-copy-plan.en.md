# Implementation Plan for the `--dist` Artifact Collection Option in the pack Script


> **Implementation Status**: ✅ Implemented — 2026-10-05 full verification: the documentation description is consistent with the code artifacts.

>

> - pack/pack.ps1: removed the `.venv` → system python fallback (errors out directly when `.venv` is not found), and added the `-Dist/--dist/-d` parameter and collection section (versioned directory `yate-<ver>-windows-<arch>`, overwrite/rebuild in place, `SHA256SUMS.txt`, `yate.exe --version` smoke test).

> - pack/pack.sh: symmetrically implemented `--dist|-d` (including the `--dist=DIR` form) and Linux collection; pack/pack.bat comments have been supplemented with examples.

> - .gitignore now ignores `release/`; the manual's publishing appendix has been supplemented with `--dist` usage (manual.en.md / manual.zh.md).



> Add a unified `--dist <dir>` option to the three pack scripts (pack.ps1 / pack.bat / pack.sh): after a successful PyInstaller build, collect the artifacts into a versioned subdirectory of the specified directory by **version + platform + architecture**, for convenient direct packaging, distribution, or upload to a Gitee Release. Only local copy — no upload, no push.

>

> Also fix an independent defect: when `.venv` is missing, the pack script silently falls back to the system Python, after which `pip install -e ".[build,ts]"` installs the `yate` entry script into the global `Scripts/`. This plan changes the fallback to "error out when `.venv` is not found", eliminating global pollution at the mechanism level.



---


## 1. Current State (Based on Code Facts)


| Fact | Evidence |
|------|------|
| Build artifacts in two forms | onedir: `dist/yate/` (whole directory, contains yate.exe + runtime); onefile: `dist/yate.exe` |
| Main logic in ps1 | ](../../pack/pack.ps1): select interpreter → install build extra → choose spec based on `-OneFile` → PyInstaller → verify artifact exists → print size |
| bat is a pure pass-through wrapper | ](../../pack/pack.bat): `powershell ... %*`, adding parameters only requires editing the help comments |
| Linux script is symmetric | ](../../pack/pack.sh): bash implements the same flow, parameters `--onefile/-1/-h` |
| Scripts always run at repo root | ps1 `Push-Location $root`; sh `cd "$root"`, relative paths are anchored to the root |
| Version number is readable | `__version__` in `yate/__init__.py` (the single source of truth after the changelog plan; currently 0.1.0); the build extra is installed via `pip install -e .`, so the build python can import directly |
| `dist/` is already gitignored | ](../../.gitignore#L13); no separate publishing collection directory yet |
| changelog refresh already happens before packaging | the `generate --bundle-only` in the changelog plan (best-effort); this option runs after it |
| Interpreter fallback defect | ](../../pack/pack.ps1#L54-L57): falls back to global `python` when `.venv\Scripts\python.exe` does not exist; ](../../pack/pack.sh#L55-L59) similarly falls back to `python3`. The subsequent `pip install -e ".[build,ts]"` writes the `yate` entry script (pyproject `[project.scripts] yate = "yate.cli:main"`) into the global `Scripts/`, causing global pollution |
| Global pollution has already occurred | the global Python `Scripts/yate.exe` already exists in the user's environment (written by a packaging run when `.venv` was missing, or a manual `pip install -e .`), so cleanup instructions need to be provided |



---


## 2. Locked Specifications


1. **Option naming**: unified `--dist <dir>` (PowerShell parameter `-Dist`, bat passes through as-is). Do not use `--publish`: publish implies uploading/publishing to a remote, but this feature only does local copying and initiates no network operations.

2. **Value passing**: explicitly pass a directory, with no default directory provided — when `--dist` is not passed, behavior is exactly the same as now (only builds to `dist/`, zero impact).

3. **Relative path baseline**: relative directories are always resolved relative to the repo root (scripts already cd to the root).

4. **Collection layout**: artifacts are copied into a versioned subdirectory under the target directory, building one self-contained folder at a time:


   ```text

   <dist目录>/

     yate-0.1.0-windows-x64/

       yate.exe                 # onefile：单个 exe

       SHA256SUMS.txt           # 对 yate.exe 的校验值

     yate-0.1.0-windows-x64/    # onedir：整目录内容平铺

       yate.exe

       _internal/ ...

       SHA256SUMS.txt           # 对 yate.exe 的校验值（不含内部 DLL，

                                #  onedir 完整性以整目录拷贝为准）

   ```


   Naming rule: `yate-<version>-<os>-<arch>`

   - os: `windows` / `linux` (macOS build not yet supported, not pre-assumed)

   - arch: x64 / arm64 (Windows reads `PROCESSOR_ARCHITECTURE`, AMD64→x64, ARM64→arm64; Linux reads `uname -m`, x86_64→x64, aarch64→arm64, others kept as-is)

5. **Overwrite strategy**: when the target versioned subdirectory already exists, delete that subdirectory first then copy (ensuring the contents strictly match this build, with no leftover old files); never delete the target root directory or other version subdirectories.

6. **Failure handling**: copy failure (disk full, permission, illegal path) → error with exit code 1, but the original build artifacts inside `dist/` are preserved untouched.

7. **Checksum file**: after copying, generate `SHA256SUMS.txt` inside the version directory (one line `<sha256>  yate.exe`) for Gitee Release attachment verification; each platform uses its native command to compute the hash (PowerShell `Get-FileHash`, Linux `sha256sum`).

8. **Smoke verification**: after copying, run `<version dir>/yate.exe --version` once (on Linux, `./yate --version`); success requires the output to contain the current version number; on failure, exit code 1 with a hint.

9. **onedir copy method**: on Windows, simply use `Copy-Item -Recurse` for whole-directory copy; do not introduce environment-dependent tools like robocopy/rsync.

10. **Interpreter must come from `.venv` (fix global pollution)**: the pack script no longer falls back to the system Python. If `.venv\Scripts\python.exe` (Windows) or `.venv/bin/python` (Linux) does not exist, immediately error out with exit code 1, prompting the user to run `python -m venv .venv` first. This mechanically guarantees that `pip install -e` only writes the `yate` entry script into `.venv`, never polluting the global `Scripts/`.

11. **Cleanup of existing global pollution**: do not automatically perform global uninstallation in the script (high risk of collateral damage); instead, provide manual cleanup commands in the error message and this plan's appendix (delete the global `Scripts/yate.exe` / `yate-script.py`, or use global `pip uninstall yate`).



---


## 3. Execution Flow


```mermaid

flowchart TD

    A[PyInstaller 构建成功<br/>dist/ 内产物校验通过] --> B{传入 --dist?}

    B -->|否| C[维持现状：打印构建结果，退出 0]

    B -->|是| D[读取 __version__<br/>解析 os/arch → 版本目录名]

    D --> E[目标根目录不存在则创建]

    E --> F[同名版本子目录已存在 → 仅删除该子目录]

    F --> G{构建模式}

    G -->|onefile| H[复制 dist/yate.exe → 版本目录/]

    G -->|onedir| I[复制 dist/yate/* → 版本目录/]

    H --> J[生成 SHA256SUMS.txt]

    I --> J

    J --> K[执行 yate --version 冒烟验证]

    K --> L[打印归集路径与大小，退出 0]

    style B fill:#fff3e0,color:#e65100

    style F fill:#bbdefb,color:#0d47a1

    style K fill:#c8e6c9,color:#1a5e20

```



---


## 4. Implementation Details


### 4.1 `pack/pack.ps1`


**A. Fix the global fallback (mandatory, before `--dist`)**


Replace the existing fallback logic at ](../../pack/pack.ps1#L54-L57):


```powershell

$pythonExe = Join-Path $root ".venv\Scripts\python.exe"

if (-not (Test-Path $pythonExe)) {

    $pythonExe = "python"   # ← 删除此回退

}

```



Change it to error out directly when `.venv` is not found:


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



**B. Add the `--dist` parameter and collection section**


Add to the param block:


```powershell

[Alias("d")]

[string]$Dist = ""

```



Insert the collection section after a successful build and after the existing artifact size is printed (only when `$Dist -ne ""`):


1. `$distRoot = [System.IO.Path]::GetFullPath((Join-Path $root $Dist))` — relative path anchored to repo root (do not use `Resolve-Path`, the directory may not exist at this point);

2. Version: `$version = (& $pythonExe -c "from yate import __version__; print(__version__)").Trim()`, call `Stop-WithMessage` if the value cannot be obtained;

3. Platform triplet: `$arch = if ($env:PROCESSOR_ARCHITECTURE -eq 'ARM64') {'arm64'} else {'x64'}`, `$name = "yate-$version-windows-$arch"`, `$stage = Join-Path $distRoot $name`;

4. `New-Item -ItemType Directory -Force $distRoot`; if `$stage` exists, `Remove-Item -Recurse -Force $stage`;

5. onefile: `Copy-Item $artifact $stage\yate.exe` ($artifact is already dist\yate.exe);

   onedir: `Copy-Item -Recurse dist\yate\* $stage\` (create $stage first);

6. Checksum:


   ```powershell

   $hash = (Get-FileHash $stage\yate.exe -Algorithm SHA256).Hash.ToLower()

   "$hash  yate.exe" | Set-Content -Encoding ascii $stage\SHA256SUMS.txt

   ```



7. Smoke test: `& $stage\yate.exe --version`, verify the output contains `$version`;

8. Print the collection result (absolute path, folder size in MB), and supplement the help text (`.SYNOPSIS`/`.EXAMPLE`) with:


   ```text

   .\pack\pack.ps1 -OneFile -Dist release

   .\pack\pack.ps1 --dist D:\releases\yate

   ```



### 4.2 `pack/pack.bat`


Zero logic changes (`%*` already passes through), only supplement the header comment with an example:


```bat

rem    pack\pack.bat --onefile --dist release

```



### 4.3 `pack/pack.sh`


**A. Fix the global fallback (mandatory, before `--dist`)**


Replace the existing fallback logic at ](../../pack/pack.sh#L55-L59):


```bash

if [ -x "$root/.venv/bin/python" ]; then

    py="$root/.venv/bin/python"

else

    py="python3"   # ← 删除此回退

fi

```



Change it to error out directly when `.venv` is not found:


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



**B. Add the `--dist` parameter and collection section**


Add `--dist|-d` to the argument parsing loop (its next argument is the directory, `--dist=DIR` is also accepted); keep the existing error handling for unknown arguments. After a successful build, implement symmetrically:


1. `dist_root="$(cd "$root" && realpath -m -- "$dist_arg")"` (`realpath -m` allows the target to not exist);

2. `version="$("$py" -c 'from yate import __version__; print(__version__)')"`;

3. `arch="$(uname -m)"`: x86_64→x64, aarch64→arm64;

   `stage="$dist_root/yate-$version-linux-$arch"`;

4. `mkdir -p`; `[ -e "$stage" ] && rm -rf "$stage"`;

5. onefile: copy `dist/yate` → `$stage/yate` (note that Linux artifacts have no extension; the `chmod +x` attribute is preserved through the Copy, with an explicit `chmod 0755` as a fallback);

   onedir `cp -a dist/yate/. "$stage/"`;

6. `(cd "$stage" && sha256sum yate > SHA256SUMS.txt)`;

7. `"$stage/yate" --version | grep -q "$version"` smoke test;

8. Supplement the help text (show_help comment block) with `--dist DIR` usage and examples.



### 4.4 `.gitignore`


Add one line:


```gitignore

# Local release staging (pack --dist)

release/

```



`release/` serves as the documentation example directory; users passing any other directory are unaffected.



---


## 5. Boundary and Error Scenarios


| Scenario | Behavior |
|------|------|
| `--dist` not passed | exactly the same as current behavior, no extra directories created |
| target root directory does not exist | auto-created (including multi-level parent directories) |
| version subdirectory already exists | only delete/rebuild that subdirectory; other version directories are preserved as-is |
| target is a file rather than a directory | New-Item/mkdir fails → exit 1, error message includes the path |
| version number read fails (environment anomaly) | exit 1, clearly prompting that `__version__` cannot be read; dist artifacts preserved |
| `--version` smoke test fails after copy | exit 1, keep the stage directory for troubleshooting and print its path |
| `--dist` and `-Help` together | existing help takes priority (exit 0) |
| target on another drive/UNC path | Copy-Item / cp supported; smoke test runs with absolute path |
| path contains spaces/Chinese | quote all variables; ps1 uses `Join-Path`/`GetFullPath` |
| `.venv` does not exist | directly exit code 1, prompt with the command to create the venv; never fall back to system python, avoiding global `Scripts/` pollution |
| global pollution already exists | script does not auto-uninstall global yate; error message provides manual cleanup commands (see Appendix A) |



---


## 6. Testing and Verification


Script testing is mainly manual + repeatable commands (the repo has no shell test infrastructure):


```powershell

# 1. 无选项回归：行为不变

.\pack\pack.ps1

# 仅出现 dist\yate\，不产生 release\



# 2. onedir 归集（相对目录）

.\pack\pack.ps1 --dist release

# 期望 release\yate-<version>-windows-x64\ 存在

#   - yate.exe 可执行：.\release\yate-*\yate.exe --version 含版本号

#   - SHA256SUMS.txt 存在且哈希校验通过：

cd (Get-ChildItem release\yate-* | Select-Object -First 1).FullName

(Get-Content SHA256SUMS.txt).Split(' ')[0]

(Get-FileHash yate.exe).Hash.ToLower()   # 两者一致



# 3. onefile 归集（绝对路径 + 重复执行覆盖）

.\pack\pack.ps1 -OneFile -Dist D:\tmp\yate-releases

.\pack\pack.ps1 -OneFile -Dist D:\tmp\yate-releases

# 同名版本目录被干净替换，无旧文件残留；同级其他版本目录保留



# 4. bat 透传

.\pack\pack.bat --onefile --dist release



# 5. 冒烟失败可见（可选人为验证：复制后手工破坏再观察报错口径）

```



```bash

# Linux（有环境时）

./pack/pack.sh --onefile --dist release

release/yate-*-linux-x64/yate --version

( cd release/yate-*-linux-x64 && sha256sum -c SHA256SUMS.txt )

```



Manual checkpoints:


- Exit codes: success 0, copy failure/smoke failure 1;

- Repeated builds of the same-named directory must be strictly equal to this build's artifacts (file count comparison can be done for onedir);

- Paths containing spaces (`--dist "D:\my releases"`) work normally;

- `git status` does not show `release/` (gitignore in effect).



**Global fallback fix verification (Windows)**:


```powershell

# 1. 把 .venv 临时改名，确认脚本直接报错而不是用全局 python

Rename-Item .venv .venv.bak

.\pack\pack.ps1

# 期望：退出码 1，错误信息含 ".venv not found"，且全局 Scripts\yate.exe 没有被重新生成

Rename-Item .venv.bak .venv



# 2. 确认 .venv\Scripts\yate.exe 存在，全局 Scripts\yate.exe 不存在

Test-Path .venv\Scripts\yate.exe     # True

where.exe yate                        # 不应列出全局 Python 路径

```



**Manual cleanup of global pollution (if where.exe yate still shows a global path)**:


```powershell

# 找到全局 Python 安装目录后，删除其 Scripts 下的 yate 入口

# 例如全局 Python 在 C:\Python311：

del "C:\Python311\Scripts\yate.exe"

del "C:\Python311\Scripts\yate-script.py"

# 或用全局 pip 卸载（注意不要用 .venv 的 pip）：

py -3.11 -m pip uninstall yate

```



---


## 7. File Change List


| File | Operation | Description |
|------|------|------|
| `pack/pack.ps1` | Modify | (1) remove `.venv`→system python fallback, error out if not found; (2) add `-Dist/--dist/-d` parameter, collection section (versioned directory, overwrite, hash, smoke test), help text |
| `pack/pack.sh` | Modify | (1) remove `.venv`→system python3 fallback, error out if not found; (2) add `--dist/-d` parameter parsing and symmetric collection logic, help comments |
| `pack/pack.bat` | Modify | only supplement header comment with examples (logic still pass-through) |
| `.gitignore` | Modify | ignore `release/` example collection directory |
| `yate/resources/manual.zh.md` / `manual.en.md` | Modify | publishing appendix adds `--dist` usage and collection directory layout; also reminds to "package inside `.venv`" |
| `.trae/documents/dist-copy-plan.md` | New | this document |



> This plan is independent from the changelog plan and can be implemented separately; if both land together, the execution order is changelog refresh → PyInstaller build → `--dist` collection, with no coupling between them.



---


## 8. Future Extensible Directions


- `--zip`: additionally compress into `yate-<version>-<os>-<arch>.zip` after collection (Compress-Archive / zip -r), to be used directly as a Gitee Release attachment;

- When the version number contains a dev/local build suffix (e.g. `0.2.0.dev3+g<hash>`), automatically append a short hash to avoid multiple dev builds overwriting each other;

- `--publish` as the real upload action (Gitee Release API + `GITEE_TOKEN`), layered on top of local `--dist`, with this option being its first step;

- When collecting, also write a `BUILDINFO.txt` (python version, build time, commit hash, spec mode), echoing the `--diag` information.



---


## Appendix A: Cleanup Guide for Existing Global Pollution


Symptoms: the path listed by `where.exe yate` (Windows) or `which yate` (Linux) points to the global Python's `Scripts/` (or `bin/`), not `.venv`.


Root cause: during some packaging run, `.venv` did not exist, the pack script fell back to system python and ran `pip install -e ".[build,ts]"`, and pyproject.toml's `[project.scripts] yate = "yate.cli:main"` wrote the entry script to the global directory.


**Cleanup steps (Windows)**:


```powershell

# 1. 定位全局 Python（where.exe 输出中排除 .venv 的那条）

where.exe yate



# 2a. 直接删除全局入口脚本（假设全局 Python 为 C:\Python311）

del "C:\Python311\Scripts\yate.exe"

del "C:\Python311\Scripts\yate-script.py"



# 2b. 或用全局 pip 卸载（用 py 启动器指定版本，避免误用 .venv 的 pip）

py -3.11 -m pip uninstall yate



# 3. 确认已清理干净

where.exe yate      # 应只剩 .venv 路径或无输出

```



**Cleanup steps (Linux)**:


```bash

# 1. 确认 which yate 指向全局

which yate          # 例如 /usr/local/bin/yate



# 2. 用全局 pip 卸载（不要用 .venv 的 pip）

/usr/bin/python3 -m pip uninstall yate

# 或直接删除

sudo rm -f /usr/local/bin/yate /usr/local/bin/yate-script.py



# 3. 确认

which yate          # 应只剩 .venv 路径或无输出

```



After cleanup, reactivate `.venv` and install:


```powershell

.\.venv\Scripts\Activate.ps1

pip install -e ".[build,ts]"

# 此时 yate 只在 .venv\Scripts\ 下

```
