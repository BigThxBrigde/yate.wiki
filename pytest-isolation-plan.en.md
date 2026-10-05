# Test Migration: pytest and ~/.yate Isolation Implementation Plan



> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: the document's self-description matches the code artifacts.
>
> - `tests/conftest.py` provides the autouse `isolated_home` fixture (`Path.home` +
>   `USERPROFILE` / `HOME` → per-test temp dir); sentinel `tests/test_isolation.py`
>   has been added.
> - `pyproject.toml`: `dev` includes `pytest>=8.0`, and
>   `[tool.pytest.ini_options]` is configured (`testpaths = ["tests"]`, `addopts = "-q"`).
>   **(2026-09-28 audit)** `dev` now also includes `pytest-cov>=5.0` and the tree-sitter trio
>   (`pyproject.toml:23-30`, pyright strict needs ts stubs); `[tool.pytest.ini_options]`
>   also has `filterwarnings = ["error::RuntimeWarning"]` (:70, any un-awaited coroutine hard-fails).
>   The coverage threshold (75) is **not** in `addopts`, only in the CI command line, see
>   `pyproject.toml:71-76` and `.github/workflows/test.yml:69`.
> - Test files are all in pytest function style (**2026-09-28 audit: now 47 `tests/test_*.py`**
>   plus `conftest.py`), no longer relying on per-test manual HOME patching.
> - Both CI pipelines run `python -m pytest tests`; `.github/workflows/test.yml`
>   also has `fetch-depth: 0` and `python -m tools.changelog check`.
>
> Goal: **pytest becomes the only test runner and assertion style** (the existing ~20 test files fully
> rewritten), and achieve **mechanistic isolation** via a global conftest fixture — no test can read or
> write the user's real `~/.yate` (yaterc, extensions, themes, crash data).
>
> Core principle: isolation relies on mechanism (autouse fixture), not on per-test manual patching.



---



## 1. Current State Facts (based on code evidence)



| Fact | Evidence |
|------|------|
| All 20 test files are unittest.TestCase style, ~8200 lines total | `tests/` directory; largest ](../../tests/test_app_textual.py) 2887 lines |
| No conftest.py, no pytest config, pytest not installed in .venv | repo root grep finds no conftest; ](../../pyproject.toml#L20) `dev = ["pyright>=1.1.400"]` |
| CI runs with unittest | ](../../.github/workflows/test.yml#L67), ](../../.workflow/test.yml#L57) `python -m unittest discover -s tests` |
| **Real isolation hole ①**: every Textual pilot test **executes the user's real extensions** | ](../../yate/app.py#L1714) `on_mount → load_startup_services()`; ](../../yate/app.py#L1808) scans and loads `Path.home()/.yate/extensions` → each `app.run_test()` in test_app_textual, and ](../../tests/test_diagnostics.py#L34), all trigger it |
| **Real isolation hole ②**: CLI theme startup test scans the real theme directory | ](../../yate/cli.py#L235) `Path.home()/.yate/themes`; test_cli only sets HOME/USERPROFILE for the tilde case |
| Isolation depends on "each test remembers to patch": crash dir, yaterc exec | [crash.py:54](yate/crash.py#L54) `~/.yate/data` (will create dir and write file); ](../../yate/config.py#L117) `~/.yate/yaterc` (**execs user Python**); test_cli avoids it via `patch("yate.crash.install")` + `-u NONE` |
| Existing isolation means are scattered and inconsistent | test_crash patches `Path.home`; test_cli manually saves/restores HOME/USERPROFILE (](../../tests/test_cli.py#L203-L219)); test_config patches `user_config_path`; test_user_setup passes explicit `base_dir` |
| Bare `YateApp()` does not read yaterc (config=None → empty defaults) | ](../../yate/app.py#L160) `self.config = config if config is not None else YateConfig()` |
| No `yaterc`/`themes/`/`extensions/` at repo root; .gitignore already includes `.pytest_cache/` | `Test-Path` measured as all False |
| All `.yate` touchpoints go through `Path.home()` or `expanduser("~")` | config.py:117/220/295、crash.py:54、cli.py:235/243、app.py:767/1207/1808、user_setup.py:89、diagnostics.py:231/366、fonts.py:252 (`~/.local/share/fonts`)、completion.py:291 |



## 2. Isolation Design (`tests/conftest.py`, the core of this plan)



**A single autouse fixture covering all tests (function scope)**, blocking both channels:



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



1. **Why two channels**:
   - Direct `Path.home()` calls (config.py:117, crash.py:54, app.py:1808,
     cli.py:235, user_setup.py:89, diagnostics.py:231/366, fonts.py:252)
     → hit by `monkeypatch.setattr(Path, "home", ...)`;
   - `expanduser("~")` string paths (config.py:220/295, app.py:767/1207,
     cli.py:243, completion.py:291) → go through env vars: Windows `ntpath` reads
     `USERPROFILE`, POSIX `posixpath` reads `HOME`, both set for full cross-platform coverage;
   - The two channels are mutually redundant, guarding against CPython behavior differences / future changes.

2. **monkeypatch auto-restore**: no need to hand-write try/finally (replaces test_cli's
   manual save/restore pattern).

3. **autouse applies to pure-function tests and migration intermediate states alike**: from the day
   conftest lands, even before TestCase files are rewritten, pytest runs with global isolation already in place.

4. **Temp home is an empty directory**: `~/.yate/yaterc`, themes, extensions naturally
   do not exist → user extensions are no longer executed, user themes/yaterc are no longer read.

5. **Cases that need "user config to exist"**: write their own `yaterc`/extensions/themes
   under the temp home returned by `isolated_home` (explicit fixture data, equivalent to the existing
   test_config / test_user_setup pattern).

6. **No chdir**: avoid breaking many relative-path assertions; repo root currently has no
   `yaterc`/`themes/`/`extensions/`, so `Path.cwd()/...` scans are no-ops;
   CLI `main()` tests keep explicit `-u NONE` or explicit rc (preserve and comment the reason
   when rewriting — `find_project_config` walks up from cwd looking for rc, a cwd pollution surface).

7. **Sentinel test** `tests/test_isolation.py` (new, guards against the fixture being deleted/broken):



```python

def test_home_is_isolated(isolated_home: Path) -> None:

    assert Path.home() == isolated_home

    assert os.environ["USERPROFILE"] == str(isolated_home)

    assert not (isolated_home / ".yate" / "yaterc").exists()

```



## 3. Full Rewrite Spec (unittest → pytest mapping)



The only new dependency is pytest itself; **do not introduce pytest-mock / pytest-asyncio** (keep the
zero-third-party-plugin principle: Mock assertions stay with stdlib `unittest.mock`, Textual pilot
keeps the `asyncio.run(_scenario())` pattern).



| unittest current state | pytest target |
|---------------|-------------|
| `class XxxTests(unittest.TestCase)` | module-level `test_*` functions + grouping comments |
| `setUp` / `addCleanup` | fixture (plain or `yield` style) |
| `self.assertEqual/True/False/In/IsNone/IsInstance` | bare `assert` |
| `self.assertRaises` | `with pytest.raises(...)` |
| `self.subTest(...)` | `@pytest.mark.parametrize` (with `id=`) |
| `mock.patch.object(Path, "home", ...)` etc. | `monkeypatch.setattr` (delete per-test HOME handling on rewrite, use `isolated_home` return value directly) |
| `mock.patch.dict(os.environ, ...)` | `monkeypatch.setenv / delenv` |
| needs `assert_called_once` etc. Mock assertions | keep `unittest.mock.patch` context manager (only allowed here) |
| `TemporaryDirectory()` context | `tmp_path` fixture |
| `redirect_stdout(io.StringIO())` | `capsys` (`capsys.readouterr().out`) |
| Textual `asyncio.run(...)` + `app.run_test()` | pattern preserved, only remove the TestCase shell |
| `if __name__ == "__main__": unittest.main()` | delete |
| overlay parametrize table near line 1760 | rewrite with `@pytest.mark.parametrize` and append rows |



pyright strict constraints (include already covers tests): pytest functions uniformly `-> None`;
fixture signatures use built-in type annotations like `pytest.MonkeyPatch`, `Path`; goal is zero diagnostics
zero exemptions.



## 4. Project Config and CI



### 4.1 pyproject.toml



```toml

[project.optional-dependencies]

dev = ["pyright>=1.1.400", "pytest>=8.0"]



[tool.pytest.ini_options]

testpaths = ["tests"]

addopts = "-q"

```



**(2026-09-28 audit: current actual values)**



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



Coverage config (new `[tool.coverage.run]` / `[tool.coverage.report]`, `source = ["yate"]`,
`branch = true`, `omit = ["yate/__main__.py"]`, CI threshold `--cov-fail-under=75`) see
`pyproject.toml:64-103` — belongs to a later coverage plan artifact, out of scope of this plan.



Run `pip install -e ".[dev]"` in .venv during implementation.



### 4.2 CI (both workflows switch synchronously)



| Location | Current state | Change to |
|------|------|------|
| ](../../.github/workflows/test.yml#L60-L67) | `pip install -e .` + `python -m unittest discover -s tests` | `pip install -e ".[dev]"` + `python -m pytest tests`; step name "Run pytest suite"; sync file header comment |
| ](../../.workflow/test.yml#L49-L57) | same as above (Gitee Go) | sync change; keep `TERM=xterm-256color` prefix |



changelog gate (`python -m tools.changelog check`), checkout
`fetch-depth: 0`, dual-platform matrix all unchanged.



## 5. Implementation Steps (run `python -m pytest tests -q` at end of each batch to stay green)



0. **Infrastructure**: pyproject config + install pytest → add `tests/conftest.py`
   (autouse `isolated_home`) + `tests/test_isolation.py` sentinel.
   *From this moment the full test suite is isolated from the real ~/.yate (including not-yet-rewritten TestCase).*
1. **Small files set the pattern** (7 files, 54–179 lines):
   test_paths → test_fonts → test_extensions → test_changelog_view →
   test_diagnostics → test_crash → test_workspace_filter
   (test_crash drops its own HOME patch and uses isolated_home;
   test_diagnostics `_build_app`'s extension scan now naturally points to temp home).
2. **Medium files** (8 files):
   test_syntax_engine → test_highlight → test_theme_palettes →
   test_user_setup → test_panes → test_editor_core → test_terminal →
   test_cli (keep `-u NONE` discipline and comment it; delete `_run_main`'s
   HOME/USERPROFILE manual save/restore).
3. **Large files** (4 files): test_ts_backend → test_config →
   test_changelog_tool (git e2e cases keep skip-if-no-git logic) →
   test_lsp.
4. **Final largest piece**: test_app_textual (2887 lines) migrated in segments by region —
   base screen/theme → editor view → document screen (998–1246, parametrize table 1760) →
   commands and shortcuts; run that file `-q` to verify after each segment.
5. **CI switch**: both workflows to pytest; push and observe dual-platform results.
6. **Doc refresh**: change "unittest" wording in README/manual and CI reproduction commands to
   pytest (only where test commands are mentioned, minimal changes).



## 6. Verification Plan



```powershell

# 1) Full suite green (local Windows)

python -m pytest tests -q



# 2) pyright strict zero diagnostics (including conftest.py and rewritten tests)

python -m pyright



# 3) Negative verification: inject real pollution, prove tests no longer touch real config

#    Temporarily write under real %USERPROFILE%\.yate\:

#      yaterc                content: raise RuntimeError("real yaterc leaked")

#      extensions\leak.py    register a command that prints a marker

python -m pytest tests -q        # still all green, no leak marker, no traceback



#    Delete injected files after verification

```



Manual checkpoints:



- Before migration, use `python -m pytest tests` with injected pollution to reproduce the
  traceback (optional control, supports the fix's value);
- CI dual-platform (ubuntu + windows) green;
- `git status` clean: no new files/dirs at repo root after suite run
  (`.pytest_cache/` already in .gitignore).



## 7. Risks and Mitigations



| Risk | Mitigation |
|------|------|
| test_app_textual 2887 lines is the largest migration | put it in the last batch, migrate by functional region, run and verify each segment |
| Per-test HOME patch overlapping with autouse fixture | on rewrite, uniformly delete per-test HOME handling (monkeypatch inner overrides outer, teardown auto-restores, no residue); sentinel test as backstop |
| git e2e cases affected by HOME (author config, etc.) | after isolation determinism is actually better; keep existing `-c user.name/email` explicit params, verify during migration |
| pyright strict reports diagnostics on conftest/fixture | use pytest built-in type annotations throughout, goal zero exemptions |
| Mixed run in migration intermediate state (some files still TestCase) | pytest natively collects TestCase and autouse fixture still applies, any intermediate state is isolated and runnable |



## 8. File Change List



| File | Operation | Description |
|------|------|------|
| `tests/conftest.py` | add | autouse `isolated_home` (Path.home + USERPROFILE/HOME → tmp) |
| `tests/test_isolation.py` | add | sentinel: isolation-effective self-check |
| `tests/*.py` (then 20; **2026-09-28 audit: now 47**) | rewrite | unittest → pytest function style, see section 3 mapping table |
| `pyproject.toml` | modify | dev adds pytest; new `[tool.pytest.ini_options]` |
| `.github/workflows/test.yml` | modify | install `-e ".[dev]"`, run `python -m pytest tests` |
| `.workflow/test.yml` | modify | same as above (Gitee Go) |
| `README.md` / `README.zh.md` / `yate/resources/manual.*.md` | modify | test command wording unittest → pytest (only where relevant) |
