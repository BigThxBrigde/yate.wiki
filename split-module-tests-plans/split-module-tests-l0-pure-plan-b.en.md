# plan-b: L0 Pure Functions and Config Parsing Unit Tests (wave-1)

## Inputs

- `yate/editor_term/palette.py` (47 lines: `palette_color` / `ANSI_16_RGB`)

- `yate/editor_term/keys.py` (74 lines: `key_to_terminal`)

- `yate/editor_lsp/parsing.py` (258 lines: `__all__` with 7 `_`-prefixed pure functions)

- `yate/yaterc_options.py` (669 lines: `__all__` with 12 `_extract_*` / `_parse_*` /
  `_require_*` pure functions)

- `tests/conftest.py` (isolated_home autouse; `make_action_context` pattern)

## Exclusive File List (Only These 4 Are to Be Created)

- `tests/test_term_palette.py`

- `tests/test_term_keys.py`

- `tests/test_lsp_parsing.py`

- `tests/test_yaterc_options.py`

Private-surface trade-off: the `_`-prefixed functions of `parsing.py` / `yaterc_options.py` are all listed in
`__all__` (the module docstring explicitly cites the wave-a private-registry precedent, and they are de facto
intra-package public APIs re-exported via `editor_lsp.manager` / `yate.yaterc`), so importing them directly for
testing **does not count as white-box**. Both files follow existing convention by adding a file-level comment and
exemptions:

```python
# _-prefixed names are the module's __all__ surface (wave-a private-registry
# precedent, same as tests/test_diagnostics.py).
# pyright: reportPrivateUsage=false
```

## I. tests/test_term_palette.py

Reference implementation: palette.py:14-47. No fixtures.

| Case | Behavior Point | Assertion |
|---|---|---|
| `test_palette_color_base_16_reads_ansi_table` | 0-15 table lookup | `palette_color(0) == ANSI_16_RGB[0]`; `palette_color(5) == ANSI_16_RGB[5]` |
| `test_palette_color_color_cube_matches_level_formula` | 676-segment formula | `palette_color(16 + 36*5 + 6*3 + 4) == (215, 175, 135)` (levels[5], levels[3], levels[4]) |
| `test_palette_color_color_cube_black_is_exact_zero` | n==0 special case | `palette_color(16) == (0, 0, 0)` |
| `test_palette_color_grayscale_ramp_starts_at_8_step_10` | 232-255 grayscale | `palette_color(232) == (8, 8, 8)`; `palette_color(255) == (238, 238, 238)` |
| `test_palette_color_clamps_out_of_range_indices` | Out-of-range clamping | `palette_color(-5) == palette_color(0)`; `palette_color(999) == palette_color(255)` |

## II. tests/test_term_keys.py

Reference implementation: keys.py:16-74 (`_NAMED` table + `keyproto.legacy.modified_key_sequence`
shared codec). No fixtures.

| Case | Behavior Point | Assertion |
|---|---|---|
| `test_key_to_terminal_printable_with_character_returns_character` | Single character + character | `key_to_terminal("a", "a") == "a"` |
| `test_key_to_terminal_printable_without_character_returns_key` | Single character without character | `key_to_terminal("a", None) == "a"` |
| `test_key_to_terminal_combo_ignores_character_argument` | Combo keys do not take the character branch | `key_to_terminal("ctrl+a", "a") == "\x01"` |
| `test_key_to_terminal_named_keys_resolve_table` | `_NAMED` table | enter→`"\r"`, escape→`"\x1b"`, f5→`"\x1b[15~"`, up→`"\x1b[A"`, backspace→`"\x7f"` |
| `test_key_to_terminal_ctrl_letter_maps_control_code` | ctrl letter | `key_to_terminal("ctrl+c", None) == "\x03"` |
| `test_key_to_terminal_ctrl_symbol_maps_special_code` | ctrl symbol | ctrl+space→`"\x00"`, ctrl+`[`→`"\x1b"`, ctrl+`?`→`"\x7f"` |
| `test_key_to_terminal_alt_prefixes_named_and_plain_keys` | alt prefix | `key_to_terminal("alt+b", None) == "\x1bb"`; `key_to_terminal("alt+up", None) == "\x1b\x1b[A"` |
| `test_key_to_terminal_ctrl_shift_letter_matches_ctrl_code` | ctrl+shift letter | `key_to_terminal("ctrl+shift+a", None) == "\x01"` |
| `test_key_to_terminal_modified_arrows_match_keyproto_codec` | Modifier keys go through shared keyproto | `key_to_terminal("ctrl+left", None)` is not None and starts with `"\x1b"` (consistency goal: equal to `keyproto.legacy.modified_key_sequence(frozenset({"ctrl"}), "left")`, do not pin exact bytes) |
| `test_key_to_terminal_unmapped_modifier_combo_returns_none` | Unmapped combo | `key_to_terminal("meta+x", None) is None` |
| `test_key_to_terminal_unknown_named_key_returns_none` | Unknown named key | `key_to_terminal("capslock", None) is None` |

## III. tests/test_lsp_parsing.py

Reference implementation: parsing.py:43-258. Document construction follows the conftest pattern:
`Document(None, EditorSession(YateConfig()).make_buffer(text))` (same as conftest.py:121-123).
Shared fixture `doc`: three lines of content, line 2 contains a non-BMP character (`"a😀b"`) to verify
the UTF-16 round trip.

| Case | Behavior Point | Assertion |
|---|---|---|
| `test_to_utf16_ascii_line_is_passthrough` | ASCII fast path | `_to_utf16("abc", 2) == 2` |
| `test_to_utf16_counts_non_bmp_as_two_units` | Non-BMP counts as 2 | `_to_utf16("a😀b", 2) == 4` (a=1, emoji=2) |
| `test_from_utf16_maps_units_back_to_code_points` | Inverse mapping | `_from_utf16("a😀b", 4) == 2`; `_from_utf16("a😀b", 0) == 0` |
| `test_from_utf16_units_beyond_line_returns_line_length` | Out-of-range clamps to line end | `_from_utf16("ab", 99) == 2` |
| `test_unwrap_completion_plain_list_returns_items_no_defaults` | list form | `_unwrap_completion([{"label": "x"}])` → `([{"label": "x"}], {})`; non-dict elements are filtered out |
| `test_unwrap_completion_dict_uses_items_and_item_defaults` | dict form | `{"items": [...], "itemDefaults": {...}}` → both passed through; missing items → `([], {})` |
| `test_unwrap_completion_garbage_returns_empty_pair` | Garbage input | `_unwrap_completion(42) == ([], {})` |
| `test_range_from_insert_key_wins_over_outer_range` | insert takes precedence | `{"range": {...}, "insert": {"start": {…}, "end": {…}}}` → the insert four-tuple |
| `test_range_from_malformed_returns_none` | Malformed | Not a dict / missing start / missing end → None |
| `test_range_to_buffer_cols_converts_utf16_columns` | Server columns → buffer columns | doc line `"a😀b"`, rng `(0, 2, 0, 4)` → `(0, 1, 0, 2)`; out-of-range line number → empty string (column 0) |
| `test_parse_completion_item_label_becomes_insert_text` | Minimal item | `{"label": "foo"}` → `Completion(label="foo", insert_text="foo", range=prefix four-tuple)` (prefix determined by row/col/prefix_start_col) |
| `test_parse_completion_item_text_edit_dict_uses_new_text_and_range` | textEdit dict | newText+range (UTF-16) → insert_text==newText and range lands on buffer columns |
| `test_parse_completion_item_snippet_falls_back_to_label` | format 2 placeholder guard | `insertTextFormat=2` + textEdit dict → insert_text == label (does not insert `$1`) |
| `test_parse_completion_item_missing_label_returns_none` | Missing label | label not a str / empty → None |

## IV. tests/test_yaterc_options.py

Reference implementation: yaterc_options.py:59 onward. Shared fixtures: `config = YateConfig()` +
`rc_dir = tmp_path` (autouse isolated_home already isolates the real home). A namespace is just
`dict[str, Any]` (simulating the namespace after exec). Before writing cases, the executor should read
the function signatures and error message formats at yaterc_options.py:120-669 (the docstrings document
each function individually).

| Case | Behavior Point | Assertion |
|---|---|---|
| `test_extract_path_list_resolves_relative_entries_against_rc_dir` | Relative paths resolve against rc_dir | Create `ext/a.py` under rc_dir, namespace `{"extensions": ["ext/a.py"]}` → `config.extension_paths == [(rc_dir/"ext"/"a.py").resolve()]` |
| `test_extract_path_list_expands_user_home_entry` | `~` expansion | `{"extensions": ["~/exts"]}` (directory created under the isolated home) → resolves to `Path.home()/"exts"` |
| `test_extract_path_list_missing_entry_appends_error_and_keeps_default` | Missing path reports error without raising | A nonexistent path → `config.errors` contains `"path does not exist"` and `config.extension_paths` does not contain it |
| `test_extract_path_list_rejects_non_string_entry` | Non-str entry | `{"extensions": [1]}` → errors contains `must be non-empty strings` |
| `test_extract_path_list_rejects_scalar_value` | Scalar form | `{"extensions": 5}` → errors contains `must be a path string or a list` |
| `test_extract_path_list_dedupes_resolved_entries` | Deduplication | The same file written two ways (relative + absolute) → target has only 1 entry |
| `test_extract_disabled_extensions_accumulates_names` | disabled_extensions | `{"disabled_extensions": ["x", "y"]}` → `config.disabled_extensions == ["x", "y"]` (executor asserts against the actual landing spot of `_extract_disabled_extensions`) |
| `test_extract_options_assigns_known_scalar_and_reports_unknown` | Scalar table | Namespace contains a scalar in KNOWN_OPTIONS (e.g. `tab_width=8`) → `config.tab_width == 8`; unknown key → errors non-empty and config keeps defaults |
| `test_extract_screen_saver_maps_keys_and_reports_unknown` | screen_saver dict | Valid key (e.g. `idle_seconds`) lands in `config.screen_saver`; unknown key → errors contains the key name |
| `test_extract_file_preview_maps_keys_and_reports_unknown` | file_preview dict | Same shape as above |
| `test_extract_language_servers_builds_spec_and_reports_malformed` | declarative lsp table | Valid entry → `config.language_servers` contains a `LanguageServerSpec`; bad entry → errors non-empty, remaining entries still take effect |
| `test_parse_journey_fraction_accepts_fraction_rejects_rest` | Fraction parsing | Valid decimal → original value; out-of-range / non-numeric → error-path return value (executor asserts None/0 and errors per the implementation) |

Acceptance commands (each of the 4 files, then all together):

```text
.venv\Scripts\python.exe -m pytest tests/test_term_palette.py tests/test_term_keys.py tests/test_lsp_parsing.py tests/test_yaterc_options.py -q
.venv\Scripts\python.exe -m pyright tests/test_term_palette.py tests/test_term_keys.py tests/test_lsp_parsing.py tests/test_yaterc_options.py
```

Regression scope (existing surfaces touched by the new cases):

```text
.venv\Scripts\python.exe -m pytest tests/test_terminal_emulator.py tests/test_diagnostics.py tests/test_config.py -q
```

## Risks and Rollback

- The scalar key names of `_extract_options` follow `yate/config.py::KNOWN_OPTIONS` (table-driven
  A8); consult that table before asserting concrete values — the cases keep two legs, "any scalar in
  the table + an unknown key", with the key name `tab_width` (a stable member of KNOWN_OPTIONS).

- The parsing/yaterc_options cases do not modify product code; rollback = delete the corresponding test file.

- The yaterc_options tests only write files inside tmp_path and never touch the real `~/.yate` (conftest already isolates it).

## Execution Log

2026-10-12 wave-1 execution complete (executor: plan-executor subagent; re-verified by: main agent).

- Actual deliverable: 4 new test files with **42 cases** in total (test_term_palette 5 /
  test_term_keys 11 / test_lsp_parsing 14 / test_yaterc_options 12).

- Acceptance: `pytest` on the 4 files → 42 passed (exit 0); `pyright` → 0 diagnostics (exit 0);
  `test_architecture.py` fully green (exit 0); regression scope
  `test_terminal_emulator + test_diagnostics + test_config` → 209 passed.
  The main agent re-ran the new files with the same results.

- Deviations (before execution, a `python -c` probe measured each planned assertion value empirically and
  found 6 numeric/behavioral typos; assertions were written to match measured behavior, all behavior points
  retained):

  1. palette color cube: `palette_color(16+36*5+6*3+4)` measured as
     `(255, 175, 215)` (the value in the plan body was a typo; its parenthetical comment is self-consistent
     with the implementation);

  2. `_to_utf16("a😀b", 2)` measured `== 3` (1+2, plan said 4);

  3. the `_from_utf16` inverse pair is `("a😀b", 3) == 2` (plan said 4→2);

  4. out-of-range clamping only happens on non-ASCII lines: the ASCII fast path passes the original value
     through (`_from_utf16("ab", 99) == 99`), so clamping is asserted with
     `_from_utf16("a😀b", 99) == 3`;

  5. `_range_to_buffer_cols(0,2,0,4)` measured `→ (0,2,0,3)` (units landing in the middle of a
     surrogate pair, semantically "the character boundary past that unit"); switched to boundary-aligned input
     `(1,1,1,3) → (1,1,1,2)` to preserve the planned expected semantics;

  6. `alt+up` measured as `"\x1b[1;3A"` — the implementation first consults the shared
     `keyproto.legacy.modified_key_sequence` table (keys.py:47), so alt+arrow uses CSI 1;3A
     rather than a double-ESC prefix.

- One behavior point replaced: `_extract_options` measured as not reporting unknown keys (it only iterates
  over `KNOWN_OPTIONS` and takes the intersection, yaterc_options.py:420); the "unknown key → errors" case
  was changed to "out-of-range value → errors" (`test_extract_options_assigns_known_scalar_and_
  rejects_bad_value`), with unknown-key reporting still covered as planned by the two dict-form cases.

- Commit: commit `6de3954`.
