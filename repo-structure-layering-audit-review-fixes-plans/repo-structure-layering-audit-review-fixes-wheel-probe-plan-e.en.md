# Sub-plan e — wheel resource manifest forensic check (Fix-D2 / audit S-11)

- Master overview: [`overview.md`](overview.md)｜Main plan: [`../repo-structure-layering-audit-review-fixes-plan.md`](../repo-structure-layering-audit-review-fixes-plan.md)

- Wave: wave-3｜Exclusive files: none (**forensic read only**; deliverable is conclusion text; build output written to a temporary directory)

- Prerequisites: wave-1 / wave-2 complete (this step does not modify repository files)

## I. Objective

Verify whether `yate/resources/` (a namespace directory without `__init__.py`), `yate/docs/`,

and `yate/extensions/*.example` are packaged into the wheel by hatchling — i.e.

whether the claims noted under `[tool.hatch.build.targets.wheel]` in `pyproject.toml` hold true.

## II. Steps (copy-paste executable)

```powershell

# 1) 隔离构建（pip 自动在临时环境安装构建后端 hatchling，不污染本 worktree 的 .venv）

$out = Join-Path $env:TEMP 'yate-wheel-probe'

New-Item -ItemType Directory -Force -Path $out | Out-Null

.venv\Scripts\python.exe -m pip wheel . --no-deps -w $out



# 2) 列出 wheel 内的资源条目并与 pyproject 声明比对

.venv\Scripts\python.exe -c "import glob, zipfile, pathlib; w = sorted(glob.glob(str(pathlib.Path(r'$out') / 'yate-*.whl')))[-1]; z = zipfile.ZipFile(w); names = z.namelist(); [print(n) for n in names if n.startswith(('yate/resources/', 'yate/docs/', 'yate/extensions/'))]; print('TOTAL', len(names))"

```

- Expected entries: `yate/resources/*.tcss` (16), `yate/resources/manual.*.md` / `changelog.*.md` (4),

  `yate/docs/*.md` (9), `yate/extensions/*.example` (9) + `_yate.lua` / `_yate.d.lua`;

- Determination: all of the above entries present = claim holds (S-11 closed); missing entries = record the list of missing items and register it as a

  to-do in §VII of the main plan (this round does **not** modify `pyproject.toml`; a separate plan must be raised);

- Fallback (no network / build backend unavailable): record the actual error and exit code, and register the conclusion as **unverified** with the reason stated;

  **do not** modify `pyproject.toml`, project dependencies, or the environment under any circumstances.

## III. Output

- wheel file path (temporary directory, not committed), resource entry list, `TOTAL` count, exit code;

- Conclusion (one of three): claim holds / list of missing items / unverified (with reason).

## IV. Risks and Rollback

- Forensic read only + temporary-directory artifacts: no repository changes left behind; if cleanup is needed, simply delete the temporary directory;

- If the pip build fails due to network issues: follow the fallback in §II — do not retry more than once, and do not install any dependencies.
