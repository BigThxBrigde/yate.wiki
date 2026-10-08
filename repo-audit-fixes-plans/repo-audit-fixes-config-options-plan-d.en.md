# Sub-plan plan-i: Config Domain Refactoring — Single Option Table + config Split (A8 / A9 / A20 Review)

> Belongs to wave: **wave-4** (no file overlap with extension-rollback-plan-d, can run in parallel; executed by main agent; depends on wave-3 plan-g completion — `prompt_completion.py` will then be located in `yate/flows/`).

> Executor: **main agent**.

> Source: reviews A8 / A9 / A20.

## I. Input

- A8: `:set` option knowledge hard-coded in two places — `commands.py:190-253` `_set` if/elif chain (keymap/theme/shell/terminal_height/show_hidden/readonly each with validation text, `terminal_height`'s 3..40 check inlined); `flows/prompt_completion.py:21-24` (post-migration path) `_SET_OPTIONS` tuple maintains a second copy of option names; `prompt_completion.py:13` also imports `yate.editor_syntax.available_filetypes`.

- A9: `config.py` 924 lines with multiple responsibilities (module docstring yaterc description :1-50, constant table :61-81, dataclasses from :84, load/exec/merge/validate in the latter half).

- A20: `editor.py:805-840` `set_readonly` / `set_filetype` are `:set` backend setters (`set_theme` :778-803 likewise); after A8's table-driven landing, review editor.py line count.

## II. Exclusive File List

1. `yate/config.py` (keep dataclasses and constants; slim down to "option schema + config dataclass")

2. `yate/yaterc.py` (new: rc file discovery / exec loading / merge / validation / `load_config` / `default_rc_paths` / `user_config_path` / `find_project_config` / `RC_FILENAME`; keep L0, import only `yate.config` dataclasses and `yate.logs`)

3. `yate/commands.py` (`_set` table-driven refactoring)

4. `yate/flows/prompt_completion.py` (`_SET_OPTIONS` derived from config option table)

5. `yate/editor.py` (no logic change; only consolidate `:set`-related setters if the migration benefit is clear, see §3.4)

6. Consumer import updates: `yate/cli.py:299` (`load_config` / `default_rc_paths`), `yate/diagnostics.py:251` (intra-function `from yate.config import find_project_config, user_config_path`), `tools/smoke_test/harness.py:35` and `tools/smoke_test/scenarios/palette_preview.py:24` (`load_config`)

7. `tests/test_architecture.py` (`UI_FREE_PACKAGES` append `"yaterc.py"` — R4 guard surface, beside the existing entry at config.py:88)

8. Tests: `tests/test_config.py` (import path check for load/validate cases), `tests/test_action_table.py` (`_set` behavior regression), new `tests/test_set_options.py`

## III. Specific Changes

### 3.1 A9 — config.py split (do first, 3.2 depends on the new structure)

- `config.py` keeps: module docstring (rewrite to "config data model"), `_KNOWN_OPTIONS` / `_VALID_KEYMAPS` / `_VALID_KEY_PROTOCOLS` / `_VALID_TRACE_LEVELS` constants, all dataclasses (`YateConfig` / `LanguageServerSpec` / `ScreenSaverConfig` / `FilePreviewConfig`);

- `yaterc.py` takes: `RC_FILENAME`, rc discovery path functions, exec/merge/validation logic, `load_config` (including N30 callback injection signature `load_config(register_theme=..., load_theme_paths=...)` moved as-is), `default_rc_paths` / `user_config_path` / `find_project_config`;

- Consumer updates (§II.6 list, of the 35 grep hits in practice only 6 import moved symbols, the rest only use dataclasses and stay unchanged);

- After split, each of the two files < 600 lines (est. config ~350 / yaterc ~400).

### 3.2 A8 — Single Option Table

Add to `config.py` (config-specific type, not public type layer):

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

Built-in `SetOptionSpecs: tuple[SetOption, ...]` covers 7 options (filetype alias group ft/language/lang; keymap; theme; shell; terminal_height — parser inlines 3..40 check, eliminating the drift from config validation; show_hidden; readonly — boolean parse function demoted from commands.py `_parse_bool` to shared `parse_bool`). Parsers are always pure functions, do not import editor.

- `commands.py:_set` becomes table-driven: parse key → look up table (including aliases) → `parse` failure emits `invalid_message` → on success dispatch by `name` to existing Editor method/callback map (`_APPLY: dict[str, Callable[[Editor, object], None]]`, module-level table, apply is L3 responsibility staying in commands.py); usage message assembled from `summary`, eliminating the duplicate text;

- `flows/prompt_completion.py:_SET_OPTIONS` changed to `from yate.config import set_option_names` (derives all name + aliases from `SetOptionSpecs`, including filetype alias group), delete the hand-written tuple; `test_prompt_completion.py:126` (completion option name case) regresses naturally.

### 3.3 Guard Surface

`tests/test_architecture.py` `UI_FREE_PACKAGES` (:102) append `"yaterc.py"` — keep R4 "session/registries/config/yaterc do not import editor_view" guard covering the new file.

### 3.4 A20 Review

The `_set` backend setters (editor.py `set_readonly` / `set_filetype`) are Editor operations spanning session/lsp, **do not migrate** (migrating to a flow module would instead create an Editor↔flows reverse coupling); after table-driven landing only review line count: if `(Get-Content yate\editor.py).Count` is still >800, keep it in the exemption list registered in wave-1 plan-a and backfill the actual measured line count — this is an explicit deviation record item.

## IV. New Tests and Verification Plan

`tests/test_set_options.py` (new):

1. `test_set_option_specs_cover_all_dispatched_options` — act: parse `SetOptionSpecs` and `_APPLY` key sets; assert: the two sets' canonical names are consistent (table and dispatch map do not drift, A8's "missing change leads to disconnection" is mechanized).

2. `test_set_option_aliases_are_unique_across_specs` — act: collect all name+aliases; assert: no duplicates (`ft` must not belong to two options at once).

3. `test_terminal_height_parser_rejects_out_of_range` — arrange: take `terminal_height` spec; act/assert: `parse("41") is None`, `parse("2") is None`, `parse("abc") is None`, `parse("12") == 12` (3..40 boundary three points + type point).

4. `test_set_option_names_feed_prompt_completion` — act: compare `set_option_names()` against the actual completion set in `flows/prompt_completion.py`; assert: byte-for-byte equal (upstreaming the guard of `test_prompt_completion.py:126`).

Behavior regression (existing, assertions unchanged): `test_action_table.py` `:set` cases + `test_app_textual.py:3123-3133` (terminal_height 20/99/abc three-state pilot cases).

Verification commands (exit code 0):

```powershell

.venv\Scripts\python.exe -m pytest tests/test_set_options.py tests/test_config.py tests/test_action_table.py tests/test_prompt_completion.py tests/test_app_textual.py -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

(Get-Content yate\config.py).Count; (Get-Content yate\yaterc.py).Count; (Get-Content yate\editor.py).Count

```

Manual verification: launch yate and run `:set` (no value) to see the usage lines, `:set terminal_height=41` and `=12` two-state messages, `ctrl+p` completion of `:set ` lists all option names.

## V. Risks and Rollback

- Risk R2 (main plan): split misses updating consumers → §II.6 list + pyright unresolved-symbol errors as a safety net; `_set` table-driven change has a large behavior regression surface → existing three-state pilot cases hold the line.

- Rollback: config split and option table in two separate commits; rollback can revert only the option table (keeping the split).
