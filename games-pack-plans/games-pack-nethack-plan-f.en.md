# Wave F: NetHack (`nethack.lua`, nerd icons)

Parent: [overview.md](overview.md) ｜ Depends on: [engine contract](games-pack-engine-plan-b.md) §3 ｜ Exclusive files:

`yate/extensions/nethack.lua`, `tests/test_lua_game_nethack.py`

## I. Goal

` :game nethack ` opens a **turn-based dungeon**: using **nerd font glyphs** instead of plain ASCII (default),

with an ASCII fallback switch; procedurally generated rooms + corridors, combat, pickup, descending, death, and **floor-save resume**.

## II. Screen (canvas 52 x 22)

```

┌─ nethack ─────────────────────────────────────────┐   row 1

│                                                  │   row 2..19  map 18 rows x 50 cols

│                  (50x18 tiles)                   │

│                                                  │

│ depth 3   hp 8/12   gold 30   turn 210           │   row 20  HUD

│ move/attack arrows  g grab  enter stairs  space wait  r new  v glyphs │  row 21  help

└──────────────────────────────────────────────────┘   row 22

```

- `cols = 52`, `rows = 22`; map is fixed at **50 x 18** (1 glyph per cell, walls around the perimeter).

- Map rows are built with `table.concat(cells)` (multi-byte glyphs), so **do not** use `engine.frame`:

  build your own `"│" .. row .. "│"`, where `row` has a fixed 50 characters (display width guaranteed by the glyph, see §III).

- Status bar: `session:status("depth " .. depth .. "  hp " .. hp .. "/" .. max_hp .. "  gold " .. gold)`.

## III. Glyph table (nerd default / ascii fallback)

Use the nerd column when `engine.utf8_char(code)` is available and `glyphs == "nerd"`, otherwise use the ascii column.

**All code points must fall within the Font Awesome 4 range of Nerd Fonts** (these code points are common across mainstream Nerd Fonts):

| semantic | nerd code point | nerd glyph | ascii |

|---|---|---|---|

| player | `0xf007` | user | `@` |

| wall | `0xf0c8` | square | `#` |

| floor | `0xf111` | circle (dim) | `.` |

| corridor | `0x00b7` | middle dot | `#` |

| stairs | `0xf0ab` | angle-double-down | `>` |

| monster (melee) | `0xf1e4` | paw | `r` |

| monster (strong) | `0xf06d` | fire | `Z` |

| gold | `0xf0d6` | money | `$` |

| potion | `0xf0fc` | flask | `!` |

| weapon | `0xf0e7` | bolt | `)` |

| food | `0xf0f5` | cutlery | `%` |

| gravestone | `0xf0f3` | bell (approx.) | `+` |

The palette assigns colors by **glyph string** (`palette[glyph] = "#rrggbb"`): player `#ffd54f`, wall `#616161`,

floor `#9e9e9e`, stairs `#ffffff`, monster `#e53935`, gold `#ffd54f`, potion `#64b5f6`, weapon `#bdbdbd`,

food `#7bd88f`, gravestone `#bdbdbd`.

> The `v` key toggles between nerd / ascii and writes the choice back to the save (`"glyphs"` field).

## IV. World generation (deterministic)

`depth` and `seed` uniquely determine a floor:

1. `rng = engine.rng(seed)`; number of rooms `4 + rng.int(2)` (4..5);

2. Rooms: placed on a grid within 50x18 (each cell is a 12x8 area from which a room of random width 4..7, height 3..5 is taken), **must not overlap**,

   with at least 1 cell gap between rooms; if it doesn't fit, skip that room (keep at least 3);

3. Corridors: connect adjacent rooms by carving two segments "horizontal first, then vertical" between their center points;

4. Stairs `>` placed on a random floor cell of the **last room**; player spawns in room 1;

5. Monsters: `2 + depth` of them, on random floor cells (not within the player's half-screen); kind by `rng.int`:

   `paw` (hp `2 + depth`, atk 1), `fire` (hp `4 + depth*2`, atk 2), strength scales with depth;

6. Items: `1 + rng.int(3)` of them, on random floor cells; kinds `gold` (amount `5 + rng.int(20)`),

   `potion` (+3 HP), `weapon` (+1 attack, repeatable pickup stacking, cap +5), `food` (+2 HP).

## V. Turns and combat

| action | key | rule |

|---|---|---|

| move | arrow keys / hjkl / wasd | target cell is wall → no-op (no turn consumed); is monster → **attack**; otherwise move |

| attack | same as above (bump monster) | damage `1 + rng.int(3) + weapon`; monster hp ≤ 0 → dies, `rng.int(2)==1` drops gold |

| wait | `space` | consumes one turn |

| pickup | `g` | pick up all items underfoot (gold accumulates; potion/food heal; weapon +1 attack) |

| descend | `enter` | only on stairs cell: `depth+1`, `max_hp+2`, `hp = min(max_hp, hp + 5)`, generate new floor |

| new game | `r` | available after death; clear save, `depth=1`, `hp=max_hp=10`, `gold=0`, `new seed` |

| glyph toggle | `v` | nerd ↔ ascii, written back to save |

Monster action (after player's action): adjacent to player → attack `1 + rng.int(2)` (`fire` uses `2 + rng.int(2)`);

otherwise move one step toward the player (Manhattan-distance greedy; if blocked by a wall, detour along the other axis; if fully blocked, stay put).

Death: `hp <= 0` → clear save, overlay screen with `rest in peace` / `press r`, turns stop.

## VI. Persistence (`games/nethack.json`)

```json

{"version":1,"player":"alice","glyphs":"nerd",

 "save":{"depth":3,"turn":210,"seed":123456,"hp":8,"max_hp":12,"gold":30,"weapon":1,

         "rng":123456789,

         "player_pos":[10,5],

         "floor":["####...", "..."],

         "monsters":[{"x":3,"y":4,"kind":"paw","hp":3}],

         "items":[{"x":5,"y":6,"kind":"gold","amount":12}]}}

```

- **Save once per turn** (file < 4 KB, atomic write); `on_close` / `teardown` saves once more as a fallback;

- On startup, if there is a valid `save` → restore directly (`floor` is a glyph-independent **semantic-char** row: stored using the ASCII semantic set `#`/`.`/`>` etc.,

  mapped to nerd glyphs only at render time — this way `v` toggling won't corrupt the save, nor fail to read back due to a missing font glyph);

- Death / `r` → `store.clear()`;

- Bad JSON → new game and one `yate.message` prompt.

> Key decision: **the save stores only the semantic map (ASCII semantic chars); glyphs are a pure render layer**.

## VII. Module API and test seams

```lua

setup / teardown / snapshot

set_seed(n)          -- fix the random seed for this game (generation + combat)

load_state(t)        -- inject a state directly (same structure as save), for deterministic tests

snapshot()

```

`snapshot()` fields:

| field | type | description |

|---|---|---|

| `depth` / `turn` | number | depth / turn |

| `hp` / `max_hp` / `gold` / `weapon` | number | attributes |

| `player_x` / `player_y` | number | 1-based map coordinates |

| `glyphs` | string | `"nerd"` / `"ascii"` |

| `monsters` | array | `{x, y, kind, hp}` |

| `items` | array | `{x, y, kind}` |

| `alive` | boolean | whether alive |

| `on_stairs` | boolean | whether standing on stairs cell |

| `depth_saved` | boolean | whether a resumable save exists |

## VIII. Tests `tests/test_lua_game_nethack.py`

| # | case | assertion |

|---|---|---|

| 1 | `test_game_nethack_opens_the_map_canvas` | canvas 52x22; first frame contains `nethack`; HUD contains `depth 1`, `hp 10/10` |

| 2 | `test_map_is_deterministic_for_a_seed` | two harnesses same seed → `snapshot()` `player_x/player_y` and monster list match |

| 3 | `test_player_moves_onto_floor` | `load_state` builds open ground → press `right` → `player_x+1`, `turn+1` |

| 4 | `test_wall_blocks_movement_without_a_turn` | wall on right → press `right` → position and `turn` unchanged |

| 5 | `test_bumping_a_monster_attacks_it` | monster adjacent on right, hp=1 → press `right` → monster disappears / count minus 1 |

| 6 | `test_monster_attacks_back_and_can_kill_the_player` | hp=1 + monster adjacent + `space` → `alive == false`, screen contains `rest in peace` |

| 7 | `test_grab_collects_gold_potion_and_weapon` | three items underfoot → `g` → `gold` increases, `hp` rises, `weapon` +1 |

| 8 | `test_enter_on_stairs_descends_and_heals` | standing on `>` → `enter` → `depth == 2`, `max_hp == 12` |

| 9 | `test_enter_off_stairs_does_nothing` | `enter` on non-stairs cell → `depth` unchanged, `turn` unchanged |

| 10 | `test_default_glyphs_are_nerd_icons` | `snapshot().glyphs == "nerd"` and first frame contains any private-use-area glyph (byte > 0x7f) |

| 11 | `test_v_toggles_ascii_glyphs_and_persists` | `v` → `glyphs == "ascii"`, `@` appears in frame; save `glyphs == "ascii"` |

| 12 | `test_turn_state_is_saved_and_resumed` | after two steps close → `nethack.json` has `save`; re-setup → `turn`/`depth`/coords match |

| 13 | `test_death_clears_the_save` | after death `nethack.json` has no `save`; after `r` `depth == 1`, `alive == true` |

## IX. Acceptance commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_lua_game_nethack.py -q

.venv\Scripts\python.exe tools/lint_lua.py yate/extensions/nethack.lua

```

## X. Risks and constraints

- **Glyph width**: use only single-width private-use-area code points; `v` falling back to ASCII is a safety net; do not mix glyphs inline on rows that need byte alignment.

- The save stores only semantic chars; `load_state` and the save structure must be isomorphic (same `from_state` code path).

- Each turn's disk write must `pcall`: a write failure must not interrupt the game (`engine.store.save` already returns `false` as a fallback).

- Only modify the two exclusive files; report missing engine capabilities to the main agent.
