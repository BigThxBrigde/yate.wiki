# Plan: Extract CSS from app.py into a tcss File and Integrate Packaging


> **Implementation status**: ✅ Implemented — 2026-10-05 full reconciliation: documentation self-report is consistent with code artifacts.

- Branch: `enh/tcss-enh` (based on master@479f192, worktree located in a sibling directory of the repo)

- Status: ✅ **Executed** (all code-side changes have landed; **2026-09-28 reconciliation correction**: original note "pending execution" was inconsistent with the code,

  landing evidence in §9 "Implementation Status" at the end of the document)

- Preliminaries (verified facts):

  - In Textual 8.2.8, `App.CSS` (string) and `App.CSS_PATH` (file) produce equivalent final stylesheets;

    `CSS_PATH` is resolved by `App.__init__` relative to "the module directory of the App subclass", the CSS file is read at mount time,

    and FileMonitor hot-reload only exists in dev mode; the run-frame loop has zero awareness of the CSS source.

  - The existing CSS in `app.py` (lines 37–77) is 10 pure id rules

    (`#bottom-dock` `#bottom` `#terminal-dock` `#body` `#sidebar` `#sidebar-head`

    `#explorer` `#editor-col` `#tabbar` `#breadcrumbs`),

    **contains no `$theme` variables**, and is decoupled from the theme bridge (`get_theme_variable_defaults` / `theme.*`).

  - The PyInstaller packaging chain already covers the target: the `datas` of both `pack/yate.spec` and `pack/yate-onefile.spec`

    collect `yate/resources → yate/resources` in their entirety,

    and the wheel is built by hatchling which automatically packages all non-code files in the package — **after placing the tcss into `yate/resources/`,

    both packaging channels require zero configuration changes**.

  - The existing precedent for reading in-package resources at runtime is `yate/editor_view/manual.py::load_doc_markdown`:

    `files("yate.resources").joinpath(...).read_text(encoding="utf-8")`,

    which has been verified to work in all three modes: source / wheel / frozen (`sys._MEIPASS/yate` mirror layout).



## 1. Goals



1. Move `YateApp`'s inline `CSS = """..."""` out into the in-package resource file `yate/resources/app.tcss`,

   and change `app.py` to load that file, with **byte-for-byte equivalent styling behavior** (pure relocation, no rule changes).

2. Resource resolution holds under all three run modes (source / wheel / PyInstaller frozen),

   with zero or minimal changes to the packaging chain (hatchling wheel + two PyInstaller specs + `pack/pack.ps1`).

3. Add a regression test guarding the fact that "CSS comes from a tcss file"; all gate checks pass.



## 2. Non-Goals (Explicitly Excluded)



- Do not migrate the `DEFAULT_CSS` of each widget in `editor_view/*` (the issue scope covers only app-layer CSS;

  widgets owning their own styles conforms to the layering responsibility of "component behavior written inside the component").

- Do not change any selector, property value, or id (R9 constraint: ids belong to the dispatch layer, changing an id requires synchronously changing the CSS — this round does not change ids).

- Do not introduce dev hot-reload capability (that is a byproduct of the `CSS_PATH` approach, see §4 alternatives).

- Do not touch the theme bridge, `get_theme_variable_defaults`, or `theme.py`.



## 3. Architecture Compliance Analysis



| Concern | Conclusion |
|---|---|
| Layering responsibility | App-layer CSS already belongs to the L4 shell (layering responsibility table: "YateApp: Textual lifecycle, CSS, theme bridge"). The relocation only changes how CSS is stored, not its ownership |
| Dependency direction | `app.py` adds `from importlib.resources import files` (standard library) + reads in-package resources, with no new cross-layer import; `yate/resources` is L0 data, and L4 reading its own package resources is legitimate |
| R2/R6/R8 | No new Protocol, no `TYPE_CHECKING` import, no new abstraction — the load function is a 3-line function |
| R9 | All 10 selectors are R9 frozen ids; the sync object of "changing an id requires synchronously changing the CSS" shifts from `app.py` to `app.tcss` (noted in the §6 steps; the rules file needs no change) |
| Single resource path | Reuse the `files("yate.resources")` precedent; **do not** extend the responsibility of `yate/paths.py` for CSS (its docstring explicitly only manages extensions/fonts) |
| Architecture tests | The import graph of `tests/test_architecture.py` is unaffected; the expected 13 cases remain green (not turning red) (**2026-09-28 reconciliation**: this case count has since grown to **20** with later rules, all passing) |
| Large-task splitting | A single-file, single-function level change, too small to warrant sub-plans; steps are strictly serial |



## 4. Solution Design



### 4.1 Selection: importlib.resources → `CSS` string (Option A)



```python

# yate/app.py (illustrative)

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



Rationale (compared with alternatives):



1. **Behavior equivalence is guaranteed by construction**: the `CSS` string takes exactly the same Textual consumption path as the current state

   (`self.CSS` → Stylesheet parsing on style refresh), without touching `CSS_PATH`'s directory resolution logic.

2. **Zero packaging configuration**: tcss sits in `yate/resources/`, both specs' existing `datas` collect the entire directory,

   and hatchling packages automatically — no need to change the spec/pyproject configuration body.

3. **Consistent with precedent**: isomorphic to `manual.py`'s resource-reading pattern (no second mental model needed at review time).

4. **Controllable failure mode**: a missing resource (packaging bug) fails fast at import time with a clear cause,

   rather than throwing a hard-to-diagnose style error at mount time; manual's "graceful degradation" does not apply to CSS

   (the manual can be missing, styles cannot).



### 4.2 Alternative (Rejected Record)



**Option B: `CSS_PATH = paths.package_root() / "resources" / "app.tcss"` (absolute Path).**

Pros: dev mode (`textual run --dev`) gets FileMonitor hot-reload; reading happens at mount time rather than import time.

Rejection rationale: it would require extending `yate/paths.py`'s responsibility boundary (its docstring explicitly does not cover such resources);

an absolute path bypasses Textual's normal resolution of `CSS_PATH`, and under frozen it depends on the correctness of the `_MEIPASS` layout mirror,

introducing a second mechanism parallel to the existing `importlib.resources` precedent — the benefit (dev hot-reload) is not worth this complexity.

If hot-reload is genuinely needed in the future, a small separate plan can switch to `CSS_PATH`, at which point the style file itself needs no change.



```mermaid

flowchart TD

    A["yate/app.py module import"] --> B["_load_app_css()"]

    B --> C["files('yate.resources') / 'app.tcss'"]

    C --> D1{"run mode"}

    D1 -->|source / editable install| R1["real directory yate/resources/app.tcss"]

    D1 -->|wheel install| R2["site-packages/yate/resources/app.tcss<br/>(hatchling auto-packages)"]

    D1 -->|PyInstaller frozen| R3["sys._MEIPASS/yate/resources/app.tcss<br/>(spec datas already collected)"]

    R1 --> E["read_text → str"]

    R2 --> E

    R3 --> E

    E --> F["YateApp.CSS class attribute"]

    F --> G["Textual Stylesheet parse<br/>(same path as inline literal)"]

```



### 4.3 Packaging Chain (Already Compliant as-is, Verification Coverage)



```mermaid

flowchart LR

    S["yate/resources/app.tcss<br/>(new)"] --> W["hatchling wheel<br/>packages=['yate'] full inclusion"]

    S --> P1["pack/yate.spec<br/>datas: (resources → yate/resources)"]

    S --> P2["pack/yate-onefile.spec<br/>datas: (resources → yate/resources)"]

    W --> V1["wheel smoke: app.tcss inside zip"]

    P1 --> V2["pack/pack.ps1 smoke<br/>dist/yate/yate.exe --version"]

    P2 --> V3["pack/pack.ps1 -OneFile smoke"]

```



## 5. File and Module Design (Cohesion, Loose Coupling, Four Qualities)



| File | Change | Description |
|---|---|---|
| `yate/resources/app.tcss` | New | Content = current `app.py` lines 37–77 CSS with indentation removed; pure data, no logic |
| `yate/app.py` | Modified | Remove inline CSS literal; add module-level private function `_load_app_css()` (with docstring, `from importlib.resources import files` import inserted at the first position of the stdlib group in group order); class body `CSS = _load_app_css()` |
| `tests/test_app_css.py` | New | Guards two invariants: "resource exists and is non-empty" and "`YateApp.CSS` matches file content" |
| `pyproject.toml` | Modified (optional comment line) | Under `[tool.hatch.build.targets.wheel]`, the commented resource enumeration adds the term `resources/app.tcss`, keeping comment and fact consistent; no configuration key changed |



Robustness: `_load_app_css` fails fast on missing resources with an actionable error message (packaging defects surface at startup).

Maintainability: CSS returns to the resource directory, and editors provide syntax highlighting for `.tcss`; the load function is a single point with a precedent to follow.

Performance: one extra ~1 KB text read at import, microsecond-level; parse path identical to current state, zero change to the frame loop.

Extensibility: future app-layer style rules only require editing `app.tcss`; if rules bloat or hot-reload is needed,

switching to the `CSS_PATH` approach does not affect the file body.



## 6. Implementation Steps (Serial)



> Scale notation: S = minute-level small change, M = medium step requiring build / multi-file coordination.

> All commands run in the worktree root directory, under PowerShell, with interpreter always `.venv\Scripts\python.exe`.



### Step 0 — Environment Preparation (worktree independent venv)　Scale S



- Input: new worktree (no `.venv`).

- Operation:

  ```powershell

  python -m venv .venv

  .venv\Scripts\python.exe -m pip install -e ".[dev,ts]"

  ```

- Output/Acceptance: `.venv\Scripts\python.exe -c "import textual, pytest, pyright"` with no errors.



### Step 1 — Create `yate/resources/app.tcss`　Scale S



- Input: the inline CSS at `yate/app.py` lines 37–77.

- Operation: create the file, content being those 10 rules with `"""` and common indentation removed (each rule verbatim, values unchanged).

- Acceptance: visually compare item-by-item with the original literal; file ends with a single newline.



### Step 2 — Refactor `yate/app.py`　Scale S



- Input: the file from Step 1.

- Operation: delete the `CSS = """..."""` literal; add `_load_app_css()` (signature, docstring, exception wrapping per §4.1);

  change the class body to `CSS = _load_app_css()`; insert `from importlib.resources import files` into the stdlib import group in alphabetical order.

- Acceptance: `python -c "from yate.app import YateApp; print(len(YateApp.CSS))"` outputs non-zero;

  `yate.app` module no longer contains a CSS literal.



### Step 3 — Add `tests/test_app_css.py`　Scale S



- Input: Step 1/2 artifacts; existing `tests/` naming convention (`test_<behavior>_<condition>_<expected>`).

- Operation: two test cases:

  1. `test_app_tcss_resource_exists_and_is_nonempty` — under `files("yate.resources")`, `app.tcss`

     exists and content contains `#editor-col` (prevents empty-file / wrong-name from silently passing);

  2. `test_yateapp_css_matches_bundled_tcss` — `YateApp.CSS == file text read from the same source as _load_app_css()`

     (compared via the same read function, preventing someone from changing the literal back to inline).

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_app_css.py -q` all green.



### Step 4 — pyproject Comment Sync (optional but recommended)　Scale S



- Input: `pyproject.toml` comment at lines 110–115.

- Operation: add `resources/app.tcss` to the resource enumeration in the comment.

- Acceptance: `git diff` shows only comment-line changes, zero configuration key changes.



### Step 5 — Full Gate Checks　Scale M



- Operation and acceptance (any failure must be reverted, never bypassed):

  ```powershell

  .venv\Scripts\python.exe -m pyright yate tests tools     # zero diagnostics (hard threshold)

  .venv\Scripts\python.exe -m pytest tests -q              # all green, including 13 test_architecture cases

  ```

  Additionally, run a headless smoke test with textual-pilot (start YateApp, assert key UI text/SVG output),

  confirming layout rules take effect as usual (visible features determined by CSS such as `#sidebar` width, `#bottom` height, etc.).



### Step 6 — Packaging Verification　Scale M



- Operation:

  ```powershell

  # wheel: confirm tcss is in the package

  .venv\Scripts\python.exe -m pip wheel --no-deps -w build\wheeltest .

  .venv\Scripts\python.exe -c "import zipfile,glob; names=zipfile.ZipFile(glob.glob('build/wheeltest/*.whl')[0]).namelist(); assert any(n.endswith('yate/resources/app.tcss') for n in names), names"

  # PyInstaller one-folder (-SkipChangelog to avoid dirtying the generated changelog resource)

  .venv\Scripts\python.exe -m pip install -e ".[build,ts]"

  .\pack\pack.ps1 -SkipChangelog

  .\dist\yate\yate.exe --version

  ```

- Acceptance: wheel assertion passes; `yate.exe --version` prints version and exits with code 0;

  `pack\yate.spec` / `pack\yate-onefile.spec` have **zero diff** (proving "zero-config reuse" holds).

- Optional strengthening: after `.\pack\pack.ps1 -OneFile -SkipChangelog`, repeat the `--version` smoke test on `dist\yate.exe`.



### Step 7 — Wrap-up Commit　Scale S



- Operation: commit per repo commit conventions (English, `type(scope): subject`, conventional style),

  suggested `feat(app): move app-level CSS to bundled app.tcss resource`;

  changelog is auto-generated by the packaging chain from commit history, no manual edit of `resources/changelog.*.md` needed.

- Acceptance: `git status` is clean (except plan doc); commit message contains the issue reference `Refs #IKINFT`.



## 7. Risks and Rollback



| Risk | Probability | Mitigation |
|---|---|---|
| `files("yate.resources")` resolution anomaly under frozen | Low (manual.py same pattern already verified under frozen) | Step 6 exe `--version` smoke test + if anomaly, temporarily fall back to `paths.package_root()` and note it in the commit |
| Textual has unknown preprocessing of the `CSS` attribute (e.g. dedent) causing format differences | Low (8.2.8 source confirms string passes through directly to Stylesheet) | the tcss file itself uses canonical de-indented content, unrelated to parsing; pilot smoke test as backstop |
| wheel missing tcss (file placed in wrong repo root, etc.) | Low | Step 6 zip assertion is a hard check |
| Concurrent session in worktree misuses main repo venv causing install location drift | Medium (process-related) | Step 0 forces worktree-independent venv; pack.ps1 carries its own same-item defense |



Rollback: a single commit of pure relocation, `git revert` fully reverts; `app.tcss` is a new file with no shared state.



## 8. Pre-Delivery Self-Check (This Plan)



> **2026-09-28 reconciliation**: Steps 1–5 of this plan's code side have all landed (see §9), status changed from "pending execution" to "executed".



- [x] Step granularity executable: each step has input/operation/acceptance, commands can be copied and run directly

- [x] Architecture compliant: does not break dependency direction, R2/R6/R8/R9; layering responsibility and precedents (manual.py, spec datas) aligned

- [x] Four qualities covered: robustness (fail-fast + smoke), maintainability (isomorphic precedent, single load point),

      performance (one-time millisecond at startup), extensibility (CSS_PATH smooth upgrade)

- [x] Diagrams: resource resolution diagram for both run modes + packaging chain diagram (Mermaid)

- [x] No omissions: three run modes, two packaging channels, test/gate/commit/rollback all covered



---



## 9. Implementation Status (2026-09-28 doc-code reconciliation)



This document originally noted "Status: pending execution", inconsistent with the current code. Verified evidence is below (all obtained within worktree `yate-enh-docs-update`):



| Plan item | Status |
|---|---|
| Step 1 `yate/resources/app.tcss` | ✅ Exists. Contains 10 R9 frozen id rules (`#bottom-dock` `#bottom` `#terminal-dock` `#body` `#sidebar` `#sidebar-head` `#explorer` `#editor-col` `#tabbar` `#breadcrumbs`), plus 1 later-added `Widget { scrollbar-size-vertical: 1; }` (global thin scrollbar, issue IKINF3); the file header comment declares "selector ids are frozen by R9" |
| Step 2 `yate/app.py` | ✅ Inline CSS literal removed; module-level `_load_app_css()` (`app.py:43-59`, `from importlib.resources import files` + `RuntimeError` on failure), class body `CSS = _load_app_css()` (`app.py:118`). `yate/app.py` no longer contains a CSS literal |
| Step 3 `tests/test_app_css.py` | ✅ Exists, two cases `test_app_tcss_resource_exists_and_is_nonempty` / `test_yateapp_css_matches_bundled_tcss` consistent with plan; `python -m pytest tests/test_app_css.py --collect-only` → `2 tests collected` |
| Step 4 `pyproject.toml` comment | ✅ `[tool.hatch.build.targets.wheel]` comment already lists `resources/app.tcss` (`pyproject.toml:113`), zero configuration key changes |
| Step 5 full gate checks | ✅ `python -m pyright yate/ tests/ tools/` → `0 errors, 0 warnings, 0 informations`; `python -m pytest tests/ -q` → exit 0 (1354 collected, architecture guard 20 passed) |



Unverified items (beyond this doc reconciliation scope, require separate runs): Step 6 packaging verification (wheel zip assertion, `pack/pack.ps1` smoke test)

and Step 7 commit / issue reference; this section draws no conclusions on either.



**Deviation from plan**: `app.tcss` now contains 11 rules (10 id + 1 `Widget`), one more than the plan's described

"10 pure id rules" — an extra later-added global scrollbar rule; the conclusion "contains no `$theme` variables" still holds.
