# games-pack: Lua Extension Portable Game Pack (Snake / Pac-Man / Sokoban / NetHack / Tetris)

- Branch: `feat/games-pack` (worktree `../yate-games`)

- Status: Proposal (pending approval); sub-plans see [games-pack-plans/overview.md](games-pack-plans/overview.md)

- Related rules: `task-orchestration.md` §2 closed loop, `plan-before-execute.md`, `architecture-boundaries.md` R1-R14, `python-coding-style.md`, `misc-rules.md` §4

## 0. Sub-plan Index (each with its own dedicated file and acceptance commands)

| Wave | Sub-plan | Topic |
|---|---|---|
| A | [plans/games-pack-data-api-plan-a.md](games-pack-plans/games-pack-data-api-plan-a.md) | Python pipeline: `data_store` + `api.data` + shared Lua module preloading |
| B | [plans/games-pack-engine-plan-b.md](games-pack-plans/games-pack-engine-plan-b.md) | Common engine `game_engine.lua` + dispatcher `games.lua` + test scaffold |
| C | [plans/games-pack-snake-plan-c.md](games-pack-plans/games-pack-snake-plan-c.md) | Snake |
| D | [plans/games-pack-pacman-plan-d.md](games-pack-plans/games-pack-pacman-plan-d.md) | Pac-Man |
| E | [plans/games-pack-sokoban-plan-e.md](games-pack-plans/games-pack-sokoban-plan-e.md) | Sokoban |
| F | [plans/games-pack-nethack-plan-f.md](games-pack-plans/games-pack-nethack-plan-f.md) | NetHack (nerd icons) |
| G | [plans/games-pack-tetris-plan-g.md](games-pack-plans/games-pack-tetris-plan-g.md) | Tetris refactor + high scores |
| H | [plans/games-pack-lint-plan-h.md](games-pack-plans/games-pack-lint-plan-h.md) | Lua lint tool |
| I | [plans/games-pack-docs-plan-i.md](games-pack-plans/games-pack-docs-plan-i.md) | Bilingual docs + CHANGELOG generation |

Downstream sub-plans are **contractually** bound by [overview.md](games-pack-plans/overview.md) §3 (`yate.data` surface, engine public surface, frozen copy table, save files); when this document's §5-§7 conflicts with it, overview takes precedence (conflicts registered in §12).

## 1. Goals and Non-goals

### 1.1 Goals

1. A **Lua portable game pack** distributable with yate: `snake` (Snake), `pacman` (Pac-Man), `sokoban` (Sokoban), `nethack` (dungeon, nerd icons), `tetris` (existing Tetris), all launched uniformly via `:game <english-game-name>`.

2. Extract common parts into **`game_engine.lua`**: JSON encode/decode, canvas lifecycle, draw grid/border, direction-key parsing, deterministic random, high-score board, character name, game registration and dispatch.

3. **Persistence**: one JSON file per game, under `~/.yate/data/games/`; Sokoban records level count, NetHack records depth/HP/floor and can continue playing; others record high scores and their creator, number of games, etc.

4. Refactor the existing `tetris.lua` onto the engine, keeping behavior and layout (only command registration and high scores are new semantics).

5. Lua code **passes lint**: add `tools/lint_lua.py` (syntax + format + forbidden items + global leakage + require allowlist), incorporated into the final gate.

6. Bilingual detailed docs: game manual `games.en.md` / `games.zh.md`; extension manual adds "shared Lua modules" and `api.data`.

### 1.2 Non-goals

- No UI beyond `:game` (no sidebar, no key guide, no statusbar changes).

- No online play / save cloud sync / cross-device sync.

- No third-party Lua libraries (no luarocks, no JSON library), no new Python dependencies.

- No changes to canvas render contract (`cols`/`rows`/palette/`"*"` glyph semantics stay as-is).

- No full NetHack ruleset (no classes/spells/inventory weight), only "dungeon progression + combat + items + floor saving".

## 2. Investigation Facts (basis for writing, each with evidence)

| # | Fact | Evidence |
|---|---|---|
| 1 | Bundled extensions are loaded **file by file**, scanning only top-level `*.py` / `*.lua`, skipping those starting with underscore, not scanning subdirectories | `yate/services/extensions/loader.py:90-94` |
| 2 | Each `.lua` extension gets an **independent Lua runtime** (mutually invisible); the `yate` library is published via `package.preload` | `loader.py:184-189`、`yate/services/extensions/lua/runtime.py:85-97` |
| 3 | The only ready-made channel for shared code is `package.preload` (`_compile_chunk` is already compiled and injected on the Python side) | `runtime.py:52-69`、`runtime.py:94-96` |
| 4 | Lua API library and declaration files must be synced function-by-function, with a mechanical guard | `yate/extensions/_yate.lua`、`_yate.d.lua`、`tests/test_lua_defs.py:33-88` |
| 5 | canvas: fixed 15 Hz `on_tick`, `escape` consumed by the screen itself, `draw(grid, palette)`, `"*"` entry is "the glyph drawn for all colored cells" | `yate/editor_view/canvas_screen.py:36`、`:117-137`、`:152-165`、`:167-185` |
| 6 | Existing extension API has **no file read/write capability**; `yate.shell` is the only process channel | `yate/services/extensions/api.py:520-535`、`_yate.lua:139-146` |
| 7 | `~/.yate/data` is currently only used by logs/crash; constants and directory creation are in `logs.py` | `yate/logs.py:79-80`、`:189-197` |
| 8 | The bundled directory is packaged entirely via PyInstaller `Tree`; new subdirectories are automatically included | `pack/_common.py:179-183` |
| 9 | `.luarc.json` sets `yate/extensions` as a workspace library (new `lib/` automatically gets completion) | `.luarc.json:4` |
| 10 | tetris's existing layout/copy is asserted verbatim by tests; the refactor must update tests in sync | `tests/test_lua_tetris.py:239-262` |
| 11 | The extension manual already has a canvas section, bundled list, and function table; they need to be expanded in sync | `yate/docs/extensions.en.md:49-55`、`:608-650`、`:919-927` |
| 12 | `api.actions.run/names/has` can already share "dispatch by name" across extensions | `yate/services/extensions/bridges.py:431-458` |

## 3. Alternative Options and Rejection Reasons

| Option | Rejection Reason |
|---|---|
| A. Stuff everything into a single `games.lua` | Violates the user's "extract common parts into game_engine.lua"; a single file would be 4000+ lines, can't develop games in parallel, and can't unit-test |
| B. `package.path` + Lua-side `io.open` to read shared modules | Lua-side file IO has unreliable paths under PyInstaller onefile; opening an IO channel to scripts equals bypassing the controlled API; `io` should be forbidden anyway |
| C. `yate.shell` to assemble commands to write saves (`echo > ~/.yate/...`) | Platform-dependent, escaping hell, no atomicity, can't unit-test; and it's an anti-pattern of "using shell to bypass the API" |
| D. Put game logic in Python (new Python game module + canvas backend) | User explicitly required "use Lua extensions"; a Python-side implementation would stuff game state into L3/L2, breaking R13 component self-containment |
| **E (adopted)** | The Python side adds only two **narrow pipelines** (shared Lua module preloading + `~/.yate/data` text read/write); games and engine are all in Lua |

User-visible existing semantics (`:game tetris`, canvas 15 Hz, `escape` to quit) have zero changes under E.

## 4. Final Architecture

### 4.1 Modules and Data Flow

```mermaid

flowchart TD

    subgraph shell["L4/L3"]

        CLI["cli.py"] --> APP["app.py"]

        APP --> ED["editor.py"]

        ED -->|"ExtensionContext.open_canvas"| CSR["CanvasScreen (L2)"]

    end

    subgraph ext["services/extensions（L3，门面）"]

        API["ExtensionAPI"] --> UIB["UiExtensionBridge"]

        API --> DAT["DataExtensionBridge（新增）"]

        LD["ExtensionLoader"] --> RT["lua/runtime.py（新增 modules 预载）"]

    end

    subgraph l0["L0 叶子"]

        DS["services/data_store.py（新增）"]

    end

    subgraph lua["扩展（Lua，各自 runtime）"]

        GAMES["games.lua（:game 派发）"] --> ENG["lib/game_engine.lua（require 共享）"]

        SNAKE["snake.lua"] --> ENG

        PAC["pacman.lua"] --> ENG

        SOKO["sokoban.lua"] --> ENG

        NH["nethack.lua"] --> ENG

        TET["tetris.lua"] --> ENG

    end

    DAT --> DS

    ENG -->|"yate.data.read/write"| DAT

    ENG -->|"yate.ui.open_canvas"| UIB

    GAMES -->|"yate.actions.run('game-snake')"| API

    UIB --> CSR

    DS --> HOME[("~/.yate/data/games/*.json")]

```

### 4.2 A "Launch + Save" Sequence

```mermaid

sequenceDiagram

    participant U as 用户

    participant CMD as games.lua

    participant ACT as ActionRegistry

    participant G as snake.lua

    participant E as game_engine

    participant A as ExtensionAPI

    participant CV as CanvasScreen

    U->>CMD: :game snake

    CMD->>ACT: names() / has("game-snake")

    CMD->>ACT: run("game-snake")

    ACT->>G: launch(ctx)

    G->>E: engine.open{...}

    E->>E: store("snake").load()

    E->>A: ui.open_canvas(cols, rows, ...)

    A->>CV: push ModalScreen

    E-->>G: session

    G->>E: session.paint()

    E->>A: handle.draw(grid, palette)

    A->>CV: draw + palette

    Note over CV,E: 15 Hz on_tick / 每次按键

    U->>CV: escape

    CV->>E: on_close()

    G->>E: store("snake").save(scores)

    E->>A: data.write("games/snake.json", json)

    A->>A: data_store.write_text（原子替换）

```

## 5. Data Contract (`~/.yate/data/games/`)

| File | Content | Continue Playing |
|---|---|---|
| `profile.json` | `{"version":1,"player":"alice"}` | — |
| `snake.json` | `{"version":1,"player":"alice","high_scores":[{"score":28,"player":"alice","at":"2026-10-20T21:30:00"}],"stats":{"games":3,"best_length":12}}` | No (only records high score) |
| `pacman.json` | same as snake (`stats.games`, `stats.levels`) | No |
| `tetris.json` | same as snake (`stats.games`, `stats.lines`) | No |
| `sokoban.json` | `{"version":1,"level":3,"completed":[1,2],"moves":120,"pushes":30}` | **Yes** (restore to `level`, restart within level) |
| `nethack.json` | `{"version":1,"save":{"depth":5,"turn":210,"seed":123456,"hp":8,"max_hp":12,"gold":30,"floor":["####","#@.."]}}` | **Yes** (restore if save exists; cleared on death) |

Rules:

1. All JSON carries `"version":1`; on reading bad JSON / unknown version, **silently fall back to defaults** and show a one-time `yate.message` prompt; never throw exceptions into canvas callbacks.

2. `high_scores` sorted by `score` descending, ties keep the earliest, **keep top 5**; `at` is local time `os.date("%Y-%m-%dT%H:%M:%S")`.

3. Player name defaults to `os.getenv("USERNAME")` → `os.getenv("USER")` → `"player"`; `:game player <name>` writes to `profile.json`.

4. Path safety is fully consolidated in `yate/services/data_store.py`: only accepts clean relative paths (rejects absolute paths / drive letters / `..` / empty strings, `ValueError`); writes go through "same-directory temp file + `Path.replace`".

## 6. Lua Contract

### 6.1 New `yate.data` (Python bridge + Lua wrapper)

| Lua | Python | Semantics |
|---|---|---|
| `yate.data.read(name)` | `api.data.read(name)` | returns text; returns `nil` if file does not exist |
| `yate.data.write(name, text)` | `api.data.write(name, text)` | atomic write, returns `true` |
| `yate.data.remove(name)` | `api.data.remove(name)` | deletes, returns whether it was deleted |
| `yate.data.list(prefix)` | `api.data.list(prefix)` | lists relative names under a subdirectory (ascending, Python list / 0-based) |

### 6.2 `game_engine.lua` public surface (`require("game_engine")`)

```lua

engine.json.encode(value) -> string           -- 数组(空表按 []) / 对象 / 转义 / 数值布尔 null

engine.json.decode(text) -> value             -- 失败返回 nil, err

engine.store(name) -> {load(), save(t), clear()}

engine.store(name):load() -> table|nil        -- 内部固定前缀 "games/"

engine.scores(name) -> {entries(), best(), add(score) -> rank}

engine.player() -> string

engine.set_player(name) -> string

engine.register(name, launch)                 -- 注册 action "game-<name>"

engine.available() -> string                  -- 排序后的可用游戏名，空格分隔

engine.dispatch(args)                         -- :game 的完整语义（含文案冻结表）

engine.open(spec) -> session|nil              -- 单实例守卫；spec={name,cols,rows,draw,on_key,on_tick,on_close}

session.paint() / session.status(text) / session.close() / session.name

engine.box_top(title, inner) / box_bottom(inner) / center(text, width) / pad(text, width)

engine.frame(title, inner, lines) -> lines    -- 给 lines 套带标题边框

engine.panel(title, width, lines) -> lines    -- 侧栏面板

engine.direction(key) -> dx, dy|nil           -- 方向键 / hjkl / wasd

engine.rng(seed) -> {int(n), pick(t), state(), set(n)}

engine.utf8_char(code) -> string|nil          -- 字形原语；nerd/ascii 字形表归 nethack 自己

```

### 6.3 Extension Module Table Contract (per game)

- Entry form: module table (`return mod`); inside `mod.setup(api)`, call `engine.register("<name>", start)`; `mod.teardown(api)` closes the leftover canvas.

- Test seam: `mod.snapshot()` returns a **pure scalar table** (score / level / lives / pos / depth / hp ...); `mod.set_seed(n)` (nethack/pacman/snake) fixes the random seed; `mod.set_moves(...)` (pacman ghost planning, optional).

- Status bar: `session.status("<game-state>  escape quits")`.

### 6.4 Frozen Copy Table (asserted verbatim by tests)

| Scenario | Text |
|---|---|
| `:game` with no args / blank | `usage: :game <name> (games: nethack pacman snake sokoban tetris)` |
| Unknown game | `unknown game: chess (available: nethack pacman snake sokoban tetris)` |
| Already running | `<name> is already running` |
| Player name query | `player: alice` |
| Player name set | `player: bob` |
| Status bar suffix | `escape quits` |

## 7. Specifications for the Five Games (acceptance criteria)

| Game | Canvas | Controls | Scoring | Persistence |
|---|---|---|---|---|
| snake | 42 x 22 (30x18 board, 2 chars per cell, `"*"`→`█`) | arrow keys/hjkl/wasd to turn (180° forbidden), `p` pause, `r` restart | food +10; `max(3, 10 - score//50)` ticks per step | high score + creator + games played + longest length |
| pacman | 21 x 24 (19x21 maze + border + HUD) | arrow keys/hjkl/wasd, `p` pause, `r` restart | pellet 10 / power pellet 50 / ghost 200·2^n / level-clear bonus | high score + creator + games played + levels cleared |
| sokoban | 21 x 15 (8 built-in classic levels, 1 char per cell) | move/push box, `u` undo (≤200), `r` restart level, `n` next level (after clearing) | steps/pushes, no score | **current level + completed levels + cumulative steps/pushes** |
| nethack | 52 x 22 (50x18 map + 2-line HUD + prompt line) | arrow keys/hjkl/wasd move/attack, `g` pick up, `enter` stairs, `space` wait, `r` restart after death | HP / depth / gold | **depth + HP + floor + turns (resumable)** |
| tetris | 59 x 22 (existing layout unchanged) | keep existing (L/R/D, ↑/x, space, enter, p, r) | NES table 100/300/500/800 × level | high score + creator + games played + lines cleared |

Additional details (implementation basis for sub-agents):

- **snake**: snake head `@`, body `#`, food `*`, palette `["#"]="#4caf50"`, `["@"]="#c8e6c9"`, `["*"]="#e53935"`; the `"*"` glyph entry conflicts with the food char key, so don't use it (instead use food char `o`? No: when using `["*"]="█"`, all colored cells draw `█`, so snake body/head/food **are distinguished only by color**, the characters themselves are `#` / `@` / `*`, each given its own color in the palette, and `"*"` appears only once as a glyph key (conflict between `["*"]="█"` and the food char) → **final decision**: don't use the `"*"` glyph key; write two identical characters per cell (`"##"`/`"@@"`/`"▓▓"`), give colors by character in the palette, and in the palette `"*"` is used only as the food char → conflict, so change the food char to `"o"`. Final: body `#`, head `@`, food `o`; `palette = {["#"]="#4caf50", ["@"]="#c8e6c9", ["o"]="#e53935"}`. Each grid cell outputs 2 characters, so row width = 30*2 = 60; canvas is 62 columns (including border).

- **pacman**: the maze constant table gives `#` wall (`#1e3a8a`), `.` pellet (`#f5f5dc`), `o` power pellet (`#f5f5dc`), `-` ghost gate (`#f5f5dc`); player `C` (`#ffd54f`), ghost `G` (`#e53935` / `#f06292` / `#4dd0e1` / `#ffb74d`), frightened ghost `g` (`#64b5f6`). Ghost movement: BFS takes the next step of the shortest path; when directions tie, fixed order `up,left,down,right` (deterministic); within 60 frightened ticks, switch to a greedy step "away from player". Eaten → eyes `"` return to ghost house, revive after 20 ticks. 3 lives; after eating all pellets → level clear (maze resets, speed +1).

- **sokoban**: 8 levels of ASCII constants (each level gives `name` and an array of lines); rendering maps 5 characters to glyph + color: `#`→`█`(blue) / `$`→`▣`(brown) / `.`→`·`(gray) / `@`→`@`(yellow) / `*`→`▩`(green) / `+`→`@`(green); 1 char per cell. Undo stack stores `{px,py,pushed}` (≤200 steps). Clear level → append to `completed`, auto-advance to next level; after clearing all 8 levels → canvas shows `all levels cleared  r restarts`, then `r` resets to level 1.

- **nethack**: the glyph table belongs to nethack itself (`nerd` / `ascii` pairs; the engine only provides `engine.utf8_char`); only use Nerd Fonts' Font Awesome 4 code points (player `0xf007`, wall `0xf0c8`, floor `0xf111`, etc., see [Plan F §3](games-pack-plans/games-pack-nethack-plan-f.md)). Default `nerd`; in-game `v` toggles and writes back to save (the main plan originally wrote "`:game nethack ascii`", now changed to `v`: the dispatcher only takes one word). Map 50x18, 4-6 rooms + corridors, `>` stairs in the last room; monster count `2 + depth`; items `$`(gold) `!`(potion, +HP) `)`(weapon, +1 attack) `%`(food, +2 HP). One turn per step: player acts → monster acts; bumping a monster attacks (`1-4 + weapon`), monster counterattacks `1-3`; HP 0 → tombstone screen, `r` restart (clears save). `enter` on stairs goes down a level: `depth+1`, new floor, `max_hp+2`, restore half of HP. **Save stores only semantic characters** (ASCII semantic set); glyphs are a pure rendering layer, `v` toggle doesn't affect the save.

- **tetris**: existing gameplay unchanged; `snapshot()` exposes `score/lines/level/over`; high score and creator are written at game over.

## 8. Wave-by-Wave Implementation Plan

> Commands are run uniformly at the worktree root, interpreter `.venv\Scripts\python.exe`; all newly added/modified `.py` / `.lua` comments and docstrings must be in English (`misc-rules.md` §4).

### Wave A: Python Pipeline (lead agent executes personally)

- Dedicated files: `yate/services/data_store.py` (new), `yate/services/extensions/lua/library.py`, `yate/services/extensions/lua/runtime.py`, `yate/services/extensions/loader.py`, `yate/services/extensions/bridges.py`, `yate/services/extensions/api.py`, `yate/extensions/_yate.lua`, `yate/extensions/_yate.d.lua`, `tests/test_data_store.py` (new), `tests/test_lua_defs.py`, `tests/test_extension_bridges.py`

- Input: §5 data contract + 6.1 API table; Output: `api.data.*` usable, `require("game_engine")` resolvable (module empty by default).

- Acceptance:

  ```powershell

  .venv\Scripts\python.exe -m pyright yate/ tests/ tools/

  .venv\Scripts\python.exe -m pytest tests/test_data_store.py tests/test_lua_defs.py tests/test_extension_bridges.py -q

  ```

### Wave B: Engine + Dispatcher (lead agent executes personally, depends on A)

- Dedicated files: `yate/extensions/lib/game_engine.lua` (new), `yate/extensions/games.lua` (new), `tests/test_lua_engine.py` (new), `tests/lua_game_harness.py` (new, record-type fake api + in-memory data bridge, reused by Waves C/D/E/F/G)

- Output: all 6.2 functions usable; dispatch copy matches the frozen table; `engine.open` single-instance guard.

- Acceptance:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_lua_engine.py -q

  .venv\Scripts\python.exe tools/lint_lua.py yate/extensions/lib yate/extensions/games.lua

  ```

  (The lint tool lands in Wave D; Wave B uses `pytest` first, then adds lint verification after Wave D.)

### Wave C: Four Games (sub-agents in parallel, depends on B; 2 members per batch)

| Member | Dedicated Files | Acceptance Command |
|---|---|---|
| C1 | `yate/extensions/snake.lua`, `tests/test_lua_game_snake.py` | `pytest tests/test_lua_game_snake.py -q` |
| C2 | `yate/extensions/pacman.lua`, `tests/test_lua_game_pacman.py` | `pytest tests/test_lua_game_pacman.py -q` |
| C3 | `yate/extensions/sokoban.lua`, `tests/test_lua_game_sokoban.py` | `pytest tests/test_lua_game_sokoban.py -q` |
| C4 | `yate/extensions/nethack.lua`, `tests/test_lua_game_nethack.py` | `pytest tests/test_lua_game_nethack.py -q` |

Each task brief must give: §7 corresponding spec + 6.2/6.3 contract + frozen copy + reuse the fake api from `tests/test_lua_games_support.py`, and **only modify its own two files**.

### Wave D: Lua Lint (can run in parallel with C)

- Dedicated files: `tools/lint_lua.py` (new), `tests/test_lua_lint.py` (new)

- Check items: lupa syntax compile, Tab/trailing whitespace/line length ≤100/trailing newline/no CRLF, forbid `print(` `io.` `os.execute` `os.exit` `dofile` `loadfile`, top-level bare global assignment allowlist (`yate` `api` `mod` `setup` `teardown`), `require("x")` only allows `yate` and `lib/*.lua` stems.

- Acceptance:

  ```powershell

  .venv\Scripts\python.exe tools/lint_lua.py

  .venv\Scripts\python.exe -m pytest tests/test_lua_lint.py -q

  ```

### Wave E: Tetris Refactor + Docs (depends on B/C copy finalization)

- Dedicated files: `yate/extensions/tetris.lua`, `tests/test_lua_tetris.py`, `yate/docs/extensions.en.md`, `yate/docs/extensions.zh.md`, `yate/docs/games.en.md` (new), `yate/docs/games.zh.md` (new), `CHANGELOG.md`, `CHANGELOG.zh.md`

- Output: tetris runs on the engine with unchanged behavior (all existing assertions green except copy) + high-score persistence; bilingual manuals cover gameplay/controls/save structure/lint/engine module contract.

- Acceptance:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_lua_tetris.py tests/test_lua_engine.py -q

  .venv\Scripts\python.exe tools/lint_lua.py

  ```

### Wave F: Final Gate (lead agent runs personally)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-report=term-missing --cov-fail-under=75

.venv\Scripts\python.exe tools/lint_lua.py

.venv\Scripts\python.exe -m yate --diag

```

## 9. Test Matrix (spec → evidence)

| Spec | Test |
|---|---|
| `api.data` path safety / atomic write / missing file | `tests/test_data_store.py` |
| Lua surface and Python surface in sync, `data.*` registered | `tests/test_lua_defs.py` |
| `api.data` bridge forwarding | `tests/test_extension_bridges.py` |
| JSON round-trip, store bad-file fallback, scores top 5, dispatch copy, single-instance guard | `tests/test_lua_engine.py` |
| Shared module `require("game_engine")` preloading | `tests/test_lua_engine.py` (real runtime) + `tests/test_extension_bridges.py` (loader side) |
| snake turn/eat/self-collision/high score | `tests/test_lua_game_snake.py` |
| pacman pellet eat / power-pellet ghost eat / ghost bump loses life / level clear | `tests/test_lua_game_pacman.py` |
| sokoban box push / undo / level-clear advance / level resume | `tests/test_lua_game_sokoban.py` |
| nethack move/attack / pick up / descend / death clears save / load & resume | `tests/test_lua_game_nethack.py` |
| tetris no regression + high score | `tests/test_lua_tetris.py` |
| Lua code passes lint (0 issues on real files + violation samples must be reported) | `tests/test_lua_lint.py` |

## 10. Risks and Rollback

| Risk | Impact | Mitigation |
|---|---|---|
| nerd font not installed → private-use area shows tofu | NetHack unreadable | `ascii` fallback + docs make it explicit; glyph table centralized in one place |
| private-use-area glyphs counted as double-width on some terminals → grid misalignment | display rows misaligned | only use "single-width private-use-area" code points; `ascii` fallback as safety net |
| writing nethack save every turn | single-frame IO | file < 4 KB, atomic write; `store.save` failure silently counts and degrades to "save on exit" |
| sub-agent output doesn't meet spec | rework | Wave B delivers fake api and assertion prefixes first; lead agent reviews item-by-item and reruns its tests |
| `pyright strict` errors on new Python modules | gate red | new code follows §3/§4 spec with full annotations; `Any` only at lupa boundary with a reason |
| new `yate/extensions/lib/` mistakenly loaded as an extension | startup error | only glob top level (Fact 1); `tests/test_lua_engine.py` asserts lib produces no LoadedExtension |

Rollback: all changes are concentrated in 3 Python files + 2 API wrappers + 1 new L0 module + 7 Lua files + docs; a single `git revert` commit returns to the "tetris only" state (`tetris.lua` refactor and engine committed together).

## 11. Architecture Compliance

| Clause | Conclusion |
|---|---|
| R1 / R5 / R6 / R7 | not involved; no new Protocol, no `TYPE_CHECKING` |
| R3 / R4 / R13 | `data_store.py` belongs to L0 (`services/*`), doesn't import `editor_view`; canvas render contract unchanged, theme still belongs to components |
| R11 | no new `flows` module, doesn't touch `UI_FROZEN_FILES` |
| R14 | only exposes `DataExtensionBridge` on the facade (the 14-name frozen list is **not expanded**: `ExtensionAPI.data` is a property, not in the facade `__all__`; during execution, the actual assertions in `tests/test_architecture.py` are authoritative) |
| §3.5 package-root laziness | `services/` doesn't re-export; `data_store` is a standalone module, imported by absolute path |
| §3.7 file size 800 lines | `data_store.py` < 200 lines, `bridges.py` currently 631 lines + ~60 still < 800; `game_engine.lua` target < 700 lines (`tests/test_architecture.py` only scans `.py`, Lua is not under the threshold guard, but self-disciplines to the same standard) |
| §6 35 guard cases | expected all green; `test_extension_machinery_hides_behind_facade` only forbids direct submodule imports, `api.data` goes through the facade |
| misc §4 | all in-code comments and docstrings in English; doc body in Chinese |

## 12. Pending Decisions / Deviation Register

1. tetris's existing `:game` copy (`usage: :game tetris`, etc.) will become package-level copy; the 3 assertions in `tests/test_lua_tetris.py` are updated accordingly (`tests/test_lua_tetris.py:239-262`) — this is a spec change, not a regression.

2. `LUA_SURFACE` / `PYTHON_SURFACE` in `tests/test_lua_defs.py` are frozen sets; this task expands them per plan with `data.read/write/remove/list` and `data` (single source of truth remains `_yate.lua`).

3. `PRINT_EXEMPT_SITES` in `tests/test_architecture.py` does not include `tools/` (`tools/` is not in the print scan surface), so the CLI output of `tools/lint_lua.py` is unaffected.

4. Player name comes from the OS username; to fix a name, use `:game player <name>`.

5. **Sokoban levels 8 → 6** (original plan §7): only include 5 confirmed-solvable public Microban levels + 1 tutorial level; `LEVELS` length is the level count (see [Wave E sub-plan §3](games-pack-plans/games-pack-sokoban-plan-e.md)).

6. **NetHack glyph toggle key `v`** (original plan wrote `:game nethack ascii`): the dispatcher only parses one game word, and toggling glyphs in-game better fits the "don't expand command syntax" constraint (see [Wave F sub-plan §5](games-pack-plans/games-pack-nethack-plan-f.md)).

7. **Engine glyph surface consolidated into `engine.utf8_char(code)`**: glyph semantics belong to nethack itself; the engine doesn't carry game vocabulary (original §6.2 `engine.glyphs(kind)` is voided).

8. **CHANGELOG is generated by tool** (`python -m tools.changelog generate`), not hand-edited (file header already states `do not edit by hand`, see [Wave I sub-plan §5](games-pack-plans/games-pack-docs-plan-i.md)).

9. The sub-plan renamed the test scaffold from `tests/test_lua_games_support.py` to `tests/lua_game_harness.py` (avoid the `test_` prefix being collected as a test case file by pytest).

## 13. Implementation Results and Retrospective (2026-10-20 final backfill)

### 13.1 Status

Waves A-I all complete: the lead agent completed A/B/G/H/I and all reviews; execution sub-agents completed C/D/E/F (`plan-executor`, `bypassPermissions`, each only modifying its own two files). Branch `feat/games-pack` has 11 commits total (plan & rules, A, B, C, D, E, F+G, H, I+changelog, review fixes, residue cleanup).

### 13.2 Gate Measurements (worktree `../yate-games`, all exit codes 0)

| Command | Result |
|---|---|
| `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| `.venv\Scripts\python.exe -m pytest tests/` | `2757 passed, 9 skipped in 230.73s` |
| `pytest tests/test_architecture.py` | `36 passed` |
| `pytest tests/ --cov=yate --cov-branch` | `TOTAL 91.98%`, `Required test coverage of 75% reached` |
| `python tools/lint_lua.py` | `0 issue(s)` |
| `python -m yate --diag` | normally outputs diagnostic header (no extension load errors) |
| `python -m tools.changelog generate` | wrote back 4 artifacts (bilingual CHANGELOG + built-in resource copies) |

New/rewritten file sizes (lines, `splitlines()` basis): `data_store.py` 117, `lint_lua.py` 274, `lib/game_engine.lua` 488, `lib/engine_json.lua` 347, `lib/engine_layout.lua` 139, `games.lua` 34, `snake.lua` 464, `pacman.lua` 766, `sokoban.lua` 611, `nethack.lua` 786, `tetris.lua` 633, `games.en.md` 370, `games.zh.md` 347, `tests/lua_game_harness.py` 313.

Lua side self-checked against the 800-line self-discipline line in §3.7: all within threshold (nethack 786 is closest).

### 13.3 Review Conclusion Handling (`code-review-expert`)

| # | Severity | Conclusion | Handling |
|---|---|---|---|
| 1 | major | sokoban `solved` one-way set: pushing a box off the target or undoing the clear step still counts as cleared, `n` can skip | **fix**: add `sync_solved()` (shared by move/undo, bidirectionally syncs `solved` + `completed` + save); add 3 tests |
| 2 | major | snake HUD `best` only refreshes at start; breaking the record this round still shows the old value | **fix**: refresh `state.best` in real time in the eat branch; add assertion |
| 3 | major | nethack `apply_save` doesn't validate whether the landing spot/entities are walkable | **fix**: player cell must be walkable, monsters avoid out-of-bounds/walls/overlap, items avoid walls; add tests |
| 4 | major | `lib/game_engine.lua` 926 lines exceeds the 800-line self-discipline line, and Lua is not in the size-guard scan surface | **fix**: split into `game_engine` (488) + `engine_json` (347) + `engine_layout` (139), `game_engine` re-exports; guard scan surface stays `.py` (Lua self-discipline) |
| 5 | major | pacman ghosts "stay at injection cell" after losing a life | **rejected after review**: `reset_positions` already rebuilds `state.ghosts` wholesale, `spawn_positions` derives from the current maze; this is by design, code unchanged (evidence `pacman.lua:268-291`) |
| 6 | minor | sokoban help line abbreviated `restart` to `rst`, inconsistent with docs | **fix**: change to two lines of full key names (`u undo  r restart` / `n next  p pause`), canvas 23x16 → 23x17, tests synced |
| 7 | minor | missing "undo after clear" case; asymmetry between `encode({})` and `decode("[]")` has no assertion | **fix**: add three cases for undo-after-clear, push-off-target, and empty-table encoding; docs state this asymmetry |
| 8 | minor | test fake always succeeds on write, masking the "save fails every turn" path | **fix**: `FakeData.fail_writes` + nethack case (one prompt, turn not interrupted) |
| 9 | minor | doc example induces readers to copy the "don't maintain best" style | **fix**: change Chinese/English examples to `state.best = math.max(...)`, and add two key points (empty-table encoding, best maintained by the game) |

### 13.4 Other Deviations from Plan (found during implementation, all with empirical basis)

1. **`plan-architect-designer` sub-agent produced nothing**: spawn reported `Model "qwen-3.7-plus" not found` (the model in the definition file's frontmatter is unregistered and can't be overridden by spawn args); per the fallback in `task-orchestration.md` §1.3.5: **the lead agent personally completed the [plan]** (main plan + 10 sub-plans).

2. **Planned sample maze unusable**: when Wave D landed, a script check found the original 21x19 maze had 2 rows of width 20 and 1 unreachable pellet; per "change maze not tests", corrected to 21x19 with 205/205 pellets connected.

3. **nethack `load_state` additionally accepts a JSON string**: lupa passes nested Python lists as POBJECT, `#table` errors; JSON is isomorphic with the save and goes through the same `apply_save` path, pure Lua calls are unaffected.

4. **`.gitignore` adds `!yate/extensions/lib/`**: the repo's general `lib/` (C extension artifacts) rule would swallow the new directory; without unblocking it the shared module can't enter the repo; only whitelist this path, other `lib/` rules unchanged.

5. **Clean up sub-agent residue**: empty file `100` (redirection artifact) and `old_tetris.lua` (old tetris backup) were deleted; the latter in a separate `chore` commit.

6. **sokoban canvas 23x16 → 23x17**: to fit two lines of full help key names (21 columns can't fit four full words).

### 13.5 Leftovers (out of scope for this task)

- The 800-line threshold for Lua files is currently only self-discipline, not in the `tests/test_architecture.py` guard surface; to include it would require the rule text and guard to expand in sync (this round only registered it, rules unchanged).

- `python -m tools.changelog check --require-zh` is still red on this branch (many historical entries lack Chinese translations, unrelated to this task, not handled).
