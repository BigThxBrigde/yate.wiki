# Sub-plan plan-i: Configuration Domain Refactoring — Single Options Table + config Split (A8 / A9 / A20 Review)

> Belongs to wave: **wave-4** (does not overlap with the extension-rollback-plan-d file; can run in parallel; executed by the main agent; depends on wave-3 plan-g completion — `prompt_completion.py` will then be under `yate/flows/`).

> Executor: **main agent**.

> Source: reviews A8 / A9 / A20.

## 1. Input

- A8: `:set` option knowledge is hardcoded in two places — `commands.py:190-253` the `_set` if/elif chain (keymap/theme/shell/terminal_height/show_hidden/readonly each with its own validation text, with `terminal_height`'s 3..40 check inline); `flows/prompt_completion.py:21-24` (post-migration path) the `_SET_OPTIONS` tuple maintains a second copy of option names; `prompt_completion.py:13` also imports `yate.editor_syntax.available_filetypes`.

- A9: `config.py` is 924 lines with multiple responsibilities (module docstring with yaterc description :1-50, constants table :61-81, dataclasses starting at :84, load/exec/merge/validate in the second half).

- A20: `editor.py:805-840`'s `set_readonly` / `set_filetype` are the `:set` backend setters (`set_theme` :778-803 likewise); after A8's table-driven landing, review editor.py line count.

## 2. Exclusive File List

1. `yate/config.py` (keep dataclasses and constants; slim down to "option schema + config dataclasses")

2. `yate/yaterc.py` (new: rc file discovery / exec loading / merging / validation / `load_config` / `default_rc_paths` / `user_config_path` / `find_project_config` / `RC_FILENAME`; keep L0, importing only `yate.config` dataclasses and `yate.logs`)

3. `yate/commands.py` (`_set` table-driven refactor)

4. `yate/flows/prompt_completion.py` (`_SET_OPTIONS` derived from the config options table)

5. `yate/editor.py` (no logic changes; only consolidate `:set`-related setters if the migration benefit is clear, see §3.4)

6. Consumer import updates: `yate/cli.py:299` (`load_config` / `default_rc_paths`), `yate/diagnostics.py:251` (in-function `from yate.config import find_project_config, user_config_path`), `tools/smoke_test/harness.py:35` and `tools/smoke_test/scenarios/palette_preview.py:24` (`load_config`)

7. `tests/test_architecture.py` (`UI_FREE_PACKAGES` add `"yaterc.py"` — R4 guard surface, beside the existing entry at config.py:88)

8. Tests: `tests/test_config.py` (verify import paths for load/validate cases), `tests/test_action_table.py` (`_set` behavior regression), new `tests/test_set_options.py`

## 3. Specific Changes

### 3.1 A9 — config.py split (do first, 3.2 depends on the new structure)

- `config.py` keeps: module docstring (rewritten as "configuration data model"), `_KNOWN_OPTIONS` / `_VALID_KEYMAPS` / `_VALID_KEY_PROTOCOLS` / `_VALID_TRACE_LEVELS` constants, all dataclasses (`YateConfig` / `LanguageServerSpec` / `ScreenSaverConfig` / `FilePreviewConfig`);

- `yaterc.py` takes: `RC_FILENAME`, rc discovery path functions, exec/merge/validate logic, `load_config` (including the N30 callback injection signature `load_config(register_theme=..., load_theme_paths=...)` moved as-is), `default_rc_paths` / `user_config_path` / `find_project_config`;

- Consumer updates (§2.6 list; in the 35-grep measurement only 6 imports moved symbols, the rest only use dataclasses and stay unchanged);

- After the split both files are each < 600 lines (estimated config ~350 / yaterc ~400).

### 3.2 A8 — single options table

Add to `config.py` (config-specific type, not a public type layer):

```python

@dataclass(frozen=True)

class SetOption:

    """One ``:set`` option: aliases, value parser and help text (A8)."""

    name: str                      # canonical name, e.g. "terminal_height"

    aliases: tuple[str, ...]       # e.g. ("filetype", "ft", "language", "lang")

    parse: Callable[[str], object | None]   # None = invalid value

    invalid_message: str           # warn text reused by commands._set

    summary: str                   # one-line hint for usage message

```

A built-in `SetOptionSpecs: tuple[SetOption, ...]` covers the 7 options (filetype alias group ft/language/lang; keymap; theme; shell; terminal_height — parser inlines the 3..40 check, eliminating the deviation from the separate config check; show_hidden; readonly — boolean parser is sunk from commands.py's `_parse_bool` into a shared `parse_bool`). Parsers are always pure functions and do not import editor.

- `commands.py:_set` becomes table-driven: parse key → look up table (including aliases) → on `parse` failure emit `invalid_message` → on success dispatch by `name` to the existing Editor method/callback map (`_APPLY: dict[str, Callable[[Editor, object], None]]`, a module-level table; apply is L3 responsibility and stays in commands.py); the usage message is assembled from `summary`, eliminating the duplicated text;

- `flows/prompt_completion.py:_SET_OPTIONS` becomes `from yate.config import set_option_names` (derives all names + aliases from `SetOptionSpecs`, including the filetype alias group), removing the hand-written tuple; `test_prompt_completion.py:126` (completion option-name case) regresses naturally.

### 3.3 Guard surface

`tests/test_architecture.py` `UI_FREE_PACKAGES` (:102) add `"yaterc.py"` — keep the R4 guard "session/registries/config/yaterc must not import editor_view" covering the new file.

### 3.4 A20 review

The `_set` backend setters (editor.py `set_readonly` / `set_filetype`) are Editor operations spanning session/lsp, and are **not migrated** (migrating to a flows module would instead create an Editor↔flows reverse coupling); after going table-driven just review the line count: if `(Get-Content yate\editor.py).Count` is still >800, keep it in the exemption list registered in wave-1 plan-a and backfill the measured line count — this is an explicit deviation record item.

## 4. New Tests and Verification Plan

`tests/test_set_options.py` (new):

1. `test_set_option_specs_cover_all_dispatched_options` — act: parse `SetOptionSpecs` and the `_APPLY` key set; assert: the two sets' canonical names are identical (the table and dispatch map do not drift; A8's "forgot-to-change-then-desync" is made mechanical).

2. `test_set_option_aliases_are_unique_across_specs` — act: collect all names+aliases; assert: no duplicates (`ft` must not belong to two options at once).

3. `test_terminal_height_parser_rejects_out_of_range` — arrange: take the `terminal_height` spec; act/assert: `parse("41") is None`, `parse("2") is None`, `parse("abc") is None`, `parse("12") == 12` (three boundary points at 3..40 + one type point).

4. `test_set_option_names_feed_prompt_completion` — act: compare `set_option_names()` against the actual completion set in `flows/prompt_completion.py`; assert: byte-for-byte equal (upstreams the guard of `test_prompt_completion.py:126`).

Behavioral regression (existing, assertions unchanged): `test_action_table.py`'s `:set` cases + `test_app_textual.py:3123-3133` (terminal_height 20/99/abc three-state pilot cases).

Verification commands (exit code 0):

```powershell

.venv\Scripts\python.exe -m pytest tests/test_set_options.py tests/test_config.py tests/test_action_table.py tests/test_prompt_completion.py tests/test_app_textual.py -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

(Get-Content yate\config.py).Count; (Get-Content yate\yaterc.py).Count; (Get-Content yate\editor.py).Count

```

Manual verification: launch yate and run `:set` (no value) to see the usage line, `:set terminal_height=41` and `=12` for the two-state messages, and `ctrl+p` to complete `:set` listing all option names.

## 5. Risks and Rollback

- Risk R2 (master plan): split misses a consumer update → §2.6 list + pyright unresolved-symbol errors as a safety net; `_set` table-driven change has a large behavioral regression surface → guarded by the existing three-state pilot cases.

- Rollback: the config split and the options table are two separate commits; rollback can revert only the options table (keeping the split).
