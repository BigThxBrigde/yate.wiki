# Wave E: Sokoban (`sokoban.lua`)

Parent: [overview.md](overview.md) | Depends on: [engine contract](games-pack-engine-plan-b.md) §3 | Exclusive files:

`yate/extensions/sokoban.lua`、`tests/test_lua_game_sokoban.py`

## 1. Objective

`:game sokoban` opens a Sokoban game with "blue walls + brown wooden boxes + yellow player" (reference image: blue square walls, brown boxes, yellow character), with multiple built-in levels, supporting undo, restart, and level progression upon completion; **level count and completion list are persisted**, so reopening the editor resumes where left off.

## 2. Screen (canvas 23 x 18)

```

┌─ sokoban ───────────┐   row 1

│                     │   row 2..13  level area 12 rows x 21 cols (pad with spaces if short)

│     ██████          │

│     █ ▣  █          │

│     █ @  █          │

│     ██████          │

│                     │

│                     │

│                     │

│                     │

│                     │

│                     │

│                     │

│ level 1/6  moves 0  │   row 14  HUD

│ u undo  r restart  n next  p pause │   row 15 help

└─────────────────────┘   row 16? -> final: rows = 16

```

**Final dimensions**: `cols = 23`, `rows = 16`; inner width 21; level area fixed at **21 x 12** (top-left aligned, pad with spaces if short, overflow treated as a level data error). Row 14 = HUD, row 15 = help, row 16 = bottom border.

### Glyphs and colors (1 char/cell)

| Semantics | Character | Palette |

|---|---|---|

| Wall | `█` | `#4a90d9` (blue) |

| Box | `▣` | `#8d5524` (brown) |

| Box on goal | `▩` | `#7bd88f` (green) |

| Goal | `◎` | `#bdbdbd` (gray) |

| Player | `☻` | `#ffd54f` (yellow) |

| Player on goal | `☻` | `#7bd88f` (green) |

| Floor | `` | — |

> Glyph lexicon see [overview §3.5](overview.md); corridor/floor texture may use `░` to represent the goal cell background (optional polish, but must ensure 1 char/cell without breaking the grid).

> The level area contains multi-byte characters such as `█ ▣ ▩ · @`; **do not** use `engine.frame` (byte-based padding will misalign); use `engine.box_top` / `engine.box_bottom` to assemble the top/bottom borders, and pad each row's content with spaces according to `#row` (character count) yourself.

## 3. Level data (6 built-in levels)

`LEVELS` is an array of arrays of strings; character set: `#` wall, `` floor, `$` box, `.` goal, `@` player, `*` box on goal, `+` player on goal. **Each level must satisfy**: exactly 1 player, number of boxes == number of goals, and out-of-bounds reads are treated as walls.

Levels 1-5 are taken from the public Microban level set (1-5, copied verbatim), and level 6 is a single-move-solvable tutorial level:

```lua

local LEVELS = {

  { -- 1

    "####",

    "# .#",

    "#  ###",

    "#*@  #",

    "#  $ #",

    "#  ###",

    "####",

  },

  { -- 2

    "######",

    "#    #",

    "# #@ #",

    "# $* #",

    "# .* #",

    "#    #",

    "######",

  },

  { -- 3

    "  ####",

    "###  ####",

    "#     $ #",

    "# #  #$ #",

    "# . .#@ #",

    "#########",

  },

  { -- 4

    "########",

    "#      #",

    "# .**$@#",

    "#      #",

    "#####  #",

    "    ####",

  },

  { -- 5

    " #######",

    " #     #",

    " # .$. #",

    "## $@$ #",

    "#  .$. #",

    "#      #",

    "########",

  },

  { -- 6 (tutorial level: push right two cells)

    "#######",

    "#     #",

    "#     #",

    "# @$. #",

    "#     #",

    "#######",

  },

}

```

> Deviation from the master plan: the master plan stated "8 built-in levels", but this sub-plan finalizes **6 levels** (5 public levels + 1 tutorial level), because: only levels confirmed solvable are included, preferring fewer over broken; the length of `LEVELS` is the level count, and more can be added later.

## 4. Rules

| Item | Rule |

|---|---|

| Move | Arrow keys / hjkl / wasd; if the target cell is a wall or box (cannot push) → no operation, **step not counted** |

| Push box | Player faces a box and the cell beyond the box is floor/goal → player moves into the box cell, box shifts one cell forward; count `moves+1`, `pushes+1` |

| Undo | `u` steps back one move (player position + pushed box position); stack limit 200, discard oldest when exceeded |

| Restart | `r` resets the current level (steps cleared, undo stack cleared, level initial layout reloaded) |

| Clear detection | All goal cells have a box on them → `solved = true`, HUD shows `solved!  n next` |

| Next level | `n` only when `solved`; pressing `n` again on the last level → screen shows `all levels cleared`, `r` restarts from level 1 |

| Pause | `p` freezes input (only `p` / `r` / `escape` allowed), screen shows `paused` |

## 5. Persistence (`games/sokoban.json`)

```json

{"version":1,"level":3,"completed":[1,2],"moves":120,"pushes":30}

```

- Write timing: level progression, `on_close`, `teardown`;

- Read timing: `setup` / startup; `level` clamped within `1..#LEVELS`; `completed` deduplicated and sorted ascending;

- On reading bad JSON → `level = 1`, `completed = {}`, accumulated steps reset to zero, and show one `yate.message` notice;

- HUD shows the count of `completed` (`done 2`).

## 6. Module table and test seams

```lua

setup / teardown / snapshot

load_level(n)        -- skip to level n (clamp out-of-bounds), preserve completed

snapshot()

```

`snapshot()` fields:

| Field | Type | Description |

|---|---|---|

| `level` | number | current level (1-based) |

| `total` | number | total levels |

| `moves` / `pushes` | number | this level's steps / pushes |

| `solved` | boolean | whether this level is completed |

| `paused` | boolean | paused |

| `player_x` / `player_y` | number | 1-based coordinates within the level area |

| `boxes` | array | array of `{x, y, on_goal}` |

| `goals` | number | total goals |

| `completed` | array | cleared level numbers |

| `undo_depth` | number | undo stack depth |

## 7. Tests `tests/test_lua_game_sokoban.py`

| No. | Case | Assertion |

|---|---|---|

| 1 | `test_game_sokoban_opens_the_level_canvas` | canvas 23x16; first row of frame contains `sokoban`; HUD contains `level 1/6` |

| 2 | `test_builtin_levels_are_well_formed` | each level: exactly 1 player, boxes == goals, row width ≤ 21, row count ≤ 12 |

| 3 | `test_walk_moves_the_player_once` | level 6 move left one step → `player_x` decreases by 1, `moves == 1` |

| 4 | `test_pushing_a_box_onto_a_goal_marks_it_solved` | level 6 press `right` twice → `solved == true`, `pushes == 2` |

| 5 | `test_box_against_a_wall_does_not_move` | create a dead corner (level 1) push box into wall → box and player both don't move, `moves` doesn't increase |

| 6 | `test_undo_restores_the_previous_position` | after one push `u` → player/box position restored, `moves` reverts |

| 7 | `test_undo_at_start_is_a_no_op` | at start `u` → state unchanged, `undo_depth == 0` |

| 8 | `test_restart_restores_the_level_layout` | after a few steps `r` → `moves == 0`, boxes return to initial cells |

| 9 | `test_next_level_only_after_solving` | press `n` while unsolved → still level 1; after solving press `n` → `level == 2` |

| 10 | `test_progress_is_saved_and_resumed` | after solving level 1 close → `sokoban.json` `{level:2, completed:[1]}`; re-`setup` → level 2 |

| 11 | `test_last_level_cleared_reports_and_restarts` | after `load_level(6)` solve level press `n` → screen contains `all levels cleared`; `r` → `level == 1` |

| 12 | `test_moves_and_pushes_accumulate_across_levels` | after solving level 1 entering level 2, saved `moves` equals sum of both levels |

## 8. Acceptance commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_lua_game_sokoban.py -q

.venv\Scripts\python.exe tools/lint_lua.py yate/extensions/sokoban.lua

```

## 9. Risks and constraints

- Multi-byte glyphs must not participate in byte slicing: always assemble rows with `table.concat(cells)`, and use `#cells` for the count when padding.

- Undo must save both "player's old cell + box's old cell" simultaneously, otherwise push-undo will misalign.

- Only modify the two exclusive files; report missing engine capabilities to the main agent.
