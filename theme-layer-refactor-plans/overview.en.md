# Theme Layer Debt Refactoring Plan: Decoupling config from editor_view.theme (N30)

> Status: **SP0–SP3 all complete (✅, implemented and backfilled 2026-09-26)**.
> Source: [code-review-fix-nice-to-have-plan-c.md](../code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md) **N30 (✅)**
> 「L0 config lazily imports L2 `editor_view.theme` (layering debt)」, decision recorded as
> 「next time do a refactoring plan: sink it / inject callbacks, pick one + register an architecture rule」.
> Branch: `issues/refine-arch` (worktree `D:\Programming\yate-refine-arch`, based on master `b599685`).
> **This directory is the sole planning source for this refactoring**; the hard boundaries on the code
> side are simultaneously codified in
> [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md),
> guarded by `tests/test_architecture.py`. Execution results are backfilled into each Plan's
> 「Execution Record」 and this README's §9.

---

## 1. Problem Definition and Current-State Evidence (measured 2026-09-26)

### 1.1 Violation Site

[yate/config.py](../../../yate/config.py) (an L0 leaf) **lazily imports the L2 component package**
inside `load_config`:

```python
# config.py:173-175（current state）
# Imported lazily: the theme registry lives in the UI package, and the
# config loader must not pull the whole widget stack at import time.
from yate.editor_view import theme as themes
```

Two upward usages:

| Location | Usage | Notes |
|---|---|---|
| `config.py:181` | `namespace["register_theme"] = themes.register_theme` | Injected into every yaterc execution namespace so user rc files can register custom themes |
| `config.py:204` | `themes.load_theme_paths(config.theme_dirs, config.errors)` | After rc loading, loads the theme files declared by `theme_dirs`; must happen before the app applies `theme = "<custom>"` |

### 1.2 Why It Is Debt

1. **Dependency direction violation**: L0 is the leaf layer, and the architecture rule requires
   「no importing upper layers」. config is the only L0→L2 edge in the repo, and because it is written
   as a lazy in-function import, the existing architecture test (`UI_FREE_FILES` only covers
   `session.py` / `registries.py`) **cannot detect it**.
2. **Constrained testability/reusability**: any tool that wants to use `yate.config` standalone
   (a headless validator, a future CLI subcommand) will, as soon as it calls `load_config`,
   transitively pull in `textual.color` / `textual.theme` / `rich` / `editor_syntax.tokens`.
3. **Freeze cost**: it cannot enter the `UI_FREE_FILES` guard, meaning the architecture test is
   completely unprotected for this file — any future upward import could slip in silently.

### 1.3 Current Dependency Graph

The theme module contains four responsibilities: **Theme model + built-in palettes** (depends on
`editor_syntax.tokens.SYNTAX_KINDS`, L0, legal), **the registry** (`THEMES` / `active` / `set_theme` /
`register_theme` / `available`), **the Textual bridge** (`to_textual_theme` / `validate_theme`,
depends on `textual.color` / `textual.theme`), **theme file loading** (`load_theme_file` /
`load_theme_paths`), and **unrelated cell geometry utilities**.

```mermaid
flowchart TB
    subgraph L4["L4 shell"]
        CLI["cli.py"]
        APP["app.py"]
    end
    subgraph L3["L3 dispatch"]
        ED["editor.py"]
        DIAG["diagnostics.py（lazy）"]
        COMP["completion.py（R11 frozen）"]
        PCOMP["prompt_completion.py（R11 frozen）"]
    end
    subgraph L2["L2 components"]
        THEME["editor_view/theme.py<br/>model+registry+validation+Textual bridge+file loading"]
        WIDGETS["editor_view/* widgets"]
    end
    subgraph L0["L0 leaves"]
        CONFIG["config.py"]
        SYN["editor_syntax/tokens.py"]
    end
    CLI -->|"load_theme_paths<br/>default dirs and --theme-dir"| THEME
    APP --> THEME
    ED --> THEME
    DIAG --> THEME
    COMP --> THEME
    PCOMP --> THEME
    WIDGETS --> THEME
    THEME --> SYN
    CONFIG -.->|"N30 layering debt: lazy import violates direction"| THEME
```

---

## 2. Option Comparison and Decision

### 2.1 Candidate Options

| | **Option A: Inject callbacks (recommended)** | **Option B: Sink the theme registry to a leaf** |
|---|---|---|
| Approach | `load_config` gains two keyword-only `Callable` parameters, supplied by L4 `cli.py` as `theme.register_theme` / `theme.load_theme_paths`; config.py drops its editor_view import | Move the Theme model / registry / file loading to a new leaf module; `editor_view.theme` keeps only the Textual bridge |
| config-side change | Single-file signature + 2 call-site lines | New module + large-scale import path migration |
| Behavior preservation | **Byte-for-byte identical** (callbacks are the original functions; call sites and order untouched) | Validation semantics must move with it or re-time (see 2.2); **behavior drift is inevitable** |
| rc author API | `yate.editor_view.theme` path unchanged; yaterc.example / docs zero changes | Public import paths change or require compatibility re-exports (violates the repo's 「no compatibility layers」 convention) |
| Blast radius | 1 site in cli.py + ~3–5 test call sites | R11 freeze list, `from . import theme` inside editor_view, architecture test whitelist, all documentation |
| Architecture guard | `config.py` added to `UI_FREE_FILES` (**outright ban**, stricter than the R11 whitelist) | Still requires a freeze registration (rule that the new leaf must not import textual) + original R11 untouched |

### 2.2 Rejection Rationale for Option B (Key Evidence)

1. **Textual coupling cannot sink cleanly**: `register_theme` → `validate_theme` uses
   `TextualColor.parse` for color validity + opacity validation (theme.py:465-531). The text protocol
   covers hex / `rgb()` / `hsl()` / named colors; reimplementing it in the leaf layer = betting on
   drift against the Textual version (P2 N14 just paid tuition for exactly this).
2. **Validation timing drift**: if validation stays in the L2 bridge, errors reported during rc
   loading (recorded item-by-item in `config.errors`) degrade to a fallback-to-mocha in
   `to_textual_theme` at app startup (app.py:116-123), worsening the diagnostic experience.
3. **If the leaf imports textual**: the dependency direction is corrected on paper, but the UI toolkit
   is still dragged into L0; the 「leaves = pure logic」 layering contract becomes an empty shell,
   and no real coupling is eliminated.
4. **`architecture-boundaries.md` R8**: shared state passes concrete objects; config and theme are
   inherently a 1:1 「config loader → registration function」 relationship, so rule §三.2 suffices
   with a `Callable` — no need to move modules.

### 2.3 Decision

**Option A (inject callbacks)** chosen, with rationale verified clause-by-clause against the
architecture rules:

| Rule | Compliance |
|---|---|
| R2 (no new Protocols) | ✅ pass concrete functions, no protocol classes |
| R4 (UI-free modules must not import editor_view) | ✅ config.py goes to zero and is covered by the guard |
| R8 (1:1 callbacks use `Callable` aliases / `*Ui` records) | ✅ `type` aliases + keyword-only parameters |
| §三.6 (prefer functions over classes) | ✅ no hooks class, two bare parameters |
| R11 (completion/prompt_completion frozen) | ✅ untouched; theme stays in L2 |
| R6 (no TYPE_CHECKING) | ✅ no cross-layer type reference needed (the theme object is opaque to config) |

Four-trait self-assessment: **robustness** (when hooks default to None, a `register_theme` NameError
inside rc still goes through the existing per-file error recording without crashing);
**maintainability** (the L0→L2 edge drops to zero and regressions are caught by the architecture test);
**performance** (the config module can be imported standalone; headless scenarios no longer drag in
the UI stack; production process weight unchanged); **extensibility** (callback parameters are the
standard seam for injecting future rc-helper capabilities, without introducing a global registry point).

### 2.4 Target Architecture

```mermaid
flowchart TB
    subgraph L4["L4 shell"]
        CLI["cli.py"]
    end
    subgraph L0["L0 leaves"]
        CONFIG["config.py<br/>zero UI imports, guarded by UI_FREE_FILES"]
        SYN["editor_syntax/tokens.py"]
    end
    subgraph L2["L2 components"]
        THEME["editor_view/theme.py<br/>registry/validation/Textual bridge/file loading（stays in place）"]
    end
    CLI -->|"load_theme_paths（default dirs / --theme-dir）"| THEME
    THEME --> SYN
    CLI ==>|"constructor-time injected Callables：<br/>register_theme / load_theme_paths"| CONFIG
    CONFIG -.->|"eliminated: no longer imports"| THEME
    linkStyle 3 stroke:#c00,stroke-width:2px,stroke-dasharray: 4 4
```

### 2.5 Target Startup Sequence

```mermaid
sequenceDiagram
    participant C as cli.py（L4）
    participant T as editor_view.theme（L2）
    participant K as config.load_config（L0）
    participant R as yaterc（user code）
    C->>T: load_theme_paths(cwd/themes, ~/.yate/themes)
    C->>K: load_config(rc_paths, register_theme=T.register_theme,<br/>load_theme_paths=T.load_theme_paths)
    loop for each rc file
        K->>R: exec(source, namespace)
        R->>T: register_theme(theme)（via injected callback, semantics unchanged）
    end
    K->>T: load_theme_paths(config.theme_dirs, errors)（via injected callback, same position）
    K-->>C: YateConfig
    C->>T: load_theme_paths（after --theme-dir expansion）
    Note over C,T: afterwards as before: tracing.configure → start app → set_theme / to_textual_theme
```

---

## 3. Interface Design (Option A Landing Shape)

### 3.1 New config.py Signature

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

(`Any` follows the coding style §3.3 with a rationale comment; the `type` statement is the PEP 695
standard form for new code.)

### 3.2 Behavior Contract

| Scenario | Injected callbacks (production / theme-related tests) | Default `None` (headless / general tests) |
|---|---|---|
| rc calls `register_theme(...)` | Original semantics: registered into the process-level registry; invalid themes raise ValueError recorded into `config.errors` | Namespace lacks the name → NameError recorded into `config.errors`, **remaining rc files keep executing** (reusing the existing per-file fault tolerance) |
| rc declares `theme_dirs` | Original semantics: loaded at the original position before `load_config` returns, errors appended to `config.errors` | `config.theme_dirs` extracted as usual, **not loaded** (loading is the injector's responsibility, declared in the docstring) |
| Loading order | Default dirs → rc theme_dirs → `--theme-dir`, byte-for-byte identical to the current state | — |

### 3.3 cli.py Call Site (Sole Production Caller)

```python
config = load_config(
    rc_paths,
    register_theme=theme_mod.register_theme,
    load_theme_paths=theme_mod.load_theme_paths,
)
```

### 3.4 Exclusive File Domain (SP1)

| File | Nature of Change |
|---|---|
| `yate/config.py` | Add 2 `type` aliases, signature, remove lazy import and direct calls, docstring update (module header's 「one injected helper」 wording updated in sync) |
| `yate/cli.py` | Only one call site at line 264 |
| `tests/test_config.py` | `_load` helper gains optional passthrough; cases depending on injected names / theme_dirs loading receive real callbacks (see [Plan SP1](theme-layer-refactor-decouple-plan-b.md) §4 audit patch table) |
| `tests/test_app_textual.py`, `tests/test_diagnostics.py` | Only re-check their own `load_config(` call sites (1026 / 32 / 34 / 256); add callbacks if theme-related |
| `tests/test_architecture.py` | **SP2** domain, untouched in SP1 |

---

## 4. Step Overview and Dependencies

```mermaid
flowchart LR
    SP0["SP0 environment/baseline<br/>S0.1 → S0.2"] --> SP1["SP1 decouple+tests<br/>S1.1 → … → S1.9（serial）"]
    SP1 --> SP2["SP2 guard+docs<br/>S2.1 → S2.2 → S2.3；<br/>S2.4/S2.5/S2.6 parallelizable"]
    SP2 --> SP3["SP3 gates+backfill+commit<br/>S3.1 → S3.2 → S3.3"]
```

- Serial main line SP0 → SP1 → SP2 → SP3, with hard dependencies between phases: the architecture
  guard must be layered on top of the decoupling; doc backfills must cite measured numbers;
  the commit must come after the full gates.
- Parallelizable points: S2.4 / S2.5 / S2.6 are three pure-doc steps with no mutual dependencies
  and can run in parallel (including sub-agent parallelism, with mutually exclusive file domains);
  gates and commit are handled solely by the main agent.

## 5. Plan Index (executed in order; run gates at the end of each Plan)

| # | Document | Content | Status |
|---|---|---|---|
| SP0 | [theme-layer-refactor-baseline-plan-a.md](theme-layer-refactor-baseline-plan-a.md) | **Environment prep**: worktree venv + four baseline gates archived | ✅ |
| SP1 | [theme-layer-refactor-decouple-plan-b.md](theme-layer-refactor-decouple-plan-b.md) | **config decoupling**: aliases + signature + implementation + cli injection + call-site audit + legacy patches + 2 new test cases (test list in §4) | ✅ |
| SP2 | [theme-layer-refactor-guard-docs-plan-c.md](theme-layer-refactor-guard-docs-plan-c.md) | **Architecture guard**: `UI_FREE_FILES` expansion + negative validation + backfill of four rule/ledger documents | ✅ |
| SP3 | [theme-layer-refactor-gate-commit-plan-d.md](theme-layer-refactor-gate-commit-plan-d.md) | **Wrap-up**: two rounds of full gates + calibration record backfill + commit | ✅ |

## 6. Gate Commands (Windows PowerShell, run from the worktree root)

```powershell
.venv\Scripts\python.exe -m pyright yate/ tests/ tools/
.venv\Scripts\python.exe -m pytest tests/ -q
.venv\Scripts\python.exe -m tools.smoke_test run --fail-only
```

The unified thresholds match P0/P2: **pyright repo-wide zero diagnostics, pytest all green
(two runs at wrap-up to guard against timing flakiness), smoke tests all green**.

## 7. Risks and Rollback

| Risk | Mitigation |
|---|---|
| Missed test call sites → hooks=None silently skips theme loading, assertion failures or false greens | S1.5 repo-wide `load_config\(` audit checklist checked point-by-point (audit table in [Plan SP1](theme-layer-refactor-decouple-plan-b.md) §4) |
| Future callers forget to pass hooks, `register_theme` stops working | Failure signal is non-silent (NameError recorded into `config.errors`); S1.8 new guard case anchors that semantics; docstring states it explicitly |
| Loading order drift | Callback calls stay at their original positions (before `_extract_options`); theme-related unit tests + smoke coverage |
| Type weakening introduced by the `Any` parameter | Only one site, `ThemeRegistrar`, with a rationale comment; pyright strict repo-wide gate as backstop |
| Rollback | Two independent commits can be reverted individually; no data / format / API migration, rc users unaffected |

**Explicit non-goals**: N8 (kitty CSI-u, handled under `issues/keybinding-fix-wt`); moving the cell
geometry utilities out of theme.py (pure cohesion optimization, R11 freeze surface unchanged, YAGNI);
any relocation of `editor_view/theme.py` module content.

## 8. Pre-Delivery Self-Check List

- [x] Zero `yate.editor_view` imports in L0 (`UI_FREE_FILES` guard + negative validation passed)
- [x] No new `Protocol` / `TYPE_CHECKING` / `*Host` / `*Ops` naming
- [x] pyright repo-wide 0 diagnostics, pytest all green (two rounds), smoke all green
- [x] architecture-boundaries.md / app-layering README / P2 ledger / review.md consistent across all four documents
- [x] Behavior contract byte-for-byte unchanged (loading order, error messages, rc API zero changes)

## 9. Calibration Records (Backfill Area)

- 2026-09-26 plan refinement: SP0–SP3 broken into **19 executable steps** (S0.1–S3.3, inside each
  Plan file), codifying 2 new tests and a 5-row legacy audit patch table
  ([Plan SP1](theme-layer-refactor-decouple-plan-b.md) §4),
  plus the step dependency graph (§4) and parallelizability notes.
- Reference baseline (same-code main workspace, measured 2026-09-26; SP0 must re-measure in the
  worktree as authoritative): pyright repo-wide 0 errors; pytest full run 1231 collected /
  7 skipped / exit 0; smoke 88/88 scenarios · 917/917 checks · exit 0.
- 2026-09-26 **implementation complete** (all 19 steps done; per-Plan execution records in each file):
  - **SP0**: worktree venv (`.[dev,ts]` — `ts` factually required by the pyright/test baseline,
    deviation recorded); baseline: architecture 13 passed · pyright 0/0/0 · pytest 1216+7 skipped
    exit 0 · smoke 88/88 · 917/917.
  - **SP1**: config.py drops `editor_view` imports to zero (PEP 695 aliases + keyword-only callbacks),
    injected at cli.py:266; 38 call sites audited — 8 received real callbacks, the rest N/A
    (including the test_cli.py line estimated in the plan, re-classified as N/A after verification);
    2 new headless contract cases added. Focused gates: test_config 73 passed, pyright 0,
    full run 1218+7 exit 0. Commit `bd1c2cf`.
  - **SP2**: `UI_FREE_FILES` absorbs config.py; **negative validation** — temporarily re-adding the
    import makes `test_keymaps_services_and_models_stay_ui_free` FAIL (assertion pinpointing
    (config.py, 'yate.editor_view')), 13 passed after restoration; four documents backfilled
    (rules R4/§四/§六, app-layering README §11, P2 ledger, review.md). Commit `066ae12`.
  - **SP3**: two rounds of full gates 1218+7 skipped exit 0 (183.72s / 173.45s, zero flakiness) +
    pyright 0/0/0 + smoke 88/88 · 917/917 exit 0; the only delta vs baseline is collected +2, as expected.
- **Deviations**: ① the dependency group needs `.[dev,ts]` — **fixed (same day)**: the `dev` extras
  merged into the full `ts` group (pyproject notes 「keep in sync」), so a bare `.[dev]` install now
  satisfies the pyright repo-wide gate; verified with reinstall + pyright 0/0/0; ② pytest gates
  unified as `-o addopts= -q` (addopts stacking swallowed the summary line); ③ the planned two commits
  changed per user instruction to commit at the end of each SP (content and file domains unchanged).
