# Theme Layer Debt Refactor Plan: Decoupling config from editor_view.theme (N30)



> **Implementation status**: ✅ Implemented —— 2026-10-05 full review: the document's self-description is consistent with the code artifacts.

> Source: [code-review-fix-nice-to-have-plan-c.md](../code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md) **N30（✅）**

> "L0 config lazily imports L2 `editor_view.theme` (layering debt)", with the decision recorded as

> "Do a refactor next time: choose between sinking it down / injecting a callback + registering an architecture rule".

> Branch: `issues/refine-arch` (worktree `<worktree>`, based on master `b599685`).

> **This directory is the sole plan source for this refactor**; the hard boundaries on the code side are simultaneously frozen in

> [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md),

> guarded by `tests/test_architecture.py`. Execution results are backfilled into the "Execution Record" of each Plan and §9 of this README.



---



## 1. Problem Definition and Current Evidence (measured 2026-09-26)



### 1.1 Violation Point



[yate/config.py](../../../yate/config.py) (L0 leaf) **lazily imports L2 component package** inside `load_config`:



```python

# config.py:173-175（现状）

# Imported lazily: the theme registry lives in the UI package, and the

# config loader must not pull the whole widget stack at import time.

from yate.editor_view import theme as themes

```



Two upstream usages:



| Location | Purpose | Description |
|---|---|---|
| `config.py:181` | `namespace["register_theme"] = themes.register_theme` | Injected into every yaterc execution namespace, allowing users' rc to register custom themes |
| `config.py:204` | `themes.load_theme_paths(config.theme_dirs, config.errors)` | After rc loading, loads the theme files declared by `theme_dirs`, must happen before the app applies `theme = "<custom>"` |



### 1.2 Why It Is Debt



1. **Dependency-direction violation**: L0 is a leaf layer; the architecture rule requires "do not import upper layers". config is the single L0→L2 edge in the whole repo, and because it is written as an in-function lazy import, the existing architecture test (`UI_FREE_FILES` only covers `session.py` / `registries.py`) **cannot detect it**.

2. **Limited testability/reusability**: any tool that wants to use `yate.config` independently (headless validator, future CLI subcommands) will, once it goes through `load_config`, also pull in `textual.color` / `textual.theme` / `rich` / `editor_syntax.tokens`.

3. **Freezing cost**: it cannot enter the `UI_FREE_FILES` guard, meaning the architecture test has zero defense on this file — any future upward import could silently creep in.



### 1.3 Current Dependency Graph



The theme module contains four responsibilities: **Theme model + built-in palettes** (depends on `editor_syntax.tokens.SYNTAX_KINDS`, L0, legal), **registry** (`THEMES` / `active` / `set_theme` / `register_theme` / `available`), **Textual bridge** (`to_textual_theme` / `validate_theme`, depends on `textual.color` / `textual.theme`), **theme file loading** (`load_theme_file` / `load_theme_paths`) and **unrelated cell geometry utilities**.



```mermaid

flowchart TB

    subgraph L4["L4 外壳"]

        CLI["cli.py"]

        APP["app.py"]

    end

    subgraph L3["L3 调度"]

        ED["editor.py"]

        DIAG["diagnostics.py（惰性）"]

        COMP["completion.py（R11 冻结）"]

        PCOMP["prompt_completion.py（R11 冻结）"]

    end

    subgraph L2["L2 组件"]

        THEME["editor_view/theme.py<br/>模型+注册表+校验+Textual桥+文件加载"]

        WIDGETS["editor_view/* widgets"]

    end

    subgraph L0["L0 叶子"]

        CONFIG["config.py"]

        SYN["editor_syntax/tokens.py"]

    end

    CLI -->|"load_theme_paths<br/>默认目录与 --theme-dir"| THEME

    APP --> THEME

    ED --> THEME

    DIAG --> THEME

    COMP --> THEME

    PCOMP --> THEME

    WIDGETS --> THEME

    THEME --> SYN

    CONFIG -.->|"N30 层级债：惰性 import 违反方向"| THEME

```



---



## 2. Option Comparison and Decision



### 2.1 Candidate Options



| | **Option A: Inject callback (recommended)** | **Option B: Sink theme registry down to leaf** |
|---|---|---|
| Approach | `load_config` adds two keyword-only `Callable` parameters, supplied by L4 `cli.py` with `theme.register_theme` / `theme.load_theme_paths`; config.py removes the import of editor_view | Move the Theme model / registry / file loading into a new leaf module; `editor_view.theme` keeps the Textual bridge |
| config-side changes | Single-file signature + 2 call sites | New module + large-scale import path migration |
| Behavior preservation | **Byte-for-byte unchanged** (the callback is the original function, call site and order unchanged) | Validation semantics must migrate or change timing (see 2.2), **inevitable behavior drift** |
| rc author API | `yate.editor_view.theme` path unchanged, yaterc.example / docs zero change | Public import path changes or needs compatibility re-export (violates repo "no compatibility layer" convention) |
| Blast radius | cli.py 1 place + ~3–5 test call sites | R11 freeze list, `from . import theme` inside editor_view, architecture test whitelist, all docs |
| Architecture guard | `config.py` added to `UI_FREE_FILES` (**directly forbidden**, stricter than R11 whitelist) | Still needs to register freeze (new leaf must not import textual rule) + original R11 unchanged |



### 2.2 Reasons for Rejecting Option B (key evidence)



1. **Textual coupling cannot be cleanly sunk**: `register_theme` → `validate_theme` uses `TextualColor.parse` for color legality + opacity validation (theme.py:465-531). The text protocol covers hex / `rgb()` / `hsl()` / named colors; re-implementing it in the leaf layer = betting against Textual's version drift (P2 N14 just paid tuition for exactly this).

2. **Validation timing drift**: if validation stays in the L2 bridge, errors during rc loading (recorded one-by-one in `config.errors`) degrade to app-startup fallback `to_textual_theme` reverting to mocha (app.py:116-123), worsening the diagnostic experience.

3. **If leaf layer imports textual**: the dependency direction is fixed on paper, but the UI toolkit is still dragged into L0 — the layering contract "leaf = pure logic" becomes nominal, and no real coupling is eliminated.

4. **`architecture-boundaries.md` R8**: pass concrete objects for shared state; config and theme are inherently a 1:1 "config loader → register function" relationship, and per rule §三.2 a `Callable` suffices — no need to move modules.



### 2.3 Decision



**Choose Option A (inject callback)**, verified point-by-point against the architecture rules:



| Rule | Compliance |
|---|---|
| R2 (no new Protocol) | ✅ Pass concrete functions, no protocol class built |
| R4 (UI-free modules must not import editor_view) | ✅ config.py fully zeroed out, and brought under the guard |
| R8 (1:1 callback uses `Callable` alias / `*Ui` record) | ✅ `type` alias + keyword-only parameter |
| §三.6 (use functions instead of building classes when possible) | ✅ No hooks class built, two bare parameters |
| R11 (completion/prompt_completion frozen) | ✅ Untouched, theme stays in L2 |
| R6 (no TYPE_CHECKING) | ✅ No cross-layer type reference needed (theme object is opaque to config) |



Four-attribute self-assessment: **Robustness** (when hooks are absent, `register_theme` in rc raising NameError still goes through the existing per-file error record, no crash); **Maintainability** (L0→L2 edge zeroed and intercepted by architecture test against regression); **Performance** (config module can be imported independently, headless scenarios no longer drag in the UI stack; production process weight unchanged); **Extensibility** (the callback parameter is the standard seam for injecting rc assistant capabilities in the future, introducing no global registration point).



### 2.4 Target Architecture



```mermaid

flowchart TB

    subgraph L4["L4 外壳"]

        CLI["cli.py"]

    end

    subgraph L0["L0 叶子"]

        CONFIG["config.py<br/>零 UI import，受 UI_FREE_FILES 守卫"]

        SYN["editor_syntax/tokens.py"]

    end

    subgraph L2["L2 组件"]

        THEME["editor_view/theme.py<br/>注册表/校验/Textual桥/文件加载（原地不动）"]

    end

    CLI -->|"load_theme_paths（默认目录 / --theme-dir）"| THEME

    THEME --> SYN

    CLI ==>|"构造期注入 Callable：<br/>register_theme / load_theme_paths"| CONFIG

    CONFIG -.->|"已消除：不再 import"| THEME

    linkStyle 3 stroke:#c00,stroke-width:2px,stroke-dasharray: 4 4

```



### 2.5 Target Startup Sequence



```mermaid

sequenceDiagram

    participant C as cli.py（L4）

    participant T as editor_view.theme（L2）

    participant K as config.load_config（L0）

    participant R as yaterc（用户代码）

    C->>T: load_theme_paths(cwd/themes, ~/.yate/themes)

    C->>K: load_config(rc_paths, register_theme=T.register_theme,<br/>load_theme_paths=T.load_theme_paths)

    loop 每个 rc 文件

        K->>R: exec(source, namespace)

        R->>T: register_theme(theme)（经注入回调，语义不变）

    end

    K->>T: load_theme_paths(config.theme_dirs, errors)（经注入回调，位置不变）

    K-->>C: YateConfig

    C->>T: load_theme_paths(--theme-dir 展开后)

    Note over C,T: 之后照旧：tracing.configure → 启动 app → set_theme / to_textual_theme

```



---



## 3. Interface Design (Option A Implementation Form)



### 3.1 config.py New Signature



```python

from collections.abc import Callable



#: Callback injected as ``register_theme`` into every yaterc namespace.  The

#: theme object travels opaquely: L0 config must not know the Theme type

#: (that import is exactly the N30 layering debt), hence ``Any`` here.

type ThemeRegistrar = Callable[[Any], None]



#: Callback loading one batch of rc-declared theme files/directories; same

#: contract as :func:`editor_view.theme.load_theme_paths` (problems are

#: appended to *errors*, never raised).

type ThemeDirLoader = Callable[[list[Path], list[str]], None]





def load_config(

    paths: list[Path],

    *,

    register_theme: ThemeRegistrar | None = None,

    load_theme_paths: ThemeDirLoader | None = None,

) -> YateConfig:

```



(`Any` carries a reason annotation per coding style §3.3; the `type` statement is the PEP 695 standard form for new code.)



### 3.2 Behavior Contract



| Scenario | Injected callback (production / theme-related tests) | Default `None` (headless / general tests) |
|---|---|---|
| rc calls `register_theme(...)` | Original semantics: register into process-level registry; illegal theme ValueError recorded in `config.errors` | Name not in namespace → NameError recorded in `config.errors`, **remaining rc continues executing** (reuses existing per-file fault tolerance) |
| rc declares `theme_dirs` | Original semantics: loaded at the original position before `load_config` returns, errors appended to `config.errors` | `config.theme_dirs` still extracted normally, **not loaded** (loading is the injector's responsibility, declared in docstring) |
| Load order | default dir → rc theme_dirs → `--theme-dir`, byte-for-byte identical to current | — |



### 3.3 cli.py Call Site (sole production caller)



```python

config = load_config(

    rc_paths,

    register_theme=theme_mod.register_theme,

    load_theme_paths=theme_mod.load_theme_paths,

)

```



### 3.4 Exclusive File Domain (SP1)



| File | Nature of change |
|---|---|
| `yate/config.py` | Add 2 `type` aliases, signature, remove lazy import and direct calls, update docstring (module header "one injected helper" wording changed in sync) |
| `yate/cli.py` | Only one call site at line 264 |
| `tests/test_config.py` | `_load` helper gains optional pass-through; cases depending on injection name / theme_dirs loading pass real callbacks (see [Plan SP1](theme-layer-refactor-decouple-plan-b.md) §4 audit-fix table) |
| `tests/test_app_textual.py`, `tests/test_diagnostics.py` | Only review their respective `load_config(` call sites (1026 / 32 / 34 / 256); supply callback if theme-related |
| `tests/test_architecture.py` | **SP2** domain, not touched by SP1 |



---



## 4. Step Overview and Dependencies



```mermaid

flowchart LR

    SP0["SP0 环境/基线<br/>S0.1 → S0.2"] --> SP1["SP1 解耦+测试<br/>S1.1 → … → S1.9（串行）"]

    SP1 --> SP2["SP2 守卫+文档<br/>S2.1 → S2.2 → S2.3；<br/>S2.4/S2.5/S2.6 可并行"]

    SP2 --> SP3["SP3 门禁+回填+提交<br/>S3.1 → S3.2 → S3.3"]

```



- Serial main line SP0 → SP1 → SP2 → SP3, with hard dependencies between stages: the architecture guard must come after decoupling; doc backfill must cite measured numbers; commit must come after the full gate.

- Parallelizable points: S2.4 / S2.5 / S2.6 are three pure-doc items with no mutual dependency, can run in parallel (including subagent parallelism, file domains mutually exclusive); the gate and commit are consolidated by the main agent.



## 5. Plan Index (execute in order, run the gate at the end of each Plan)



| # | Document | Content | Status |
|---|---|---|---|
| SP0 | [theme-layer-refactor-baseline-plan-a.md](theme-layer-refactor-baseline-plan-a.md) | **Environment prep**: worktree venv + four baseline gate records | ✅ |
| SP1 | [theme-layer-refactor-decouple-plan-b.md](theme-layer-refactor-decouple-plan-b.md) | **config decoupling**: alias + signature + implementation + cli injection + call-site audit + existing-fix + 2 new cases (with test checklist §4) | ✅ |
| SP2 | [theme-layer-refactor-guard-docs-plan-c.md](theme-layer-refactor-guard-docs-plan-c.md) | **Architecture guard**: `UI_FREE_FILES` expansion + negative verification + four rule/ledger doc backfills | ✅ |
| SP3 | [theme-layer-refactor-gate-commit-plan-d.md](theme-layer-refactor-gate-commit-plan-d.md) | **Wrap-up**: full gate two rounds + calibration-record backfill + commit | ✅ |



## 6. Gate Commands (Windows PowerShell, run from worktree root)



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m tools.smoke_test run --fail-only

```



Unified threshold same as P0/P2: **pyright zero diagnostics repo-wide, pytest all green (run two rounds at wrap-up to guard against timing flakiness), smoke all green**.



## 7. Risks and Rollback



| Risk | Mitigation |
|---|---|
| Missed test call site → hooks=None silently skips theme loading, assertion fails or falsely green | S1.5 full-repo `load_config\(` audit checklist verified point-by-point (audit table in [Plan SP1](theme-layer-refactor-decouple-plan-b.md) §4) |
| Future caller forgets to pass hook, `register_theme` ineffective | Failure signal is non-silent (NameError recorded in `config.errors`); S1.8 new guard case anchors this semantics; docstring declares explicitly |
| Load-order drift | Callback call kept at original position (before `_extract_options`); theme-related unit tests + smoke coverage |
| `Any` parameter introduces type weakening | Only one place, `ThemeRegistrar`, with reason annotation; pyright strict repo-wide gate as backstop |
| Rollback | Two independent commits revert cleanly; no data / format / API migration, rc users zero awareness |



**Explicit non-goals**: N8 (kitty CSI-u, handled under `issues/keybinding-fix-wt`); moving cell geometry utilities out of theme.py (pure cohesion optimization, R11 freeze surface unchanged, YAGNI); any moving of `editor_view/theme.py` module contents.



## 8. Pre-Delivery Self-Check List



- [x] L0 has no `yate.editor_view` import (`UI_FREE_FILES` guard + negative verification pass)
- [x] No new `Protocol` / `TYPE_CHECKING` / `*Host` / `*Ops` naming
- [x] pyright 0 diagnostics repo-wide, pytest all green (two rounds), smoke all green
- [x] architecture-boundaries.md / app-layering README / P2 ledger / review.md four docs consistent
- [x] Behavior contract byte-for-byte unchanged (load order, error messages, rc API zero change)



## 9. Calibration Record (backfill area)



- 2026-09-26 plan refinement: SP0–SP3 split into **19 executable steps** (S0.1–S3.3, within each Plan file), froze 2 new tests and the 5-row existing audit-fix table ([Plan SP1](theme-layer-refactor-decouple-plan-b.md) §4), added the step dependency graph (§4) and parallel-point notes.

- Reference baseline (same-code-state main workspace measured 2026-09-26, SP0 must be re-measured in worktree as authoritative): pyright repo-wide 0 errors; pytest full 1231 collected / 7 skipped / exit 0; smoke 88/88 scenarios · 917/917 checks · exit 0.

- 2026-09-26 **implementation complete** (all 19 steps walked, per-Plan execution records in each file):
  - **SP0**: worktree venv (`.[dev,ts]`——`ts` is required by fact for the pyright/test baseline, deviation recorded); baseline: architecture 13 passed · pyright 0/0/0 · pytest 1216+7 skipped exit 0 · smoke 88/88 · 917/917.
  - **SP1**: config.py zeroed `editor_view` import (PEP 695 alias + keyword-only callback), cli.py:266 injection; 38 call sites audited — 8 passed real callbacks, the rest N/A (including the planned-and-estimated test_cli.py one line, re-judged N/A upon verification); added 2 headless contract cases. Specialized gate: test_config 73 passed, pyright 0, full 1218+7 exit 0. Commit `bd1c2cf`.
  - **SP2**: `UI_FREE_FILES` absorbs config.py; **negative verification** — temporarily re-adding the import made `test_keymaps_services_and_models_stay_ui_free` FAILED (assertion precisely points to (config.py, 'yate.editor_view')), 13 passed after revert; four-doc backfill (rules R4/§四/§六, app-layering README §11, P2 ledger, review.md). Commit `066ae12`.
  - **SP3**: full gate two rounds 1218+7 skipped exit 0 (183.72s / 173.45s, zero flakiness) + pyright 0/0/0 + smoke 88/88 · 917/917 exit 0; diff vs baseline only collected +2, as expected.
  - **Deviations**: ① dependency group needs `.[dev,ts]` — **fixed (same day)**: `dev` extras merged into the full `ts` group (pyproject notes "keep in sync"), bare `.[dev]` install satisfies the pyright repo-wide gate, verified by reinstall + pyright 0/0/0; ② pytest gate unified as `-o addopts= -q` (addopts stacking swallowed the summary line); ③ the planned two commits changed per user instruction to commit at each SP end (content and file domain unchanged).
