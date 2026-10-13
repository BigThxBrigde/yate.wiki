# plan-a: Unit Tests for `editor_view` Split Submodules (wave-1)



## Input



- `yate/editor_view/cells.py` (133 lines, `__all__` fully public pure functions)

- `yate/editor_view/welcome.py` (128 lines, `welcome_rows` / `render_welcome_row`)

- `yate/editor_view/theme_files.py` (102 lines, `load_theme_file` / `load_theme_paths`)

- `yate/editor_view/highlighting.py` (416 lines, `HighlightProbe` / `HighlightMixin`)

- `tests/conftest.py` (`isolated_home` autouse)



## Exclusive File List (create only these 4, touch nothing else)



- `tests/test_cells.py`

- `tests/test_welcome.py`

- `tests/test_theme_files.py`

- `tests/test_highlighting.py`



Common header: module docstring (English), `from __future__ import annotations`,

absolute imports (`from yate.editor_view.cells import ...`). All test comments in

English (misc-rules §4).



## 1. tests/test_cells.py



Reference implementation: cells.py:31-133. No fixtures needed (pure functions + read-only lru_cache).



| Case | Behavior point | Assertion (arrange/act→expect) |

|---|---|---|

| `test_cell_width_combining_mark_is_zero` | combining mark occupies 0 cells | `cell_width("́") == 0` (U+0301) |

| `test_cell_width_wide_cjk_is_two` | East-Asian W/F occupies 2 | `cell_width("中") == 2` |

| `test_cell_width_tab_counts_one` | `\t` counts as 1 under width semantics | `cell_width("\t") == 1` |

| `test_cell_width_ascii_is_one` | regular character is 1 | `cell_width("a") == 1` |

| `test_cell_len_mixed_string_counts_display_cells` | sum over mixed string | `cell_len("a中b") == 4`; `cell_len("a\tb") == 3` |

| `test_truncate_to_cells_stops_before_overflowing_wide_char` | truncates when a wide char does not fit | `truncate_to_cells("a中", 2) == "a"` |

| `test_truncate_to_cells_zero_limit_returns_empty` | `max_cells<=0` boundary | `truncate_to_cells("abc", 0) == ""` |

| `test_char_to_cell_expands_tab_to_next_stop` | tab advances to next stop | `char_to_cell("\tx", 1) == 4` (default tab_width=4) |

| `test_cell_to_char_maps_back_from_cell_column` | cell→char inverse mapping | `cell_to_char("ab中cd", 4) == 2`; `cell_to_char("ab", 99) == 2` (out of range → end of line) |

| `test_cell_offsets_matches_char_to_cell_prefix` | prefix table consistency | for `"a\t中b"`: each `offsets[i] == char_to_cell(line, i)`, `len(offsets) == len(line)+1` |

| `test_expand_char_doubles_wide_glyph_into_two_cells` | wide char expands into 2 cells | `cells: list[str] = []; expand_char("中", cells, 4)` → `cells == ["中", ""]` |

| `test_expand_char_attaches_combining_mark_to_previous_cell` | zero-width attaches to previous cell | first `expand_char("a", ...)` then `expand_char("́", ...)` → `cells == ["á"]` (single cell after combination) |

| `test_expand_char_tab_advances_to_next_stop` | tab expands with padding spaces | `cells=["ab"]; expand_char("\t", cells, 4)` → `cells == ["a","b"," "," "]` |



Acceptance commands:



```text

.venv\Scripts\python.exe -m pytest tests/test_cells.py -q

.venv\Scripts\python.exe -m pyright tests/test_cells.py

```



## 2. tests/test_welcome.py



Reference implementation: welcome.py:39-128. Fixture: `t = theme.active()` (read-only, does not mutate globals);

`cache: dict[tuple[str, bool], list[_WelcomeRow]] = {}` is built by each case itself.



| Case | Behavior point | Assertion |

|---|---|---|

| `test_welcome_rows_cache_hits_same_object_for_same_key` | cache hit returns the same object | second call with the same key `welcome_rows(t, False, cache) is` the first return value, and `len(cache) == 1` |

| `test_welcome_rows_rebuilds_when_cache_key_changes` | rebuild on key change | `(t.name, False)` and `(t.name, True)` occupy one cache entry each, and the two lists are not the same object |

| `test_welcome_rows_vim_hint_present_only_in_vim_mode` | `:` hint only in vim_keys | with vim_keys=True some row contains the `("  " + ":".ljust(15), ...)` text fragment `":"`; with False no row text contains the `":  "` prefix hint (precisely determined by `":" == hint kbd`) |

| `test_welcome_rows_banner_rows_are_centered_flags_true` | 6 banner rows flagged centered | rows[1..6] each has exactly 1 tuple and `tuple[3] is True`, with consistent text width (after ljust equal to banner_w) |

| `test_render_welcome_row_strip_width_equals_view_width` | Strip padded to view_w | `render_welcome_row(0, view_w=80, gutter_w=4, t, False, cache)` yields a `Strip` whose total segment cell width == 80 (`strip.cell_length`) |

| `test_render_welcome_row_pads_gutter_prefix` | gutter blank prefix | row 0 (empty row) returns a Strip whose first segment text == `" " * 4` |



Acceptance commands:



```text

.venv\Scripts\python.exe -m pytest tests/test_welcome.py -q

.venv\Scripts\python.exe -m pyright tests/test_welcome.py

```



## 3. tests/test_theme_files.py



Reference implementation: theme_files.py:38-101. **Global pollution control**: `register_theme` writes to the process-global

`themes.THEMES` (themes.py:384, dict), autouse fixture:



```python

@pytest.fixture(autouse=True)

def restore_themes(monkeypatch: pytest.MonkeyPatch) -> None:

    from yate.editor_view import themes as themes_mod

    monkeypatch.setattr(themes_mod, "THEMES", dict(themes_mod.THEMES))

```



(The `_loaded_theme_files` process cache is swapped for an empty set with `monkeypatch.setattr`.)



| Case | Behavior point | Assertion |

|---|---|---|

| `test_load_theme_file_registers_theme_from_user_py` | user .py registers a theme | write a tmp file `register_theme(Theme(name="rt_probe", ...))` (copy the construction shape from `yate/resources/theme_examples/ayu_theme.example`) → `load_theme_file(path) is None` and `"rt_probe" in themes.THEMES` |

| `test_load_theme_file_broken_file_returns_error_string` | broken file does not raise | a file with `SyntaxError("x =")` → the returned string starts with `"SyntaxError"` |

| `test_load_theme_file_second_load_is_noop` | resolved-path idempotence | after a successful load, a second `load_theme_file` returns None; replacing the file with a version that would raise still returns None (short-circuits via `_loaded_theme_files`) |

| `test_load_theme_paths_directory_skips_underscore_files` | `_` prefix is skipped | put `_bad.py` (raises) + `good.py` in a directory → errors is empty and good is registered |

| `test_load_theme_paths_missing_path_is_silent` | missing path is silent | `load_theme_paths([tmp/"nope"], errors)` → errors == [] |

| `test_load_theme_paths_collects_errors_with_path_prefix` | errors carry a path prefix | directory contains a broken file → `errors == [f"{path}: SyntaxError: ..."]` shape (prefix assertion) |



Acceptance commands:



```text

.venv\Scripts\python.exe -m pytest tests/test_theme_files.py -q

.venv\Scripts\python.exe -m pyright tests/test_theme_files.py

```



## 4. tests/test_highlighting.py



Reference implementation: highlighting.py:31-361. **Host design**: the collaboration surface declared by `HighlightMixin` is

`doc` / `is_mounted` / `refresh` / `set_timer` / `run_worker` (highlighting.py:96-139;

the first 5 are protocol slots the host must provide, of which refresh/set_timer/run_worker come

from the Textual widget). The executor first reads highlighting.py:49-140 to confirm the

host attribute dependencies of `_tokenize_with_states` (e.g. source of filetype/spec); the host uses a minimal composite class:



```python

class _HostWidget(HighlightMixin, Static):

    def __init__(self, document: Document, **kwargs: Any) -> None: ...

    @property

    def doc(self) -> Document: ...

```



Mounted inside an `app.run_test()` pilot (Textual context, set_timer/worker available).

**Risk and fallback**: if the mixin depends on EditorView-specific attributes and cannot be hosted

lightly, downgrade this file to integration cases built through `EditorView` (reusing the app

assembly pattern from `test_app_render.py`) — no product code changes, deviations recorded in the

"Execution Record" section of this document.



| Case | Behavior point | Assertion |

|---|---|---|

| `test_tokens_for_tokenizes_rows_with_active_spec` | public `tokens_for` produces tokens | host doc content `x = "hi"` → `tokens_for(0)` is non-empty and contains a token of string kind (kind determined by `Token`/SYNTAX_KINDS constants) |

| `test_tokens_for_second_call_returns_cached_list` | cache hit | second `tokens_for(0) is` the first returned object |

| `test_tokens_for_after_buffer_edit_rebuilds_row` | invalidated and rebuilt after edit | after modifying that line's text in the doc buffer (triggering the `_rebuild_tokens_on_edit` path), `tokens_for(0)` returns a **new** list reflecting the new text |

| `test_tokens_for_row_beyond_document_returns_empty` | out-of-range row | `tokens_for(999) == []` |

| `test_highlight_probe_reports_state_consistent_with_doc` | probe public surface | `highlight_probe()` returns a `HighlightProbe` whose line-count field == doc line count (the executor finalizes the field name per the HighlightProbe dataclass definition) |

| `test_tokens_for_empty_document_returns_empty` | empty doc boundary | doc with 0 lines → `tokens_for(0) == []` |



Acceptance commands:



```text

.venv\Scripts\python.exe -m pytest tests/test_highlighting.py -q

.venv\Scripts\python.exe -m pyright tests/test_highlighting.py

```



## Risks and Rollback



- highlighting host cannot be lightweight → downgrade to EditorView integration cases (above);

  rollback = delete `tests/test_highlighting.py`.

- welcome.py depends on `yate.__version__` (import side effect) → already isolated by conftest,

  no user directory touched.

- All are new test files; rollback has zero product impact.



## Execution Record



2026-10-12 wave-1 execution complete (executor: plan-executor subagent; re-verified by: main agent).



- Actual artifacts: 4 new test files with **31 cases** in total (test_cells 13 / test_welcome 6 /

  test_theme_files 6 / test_highlighting 6).

- Acceptance: `pytest` 4 files, 31 passed (exit 0); `pyright` 0 errors 0 warnings

  (exit 0); `test_architecture.py` all green (exit 0). The main agent re-ran with the same results.

- Deviations (all written after live probing with read-only `python -c`; behavior points preserved):

  1. `cell_to_char("ab中cd", 4)` asserts 3 instead of the planned 2 — the cells mapping is a=0,

     b=1, 中=2..3, c=4, so column 4 is character 3;

  2. the `expand_char` tab case arrange changed to pre-split `["a", "b"]` — the planned

     `["ab"]` contradicts the expectation `["a","b"," "," "]`: `expand_char` does not split

     existing cells, it only pads spaces by `len(cells) % tab_width`;

  3. the combining-mark case asserts `["a\u0301"]` instead of the planned `["á"]` — the "á" in the

     plan is the precomposed character U+00E1, while the implementation stores the decomposed

     sequence; the behavior point (single cell after combination) is unchanged;

  4. the highlighting host plan did not need downgrading: `class _HostWidget(Widget,

     HighlightMixin)` (Widget first, so the real `refresh`/`set_timer`/`run_worker`

     win the MRO as declared in the mixin docstring), mounted inside `App[None].run_test()`;

  5. two implementation fixes (not plan deviations): conftest `wait_until` is async and must be `await`ed;

     `@override` must be placed on the property getter.

- Commit: commit `6de3954` (test(split-modules): add unit tests for

  extracted submodules).
