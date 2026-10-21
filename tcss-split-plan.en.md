# Plan: Split CSS from app.py into a tcss file and integrate packaging

> **Implementation status**: ✅ Implemented — 2026-10-05 full reconciliation: documentation statements are consistent with code artifacts.

- Branch: `enh/tcss-enh` (based on master@479f192; worktree located in a sibling directory of the repo)

- Status: ✅ **Executed** (code side fully landed; **2026-09-28 reconciliation correction**: originally recorded as "pending execution" which did not match the code — landing evidence see §9 "Implementation Status" at the end of the document)

- Preliminary conclusions (verified facts):

  - In Textual 8.2.8, `App.CSS` (string) and `App.CSS_PATH` (file) produce equivalent stylesheets; `CSS_PATH` is resolved by `App.__init__` relative to "the module directory of the App subclass", the CSS file is read at mount time, and FileMonitor hot-reload only exists in dev mode; the run loop is completely agnostic to the CSS source.

  - The existing CSS in `app.py` (lines 37–77) consists of 10 pure id rules
    (`#bottom-dock` `#bottom` `#terminal-dock` `#body` `#sidebar` `#sidebar-head`
    `#explorer` `#editor-col` `#tabbar` `#breadcrumbs`),
    **containing no `$theme` variables**, and is decoupled from the theme bridge
    (`get_theme_variable_defaults` / `theme.*`).

  - The PyInstaller packaging chain already covers the target: both `pack/yate.spec` and
    `pack/yate-onefile.spec` collect `yate/resources → yate/resources` in their `datas` as a
    whole, and the wheel auto-packages all non-code files inside the package via hatchling —
    **after placing the tcss into `yate/resources/`, both packaging channels require zero config changes**.

  - An existing precedent for reading in-package resources at runtime is
    `yate/editor_view/manual.py::load_doc_markdown`:
    `files("yate.resources").joinpath(...).read_text(encoding="utf-8")`,
    verified usable in all three modes: source / wheel / frozen
    (`sys._MEIPASS/yate` mirror layout).

## 1. Goals

1. Move `YateApp`'s inline `CSS = """..."""` out into the in-package resource file `yate/resources/app.tcss`; `app.py` is changed to load this file, with **byte-for-byte equivalent styling behavior** (pure relocation, no rule changes).

2. Resource resolution holds under all three runtime modes (source / wheel / PyInstaller frozen); the packaging chain (hatchling wheel + two PyInstaller specs + `pack/pack.ps1`) requires zero or minimal changes.

3. Add a regression test guarding the fact that "CSS comes from a tcss file"; all gating checks pass.

## 2. Non-goals (explicitly excluded)

- Do not migrate the `DEFAULT_CSS` of each widget in `editor_view/*` (the issue scope covers only app-layer CSS; widgets holding their own styles conforms to the layering responsibility of "component behavior written inside the component").

- Do not change any selector, property value, or id (R9 constraint: ids belong to the orchestration layer; changing an id requires synchronously changing the CSS — this change does not alter ids).

- Do not introduce dev hot-reload capability (that is a by-product of the `CSS_PATH` approach; see §4 Alternatives).

- Do not touch the theme bridge, `get_theme_variable_defaults`, or `theme.py`.

## 3. Architecture compliance analysis

| Concern | Conclusion |
|---|---|
| Layering responsibility | App-layer CSS already belongs to the L4 shell (layering responsibility table: "YateApp: Textual lifecycle, CSS, theme bridge"). The move only changes the storage form of the CSS; ownership is unchanged |
| Dependency direction | `app.py` adds `from importlib.resources import files` (standard library) + reads in-package resources; no new cross-layer imports; `yate/resources` is L0 data, and it is legal for L4 to read its own package resources |
| R2/R6/R8 | No new Protocol, no introduction of `TYPE_CHECKING`, no new abstraction — the load function is a 3-line function |
| R9 | All 10 selectors are R9-frozen ids; the sync target of "changing an id requires synchronously changing the CSS" shifts from `app.py` to `app.tcss` (noted in the §6 steps; the rules file needs no change) |
| Single resource path | Reuse the `files("yate.resources")` precedent; do **not** extend `yate/paths.py`'s responsibility for CSS (its docstring explicitly states it only manages extensions/fonts) |
| Architecture tests | The import graph of `tests/test_architecture.py` is unaffected; the expected 13 cases remain green (no false red) (**2026-09-28 reconciliation**: this case count has since grown to **20** with later rules, all passing) |
| Large-task splitting | Single-file, single-function level change; too small to warrant sub-plans; steps are strictly serial |

## 4. Design

### 4.1 Selection: importlib.resources → `CSS` string (Option A)

```python

# yate/app.py（示意）

from importlib.resources import files



def _load_app_css() -> str:

    """Read the app-level stylesheet packaged at yate/resources/app.tcss."""

    try:

        return files("yate.resources").joinpath("app.tcss").read_text(encoding="utf-8")

    except OSError as exc:

        raise RuntimeError(

            "bundled resource yate/resources/app.tcss is missing; "

            "the yate installation is broken"

        ) from exc



class YateApp(App[None]):

    CSS = _load_app_css()

```

Rationale (vs. alternatives):

1. **Behavioral equivalence is guaranteed by construction**: the `CSS` string goes through exactly the same Textual consumption path as the current state (style refresh: `self.CSS` → Stylesheet parsing), without touching the `CSS_PATH` directory resolution logic.

2. **Zero-config packaging**: tcss located in `yate/resources/`; the two specs' existing `datas` collect the whole directory, hatchling auto-packages — no need to change the spec/pyproject config body.

3. **Consistent precedent**: isomorphic to `manual.py`'s resource-reading pattern (reviewers need no second mental model).

4. **Controllable failure mode**: missing resources (packaging bug) fail-fast at import with a clear cause, rather than throwing hard-to-diagnose style errors at mount time; manual's "graceful degradation" does not apply to CSS (the manual can be missing, but styles cannot).

### 4.2 Alternative (rejected record)

**Option B: `CSS_PATH = paths.package_root() / "resources" / "app.tcss"` (absolute Path).**

Pros: dev mode (`textual run --dev`) gains FileMonitor hot-reload; reading happens at mount time rather than import time.

Rejection rationale: would require extending `yate/paths.py`'s responsibility boundary (its docstring explicitly excludes such resources); an absolute path bypasses Textual's normal `CSS_PATH` resolution, and under frozen it depends on the correctness of the `_MEIPASS` layout mirror, introducing a second mechanism parallel to the existing `importlib.resources` precedent — the benefit (dev hot-reload) is not worth this complexity.

If hot-reload is genuinely needed in the future, a small separate plan can switch to `CSS_PATH`; the style file itself would require no changes at that point.

```mermaid

flowchart TD

    A["yate/app.py 模块导入"] --> B["_load_app_css()"]

    B --> C["files('yate.resources') / 'app.tcss'"]

    C --> D1{"运行模式"}

    D1 -->|源码 / 可编辑安装| R1["真实目录 yate/resources/app.tcss"]

    D1 -->|wheel 安装| R2["site-packages/yate/resources/app.tcss<br/>(hatchling 自动打包)"]

    D1 -->|PyInstaller frozen| R3["sys._MEIPASS/yate/resources/app.tcss<br/>(spec datas 已收集)"]

    R1 --> E["read_text → str"]

    R2 --> E

    R3 --> E

    E --> F["YateApp.CSS 类属性"]

    F --> G["Textual Stylesheet 解析<br/>（与内联字面量同路径）"]

```

### 4.3 Packaging chain (current state already meets the bar; verification coverage)

```mermaid

flowchart LR

    S["yate/resources/app.tcss<br/>(新增)"] --> W["hatchling wheel<br/>packages=['yate'] 全量收录"]

    S --> P1["pack/yate.spec<br/>datas: (resources → yate/resources)"]

    S --> P2["pack/yate-onefile.spec<br/>datas: (resources → yate/resources)"]

    W --> V1["wheel 冒烟: zip 内含 app.tcss"]

    P1 --> V2["pack/pack.ps1 冒烟<br/>dist/yate/yate.exe --version"]

    P2 --> V3["pack/pack.ps1 -OneFile 冒烟"]

```

## 5. File and module design (high cohesion, low coupling — the four qualities)

| File | Change | Description |
|---|---|---|
| `yate/resources/app.tcss` | Added | Content = de-indented version of the CSS at lines 37–77 of current `app.py`; pure data, no logic |
| `yate/app.py` | Modified | Remove inline CSS literal; add module-level private function `_load_app_css()` (with docstring; `from importlib.resources import files` import inserted at the head of the stdlib group in group order); class body `CSS = _load_app_css()` |
| `tests/test_app_css.py` | Added | Guards the two invariants "resource exists and is non-empty" and "`YateApp.CSS` matches the file content" |
| `pyproject.toml` | Modified (optional comment line) | Under `[tool.hatch.build.targets.wheel]`, the commented resource enumeration adds the term `resources/app.tcss` to keep the comment consistent with facts; no config keys changed |

Robustness: `_load_app_css` fail-fasts on missing resources with an actionable error message (packaging defects surface at startup).

Maintainability: CSS is placed in the resource directory, editors provide syntax highlighting for `.tcss`; the load function is single-pointed and follows an existing precedent.

Performance: an extra ~1 KB text read at import, microsecond-scale; the parse path is identical to the current state, the frame loop is unchanged.

Extensibility: future app-layer style rule additions only edit `app.tcss`; if rules grow or hot-reload is needed, switching to the `CSS_PATH` approach does not affect the file body.

## 6. Implementation steps (serial)

> Scale annotation: S = minute-level small change, M = medium step requiring build/multi-file coordination.

> All commands are executed at the worktree root, under PowerShell, with the interpreter always `.venv\Scripts\python.exe`.

### Step 0 — Environment preparation (worktree-isolated venv)　Scale S

- Input: newly created worktree (without `.venv`).

- Action:

```powershell

  python -m venv .venv

  .venv\Scripts\python.exe -m pip install -e ".[dev,ts]"

  ```

- Output/acceptance: `.venv\Scripts\python.exe -c "import textual, pytest, pyright"` produces no errors.

### Step 1 — Create `yate/resources/app.tcss`　Scale S

- Input: inline CSS at lines 37–77 of `yate/app.py`.

- Action: create the file whose content is the 10 rules of that CSS literal with the `"""` and common indentation removed (each rule verbatim, no value changes).

- Acceptance: visually compare each entry against the original literal; file ends with a single newline.

### Step 2 — Refactor `yate/app.py`　Scale S

- Input: the file from Step 1.

- Action: delete the `CSS = """..."""` literal; add `_load_app_css()` (signature, docstring, exception wrapping per §4.1); change class body to `CSS = _load_app_css()`; insert `from importlib.resources import files` into the stdlib import group in alphabetical order.

- Acceptance: `python -c "from yate.app import YateApp; print(len(YateApp.CSS))"` outputs a non-zero value; the `yate.app` module no longer contains a CSS literal.

### Step 3 — Add `tests/test_app_css.py`　Scale S

- Input: Step 1/2 outputs; `tests/` existing naming convention (`test_<behavior>_<condition>_<expected>`).

- Action: two test cases:

  1. `test_app_tcss_resource_exists_and_is_nonempty` — under `files("yate.resources")`, `app.tcss` exists and its content contains `#editor-col` (prevents silent passing on an empty file/wrong name);

  2. `test_yateapp_css_matches_bundled_tcss` — `YateApp.CSS == the file text read from the same source by _load_app_css()` (compared via the same read function, to prevent someone from reverting the literal back to inline).

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_app_css.py -q` is all green.

### Step 4 — Sync pyproject comments (optional but recommended)　Scale S

- Input: the comment at lines 110–115 of `pyproject.toml`.

- Action: add `resources/app.tcss` to the resource enumeration in the comment.

- Acceptance: `git diff` shows only comment-line changes, zero config-key changes.

### Step 5 — Full gating　Scale M

- Action and acceptance (any failure must be reverted; do not bypass):

  ```powershell

  .venv\Scripts\python.exe -m pyright yate tests tools     # 零诊断（硬门槛）

  .venv\Scripts\python.exe -m pytest tests -q              # 全绿，含 test_architecture 13 例

  ```

  Also run a headless smoke test with textual-pilot-smoke (launch YateApp, assert key UI text/SVG output) to confirm layout rules take effect as usual (visible characteristics determined by CSS such as `#sidebar` width, `#bottom` height, etc.).

### Step 6 — Packaging verification　Scale M

- Action:

  ```powershell

  # wheel：确认 tcss 进包

  .venv\Scripts\python.exe -m pip wheel --no-deps -w build\wheeltest .

  .venv\Scripts\python.exe -c "import zipfile,glob; names=zipfile.ZipFile(glob.glob('build/wheeltest/*.whl')[0]).namelist(); assert any(n.endswith('yate/resources/app.tcss') for n in names), names"

  # PyInstaller one-folder（-SkipChangelog 避免弄脏生成的 changelog 资源）

  .venv\Scripts\python.exe -m pip install -e ".[build,ts]"

  .\pack\pack.ps1 -SkipChangelog

  .\dist\yate\yate.exe --version

  ```

- Acceptance: wheel assertion passes; `yate.exe --version` prints the version with exit code 0; `pack\yate.spec` / `pack\yate-onefile.spec` have **zero diff** (proving "zero-config reuse" holds).

- Optional reinforcement: after `.\pack\pack.ps1 -OneFile -SkipChangelog`, repeat the `--version` smoke test on `dist\yate.exe`.

### Step 7 — Wrap-up commit　Scale S

- Action: commit per repo conventions (English, `type(scope): subject`, conventional style), suggested `feat(app): move app-level CSS to bundled app.tcss resource`; the changelog is auto-generated by the packaging chain from commit history, so `resources/changelog.*.md` needs no manual edit.

- Acceptance: `git status` is clean (except the plan doc); the commit message contains the issue reference `Refs #IKINFT`.

## 7. Risks and rollback

| Risk | Probability | Mitigation |
|---|---|---|
| `files("yate.resources")` resolution anomaly under frozen | Low (same pattern as manual.py already verified under frozen) | Step 6's exe `--version` smoke test + if anomalous, temporarily fall back to `paths.package_root()` and note it in the commit |
| Textual performs unknown preprocessing on the `CSS` attribute (e.g., dedent) causing format differences | Low (8.2.8 source confirms the string passes through directly to Stylesheet) | the tcss file itself uses canonical de-indented content, unrelated to parsing; pilot smoke test as fallback |
| wheel misses tcss (file placed in wrong repo root, etc.) | Low | Step 6's zip assertion is a hard check |
| Concurrent session misuses the main repo venv causing install-location drift | Medium (process-related) | Step 0 enforces an isolated worktree venv; pack.ps1 has its own built-in defense for this |

Rollback: a single pure-relocation commit, fully revertible via `git revert`; `app.tcss` is a newly added file with no shared state.

## 8. Pre-delivery self-check (this plan)

> **2026-09-28 reconciliation**: the code-side Step 1–Step 5 of this plan have all landed (see §9); the status has been changed from "pending execution" to "executed".

- [x] Steps are executable at the right granularity: each step has input/action/acceptance, and commands can be copied and run directly

- [x] Architecture compliant: does not break dependency direction, R2/R6/R8/R9; layering responsibility and precedent (manual.py, spec datas) aligned

- [x] Four qualities covered: robustness (fail-fast + smoke), maintainability (isomorphic precedent, single load point),
  
```
performance (millisecond-scale at a single startup), extensibility (CSS_PATH can be smoothly upgraded)

  ```

- [x] Diagrams: resource-resolution diagram for the two runtime modes + packaging-chain diagram (Mermaid)

- [x] No omissions: all three runtime modes, two packaging channels, and test/gating/commit/rollback are covered

---

## 9. Implementation status (2026-09-28 doc-code reconciliation)

This document originally recorded "Status: pending execution", which does not match the current code. The measured evidence is as follows (all obtained within worktree `yate-enh-docs-update`):

| Plan item | Status |
|---|---|
| Step 1 `yate/resources/app.tcss` | ✅ Exists. Contains 10 R9-frozen id rules (`#bottom-dock` `#bottom` `#terminal-dock` `#body` `#sidebar` `#sidebar-head` `#explorer` `#editor-col` `#tabbar` `#breadcrumbs`), plus 1 later-added `Widget { scrollbar-size-vertical: 1; }` (global thin scrollbar, issue IKINF3); the file header comment declares "selector ids are frozen by R9" |
| Step 2 `yate/app.py` | ✅ Inline CSS literal removed; module-level `_load_app_css()` (`app.py:43-59`, `from importlib.resources import files` + raises `RuntimeError` on failure), class body `CSS = _load_app_css()` (`app.py:118`). `yate/app.py` no longer contains a CSS literal |
| Step 3 `tests/test_app_css.py` | ✅ Exists, with two test cases `test_app_tcss_resource_exists_and_is_nonempty` / `test_yateapp_css_matches_bundled_tcss` matching the plan; `python -m pytest tests/test_app_css.py --collect-only` → `2 tests collected` |
| Step 4 `pyproject.toml` comment | ✅ The comment under `[tool.hatch.build.targets.wheel]` already lists `resources/app.tcss` (`pyproject.toml:113`), zero config-key changes |
| Step 5 Full gating | ✅ `python -m pyright yate/ tests/ tools/` → `0 errors, 0 warnings, 0 informations`; `python -m pytest tests/ -q` → exit 0 (1354 collected, architecture guard 20 passed) |

Unverified items (beyond the scope of this doc reconciliation, require a separate run): Step 6 packaging verification (wheel zip assertion, `pack/pack.ps1` smoke test) and Step 7 commit / issue reference; this section draws no conclusions on either.

**Deviation from plan**: `app.tcss` now contains 11 rules (10 ids + 1 `Widget`), one more than the "10 pure id rules" described in the plan — an added global scrollbar rule; the conclusion "contains no `$theme` variables" still holds.
