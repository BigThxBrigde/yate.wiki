# plan-d (W-D): services / syntax / extensions — 10 items

- Wave: W-D (depends on W-A; runs in parallel with W-B / W-C)

- Exclusive files (**modify only these**): `yate/services/fonts.py`, `yate/services/yxp.py`, `yate/services/shell.py`,

  `yate/logs.py`, `yate/editor_syntax/engine.py`, `yate/editor_syntax/regex_backend.py`,

  `yate/editor_syntax/langdefs.py`, `yate/services/extensions/bridges.py`,

  `yate/services/extensions/loader.py`, `yate/services/extensions/api.py`,

  `yate/extensions/example_ext.py.example`;

  Tests: `tests/test_fonts.py`, `tests/test_yxp.py`, `tests/test_tools_yxp.py`, `tests/test_shell.py`,

  `tests/test_tracing.py`, `tests/test_syntax_engine.py`, `tests/test_extension_api.py`,

  `tests/test_extension_bridges.py`, `tests/test_extension_examples.py`, `tests/test_extensions.py`

- Inputs: review record §五 M-7/M-8, §六 m-3/m-4/m-6/m-8/m-14/m-15/m-17/m-18

- Boundary constraints: internal changes to `services/extensions/` are allowed, but **the 14 public names in the facade `__init__.py` are frozen**

  (R14 guards `test_extension_facade_exports_the_frozen_plugin_names` which must stay green).

## 1. M-7 (MAJOR) `yate/services/fonts.py:387-388` non-dict `profiles`

**Fix**:

```python

    profiles_raw = data.setdefault("profiles", {})

    if not isinstance(profiles_raw, dict):

        return False, "unsupported settings.json: profiles is not an object"

    profiles = cast(dict[str, Any], profiles_raw)

    defaults_raw = profiles.setdefault("defaults", {})

    if not isinstance(defaults_raw, dict):

        return False, "unsupported settings.json: profiles.defaults is not an object"

    defaults = cast(dict[str, Any], defaults_raw)

```

**Regression test** (`tests/test_fonts.py`):

`test_legacy_profiles_list_is_reported_not_raised` (write `{"profiles": [{"name": "x"}]}` → returns `(False, msg)`, does not raise).

## 2. M-8 (MAJOR) `yate/services/yxp.py:304-314,416-432` no per-member size cap

**Fix** (add module constants + bounded read helper):

```python

#: Hard caps for one .yxp payload (extensions are small scripts).

MAX_MEMBER_BYTES: Final[int] = 32 * 1024 * 1024

MAX_PAYLOAD_BYTES: Final[int] = 128 * 1024 * 1024

```

- `_read_member(zf, rel) -> bytes`: read in chunks via `zf.open(rel)`, raise

  `YxpError(f"{source}: member {rel!r} exceeds the size cap")` once the accumulated size exceeds `MAX_MEMBER_BYTES` (do not trust `ZipInfo.file_size`,

  to defend against a lied-about compressed package);

- `_verify_digests` and `_member_bytes` uniformly go through this helper;

- `read_package` validates the payload: `sum(zi.file_size for zi in zf.infolist() if zi.filename in payload)`

  reject immediately if it exceeds `MAX_PAYLOAD_BYTES` (fail fast, skipping extraction).

**Regression test** (`tests/test_yxp.py`):

- `test_oversized_member_is_rejected_before_extraction` (build a zip with a single member > cap, assert `YxpError` and no files written to disk)

- `test_declared_small_but_actually_large_member_is_rejected` (`ZipInfo.file_size` tampered to a small value,

  rejected by actual bytes during streaming read)

## 3. m-3 (MINOR) `yate/extensions/example_ext.py.example:76,89` missing `mark_content_changed`

**Fix**: in both places, after `buf.lines[row] = ...`, add `buf.mark_content_changed()`.

**Regression test** (`tests/test_extension_examples.py`): `test_upper_command_marks_the_buffer_changed`

( after calling `:upper`, `buffer.content_version` increments and `document.modified` is true).

## 4. m-4 (MINOR) `yate/editor_syntax/engine.py:83` `# type: ignore`

**Fix**: `return cast(SyntaxBackend, ts_backend)`, add `from typing import cast` (same group as `Protocol`),

remove the ignore comment; keep the original explanatory comment.

## 5. m-6 (MINOR) `yate/editor_syntax/regex_backend.py:384-388` `#` inside quotes treated as comment

**Fix**: add `_comment_start(line: str, marker: str) -> int`: scan character by character, maintain single/double quote state

(including `\` escaping), return the index only when `marker` is hit outside quotes; `_tokenize_config_line` uses it instead.

**Regression test** (`tests/test_syntax_engine.py`):

`test_config_hash_inside_a_string_is_not_a_comment` (`key = "a#b" # real` → `"a#b"` is still a string,

`# real` is a comment).

## 6. m-8 (MINOR) `yate/services/extensions/bridges.py:159-170` language registration not rollbackable

**Fix** (complete the undo surface of A13):

1. `langdefs.py` adds `drop_language(*keys: str) -> None` (only deletes registry entries; the builtin table is protected by a `_BUILTIN_KEYS`

   snapshot — deleting a builtin key raises `ValueError`, same semantics as `unregister_character`);

2. `engine.py` adds `unprefer_regex(*filetypes: str) -> None` (`_REGEX_PINNED.discard`);

3. `HighlightExtensionBridge` constructor changes to `__init__(self, record_undo: RollbackHook)`,

   `register` records undo: restore the previous spec (if present `register_language(prev, *keys)`, otherwise `drop_language(*keys)`)

   - `unprefer_regex(*keys)`;

4. `api.py:128` passes `self._record_undo` at construction;

5. `SpriteExtensionBridge.register` and `LspExtensionBridge.register_server` use the existing

   `unregister_character` / `LspManager.unregister_server` (add a minimal implementation inside the manager if absent)

   to record undo; `SyntaxExtensionBridge.register_tree_sitter` — if there is no deregistration API, add minimally

   `ts_backend.drop_grammar(name)` per "minimal usable" and document it in the docstring.

**Regression test** (`tests/test_extension_bridges.py` / `tests/test_extension_api.py`):

- `test_failed_setup_rolls_back_a_registered_language` (extension `setup` calls `register` then `raise` →

  `available_filetypes()` does not contain the key, builtin highlight not overwritten)

- `test_failed_setup_rolls_back_a_registered_sprite` (sprite, same pattern)

- facade freeze case (`tests/test_architecture.py` 36 passed) stays green

## 7. m-14 (MINOR) `yate/services/yxp.py:476-491` stale file deleted even when backup fails

**Fix**: on read failure `continue` (skip deleting that file), no longer "log failure yet still unlink":

```python

            try:

                previous[rel] = target.read_bytes()

            except OSError:

                log.warning("could not read stale file %s; keeping it", target)

                continue

```

**Regression test** (`tests/test_yxp.py`): `test_stale_file_whose_backup_fails_is_kept` (`monkeypatch`

makes `read_bytes` raise `OSError` → file still present, `removed` does not contain that file).

## 8. m-15 (MINOR) `yate/logs.py:347-361` handle leak on header write failure

**Fix**: hoist `handle: IO[str] | None = None` before the `try`; in the `except (OSError, ValueError)` branch

`if handle is not None: handle.close()` (then fall back to `faulthandler.enable(file=sys.stderr)`).

**Regression test** (`tests/test_tracing.py`): `test_header_failure_closes_the_handle` (`monkeypatch`

makes `_write_header` raise `OSError`, assert the passed-in handle is `closed`).

## 9. m-17 (MINOR, performance) `yate/services/extensions/loader.py:104-109` dedup is O(n²)

**Pre-measurement** (`overview.md` §四): time the dedup loop in `load_file` under 50 loaded items; if the reduction is < 30%, register as "do not fix".

**Fix**: `LoadedExtension` dataclass gains a `resolved: Path` field (filled once at load time);

the `sources` section switches to set lookup (`self._resolved: set[Path]`, add at load time), the dedup loop is removed.

**Regression test** (`tests/test_extensions.py`): `test_same_script_loaded_through_two_sources_is_loaded_once`

(existing semantics) + `test_duplicate_detection_does_not_resolve_repeatedly` (count `Path.resolve`).

## 10. m-18 (MINOR) `yate/services/shell.py:51-57` silently swallows exceptions

**Fix**: change the `pass` in `except OSError:` to

`log.warning("could not kill the timed-out shell (pid %d)", proc.pid, exc_info=True)`.

**Regression test** (`tests/test_shell.py`): `test_kill_failure_is_logged` (`monkeypatch` makes `kill` raise

`OSError`, `caplog` asserts one WARNING).

## Acceptance commands

```powershell

.\.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.\.venv\Scripts\python.exe -m pytest tests/test_fonts.py tests/test_yxp.py tests/test_tools_yxp.py tests/test_shell.py tests/test_tracing.py tests/test_syntax_engine.py tests/test_extension_api.py tests/test_extension_bridges.py tests/test_extension_examples.py tests/test_extensions.py tests/test_architecture.py -q --cov-fail-under=0

```

## Risks and rollback

- m-8 touches the extension registration surface: must ensure the 14 public names and signatures in `services/extensions/__init__.py` are unchanged,

  the rollback-failure case must demonstrate "registry restored after setup error".

- If M-8's size cap conflicts with real packaging artifacts (`--install-extension` installing a self-built large package), first check `tests/`

  fixtures and the example package sizes in `docs`, write the cap into `yate/docs/extensions.*.md` if necessary.

- Rollback: per-item `git revert`; m-8's rollback must include the `api.py` constructor signature.
