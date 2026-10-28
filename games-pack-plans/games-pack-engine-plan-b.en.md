# Wave B: Shared Engine `game_engine.lua` + Pack Entry `games.lua` + Test Harness

Upstream: [overview.md](overview.md) | Depends on: [Wave A](games-pack-data-api-plan-a.md) | Downstream: C/D/E/F/G

## I. Goals and Non-Goals

**Goals**

1. `yate/extensions/lib/game_engine.lua` (hereafter **engine**): all non-gameplay logic shared by the five games.

2. `yate/extensions/games.lua`: the pack-entry extension that does exactly one thing — register the `:game` command and dispatch.

3. `tests/lua_game_harness.py`: a recording-style fake API (canvas / data / actions), reused by Waves C–G.

4. `tests/test_lua_engine.py`: all engine public surfaces + dispatch messages + single-instance guard + `lib/` not treated as an extension.

**Non-Goals**

- engine contains no gameplay rules (how the snake grows, how ghosts chase, how levels are computed — all that belongs to the game files).

- engine does no font probing (nerd/ascii is decided by nethack).

- engine registers no commands other than `:game`.

## II. File and Module Shape

### 2.1 `yate/extensions/lib/game_engine.lua`

- Location: the `lib/` subdirectory → **not treated as an extension by the loader** (`loader.load_directory` only globs the top level).

- Shape: a plain Lua module, `local engine = {} ... return engine`;

  **must not** define `setup` / `teardown` (it is not an extension).

- Top-of-file `--[[ ... ]]` English header comment: responsibilities, who requires it, prohibitions (no file IO, no print).

- Only use the `yate.*` public surface: `yate.message` / `yate.ui.open_canvas` / `yate.data.*` /
  `yate.actions.*` / `yate.register_action`. Forbidden: `io` / `os.execute` / `print`.

### 2.2 `yate/extensions/games.lua`

```lua

--[[ yate bundled extension: games pack entry point ... ]]

local engine = require("game_engine")

local mod = {}



function mod.setup(_api)

  yate.register_command("game", engine.dispatch, "launch a bundled game")

end



function mod.teardown(_api) end



return mod

```

- `require("game_engine")` compiles `lib/game_engine.lua` within this runtime, yielding **this runtime's own** engine table;

  `mod.setup` does not call engine's setup (engine has no setup).

- The command description is fixed as `"launch a bundled game"` (asserted by tests).

## III. Engine Public Surface (Per-Function Contracts)

### 3.1 JSON

```lua

engine.json.encode(value) -> string

engine.json.decode(text) -> value, nil | nil, string

```

`encode` rules:

- `nil` → `"null"`; `boolean` → `true`/`false`;

- `number`: integer values use `string.format("%d")`, otherwise `string.format("%.14g")`; `nan`/`inf` → `"null"`;

- `string`: escape `"` `\` and `\b \f \n \r \t`; other `\x00-\x1f` use `\u00XX`;

- `table`: `next(t) == nil` → `"[]"`; a key set that is exactly the contiguous integers `1..n` → array; otherwise object
  (keys forced via `tostring`, in `pairs` order; **not sorted** — caller must supply an array if it wants stability);

- other types (function / userdata) → `"null"`.

`decode` rules:

- recursive descent, accepts standard JSON; `null` → `nil` (placeholder `false` in arrays? **Decision**: `null` inside an array decodes to the `engine.json.null` sentinel table `{}` to avoid array holes);

- on error returns `nil, "json: <reason> at <pos>"`;

- `\uXXXX` supports BMP + surrogate pairs (when `utf8.char` is available); without `utf8`, `\uXXXX` is left as-is and replaced by `?`.

### 3.2 Save Store

```lua

engine.store(name) -> store

store.load() -> table | nil          -- file missing / bad JSON → nil

store.save(value) -> boolean         -- writes "games/<name>.json"

store.clear() -> boolean

store.path                           -- "games/<name>.json"

```

- internally `pcall(yate.data.write, ...)`: on failure returns `false` + `yate.message("save failed: <name>")` once.

- `load` does not enforce `version` (each game checks `version` itself).

### 3.3 High Scores

```lua

engine.scores(name) -> board

board.entries() -> {{score=number, player=string, at=string}, ...}   -- top 5, descending

board.best() -> number                                                -- 0 if no record

board.add(score) -> rank | nil                                        -- 1..5; nil if not ranked

```

- `add` reads the whole file (preserving unknown fields), inserts `{score=..., player=engine.player(), at=engine.now()}`,
  sorts (ties keep first arrival: stable insertion), truncates to 5, and writes back;

- also updates the file's top-level `player` to the current player name and sets `version` to 1.

### 3.4 Player Name

```lua

engine.player() -> string      -- profile.json player; otherwise os.getenv("USERNAME") → os.getenv("USER") → "player"

engine.set_player(name) -> string   -- trim whitespace; empty name ignored and original returned; writes profile.json then returns

```

### 3.5 Registration and Dispatch

```lua

engine.register(name, launch)  -- yate.register_action("game-"..name, launch, "launch the "..name.." game")

engine.games() -> {name, ...}  -- from yate.actions.names() filtered by "game-" prefix and sorted

engine.available() -> string   -- table.concat(games(), " ")

engine.dispatch(args)          -- full semantics of :game

```

`dispatch` branches (fixed order):

1. `args` stripped of whitespace is empty → `yate.message("usage: :game <name> (games: " .. engine.available() .. ")")`;

2. first word is `player`: no second word → `yate.message("player: " .. engine.player())`;

   present → after `engine.set_player(word)`, likewise returns `"player: <name>"`;

3. `yate.actions.has("game-" .. word)` is false →
   `yate.message("unknown game: " .. word .. " (available: " .. engine.available() .. ")")`;

4. otherwise `yate.actions.run("game-" .. word)`.

`games()` implementation notes: `yate.actions.names()` returns a **Python list (0-based)**; length is taken with
`python.builtins.len(list)`; wrap in `pcall` and return `{}` if it cannot be obtained. Returns a sorted Lua array.

### 3.6 Canvas Session

```lua

engine.open(spec) -> session | nil

-- spec = {

--   name    = "snake",                  -- required, used in the "already running" message

--   cols    = 62, rows = 22,            -- required

--   draw    = function(session) -> grid, palette end,   -- required

--   on_key  = function(key, session) end,               -- optional

--   on_tick = function(session) end,                    -- optional

--   on_close= function(session) end,                    -- optional

-- }

```

- Single instance: `local active = nil` within this module; if one already exists → `yate.message(spec.name .. " is already running")`,
  return `nil` (this is a **per-game** guard: each game's own runtime has its own `active`).

- create `session = {name=..., cols=..., rows=..., closed=false}` with methods (called with `:`, plain Lua table):

  - `session:paint()` → `local grid, palette = spec.draw(session)`; `handle.draw(grid, palette)`;

    if `grid == nil` skip (a failed render does not crash the canvas).

  - `session:status(text)` → append a suffix (does not repeat if the text already ends with `"  escape quits"`).

  - `session:close()` → `handle.close()`; `active = nil`; `session.closed = true`.

  - `session:is_open()` → `active ~= nil and not session.closed`.

- Callback wrapping: in `key` / `tick`, first check `session.closed`, then forward to the same-named hook in spec;

  in `on_close`, `active = nil; session.closed = true; spec.on_close(session)`.

- Any error thrown by a hook is **not** `pcall`'d inside the engine (the canvas already catches and reports it uniformly).

### 3.7 Drawing Helpers (all computed by **byte length**; caller uses ASCII text only)

```lua

engine.box_top(title, inner)   -- "┌─ " .. title .. " " .. rep("─", inner-#title-3) .. "┐"

engine.box_bottom(inner)       -- "└" .. rep("─", inner) .. "┘"

engine.center(text, width)     -- fewer on left, more on right

engine.pad(text, width)        -- " " .. text .. remainder (left-aligned); truncates if text too wide

engine.frame(title, inner, lines)  -- returns {box_top, "│"..line.."│"..., box_bottom}

engine.panel(title, width, lines)  -- same as frame, parameter names distinguish intent

engine.trim(s)                 -- strip leading/trailing whitespace

engine.rep(s, n)               -- string.rep (returns "" if n<=0)

engine.now()                   -- os.date("%Y-%m-%dT%H:%M:%S")

```

`frame` first `engine.pad(line, inner)` per line then wraps the border, so short lines are auto-padded and overlong lines are truncated,
keeping everything aligned.

### 3.8 Input and Random

```lua

engine.direction(key) -> dx, dy | nil

-- left/h/a → -1,0 ; right/l/d → 1,0 ; up/k/w → 0,-1 ; down/j/s → 0,1

engine.rng(seed) -> rng

rng.int(n) -> 1..n          -- LCG: state = (state * 1103515245 + 12345) % 2147483648

rng.pick(t) -> t[rng.int(#t)]

rng.state() -> number

rng.set(n) -> number

```

- `engine.direction` returns `nil` to mean "not a direction key"; the caller must do `if dx == nil then ... end`.

- `rng` must have a definite initial value (use `2147483647` when `seed` is nil), guaranteeing the same sequence for the same seed.

### 3.9 Glyph Primitives

```lua

engine.utf8_char(code) -> string | nil   -- utf8.char(code) when the utf8 library exists, else nil

```

NetHack uses it to switch between the nerd/ascii glyph sets (the glyph table belongs to nethack itself).

## IV. Test Harness `tests/lua_game_harness.py`

> Top-level docstring note: a recording-style fake API that **never touches the real home directory** (data lives in an in-memory dict).

```python

requires_lupa = pytest.mark.skipif(...)     # same as test_lua_tetris.py



class FakeCanvas:      # draw/set_status/close + grids/statuses/closed/key/tick/close_cb

class FakeActions:     # registry: dict[str, Callable]; run(name)->bool; names()->list[str]; has(name)->bool

class FakeData:        # files: dict[str, str]; read/write/remove/list (list filtered by prefix, ascending)

class FakeUi:          # open_canvas(...) -> FakeCanvas, records key/tick/close callbacks

class FakeApi:         # message()/register_command()/register_action()/ui/data/actions

                       # plus keymaps/highlight/sprites/lsp/syntax = None (needed by _yate.lua loading)



def lua_to_python(value) -> object        # LuaTable → dict/list recursive conversion

class GameRuntime:                        # one load: create_runtime(api, lib_src, module_sources())

    runtime, api, module                  # module name given by caller: GameRuntime(source, name="snake")

    def press(*keys); def tick(n=1); def canvas() -> FakeCanvas

    def snapshot() -> dict                # module.snapshot() → lua_to_python

    def launch(arg="") -> FakeCanvas      # api.commands["game"](arg) requires games.lua loaded first

```

Key points:

- `FakeApi.register_action` writes to `self.actions.registry`; `FakeActions.run` is called with `None` as the ctx.

- `FakeActions.names()` must return a **real Python list** (engine uses `python.builtins.len`).

- `GameRuntime` loads `games.lua` with the same `api`, so `:game` dispatch and each game's action share the registry.

- `GameRuntime(source=..., name=...)`: `source` is preferentially read from `bundled_extensions_dir()` as the real file
  (tests run the **published source**, not a copy).

## V. `tests/test_lua_engine.py` Test Case List

| Test case | Assertion |
|---|---|
| `test_games_extension_registers_the_game_command` | command name `game`, description `launch a bundled game` |
| `test_dispatch_reports_usage_with_the_available_games` | empty args → frozen text (register 5 fake games via the harness) |
| `test_dispatch_reports_unknown_game_and_lists_available` | `chess` → `unknown game: chess (available: ...)` |
| `test_dispatch_runs_the_registered_action` | after registering `game-snake`, `:game snake` triggers it |
| `test_player_query_and_set` | `:game player` → `player: <env>`; `:game player bob` → `player: bob` and `profile.json` is written |
| `test_second_open_reports_already_running` | the second `engine.open` returns nil + message |
| `test_close_callback_deadens_the_session` | after `close_cb()`, `paint` adds no new frame and it can `open` again |
| `test_json_encode_decode_roundtrip` | nested tables, arrays, escaping, empty table→`[]`, Chinese characters |
| `test_json_decode_reports_errors` | bad JSON → `nil` + error string containing `json:` |
| `test_store_roundtrip_and_bad_json_falls_back_to_nil` | write/read consistent; after writing `"not json"`, `load()` is nil |
| `test_scores_keep_the_top_five_with_players` | 6 records → 5, descending, `player`/`at` present |
| `test_frame_and_panel_pad_every_line` | border row widths match, short lines are padded |
| `test_direction_maps_arrows_hjkl_and_wasd` | 8 key mappings + non-direction key nil |
| `test_rng_is_deterministic_for_a_seed` | same seed same sequence, different seed different |
| `test_utf8_char_returns_a_glyph_or_nil` | with `utf8` present returns a non-empty string |
| `test_lib_dir_is_not_loaded_as_an_extension` | `loader.load_directory(bundled)` records do not contain `game_engine` |

## VI. Acceptance Commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_lua_engine.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/

.venv\Scripts\python.exe tools/lint_lua.py yate/extensions/lib/game_engine.lua yate/extensions/games.lua

```

The third command is skipped before Wave H lands because the tool does not exist; it must be re-run after Wave H lands.

## VII. Risks

| Risk | Mitigation |
|---|---|
| `python.builtins.len` unavailable in some lupa versions | `pcall` + fallback: when names cannot be obtained, `available()` returns an empty string and `yate.message` warns; the game can still be launched directly via its action |
| JSON encoding of an empty table could be `[]` or `{}` | Decided "empty table → `[]`" and documented; for empty objects use `{__object = true}`? **No sentinel introduced** — this pack has no empty-object need |
| `frame` using byte length misaligns multi-byte glyphs | Contract restriction: lines inside the border use ASCII only; nethack's map rows do not use `frame` (self-drawn border) |
| engine and games.lua share the same runtime `active` isolation | Document that "the single-instance guard is per-game level"; when dispatching `:game`, if a canvas already exists, the target game's guard rejects it |
