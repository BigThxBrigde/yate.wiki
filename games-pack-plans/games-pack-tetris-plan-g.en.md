# Wave G: Tetris Refactor (`tetris.lua`) + High Score

Parent: [overview.md](overview.md) ｜ Dependencies: Wave B engine + C/D/E/F registered (dispatch copy requires all five games) ｜ Exclusive files:

`yate/extensions/tetris.lua`, `tests/test_lua_tetris.py`

## I. Goal

Refactor the existing `tetris.lua` (`yate/extensions/tetris.lua:1-587`) onto `game_engine`:

command registration is delegated to `games.lua`, the high score (including creator) is persisted, and `snapshot()` is exposed;

**gameplay, layout, and feel must remain unchanged** (all existing assertions except the 3 command copies must pass unchanged).

## I·Add. Visual Upgrade (added 2026-10-20)

Per the unified layout in [overview §3.5](overview.md): the borders of the three boxes are upgraded from `┌─`/`└─` to `╭─`/`╰─`

(`engine.box_top` / `box_bottom`); the stats box label line may append an icon (`★` marks best);

**double-width solid blocks (`IOTSZJL` + `"*"="█"`) remain unchanged**. The border assertions in tests

(`┌─ stats` / `┌─ next` / `┌─ help`) are changed to `╭─` in sync, which is a spec change rather than a regression.

## II. Parts That Must Stay Unchanged (no regression)

| Item | Current value | Evidence |

|---|---|---|

| Canvas size | `(59, 22)` | `tests/test_lua_tetris.py:271` |

| Layout | left stats box / middle board box / right next+help box, space-separated | `tetris.lua:331-386` |

| Character semantics | board cells use piece letters `IOTSZJL`, palette includes `"*" = "█"` | `tetris.lua:61-70` |

| Scoring | NES table 100/300/500/800 × level; `level = 1 + lines//10` | `tetris.lua:24-28` |

| Gravity | `max(2, 15 - level)` tick; committed one row per tick | `tetris.lua:299-306` |

| Keybindings | `left/right/down`, `up/x`, `space`, `enter`, `p`, `r` | `tetris.lua:481-529` |

| Single instance | restart → `tetris is already running` | `tests/test_lua_tetris.py:287-295` |

| Test seam | `set_piece_source(fn)` | `tetris.lua:565-568` |

## III. Change List

1. **Command registration**: delete `launch(args)` and `yate.register_command("game", launch, "launch a game (tetris)")`;

   change `mod.setup` to `engine.register("tetris", start_game)` (action name `game-tetris`).

2. **Canvas opening**: `start_game` switches to `engine.open{name="tetris", cols=59, rows=22, draw=..., on_key=..., on_tick=..., on_close=...}`;

   the engine handles the single-instance guard and the `session.status("…")` suffix; the local `handle` variable is replaced by `session`.

3. **Drawing helpers**: `box_top` / `box_bottom` / `center` switch to `engine.*`; board rows and overlay text logic stay as-is

   (pure ASCII double-width cells, byte-slice safe).

4. **Persistence**:

```json

{"version":1,"player":"alice",

 "high_scores":[{"score":1500,"player":"alice","at":"2026-10-20T21:50:00"}],

 "stats":{"games":2,"lines":24}}

```

- on game over, `scores("tetris").add(score)`; `stats.games+1`, `stats.lines+lines` are written back;

- on `setup`, read `best`, and the stats box gains one extra `best` line (**a new line**, see below);

- `on_close` / `teardown` save once more.

1. **Stats box gains a new line**: `│ best          1500│` (`STAT_INNER = 15`, `" best%10d"`);

   box height changes from 4 rows to 5 rows; the right-side `next` box starts at row 1, and the `help` box position is unchanged (help starts at row 8 → changed to start at row 9,

   corresponding to the `┌─ next` / `┌─ help` assertions in `test_tetris_opens_the_three_box_layout` still holding).

2. **`snapshot()`**: `{score, lines, level, over, paused, best}`.

3. **Module header comment**: update to "engine-based + `:game tetris` dispatched by games.lua + high score";

   keep the controls paragraph, and add a `best` note.

## IV. Test Updates (`tests/test_lua_tetris.py`)

| Existing case | Disposition |

|---|---|

| `test_game_command_registered_with_description` | **Delete** (command ownership moved to `tests/test_lua_engine.py`) |

| `test_empty_argument_reports_usage` | **Delete** (same as above) |

| `test_unknown_game_reports_available_games` | **Delete** (same as above) |

| `test_second_launch_reports_already_running` | Keep (asserts `tetris is already running`) |

| The other 12 (layout, move, rotate, wall kick, hard drop, commit, gravity, pause, line clear, level up, game over, restart, close, teardown) | Keep, **each must still be green** |

| `test_game_tetris_opens_and_closes_in_the_real_app` | Keep (real app + real loader) |

New cases:

| # | Case | Assertion |

|---|---|---|

| 1 | `test_stats_box_shows_the_saved_best` | preset `tetris.json` with high score 1500 → stats box contains `best       1500` |

| 2 | `test_game_over_saves_the_high_score_with_player` | after stacking to the top, `tetris.json.high_scores[0].score > 0`, `player` exists |

| 3 | `test_snapshot_reports_the_score_and_level` | after clearing two lines, `snapshot().lines == 2`, `level == 1` |

| 4 | `test_teardown_saves_stats` | after `teardown`, `stats.games >= 1` |

- The test harness is reused from `tests/lua_game_harness.py` (`_FakeApi` / `_FakeCanvas` identical in shape to the tetris original file),

  delete the duplicate fake definitions inside this file in place, and keep the tetris-specific helpers (`_board_cells` / `_stats` / `_right_boxes` / `_move_to`).

## V. Acceptance Commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_lua_tetris.py tests/test_lua_engine.py -q

.venv\Scripts\python.exe tools/lint_lua.py yate/extensions/tetris.lua

```

## VI. Risks

| Risk | Mitigation |

|---|---|

| Adding the `best` line causes right-side box position assertions to fail | First run the current tests once to record the `_right_boxes` assertion line numbers, then change the layout; keep the `next` box at row 1 |

| After engine-based refactor, `handle` lifecycle and existing close semantics are inconsistent | `session:close()` / `on_close` cover tetris's original `test_close_callback_invalidates_the_canvas` / `test_teardown_closes_the_open_canvas` |

| The 3 deleted command tests leave coverage gaps | Picked up by the dispatch cases in `tests/test_lua_engine.py` (usage / unknown / registered) |
