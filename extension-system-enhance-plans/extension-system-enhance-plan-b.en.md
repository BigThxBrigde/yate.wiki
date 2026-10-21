# plan-b — Lua bridge subpackage + setup/teardown mirroring (wave-2, parallel with plan-c)

Parent plan: [../extension-system-enhance-plan.md](../extension-system-enhance-plan.md)

## Goal

1. Split `services/lua_extensions.py` (a flat 153-line module) into a `services/lua/` package,

   aligned with the Python-side `extension_api` / `extension_bridges` layering;

2. Mirror the Python hook model in Lua scripts: explicit `setup(api)` / `teardown(api)` global functions,

   while preserving "toplevel is setup" backward compatibility;

3. Add EmmyLua (`---@`) annotations to `_yate.lua` — the Lua equivalent of "open pyi",

   for lua-language-server completion (single source of truth, no separate `.d.lua` emitted).

## Changed Files (exclusive list)

| File | Action |
|---|---|
| `yate/services/lua/__init__.py` | New: package docstring (**no re-export**, §三.5 service packages forbid re-export) |
| `yate/services/lua/library.py` | New: `is_lua_available` / `lua_api_library_source` (migrated from the original module) |
| `yate/services/lua/runtime.py` | New: `create_runtime` / `_compile_chunk` / `run_extension` + new setup mirroring logic |
| `yate/services/lua_extensions.py` | Delete (no other importer besides loader; delete after verification) |
| `yate/services/extension_loader.py` | Imports changed to `yate.services.lua.library` / `.runtime`; `_load_lua` unchanged (run_extension signature unchanged) |
| `yate/extensions/_yate.lua` | Add `---@param`/`---@return` annotations to all functions; add header comment explaining both setup/teardown styles |
| `tests/test_lua_extensions.py` (modify if exists, create if not) | Lock package import path + setup mirroring behavior + toplevel compatibility |

## Design

Setup mirroring semantics (`runtime.run_extension`):

1. `runtime.execute("teardown = nil; setup = nil")` (prevent leakage from previous chunk,

   clearing setup as well);

2. Execute chunk toplevel (compatibility mode: toplevel is setup);

3. Read global `setup`: if callable → call with the in-runtime `api` global as argument

   `setup(api)` (A13 scope wrapped by loader, rollback overrides registrations of explicit setup);

4. Read global `teardown`: if callable → return to loader (existing semantics unchanged).

The evaluation order guarantees backward compatibility: existing scripts without a `setup` global behave byte-for-byte identically.

Package structure (aligned with §三.5: service package root does not re-export, heavy implementations do not live in package root):

```
yate/services/lua/

  __init__.py   # docstring: deliberately not re-exported

  library.py    # availability probe + library source reading (light)

  runtime.py    # runtime lifecycle + chunk compilation + hook extraction (heavy)
```

The lupa dynamic import and `Any` annotation discipline are preserved as-is (no stubs, rationale comments migrate along).

## Steps

1. Create the three files in `services/lua/`, moving existing functions (pure migration, no behavior change).

2. `runtime.py` implements setup mirroring (step semantics above).

3. `extension_loader.py` import changes; `lua_extensions.py` deleted.

4. `_yate.lua` annotations and header comment (no runtime behavior change).

5. Tests: import path (`from yate.services.lua.library import is_lua_available`),

   explicit setup call order (toplevel before setup), teardown extraction, no-setup compatibility,

   registration rollback on setup failure.

## Acceptance Commands

```text

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/test_lua_extensions.py tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

```

## New Test Checklist

- `test_lua_package_import_paths`

- `test_explicit_setup_hook_called_after_chunk`

- `test_toplevel_only_script_still_loads` (compatibility)

- `test_setup_failure_rolls_back_registrations`

- `test_teardown_global_extracted`

## Rollback

git restore `lua_extensions.py` + `extension_loader.py` import lines; delete the new package directory.
