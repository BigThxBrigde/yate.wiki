# fancy_sym Sub-plan Master Overview (v6)

- **Status: all sub-plans completed (2026-09-27)**: plan_A `cb94b48` →
  plan_B `c019f22` → plan_C `5937ce4` → plan_D `6766bed` →
  plan_E `43a5c88` → plan_F (backfill commit); for measured gates and deviations see
  [master plan §8](../fancy-sym-plan.md).

Master plan (feasibility / architecture / copyright / risks):
[../fancy-sym-plan.md](../fancy-sym-plan.md).
This folder splits its implementation steps into 6 independently executable sub-plans,
each containing inputs, files to change, acceptance commands, and workload.

## Pre-execution Setup (one-time)

```powershell
# run at the worktree root; the interpreter is always .venv\Scripts\python.exe
.venv\Scripts\python.exe -m pip install -e ".[dev,ts]"
.venv\Scripts\python.exe -m pytest tests/ -q   # baseline fully green
.venv\Scripts\python.exe -m pyright yate/ tests/ tools/   # zero diagnostics
```

## Sub-plan List and Dependencies

```mermaid
flowchart LR
    A["plan_A sprite pack (large)<br/>yate/editor_sprites"] --> B["plan_B tools.pack rosters<br/>(depends on A's product bitmaps)"]
    C["plan_C screen_saver config (small)"] --> D["plan_D Screen+actions+wiring (medium)"]
    A --> D
    B --> E["plan_E docs"]
    C --> E
    D --> E
    E --> F["plan_F gates+cleanup+commit"]
```

| Sub-plan | Content | Main deliverables | Workload | Depends on |
|---|---|---|---|---|
| [plan_A](fancy-sym-sprites-plan-a.md) | L0 sprite pack: half-cell block rendering pure functions, registry + shuffle, 27 character bitmaps | `yate/editor_sprites/*` + tests | Large | none |
| [plan_B](fancy-sym-rosters-tool-plan-b.md) | `python -m tools.pack rosters` preview generator; temporary preview directory retired | `tools/pack/rosters.py` | Small | A |
| [plan_C](fancy-sym-config-plan-c.md) | yaterc `screen_saver` dict config (enable/interval/switch/characters) | `yate/config.py` + tests | Small | none |
| [plan_D](fancy-sym-screen-plan-d.md) | L2 ScreensaverScreen + L3 actions/keybindings + L4 idle wiring | `editor_view/screensaver.py` etc. + tests | Medium | A, C |
| [plan_E](fancy-sym-docs-plan-e.md) | yaterc docs / README / CHANGELOG (including "Inspired by" attribution) | four doc deliverables | Small | A–D |
| [plan_F](fancy-sym-final-plan-f.md) | full gates + master plan backfill + temporary file cleanup verification + commit | commit series | Small | A–E |

A and C can run in parallel; D starts only after B/C are done; E and F run sequentially.

## Global Conventions

- Architecture boundaries follow `architecture-boundaries.md`: L0 has no Textual, no new
  Protocol/`TYPE_CHECKING`/`Any`; logging goes through tracing (R12); **R13 (added in the
  master merge) components hold their own theme** — new components use DEFAULT_CSS theme
  variables for self-held coloring, L3/L4 do not touch widget `.styles.*`; commit
  messages in English conventional style.
- Baseline (after the 2026-09-27 master merge): HEAD=`19a5c1c`, architecture guards
  20 cases (including T1/T2); for the re-verification conclusions see master plan §0.
- Character bitmap data source: the planning-stage design assets in `.trae/documents/fancy_sym_preview/
  make_roster_preview.py` (27 ASCII bitmaps + palette; after plan_B lands, that
  directory is deleted entirely).
- After each sub-plan is completed, run its own acceptance commands; only after all are
  done does plan_F's unified gate run.

## Character Preview Image

![](roster.svg)
