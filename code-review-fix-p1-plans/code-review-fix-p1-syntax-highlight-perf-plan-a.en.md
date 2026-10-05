# SP1 — Syntax Highlighting Core Performance (S1 + S2)



> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documents are consistent with code artifacts.

> Unified gate: see [README §5](overview.md).



## Items



| Item | Evidence anchor | Content | Scale |
| -- | -- | -- | -- |
| S1 | [regex\_backend.py:412-431](../../../yate/editor_syntax/regex_backend.py) | `_code_line_pattern(spec)` recompiled on every tokenize; `tokenize_document` calls it per invocation | M |
| S2 | [regex\_backend.py:674-676](../../../yate/editor_syntax/regex_backend.py) | Config-mode boolean words compiled 7 times/line inside the line loop | S |



## Exclusive File List (only these may be changed)



- `yate/editor_syntax/regex_backend.py`

- `tests/test_highlight.py` (only add new cases)



## Implementation Steps



1. **Step 0 review**: Read the anchor lines in the table above and confirm both locations still exist. Input = P1 evidence line numbers; output = review conclusion.

2. **S1 caching**: Confirm `LangSpec` is hashable (frozen dataclass / fields contain no list; if it has mutable fields, change to `field(default=tuple)` per P1 notes or cache by `id(spec)` and document it). Then wrap `_code_line_pattern` with `@lru_cache(maxsize=None)`.

   Acceptance: tokenize output is token-for-token identical to before the change.

3. **S2 precompile**: Add module-level `_CONFIG_BOOL_RE = re.compile(r"(?<!\w)(?:true|false|null|yes|no|on|off)(?!\w)")`, and use `finditer` inside the loop. Acceptance: `on/off/yes/no` match, `only` (inside a word) does not match.

4. **Guard tests** (`tests/test_highlight.py` new additions):

   - `_code_line_pattern(spec) is _code_line_pattern(spec)` cache-hit assertion;

   - S2 boolean-word boundary two assertions.

5. **Subagent gate**:

   ```Shell

   .venv\Scripts\python.exe -m pyright yate/editor_syntax/regex_backend.py tests/test_highlight.py

   .venv\Scripts\python.exe -m pytest tests/test_highlight.py tests/test_syntax_engine.py -q

   ```



## Notes



- If the review finds `LangSpec` is not hashable, when adopting the `id(spec)` approach you must also consider the spec lifecycle (cache leak) and explain the trade-off in the report.

- This subplan does not modify `test_syntax_engine.py` (only run, not changed).
