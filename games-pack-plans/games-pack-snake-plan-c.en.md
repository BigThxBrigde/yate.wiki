# Wave C: Snake (`snake.lua`)

Parent: [overview.md](overview.md) ｜ Depends on: [engine contract](games-pack-engine-plan-b.md) §3 ｜ Exclusive files:

`yate/extensions/snake.lua`, `tests/test_lua_game_snake.py`

## 1. Goal

` :game snake ` opens a Snake game ("green block snake + red food + score at top"; reference image:

green block snake, red food, `Score: 28`), supporting turning, growth-and-speed-up on eating, pausing, restart,

and cross-session persistence of the high score (including the creator).

## 2. Screen (canvas 62 x 22)

```

┌─ snake ──────────────────────────────────────────────────────┐   row 1

│ score 0   best 0 (player)   length 3                          │   row 2  HUD

│                                                              │   row 3..20  board 18 rows

│                                                              │

│ ... 30 cols x 18 rows, each cell 2 chars ...                 │

│                                                              │

├─ help: arrows/hjkl/wasd turn  p pause  r restart ─────────────┤   row 21

└──────────────────────────────────────────────────────────────┘   row 22

```

- `cols = 62`, `rows = 22`; inner width 60; play area `x = 1..30`, `y = 1..18`.

- Each cell outputs **2 identical characters** (single-width glyphs, no emoji): snake body `██`, snake head `▓▓`, food `●●`; empty cell is two spaces.

- `palette = { ["█"]="#4caf50", ["▓"]="#c8e6c9", ["●"]="#e53935" }` (**do not** use the `"*"` glyph key;

  glyph vocabulary in [overview §3.5](overview.md): `█` = `block`, `▓` = `shade`, `●` = `big_dot`).

- Border uses `engine.box_top` / `box_bottom` (rounded corners `╭─ snake ─...─╮`), with a `★` icon at the right of the title row.

- Line assembly: `"│" .. line .. "│"`, `line` must be exactly 60 bytes (pure ASCII, safe to pad by bytes).

- Death/pause: overlay text onto the middle rows of the board (`game over` / `press r` / `paused`), keeping 60 bytes when overlaying.

- Status bar: `session:status("score " .. score .. "  best " .. best .. "  length " .. #snake)` (the engine auto-appends `escape quits`).

## 3. Rules

| Item | Rule |
|---|---|
| Initial | Length 3, head `(3,9)`, body `(2,9) (1,9)`, direction right |
| Step | Every `step_ticks` ticks move one cell; `step_ticks = max(3, 10 - floor(score / 50))` |
| Turn | Arrow keys / hjkl / wasd; **reject 180° reversal** and same-direction repeats; otherwise takes effect on the next cell |
| Eat | New head == food: `score += 10`, do not pop tail (grow), regenerate food |
| Food spawn | `rng.int(30), rng.int(18)` retried until not on the snake; `mod.set_food_source(fn)` can inject |
| Death | Hit wall (x<1 or x>30 or y<1 or y>18) or hit self (tail cell allowed when not growing) |
| Pause | `p` toggles; while paused ticks do not step and the screen shows `paused` |
| Restart | `r` resets to a new game at any time (score cleared, speed back to 10 ticks) |
| Death settle | One `scores("snake").add(score)`; `stats.games+1`, `stats.best_length = max(.., #snake)` written back |
| Close | `on_close` saves the high score and stats (silent on failure) |

## 4. Persistence (`games/snake.json`)

```json

{"version":1,"player":"alice",

 "high_scores":[{"score":28,"player":"alice","at":"2026-10-20T21:30:00"}],

 "stats":{"games":3,"best_length":12}}

```

Read: on startup `store.load()` takes `high_scores[1].score` as the HUD `best`, `high_scores[1].player` shown in parentheses.

Bad JSON / missing field → `best = 0`, `player = engine.player()`, no error.

## 5. Module table and test seams

```lua

return {

  setup = function(api) ... end,     -- engine.register("snake", start)

  teardown = function(api) ... end,  -- close leftover canvas

  set_seed = function(n) ... end,    -- fix rng seed

  set_food_source = function(fn) end,-- fn() -> {x=,y=}; nil restores random

  snapshot = function() ... end,

}

```

`snapshot()` fields (basis for test assertions):

| Field | Type | Description |
|---|---|---|
| `score` | number | current score |
| `length` | number | `#snake` |
| `alive` | boolean | alive |
| `paused` | boolean | paused |
| `head_x` / `head_y` | number | 1-based board coordinates |
| `dir_x` / `dir_y` | number | current direction |
| `food_x` / `food_y` | number | food coordinates |
| `best` | number | loaded high score |
| `step_ticks` | number | ticks needed to move one step |

## 6. Tests `tests/test_lua_game_snake.py` (uses `tests/lua_game_harness.py`)

| # | Case | given / when / then |
|---|---|---|
| 1 | `test_game_snake_opens_the_board_canvas` | `:game snake` → canvas 62x22, first frame contains `┌─ snake`, status bar contains `score 0` |
| 2 | `test_initial_snake_and_food_are_inside_the_board` | snapshot: length 3, head (3,9), food within 1..30 / 1..18 |
| 3 | `test_reverse_direction_is_ignored` | initially right, press `left` then step once → head_x 4 (no reversal) |
| 4 | `test_up_key_moves_the_head_up_after_one_step` | press `up`, `tick(10)` → head `(3,8)` |
| 5 | `test_eating_food_scores_and_grows` | inject food at `(4,9)`, step once → score 10, length 4, food relocated |
| 6 | `test_wall_collision_ends_the_game` | keep pressing `up` to go out of bounds → `alive == false`, screen contains `game over` |
| 7 | `test_self_collision_ends_the_game` | after growing to ≥5, loop back and bite body → `alive == false` |
| 8 | `test_pause_freezes_movement_and_overlays_text` | after `p`, `tick(30)` → head unchanged, screen contains `paused`; `p` again resumes |
| 9 | `test_speed_increases_with_score` | after score 50 `step_ticks == 9` (inject food and eat 5 times in a row) |
| 10 | `test_high_score_is_saved_with_the_player_name` | after death `snake.json` `high_scores[0].score` and player name correct |
| 11 | `test_relaunch_shows_the_saved_best` | after `setup` again, HUD/status bar contains `best <score>` |
| 12 | `test_restart_resets_score_and_length` | after death `r` → score 0, length 3, `alive == true` |
| 13 | `test_close_saves_and_deadens_the_session` | `close_cb()` → `snake.json` exists; further `tick` adds no new frame |

## 7. Acceptance commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_lua_game_snake.py -q

.venv\Scripts\python.exe tools/lint_lua.py yate/extensions/snake.lua

```

## 8. Risks and constraints

- Only modify the two "exclusive files" in this section; if `game_engine.lua` lacks a feature, you must report to the main agent — do not modify the engine yourself.

- Food spawn must be bounded (at most 200 attempts, fall back to the first empty cell on failure) to avoid infinite loops when the screen is full.

- All comments in English; no `print` / `io`.
