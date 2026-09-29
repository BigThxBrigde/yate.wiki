# Implementation Plan: Test Migration to pytest and ~/.yate Isolation

> **Implementation status (verified 2026-09-22): ✅ Implemented.**
>
> - `tests/conftest.py` provides the autouse `isolated_home` fixture (`Path.home` +
>   `USERPROFILE` / `HOME` → a per-test temp dir); the sentinel `tests/test_isolation.py`
>   has been added.
> - `pyproject.toml`: `dev` includes `pytest>=8.0`, and `[tool.pytest.ini_options]` is configured
>   (`testpaths = ["tests"]`, `addopts = "-q"`).
>   **(Verified 2026-09-28)** `dev` now also includes `pytest-cov>=5.0` and the tree-sitter trio
>   (`pyproject.toml:23-30`, pyright strict needs the ts stubs); `[tool.pytest.ini_options]`
>   also has `filterwarnings = ["error::RuntimeWarning"]` (:70, un-awaited coroutines fail hard).
>   The coverage threshold (75) is **not** in `addopts`, only on the CI command line — see
>   `pyproject.toml:71-76` and `.github/workflows/test.yml:69`.
> - All test files are already pytest function style (**verified 2026-09-28: now 47 `tests/test_*.py` files**
>   plus `conftest.py`), no longer relying on per-case manual HOME patching.
> - Both CI pipelines run `python -m pytest tests`; `.github/workflows/test.yml`
>   also has `fetch-depth: 0` and `python -m tools.changelog check`.

> Goal: **pytest becomes the sole test runner and assertion style** (the existing ~20 test files fully
> rewritten), and **mechanical isolation** is achieved via a global conftest fixture — no test can read or write
> the user's real `~/.yate` (yaterc, extensions, themes, crash data).
>
> Core principle: isolation comes from mechanism (an autouse fixture), not from per-case conscientious patching.

---

## 1. Current-State Facts (based on code evidence)

| Fact | Evidence |
|------|------|
| All 20 test files are unittest.TestCase style, ~8200 lines total | `tests/` directory; largest is [test_app_textual.py](tests/test_app_textual.py) at 2887 lines |
| No conftest.py, no pytest config, pytest not installed into .venv | grep at repo root shows no conftest; [pyproject.toml:20](pyproject.toml#L20) `dev = ["pyright>=1.1.400"]` |
| CI runs unittest | [.github/workflows/test.yml:67](.github/workflows/test.yml#L67), [.workflow/test.yml:57](.workflow/test.yml#L57) `python -m unittest discover -s tests` |
| **Real isolation hole ①**: every Textual pilot test **executes the user's real extensions** | [app.py:1714](yate/app.py#L1714) `on_mount → load_startup_services()`; [app.py:1808](yate/app.py#L1808) scans and loads `Path.home()/.yate/extensions` → every `app.run_test()` in test_app_textual and [test_diagnostics.py:34](tests/test_diagnostics.py#L34) triggers it |
| **Real isolation hole ②**: CLI theme startup tests scan the real theme directory | [cli.py:235](yate/cli.py#L235) `Path.home()/.yate/themes`; in test_cli only the tilde cases set HOME/USERPROFILE |
| Isolation depends on "every case remembering to patch": crash dir, yaterc exec | [crash.py:54](yate/crash.py#L54) `~/.yate/data` (creates dirs, writes files); [config.py:117](yate/config.py#L117) `~/.yate/yaterc` (**execs user Python**); test_cli avoids them by conscientiously using `patch("yate.crash.install")` + `-u NONE` |
| Existing isolation measures scattered and inconsistent | test_crash patches `Path.home`; test_cli manually saves/restores HOME/USERPROFILE ([test_cli.py:203-219](tests/test_cli.py#L203-L219)); test_config patches `user_config_path`; test_user_setup passes an explicit `base_dir` |
| Bare `YateApp()` does not read yaterc (config=None → empty defaults) | [app.py:160](yate/app.py#L160) `self.config = config if config is not None else YateConfig()` |
| Repo root has no `yaterc`/`themes/`/`extensions/`; .gitignore already contains `.pytest_cache/` | Measured: all `Test-Path` results are False |
| All `.yate` touchpoints go through `Path.home()` or `expanduser("~")` | config.py:117/220/295, crash.py:54, cli.py:235/243, app.py:767/1207/1808, user_setup.py:89, diagnostics.py:231/366, fonts.py:252 (`~/.local/share/fonts`), completion.py:291 |

## 2. Isolation Design (`tests/conftest.py`, the core of this plan)

**One autouse fixture covering all tests (function level)**, plugging both channels:

```python
# tests/conftest.py
"""Global test isolation: no test may touch the real user ~/.yate."""

from __future__ import annotations

from pathlib import Path

import pytest


@pytest.fixture(autouse=True)
def isolated_home(tmp_path: Path, monkeypatch: pytest.MonkeyPatch) -> Path:
    """Point home (Path.home + USERPROFILE/HOME) at a per-test temp dir."""
    home = tmp_path / "home"
    home.mkdir()

    def _fake_home(cls: type[Path]) -> Path:
        return home

    monkeypatch.setattr(Path, "home", classmethod(_fake_home))
    monkeypatch.setenv("USERPROFILE", str(home))
    monkeypatch.setenv("HOME", str(home))
    return home
```

Design points:

1. **Why both channels**:
   - Direct `Path.home()` calls (config.py:117, crash.py:54, app.py:1808,
     cli.py:235, user_setup.py:89, diagnostics.py:231/366, fonts.py:252)
     → hit by `monkeypatch.setattr(Path, "home", ...)`;
   - `expanduser("~")` string paths (config.py:220/295, app.py:767/1207,
     cli.py:243, completion.py:291) → go through environment variables: Windows `ntpath` reads
     `USERPROFILE`, POSIX `posixpath` reads `HOME`; setting both covers all platforms;
   - The two channels are mutually redundant, guarding against CPython behavior differences / future changes.
2. **monkeypatch auto-restores**: no hand-written try/finally needed (replaces test_cli's
   manual save/restore pattern).
3. **autouse applies to pure-function tests and to the migration's intermediate states**: from the day conftest lands,
   pytest runs are globally isolated even if TestCase files have not been rewritten yet.
4. **The temp home is an empty directory**: `~/.yate/yaterc`, themes, extensions naturally
   do not exist → user extensions are no longer executed, user themes/yaterc no longer read.
5. **Cases needing "user config present"**: write `yaterc`/extensions/themes under the temp
   home returned by `isolated_home` themselves (explicit data fabrication, equivalent to the existing
   test_config / test_user_setup pattern).
6. **No chdir**: avoids breaking many relative-path assertions; the repo root currently has no
   `yaterc`/`themes/`/`extensions/`, so `Path.cwd()/...` scans are no-ops;
   CLI `main()` tests continue to explicitly use `-u NONE` or an explicit rc (keep this when rewriting, with a comment on why —
   `find_project_config` searches upward from cwd for an rc, a cwd pollution surface).
7. **Sentinel test** `tests/test_isolation.py` (new, guards against the fixture being mistakenly deleted/broken):

   ```python
   def test_home_is_isolated(isolated_home: Path) -> None:
       assert Path.home() == isolated_home
       assert os.environ["USERPROFILE"] == str(isolated_home)
       assert not (isolated_home / ".yate" / "yaterc").exists()
   ```

## 3. Full Rewrite Convention (unittest → pytest mapping)

The only new dependency is pytest itself; **no pytest-mock / pytest-asyncio** (keeping the
zero-third-party-plugin principle: Mock assertions keep stdlib `unittest.mock`, Textual pilot
keeps the `asyncio.run(_scenario())` pattern).

| unittest Current | pytest Target |
|---------------|-------------|
| `class XxxTests(unittest.TestCase)` | Module-level `test_*` functions + grouping comments |
| `setUp` / `addCleanup` | fixtures (plain or `yield`-style) |
| `self.assertEqual/True/False/In/IsNone/IsInstance` | bare `assert` |
| `self.assertRaises` | `with pytest.raises(...)` |
| `self.subTest(...)` | `@pytest.mark.parametrize` (with `id=`) |
| `mock.patch.object(Path, "home", ...)` etc. | `monkeypatch.setattr` (delete case-level HOME handling when rewriting; use the `isolated_home` return value directly) |
| `mock.patch.dict(os.environ, ...)` | `monkeypatch.setenv / delenv` |
| Needs `assert_called_once` and other Mock assertions | Keep `unittest.mock.patch` context managers (allowed only here) |
| `TemporaryDirectory()` context | `tmp_path` fixture |
| `redirect_stdout(io.StringIO())` | `capsys` (`capsys.readouterr().out`) |
| Textual `asyncio.run(...)` + `app.run_test()` | Pattern kept; only the TestCase shell is removed |
| `if __name__ == "__main__": unittest.main()` | Deleted |
| The overlay parameterization table around line 1760 | Rewritten as `@pytest.mark.parametrize` with rows appended |

pyright strict constraints (include already covers tests): pytest functions uniformly `-> None`;
fixture signatures annotated with `pytest.MonkeyPatch`, `Path`, and other builtin types; target zero diagnostics,
zero waivers.

## 4. Engineering Config and CI

### 4.1 pyproject.toml

```toml
[project.optional-dependencies]
dev = ["pyright>=1.1.400", "pytest>=8.0"]

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-q"
```

**(Verified 2026-09-28: current actual values)**

```toml
dev = [
    "pyright>=1.1.400",
    "pytest>=8.0",
    "pytest-cov>=5.0",
    "tree-sitter>=0.24,<0.26",
    "tree-sitter-python>=0.23",
    "tree-sitter-bash>=0.23",
]

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-q"
filterwarnings = ["error::RuntimeWarning"]
```

The coverage config (new `[tool.coverage.run]` / `[tool.coverage.report]`, `source = ["yate"]`,
`branch = true`, `omit = ["yate/__main__.py"]`, CI threshold `--cov-fail-under=75`) is at
`pyproject.toml:64-103` — an artifact of the later coverage plan, out of scope here.

During implementation, run `pip install -e ".[dev]"` in .venv.

### 4.2 CI (both workflows switched in sync)

| Location | Current | Change To |
|------|------|------|
| [.github/workflows/test.yml:60-67](.github/workflows/test.yml#L60-L67) | `pip install -e .` + `python -m unittest discover -s tests` | `pip install -e ".[dev]"` + `python -m pytest tests`; step name "Run pytest suite"; header comment updated in sync |
| [.workflow/test.yml:49-57](.workflow/test.yml#L49-L57) | Same as above (Gitee Go) | Change in sync; keep the `TERM=xterm-256color` prefix |

The changelog gate (`python -m tools.changelog check`), checkout
`fetch-depth: 0`, and the dual-platform matrix all remain untouched.

## 5. Implementation Steps (run `python -m pytest tests -q` at the end of every batch to stay green)

0. **Infrastructure**: pyproject config + install pytest → add `tests/conftest.py`
   (autouse `isolated_home`) + the `tests/test_isolation.py` sentinel.
   *From this moment the whole suite is isolated from the real ~/.yate (including yet-unrewritten TestCases).*
1. **Small files set the paradigm** (7 files, 54–179 lines):
   test_paths → test_fonts → test_extensions → test_changelog_view →
   test_diagnostics → test_crash → test_workspace_filter
   (test_crash drops its own HOME patch in favor of isolated_home;
   test_diagnostics `_build_app`'s extension scan now naturally points at the temp home).
2. **Medium files** (8):
   test_syntax_engine → test_highlight → test_theme_palettes →
   test_user_setup → test_panes → test_editor_core → test_terminal →
   test_cli (keep the `-u NONE` discipline with a comment; delete `_run_main`'s
   manual HOME/USERPROFILE save/restore).
3. **Large files** (4): test_ts_backend → test_config →
   test_changelog_tool (git e2e cases keep the skip-if-no-git logic) →
   test_lsp.
4. **The largest file last**: test_app_textual (2887 lines) migrated in segment order —
   base screens/themes → editor view → document screens (998–1246, parameterized table 1760) →
   commands and keybindings; run that file's `-q` verification right after each segment.
5. **CI switch**: both workflows move to pytest; observe dual-platform results after push.
6. **Docs refresh**: change "unittest" wording and CI reproduction commands in README/manual to
   pytest (only where test commands are mentioned; minimal edits).

## 6. Verification Plan

```powershell
# 1) Full suite green (local Windows)
python -m pytest tests -q

# 2) pyright strict zero diagnostics (including conftest.py and the rewritten tests)
python -m pyright

# 3) Negative verification: inject real pollution, prove tests no longer touch real config
#    Temporarily write under the real %USERPROFILE%\.yate\:
#      yaterc        content: raise RuntimeError("real yaterc leaked")
#      extensions\leak.py  register a command that prints a marker
python -m pytest tests -q        # still all green, no leak marker, no traceback
#    Delete the injected files after verification
```

Manual checkpoints:

- Before migration, injecting the pollution with `python -m pytest tests` reproducibly shows a
  traceback (optional contrast run, evidencing the fix's value);
- CI green on both platforms (ubuntu + windows);
- `git status` clean: no new files/dirs at repo root after the suite runs
  (`.pytest_cache/` is already in .gitignore).

## 7. Risks and Mitigations

| Risk | Mitigation |
|------|------|
| test_app_textual at 2887 lines is the largest migration volume | Schedule it in the last batch, migrate in functional segments, run and verify each segment immediately |
| Case-level HOME patches stacking with the autouse fixture | Delete case-level HOME handling uniformly when rewriting (monkeypatch inner overrides outer, teardown auto-restores, no residue); the sentinel test backstops |
| git e2e cases affected by HOME (author config etc.) | Determinism actually improves after isolation; keep the existing explicit `-c user.name/email` args, verify during migration |
| pyright strict reporting diagnostics on conftest/fixtures | Annotate everything with pytest builtin types; target zero waivers |
| Mixed-run migration intermediate state (some files still TestCase) | pytest natively collects TestCases and the autouse fixture applies as usual; any intermediate state is isolated and runnable |

## 8. File Change List

| File | Operation | Notes |
|------|------|------|
| `tests/conftest.py` | Add | autouse `isolated_home` (Path.home + USERPROFILE/HOME → tmp) |
| `tests/test_isolation.py` | Add | Sentinel: self-check that isolation is in effect |
| `tests/*.py` (20 at the time; **verified 2026-09-28: now 47**) | Rewrite | unittest → pytest function style, see the §3 mapping table |
| `pyproject.toml` | Modify | add pytest to dev; add `[tool.pytest.ini_options]` |
| `.github/workflows/test.yml` | Modify | install `-e ".[dev]"`, run `python -m pytest tests` |
| `.workflow/test.yml` | Modify | Same as above (Gitee Go) |
| `README.md` / `README.zh.md` / `yate/resources/manual.*.md` | Modify | test command wording unittest → pytest (only where involved) |
