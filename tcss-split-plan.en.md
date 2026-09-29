# Plan: Split CSS from app.py into tcss Files and Integrate Packaging

- Issue: <https://gitee.com/jermaine/yate/issues/IKINFT> (ENH - split css from app into tcss files, integrate packaging)
- Branch: `enh/tcss-enh` (based on master@479f192, worktree at a sibling directory of the repo)
- Status: ✅ **Executed** (the code side has fully landed; **verified and corrected 2026-09-28**: the original "pending" note did not match the code;
  landing evidence in §9 "Implementation Status" at the end)
- Preliminary conclusions (verified facts):
  - In Textual 8.2.8, `App.CSS` (a string) and `App.CSS_PATH` (a file) ultimately produce equivalent stylesheets;
    `CSS_PATH` is resolved by `App.__init__` relative to "the directory of the module containing the App subclass"; the CSS file is read at mount time;
    FileMonitor hot reload exists only in dev mode; the frame loop is completely unaware of the CSS source.
  - The existing CSS in `app.py` (lines 37–77) is 10 pure id rules
    (`#bottom-dock` `#bottom` `#terminal-dock` `#body` `#sidebar` `#sidebar-head`
    `#explorer` `#editor-col` `#tabbar` `#breadcrumbs`),
    **contains no `$theme` variables**, and is not coupled with the theme bridge (`get_theme_variable_defaults` / `theme.*`).
  - The PyInstaller packaging chain already covers the target: the `datas` of both `pack/yate.spec` and `pack/yate-onefile.spec`
    collect `yate/resources → yate/resources` wholesale,
    and the wheel packages all non-code files in the package automatically via hatchling — **after putting the tcss into `yate/resources/`,
    both packaging channels need zero config changes**.
  - The existing precedent for reading in-package resources at runtime is `yate/editor_view/manual.py::load_doc_markdown`:
    `files("yate.resources").joinpath(...).read_text(encoding="utf-8")`,
    already verified to work in all three modes: source / wheel / frozen (`sys._MEIPASS/yate` mirrored layout).

## 1. Goals

1. Migrate `YateApp`'s inline `CSS = """..."""` out to the in-package resource file `yate/resources/app.tcss`;
   `app.py` loads that file instead, with **byte-for-byte equivalent style behavior** (pure move, no rule changes).
2. Resource resolution must hold in all three run modes (source / wheel / PyInstaller frozen);
   the packaging chain (hatchling wheel + two PyInstaller specs + `pack/pack.ps1`) gets zero or minimal changes.
3. Add a regression test guarding the fact that "the CSS comes from a tcss file"; the full gate passes.

## 2. Non-Goals (Explicitly Excluded)

- Do not migrate the `DEFAULT_CSS` of the widgets in `editor_view/*` (the issue scope is app-layer CSS only;
  widgets owning their own styles fits the layering responsibility of "component behavior lives inside the component").
- Do not change any selector, property value, or id (R9 constraint: ids belong to the dispatch layer; changing an id requires a synchronized CSS change — this time no ids change).
- No dev hot-reload capability (that is a by-product of the `CSS_PATH` option, see the §4 alternatives).
- Do not touch the theme bridge, `get_theme_variable_defaults`, or `theme.py`.

## 3. Architecture Compliance Analysis

| Concern | Conclusion |
|---|---|
| Layering responsibility | app-layer CSS already belongs to the L4 shell (layering responsibility table: "YateApp: Textual lifecycle, CSS, theme bridge"). The move only changes where the CSS is stored; ownership is unchanged |
| Dependency direction | `app.py` adds `from importlib.resources import files` (stdlib) + reads in-package resources; no new cross-layer imports; `yate/resources` is L0 data, and L4 reading its own package resources is legitimate |
| R2/R6/R8 | No new Protocol, no `TYPE_CHECKING`, no new abstraction — the loader is a 3-line function |
| R9 | All 10 selectors are R9-frozen ids; the sync target of "changing an id requires a synchronized CSS change" moves from `app.py` to `app.tcss` (noted in the §6 steps; the rules file needs no change) |
| Single resource path | Reuse the `files("yate.resources")` precedent; **do not** extend `yate/paths.py`'s responsibility for CSS (its docstring explicitly covers only extensions/fonts) |
| Architecture tests | The import graph in `tests/test_architecture.py` is unaffected; expect the 13 cases to stay green (**verified 2026-09-28**: that case count has since grown to **20** with later rules, all passing) |
| Task splitting | Single-file, single-function-level change; too small to split into sub-plans; steps strictly serial |

## 4. Design

### 4.1 Choice: importlib.resources → `CSS` string (Option A)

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

Reasons (versus the alternatives):

1. **Behavioral equivalence is guaranteed by construction**: the `CSS` string goes through exactly the same Textual consumption path as today
   (on style refresh `self.CSS` → Stylesheet parsing), without touching `CSS_PATH`'s directory resolution logic.
2. **Zero packaging config**: the tcss lives in `yate/resources/`; the existing wholesale `datas` collection in both specs
   and hatchling's automatic packaging apply; no spec/pyproject config changes needed.
3. **Precedent-consistent**: isomorphic to `manual.py`'s resource reading pattern (no second mental model needed at review time).
4. **Controllable failure mode**: a missing resource (a packaging bug) fails fast at import time with a clear reason,
   rather than throwing a hard-to-debug style error at mount time; manual's "graceful degradation" does not apply to CSS
   (the manual may be missing, styles may not).

### 4.2 Alternative (Rejection Record)

**Option B: `CSS_PATH = paths.package_root() / "resources" / "app.tcss"` (absolute Path).**
Pros: dev mode (`textual run --dev`) gains FileMonitor hot reload; reading happens at mount time rather than import time.
Rejection reasons: it would extend `yate/paths.py`'s responsibility boundary (its docstring explicitly does not cover such resources);
an absolute path bypasses Textual's normal `CSS_PATH` resolution and, under frozen, depends on the correctness of the `_MEIPASS` layout mirror,
introducing a second mechanism parallel to the existing `importlib.resources` precedent — the benefit (dev hot reload) is not worth this complexity.
If hot reload is genuinely needed in the future, a separate small plan can switch to `CSS_PATH`; the stylesheet file itself would not need to change.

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

### 4.3 Packaging Chain (already compliant as-is; verification-only coverage)

```mermaid
flowchart LR
    S["yate/resources/app.tcss<br/>(新增)"] --> W["hatchling wheel<br/>packages=['yate'] 全量收录"]
    S --> P1["pack/yate.spec<br/>datas: (resources → yate/resources)"]
    S --> P2["pack/yate-onefile.spec<br/>datas: (resources → yate/resources)"]
    W --> V1["wheel 冒烟: zip 内含 app.tcss"]
    P1 --> V2["pack/pack.ps1 冒烟<br/>dist/yate/yate.exe --version"]
    P2 --> V3["pack/pack.ps1 -OneFile 冒烟"]
```

## 5. File and Module Design (cohesion/coupling, four qualities)

| File | Change | Notes |
|---|---|---|
| `yate/resources/app.tcss` | New | Content = the current `app.py` lines 37–77 CSS, de-indented; pure data, no logic |
| `yate/app.py` | Modified | Delete the inline CSS literal; add the module-level private function `_load_app_css()` (with docstring; the `from importlib.resources import files` import inserted at the head of the stdlib group per group order); class body `CSS = _load_app_css()` |
| `tests/test_app_css.py` | New | Guards the two invariants "the resource exists and is non-empty" and "`YateApp.CSS` matches the file content" |
| `pyproject.toml` | Modified (an optional comment line) | Under `[tool.hatch.build.targets.wheel]`, the commented resource enumeration gains the words `resources/app.tcss`, keeping the comment consistent with reality; no config keys change |

Robustness: `_load_app_css` fails fast on a missing resource with an actionable error message (packaging defects surface at startup).
Maintainability: CSS returns to the resources directory; editors syntax-highlight `.tcss`; a single loader with a precedent to follow.
Performance: one ~1 KB text read extra at import time, microsecond-level; the parsing path is the same as today, zero frame-loop change.
Extensibility: future app-layer style rules are edited only in `app.tcss`; if the rules grow or hot reload is needed,
switching to the `CSS_PATH` option does not affect the file itself.

## 6. Implementation Steps (serial)

> Scale markers: S = a minute-level small change, M = a medium step requiring builds/multi-file coordination.
> All commands run at the worktree root, in PowerShell, with the interpreter always `.venv\Scripts\python.exe`.

### Step 0 — Environment Prep (worktree-isolated venv)　Scale S

- Input: a new worktree (no `.venv`).
- Actions:
  ```powershell
  python -m venv .venv
  .venv\Scripts\python.exe -m pip install -e ".[dev,ts]"
  ```
- Output/acceptance: `.venv\Scripts\python.exe -c "import textual, pytest, pyright"` without errors.

### Step 1 — Create `yate/resources/app.tcss`　Scale S

- Input: the inline CSS at lines 37–77 of `yate/app.py`.
- Actions: create the file with the 10 rules from that CSS literal after removing `"""` and the common indentation (each rule verbatim, no value changes).
- Acceptance: rule-by-rule visual comparison against the original literal; the file ends with a single newline.

### Step 2 — Rework `yate/app.py`　Scale S

- Input: the file from Step 1.
- Actions: delete the `CSS = """..."""` literal; add `_load_app_css()` (signature, docstring, exception wrapping as in §4.1);
  change the class body to `CSS = _load_app_css()`; insert `from importlib.resources import files` into the stdlib import group in alphabetical order.
- Acceptance: `python -c "from yate.app import YateApp; print(len(YateApp.CSS))"` prints non-zero;
  no CSS literal remains in the `yate.app` module.

### Step 3 — Add `tests/test_app_css.py`　Scale S

- Input: the Step 1/2 artifacts; the existing `tests/` naming convention (`test_<behavior>_<condition>_<expected>`).
- Actions: two cases:
  1. `test_app_tcss_resource_exists_and_is_nonempty` — `app.tcss` under `files("yate.resources")`
     exists and its content contains `#editor-col` (preventing an empty file / wrong name from silently passing);
  2. `test_yateapp_css_matches_bundled_tcss` — `YateApp.CSS == the file text read via the same `_load_app_css()` source`
     (compared through the same reading function, preventing anyone from changing the literal back to inline).
- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_app_css.py -q` all green.

### Step 4 — pyproject Comment Sync (optional but recommended)　Scale S

- Input: the comments at lines 110–115 of `pyproject.toml`.
- Actions: add `resources/app.tcss` to the resource enumeration in the comment.
- Acceptance: `git diff` shows only comment-line changes, zero config-key changes.

### Step 5 — Full Gate　Scale M

- Actions and acceptance (any failure means go back and fix; no bypassing):
  ```powershell
  .venv\Scripts\python.exe -m pyright yate tests tools     # 零诊断（硬门槛）
  .venv\Scripts\python.exe -m pytest tests -q              # 全绿，含 test_architecture 13 例
  ```
  Also run one headless smoke with textual-pilot-smoke (start YateApp, assert key UI text/SVG output),
  confirming the layout rules still take effect (CSS-determined visible traits such as `#sidebar` width, `#bottom` height).

### Step 6 — Packaging Verification　Scale M

- Actions:
  ```powershell
  # wheel：确认 tcss 进包
  .venv\Scripts\python.exe -m pip wheel --no-deps -w build\wheeltest .
  .venv\Scripts\python.exe -c "import zipfile,glob; names=zipfile.ZipFile(glob.glob('build/wheeltest/*.whl')[0]).namelist(); assert any(n.endswith('yate/resources/app.tcss') for n in names), names"
  # PyInstaller one-folder（-SkipChangelog 避免弄脏生成的 changelog 资源）
  .venv\Scripts\python.exe -m pip install -e ".[build,ts]"
  .\pack\pack.ps1 -SkipChangelog
  .\dist\yate\yate.exe --version
  ```
- Acceptance: the wheel assertion passes; `yate.exe --version` prints the version and exits with code 0;
  `pack\yate.spec` / `pack\yate-onefile.spec` have **zero diff** (proving "zero-config reuse" holds).
- Optional hardening: after `.\pack\pack.ps1 -OneFile -SkipChangelog`, repeat the `--version` smoke on `dist\yate.exe`.

### Step 7 — Closing Commit　Scale S

- Actions: commit per the repo's commit convention (English, `type(scope): subject`, conventional style);
  suggested: `feat(app): move app-level CSS to bundled app.tcss resource`;
  the changelog is auto-generated by the packaging chain from commit history; no need to hand-edit `resources/changelog.*.md`.
- Acceptance: `git status` clean (except plan docs); the commit message references the issue `Refs #IKINFT`.

## 7. Risks and Rollback

| Risk | Probability | Mitigation |
|---|---|---|
| `files("yate.resources")` resolution failing under frozen | Low (the manual.py same-pattern is already verified frozen) | Step 6's exe `--version` smoke + if it fails, temporarily fall back to `paths.package_root()` and note it in the commit |
| Unknown preprocessing of the `CSS` property by Textual (e.g. dedent) causing format differences | Low (8.2.8 source confirms the string passes straight through to Stylesheet) | the tcss file itself uses canonical de-indented content, irrelevant to parsing; pilot smoke as backstop |
| wheel missing the tcss (file misplaced at repo root, etc.) | Low | Step 6's zip assertion is a hard check |
| Concurrent worktree sessions misusing the main repo's venv causing install-location drift | Medium (process-wise) | Step 0 mandates a worktree-isolated venv; pack.ps1 has its own defense for the same item |

Rollback: a single commit, a pure move; `git revert` fully reverts it; `app.tcss` is a new file with no shared state.

## 8. Pre-Delivery Self-Check (this plan)

> **Verified 2026-09-28**: code-side Steps 1–5 of this plan have all landed (see §9); the status has changed from "pending" to "executed".

- [x] Step granularity executable: each step has input/actions/acceptance, commands copy-paste runnable
- [x] Architecture compliant: no broken dependency directions, R2/R6/R8/R9; layering responsibility aligned with precedents (manual.py, spec datas)
- [x] Four qualities covered: robustness (fail-fast + smoke), maintainability (precedent-isomorphic, single load point),
      performance (a millisecond-level one-off at startup), extensibility (a smooth `CSS_PATH` upgrade path)
- [x] Diagrams: resource-resolution diagram for the run modes + packaging chain diagram (Mermaid)
- [x] No omissions: three run modes, two packaging channels, tests/gates/commit/rollback all covered

---

## 9. Implementation Status (2026-09-28 doc-code verification)

This document originally recorded "Status: pending", which does not match the current code. Measured evidence below (all obtained in the worktree `yate-enh-docs-update`):

| Plan item | Status |
|---|---|
| Step 1 `yate/resources/app.tcss` | ✅ Exists. Contains the 10 R9-frozen id rules (`#bottom-dock` `#bottom` `#terminal-dock` `#body` `#sidebar` `#sidebar-head` `#explorer` `#editor-col` `#tabbar` `#breadcrumbs`), plus one later-added `Widget { scrollbar-size-vertical: 1; }` (global thin scrollbars, issue IKINF3); the file-header comment states "selector ids are frozen by R9" |
| Step 2 `yate/app.py` | ✅ The inline CSS literal is deleted; module-level `_load_app_css()` (`app.py:43-59`, `from importlib.resources import files` + `RuntimeError` on failure), class body `CSS = _load_app_css()` (`app.py:118`). No CSS literal remains in `yate/app.py` |
| Step 3 `tests/test_app_css.py` | ✅ Exists; the two cases `test_app_tcss_resource_exists_and_is_nonempty` / `test_yateapp_css_matches_bundled_tcss` match the plan; `python -m pytest tests/test_app_css.py --collect-only` → `2 tests collected` |
| Step 4 `pyproject.toml` comment | ✅ The `[tool.hatch.build.targets.wheel]` comment lists `resources/app.tcss` (`pyproject.toml:113`); zero config-key changes |
| Step 5 full gate | ✅ `python -m pyright yate/ tests/ tools/` → `0 errors, 0 warnings, 0 informations`; `python -m pytest tests/ -q` → exit 0 (1354 collected, 20 architecture guards passed) |

Unverified items (beyond this doc-verification scope; need separate runs): Step 6 packaging verification (wheel zip assertion, `pack/pack.ps1` smoke)
and Step 7's commit / issue reference; this section draws no conclusion on either.

**Deviations from the plan**: `app.tcss` now contains 11 rules (10 ids + 1 `Widget`), one more than the plan's description of
"10 pure id rules" — a later-added global scrollbar rule; the "contains no `$theme` variables" conclusion still holds.
