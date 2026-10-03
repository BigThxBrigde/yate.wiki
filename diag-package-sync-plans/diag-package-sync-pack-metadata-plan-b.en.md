# plan-b: Frozen Build — Add yate dist-info (wave-1)

> Parent outline: [overview.md](overview.md) | wave-1, parallel with plan-a (no file overlap)

## I. Exclusive File List

Only modify the following two files; do not touch any other files:

- `pack/yate.spec`
- `pack/yate-onefile.spec`

## II. Current State Evidence (file:line)

- [pack/yate.spec](../../pack/yate.spec#L71-L80): the ts loop calls
  `copy_metadata(_ts_pkg)` for each of
  `tree_sitter` / `tree_sitter_python` / `tree_sitter_bash`; the comment explicitly states the dist-info is for
  `importlib.metadata.version()`
  probing — **yate's own dist-info is not included**;
- [pack/yate-onefile.spec](../../pack/yate-onefile.spec#L78-L87): structurally identical loop,
  with the same omission;
- `datas` aggregation points: [pack/yate.spec](../../pack/yate.spec#L104-L114) and
  the onefile spec's `Analysis(datas=datas + ts_datas, ...)`;
- Consequence: once plan-a lands, `importlib.metadata.requires("yate")` inside the exe will raise
  `PackageNotFoundError`, degrading the `[packages]` section to `<probe failed>` — a regression
  in the frozen path that must be fixed together with plan-a.

## III. Concrete Changes (both specs are structurally identical)

Append the following block after the ts loop (in yate.spec after about line 80, in the onefile spec after about line 87):

```python
# yate's own + core dependencies' dist-info: diagnostics._section_packages
# derives the [packages] inventory from importlib.metadata.requires("yate")
# and probes the versions with importlib.metadata.version() -- both read
# dist-info metadata that must ship inside the frozen app (issue IKJJFI).
# Without the core entries the exe reports bundled packages (pyperclip)
# as "not installed"; textual is also covered by a contrib hook, duplicate
# datas entries are deduplicated by PyInstaller.
yate_datas = copy_metadata("yate")
for _core_pkg in ("pyperclip", "textual"):
    yate_datas += copy_metadata(_core_pkg)
```

And change the `Analysis` datas argument from `datas + ts_datas` to
`datas + ts_datas + yate_datas`.

Do not modify the ts loop body (the Windows blocked-version guard and the `--diag`
`version()` targeted probe continue to depend on those three metadata entries).

> Iteration log (found during wave-2 frozen smoke test): the first version only carried
> `copy_metadata("yate")`; inside the exe the section rendered correctly but showed
> `pyperclip : not installed` (the code was bundled, the dist-info was not);
> re-testing passed after adding the core dependency dist-info loop.

## IV. Verification Plan

| Goal | Command | Pass Criteria |
|---|---|---|
| Static confirmation (within wave-1) | Code review: both specs contain `copy_metadata("yate")` and merge it into datas | Review passed |
| Frozen joint smoke test (wave-2, deferred because builds take a long time) | `powershell -File pack\pack.ps1` | Build succeeds, artifact `dist\yate\yate.exe` |
| packages section inside exe (wave-2) | `dist\yate\yate.exe --diag` | `[packages]` section renders correctly: contains the `core:` label and the pyperclip row, with no `<probe failed: PackageNotFoundError: yate>` |

Notes: `pack\pack.ps1` defaults to onedir mode (`dist\yate\yate.exe`); the script self-checks
`.venv\Scripts\python.exe` and, if PyInstaller is missing, automatically runs `pip install -e ".[build,ts]"`
(executed inside the worktree sandbox, without polluting the global environment). If the build fails, record it truthfully and fall back to code review
confirmation, without blocking the remaining wave-2 gates.

## V. Risks and Rollback

- If `copy_metadata("yate")` cannot find the yate dist-info in the build environment → PyInstaller
  errors out directly at build time, an explicit failure (the build environment already does `pip install -e .`, so this does not hold);
- Rollback = revert the appended blocks in both specs.
