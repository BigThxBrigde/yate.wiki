# plan-a: Remove Sokoban Code and Tests

> Belongs to [master overview.md](overview.md), wave-1. Executor: main agent (reasoning in master plan §三).

## I. Input

- Master plan §一 goal 1; the scope list in §二 of this document.

- Prerequisite research facts: `sokoban.lua` is ~1034 lines, shares glyphs via `G.*` (`engine.glyph`) and

  literal consumption; dispatch/discovery chain is dynamic, so removing the file takes effect immediately.

## II. Exclusive File List (only these may be changed)

| File | Action |
|---|---|
| `yate/extensions/sokoban.lua` | Delete |
| `yate/extensions/lib/engine_layout.lua` | Remove 4 sokoban-specific glyph entries |
| `tests/test_lua_game_sokoban.py` | Delete |
| `tests/test_lua_games_visual.py` | Remove sokoban items from `_GEOMETRY` and `_NO_ASCII_PLACEHOLDERS` |
| `tests/test_lua_games_app.py` | Remove sokoban item from `_CANVAS_SIZES`; docstring five→four |
| `tests/test_lua_engine.py` | Remove sokoban from `_GAME_NAMES`; remove sokoban from two expected strings; comment Five→Four |

## III. Specific Changes (located by line)

1. **`yate/extensions/sokoban.lua`**: Delete the entire file (git `rm`).

2. **`yate/extensions/lib/engine_layout.lua`** `layout.glyph` table (lines 37-64):

   Remove and only remove the following 4 entries (`git log -S` confirms all were introduced by the sokoban commit `ceaaabb`,

   and a full-repo scan found no usages — verified via both `engine.glyph.*` and literal methods):

   - 47 line `light = "░",`

   - 48 line `box = "▣",`

   - 49 line `box_on_goal = "▩",`

   - 50 line `goal = "◎",`

   All other entries (`block`/`shade`/`mid`/`dot`/`big_dot`/`star`/`tri`, etc., in use)

   must be preserved.

3. **`tests/test_lua_game_sokoban.py`**: Delete the entire file (git `rm`).

4. **`tests/test_lua_games_visual.py`**:

   - 18 line `"sokoban": (41, 22),` delete;

   - 23 line `_NO_ASCII_PLACEHOLDERS = ("snake", "tetris", "pacman", "sokoban")`

     change to `("snake", "tetris", "pacman")`.

5. **`tests/test_lua_games_app.py`**:

   - 32 line `("sokoban", 41, 22),` delete;

   - line 5 docstring "the five ``game-*`` actions" change to "the four".

6. **`tests/test_lua_engine.py`**:

   - 30 line comment "Five registered game actions" change to "Four registered game actions";

   - 31 line `_GAME_NAMES` change to `("nethack", "pacman", "snake", "tetris")`;

   - 87 line expected string change to

     `"usage: :game <name> (games: nethack pacman snake tetris)"`;

   - 101 line expected string change to

     `"unknown game: chess (available: nethack pacman snake tetris)"`.

## IV. Test Cases

No new tests added. Reason: this sub-plan is pure removal (delete file + delete dict items + delete one name from expected strings). The removed behavior was originally covered by `tests/test_lua_game_sokoban.py`, which perishes together with the code at the same source. Regression surface is carried by the existing tests below; no new behavior is introduced, so there is no new assertion to write.

## V. Acceptance Commands (run within wave-1, all exit code 0)

```powershell

Set-Location D:/Programming/yate-games

.venv/Scripts/python.exe -m pytest tests/test_lua_engine.py tests/test_lua_games_visual.py tests/test_lua_games_app.py tests/test_canvas_screen.py -q

.venv/Scripts/python.exe -m tools.lint_lua

git grep -n -i sokoban -- yate tests

```

`git grep` criterion: under `yate/` and `tests/`, only the two generated files `yate/resources/changelog.en.md`

and `yate/resources/changelog.zh.md` may match (historical commit records,

master plan R1); any other match is a failure.

## VI. Risk and Rollback

- Dynamic dispatch expected string missed → test red, fix per §三 item 6;

- Glyph mistakenly deleted → full lua test red (snake/pacman glyphs are in the preserved list), revert this commit per file.

## VII. Execution Record (fill-back section)

- 2026-10-21 measured: `pytest tests/test_lua_engine.py tests/test_lua_games_visual.py

  tests/test_lua_games_app.py tests/test_canvas_screen.py -q` → all passed, exit code 0;

  `tools.lint_lua` → `0 issue(s)`, exit code 0; residual scan matched only 4 changelog

  generated files and historical plan docs (ruling per master plan execution record item 5).

- Deviation: `git add` failed to stage entirely due to pathspec error on deleted files; this sub-plan's output was split into

  two commits — `14c31d5` (two whole-file deletions) + `5a24001` (glyph cleanup and test expectations),

  together constituting plan-a, not amended (git safety protocol).
