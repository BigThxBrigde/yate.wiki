# SP2 — editor_syntax highlighting (N2 N3 N4)

> Wave 1 · Scale M · The [P2 original](../code-review-fix-nice-to-have-plan-c.md) is the single normative source.

## Exclusive file list

**Product (explicitly authorized per file by the task brief):**
- `yate/editor_syntax/regex_backend.py` (N2)
- `yate/editor_syntax/ts_backend/languages.py` (N3)
- `yate/editor_syntax/ts_backend/backend.py` (N4, comments only)

**Tests:** `tests/test_highlight.py`, `tests/test_syntax_engine.py`, `tests/test_ts_backend.py` (new cases only)

Do not touch any other file; report out-of-scope findings to the main agent.

## Step 0: Re-verify current state

Check each P2 original anchor one by one (N2: the config tokenizer's independent `finditer` emitters cause overlapping
tokens; N3: languages.py's `getattr(dll, symbol)` raises a bare `AttributeError`; N4: backend.py's `_to_char` lacks a
comment). py-tree-sitter is an optional dependency — the N3/N4 tests must remain compatible with the skip form used
when the ts backend is absent (follow the existing cases).

## Item execution

### N2 — Eliminate overlapping tokens in the config tokenizer

1. **Input**: the N2 line in the P2 original (sort by start and let the earliest win on overlap, or merge into a single
   alternation scan — pick whichever has the smaller change surface at implementation time).
2. **Steps**: first read the whole `_tokenize_config_line` function and confirm the priority semantics of each token
   class (digits/boolean words inside strings must yield to the string token); refactor the emission logic so token
   ranges do not overlap.
3. **Output**: scenarios like `"true1"` and digits inside strings are no longer double-highlighted.
4. **Acceptance**: add two cases (`true1`: the boolean word does not match inside a word; digits inside a string are
   colored only as a string); all existing config highlighting cases stay green. **Note**: the P1 wave 2 just changed
   this file's boolean-word regex (`_CONFIG_BOOL_RE`, module-level precompiled) — take the current code as the
   baseline and do not revert that optimization.

### N3 — Missing-symbol error with context

1. **Input**: the N3 line in the P2 original (wrap `getattr` in try, `raise RuntimeError(f"{library_path} lacks entry
   point {symbol!r} ...") from e`; the `_FAILED` cache prevents duplicates).
2. **Steps**: locate the `getattr(dll, symbol)` call site; wrap it in `try/except AttributeError` and re-raise with
   the path and symbol name; confirm the failure state still enters the `_FAILED` cache (cache semantics unchanged).
3. **Output**: the missing-symbol error message contains the library path and symbol name and is locatable.
4. **Acceptance**: monkeypatch a fake dll missing the symbol → `pytest.raises(RuntimeError, match=...)` asserts the
   message contains both; all existing languages cases stay green (including skip when the dependency is absent).

### N4 — Comment on `_to_char` byte-offset boundaries

1. **Input**: the N4 line in the P2 original (explain that mid-multi-byte UTF-8 offsets have their trailing bytes
   dropped by `errors="ignore"` and map to the first column of the character).
2. **Steps**: read the `_to_char` implementation; make the comment match the actual behavior; do not change code.
3. **Acceptance**: comments only; pyright plus all existing cases stay green.

## Wrap-up checklist

- [ ] `.venv\Scripts\python.exe -m pyright yate/editor_syntax/regex_backend.py yate/editor_syntax/ts_backend/languages.py yate/editor_syntax/ts_backend/backend.py tests/test_highlight.py tests/test_syntax_engine.py tests/test_ts_backend.py` → 0 diagnostics
- [ ] `.venv\Scripts\python.exe -m pytest tests/test_highlight.py tests/test_syntax_engine.py tests/test_ts_backend.py -q` → exit 0
- [ ] Report: change list + actually-run commands and results + calibration record

## Calibration record

(Implemented 2026-09-25)

- All three anchors still exist, no invalid entries; measured gates: pyright 0 diagnostics,
  `test_highlight.py` +3 / `test_ts_backend.py` +1 (monkeypatched fake dll) all green.
- **N2 implementation shape**: added a module-level `_CONFIG_TOKEN_RE` (three-branch alternation for
  string/number/boolean, mutually exclusive on the first character: quote / digit / bool letter);
  `_tokenize_config_line` was merged into a single consuming `finditer(line, scan_from)` scan, with
  `scan_from = key.end()` fixing overlapping matches inside key names; emission classified by `text[0]` (preserving
  the original isdigit-guard semantics). The `_CONFIG_BOOL_RE` introduced in P1 was not reverted.
- **N3**: `getattr(dll, symbol)` wrapped in `try/except AttributeError`, raising
  `RuntimeError(f"{library_path} lacks entry point {symbol!r} ...") from exc`.
- N4: `_to_char` comments only (mid-multi-byte offsets have trailing bytes dropped by `errors="ignore"` and map to
  the first column of the character).
