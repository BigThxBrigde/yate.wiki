# plan_b — Lua Full-Member Mirror + IDE Lint Infrastructure (wave-2)

## Goal

NEXT STEPS point 3 + point 4: `_yate.lua` and the Python API share the same members; `_yate.d.lua` (`---@meta`) + `.luarc.json` give users' Lua scripts 0 diagnostics under lua-language-server; a mechanical drift-guard test locks all three surfaces bidirectionally (Python API / _yate.lua / _yate.d.lua).

## Prerequisites

wave-1 (plan_a) is complete and committed — the Lua wrapper forwards to `api.bind_action` / `api.unbind_key` / `api.theme` / `api.clipboard` / `api.docs` / `api.actions` / `api.ui.add_segment` / `api.events.EditorEvent`.

## Exclusive File List (sole ownership)

- `yate/extensions/_yate.lua`

- `yate/extensions/_yate.d.lua` (new)

- `.luarc.json` (new, repo root)

- `yate/extensions/lua.example`

- `tests/test_lua_extensions.py`

- `tests/test_lua_defs.py` (new)

## Precise Changes

### 1. yate/extensions/_yate.lua (comments/annotations in English only)

1. Sync the header block comment's "Exported functions" list by adding all new members (see below).

2. Add wrappers (all positional-only, nil explicitly fills defaults — reuse the nil-semantics note from bind_key L107-120):

   - `yate.events.subscribe(name, fn)`: name is a lowercase string ("document_saved" / "document_opened" / "document_closed" / "document_activated" / "diagnostics_updated" / "keymap_changed" / "theme_changed"), mapped to the uppercase enum members of `api.events.EditorEvent` (lupa attribute access); unknown name → `error("unknown event: " .. name)`; returns an unsubscribe closure (pass through the thunk returned by Python as-is).

   - `yate.ui.add_segment(id, provider, align, priority)`: `align or "right"`, `priority ~= nil and priority or 0`, forwards to `api.ui.add_segment`.

   - `yate.theme.set(name)` / `yate.theme.active()` (returns the theme name string).

   - `yate.clipboard.set(text)` (returns bool) / `yate.clipboard.get()`.

   - `yate.docs.all()` (Python list, 0-based) / `yate.docs.is_open(path)` (bool).

   - `yate.actions.run(name)` (bool) / `yate.actions.names()` / `yate.actions.has(name)`.

   - `yate.bind_action(spec, action, keymap)`: `keymap or "vsc"`; note "the action must already be registered before binding".

   - `yate.unbind_key(spec, keymap)`: `keymap or "vsc"`; returns bool.

   - `yate.keymaps = api.keymaps` (passed through as-is, with a comment).

3. Each new function carries `---@param` / `---@return` EmmyLua annotations (precedent L77-79); nested tables (yate.events, etc.) are organized above the function in the form `yate.events = {}`, or defined directly via `function yate.events.subscribe(...)` (choose the latter — best compatibility with LLS).

4. Do not touch existing functions and bridge-comment semantics.

### 2. yate/extensions/_yate.d.lua (new, `---@meta`)

- First line `---@meta yate`; the file contains only declarations and annotations, no executable logic (the meta file is never executed, and the loader skips loading it due to the `_` prefix).

- Declare the global `yate` table: every exported function (the existing 8 wrappers + passthrough fields + all new members) is declared one by one as `function yate.xxx(...) end` + `---@param`/`---@return` signatures consistent with _yate.lua.

- Event-name parameters use `---@param name string` + a comment listing the 7 valid values (or an `---@alias` enum union — choose whichever implementation is simplest).

- Header comment explains the purpose: after the IDE (VS Code Lua plugin / lua-language-server) adds this file to workspace.library, user scripts gain completion for `yate.*` and 0 unknown-global diagnostics.

### 3. .luarc.json (new, repo root; JSON has no comments, keep minimal)

```json

{

  "$schema": "https://raw.githubusercontent.com/LuaLS/vscode-lua/master/setting/schema.json",

  "runtime.version": "Lua 5.4",

  "workspace.library": ["yate/extensions"],

  "workspace.checkThirdParty": false,

  "diagnostics.globals": ["api"]

}

```

- `runtime.version` is 5.4 (the upper limit supported by LLS; when lupa embeds a higher version, 5.4 is the nearest usable tier — the only gap is multi-return-value semantics for require, which does not affect library-file lint).

- `workspace.library` makes `_yate.lua` / `_yate.d.lua` visible to all Lua files in the repo.

### 4. yate/extensions/lua.example (English comments)

- Add: under the explicit `setup(api)` style, demonstrate `yate.events.subscribe("document_saved", ...)` (including calling the returned unsubscribe in teardown), `yate.ui.add_segment`, `yate.bind_action("gq", "my_action")` (the order example of register_action first, then bind_action).

- Keep existing content, do not delete.

### 5. tests/test_lua_extensions.py (new cases)

- subscribe: a valid name maps to the corresponding EditorEvent enum and completes the subscribe/unsubscribe round-trip (using the real EventHub); an unknown name raises LuaError with an error message containing "unknown event".

- ui.add_segment: after registration it is visible via `api.ui.segments("right")`; nil align/priority fall back to defaults.

- theme.set/active, clipboard.set/get, docs.all/is_open, actions.run/names/has: monkeypatch injected callbacks or the bridge layer (consistent with existing test style).

- bind_action: after binding, the keymap lookup's action is the name (reuse the existing test's keymap fixture); unbind_key removes and returns True.

- Reuse the existing lupa skip mechanism (pytest.skip when lupa is absent).

### 6. tests/test_lua_defs.py (new, mechanical drift guard; pure text parsing, no lupa dependency)

- Constant `LUA_SURFACE`: the frozen set of all member names that _yate.lua should export (including nested dot-paths like `yate.events.subscribe`).

- Constant `PYTHON_SURFACE`: the frozen set of Python API member names that Lua must forward to (message/register_command/register_action/bind_key/bind_action/unbind_key/shell/open_path/save/buffer/doc/workspace/theme/clipboard/docs/actions/events/ui/keymaps/highlight/sprites/lsp/syntax).

- Assertion: parse `function yate.<path>(` lines in `_yate.lua` → equal to LUA_SURFACE (bidirectional: neither more nor less).

- Assertion: `api.<name>` references (regex `api%.([%w_]+)`, the Python-side equivalent `r"api\.(\w+)"`) cover all members of PYTHON_SURFACE.

- Assertion: parse `function yate.<path>(` declarations in `_yate.d.lua` → equal to LUA_SURFACE.

- Any drift (new function missing its meta / deleted function missing cleanup / Lua referencing a non-existent Python member) turns red.

## Hard-Rule Self-Check

- Rule 377: _yate.lua / _yate.d.lua / lua.example all use English comments and annotations.

- R6: tests and artifacts add 0 new Any/TYPE_CHECKING/ignore.

- `_yate.d.lua` uses the `_` prefix to ensure the loader never loads it (extension_loader.py:74).

- .luarc.json does not affect Python tests/packaging (not a resource directory, outside the wheel semantic surface; if a packaging test asserts on resource-manifest changes, sync the test_pack assertion — check first, then change).

## Acceptance Commands

```

python -m pytest tests/test_lua_extensions.py tests/test_lua_defs.py -q

python -m pytest tests/test_extension_examples.py -q

```

exit 0.

## Rollback

Single commit `feat(lua): mirror the python api surface and ship ide lint defs`; just revert.
