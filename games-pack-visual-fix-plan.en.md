# games-pack Visual Fixes and Extension Refactoring Plan (Round 2)

- Branch: `feat/games-pack` (carried over, unmerged); baseline at previous round's close `b70dbdb`

- Trigger: user's actual screenshots + a 6-item issue list (alignment / sizing / level count / readability / extension structure)

- Related: [games-pack-plan.md](games-pack-plan.md) (round 1)｜[overview.md](games-pack-plans/overview.md)

## 〇、Implementation Results (backfilled at close on 2026-10-21)

**Status**: W1–W6 all complete. W3 (sokoban) and W5 (nethack) were done by the `plan-executor` subagent

(`bypassPermissions`, each editing only its two files under its own name; after the suite passed independently and fully green, the main agent reviewed and absorbed them;

the in-box padding for sokoban level rows was filled in by the main agent), the rest done personally by the main agent.

**Gate results (all exit codes 0)**: pyright `0 errors`; `pytest tests/` **2779 passed, 9 skipped** (238s);

coverage **91.97%** (threshold 75); `tools/lint_lua.py` **0 issue(s)**.

**Item-by-item against user issues**:

| # | User issue | Result |
|---|---|---|
| 1 | tetris `next` right border misaligned | After changing `engine.center` to pad both sides, all 59 columns align (`tests/test_lua_games_visual.py` guards line by line) |
| 2 | snake messy / too small | Root cause was `#label` byte width; after changing `engine.width` to 80×24, board 39×20, full-frame monospaced |
| 3 | pacman too small | New maze 39×27 (769 pellets, symmetric, fully connected), canvas 41×29; maze box auto-adapts to active maze, the small maze injected in tests still works |
| 4 | sokoban misaligned / 6 levels too few / too small | After `pad` pads by codepoint there is no more misalignment; level area 37×17, canvas 41×22; **120 levels** (6 hand-written + 114 reverse-pull generated, solvability guaranteed by construction, `mod.solution` replay test covers 8 sampled levels) |
| 5 | nethack illegible | Structure layer fixed at high-contrast `█ · ▒ ▼`, entity nerd icons (`v` to switch to ASCII); map 72×20, canvas 74×24 |
| 6 | extensions refactor / whitelist | **User ruled to keep `lib/` as-is**; the mechanism (preload, loader does not load `lib/`) is documented, no new exemptions added |

**New guards**: `tests/test_lua_games_visual.py` (five games' per-line width + border column alignment + no ASCII placeholders +

pacman/nethack glyph-layer assertions), `tests/test_lua_layout.py` (width-semantics unit tests).

## 一、Issue List (from user) and Reproduction

| # | User description | Reproduction conclusion (reproducible) |
|---|---|---|
| 1 | Tetris `next` right border not aligned | **Real bug**: `engine.center()` only pads left spaces, not right, `"│" .. center(8,16) .. "│"` actually only spans columns 11~15; 4 preview rows measured **55 columns** (expected 59), after canvas right-padding the right box shifts left by 4 columns |
| 2 | Snake screen messy, interface too small | **Real bug**: `snake.lua:238` uses `#label` (byte count) for border fill, title contains `★` (3 bytes) → top edge short by 2 columns (measured 60 vs 62); HUD/help rows have the same root issue. Size 62×22 too small |
| 3 | pacman interface too small | 21×23, maze 19×21, actual playable area small |
| 4 | sokoban misaligned / 6 levels too few / too small | **Real bug**: `area_row` uses `engine.pad` to pad rows, but `pad` truncates/pads by **bytes**, rows contain `█ ▣ ☻ ◎` (3 bytes) → row truncated to 21 bytes (≈7~10 glyphs), `│` lands in wrong column → misalignment. 6 levels, canvas 23×17 |
| 5 | nethack interface chaotic / illegible | Structure layer (walls/floor/corridors) also uses nerd icons (`0xf0c8`/`0xf111`), whole screen of gray-dot noise; insufficient color contrast; map 50×18 |
| 6 | extensions needs refactor, no whitelist, don't break boundaries | **User ruling (2026-10-21)**: keep `lib/` structure as-is, no migration; this round only documents the existing mechanism "shared modules via `package.preload`, loader does not auto-load `lib/`", no new exemptions/whitelist added |

### 1.1 Root Cause Summary (one main cause + three amplifiers)

**Main cause**: all width functions in `engine_layout.lua` compute by **bytes** (`#value`, `value:sub`),

encountering multi-byte glyphs (`█ ╭ ★ ▲ ☻ •`, nerd private-use area): `pad` truncates mid-glyph, `center` doesn't pad right,

`box_top` under-fills. Three amplifiers: each game computes margins with `#label` (snake),

structured content mixed with ASCII (sokoban/nethack), and canvases too small.

## 二、Goals and Non-Goals

**Goals**

1. Layout layer switches to **display-width (codepoint)** semantics: `width / pad / center / box_top / frame` all compute by codepoint,

   truncation by codepoint (never split a glyph); add a line-width self-check (`layout.assert_width` for tests).

2. All five games enlarged and height-added, misalignment eliminated; `next`/`feed`/sidebar borders aligned column by column.

3. sokoban **≥100 levels** (solvability guaranteed by construction), pacman maze enlarged while preserving invariants, nethack visual readability redone.

4. extensions structure refactor: shared modules return to **top-level `_*.lua`** (existing underscore convention), delete `.gitignore` exception and

   lint's whitelist constants, sync docs and tests.

5. All changes pass pyright / pytest / lint_lua / coverage gates.

**Non-goals**

- No change to gameplay rules (tetris feel, snake speed formula, pacman ghost AI, nethack turn model unchanged).

- No new Python dependencies, no change to canvas render contract (`draw(grid, palette)` and `"*"` semantics).

- No theming of colors (keep existing palette structure, only increase contrast).

## 三、Design

### 3.1 Layout Layer: Display-Width Semantics

`engine_layout.lua` rewrites width-related functions (rest unchanged):

```lua

-- Display width in codepoints; every glyph the pack uses is single width.

function layout.width(text)      -- ASCII fast path, else count UTF-8 leading bytes

function layout.truncate(text, width)   -- cut at codepoint boundary

function layout.pad(text, width)        -- left-align, pad/truncate by width

function layout.center(text, width)     -- BOTH sides padded, width-exact

function layout.box_top(title, inner)   -- fill = inner - width(title) - 3

function layout.frame(title, inner, lines)  -- pad each line by width

```

Rules (written into module header comments and docs):

1. Only **single-width** glyphs supported (blocks, box-drawing, geometric symbols, FA4 private-use area); emoji disabled (uncontrolled width).

2. All `#` only for table length and pure-ASCII counts; any quantity involved in layout must go through `layout.width`.

3. Test hardening: `width("█")==1`, `width("★")==1`, `pad` truncation never splits a glyph, `center` result always equals target width.

### 3.2 Canvas Sizes and Layout (new)

| Game | Old | New | Notes |
|---|---|---|---|
| snake | 62×22 | **80×24** | board 36×20 (each cell 2 columns → 72 inner width + border), one HUD row + two help rows |
| pacman | 21×23 | **41×29** | maze 39×27 (≈2.2× area), pellets/power-pellets rearranged for new maze |
| sokoban | 23×17 | **41×21** | level area 37×17, HUD + two help rows |
| nethack | 52×22 | **74×24** | map 72×20, HUD + help one row each; structure uses blocks/shading, entities use nerd icons |
| tetris | 59×22 | 59×22 | size unchanged, only fix the right-box misalignment caused by `center` (aligns naturally once fixed) |

All heights ≤ 24, fully displayable under `YateApp.run_test(size=(100, 30))`; canvas cropping logic unchanged on smaller terminals.

### 3.3 sokoban Levels: 6 → 100+ (solvability by construction)

- Levels 1~6 keep existing hand-written levels (Microban 1-5 + tutorial level).

- Levels 7~120 produced by a **reverse box-pull generator** (`level_generator`):

  1. `rng = engine.rng(9000 + index)`;

  2. Generate rooms within the 37×17 area (rectangle minus four corners + random internal pillars), guarantee connectivity;

  3. Pick `2 + (index % 4)` target cells (walkable, no two adjacent), boxes initially placed on targets (solved state);

  4. Perform `40 + index % 20` **reverse pulls** (player stands next to box, pulls one cell away from target; if can't pull, switch direction),

     verifying player reachability throughout; if still all on targets at end, retry (max 30 times, fall back to previous parameter tier on failure);

  5. Output ASCII level of `#`/`` `$`/`.`/`@` (visual layer remaps to `█ ▣ ◎ ☻`).

- **Solvability argument**: each generated level is a reverse trajectory "starting from solved state, doing only legal pull moves",

  inverting each pull yields a sokoban solution from current state to all-boxes-home, hence **necessarily solvable** (hardened as test comment in the plan).

- Tests:

  - Level count ≥ 100; each level: exactly 1 player, box count == target count, size ≤ 37×17, player can reach all box-adjacent cells;

  - Sample 10 levels with a **bounded BFS solver** (Python side, box count ≤ 3, state cap 200k) to verify truly solvable;

  - Clamp saved `level` to `1..#LEVELS` (120).

### 3.4 pacman Large Maze

- Maze 39×27 (left-right symmetric, single-width chars), preserve existing invariants: full-wall border, exactly 1 spawn point, ≥4 power-pellets,

  pellets fully connected (BFS assertion), ghost house 2×3 with door `-`.

- Ghost/player speed unchanged by tick constants (visual enlargement doesn't change pacing); four ghosts distinguished by color using `▲ △ ▴ ▵`.

- Tests update size assertions, and add "maze row width always 39 / row count 27 / pellet count ≥ 180".

### 3.5 nethack Readability

- **Structure**: wall `█` (`#3a3a3a`), floor `·` (`#8a8a8a`), corridor `▒` (`#6b6b6b`), stairs `▼` (white);

  no longer draw floor/walls with private-use icons (eliminates full-screen gray-dot noise).

- **Entities**: player `☻` or nerd `0xf007`, monster `▲`/`◆`, gold `$`→nerd `0xf0d6`, potion `0xf0fc`,

  weapon `0xf0e7`, food `0xf0f5`; `v` key toggles between nerd / ascii (already exists).

- **HUD**: `depth 3  hp 8/12  gold 30  turn 210`, help row shows `v glyphs`, `g grab`, `enter stairs`.

- Map 72×20 (5-7 rooms), `>` stairs placed in last room; save structure unchanged (only semantic chars stored).

### 3.6 extensions Structure (user ruling: keep `lib/` untouched)

`yate/extensions/lib/*.lua` stays as-is (`.gitignore` exception and lint's `require` inference both retained,

no further changes). This round just adds two things:

1. The "Shared Lua Modules" section of `extensions.{en,zh}.md` documents the mechanism: `lib/` is only preloaded via

   `package.preload`, loader never treats it as an extension, module name = file stem;

2. `tests/test_lua_engine.py` retains the "`lib/` produces no LoadedExtension" assertion (already exists).

No new exemptions or whitelist added, and R14 facade-freeze list is not touched.

## 四、Step-by-Step Implementation (waves, with exclusive files and acceptance)

> Wave markers: W1…W6 (the V0/V1 structural waves from the previous plan are cancelled per user ruling).

### W1 Layout Layer: Display-Width Semantics (main agent)

- Files: `yate/extensions/lib/engine_layout.lua`, `tests/test_lua_layout.py` (new)

- Content: all §3.1 functions + unit tests (incl. multi-byte width, truncation without splitting glyphs, `center` both-side padding).

- Acceptance:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_lua_layout.py tests/test_lua_engine.py -q

  ```

### W2 tetris + snake (main agent)

- Files: `yate/extensions/tetris.lua`, `yate/extensions/snake.lua`,

  `tests/test_lua_tetris.py`, `tests/test_lua_game_snake.py`

- Content: after `center` fix tetris right box aligns naturally (fine-tune if needed); snake enlarged to 80×24 and width-semantics rendering.

- Acceptance: `pytest tests/test_lua_tetris.py tests/test_lua_game_snake.py -q`

### W3 sokoban (subagent A)

- Files: `yate/extensions/sokoban.lua`, `tests/test_lua_game_sokoban.py`

- Content: 37×17 level area (canvas 41×22) + reverse-pull generator (6 hand-written + 114 generated = 120 levels) + width-semantics rendering.

- Acceptance: `pytest tests/test_lua_game_sokoban.py -q`

### W4 pacman (subagent B)

- Files: `yate/extensions/pacman.lua`, `tests/test_lua_game_pacman.py`

- Content: 39×27 new maze (canvas 41×29) + size/connectivity tests.

- Acceptance: `pytest tests/test_lua_game_pacman.py -q`

### W5 nethack (subagent C)

- Files: `yate/extensions/nethack.lua`, `tests/test_lua_game_nethack.py`

- Content: 72×20 map (canvas 74×24), structure/entity layered glyphs, contrast, HUD/help rows.

- Acceptance: `pytest tests/test_lua_game_nethack.py -q`

### W6 Screen Self-check + Docs (main agent)

- New "screen self-check" test `tests/test_lua_games_visual.py`: first frame of five games —

  1. Each line's **display width** (by codepoint) exactly equals canvas column count;

  2. First/last characters are the corresponding border glyphs (`╭ ╮ ╰ ╯`) and at consistent column positions;

  3. Sidebar (tetris `stats`/`next`/`help`) each row monospaced;

  4. No ASCII placeholders (`#`, `@`, `$`, `.`) as **visual elements** (except nethack ascii fallback mode).

- Files: `yate/docs/games.{en,zh}.md`, `extensions.{en,zh}.md`, `CHANGELOG*` (tool-generated)

- Acceptance: full gate (see §六)

## 五、File Exclusivity Matrix

| Wave | Exclusive files |
|---|---|
| W1 | `yate/extensions/lib/engine_layout.lua`, `tests/test_lua_layout.py` |
| W2 | `yate/extensions/tetris.lua`, `snake.lua`, `tests/test_lua_tetris.py`, `tests/test_lua_game_snake.py` |
| W3 | `yate/extensions/sokoban.lua`, `tests/test_lua_game_sokoban.py` |
| W4 | `yate/extensions/pacman.lua`, `tests/test_lua_game_pacman.py` |
| W5 | `yate/extensions/nethack.lua`, `tests/test_lua_game_nethack.py` |
| W6 | `tests/test_lua_games_visual.py`, `yate/docs/**`, `CHANGELOG*` |

## 六、Gates

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -o addopts=""

.venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov-branch --cov-report=term --cov-fail-under=75 -o addopts="" -q

.venv\Scripts\python.exe tools/lint_lua.py

```

## 七、Risks

| Risk | Mitigation |
|---|---|
| Generator produces "too easy / unsolvable" | Only legal pull moves (solvability by construction); sampled BFS solver test; difficulty controlled by pull count |
| 100+ levels slow first-frame load | Levels generated on demand (generated once and cached on entering a level), startup only parses level 1 |
| Large canvas cropped on small terminals | Height ≤ 24; canvas's existing crop logic unchanged, docs state recommended terminal ≥ 100×30 |
| Width-semantics change introduces new misalignment | `tests/test_lua_layout.py` + `tests/test_lua_games_visual.py` dual-side guards (per-line width assertions) |
| Structure refactor breaks `require` | Migration committed in same wave as `library.py`, lint, harness; tests cover `require("game_engine")` |
| nerd icons double-width in some fonts | Structure layer doesn't use private-use area; entity icons can use `v` to switch to ASCII |

## 八、Rollback

Single branch, committed by wave: one commit each for V0/V1, one each for V2~V5, one for V6; any stage failure can be

`git revert`ed to its corresponding commit without affecting the rest of the visual fixes.
