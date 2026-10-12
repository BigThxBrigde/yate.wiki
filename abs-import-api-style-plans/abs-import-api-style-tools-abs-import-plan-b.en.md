# plan-b: tools/ package relative-to-absolute imports (wave-1)



> Belongs to [master plan](../abs-import-api-style-plan.md) topic 1. Exclusive file domain: `tools/**` (zero overlap with plan-a's `yate/**`, can run in parallel).



## I. Input



- Master plan §II topic 1 fact list: `tools/` has 94 relative imports across 37 files.

- Runtime evidence: tools are always executed from the repo root via `python -m tools.<pkg>` (`.workflow/test.yml:65`, `README.md:361-404`, `CHANGELOG.md:3`); tests already consume via absolute `from tools.xxx import` (`tests/test_changelog_tool.py:19` etc.) — absolute imports are viable.



## II. Rewrite Rules



Same mapping as plan-a (see plan-a §II); the root package name on the tools side is `tools`:



| Relative form (location) | Absolute form |
|---|---|
| `from .cli import main` (`tools/<pkg>/__main__.py`) | `from tools.<pkg>.cli import main` |
| `from .._util import repo_root` (`tools/<pkg>/*.py`) | `from tools._util import repo_root` |
| `from ..harness import ...` (`tools/smoke_test/scenarios/*.py`) | `from tools.smoke_test.harness import ...` |
| `from ._base import run_command` (within scenarios) | `from tools.smoke_test.scenarios._base import ...` |
| `from . import gitee, gitdata, ...` | `from tools.<pkg> import gitee, gitdata, ...` |



## III. List of Changed Files (37)



### tools/release (2 files)



| File | Line numbers and rewrites |
|---|---|
| [__main__.py](../../../tools/release/__main__.py) | 5 → `from tools.release.cli import main` |
| [cli.py](../../../tools/release/cli.py) | 33-35: `.._util` → `from tools._util import repo_root`; `..changelog` → `from tools.changelog import gitdata`; `..changelog.cli` → `from tools.changelog.cli import check, generate` |



### tools/pack (5 files)



| File | Line numbers and rewrites |
|---|---|
| [__main__.py](../../../tools/pack/__main__.py) | 5 → `from tools.pack.cli import main` |
| [cli.py](../../../tools/pack/cli.py) | 36 `.. import _util` → `from tools import _util`; 37 `. import errors, icon, rosters, wiki` → `from tools.pack import ...`; 38 `.errors` → `from tools.pack.errors import Code` |
| [icon.py](../../../tools/pack/icon.py) | 23 → `from tools._util import repo_root` |
| [rosters.py](../../../tools/pack/rosters.py) | 21 `.icon` → `from tools.pack.icon import repo_root` (the yate imports on lines 18-19 are already absolute, leave untouched) |
| [wiki.py](../../../tools/pack/wiki.py) | 74 `.. import _util` → `from tools import _util`; 75 `. import errors` → `from tools.pack import errors`; 76 `.errors` → `from tools.pack.errors import Code, PackError` |



### tools/changelog (6 files)



| File | Line numbers and rewrites |
|---|---|
| [__main__.py](../../../tools/changelog/__main__.py) | 5 → `from tools.changelog.cli import main` |
| [cli.py](../../../tools/changelog/cli.py) | 31 `.._util` → `from tools._util import repo_root`; 32 `. import gitee, gitdata, render, segments, translations` → `from tools.changelog import ...`; 33-35 `.classify`/`.model`/`.translations` same approach |
| [classify.py](../../../tools/changelog/classify.py) | 7 `.model` → `from tools.changelog.model import ...` |
| [gitdata.py](../../../tools/changelog/gitdata.py) | 15 `.model` same approach |
| [segments.py](../../../tools/changelog/segments.py) | 23 `.model` same approach |
| [render.py](../../../tools/changelog/render.py) | 14 `. import gitee` → `from tools.changelog import gitee`; 15-16 `.model`/`.translations` same approach |



### tools/smoke_test (5 files)



| File | Line numbers and rewrites |
|---|---|
| [__main__.py](../../../tools/smoke_test/__main__.py) | 5 → `from tools.smoke_test.testsuite import main` |
| [testsuite.py](../../../tools/smoke_test/testsuite.py) | 76 `.baselines`; 77 `.cli`; 78 multi-line `.harness`; 92 `.report`; 93 `.scenarios` → all `from tools.smoke_test.X import ...` |
| [cli.py](../../../tools/smoke_test/cli.py) | 17 `. import baselines`; 18 multi-line `.harness`; 29 `.report`; 30 `.scenarios` same approach |
| [baselines.py](../../../tools/smoke_test/baselines.py) | 16 `.._util` → `from tools._util import repo_root`; 17 `.harness` → `from tools.smoke_test.harness import ...` |
| [report.py](../../../tools/smoke_test/report.py) | 27 `.harness` → `from tools.smoke_test.harness import ...` |



### tools/smoke_test/scenarios (19 files)



- [__init__.py](../../../tools/smoke_test/scenarios/__init__.py) | 11-12 (`..harness` / `._base`) + 13-30 (18 lines of `from .aliases import SCENARIOS as _ALIASES` etc.) → `from tools.smoke_test.harness import ...`, `from tools.smoke_test.scenarios._base import ...`, `from tools.smoke_test.scenarios.aliases import SCENARIOS as _ALIASES` etc.

- 18 scenario files (aliases, core, diffview, edit, explorer, files, guards, integration, multi_cursor, palette_preview, panes, regression, screensaver, search, stress, vim_advanced, view, workspace_nav) each with 2 sites: `from ..harness import ...` → `from tools.smoke_test.harness import ...` (the first import in the :7-:37 range of each file), `from ._base import ...` → `from tools.smoke_test.scenarios._base import ...` (the second site; `_base` is an in-package private shared module, not an open API, so the module name stays unchanged).

- The existing `from yate.xxx import` absolute imports within scenario files are left untouched.



### Do Not Touch



- `tools/probes/**`: pyright exclude zone, no relative imports hit (master plan §II), keep as-is.

- `tools/_util.py`, `tools/__init__.py`, `tools/translate/**`: no relative imports hit, leave untouched.



## IV. Output



- All 94 relative imports under `tools/` become absolute; `from .` / `from ..` drop to zero under `tools/`.

- Zero behavioral change; both the `python -m tools.<pkg>` entrypoint and tests' `from tools.xxx import` consumption pattern remain unchanged.



## V. Acceptance Commands (run from worktree root)



```powershell

# 1. Relative imports dropped to zero (should produce no output, exit code 1 = no matches)

rg -n "^\s*from\s+\.+" tools/ ; if ($LASTEXITCODE -eq 1) { "CLEAN" } else { "FAIL" }



# 2. Type gate with zero diagnostics

.venv\Scripts\python.exe -m pyright tools/



# 3. -m entrypoint smoke test (absolute imports hold under the real runtime form)

.venv\Scripts\python.exe -m tools.changelog check

.venv\Scripts\python.exe -m tools.pack icon --help



# 4. Full test regression (test_changelog_tool / test_pack_wiki* / test_release_tool /

#    test_smoke_* consume the tools package directly)

.venv\Scripts\python.exe -m pytest tests/ -q

```



## VI. Risks and Rollback



- Risk: absolute imports fail only if tools are run directly as `python tools/<pkg>/cli.py` — no such form exists anywhere in the repo docs or CI (§I evidence); the env injection in `tools/smoke_test/harness.py:32-37` preceding the imports plus `# noqa: E402` is an established convention, and this plan does not touch that line ordering.

- Rollback: this plan is committed separately; on anomaly, `git revert` that commit without affecting plan-a.



## VII. Execution Results Backfill (wave-1 closeout, 2026-10-10)



- **Changes**: 37 files, 94 sites, exactly matching the per-file line-number list in §III, with zero behavioral change.

  By domain: release 4 / pack 9 / changelog 12 / smoke_test 13 /

  scenarios 56 (`__init__.py` 20, including 18 alias imports + 2 per each of 18 scenario files).

- **Execution**: plan-executor (wave-1 ran in parallel with plan-a); independently reviewed after execution (re-run by main agent):

  - Grep `^\s*from\s+\.+` on `tools/`: **0 hits**;

  - `pyright tools/`: 0 errors / 0 warnings / 0 informations, exit 0;

  - `-m` smoke: `python -m tools.changelog check`, `python -m tools.pack icon --help`

    both exit 0 (unreleased lag is a pre-existing business warning before release, unrelated to imports);

  - 11 tools-related test files (changelog/pack/release/smoke domains) all green (including 1 pre-existing skip);

  - full `pytest tests/ -q`: run once centrally by the main agent (divergent from plan-a scheduling), all green.

- **Commit**: `b44dd86 refactor(tools): rewrite relative imports as absolute imports`.

- **Deviation log**: the task brief listed only 3 test files; in practice backfilled to 11 per plan-b §V scope (smoke_test domain accounts for 24/37 changed files and could not be covered if skipped); no scope/design deviation.
