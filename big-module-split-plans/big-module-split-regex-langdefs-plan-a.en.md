# Wave a: regex_langdefs extraction + line-count guard (issue IKK5F7)


## Goal


1. Split `yate/editor_syntax/regex_backend.py` (1225 lines) into:

   - New `yate/editor_syntax/regex_langdefs.py` (~780 lines): `LangSpec`

     dataclass, all `_*_KEYWORDS/_TYPES/...` word lists, `_spec` constructor,

     `_LANGUAGES` / `_NAME_TO_KEY` registries, `register_language`, all built-in

     `register_language(...)` registrations (including `_css_family`), `lang_for` /

     `resolve_filetype` / `language_name` / `available_filetypes` /

     `format_filetype_candidates`.

   - Slim down `regex_backend.py` (~490 lines): regex construction (`_NUMBER_RE` …

     `_code_line_pattern`) + tokenizer engine (`_S_*` states, `_emit`,

     `_tokenize_code_line`, `_classify_ident`, `_tokenize_markdown_line`,

     `_tokenize_config_line`, `tokenize_document*`, `tokenize_line`).

2. Rules side: `tests/test_architecture.py` adds

     `test_source_files_within_size_threshold` (iterates `yate/**.py`, fails if >800 lines and not in

     the exemption set; exemption set below, with A11 note); `.trae/rules/

     architecture-boundaries.md` §三.7 line-count calibration + remove regex_backend from the list +

     add new exemption entries: `editor_view/theme.py`, `yaterc.py` (temporary

     registrations before the d/f wave splits) and `editor_view/editor.py` (1007 lines, temporary registration before the c wave split);

     §六 use-case comparison table 26→27 entries. The §三.7 list and the test exemption set must be **maintained in sync in both places**,

     contracted together as waves b–f shrink (see the "rules-side sync" section of each sub-plan).


## import direction (acyclic)


`regex_backend.py → regex_langdefs.py` (one-way); `regex_langdefs.py` depends only on

stdlib (`dataclasses`). Public API compatibility: `regex_backend` re-exports

`LangSpec, available_filetypes, format_filetype_candidates, lang_for,

language_name, register_language, resolve_filetype`, **as well as the private registries

`_LANGUAGES` / `_NAME_TO_KEY`** (add `__all__` so pyright can recognize the re-export

usage). Reason for re-exporting the private registries: `tests/test_extension_examples.py:79–89`

performs **in-place** clear/update on `regex_backend._LANGUAGES` / `_NAME_TO_KEY`,

`tests/test_ts_backend.py:450–451` and `:895–896` apply `mock.patch.dict` to both—

these usages all rely on "the re-exported name binds to **the same dict object**"

(`from .regex_langdefs import _LANGUAGES` satisfies this; rebuilding a copy is forbidden),

otherwise registry changes would be invisible to `lang_for`.

This re-export exists only for backward compatibility with existing tests; new code must not reference

the registry internals from `regex_backend` anymore. Therefore `editor_syntax/__init__.py`, `ts_backend/languages.py`,

`services/extensions.py` require zero changes (`test_highlight.py` only accesses the public

API via `hl.`, likewise zero changes).


## Synchronized changes


- `tests/test_ts_backend.py`, `tests/test_extension_examples.py`:

  references to `regex_backend._LANGUAGES` / `_NAME_TO_KEY` require **zero changes**—

  they depend on the dict-object identity of the re-export from the previous section (in-place clear/update and

  `mock.patch.dict` are both unaffected). (Optional cleanup, out of scope for this wave: point them at

  `regex_langdefs` for clarity, to be done incidentally later.)

- Comment calibration: rewrite the comment at the make-registration site that references `_IDENT_RE` (which resides in regex_backend after the move)

  to read "the tokenizer's identifier pattern".

- Guard exemption set (full set for wave a, contracted wave by wave for b–f):

  `keymaps/vim.py`, `editor.py`, `editor_view/editor.py`,

  `editor_view/diffview.py`, `editor_core/buffer.py`,

  `editor_term/emulator.py`, `editor_lsp/manager.py`, `editor_view/theme.py`,

  `yaterc.py`.


## Acceptance commands (in worktree)


```powershell

.venv\Scripts\python.exe -m pyright yate/editor_syntax/

.venv\Scripts\python.exe -m pytest tests/test_syntax_engine.py tests/test_ts_backend.py tests/test_highlight.py tests/test_extension_examples.py tests/test_architecture.py -q

.venv\Scripts\python.exe -c "import yate.editor_syntax as s; print(len(s.available_filetypes()))"

```


## Estimate


`regex_langdefs.py` ~780 lines; `regex_backend.py` ~490 lines.

Risk: circular import (one-way already ruled out), test patch surface already listed.
