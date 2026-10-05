# plan-b: Freeze-build supplement for yate dist-info (wave-1)



> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: documentation self-statement is consistent with code artifacts.



## I. Exclusive file list



Only the following two files are changed; no other files are touched:



- `pack/yate.spec`

- `pack/yate-onefile.spec`



## II. Current-state evidence (file:line)



- ](../../../pack/yate.spec#L71-L80): the ts loop iterates over

  `tree_sitter` / `tree_sitter_python` / `tree_sitter_bash` and calls

  `copy_metadata(_ts_pkg)` for each, with a comment stating that the dist-info is

  for `importlib.metadata.version()` probing — **yate's own dist-info is not included**;

- ](../../../pack/yate-onefile.spec#L78-L87): structurally identical loop,

  also missing;

- `datas` aggregation point: ](../../../pack/yate.spec#L104-L114) and

  the onefile spec's `Analysis(datas=datas + ts_datas, ...)`;

- Consequence: after plan-a lands, `importlib.metadata.requires("yate")` inside the exe

  raises `PackageNotFoundError`, and the `[packages]` section degrades to `<probe failed>` —

  the frozen path regresses and must be fixed together with plan-a.



## III. Specific changes (both specs are structurally identical)



Append a block after the ts loop (roughly after line 80 in yate.spec, after line 87 in the onefile spec):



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



Do not modify the ts loop body itself (the Windows blocked-version guard and the

`--diag` `version()` fixed-point probe continue to depend on those three metadata entries).



> Iteration record (discovered during wave-2 freeze smoke test): the initial version only

> included `copy_metadata("yate")`; the section rendered correctly inside the exe but

> reported `pyperclip : not installed` (code was bundled, dist-info was not); after adding the

> core-dependency dist-info loop, retesting passed.



## IV. Verification plan



| Target | Command | Pass criterion |
|---|---|---|
| Static confirmation (within wave-1) | Code review: both specs contain `copy_metadata("yate")` and are merged into datas | Review passes |
| Freeze joint smoke test (wave-2, deferred due to long build time) | `powershell -File pack\pack.ps1` | Build succeeds, artifact `dist\yate\yate.exe` |
| exe internal packages section (wave-2) | `dist\yate\yate.exe --diag` | `[packages]` section renders correctly: contains `core:` label, pyperclip line, no `<probe failed: PackageNotFoundError: yate>` |



Note: `pack\pack.ps1` defaults to onedir mode (`dist\yate\yate.exe`); the script self-checks

`.venv\Scripts\python.exe`, and auto-runs `pip install -e ".[build,ts]"` when PyInstaller is

missing (executed inside the worktree sandbox, no global pollution). On build failure, record

truthfully and downgrade to code-review confirmation; do not block the other wave-2 gates.



## V. Risks and rollback



- `copy_metadata("yate")` cannot find yate dist-info in the build environment → PyInstaller

  fails explicitly at build time, which is an explicit failure (the build environment already

  runs `pip install -e .`, so this cannot happen);

- Rollback = revert the appended blocks in both specs.
