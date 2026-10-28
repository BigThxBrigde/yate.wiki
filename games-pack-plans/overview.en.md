# games-pack Sub-plan Overview

Main plan: [../games-pack-plan.md](../games-pack-plan.md). This directory is split, following the order "common parts → individual games → tools → docs",

into 9 sub-plans, each with its own exclusive file list and copy-pasteable acceptance commands, for the main agent and execution sub-agents to claim respectively.

## 1. Sub-plan Index and Waves

| Wave | Sub-plan | Topic | Exclusive Files | Executor |
|---|---|---|---|---|
| A | [games-pack-data-api-plan-a.md](games-pack-data-api-plan-a.md) | Python pipeline: `data_store` + `api.data` + shared Lua module preload | `yate/services/data_store.py`, `lua/{library,runtime}.py`, `loader.py`, `bridges.py`, `api.py`, `_yate.lua`, `_yate.d.lua`, `tests/test_data_store.py`, `tests/test_lua_defs.py`, `tests/test_extension_bridges.py` | Main agent |
| B | [games-pack-engine-plan-b.md](games-pack-engine-plan-b.md) | Common engine `game_engine.lua` + package entry `games.lua` + test harness | `yate/extensions/lib/game_engine.lua`, `yate/extensions/games.lua`, `tests/lua_game_harness.py`, `tests/test_lua_engine.py` | Main agent |
| C | [games-pack-snake-plan-c.md](games-pack-snake-plan-c.md) | Snake | `yate/extensions/snake.lua`, `tests/test_lua_game_snake.py` | Execution sub-agent |
| D | [games-pack-pacman-plan-d.md](games-pack-pacman-plan-d.md) | Pac-Man | `yate/extensions/pacman.lua`, `tests/test_lua_game_pacman.py` | Execution sub-agent |
| E | [games-pack-sokoban-plan-e.md](games-pack-sokoban-plan-e.md) | Sokoban | `yate/extensions/sokoban.lua`, `tests/test_lua_game_sokoban.py` | Execution sub-agent |
| F | [games-pack-nethack-plan-f.md](games-pack-nethack-plan-f.md) | NetHack (nerd icon) | `yate/extensions/nethack.lua`, `tests/test_lua_game_nethack.py` | Execution sub-agent |
| G | [games-pack-tetris-plan-g.md](games-pack-tetris-plan-g.md) | Tetris refactor + high score | `yate/extensions/tetris.lua`, `tests/test_lua_tetris.py` | Main agent |
| H | [games-pack-lint-plan-h.md](games-pack-lint-plan-h.md) | Lua lint tool | `tools/lint_lua.py`, `tests/test_lua_lint.py` | Main agent (can run in parallel with C/D/E/F) |
| I | [games-pack-docs-plan-i.md](games-pack-docs-plan-i.md) | Bilingual docs + CHANGELOG | `yate/docs/games.{en,zh}.md`, `yate/docs/extensions.{en,zh}.md`, `CHANGELOG{,.zh}.md` | Main agent |

## 2. Dependencies and Parallelism

```mermaid
flowchart LR
    A["A data-api"] --> B["B engine"]
    B --> C["C snake"]
    B --> D["D pacman"]
    B --> E["E sokoban"]
    B --> F["F nethack"]
    C --> G["G tetris + copy finalization"]
    D --> G
    E --> G
    F --> G
    A --> H["H lint (can run in parallel with C-F)"]
    G --> I["I docs"]
    H --> I
    G --> F2["F wave: full gate"]
    I --> F2
```

- **Zero file overlap among C/D/E/F**, can be dispatched in parallel batches of 2 (hard cap 6, practice 2~3); within the same batch, mutual file edits are forbidden.

- A must precede B: the engine's `store/scores/player` depends on `yate.data.*`.

- G must wait until C/D/E/F are all landed: the `games.lua` available-games list copy (`available: nethack pacman snake sokoban tetris`)

  requires all five games to be registered, otherwise assertions may intermittently fail.

- H is independent: only depends on files existing (run against A/B products first, re-run once C-F land).

## 3. Frozen Contract (observed by all sub-plans; changes must first update this overview)

### 3.1 `yate.data` (produced by wave A)

```lua
yate.data.read(name)          -- string | nil
yate.data.write(name, text)   -- boolean
yate.data.remove(name)        -- boolean
yate.data.list(prefix)        -- python list (0-based)
```

### 3.2 `game_engine` (produced by wave B; games may only use these members)

```lua
engine.json.encode(v) / engine.json.decode(text) -> v, err
engine.store(name) -> { load(), save(v)->boolean, clear()->boolean }
engine.scores(name) -> { entries(), best(), add(score)->rank|nil }
engine.player() / engine.set_player(name)
engine.register(name, launch) / engine.available() / engine.dispatch(args)
engine.open(spec) -> session | nil
session.paint() / session.status(text) / session.close() / session.name
engine.box_top(title, inner) / engine.box_bottom(inner)
engine.center(text, width) / engine.pad(text, width)
engine.frame(title, inner, lines) / engine.panel(title, width, lines)
engine.direction(key) -> dx, dy | nil
engine.rng(seed) -> { int(n), pick(t), state(), set(n) }
engine.utf8_char(code) -> string | nil
engine.trim(s) / engine.rep(s, n) / engine.now()
```

> Deviation register (relative to main plan §6.2): the main plan once wrote `engine.glyphs(kind)`; in practice the semantic ownership should belong to **nethack's own glyph table**

> (nerd/ascii pairs), with the engine only providing the `engine.utf8_char(code)` primitive, to avoid the engine knowing game vocabulary.

> Main plan §6.2 is corrected in sync with this overview.

### 3.3 Copy Freeze (tests assert verbatim)

| Scenario | Text |
|---|---|
| `:game` no argument | `usage: :game <name> (games: nethack pacman snake sokoban tetris)` |
| Unknown game | `unknown game: chess (available: nethack pacman snake sokoban tetris)` |
| Already running | `<name> is already running` |
| Player name | `player: alice` |
| Status bar | `escape quits` uniformly appended by `session.status` |

### 3.4 Save Files

`~/.yate/data/games/{profile,snake,pacman,tetris,sokoban,nethack}.json`, all with `"version":1`;

fields see respective sub-plans. Bad JSON must silently fall back to defaults (no exception thrown).

### 3.5 Visual Spec (added 2026-10-20: full Unicode / nerd icons, modern and aesthetically pleasing UI)

> User requirement: **all game UIs uniformly use Unicode graphic characters (box lines, block elements, geometric symbols, nerd icons),

> simple ASCII must not be used as visual elements**; refer to the existing Tetris look (box lines + solid blocks),

> and apply modern upgrades on top of it. ASCII is only allowed as "save semantic characters" and "glyph fallback",

> not as on-screen presentation.

**Shared glyph vocabulary** (`engine.glyph`, exported by the engine; all games must only take glyphs from here):

| Key | Glyph | Purpose |
|---|---|---|
| `tl` / `tr` / `bl` / `br` | `╭` `╮` `╰` `╯` | Rounded corner border (replaces `┌┐└┘`) |
| `h` / `v` | `─` `│` | Horizontal / vertical box line |
| `block` | `█` | Solid block (wall, snake body, block) |
| `shade` / `light` | `▓` `░` | Semi-transparent block (shadow, gradient, target cell texture) |
| `box` / `box_on_goal` | `▣` `▩` | Box / box on goal |
| `goal` | `◎` | Target point |
| `dot` / `big_dot` | `·` `●` | Pellet / power pellet, small marker |
| `player` | `☻` | Character (sokoban; NetHack uses nerd icons) |
| `star` / `heart` / `coin` | `★` `♥` `◉` | High score / lives / coins and energy |
| `tri` / `diamond` / `ring` | `▲` `◆` `◌` | Ghost / frightened ghost / eyes after being eaten |
| `arrow_up/down` | `▲` `▼` | Stair direction hint |

**Unified layout** (consistent across all five games, provided by `engine` helpers):

1. Outer frame: `╭─ <title> ─...─╮` / `╰─...─╯`, leave one space after the title before padding `─`;

2. The right side of the title row may carry an icon (snake `★`, pacman `●`, sokoban `▣`, nethack `☻`, tetris `▩`),

   separated from the title by ` · `;

3. HUD row: `item  value` separated by **3 spaces**, key values left-aligned; prefix high score with `★`, lives as `♥♥♥`;

4. Status bar text unified as `"<state>  escape quits"`;

5. All box lines, blocks, and geometric symbols are **single-width** characters; emoji forbidden (uncontrolled width);

6. Multi-byte glyphs **must not participate in byte slicing**: rows are always joined with `table.concat(cells)`.

**Relationship with existing tetris**: tetris's border is upgraded from `┌─` to `╭─` (same `engine.box_top`),

the rest of the visuals (double-width solid blocks, right-side next/help box) remain unchanged; `tests/test_lua_tetris.py`'s

border assertion is updated accordingly (`┌─ stats` → `╭─ stats`), which is a spec change.

Each game's glyph landing follows the vocabulary in this section; old ASCII visuals like `#` / `.` / `@` written in sub-plans

only continue to be used in the two cases of "save semantic characters" and "ascii glyph fallback".

## 4. File Exclusivity Matrix

| File | Claimed Wave |
|---|---|
| `yate/services/data_store.py` | A |
| `yate/services/extensions/lua/library.py` / `lua/runtime.py` / `loader.py` | A |
| `yate/services/extensions/bridges.py` / `api.py` | A |
| `yate/extensions/_yate.lua` / `_yate.d.lua` | A |
| `yate/extensions/lib/game_engine.lua` / `yate/extensions/games.lua` | B |
| `yate/extensions/snake.lua` / `pacman.lua` / `sokoban.lua` / `nethack.lua` / `tetris.lua` | C / D / E / F / G |
| `tools/lint_lua.py` | H |
| `tests/test_data_store.py`, `tests/test_lua_defs.py`, `tests/test_extension_bridges.py` | A |
| `tests/lua_game_harness.py`, `tests/test_lua_engine.py` | B |
| `tests/test_lua_game_snake.py` / `_pacman.py` / `_sokoban.py` / `_nethack.py` | C / D / E / F |
| `tests/test_lua_tetris.py` | G |
| `tests/test_lua_lint.py` | H |
| `yate/docs/*.md`, `CHANGELOG*.md` | I |

## 5. Gate (wave F, run by main agent personally)

```powershell
.venv\Scripts\python.exe -m pyright yate/ tests/ tools/
.venv\Scripts\python.exe -m pytest tests/ -q
.venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov-branch --cov-report=term-missing
.venv\Scripts\python.exe tools/lint_lua.py
```

Pass criteria: pyright zero diagnostics, pytest all green, coverage ≥ `[tool.coverage.report] fail_under` (75),

lint exit code 0.

## 5·sup. Implementation Status (backfilled 2026-10-20)

All nine waves A-I are **complete**; gate measured: pyright 0 diagnostics, `pytest tests/` 2757 passed / 9 skipped,

coverage 91.98% (threshold 75), `tools/lint_lua.py` 0 issue, architecture guard 36 passed.

Of 5 major review items, 4 fixed, 1 rejected after re-review; 6 deviations registered in main plan §13

([../games-pack-plan.md](../games-pack-plan.md)).

## 6. Definition of Done (DoD)

1. All five games can launch via `:game <name>`, quit with `escape`, restart with `r`;

2. Sokoban/NetHack continue after closing and reopening the editor; other high scores persist across sessions;

3. One valid JSON per game under `~/.yate/data/games/`;

4. Each game has an independent test file and all green; `game_engine.lua` has independent unit tests;

5. `tools/lint_lua.py` reports 0 issues for all Lua in the repo, and is hardened as a gate by `tests/test_lua_lint.py`;

6. Bilingual docs land in pairs (`games.en.md` / `games.zh.md`), extension manual adds `api.data` and shared modules;

7. Full gate exit code 0, plan documents backfilled with real numbers and deviation records.
