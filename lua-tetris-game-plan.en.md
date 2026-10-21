# lua-tetris-game Proposal: Lua Tetris Extension + `:game tetris`

> Task: Implement a small Tetris game using a Lua extension script, shipped as a built-in extension with the portable bundle,

> and add the `:game tetris` command to launch it.

> Status: Pending approval (during unattended hours, handled per task-orchestration §二.5 bypass).

> Execution environment: worktree `../yate-lua-tetris-game` (branch `feat/lua-tetris-game`, sandbox venv rebuilt and self-verified).

## I. Goals and Non-Goals

### Goals

1. Add a new built-in Lua extension `yate/extensions/tetris.lua`: a complete Tetris game

   (10x20 board, 7 tetromino types, 7-bag randomizer, rotation + wall kick, soft/hard drop, line-clear scoring,

   level-based speed-up, Game Over and restart), with **all game logic implemented on the Lua side**.

2. Add a general canvas capability so Lua extensions can pop up a full-screen interface and receive key / timed events:

   `yate.ui.open_canvas(cols, rows, on_key, on_tick, on_close) -> handle`,

   `handle:draw(rows, palette)` / `handle:set_status(text)` / `handle:close()`.

3. `tetris.lua` registers the `:` command `game`: `:game tetris` launches it; empty args gives a usage hint;

   unknown game name reports an error; duplicate launch gives an "already running" hint; extension teardown closes the active canvas.

4. Zero-config portable bundle delivery achieved: the entire `yate/extensions/` directory is already

   Tree'd into the bundle by `pack/_common.py`, and lupa ships with the bundle via the `[lua]` extra (`pack/pack.ps1`

   installs `.[build,ts,lua]` already in place); adding a new `.lua` file automatically ships with the bundle.

5. Bilingual manual (`yate/docs/extensions.en.md` / `extensions.zh.md`) updated in sync

   for the built-in extension list and the open_canvas API documentation.

### Non-Goals

- No sound effects, saves, or leaderboards; no networking.

- No new Python-side general game framework (canvas stays a minimal generic surface: grid rendering + status line).

- No changes to `pack/` build scripts and `pyproject.toml` (dependencies and Tree are already in place, see §IV verification).

- No placeholder implementations for other games (`:game` has only the tetris subcommand; extension point left as a Lua-side table structure).

## II. Alternative Options and Rejection Rationale

### Selection: Game Rendering Path

| Route | Description | Conclusion |
|---|---|---|
| **A (Adopted)** | Lua holds all game state and rules; Python side adds L2 generic `CanvasScreen` (ModalScreen, grid rendering + tick clock + key forwarding) and L3 bridge injection (`UiExtensionBridge.open_canvas`, callback injection, bridge with zero widget dependency) | Logic belongs to Lua (matches the task itself), rendering belongs to L2 (component self-contained, R13), bridge only holds `Callable` (R4 does not import widget), facade's 14 frozen names untouched (`EXTENSION_FACADE_NAMES` unchanged) |
| B (Rejected) | Write the whole game in Python (e.g. `editor_view/tetris.py`), Lua only registers a thin `:game` command | Rejected: violates the task's "implement using a lua extension script" — game rules/state don't live in Lua, extension is only a nominal entry point |
| C (Rejected) | Reuse the screensaver sprite pipeline (`api.sprites` + `ScreensaverScreen`) for the game | Rejected: screensaver is a "poll + trigger" read-only display screen (any key dismisses, R10 semantics = dismiss), with no key-interaction or tick-callback channel; retrofit cost is higher than a new canvas and pollutes screensaver responsibility |
| D (Rejected) | Extension API exposes raw `ui.push_screen(Screen)` | Rejected: Screen instances can't be constructed from Lua (Lua can't access Textual classes), and exposing arbitrary UI capability to extensions violates the minimal-surface principle; the callback-style canvas is narrow and rollback-able (A13 semantics extensible) |

### Secondary Decisions

- **tick clock owned by Screen itself** (`set_interval(1/TICKS_PER_SECOND)`, same pattern as screensaver,

  see `yate/editor_view/screensaver.py:147`); tick rate fixed at 15 Hz, speed-up implemented by Lua-side

  counting (`gravity_every = max(2, 15 - level)` ticks), canvas unaware of game rules.

- **Key semantics**: canvas is a modal game screen, `on_key` always `stop() + prevent_default()`

  and forwards Textual key names (`left` / `right` / `down` / `up` / `space` / `r` ...) to Lua;

  `escape` is consumed by the canvas itself and `dismiss()` (= exit game). Consumption semantics consistent with the screensaver precedent

  (`screensaver.py:328-334`), and since the canvas is a modal screen it doesn't conflict with R10's in-editor

  "fall-through" scenario (R10 governs secondary dispatch within the editor view).

- **`:game` subcommand parsing belongs to Lua**: command registration is already a Lua-side capability

  (`yate.register_command`), zero changes on the Python side.

- **Close callback attached as push callback**: the `open_canvas` injection implementation uses

  `app.push_screen(screen, callback=on_close)` to capture the close event (both the screen's own `dismiss()`

  and external pop paths are covered), the canvas `escape` only `dismiss()` and does not directly call `on_close`.

- **Leak prevention after close**: the editor-side closure sets a `closed` flag in the close callback, so subsequent calls to

  `draw` / `set_status` / `close` are silently ignored (Lua-side tick vs screen-lifecycle race protection).

## III. Interaction Overview

```mermaid

sequenceDiagram

    participant U as User

    participant CL as :command line

    participant LU as tetris.lua (Lua runtime)

    participant UB as UiExtensionBridge (L3 bridge)

    participant ED as Editor.extension_context injection (L3)

    participant CS as CanvasScreen (L2)



    U->>CL: :game tetris

    CL->>LU: command handler("tetris")

    LU->>UB: api.ui.open_canvas(10, 20, on_key, on_tick, on_close)

    UB->>ED: ctx.open_canvas(cols, rows, ...)

    ED->>CS: construct CanvasScreen and app.push_screen(screen, callback=on_close)

    ED-->>LU: CanvasHandle(draw/set_status/close)

    loop each tick (15 Hz, Screen self-held set_interval)

        CS->>LU: on_tick()

        LU->>CS: handle:draw(rows, palette) + handle:set_status(status)

        CS->>CS: rich Text render grid

    end

    U->>CS: left / right / down / up / space / r

    CS->>LU: on_key("left") (stop + prevent_default)

    U->>CS: escape

    CS->>CS: dismiss() -> on_close()

    LU->>LU: handle invalidated, wait for next :game tetris

```

## IV. Current-State Verification Checklist (basis for the proposal, all empirically verified)

| # | Fact | Evidence |
|---|---|---|
| 1 | Lua runtime is lupa, each extension has an independent `LuaRuntime(unpack_returned_tuples=True)`; when lupa is missing the loader skips and prompts `pip install yate[lua]` | `yate/services/extensions/lua/runtime.py:85-86`, `yate/services/extensions/loader.py:169-173` |
| 2 | `yate.register_command(name, fn, desc?)` registers `:` commands, automatically added to the command palette and `:help` | `yate/extensions/_yate.lua:99-109` |
| 3 | `api.ui` currently has only status-bar segments (`add_segment` / `remove_segment` / `segments`), bridge "never touches widgets itself" | `yate/services/extensions/bridges.py:382-466` |
| 4 | `ExtensionContext` is a concrete service-bundle dataclass, constructed by `Editor.extension_context()`, callbacks always injected as lambdas/bound methods | `yate/services/extensions/api.py:59-89`, `yate/editor.py:402-428` |
| 5 | Screensaver precedent: `ModalScreen` + `set_interval` tick + `on_key` fully consumed + `self.dismiss()` self-close | `yate/editor_view/screensaver.py:85-149, 328-334` |
| 6 | Component styles are bundled tcss resources loaded via `yate.paths.load_tcss` | `yate/editor_view/screensaver.py:101` |
| 7 | The entire `yate/extensions/` directory is Tree'd into the bundle (except `__pycache__`), lupa collected via `_LUA_PACKAGES` | `pack/_common.py:71, 179-183` |
| 8 | Portable bundle build installs `.[build,ts,lua]`; `pyproject.toml` `lua = ["lupa>=2.0"]` | `pack/pack.ps1:96`, `pyproject.toml:59` |
| 9 | `_yate.lua` and `_yate.d.lua` signature mirrors are force-synced by `tests/test_lua_defs.py` | `yate/extensions/_yate.lua:58-62` |
| 10 | The facade's 14 frozen names are guarded by architecture tests; `tests/**` directly testing internal machinery is not within the interception surface | `tests/test_architecture.py` (R14 two cases) |
| 11 | Underscore-prefixed files are not auto-loaded; bundled extensions auto-load at startup | `yate/services/extensions/loader.py:84, 211-299` |
| 12 | Manual L49-58 manually lists the built-in extension inventory (bilingual mirrors are isomorphically identical) | `yate/docs/extensions.en.md:49-58` |

## V. Step-by-Step Implementation Plan

### Step 1: L3 Bridge Layer (Python, callback injection, zero widget dependency)

- **Input**: §III and §IV of this proposal.

- **Files changed**:

  - `yate/services/extensions/bridges.py` (+~95 lines):

    - Add `CanvasHandle` class (holds the injected `draw` / `set_status` / `close` three

      `Callable`s, pure forwarding);

    - Add PEP 695 type alias `type CanvasOpener = Callable[[int, int, Callable[[str], None], Callable[[], None], Callable[[], None]], CanvasHandle]`;

    - `UiExtensionBridge.__init__` gains a second parameter `open_canvas: CanvasOpener | None = None`

      (default `None` = headless: calling `open_canvas` raises `RuntimeError`, tests and no-App

      construction paths unaffected); add `open_canvas(cols, rows, on_key, on_tick, on_close)`

      method to forward.

  - `yate/services/extensions/api.py` (+~8 lines): `UiExtensionBridge(self._record_undo, ctx.open_canvas)`.

  - `yate/services/extensions/api.py` `ExtensionContext` (+~6 lines): append field at the end

    `open_canvas: CanvasOpener = <default: raise RuntimeError("no UI host")>`

    (dataclass trailing fields with defaults, existing test constructions not broken).

  - `yate/editor.py` (+~45 lines): `extension_context()` passes

    `open_canvas=self._open_canvas`; add private method `_open_canvas(cols, rows, on_key,

    on_tick, on_close)`: construct L2`CanvasScreen`,`self.app.push_screen(screen,

    callback=on_close)`, return`CanvasHandle` (draw/set_status/close closures carry a

    `closed` flag to prevent post-close calls). Import `CanvasScreen` / `CanvasHandle`

    (L3→L2 downward, L3→facade public name, both legal).

- **Output**: bridge layer usable, headless-safe.

- **Acceptance commands** (within worktree):

  - `.venv\Scripts\python.exe -m pyright yate/`

  - `.venv\Scripts\python.exe -m pytest tests/test_extensions.py tests/test_extension_api.py tests/test_extension_bridges.py tests/test_architecture.py -q`

### Step 2: L2 Canvas Component

- **Input**: the injection contract from Step 1; screensaver precedent (`screensaver.py`).

- **Files changed**:

  - `yate/editor_view/canvas_screen.py` (new file, ~200 lines):

    `CanvasScreen(ModalScreen[None])`, constructor params `(cols, rows, on_key, on_tick,

    on_close)`;`DEFAULT_CSS = load_tcss("canvas.tcss")`; in`on_mount`

    `set_interval(1 / TICKS_PER_SECOND, ...)` (`TICKS_PER_SECOND = 15`) plus first

    render; public methods `draw(rows: Sequence[str], palette: Mapping[str, str]) -> None`

    (build `rich.text.Text` from palette color per character, blank cells keep default color),

    `set_status(text: str) -> None`; `on_key` fully consumes and forwards (`escape` →

    `self.dismiss()`); center-crop/whitespace when size insufficient. Logging via

    `tracing.get_logger(__name__)` (R12), comments all in English.

  - `yate/resources/canvas.tcss` (new file, ~30 lines): grid container and status-line styles,

    colors use theme CSS variables (R13 component self-held theme).

- **Output**: independently testable modal canvas.

- **Acceptance commands**:

  - `.venv\Scripts\python.exe -m pyright yate/`

  - `.venv\Scripts\python.exe -m pytest tests/test_canvas_screen.py -q` (new, see Step 5)

  - `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q`

### Step 3: Lua Layer (API library + game body)

- **Input**: bridge contract from Step 1/2; existing `_yate.lua` style.

- **Files changed**:

  - `yate/extensions/_yate.lua` (+~45 lines): `yate.ui.open_canvas(cols, rows,

    on_key, on_tick, on_close)` thin wrapper (param validation + passthrough to `api.ui.open_canvas`);

    add two lines to the top export list. Comments all in English (`--`).

  - `yate/extensions/_yate.d.lua` (+~35 lines): signature mirror (`---@param` /

    `---@return`), keep in sync with `tests/test_lua_defs.py`.

  - `yate/extensions/tetris.lua` (new file, ~340 lines, module-table style

    `return { setup = ..., teardown = ... }`):

    - Board `W=10, H=20`; 7-bag randomizer; 7 tetromino types defined via rotation-state coordinate tables;

    - Rotation attempts wall-kick offsets `{0, -1, +1, -2, +2}`;

    - Gravity: tick counter, `gravity_every = math.max(2, 15 - level)`;

    - Line-clear scoring `100/300/500/800 * level`, `level = 1 + lines // 10`;

    - Keys: `left`/`right` move, `down` soft drop, `up`/`x` rotate, `space` hard drop,

      `p` pause, `r` restart (in Game Over and pause states);

    - Rendering: board row strings + palette (`I` cyan `#00e5ff`, `O` yellow `#ffd54f`,

      `T` purple `#ba68c8`, `S` green `#81c784`, `Z` red `#e57373`, `J` blue `#64b5f6`,

      `L` orange `#ffb74d`), `set_status("score 1234  lines 12  level 3  next: T")`;

    - Game Over: overlay text on board + `r` hint;

    - `yate.register_command("game", handler, "launch a game (tetris)")`:

      empty args → usage message; `tetris` → open canvas (hint if already open);

      unknown → `unknown game: <name> (available: tetris)`;

    - `teardown` closes the active canvas.

- **Output**: `:game tetris` end-to-end playable.

- **Acceptance commands**:

  - `.venv\Scripts\python.exe -m pytest tests/test_lua_defs.py tests/test_lua_tetris.py -q` (latter new)

  - `.venv\Scripts\python.exe -m pyright yate/`

### Step 4: Docs and Manual

- **Input**: the finalized API surface from Step 1-3.

- **Files changed**: `yate/docs/extensions.en.md` (built-in list + `ui.open_canvas`

   section, ~+60 lines); `yate/docs/extensions.zh.md` (mirror, ~+60 lines).

  Both languages added and updated simultaneously (doc-conventions §III hard constraint).

- **Output**: manual consistent with implementation.

- **Acceptance commands**:

  - `.venv\Scripts\python.exe -m pytest tests/test_extension_examples.py tests/test_lua_defs.py -q`

  - `.venv\Scripts\python.exe -m pytest tests/ -q` (full regression)

### Step 5: Test Coverage Fill-in

- **Input**: deliverables from Step 1-4.

- **Files changed**:

  - `tests/test_canvas_screen.py` (new, ~150 lines): Textual pilot driven —

    `draw` renders color and characters, `on_key` forwards and fully consumes (editor receives no keys), `escape`

    closes and triggers `on_close`, `set_interval` drives `on_tick`, size cropping.

  - `tests/test_lua_tetris.py` (new, ~200 lines): lupa runtime loads bundled

    `tetris.lua` (fake api records registration), assert: `game` command registered; empty/unknown name

    goes through `message`; drive ticks to complete drop/landing/line-clear scoring/level/game-over/restart;

    key mapping (move/rotate/soft drop/hard drop); teardown closes canvas.

  - `tests/test_extension_bridges.py` (appended, ~40 lines): headless default

    `open_canvas` raises `RuntimeError`; after injection `CanvasHandle` forwards params.

- **Acceptance command**: `.venv\Scripts\python.exe -m pytest tests/ -q`

### Waves

- Wave a: Step 1 and Step 2 (files do not overlap, can run in parallel).

- Wave b: Step 3 + Step 5 (depends on wave a's contract finalization).

- Wave c: Step 4 (depends on wave b's API surface finalization).

- Wrap-up: review (code-review-expert) → full gate → backfill → commit.

## VI. Risk List and Rollback Paths

| Risk | Mitigation |
|---|---|
| lupa `LuaTable` duck-typing compatibility with `Mapping[str, str]` palette | Run a 5-line probe to verify at Step 1 landing (`lupa.LuaTable` supports items/indexing); if incompatible, bridge switches to accepting `Iterable[tuple[str, str]]` and `_yate.lua` does the conversion, contract unchanged |
| Textual key-name cross-driver differences (Windows driver) | Only use single keys and arrow key names (`left/right/down/up/space/r/p/x/escape`), pilot tests + real-machine smoke test dual verification |
| Modal-screen key focus (whether keys reach Screen when Static is non-focusable) | Screensaver isomorphic precedent already verified Screen-level `on_key` is reachable; Step 2 test asserts via pilot empirical |
| Canvas still open at extension teardown (A13 doesn't cover runtime UI) | `tetris.lua` teardown explicitly `handle:close()`; editor closure `closed` flag prevents race |
| Coverage gate `--cov-fail-under=75` | Step 5 sufficiently covers the Python surface of canvas_screen and tetris.lua; Lua logic counts toward `services/extensions/lua` lines via lupa-driven tests |
| Single-file size | Estimated all under 800 lines (tetris.lua ~340, canvas_screen.py ~200), no exemption needed |

Rollback path: all changes are concentrated in 5 new files + small wiring of 4 existing files (bridges /

api / editor / manual ×2 / _yate ×2), `git revert` at branch level suffices, no data migration

and no config changes. Minimal rollback unit when gate is fully red: delete `tetris.lua` + `_yate*` increment,

canvas bridge degrades to headless exception path (unreachable).

## VII. Acceptance Gate (wrap-up run by main agent personally)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75

```

Plus portable-bundle smoke scope check: `pack/_common.py` Tree needs no change, `yate/extensions/tetris.lua`

appears in the bundle manifest (verified at build time or via Tree rule + test-file existence).

## VIII. Execution Log (backfill area)

### Deviation Log

1. **`open_canvas` contract changed to "bare callback triple + bridge-internal wrapping"** (2026-10-19, execution wave a):

   The original Step 1 design had editor directly construct and return `CanvasHandle`, but `CanvasHandle` is not

   a member of the facade's 14 frozen names, and `editor.py` directly importing the `yate.services.extensions.bridges` submodule

   would be intercepted by `test_extension_machinery_hides_behind_facade` (empirically exit 1).

   Changed to: `ExtensionContext.open_canvas` returns the bare callback triple

   `(draw, set_status, close)` (`type CanvasControls`), `UiExtensionBridge.open_canvas` wraps it into

   `CanvasHandle`. Effect: zero frozen-name changes, editor only imports facade public names (R14 compliant,

   architecture tests turn green 101 passed). Empirical basis: `.venv\Scripts\python.exe -m pyright yate/`

   → 0 errors; `pytest tests/test_architecture.py tests/test_extension_bridges.py

   tests/test_extension_api.py tests/test_extensions.py -q` → 101 passed.

2. **`draw` grid contract changed to a single newline-joined string** (2026-10-19, lupa probe empirically verified):

   `list(LuaTable)` iterates out the **keys** (`[1, 2, 3]`), `t[:2]` silently returns `None`,

   `isinstance(LuaTable, Mapping)` is `False` but `.items()` is usable — Lua tables can't

   be used directly as `Sequence[str]` across the boundary. Changed to `handle:draw(grid, palette)`, where `grid` is

   a single string with the whole canvas newline-joined (Lua side `table.concat(rows, "\n")`);

   palette is normalized at the `CanvasScreen.draw` boundary with `dict(palette.items())`.

   Probe script verified per misc-rules §II then deleted.

3. **Step 1/2 implementation details**: CanvasScreen callback fields named `_key_sink` / `_tick_sink` /

   `_close_sink` (`_on_*` conflicts with Textual message-handler naming convention, pyright reports error empirically);

   `on_mount` does not add `@override` (consistent with `screensaver.py` precedent).

### Step Results

- [x] Step 1+2 (wave a, plan-executor execution + main-agent contract fine-tuning):

  pyright 0 errors; architecture/bridge 4 files 101 passed exit 0; commits `f007e84` / `7a67b79`.

- [x] Contract fix (main agent): `draw` changed to single-string grid + palette boundary normalization, commit `34ba94f`.

- [x] Step 4 (main agent personally executed): bilingual manual §2 list / §4.11 canvas API / §6 Lua table,

  en+zh each +45 lines; commit `2923c11`.

- [x] Step 3 (wave b, plan-executor "exec-lua" execution): tetris.lua (451 lines,

  module-table style, includes `mod.set_piece_source` deterministic injection seam), _yate dual-file

  open_canvas, test_lua_defs.py `LUA_SURFACE` registration; commit `79c2552`.

- [x] Step 5 (wave b, plan-executor "exec-tests" execution + main-agent appended end-to-end):

  test_canvas_screen.py / test_extension_bridges.py increment / test_lua_tetris.py

  (lupa fake api driven + real YateApp pilot end-to-end `:game tetris`, commits `69deae1` /

  `419c024`). Main-agent independent review: pyright yate/ + tests/ 0 errors;

  `pytest tests/test_lua_tetris.py tests/test_lua_defs.py tests/test_canvas_screen.py

  tests/test_extension_bridges.py -q` → 49 passed.

- [x] Review (code-review-expert): **approve**. 1 WARNING (canvas `on_key` callback

  has no exception guard, inconsistent with `_tick` path) + 2 SUGGESTION (editor closure `closed` race,

  open_canvas not in A13 rollback scope). WARNING and close race (preserve `on_close` semantics:

  `close()` goes through `mark_closed()`) already fixed with regression tests added (`72a40c5`); A13 suggestion registered

  not fixed — currently no use case opens canvas during setup (tetris only opens from `:game` command),

  will be filed separately if it appears in the future. Review note: two review skills failed to load (not found), fell back to single-viewpoint per role;

  its full pytest verified via background process exit 0.

- [x] Full gate (main agent personally ran, all exit 0):

  - `.venv\Scripts\python.exe -m pyright yate/ tests/` → 0 errors, 0 warnings

  - `.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75`

    → all green, **coverage 91.99%** (new `canvas_screen.py` 96%, `editor.py` 87%;

    tetris game logic is Lua, covered via lupa-driven tests)

  - `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` → 35 passed

- [x] Portable bundle check: `yate/extensions/tetris.lua` Tree'd into the bundle via `pack/_common.py` whole directory

  (zero spec change); lupa ships with the `[lua]` extra; end-to-end test walked the real

  `bundled_extensions_dir()` load path empirically.

- [x] Iteration round 2 (user interface feedback: character blocks → solid blocks, wider interface, in-screen score/level):

  canvas API adds the `"*"` glyph convention (palette key `"*"` provides the replacement glyph for all colored cells,

  grid data still uses block letters); layout rearranged into three-column framed borders (left stats: score/level, middle tetris

  board, right next preview + help key table, 59x22, blank cells no dots). **Discovered during implementation**: Lua

  strings are byte strings, UTF-8 border characters (3 bytes/column) break `#`/`sub` column arithmetic — borders changed to

  ASCII (`+ - |`, byte=column), help arrows manually padded with explicit display width. Empirically verified:

  pyright whole repo 0 errors; pytest all green, coverage 92.00%; architecture 35 passed;

  lupa visual smoke single-frame layout check (probe script deleted). Commit `1186d73`.
