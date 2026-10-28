# D-Wave: Pac-Man (`pacman.lua`)

Parent: [overview.md](overview.md) ｜ Dependency: [engine contract](games-pack-engine-plan-b.md) §3 ｜ Exclusive files:

`yate/extensions/pacman.lua`、`tests/test_lua_game_pacman.py`

## I. Goal

` :game pacman ` opens a Pac-Man game featuring "deep blue maze + pellets + 4 colored ghosts" (reference image: deep blue walls, white/yellow pellets, four-colored ghosts, yellow Pac-Man at the bottom), supporting eating ghosts via power pellets, losing lives, clearing levels, and saving high scores (including the creator).

## II. Screen (canvas 21 x 23)

```

┌───────────────────┐   row 1   top border（21 宽）

│###################│   row 2   \

│#........#........#│          │ 迷宫 21 行 x 19 列

│...                │          │

│###################│   row 22 /

└───────────────────┘   row 23 bottom border

```

- `cols = 21`、`rows = 23`; the maze `M` has 21 rows and 19 columns, and must be enclosed by `#` on all sides.

- Grid: `"│" .. maze_row .. "│"` (maze rows use only **single-byte** characters → byte width = display width 19).

- Status bar: `session:status("score " .. score .. "  lives " .. lives .. "  level " .. level .. "  best " .. best)`.

- Overlay text (death / level clear): written on the middle row of the maze, keeping a width of 19 bytes (`game over` / `press r` / `level cleared`).

### Palette

Screen glyphs (**render layer**, non-ASCII; glyph lexicon in [overview §3.5](overview.md)):

| Semantic | Glyph | Palette |
|---|---|---|
| Wall | `█`（block） | `#1e3a8a` |
| Pellet | `·`（dot） | `#f5f5dc` |
| Power Pellet | `●`（big_dot） | `#f5f5dc` |
| Ghost Gate | `▒`（light） | `#f5f5dc` |
| Pac-Man | `◉`（coin） | `#ffd54f` |
| Ghost 1-4 | `▲`（tri） | `#e53935` / `#f06292` / `#4dd0e1` / `#ffb74d` |
| Frightened Ghost | `◆`（diamond） | `#64b5f6` |
| Eaten Eyes | `◌`（ring） | `#f5f5dc` |

```lua

palette = {

  ["█"] = "#1e3a8a", ["·"] = "#f5f5dc", ["●"] = "#f5f5dc", ["▒"] = "#f5f5dc",

  ["◉"] = "#ffd54f", ["▲"] = "#e53935", ["◆"] = "#64b5f6", ["◌"] = "#f5f5dc",

}

```

> Ghost color distinction: the four ghosts share the `▲` glyph, which cannot be distinguished by switching palettes at render time (palette maps glyph→color),

> so the ghosts use 4 distinct glyphs: `▲` (red) / `△` (pink) / `▴` (cyan) / `▵` (orange);

> frightened state uses `◆` uniformly, eyes use `◌`. The render function selects the glyph for each ghost based on its `mode`.

Maze character set: `#` wall, `.` pellet, `o` power pellet, `-` ghost gate, `` empty (impassable), `P` player spawn,

`G` ghost-house interior space (converted to empty at runtime). **The only passable characters other than `P`/`G` are `. o ' '`.**

## III. Maze Data

`M` must be a string array of 21 rows × 19 columns, satisfying:

1. Rows 1 and 21, and columns 1 and 19 of every row, are all `#`;

2. Pac-Man can reach all pellets (test asserts connectivity via BFS: the count of reachable `.`/`o` from spawn == total count of `.`/`o`);

3. Exactly 1 `P`, and at least 2 power pellets `o`;

4. The ghost house is enclosed by `G` forming a space of at least 2×2, with its entrance being a single `-`.

Initial maze (may be adopted directly, but the above 4 conditions **must** be validated by tests; if not satisfied, modify the maze rather than the tests):

```

###################

#........#........#

#o##.###.#.###.##o#

#.................#

#.##.#.#####.#.##.#

#....#...#...#....#

####.###.#.###.####

#..#.....#.....#..#

#..#.##.....##..#.#

#....#..GGG..#....#

####.#.G-G.#.#####.#

#....#..GGG..#....#

#..#.##.....##..#.#

#..#.....#.....#..#

####.###.#.###.####

#....#...#...#....#

#.##.#.#####.#.##.#

#o...............o#

#.##.###.#.###.##.#

#.........P........#

###################

```

> When implementing, first verify with a script that each row is 19 characters and all 4 invariants above hold before finalizing.

## IV. Rules

| Item | Rule |
|---|---|
| Speed | Pac-Man moves one tile every `PAC_EVERY = 4` ticks; ghosts move one tile every `GHOST_EVERY = 5` ticks; frightened ghosts every `7` ticks |
| Buffered turn | On reaching a new tile: adopt the requested direction if passable; otherwise continue in the current direction if passable; otherwise stop |
| Scoring | Pellet +10, power pellet +50, ghost `200 * 2^n` (n = number already eaten during this fright, 0..3), level clear +500 |
| Power Pellet | `fright_ticks = 60`; during this period all ghosts have `mode = "fright"`, and each one switches to `"eyes"` after being eaten once |
| Ghost AI (chase) | Among passable neighbors (no reversing) pick the one with the smallest Manhattan distance to the player; ties broken in fixed order `up, left, down, right` |
| Ghost AI (fright) | Same as above but pick the **largest distance** (away from the player) |
| Ghost AI (eyes) | Target is the ghost-house entrance `-` tile; upon arrival `mode = "chase"` and respawn from inside the house |
| Lose life | Pac-Man shares a tile with a chase/fright ghost → `lives-1`, reset both positions (pellets retained), `fright_ticks = 0` |
| Level clear | All pellets + power pellets cleared → `level+1`, maze pellets restored, `best` updated, game continues |
| Death | `lives == 0` → overlay `game over` / `press r`; `r` restarts from level 1 |
| Pause | `p` freezes all timers |

## V. Persistence (`games/pacman.json`)

```json

{"version":1,"player":"alice",

 "high_scores":[{"score":1240,"player":"alice","at":"2026-10-20T21:40:00"}],

 "stats":{"games":4,"levels":2}}

```

- Written once at game end (`lives == 0`) and once on `on_close`; `stats.levels` accumulates the number of levels cleared this session.

## VI. Module Table and Test Seams

```lua

setup / teardown / snapshot

set_seed(n)          -- spare (this game's AI has no randomness; determinism must still be guaranteed)

set_maze(rows)       -- test injects a small maze (nil restores built-in); auto re-parses after injection

set_state(t)         -- test injects a game state: {score, lives, level, pac={x,y,dir}, ghosts={{x,y,mode}}}

```

`snapshot()` fields:

| Field | Type | Description |
|---|---|---|
| `score` / `lives` / `level` | number | game state |
| `pellets` | number | remaining total pellets + power pellets |
| `pac_x` / `pac_y` | number | 1-based maze coordinates |
| `pac_dir_x` / `pac_dir_y` | number | current direction |
| `fright_ticks` | number | remaining fright ticks |
| `ghosts` | array | each item `{x, y, mode}`, fixed order (red/pink/cyan/orange) |
| `alive` / `paused` | boolean | state |
| `best` | number | high score |

## VII. Tests `tests/test_lua_game_pacman.py`

| # | Case | Assertion |
|---|---|---|
| 1 | `test_game_pacman_opens_the_maze_canvas` | canvas 21x23; first frame contains `┌` border and `#`; status bar contains `score 0` |
| 2 | `test_builtin_maze_meets_the_contract` | 21x19, border all walls, exactly 1 `P`, `o` ≥ 2, all pellets connected |
| 3 | `test_pacman_moves_one_tile_per_interval` | press `left`, `tick(4)` → `pac_x` decreases by 1 |
| 4 | `test_pellet_is_eaten_and_scored` | after first step `pellets` decreases by 1, `score == 10` |
| 5 | `test_power_pellet_sets_fright_mode` | use `set_maze` to place adjacent `o` → `fright_ticks > 0` and ghosts `mode == "fright"` |
| 6 | `test_frightened_ghost_is_eaten_and_scored_200` | ghost adjacent + frightened → eating ghost `score += 200`, that ghost `mode == "eyes"` |
| 7 | `test_ghost_collision_costs_a_life` | ghost adjacent (not frightened) → `lives == 2`, position reset |
| 8 | `test_last_life_ends_the_game_and_r_restarts` | `lives == 1` then collide → `alive == false` and screen contains `press r`; after `r` `lives == 3`, `level == 1` |
| 9 | `test_clearing_all_pellets_advances_the_level` | small maze with 1 pellet → after eating `level == 2`, `score` includes +500 bonus |
| 10 | `test_pause_freezes_every_clock` | after `p` `tick(40)` → `pac_x/pac_y` unchanged |
| 11 | `test_high_score_saved_with_player_and_games` | after game end `pacman.json`'s `high_scores[0]`, `stats.games == 1` |
| 12 | `test_relaunch_shows_saved_best` | re-setup → `snapshot().best` equals the saved value |

## VIII. Acceptance Commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_lua_game_pacman.py -q

.venv\Scripts\python.exe tools/lint_lua.py yate/extensions/pacman.lua

```

## IX. Risks and Constraints

- Maze rows must be **pure ASCII** (`engine.frame` is not involved, but byte width is used for overlay text).

- Ghost movement must be strictly deterministic (no `math.random`), with a fixed tie-breaking order, otherwise tests will be flaky.

- Only modify the two exclusive files; report any missing engine capabilities to the main agent.
