# perf-audit-fixes-leaf-packs-plan-c (Member A3: P15 + P19 + P20)

Overview: [overview.md](overview.md). Evidence source: [review record](../../reviews/2026-10-26-perf-audit.md) §Minor P15/P19/P20.

## I. Goals

1. **P15 (minor)**: The tree-sitter backend re-encodes the entire document twice per highlight pass (`"\n".join(lines)` after encoding the whole thing, then encoding line by line again), and `ts.Parser` is rebuilt on every call; `_to_char` decodes each captured endpoint from the line-start prefix at O(byte_col) cost;

2. **P19 (minor)**: The Lua bundled API library re-reads from disk and recompiles on every extension load (`loader.py:188-195` calls `lua_api_library_source()` / `lua_module_sources()` once per extension, and the latter reads `library.py:36-75` without caching);

3. **P20 (minor)**: `workspace.walk_files` (workspace.py:240-301) re-traverses the entire tree on every call and performs one `is_dir()` stat per entry; ctrl+p and project-wide search each repeat this.

## II. Exclusive Files (only these may be modified; stop and report anything outside the list)

Product code:

- `yate/editor_syntax/ts_backend/backend.py`

- `yate/services/extensions/lua/library.py`

- `yate/services/extensions/loader.py`

- `yate/services/workspace.py`

Related tests (may modify / may add cases):

- `tests/test_ts_backend.py`, `tests/test_syntax_engine.py`,

  `tests/test_extensions.py`, `tests/test_lua_extensions.py`,

  `tests/test_workspace_filter.py`, `tests/test_app_palette.py`

## III. Implementation Notes

### P15 (backend.py)

1. Encode line bytes only once: `line_bytes = [line.encode("utf-8") for line in lines]`, supply parse input via `b"\n".join(line_bytes)` (replacing `text.encode`), and reuse the same list downstream;

2. Parser cache: a module-level `dict` (key = loaded language object / language name), reused via `get_parser(language)`; note whether py-tree-sitter's Parser can be reused across parses — if reusable, cache the Parser; if not, cache the language and reuse a singleton Parser (decide based on the actual tested API, do not guess);

3. `_to_char` (backend.py:139-143): sort multiple endpoints on the same line and perform gap incremental decoding (maintain a cursor of "decoded character count ↔ byte offset"), or build a byte↔character offset table once per line (preferable when a line has many endpoints); prefer the simpler, correct implementation — either approach is acceptable.

### P19 (library.py + loader.py)

1. Add `functools.lru_cache` to the results of `lua_api_library_source()` and `lua_module_sources()` (bundled resources are read-only and immutable; mind immutability of return values — if the returned dict/list is modified by the caller it will corrupt the cache; confirm no modification per current call usage, or return a copy / `MappingProxyType`);

2. The runtime is still built per extension (isolation design unchanged).

### P20 (workspace.py)

1. Add a TTL cache to `walk_files`: module-level or Workspace-instance-level (choose based on the existing caller structure — if callers go through a workspace instance, instance-level is cleaner), caching `(expires_at, files)`;

   TTL constant defaults to 5s (module-level named constant);

2. Expose `invalidate()` (or an equivalent method); palette / find_replace callers are not forced to change (they automatically benefit from the cache); if a caller's semantics require "refresh on panel open", the caller may call `invalidate()` first when opening — keep behavior predictable and record the choice;

3. Keep the limit logic (default 5000).

## IV. Acceptance Commands (within worktree)

```powershell

Set-Location d:\Programming\yate-perf-audit

.\.venv\Scripts\python.exe -m pyright yate/

.\.venv\Scripts\python.exe -m pytest tests/test_ts_backend.py tests/test_syntax_engine.py tests/test_extensions.py tests/test_lua_extensions.py tests/test_workspace_filter.py tests/test_app_palette.py -q

```

Add cases: P15 highlight results must match pre-change behavior (encoding path change with zero behavioral difference); P20 second call within TTL must not re-scan (monkeypatch time or count stats).

## V. Report Format

Change list → command and result summary → deviations and unresolved items.

## VI. Risks and Rollback

py-tree-sitter API differences (Parser reuse semantics) — decide the cached object based on the actual tested API, do not guess;

New files invisible within the 5s TTL cache window — already recorded in the overview as acceptable.

Rollback: this member's output is committed separately and can be reverted independently.
