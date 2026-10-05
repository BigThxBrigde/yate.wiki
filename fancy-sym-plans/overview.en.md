# fancy_sym Sub-Plan Overview (v6)



> **Implementation Status**: ✅ Implemented —— 2026-10-05 full verification: documentation self-statements are consistent with code artifacts.

  plan_B `c019f22` → plan_C `5937ce4` → plan_D `6766bed` →

  plan_E `43a5c88` → plan_F (backfill commit); for measured gates and deviations see

  [Main Plan §8](../fancy-sym-plan.md).



Main Plan (feasibility/architecture/copyright/risk): [../fancy-sym-plan.md](../fancy-sym-plan.md).

This folder splits its implementation steps into 6 independent, executable sub-plans, each containing inputs, changed files, acceptance commands, and workload.



## Pre-Execution Preparation (one-time)



```powershell

# worktree root execution; interpreter always .venv\Scripts\python.exe

.venv\Scripts\python.exe -m pip install -e ".[dev,ts]"

.venv\Scripts\python.exe -m pytest tests/ -q   # baseline all-green

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/   # zero diagnostics

```



## Sub-Plan List and Dependencies



```mermaid

flowchart LR

    A["plan_A sprite package(large)<br/>yate/editor_sprites"] --> B["plan_B tools.pack rosters<br/>(depends on A's product bitmaps)"]

    C["plan_C screen_saver config(small)"] --> D["plan_D Screen+actions+wiring(medium)"]

    A --> D

    B --> E["plan_E docs"]

    C --> E

    D --> E

    E --> F["plan_F gate+cleanup+commit"]

```



| Sub-Plan | Content | Main Deliverables | Workload | Dependencies |

|---|---|---|---|---|

| [plan_A](fancy-sym-sprites-plan-a.md) | L0 sprite package: half-cell block rendering pure functions, registry + shuffle, 27 character bitmaps | `yate/editor_sprites/*` + tests | Large | None |

| [plan_B](fancy-sym-rosters-tool-plan-b.md) | `python -m tools.pack rosters` preview generator; temporary preview directory decommissioned | `tools/pack/rosters.py` | Small | A |

| [plan_C](fancy-sym-config-plan-c.md) | yaterc `screen_saver` dict config (enable/interval/switch/characters) | `yate/config.py` + tests | Small | None |

| [plan_D](fancy-sym-screen-plan-d.md) | L2 ScreensaverScreen + L3 actions/keybindings + L4 idle wiring | `editor_view/screensaver.py` etc. + tests | Medium | A, C |

| [plan_E](fancy-sym-docs-plan-e.md) | yaterc docs / README / CHANGELOG (including "Inspired by" attribution) | documentation quartet | Small | A–D |

| [plan_F](fancy-sym-final-plan-f.md) | full gate + main plan backfill + temporary file cleanup verification + commit | commit series | Small | A–E |



A and C can run in parallel; D proceeds only after B/C complete; execute E and F sequentially.



## Global Conventions



- Architecture boundaries follow `architecture-boundaries.md`: L0 has no Textual, no new Protocol/`TYPE_CHECKING`/`Any`; logging via tracing (R12); **R13 (newly added in master merge) components self-manage theme** — new components self-manage coloring via DEFAULT_CSS theme variables, L3/L4 must not touch widget `.styles.*`; commit messages use English conventional style.

- Baseline (after 2026-09-27 master merge): HEAD=`19a5c1c`, 20 architecture guard test cases (including T1/T2); review conclusions see Main Plan §0.

- Character bitmap data source: planning-phase design draft `.trae/documents/fancy_sym_preview/make_roster_preview.py` (27 ASCII bitmaps + palette; this directory is deleted entirely after plan_B lands).

- After each sub-plan completes, run its own acceptance command; after all complete, proceed to plan_F for unified gate.



## Character Preview Image



![](roster.svg)
