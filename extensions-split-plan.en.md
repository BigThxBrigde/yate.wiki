# extensions-split-plan: Splitting services/extensions.py (A11 Preventive Split)


Source: User instruction "Based on the current branch, create a new branch and worktree, produce a detailed split plan for extensions.py, and execute the closed-loop task" (2026-10-11).

Baseline branch `feat/lua-extensions` (4c71f07), branch `ref/extensions-split`, worktree `../yate-ext-split`.

**Approval record**: User declared "unattended, bypass all issues" (2026-10-11); step 3 [Approval] of the closed loop is released under this declaration; the plan is backfilled alongside the execution log and no longer blocks waiting.


## I. Requirements and Motivation


- `yate/services/extensions.py` currently stands at **798 lines** (guardian metric `splitlines()`), just 2 lines short of the A11 threshold of 800 — after the Lua extension landed it is already at the red line.

- A11 split criteria are met: the file contains ≥2 independent responsibility blocks that do not reference each other (**extension public API surface**: `ExtensionContext` / four `api.*` bridges / `ExtensionAPI`; **loading orchestration**: `LoadedExtension` / `ExtensionLoader` / `load_startup_extensions`).

- The extension system is an active development area (issue IKKS1D Lua extension just landed); continued evolution will inevitably exceed the threshold; this round is a preventive split that changes no runtime semantics.


## II. Goals and Non-Goals


**Goals**


- G1 Four-file split: bridges, API, and loader each become independent modules, all below the A11 threshold.

- G2 Plugin public import path `yate.services.extensions` **frozen unchanged**: the manual's explicit examples and 7 `*.py.example` templates all do `from yate.services.extensions import ExtensionAPI`; the original file is kept as a facade (precedent: theme.py wave-d), re-exporting all existing public names.

- G3 Test adaptation: monkeypatch targets and logger names migrate with code ownership (3 test files, 5 sites in total).

- G4 Rule sync: `architecture-boundaries.md` §一 L3 list and §三.7 published-name registry updated.

- G5 Full gate zero regression: pyright 0 diagnostics, pytest all green, architecture tests 29 passed, coverage ≥75% (baseline 91.58%).


**Non-Goals**


- No runtime semantics changed (code blocks migrated verbatim; only docstring self-references, import ownership, and logger names are touched).

- No plugin manual / `docs/extensions.*.md` / `*.py.example` changed (public import path unchanged, zero impact).

- No `services/extensions/` package-ization (§三.5 ② services package root forbids re-export; package-izing would require re-export in `__init__.py`, conflicting with the rule; flat modules + facade align with current services convention).

- No touching `services/lua_extensions.py` (dependency direction unchanged: loader references it unidirectionally).

- No CHANGELOG change (handled via release-specific commit).


## III. Key Facts (Investigation Evidence)


- **Line-block distribution** (`extensions.py` 798 lines):


  | Lines | Block | Destination |
  |---|---|---|
  | 1-34 | Module docstring | Facade (trimmed + layout map) |
  | 36-75 | imports | Re-divided by ownership |
  | 77-78 | `log` + comment | Each of three modules holds `tracing.get_logger(__name__)` |
  | 82-91 | `RollbackHook` / `CommandDecorator` / `AnyCallback` | extension_api |
  | 93-94 | `TeardownHook` | extension_loader |
  | 97-119 | `ExtensionContext` | extension_api |
  | 122-167 | `LspExtensionBridge` | extension_bridges |
  | 170-203 | `HighlightExtensionBridge` | extension_bridges |
  | 206-263 | `SyntaxExtensionBridge` | extension_bridges |
  | 266-308 | `SpriteExtensionBridge` | extension_bridges |
  | 311-540 | `ExtensionAPI` | extension_api |
  | 543-555 | `LoadedExtension` | extension_loader |
  | 558-707 | `ExtensionLoader` | extension_loader |
  | 710-798 | `load_startup_extensions` | extension_loader |


- **External reference surface** (repo-wide grep evidence): production code `editor.py:65` (API/Context/Loader), `flows/extension_flows.py:22` (API/Loader/load_startup_extensions), `editor_view/statusbar.py:25` (Loader); plugin surface `extensions/python_lsp.py:34` + 7 `*.py.example` (ExtensionAPI); `config.py:57` docstring references `LspExtensionBridge` (still valid via facade).

- **Test coupling points** (must adapt after split, otherwise red):
  1. `tests/test_extensions.py:285` captures logger `"yate.services.extensions"` — the unknown keybinding-map warning for bind_key is now emitted by the API module → change to `"yate.services.extension_api"`.
  2. `tests/test_lua_extensions.py:23,214` `setattr(ext_service, "is_lua_available", ...)` — the call site moves with `_load_lua` into loader → patch `extension_loader` instead.
  3. `tests/test_ts_backend.py:28,427,445,961-1024` `ext_services.SyntaxExtensionBridge` and `mock.patch.object(ext_services, "load_language_from_grammar")` (:970/:993/:1007) — bridges moved out → reference `extension_bridges` instead.

- **Dependency direction verification**: `extension_bridges` (editor_lsp/editor_syntax/editor_sprites/stdlib) ← `extension_api` (keymaps/registries/session/workspace/shell + four bridges) ← `extension_loader` (config/paths/trust/lua_extensions + API) ← facade. Strictly unidirectional chain, no cycle; `lua_extensions.py` does not reverse-reference extensions (existing fact).

- **Guardian surface**: `tests/test_architecture.py` has no "extensions" path literal; `UI_FREE_PACKAGES` covers new files via the `services/*` package glob (R4 auto-guard, no registration needed); `SIZE_EXEMPT_FILES` needs no change (all four files below threshold).

- Naming compliance: `*Bridge` / `*Loader` are not in the forbidden suffix list (*Feature/*Host/*Ops/*Delegate/*Controller); `ExtensionLoader` / `LspExtensionBridge` are legacy names, preserved as-is.

- Gate commands: coverage gate is in CI (stated in pyproject comment); the full local command is `python -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75`.


## IV. Split Plan (File by File)


### 4.1 New `yate/services/extension_bridges.py` (≈225 lines)


- docstring: the four `api.*` sub-namespace bridges (lsp / highlight / syntax / sprites), one-line responsibility + construction relationship with ExtensionAPI (API instantiates them in `__init__`).

- Verbatim migration: L122-167 / L170-203 / L206-263 / L266-308 (including their respective docstrings and `# noqa: Any` notes, zero changes).

- imports: `pathlib.Path`, `collections.abc.Mapping/Sequence`, `typing.Any`, `editor_lsp.client` (`DEFAULT_ROOT_MARKERS` / `ServerConfig`), `editor_lsp.manager` (`LspManager`), `editor_sprites.characters` (three functions), `editor_syntax` (`LangSpec` / `available_filetypes` / `prefer_regex` / `register_language`), `editor_syntax.ts_backend` (`load_language_from_grammar`), `logs.tracing`; `log = tracing.get_logger(__name__)`.


### 4.2 New `yate/services/extension_api.py` (≈310 lines)


- docstring: the API contract visible to extension scripts (`ExtensionContext` service set + `ExtensionAPI` facade + A13 rollback scope).

- Verbatim migration: L82-91 (three aliases) / L97-119 / L311-540.

- **Only semantically-neutral edit**: `ExtensionAPI.rollback_scope` docstring "the loader (:class:`ExtensionLoader`, a sibling class in this module)" → point to `:mod:`yate.services.extension_loader`` (same-kind migration, cross-module reference rename).

- imports: `collections.abc.Callable`, `dataclasses.dataclass`, `pathlib.Path`, `typing.Any`, `editor_lsp.manager` (`LspManager`), `keymaps.base` (`KeyBinding` / `Keymap`), `keymaps.registry` (`KeymapSet`), `registries` (`Action` / `CommandFunc`), `services.shell` (`ShellResult`), `services.workspace` (`Workspace`), `session` (`EditorSession`), `logs.tracing`, `services.extension_bridges` (four bridges); `log = ...`.


### 4.3 New `yate/services/extension_loader.py` (≈290 lines)


- docstring: discover → load → A13 rollback driver → teardown → startup ordering orchestration.

- Verbatim migration: L93-94 (`TeardownHook`) / L543-555 / L558-707 / L710-798.

- imports: `importlib.util`, `sys`, `collections.abc.Callable/Sequence`, `dataclasses.dataclass/field`, `pathlib.Path`, `types.ModuleType`, `typing.Any/cast`, `config` (`YateConfig`), `paths` (`bundled_extensions_dir`), `services.extension_api` (`ExtensionAPI`), `services.lua_extensions` (four functions), `services.trust` (`is_trusted`), `logs.tracing`; `log = ...`.


### 4.4 Rewrite `yate/services/extensions.py` as Facade (≈70 lines)


- docstring: retain the plugin-contract substance of current lines 1-34 (setup/teardown conventions, A13 rollback, Lua pipeline and `require("yate")` guidance), append a layout-map section at the end (what each of the three implementation modules manages; facade only re-exports, import path frozen for plugins).

- re-export (explicit named imports + `__all__`, precedent: theme.py wave-d):
  - from `extension_api`: `ExtensionAPI` / `ExtensionContext` / `RollbackHook` / `CommandDecorator` / `AnyCallback`
  - from `extension_bridges`: `LspExtensionBridge` / `HighlightExtensionBridge` / `SyntaxExtensionBridge` / `SpriteExtensionBridge`
  - from `extension_loader`: `ExtensionLoader` / `LoadedExtension` / `TeardownHook` / `load_startup_extensions`
- Facade one-line declaration: public import path is frozen by the manual and templates, must not be changed.


### 4.5 Test Adaptation (3 files, 5 sites)


1. `tests/test_extensions.py:285`: logger name → `"yate.services.extension_api"`.
2. `tests/test_lua_extensions.py:23`: alias import changed to `from yate.services import extension_loader as ext_loader`; `:214` setattr target synced.
3. `tests/test_ts_backend.py:28`: `from yate.services import extension_bridges as ext_bridges`; `:427` local import changed to `from yate.services.extension_bridges import SyntaxExtensionBridge`; `:445` / `:961-1024` type references and `:970` / `:993` / `:1007` patch targets changed to `ext_bridges`.


### 4.6 Rule Sync (`architecture-boundaries.md`)


- §一 dependency graph L3 line: `services/extensions.py` → `services/extensions.py (facade) + services/extension_{api,bridges,loader}.py`; plugin item "loaded via L3 services/extensions.py" wording synced.

- §三.7 "published-name list" append entry (2026-10-11 extensions-split: 798-line near-threshold preventive split, original file kept as facade re-exporting frozen plugin import path, all four files below threshold).


## V. Execution Waves and Exclusive File List


- **Wave A** (single executor plan-executor, files non-overlapping, completed in one pass):
  - Source: `yate/services/extensions.py` (rewrite), `yate/services/extension_api.py` (new), `yate/services/extension_bridges.py` (new), `yate/services/extension_loader.py` (new)
  - Tests: `tests/test_extensions.py`, `tests/test_lua_extensions.py`, `tests/test_ts_backend.py`
  - Rules: `.trae/rules/architecture-boundaries.md`
  - Acceptance command: all of §六 (exit code 0 as criterion)
- **Wave B** (code-review-expert): review all changes + independently re-run gates.
- **Wave C** (main agent): backfill this plan + stepwise commits.


**Exclusive File List** (executor must not touch files outside the list):
The 8 working files above + this plan document. Plugin templates, manual, docs, pyproject, `lua_extensions.py`, `services/__init__.py` are all untouched.


## VI. Acceptance Commands (within worktree, all exit code 0)


```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q   # 29 passed

.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75

.venv\Scripts\python.exe -c "from yate.services.extensions import ExtensionAPI, ExtensionContext, ExtensionLoader, LoadedExtension, LspExtensionBridge, HighlightExtensionBridge, SyntaxExtensionBridge, SpriteExtensionBridge, load_startup_extensions, RollbackHook, CommandDecorator, AnyCallback, TeardownHook; print('facade surface OK')"

.venv\Scripts\python.exe -c "from pathlib import Path; [print(p, len(p.read_text(encoding='utf-8').splitlines())) for p in map(Path, ['yate/services/extensions.py', 'yate/services/extension_api.py', 'yate/services/extension_bridges.py', 'yate/services/extension_loader.py'])]"

```

Line-count recheck: all four files must be < 800; smoke test must print `facade surface OK`.


## VII. Commit Sequence (git-commit-message.md)


1. `docs(plan): add extensions-split plan` — plan on disk (this file).
2. `refactor(extensions): split service into api, bridges and loader modules` — Wave A artifacts (source + tests + rules belong to one execution step, committed together).
3. `docs(plan): backfill extensions-split execution results` — backfill.

Commit only, do not push; pushing requires explicit user request.


## VIII. Risks and Mitigations


- **monkeypatch missed** → pytest immediately red; §4.5 enumerates all 5 sites (repo-wide bidirectional grep verified: `setattr(ext_service` single line 1 site + `mock.patch.object(ext_services` multi-line 3 sites + logger capture 1 site).

- **circular import** → §三 verified strict unidirectional chain; re-proven by pyright + pytest after execution.

- **facade misjudged as "thin delegate"** → facade is not a delegate: zero logic, only re-export; its existence is justified by the plugin import-path contract (templates + manual), precedent theme.py wave-d.

- **stale docstring references** → `config.py:57` / `lua_extensions.py`'s `yate.services.extensions.X` references remain valid via facade, unchanged; only `rollback_scope`'s self-reference needs cross-module rename (§4.2).


## IX. Execution Log (Backfill Area)


- **Wave A** (plan-executor execution, 2026-10-11): all 8 exclusive files completed per §四; final line counts of the four files 82 / 303 / 221 / 293 (`splitlines()` metric, all <800). Independent verbatim review: main agent used `git show HEAD:yate/services/extensions.py` to difflib-compare the 9 migrated blocks — 7 blocks IDENTICAL, the ExtAPI block's only difference being the §4.2-approved `rollback_scope` docstring self-reference rename; the Loader block's difference being only leading/trailing blank lines taken when slicing line boundaries (block content verbatim). **One deviation recorded**: `extension_api.py`'s registries import additionally included `ActionRegistry` / `CommandRegistry` — §4.2 import list omitted them, but they are required by the verbatim-migrated `ExtensionContext` field annotations (original L110-111), forced by pyright strict; purely an import completion, zero semantic impact.

- **Wave B** (code-review-expert review, 2026-10-11): **0 blocker / 0 major / 1 SUGGESTION**. SUGGESTION: `extension_api.py` original L84's `:meth:`ExtensionLoader.load_file`` short-form docstring cross-reference is unresolvable in this module's namespace after the split (same kind as §4.2, omitted from the plan's enumeration) — fixed on the spot to the Sphinx fully-qualified form `:meth:`ExtensionLoader.load_file <yate.services.extension_loader.ExtensionLoader.load_file>`` (zero runtime impact, only +2 lines of docstring, 303 lines still <800); after the fix, review re-test passed all gates.

- **Wave C** (main agent personally ran full gates, 2026-10-11, all are measured exit codes):


  | Gate | Result | Exit code |
  |---|---|---|
  | `pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations | 0 |
  | `pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75` | 2126 passed, 9 skipped, coverage **91.59%** (baseline 91.58%, +0.01) | 0 |
  | `pytest tests/test_architecture.py -q` | 29 cases all passed (progress 29 dots + `[100%]`) | 0 |
  | Facade 13-name import smoke | `facade surface OK` | 0 |
  | Line-count recheck | 82 / 303 / 221 / 293, all <800 | — |


  Note: `pytest tests/test_architecture.py -q` became double `-q` due to pyproject `addopts = "-q"` stacking — only outputs progress dots and exit code, no `29 passed` summary line — not an anomaly.

- **Commit sequence**: 780d537 `docs(plan): add extensions-split plan` → 1c1644f `refactor(extensions): split service into api, bridges and loader modules` → this backfill `docs(plan): backfill extensions-split execution results`. Branch `ref/extensions-split` has 3 commits total, not pushed (pushing requires explicit user request).
