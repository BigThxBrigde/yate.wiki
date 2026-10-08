# pyright Linux Platform Error Fix Plan (pipeline-145)


Branch: `fix/pipeline-145`. Status: **Implemented** (this document is the final execution record).



## I. Background and Root Cause (Investigation Findings)



The CI `lint` job (`.github/workflows/test.yml`, `runs-on: ubuntu-latest`) runs

`pyright` (strict zero-diagnostic gate) and reports **315 errors**; the same command locally on Windows yields 0 errors.

Root cause: pyright's resolution of **Windows-specific stdlib stubs** (`ctypes.WinDLL` / `wintypes` /

`winreg`, only visible in Windows sessions on the typeshed side) is determined by the **session platform**. When the session platform

is not explicitly specified, it follows the **host OS** — the CI host is Linux, so:

1. `yate/editor_term/pty_proc.py` (~280 errors): the module-level `_ConPty` class references

   `ctypes` / `wintypes` / `_COORD`, etc., bound inside the `if os.name == "nt":` block,

   which are treated as undefined under Linux analysis (baseline rule distribution: reportUndefinedVariable 111,

   reportUnknownMemberType 154, reportUnknownVariableType 30,

   reportAttributeAccessIssue 13, reportUnknownArgumentType 6,

   reportRedeclaration 1);

2. `yate/services/fonts.py` (~31 errors): the `import winreg` inside a function is invisible under a Linux

   session, causing cascading Unknown / attribute errors at each site;

3. `yate/keyproto/driver_windows.py` (4 errors): textual's `drivers/win32.py` `KERNEL32` / `GetStdHandle` originate

   from `ctypes.WinDLL`, which is Unknown under a Linux session.



Local reproduction: `python -m pyright --pythonplatform Linux` → 315 errors, matching CI

line by line. The Gitee pipeline only runs pytest and is unaffected.



## II. Goals and Non-Goals



**Goal**: Restore zero diagnostics for CI lint on ubuntu; minimal changes, no touching of code or architectural layering.



**Non-Goal**: This round does not modify `yate/` source code; lint under a Linux session (POSIX branch static checking)

is deferred as future work (noted in the workflow comments).



## III. Solution Decision (with two rounds of empirical back-and-forth)



- **Final choice: Plan D — CI lint step explicitly runs `pyright --pythonplatform Windows`**.

  A one-line pipeline change; the flag's adjudicating power over stub gating is empirically proven — adding

  `--pythonplatform Linux` on a Windows host fully reproduces CI's 315 errors (flag > host), and symmetrically

  adding `--pythonplatform Windows` on a Linux host yields the all-green semantics consistent with local.

  Noted in the workflow comments: **Linux-platform lint is future work**, premised on Windows-specific

  modules being able to pass cleanly under a POSIX analysis session first.

- **Plan A (code-level dual-platform consolidation) — implemented then fully reverted**: `_ConPty` moved into the nt block

  (311 lines of mechanical re-indentation), three `import winreg` sites in fonts.py changed to

  `importlib.import_module` (and registered in `tests/test_pack_spec.py`'s

  `_REVIEWED_DYNAMIC_IMPORTS` governance table), `ctypes.windll` and

  `win32.GetStdHandle` / `win32.KERNEL32` changed to `getattr` literals. Both-platform

  pyright measured at 0 errors; all techniques verified via probes (`import_module`→ModuleType,

  `getattr(literal)`, `cast(ModuleType)` — all three forms zero-diagnostic under both session platforms;

  note that `cast(ModuleType, win32.KERNEL32)` cannot suppress the Unknown diagnostic inside the cast argument,

  so `getattr` must be used). **Reverted per user decision**, kept as a mature roadmap for the Linux lint

  follow-up item (can be redone directly using the above techniques).

- **Plans B/C/E/F (rejected, evidence in first-round record)**: `[tool.pyright]` top-level /

  `executionEnvironments`' `pythonPlatform` only affects `sys.platform` /

  `os.name` branch pruning, **cannot pin typeshed stub visibility**; moving the lint job to

  `windows-latest` adds cost and likewise shrinks the check coverage.



## IV. Implementation (Final Diff)



Only changed one line in the lint step of `.github/workflows/test.yml` (with a mechanism comment and

a note on the Linux follow-up item):



```yaml

run: pyright --pythonplatform Windows

```



`pyproject.toml` and `yate/`, `tests/` have no net change (Plan A fully reverted).



## V. Acceptance Results



| Gate | Command | Result |
|---|---|---|
| Reproduction baseline | `pyright --pythonplatform Linux` | 315 errors (consistent with CI) |
| After fix (CI-equivalent command) | `pyright --pythonplatform Windows` (full-repo include set) | **0 errors** |
| Local gate (measured during Plan A validation, then reverted) | `pyright --pythonplatform Linux` + `pyright` | both 0 errors |
| Test suite | Not re-run: final net change is pure pipeline + docs (code changes during Plan A fully reverted, zero diff from master) | N/A |



## VI. Risks and Rollback



- Risk: POSIX branches are now without static checking (both CI and local analyze under Windows semantics). Mitigation:

  these branches only execute at Linux runtime anyway; the Linux pytest leg (ubuntu matrix,

  3.12/3.13) continues to cover at runtime; Linux static checking is filed as a separate follow-up item.

- Risk: pyright flag is case-sensitive (`linux` lowercase is rejected); the value must use the capitalized

  `Windows` (consistent with the CLI error message text).

- Rollback: single commit, `git revert` restores the original pipeline.
