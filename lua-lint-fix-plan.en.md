# lua-lint-fix-plan (Fixing All IDE Lua Diagnostic Warnings)

- Baseline: `master` @ `b2ac11f` (v0.2.12), branch `fix/lua-lint`, worktree `D:/Programming/yate-lua-lint`

- Trigger: User requested "fix all lua lint errors"

- Nature: Non-trivial task (6 files, requires investigation of IDE diagnostic behavior first), following `task-orchestration.md` §2 closed-loop process

## I. Current-State Evidence (Measured 2026-10-23)

IDE "Lua Diagnostics" reports **321 WARNINGs** in total (`read_lints` measured):

| File | Count | Composition |
|---|---|---|
| `lib/game_engine.lua` | 3 | `undefined-global python` (261/261/262) |
| `lib/engine_json.lua` | 1 | `need-check-nil` (292) |
| `snake.lua` | 72 | `inject-field` + `need-check-nil` + `undefined-field` (`snake` / `int`) |
| `tetris.lua` | 79 | `inject-field` + `need-check-nil` + `undefined-field` (`best`) |
| `pacman.lua` | 79 | `inject-field` + `need-check-nil` |
| `nethack.lua` | 87 | `inject-field` + `need-check-nil` + `undefined-field` (`int` / `seed` / `state`) |

Root cause (confirmed by reading source, mapped one-by-one):

1. The four games use `local state = nil` (snake:65 / tetris:126 / pacman:120 / nethack:114) as the
   "not started" sentinel, so LuaLS infers `state` as a **nil type**: assignment side reports `inject-field`,
   read side reports `need-check-nil` / `undefined-field`;

2. `snake.lua:71`'s `rng`, `nethack.lua:117`'s `combat` are likewise `local X = nil` then assigned
   `engine.rng(...)`, reading `int` / `state` reports `undefined-field`;

3. `game_engine.lua:261-262`'s `python` is a **lupa-injected global** (same origin as `yate` / `api`),
   not registered in `.luarc.json`'s `diagnostics.globals`;

4. `engine_json.lua:292`'s `out[key] = value`: `parse_string()` returns `nil, err` on failure,
   so `key` is `string?`, using a nullable value as an index triggers `need-check-nil`.

The repo's own gate differs from this task: `python tools/lint_lua.py` → **0 issue(s)**, exit code 0.

## II. Probe Conclusions (Key Facts Deciding the Approach)

All three probe conclusions are measured, not inferred:

1. **`.luarc.json` is read and applied by the IDE**: after clearing `diagnostics.globals`, `game_engine.lua`
   immediately gains 14 more `undefined-global yate`; after adding `python` back, the 3 `python` warnings **drop to zero**
   (config application has about a 10–15 second delay; reading too early yields stale results).

2. **`require("game_engine")` is not resolved on the IDE side**: `games.lua` probe `engine.nosuchfield = 1`
   and `local r = engine.rng(1); r.nosuchfield = 1` (with `---@return EngineRng` probe on `game_engine.lua`)
   **both yield zero diagnostics**; adding `runtime.path` pointing to `lib/?.lua` still yields zero diagnostics.
   → **Shared types cannot propagate across files**, they can only be self-declared within the file being diagnosed.

3. **Newly created files do not enter the diagnostic set**: a temporary `__probe.lua` writing an undefined global also yields zero diagnostics; annotations only take effect on existing files already in the diagnostic set.

## III. Goals and Non-Goals

**Goal**: Zero out Lua diagnostics in the 6 files, and **add no new** warnings; zero change to runtime behavior
(changes are entirely Lua comments and `.luarc.json` config, no executable statements).

**Non-goals**:

- No refactoring of game logic, no changing `state`'s nil sentinel semantics;
- No changing `tools/lint_lua.py` (repo gate already green);
- No touching `_yate.lua` / `_yate.d.lua` (drift guard surface of `tests/test_lua_defs.py`);
- No adding bundled files.

## IV. Alternative Approaches and Rejection Rationale

| Approach | Conclusion | Rationale |
|---|---|---|
| **A**: Per-file EmmyLua `---@class` / `---@type` self-declaration + `.luarc.json` registering `python` + `---@cast` | **Adopted** | Pure comments, zero runtime risk, and solidifies `state`'s field surface into a checkable type (typo'd field names get caught) |
| B: Change `state` to "never nil" (declare then `reset()`) | Rejected | `snapshot()` returns `{}` before game start, the `state ~= nil` branch of `set_food_source` is pinned by `tests/test_lua_game_snake.py` etc.; changes runtime behavior, risk/reward disproportionate |
| C: `.luarc.json`'s `diagnostics.disable` turning off `need-check-nil` / `inject-field` / `undefined-field` | **Adopted (user ruling, overrides this table's original verdict)** | Main agent's original verdict was "rejected" (equivalent to muting, would mask real field typos); 2026-10-23 user's three-way ruling switched to C, Lua source untouched |
| D: New `_engine.d.lua` meta file to consolidate shared types | Rejected | Probe 2 proves require is not resolved, `workspace.library` meta visibility cannot be self-proven; adding a bundled file for 2 files / 6 warnings is not worth it |

## V. Step-by-Step Implementation

| Wave | File | Change | Acceptance |
|---|---|---|---|
| W1 | `.luarc.json` | add `"python"` to `diagnostics.globals` | Done and measured: 3 `python` warnings drop to zero |
| W2 | `lib/engine_json.lua` | add `---@cast key string` before `out[key] = value` | `engine_json.lua` diagnostics 1 → 0 |
| W3 | `snake.lua` | `---@class SnakeCell` / `SnakeState` (13 fields) + `---@type SnakeState` on `state`; `---@type EngineRng` on `rng` | 72 → 0 |
| W4 | `tetris.lua` | `---@class TetrisState` (15 fields) + `---@type TetrisState` on `state` | 79 → 0 |
| W5 | `pacman.lua` | `---@class PacmanState` (incl. pellets/pac/pending/ghosts/fright_* etc.) + `---@type PacmanState` on `state` | 79 → 0 |
| W6 | `nethack.lua` | `---@class NethackState` (incl. floor/px/py/monsters/items/depth/hp/max_hp/gold/weapon/turn/seed/glyphs/alive) + `---@type NethackState` on `state`; `---@type EngineRng` on `combat` | 87 → 0 |

W3–W6 touch non-overlapping files and can run in parallel; within each wave, declare the class first, then attach annotations, then run the probe.

Field lists follow each file's `reset()` / `new_game()` constructor plus subsequent assignments (snake:136-147+153/154,
tetris:321-337, pacman:308-320+301/302/303, nethack:355-365 / 476-491 + gen_floor assignment section).

`EngineRng` class is declared once each in snake and nethack (probe 2 already proved cross-file sharing is impossible); if the IDE reports a duplicate class name, fall back to two names `SnakeRng` / `NethackRng`, without introducing a third approach.

## VI. Verification Method (Deviation Log, Requires Approval)

Lua diagnostics are **produced only within the IDE workspace**: in worktree `D:/Programming/yate-lua-lint`, `read_lints` consistently returns 0 (the same source files show 321 in the main workspace). Therefore this task uses the probe method for verification:

```mermaid

flowchart LR

    A["worktree edit .lua / .luarc.json"] --> B["copy to main workspace same-name file"]

    B --> C["wait 10-15 seconds (config/index delay)"]

    C --> D["read_lints that file"]

    D -->|"zero"| E["next wave"]

    D -->|"still warnings"| F["adjust annotation in place then re-test"]

    E --> G["final git restore main workspace, restore clean"]

```

- The main workspace (`d:/Programming/yate`) is used during the task only for **read-only temporary overlays**, uniformly restored via `git restore` at the end, final `git status` must be clean;

- The worktree is the only commit/landing point; commits happen only on the `fix/lua-lint` branch (commit only, no push).

## VII. Gate (Run by Main Agent, All Within Worktree)

```powershell

Set-Location D:/Programming/yate-lua-lint

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/ pack/

.venv\Scripts\python.exe -m pytest tests/ -q -n auto

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov-branch -n auto

.venv\Scripts\python.exe tools/lint_lua.py

```

Plus per-file Lua diagnostic zero-out re-check (six consecutive `read_lints` checks).

## VIII. Risks and Rollback

| Risk | Handling |
|---|---|
| After annotating as non-nil, IDE reports new "always true/false" warnings | Probe re-test; if appears, change to `---@type XxxState|nil` and add explicit nil check at read sites (comment-surface adjustment only, no semantic change) |
| `state = { ... }` literal missing fields triggers assignment mismatch | Add `---@type XxxState` on the constructor, or mark post-assigned fields as optional `---@field best? integer` |
| Line width exceeds `tools/lint_lua.py`'s 100 characters | Wrap annotations; run `tools/lint_lua.py` once per wave |
| Probe copy pollutes main workspace | Final `git restore` + `git status --short` must be empty (`.luarc.json` also restored) |

Rollback: single commit `chore(lua): quiet nil-shaped state diagnostics in .luarc`, just `git revert`;
the only artifact is `.luarc.json`, no other files.

## IX. Execution Log (2026-10-23)

**Ruling**: User's three-way decision switched to approach C (mute config), A's per-file annotations **not executed**, Lua source untouched.

The 3 `python` items are `undefined-global`, not within C's three muted rules, so still handled as "register the real global"
(lupa-injected, same origin as `yate` / `api`) — this is a declaration, not a mute.

**Only landed change** `.luarc.json`:

```json

{

  "$schema": "https://raw.githubusercontent.com/LuaLS/vscode-lua/master/setting/schema.json",

  "runtime.version": "Lua 5.4",

  "workspace.library": ["yate/extensions"],

  "workspace.checkThirdParty": false,

  "diagnostics.globals": ["api", "yate", "python"],

  "diagnostics.disable": ["need-check-nil", "inject-field", "undefined-field"]

}

```

**Diagnostics measured (before/after)**: `yate/extensions` entire directory **321 → 0** WARNINGs; per-file re-check
`game_engine.lua` / `engine_json.lua` / `snake.lua` / `tetris.lua` / `pacman.lua` /
`nethack.lua` six consecutive checks all 0, no new warnings.

**Gate (run in worktree, all exit code 0)**:

| Gate | Result |
|---|---|
| `tools/lint_lua.py` | `0 issue(s)` |
| pyright strict | `0 errors, 0 warnings, 0 informations` |
| `pytest tests/ -q -n auto` | exit 0 |
| `pytest tests/test_architecture.py -q` | 36 passed |
| `pytest tests/ --cov=yate --cov-branch -n auto` | total coverage **91.95%** (≥ 75 met) |
| `tools.smoke_test run --jobs 4` | 112/112 scenarios, 1354/1354 checks (83.72s) |

**Deviation log**:

1. §VI's probe method executed as reported (copy `.luarc.json` to main workspace → wait 16s → `read_lints` →
   `git restore`); after final cleanup main workspace `git status --short` showed only one unrelated new untracked item
   `.trae/.ignore` (IDE's own artifact, not deleted, not committed).

2. Approach A's annotation work was not done; the `---@class` / `---@type` self-declaration need is therefore cancelled.

**Leftover note (unhandled, needs user decision)**: `yate/docs/extensions.{en,zh}.md` §4.14 presents the repo-root
`.luarc.json` as a recipe (a) example for "users copying into their own project". Now it carries
the three `diagnostics.disable` rules and the `python` global, so copiers will inherit them too. The bilingual manual was not touched this time
(editing docs requires bilingual sync, beyond this task's scope).
