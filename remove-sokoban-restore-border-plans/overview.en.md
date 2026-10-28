# remove-sokoban-restore-border Master Plan

> Status: Approved (auto-approved during unattended hours, per the unattended clause of the master rules)

> Branch: `feat/games-pack` (worktree `../yate-games/`, i.e. `D:/Programming/yate-games`)

> Prepared by: main agent falls back to execute the plan-architect-designer script — spawn failed

> (`Model "qwen-3.7-plus" not found`, CodeBuddy session has no model override interface,

> `.codebuddy/agents/` is prohibited as a source per the "subagent source" clause of the master plan), truthfully marked "zero subagent output".

> Date: 2026-10-21

## I. Goals

1. Remove all code and design information for the sokoban game from the bundled game pack:

   the game itself, the sokoban-specific glyphs in the shared glyph table, dedicated tests and reference points, and all entries in the bilingual manual (results were unsatisfactory, the user decided to cut it).

2. Restore the outermost thin border from the previous design version: the `border: round $primary;` on `CanvasScreen .grid` in `yate/resources/canvas.tcss` (removed by commit `bbe88ae` "drop the canvas chrome"; the `CanvasScreen { overflow: hidden }` added in the same commit must be preserved, as the two are decoupled).

## II. Non-Goals

- Do not adjust the canvas size or drawing logic of other games such as pacman / snake;

- Do not manually edit the four changelog generation files (see §IV rejected option R1);

- Do not clean up unused glyphs introduced earlier than sokoban (e.g. `player = "☻"` — unless proven to be introduced by a sokoban commit, otherwise they belong to the existing shared vocabulary and are out of scope for this task);

- Do not modify the Python side `yate/editor_view/canvas_screen.py` (border restoration is pure CSS);

- Do not push (git push is prohibited within the closed loop).

## III. Sub-Plan Index and Execution Waves

| Sub-Plan | Exclusive Files | Wave |
|---|---|---|
| [plan-a Remove sokoban code and tests](remove-sokoban-restore-border-plan-a.md) | `yate/extensions/sokoban.lua` (delete), `yate/extensions/lib/engine_layout.lua`, `tests/test_lua_game_sokoban.py` (delete), `tests/test_lua_games_visual.py`, `tests/test_lua_games_app.py`, `tests/test_lua_engine.py` | wave-1 |
| [plan-b Remove sokoban design info (bilingual docs)](remove-sokoban-restore-border-plan-b.md) | `yate/docs/games.en.md`, `yate/docs/games.zh.md`, `yate/docs/extensions.en.md`, `yate/docs/extensions.zh.md` | wave-1 |
| [plan-c Restore the canvas thin border](remove-sokoban-restore-border-plan-c.md) | `yate/resources/canvas.tcss` | wave-1 |

**Wave table**: `wave-1: plan-a ∥ plan-b ∥ plan-c` (the three have non-overlapping files and can be verified independently) → `wave-2: closing gate (run by the main agent in person, see §VI).`

Execution note: `plan-executor` was not dispatched — the file-exclusivity clause in `subagent-workflow.md` prohibits members from modifying product source code (`yate/`), and almost the entire implementation surface of this task resides in `yate/`; the main agent personally executes the three sub-plans per the plan-executor script.

## IV. Alternative Options and Rejection Rationale

- **R1 Manual changelog edit**: Root `CHANGELOG.md` / `CHANGELOG.zh.md` and `yate/resources/changelog.*.md` are generated from git history by `python -m tools.changelog`, and their file headers declare "do not edit by hand". The sokoban history commits remain in the branch history, and this removal commit itself will become a new entry upon the next regeneration, keeping the history self-consistent.

  **Rejected**: Manual editing violates the generator contract, and it would be revived upon the next regeneration.

- **R2 Delete only the `box` family, keep the `light` glyph**: `git log -S` confirms that all four glyphs `light`/`box`/`box_on_goal`/`goal` were introduced by the sokoban commit `ceaaabb`, and no game currently uses them (verified via both the literal and `engine.glyph.*` scans).

  **Rejected**: Keeping them would leave dead design information, directly conflicting with "remove sokoban-related design information".

- **R3 Shrink the pacman/snake canvas incidentally while restoring the border**: pacman is an edge-to-edge 39x23 design (9ec3e48, later than the border removal); after restoring the border, the outer frame on the 80x24 terminal would be clipped before the grid. **Rejected**: This clipping semantics exactly matches the "previous design version" the user explicitly asked to restore (at that time snake already had its own 80x24 border); changing the size would be an unauthorized scope expansion.

- **R4 Split the implementation across parallel plan-executor members**: see §III execution note. **Rejected**: Members are prohibited from modifying `yate/` product source code; splitting would only work for tests/ and is strongly coupled with code deletion, and splitting would instead introduce ordering risk.

- **R5 Merge into a single commit**: The three sub-plans have independent verification surfaces (code tests / doc lint / canvas smoke). **Rejected**: Per commit discipline, each step's output is committed separately so that scopes remain individually traceable.

## V. Business Flow and Change Locations (Mermaid)

```mermaid

flowchart TD

    subgraph extensions["yate/extensions/（顶层 *.lua，加载器 glob 发现）"]

        GAMES["games.lua —— :game 派发器"]

        SNAKE["snake.lua"]

        PACMAN["pacman.lua"]

        SOKOBAN["sokoban.lua —— 本任务删除"]

        NETHACK["nethack.lua"]

        TETRIS["tetris.lua"]

    end

    LIB["lib/game_engine.lua + engine_layout.lua（共享，package.preload）"]

    ACTIONS["ActionRegistry：game-* 动作"]

    DISPATCH[":game 命令 → engine.dispatch → actions.run"]

    SCREEN["CanvasScreen（editor_view，L2）—— grid + status + hint"]

    CSS["yate/resources/canvas.tcss —— .grid 恢复 border: round $primary"]



    GAMES -->|"register_command"| DISPATCH

    SNAKE & PACMAN & SOKOBAN & NETHACK & TETRIS -->|"require"| LIB

    SNAKE & PACMAN & SOKOBAN & NETHACK & TETRIS -->|"engine.register"| ACTIONS

    DISPATCH -->|"actions.run(game-<name>)"| SCREEN

    CSS -.->|"DEFAULT_CSS = load_tcss"| SCREEN

    style SOKOBAN fill:#ffcdd2,stroke:#b71c1c

    style CSS fill:#c8e6c9,stroke:#1b5e20

```

After deleting `sokoban.lua`, the discovery chain requires zero changes: the loader discovers via top-level glob, and `engine.games()` dynamically enumerates based on registered `game-*` actions; neither needs modification.

## VI. Closing Gate (wave-2, run by the main agent in person, unified parallel scope)

```powershell

Set-Location D:/Programming/yate-games

.venv/Scripts/python.exe -m pyright yate/ tests/ tools/ pack/

.venv/Scripts/python.exe -m pytest tests/ -q -n auto

.venv/Scripts/python.exe -m pytest tests/test_architecture.py -q

.venv/Scripts/python.exe -m pytest tests/ --cov=yate --cov-branch -n auto

.venv/Scripts/python.exe -m tools.smoke_test run --jobs 4

.venv/Scripts/python.exe -m tools.lint_lua

```

Note: All commands must first `Set-Location` to the worktree — `python -c` / `pytest` inserts cwd at the front of `sys.path`, and executing from the main repo root would shadow to the main repo code (this session hit this pitfall in practice: `.venv` self-check printed `D:\Programming\yate\yate\__init__.py`).

Sandbox self-proof (verified passing): `.venv/Scripts/python.exe -c "import yate; print(yate.__file__)"` → `D:\Programming\yate-games\yate\__init__.py` (.venv was rebuilt in full once).

## VII. Risk List and Rollback

| Risk | Mitigation | Rollback |
|---|---|---|
| Dynamic dispatch list change after deleting `sokoban.lua` causes expected-string tests to fail | plan-a updates two expected strings in `test_lua_engine.py` in sync | Revert the single commit per file |
| Visual clipping on small terminals after border restoration | Consistent with previous design semantics (R3), `overflow: hidden` preserved without scrolling | Single-line revert (plan-c) |
| Accidentally deleting glyphs breaks in-use games | Only delete the four glyphs proven by `git log -S` to be introduced by ceaaabb with zero references; run the full lua test suite after deletion | Revert per file |
| Bilingual docs fall out of sync | plan-b modifies and verifies both language files in the same batch (grep asserts zero sokoban on both sides) | Revert per file |
| Coverage drops below 75 (deleting dedicated tests reduces line count) | The deleted tests share the same source as the deleted code, so the coverage numerator and denominator shrink in sync; wave-2 fills in the measured figures | Not applicable (report truthfully) |

## VIII. Commit Splitting

1. `docs(plans): plan the sokoban removal and border restore` (this master plan + 3 sub-plans)

2. `feat(games): remove the sokoban game from the bundled pack` (plan-a)

3. `docs(games): drop sokoban from the bundled game pack docs` (plan-b)

4. `fix(games): restore the thin border around game canvases` (plan-c)

5. Review fixes (if any) + `docs(plans): backfill the sokoban removal and border restore results`

## IX. Execution Log (Backfill Area)

- **wave-1 execution** (2026-10-21, main agent): all three sub-plans landed and were committed separately — plan-a `14c31d5` + `5a24001` (split reason see plan-a backfill), plan-b `a67ee59`, plan-c `54a044b`; verification and backfill for each sub-plan see its §VII.

- **wave-2 gate** (run by the main agent in person, unified parallel scope, all exit codes 0):

  | Gate | Measured |
  |---|---|
  | `pyright yate/ tests/ tools/ pack/` | `0 errors, 0 warnings, 0 informations` |
  | `pytest tests/ -q -n auto` | All passing (including a few platform skips) |
  | `pytest tests/test_architecture.py -q` | 36 passed |
  | `pytest tests/ --cov=yate --cov-branch -n auto` | Total coverage **91.96%** (≥75, meets threshold) |
  | `tools.smoke_test run --jobs 4` | 112/112 scenarios, 1354/1354 checks (126.94s) |
  | `tools.lint_lua` | `0 issue(s)` |

- **Deviation log** (all explicitly registered):

  1. `plan-architect-designer` spawn failed (`Model "qwen-3.7-plus" not found`; this session has no model override interface, `.codebuddy/agents/` is prohibited as source per master plan) → main agent completed the plan per the script, marked "zero subagent output";

  2. `plan-executor` not dispatched: the file-exclusivity clause in `subagent-workflow` prohibits members from modifying `yate/` product source code, while the implementation surface is almost entirely in `yate/` → main agent executed per the script;

  3. plan-a split into two commits due to `git add` pathspec failure (no amend);

  4. Mid-task merge of `f43870a` (mdlint branch) advanced the branch: verified zero impact on target files, all line numbers re-validated; the newly merged mdlint rules apply to the docs added by this task — 13 violations fixed to 0 (the `yate/docs` legacy debt is not subject to special cleanup per agreement);

  5. Residual scan ruling: the 4 changelog generation files (rejected option R1, generator contract) and the historical plan documents (`.trae/documents/games-pack-plan.md` and its sub-plans, plus this task's own removal plan) are retained — precedent: `split-app-protocol-plan.md` is kept as a historical record of the deleted `app_features/`; the product surface (code/tests/manual) has zero residual.

- **Review conclusion**: `code-review-expert` (reviewer) spawned successfully but gave no response to two liveness probes; per subagent discipline it was declared dead with zero output, and the main agent completed the review per the script (without rebuilding the team):

  - blocker / major: none;

  - Residual scan: `git grep -i sokoban` hits = 4 changelog generation files + historical plan docs + this task's plan; the product surface (`yate/` code, `tests/`, bilingual docs) has zero residual;

  - Glyph cleanup: `git log -S` confirms light/box/box_on_goal/goal were all introduced by the sokoban commit `ceaaabb`; after deletion the full-repo lua tests and lint are all green, with no dangling references;

  - Bilingual consistency: games.zh/en and extensions.zh/en mirror the changes; after renumbering there are no dangling anchors;

  - Border restoration: the pilot probe asserts `border_top == ('round', ...)`; `overflow: hidden` is preserved, and the clipping semantics of bbe88ae are not broken;

  - Commit convention: all 5 commits conform to the `type(scope): subject` all-English format;

  - Gate: the main agent ran all six gates green (see table above);

  - minor note: games.en.md:38 usage table row 102 still exceeds MD013's 100 columns (legacy debt; the cell contains a runtime literal string that cannot be wrapped, to be migrated gradually with the next modification).
