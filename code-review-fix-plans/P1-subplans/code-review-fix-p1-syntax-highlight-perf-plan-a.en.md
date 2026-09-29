# SP1 — Syntax highlighting core performance (S1 + S2)

> Source: [P1 Batch 1](../code-review-fix-suggestions-plan-b.md). Pure performance work, zero behavior change.
> The unified gate is described in [README §5](overview.md).

## Items

| Item | Evidence anchor                                                                | Description                                                                   | Size |
| -- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------- | -- |
| S1 | [regex\_backend.py:412-431](../../../../yate/editor_syntax/regex_backend.py) | `_code_line_pattern(spec)` recompiles on every tokenize; `tokenize_document` calls it repeatedly | M  |
| S2 | [regex\_backend.py:674-676](../../../../yate/editor_syntax/regex_backend.py) | Config-mode boolean words compiled 7 times per line inside the line loop                                                 | S  |

## Exclusive file list (only these may be changed)

- `yate/editor_syntax/regex_backend.py`
- `tests/test_highlight.py` (new cases only)

## Implementation steps

1. **Step 0 Re-verify**: read the anchor lines in the table above and confirm both are still present.
   Input = the P1 evidence line numbers; output = the verification conclusion.
2. **S1 caching**: confirm `LangSpec` is hashable (dataclass frozen / no list fields; if it contains
   mutable fields, follow the P1 note and switch to `field(default=tuple)` or cache by `id(spec)` with a
   note). Then wrap `_code_line_pattern` with
   `@lru_cache(maxsize=None)`.
   Acceptance: tokenize output is token-for-token identical to before the change.
3. **S2 precompilation**: add the module-level `_CONFIG_BOOL_RE = re.compile(r"(?<!\w)(?:true|false|null|yes|no|on|off)(?!\w)")`,
   and switch the loop to `finditer`. Acceptance: `on/off/yes/no` match, `only` (inside a word) does not.
4. **Guard tests** (added in `tests/test_highlight.py`):
   - `_code_line_pattern(spec) is _code_line_pattern(spec)` cache-hit assertion;
   - two boundary assertions for the S2 boolean words.
5. **Sub-agent gate**:
   ```Shell
   .venv\Scripts\python.exe -m pyright yate/editor_syntax/regex_backend.py tests/test_highlight.py
   .venv\Scripts\python.exe -m pytest tests/test_highlight.py tests/test_syntax_engine.py -q
   ```

## Notes

- If re-verification finds `LangSpec` unhashable and the `id(spec)` approach is adopted, the spec
  lifetime must be considered in sync (cache leak), and the trade-off explained in the report.
- This sub-plan does not modify `test_syntax_engine.py` (run only, no edits).
