# Wave A: Python Pipeline (Data Storage + `api.data` + Shared Lua Module Preload)

Parent: [overview.md](overview.md) ｜ Master plan: [../games-pack-plan.md](../games-pack-plan.md)

## I. Goals and Non-Goals

**Goals**

1. Add an L0 leaf module `yate/services/data_store.py`: controlled text read/write under `~/.yate/data` (path safety + atomic writes).

2. Add the `api.data` bridge (`DataExtensionBridge`), and expose `yate.data.read/write/remove/list` on the Lua side.

3. Make `yate/extensions/lib/*.lua` preloaded into every Lua runtime via `package.preload`,

   so game files can `require("game_engine")` to reuse the same source code.

4. All three items above have unit tests, and the three-way sync guard in `tests/test_lua_defs.py` still holds.

**Non-Goals**

- No directory-level API (no absolute paths, no `~`, no `..`).

- No new dependencies (no JSON library, no `portalocker`).

- No change to the canvas rendering contract.

## II. Investigation Findings

| Fact | Evidence |

|---|---|

| Lua extensions each run an independent runtime; shared code can only go through `package.preload` | `yate/services/extensions/lua/runtime.py:85-97` |

| Existing API has no file read/write; `yate.shell` is the only process channel | `yate/services/extensions/api.py:520-535` |

| The `~/.yate/data` constant already exists in `logs.py` (only for logs/crash) | `yate/logs.py:79-80` |

| `_yate.lua` / `_yate.d.lua` / the Python side must be kept in sync function by function | `tests/test_lua_defs.py:33-88` |

| `loader._load_lua` is the sole creation point of the runtime | `yate/services/extensions/loader.py:184-189` |

| `services/*` belong to L0, importing `editor_view` is forbidden | `architecture-boundaries.md` R4 |

| The bundled directory is packaged wholesale (adding `lib/` is bundled automatically) | `pack/_common.py:179-183` |

## III. A1: `yate/services/data_store.py` (new)

Module docstring (English) states: the write surface only covers `~/.yate/data`; the crash/trace files in `logs.py` do not pass through this module;

path rules are centralized here, to be shared by `api.data` and future persistence.

```python

DATA_DIRNAME: str = "data"



def data_root() -> Path: ...              # Path.home() / ".yate" / DATA_DIRNAME (not created)

def resolve(relative: str) -> Path: ...   # return absolute path after validation (not created)

def read_text(relative: str) -> str | None: ...

def write_text(relative: str, text: str) -> None: ...

def remove(relative: str) -> bool: ...

def names(relative_dir: str) -> list[str]: ...

```

Validation rules (`resolve`):

1. `relative` must be a non-empty `str` (otherwise `ValueError`);

2. `Path(relative)` must not be absolute, must have no drive letter, and no component may be `..`;

3. After normalization it must still lie within `data_root()` (`Path.is_relative_to` as a fallback);

4. Do not expand `~` (if present it is treated as an ordinary relative name, and still ends up under data_root).

Write semantics:

- `write_text`: first `parent.mkdir(parents=True, exist_ok=True)`, write a same-directory temp file

  `<name>.<pid>.tmp` (`encoding="utf-8"`, `newline=""`), then `tmp.replace(target)`;

  any `OSError` at any step is propagated directly (the bridge converts it to `False`).

- `read_text`: returns `None` if the file does not exist; on decode failure (`UnicodeDecodeError`) returns `None` and logs `log.warning`.

- `remove`: deletes and returns `True` if present, otherwise `False`.

- `names`: returns `[]` if the directory does not exist; otherwise returns the file names in ascending order (non-recursive).

Logging: `log = tracing.get_logger(__name__)` (R12).

## IV. A2: `DataExtensionBridge` (appended to `bridges.py`)

Place it after `DocsExtensionBridge` and before `ActionExtensionBridge`:

```python

class DataExtensionBridge:

    """``api.data`` -- small text documents under ``~/.yate/data``."""

    def read(self, name: str) -> str | None

    def write(self, name: str, text: str) -> bool

    def remove(self, name: str) -> bool

    def list(self, prefix: str) -> list[str]

```

- Delegates entirely to `data_store`; `ValueError` / `OSError` are all converted to `None` / `False` / `[]` and logged via `log.warning`

  — scripts are user code, and a single failed disk write must not crash the canvas callback.

- Has no registration state, so it does not participate in the A13 rollback scope.

## V. A3: `api.py` wiring

- End of `ExtensionAPI.__init__`: `self._data = DataExtensionBridge()` (placed after `self._actions`).

- New property:

```python

@property

def data(self) -> DataExtensionBridge:

    """Read/write small text documents under ``~/.yate/data``."""

```

- Add `data` to the bridge list in the module docstring.

- `ExtensionContext` is unchanged (no injection needed; `data_store` is a pure-function module).

## VI. A4: `lua/library.py` add `lua_module_sources()`

```python

#: Sub-directory of the bundled extensions holding requirable Lua modules.

LUA_LIB_DIRNAME: str = "lib"



def lua_module_sources() -> dict[str, str]:

    """Read every bundled shared Lua module (``lib/*.lua``), keyed by stem."""

```

- Directory does not exist → `{}` (backward compatible: old installs without `lib/` do not error).

- Single file read failure → `RuntimeError` (same stance as `lua_api_library_source`: corrupted install should fail fast).

- Read in sorted order; `dict` preserves order.

## VII. A5: `lua/runtime.py` support preloaded modules

```python

def create_runtime(

    api: object,

    library_source: str,

    modules: Mapping[str, str] | None = None,

) -> Any:

```

- After registering `yate` and before returning:

```python

for name in sorted(modules or {}):

    preload[ name ] = _compile_chunk(runtime, modules[name], f"={_MODULE_CHUNK_PREFIX}{name}")

```

- Add constant `_MODULE_CHUNK_PREFIX: str = "lib."` (chunkname only allows unquoted ASCII;

  the stem is determined by the file name; at implementation time validate that `name` contains only `[A-Za-z0-9_]`, otherwise `ValueError`).

- Add a "shared modules" section to the docstring: modules use the same mechanism as `yate`; what `require` returns is **each runtime's own** copy.

## VIII. A6: `loader.py` argument passing

In `_load_lua`, change to:

```python

runtime = create_runtime(self.api, lua_api_library_source(), lua_module_sources())

```

Add `lua_module_sources` to the import line synchronously; the module docstring needs no change.

## IX. A7: Lua side and declarations

`_yate.lua`:

```lua

-- Persistent data under ~/.yate/data (one JSON document per game, ...).

yate.data = {}



function yate.data.read(name) return api.data.read(name) end

function yate.data.write(name, text) return api.data.write(name, text) end

function yate.data.remove(name) return api.data.remove(name) end

function yate.data.list(prefix) return api.data.list(prefix) end

```

- Add four lines to the top export list; `---@param` / `---@return` annotations complete (`list` returns a Python list, note it is 0-based).

- `_yate.d.lua` mirrors function by function (`---@param name string` / `---@return string|nil`, etc.),

  the file header description unchanged.

`tests/test_lua_defs.py`:

- `LUA_SURFACE` adds `data.read` / `data.write` / `data.remove` / `data.list`;

- `PYTHON_SURFACE` adds `data` (appears as `api.data.*` in `_yate.lua`; the regex `api\.(\w+)` matches `data`).

## X. Tests

### 10.1 `tests/test_data_store.py` (new)

| Case | Assertion |

|---|---|

| `test_read_missing_file_returns_none` | not exists → `None` |

| `test_write_then_read_roundtrip_creates_parents` | after writing `games/x.json` the directory exists and content matches (including Chinese/emoji) |

| `test_write_is_atomic_and_leaves_no_temp_file` | two consecutive writes, only the target file remains in the directory |

| `test_write_replaces_previous_content` | second write overwrites |

| `test_rejects_absolute_and_traversal_names` | `"/etc/passwd"`, `"../x"`, `"a/../../b"`, `"C:\\x"`, `""` → `ValueError` |

| `test_remove_reports_whether_the_file_existed` | `True` / `False` |

| `test_names_lists_files_sorted_and_tolerates_missing_dir` | ascending; missing directory `[]` |

### 10.2 `tests/test_extension_bridges.py` (append)

| Case | Assertion |

|---|---|

| `test_api_exposes_a_data_bridge` | `api.data` is `DataExtensionBridge` |

| `test_data_bridge_roundtrip_under_the_isolated_home` | write → read → list → remove full chain (`isolated_home` already points the home directory to a temp dir) |

| `test_data_bridge_reports_invalid_names_as_false` | writing `"../evil"` returns `False`, no exception raised |

| `test_runtime_preloads_shared_lua_modules` (`@requires_lupa`) | `create_runtime(api, lib_src, {"demo": "return {n = 41 + 1}"})` → `require("demo").n == 42` |

## XI. Acceptance Commands

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/test_data_store.py tests/test_lua_defs.py tests/test_extension_bridges.py -q

```

Pass criteria: pyright zero diagnostics; all three files green (the three sync guards in `test_lua_defs.py` must remain green).

## XII. Risks

| Risk | Mitigation |

|---|---|

| `Path.replace` fails across drives on Windows | temp file and target are in the same directory, no cross-drive |

| `api.data` unbounded, scripts fill the disk | docs state "only small JSON"; single file > 1 MB handled by future rate limiting (not done this time, registered as a non-goal) |

| New `lib/` mistakenly loaded by the loader | loader only globs the top level (Fact 1); asserted by Wave B tests |

| Preloaded module compile failure drags down all extensions | compile error is raised in `create_runtime`; `_load_lua` already has try/except logging to `record.error` |
