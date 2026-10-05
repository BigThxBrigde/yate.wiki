# SP2 — editor_syntax Syntax (N2 N3 N4)


> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: document self-description matches code artifacts.


## Exclusive File List


**Product (explicitly authorized file-by-file in the task brief):**

- `yate/editor_syntax/regex_backend.py` (N2)

- `yate/editor_syntax/ts_backend/languages.py` (N3)

- `yate/editor_syntax/ts_backend/backend.py` (N4, comments only)


**Tests:** `tests/test_highlight.py`, `tests/test_syntax_engine.py`, `tests/test_ts_backend.py` (additions only)


Do not touch any other files; report anything found outside scope to the main agent.


## Step 0: Current State Review


Verify each P2 source anchor line by line (N2: each `finditer` of the config tokenizer emits independently, causing overlapping tokens;

N3: languages.py `getattr(dll, symbol)` raises a bare `AttributeError`; N4: backend.py `_to_char` comment missing).

py-tree-sitter is an optional dependency — N3/N4 related tests must be compatible with the skip form when the ts backend is absent (follow existing test cases).


## Item Execution


### N2 — Eliminate Overlapping Tokens in the config tokenizer


1. **Input**: P2 source N2 line (after sorting by start, overlapping takes the earlier one, or merge into a single alternating scan — choose the one with smaller change surface at implementation time).

2. **Steps**: First read the full `_tokenize_config_line` function, confirm the priority semantics of each token category

   (numbers/boolean words inside strings should yield to the string token); refactor the emission logic so intervals do not overlap.

3. **Output**: Scenarios like `"true1"`, numbers inside strings, are no longer double-colored.

4. **Acceptance**: Add two cases (`true1` boolean word does not match inside word; numbers inside strings are colored only as strings);

   existing config highlight cases all green. **Note**: The P1 wave-two recently changed the boolean-word regex in this file (`_CONFIG_BOOL_RE`

   module-level precompiled), use the current code as baseline, do not revert that optimization.


### N3 — Missing Symbol Error with Context


1. **Input**: P2 source N3 line (wrap `getattr` in try, `raise RuntimeError(f"{library_path} lacks entry point {symbol!r} ...") from e`; `_FAILED` cache prevents duplicates).

2. **Steps**: Locate the `getattr(dll, symbol)` call site; wrap in `try/except AttributeError` then re-raise with path and symbol name;

   confirm the failure state still enters the `_FAILED` cache (cache semantics unchanged).

3. **Output**: Missing-symbol error message includes library path and symbol name, making it locatable.

4. **Acceptance**: monkeypatch a fake dll missing the symbol → `pytest.raises(RuntimeError, match=...)` asserts the message contains both;

   existing languages cases all green (including skip on dependency absence).


### N4 — `_to_char` Byte-Offset Boundary Comment


1. **Input**: P2 source N4 line (explains how a UTF-8 multi-byte middle offset discards subsequent bytes via `errors="ignore"`, mapping to the first column of the character).

2. **Steps**: Read the `_to_char` implementation, comment matches actual behavior; do not change code.

3. **Acceptance**: Comments only; pyright + existing cases all green.


## Closing Checklist


- [ ] `.venv\Scripts\python.exe -m pyright yate/editor_syntax/regex_backend.py yate/editor_syntax/ts_backend/languages.py yate/editor_syntax/ts_backend/backend.py tests/test_highlight.py tests/test_syntax_engine.py tests/test_ts_backend.py` → 0 diagnostics

- [ ] `.venv\Scripts\python.exe -m pytest tests/test_highlight.py tests/test_syntax_engine.py tests/test_ts_backend.py -q` → exit 0

- [ ] Report: change list + actual run commands and results + calibration record


## Calibration Record


(2026-09-25 implementation)


- All three anchors still exist, no expired items; gate measured: pyright 0 diagnostics,

  `test_highlight.py` +3 / `test_ts_backend.py` +1 (monkeypatch fake dll) all green.

- **N2 implementation form**: Added module-level `_CONFIG_TOKEN_RE` (string/number/boolean three-branch alternation,

  first-character mutually exclusive: quote / digit / bool letter); `_tokenize_config_line` merged into a single

  consuming `finditer(line, scan_from)` scan, `scan_from = key.end()` fixes overlap matching inside key names;

  emit classified by `text[0]` (preserving original isdigit guard semantics). `_CONFIG_BOOL_RE` introduced by P1 not reverted.

- **N3**: `getattr(dll, symbol)` wrapped in `try/except AttributeError`, raises

  `RuntimeError(f"{library_path} lacks entry point {symbol!r} ...") from exc`.

- N4: `_to_char` comments only (multi-byte middle offset discards trailing bytes via `errors="ignore"`, mapping to first column of character).
