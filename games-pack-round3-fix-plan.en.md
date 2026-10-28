# games-pack Third Round Fix Plan (scrollbar / wrap-around / snake rendering / thin-line fence / corridor contrast / legend / save failure)

- Branch: `feat/games-pack` (reused); baseline `9483f47`

- Trigger: user's second-round live testing screenshots + 7 issues

- Previous round: [games-pack-visual-fix-plan.md](games-pack-visual-fix-plan.md)

## 1. Issues and Root Causes (verified)

| # | User Description | Root Cause (file:line) |
|---|---|---|
| 1 | pacman too tall causing scrollbar; outer border removed leaving only blue | ① `yate/resources/canvas.tcss` `.grid` draws `border: round` (that thin frame) and Screen has no `overflow: hidden` (whole screen scrolls when content is too tall); ② the game itself 41×29 is too tall |
| 2 | pacman passes through edges | maze boundary all walls, no wrap-around logic in movement |
| 3 | snake a big column, food should be a block | `snake.lua:258 board_cells(by)` **missed row filtering** (`part.y == by`), every row draws the whole snake + food; food `●●` not a block |
| 4 | sokoban fence thick lines cover player | two causes: walls use `█` solid block; player `☻` (U+263B) renders as **emoji double-width** in Windows Terminal, covering the right neighbor cell |
| 5 | nethack corridors not obvious | corridor `▒` (#6b6b6b) and floor `·` (#9e9e9e) have close brightness |
| 6 | "save failed" displayed | `data_store.write_text`'s temp file + replace occasionally gets locked on Windows (AV/sync disk), fails reported directly with no fallback |
| 7 | legend shown in blank area | games have no legend (nethack/sokoban/pacman/snake) |

## 2. Fix Design

1. **canvas.tcss**: remove `.grid`'s `border: round` (outer frame drawn by the game itself); add `overflow: hidden` to `CanvasScreen` (never scroll, clip on overflow, consistent with documentation).

2. **pacman**: remove its own `╭─╮` outer frame (canvas = maze 39×23, regenerate: streets [1,5,9,13,17,21], ghost house 11..15, door (19,15), **tunnel row y=13** — boundary cells (1,13)/(39,13) opened as `.`); movement wrap `wrap_x` (pacman, ghost, eyes distance BFS, three places); status bar adds short legend `◉ you ▲ ghost ◆ fear ● power · dot`.

3. **snake**: `board_cells` filter by `part.y == by` / `food.y == by`; food `●●`→`▒▒` (red, same-family block); status bar adds `█ body ▓ head ▒ food`.

4. **sokoban**: wall rendering changed to **neighbor-aware thin lines** (`─│╭╮╰╯├┤┬┴┼`, isolated pillar `·`, out-of-bounds treated as non-wall, color unchanged blue); player `☻`→`▲` (single-width geometric symbol); legend row drawn on level area row 13 (handwritten levels ≤8 rows, generated levels ≤9 rows, that row always blank): `walls = blue lines  ▣ crate  ▩ done  ◎ goal  ▲ you`.

5. **nethack**: brightness inversion — floor `·` #6a6a6a (dark), corridor `▒` #a8a8a8 (bright), wall `█` #4a4a4a; map 72×20→**72×19**, canvas 74×24→74×23, free a row for **legend** (structure + entity icons of current mode: `█ wall · floor ▒ path ▼ stairs  <p> you <m> monster <g> gold <!> potion <f> food`, refreshed on `v` toggle); `floor_is_valid` tightened with MAP_H (old 20-row saves voided and restarted, registered as breaking change).

6. **data_store**: on atomic write failure (OSError) **fall back to direct full-file write**, throw only if still failing (bridge keeps one prompt); eliminate "save failed" caused by Windows lock/AV jitter.

7. **Tests and docs**: geometric assertions updated (pacman 39×23, nethack 74×23); pacman border assertion changed to "first/last row all walls + tunnel row both ends open"; add wrap-around test cases, snake row-filter test cases (food/snake only appear in their own row), sokoban thin-line/legend test cases, nethack legend/contrast test cases; bilingual docs synced.

## 3. Waves and Exclusive Files

| Wave | Executor | Exclusive Files |
|---|---|---|
| R1 | Main agent | `yate/resources/canvas.tcss`, `yate/extensions/snake.lua`, `tests/test_lua_game_snake.py`, `tests/test_lua_games_visual.py`, `tests/test_lua_games_app.py`, `yate/services/data_store.py`, `tests/test_data_store.py` |
| R2 | Sub-agent A | `yate/extensions/pacman.lua`, `tests/test_lua_game_pacman.py` |
| R3 | Sub-agent B | `yate/extensions/sokoban.lua`, `tests/test_lua_game_sokoban.py` |
| R4 | Sub-agent C | `yate/extensions/nethack.lua`, `tests/test_lua_game_nethack.py` |
| R5 | Main agent | `yate/docs/games.{en,zh}.md`, CHANGELOG (tool-generated), plan backfill |

Acceptance (per wave): own test file all green + `tools/lint_lua.py <own lua>` 0 issue; final full gate

(pyright / pytest / coverage / lint) executed by main agent.

## 4. Risks

| Risk | Mitigation |
|---|---|
| pacman maze regeneration fails invariants | generation script validates per seed (boundary, symmetry, connectivity, pellet count, tunnel row) before embedding |
| tunnel breaks ghost AI/eyes returning home | wrap integrated into both movement and distance BFS; eyes-to-door shortest path includes tunnel segment |
| thin-line walls pick wrong glyph at T/cross | neighbor-bitmap driven + visual test per-row width unchanged; manual screenshot review |
| old nethack saves voided | registered as breaking change (floor_is_valid validates by 19 rows) |
| canvas 39×23 may still clip on smaller terminals | overflow hidden guarantees never scroll; docs state recommended terminal height |

## 0. Implementation Results (2026-10-21 backfill)

**Status**: all complete. R2/R3/R4 (pacman / sokoban / nethack) completed in parallel by three execution sub-agents

(own two exclusive files each, main agent reviewed and merged after suites all green; sokoban level row blanking filled by main agent),

R1/R5 completed by main agent.

**Major findings during process (fixed)**: the root cause of user's "save failed" is not at the file layer —

**lupa 2.8's default Lua 5.5 runtime with its generational GC prematurely collects Python wrapper objects still held by a Lua callback**,

observed as `api.data` occasionally becoming the same canvas's `draw` bound method in the on_tick callback chain,

causing every turn-based save to report `save failed`. Fix: `create_runtime` fixed to use

`lupa.lua54.LuaRuntime` (Lua 5.4 has no such defect); after fix the same test passed 5 times consecutively green.

Also per the original plan kept `data_store`'s direct write fallback (Windows file lock safety net).

**Gate verification (exit codes all 0)**: pyright `0 errors`; pytest full **2788 passed / 9 skipped** (280s;

coverage gate rerun 363s also green); `tools/lint_lua.py` **0 issue(s)**; coverage **91.98%** (≥ 75).

During this, `test_manual.py`'s debounce timing case flickered fail once under high coverage load, single run and rerun all green, unrelated to game changes.

**Item-by-item**: ① outer frame = `border: round` in canvas.tcss, removed, Screen adds `overflow: hidden` never scroll;

② pacman 39×23 fills canvas + row 14 tunnel wrap (pacman/ghost/eyes BFS three wrap places);

③ snake `board_cells` row filter fixed + food changed to block glyph + status bar legend;

④ sokoban thin-line fence (neighbor-aware box-line chars) + player `▲` single-width glyph + in-frame legend row;

⑤ nethack corridor brightened / floor darkened + 72×19 map + legend row (refreshed on `v` toggle);

⑥ save failed = Lua 5.5 GC issue + direct write fallback;

⑦ legend: pacman status bar, sokoban in-frame row, nethack legend row, snake status bar.

### 0.1 Sub-agent Deviation Rulings (all verified together with deliverables)

| # | Sub-agent Report | Ruling |
|---|---|---|
| 1 | sokoban: legend original 54 columns doesn't fit 37-column level area, rewritten as `── walls ▣ crate ▩ done ◎ goal ▲ you` (36 columns, first two `─` are colored wall samples) | **Accepted**. The rewritten text also serves as a glyph demo, better than the original; no layout change |
| 2 | sokoban: legend shown only on handwritten levels 1-6 (generated levels 7-120 rooms are 17-row full frame, row 13 always has side wall, defense check doesn't trigger) | **Accepted**. Legend's teaching value concentrates on the first few levels; freeing a row for generated levels requires shrinking rooms and reordering 114 levels, benefit doesn't justify the churn. Verified `row_has_content` guard behaves as reported |
| 3 | sokoban: palette maps `─ │ ╭ ╮ ╰ ╯` etc. to wall-blue, outer frame side also turns blue | **Accepted**. Blue frame + blue thin-line walls are the same theme color, visually coherent; canvas mechanism colors by glyph, no position-based coloring channel |
| 4 | pacman: lupa 2.8 + Lua 5.5 `api.data` attribute resolution transiently garbled causing save failed (A/B evidence: lua55 always reproduces, lua54 all green), requests decision in runtime.py | **Adopt option 1**: `create_runtime` fixed to `lupa.lua54.LuaRuntime` (commit `358591e`); consistent with main agent's independently reached conclusion. `collectgarbage("generational")` long-term stability unverified, not adopted; reported upstream as legacy |
| 5 | nethack: legend row 72 columns can't fit all 10 items, dynamically truncate to you/monster/strong/gold by "truncate entity items first when over-wide" (potion/food truncated) | **Accepted**. Truncation rule applies dynamically to all items rather than hardcoding removed items, meets spec; if full display needed, file separate task to change label text or two-row layout |
| 6 | nethack: `MAP_H 20 → 19`, old 20-row saves invalid | **Accepted** (breaking change registered this round): `floor_is_valid` validates by row count, old saves silently restart new game |
