# One-Shot Fix Plan for Full-Syntax Highlighting Input Flicker

> **Implementation status (verified 2026-09-22): ❌ Not implemented.**
>
> - `yate/editor_syntax/regex_backend.py` only has the private `_tokenize_code_line()`
>   (line 451), **without** a public `tokenize_line()` / pattern LRU cache;
>   `yate/editor_syntax/engine.py` has no `tokenize_line_sync`;
>   `yate/editor_view/editor.py` has no `_hl_line_snapshot` / `_hl_ml_states`
>   (Step 3's line-level snapshot + changed-row regex replacement + multiline backward propagation); the tree-sitter
>   backend also has no `_highlight_incremental` (Step 4's incremental parse).
> - Therefore "regex synchronous replacement of changed lines to eliminate end-of-line boundary flicker for **all token types**" has not landed,
>   and the flicker described in this document persists as designed.
> - What has been implemented is its **predecessor plan**, `typing-flicker-debounce-plan.md`
>   (0.08s debounce + stale token reuse, eliminating whole-screen decolor frames).

## Problem

The previous typing-flicker-debounce-plan implemented stale token reuse + a 0.08s debounce, eliminating whole-screen decolor frames, but **all languages and all token types exhibit local end-of-line flicker while typing**: the 1–2 characters just typed briefly display the default foreground color during the debounce window, and only regain the correct color after the debounce completes. Comments are the most noticeable since they often sit at line end, but any token at line end — keywords, strings, numbers, decorators, functions, etc. — flickers the same way.

## Repository Research (findings)

### Flicker root cause: stale token boundary mismatch (architectural, common to all languages and all tokens)

[yate/editor_view/editor.py#L276-L304](yate/editor_view/editor.py#L276-L304) `_tokens_for` returns the **previous** token list whenever `content_version` lags behind. A token's `start`/`end` character offsets were computed against the **old content**. When typing characters at line end:

```
version N:   def foo(x): return 42    (keyword "def": 0-3, number "42": 25-27)
version N+1: def foo(x): return 423   (keyword "def": 0-3, number "423": 25-28)
                                              ↑ number boundary drifted
```

```
version N:   # hello world            (comment: 0-12)
version N+1: # helloX world           (comment: 0-13)
                                         ↑ comment boundary drifted
```

```
version N:   "hello"                  (string: 0-7)
version N+1: "helloX"                 (string: 0-8)
                                        ↑ string boundary drifted
```

Any token (keyword / string / number / decorator / function / comment / operators...) that sits at line end: newly typed characters land beyond the old token's `end` → default foreground color during the debounce window → flicker.

### Why the previous stale token reuse wasn't enough

The previous approach returned old tokens after an edit to keep coloring (avoiding a whole-screen decolor frame), but the old token's `end` is 1 (or more) characters shorter than the actual line → the newly typed characters fall outside the token's coverage → default foreground color. After 0.08s + tokenize time, the worker returns exact tokens → color restored → one flicker per edit.

When typing quickly, this repeats constantly → persistent flicker.

### All languages are affected

**Backend selection** ([engine.py](yate/editor_syntax/engine.py)): tree-sitter first, otherwise regex.

| Language | Backend | Full tokenize time | Flicker severity |
|------|---------|-------------|-----------|
| python | tree-sitter | 3.4ms / 500 lines | high (boundary drift + 3.4ms wait) |
| shell | tree-sitter | ~3ms / 500 lines | high |
| c/cpp/java/rust/go/js/ts | regex | ~44ms / 1000 lines | medium (boundary drift, and full tokenize is also slow) |
| json/jsonc/markdown/toml/ini/yaml | regex | ~30ms / 1000 lines | medium |

Whichever backend, **stale token boundary drift** is the common root cause.

### Performance baseline (measured)

| Path | Time | Sync-runnable? |
|------|------|-----------|
| regex single-line tokenize | **2.2 μs** | ✅ absolutely |
| regex 10-line tokenize | ~20 μs | ✅ |
| regex 100-line tokenize | ~0.5 ms | ✅ |
| regex 1000-line full tokenize | 44 ms | ❌ no (perceptible delay) |
| regex 5000-line full tokenize | 199 ms | ❌ |
| tree-sitter 500-line full parse | 3.4 ms | ⚠️ borderline (to_thread scheduling + parse) |
| tree-sitter incremental parse (single-character change) | **0.6 ms** | ⚠️ near-sync-able |

**Key insight**: regex single-line tokenize at 2.2μs is fast enough to run synchronously on the UI thread. Full regex tokenize is too slow on large files (44ms/1k lines) to run synchronously. Therefore **line-level replacement is the only feasible synchronous exact-coloring scheme**.

### Universal fix path (covers all token types, all languages)

The regex backend has a complete LangSpec registration for **all 15 languages** (line_comment, block_comment, triple_strings, keywords, builtins, constants, types included). Therefore:

1. **Changed lines**: regex-tokenize the line synchronously (2.2μs); boundaries exactly match current content → boundaries of all token types (keyword/string/number/decorator/function/comment/...) are correct → **eliminates end-of-line flicker for all token types**
2. **Unchanged lines**: reuse old tokens directly (snapshot comparison); boundaries were already correct → zero cost
3. **Multiline backward propagation**: if a changed line is in a multiline state (block comment / triple string), tokenize line by line from the changed line onward until the state returns to zero → ensures all lines inside a multiline construct get correct tokens
4. **Full retokenize**: after the debounce window the worker runs a full tokenize (tree-sitter precise / regex full), replacing the results with more precise ones (tree-sitter's decorator/function.call captures are more precise than regex)

### Code locations

- Core render path: `EditorView.render_line` → `_syntax_kinds` → `_tokens_for`
- Highlight scheduling: `_schedule_highlight` / `_launch_highlight` / `_highlight_later`
- tree-sitter full parse: [ts_backend/backend.py#L55-L74](yate/editor_syntax/ts_backend/backend.py#L55-L74) creates a new Parser each time + `parser.parse(text)`
- regex single-line tokenize: [regex_backend.py#L451-L499](yate/editor_syntax/regex_backend.py#L451-L499) `_tokenize_code_line` (with the multiline state machine)

## Files and Modules

| File | Change | Scope |
|------|------|---------|
| `yate/editor_view/editor.py` | line snapshot + changed-row regex replacement + multiline backward propagation | **all languages, all token types** |
| `yate/editor_syntax/regex_backend.py` | expose a public `tokenize_line` + pattern LRU cache | **all languages** |
| `yate/editor_syntax/engine.py` | add a `tokenize_line_sync` entry point | **all languages** |
| `yate/editor_syntax/ts_backend/backend.py` | introduce incremental parse reusing Parser/Tree | **python, shell** (performance optimization) |
| `tests/test_app_textual.py` | new flicker-elimination tests for multiple token types | test coverage |

## Implementation Steps

### Step 1: regex backend exposes single-line tokenize (regex_backend.py)

```python
import functools

# New pattern LRU cache (avoid recompiling _code_line_pattern every time)
@functools.lru_cache(maxsize=64)
def _get_code_pattern_cached(spec: LangSpec) -> re.Pattern[str]:
    return _code_line_pattern(spec)

# New public function
def tokenize_line(line: str, filetype: str, state: int = 0) -> tuple[list[Token], int]:
    """Tokenize one line synchronously via the regex backend.
    
    Microsecond-fast (2.2μs/line) — safe to call on the UI thread.
    Returns (tokens, new_multiline_state). Used by EditorView to replace
    stale tokens on changed rows during the debounce window, ensuring
    exact boundary alignment for ALL token types (keywords, strings,
    numbers, decorators, functions, comments, ...).
    """
    spec = lang_for(filetype)
    if spec is None:
        return [], state
    pattern = _get_code_pattern_cached(spec)
    return _tokenize_code_line(line, spec, pattern, state)
```

### Step 2: engine-level synchronous entry point (engine.py)

```python
def tokenize_line_sync(line: str, filetype: str, multiline_state: int = 0) -> tuple[list[Token], int]:
    """Sync single-line tokenize via regex backend.
    
    Used by EditorView._tokens_for to replace stale tokens on changed rows.
    Always uses the regex backend (fast, synchronous, covers all 15 built-in
    languages) — tree-sitter precision comes later from the debounced worker.
    """
    return regex_backend.tokenize_line(line, filetype, multiline_state)
```

### Step 3: line-level snapshot + changed-row regex replacement + multiline backward propagation (editor.py) 【core】

Add to `EditorView.__init__`:

```python
self._hl_line_snapshot: Optional[tuple[str, ...]] = None
# multiline state sequence from the last full regex tokenize
# _hl_ml_states[r] = the multiline state after regex-tokenizing line r
# used to continue tokenizing backward from a changed line, ensuring all lines
# inside a multiline construct get correct tokens
self._hl_ml_states: Optional[tuple[int, ...]] = None
```

Modify the version-lag branch of `_tokens_for` (**the core logic for eliminating flicker in all token types**):

```python
def _tokens_for(self, row: int) -> list[Token]:
    doc = self.doc
    buf = doc.buffer
    if (
        self._hl_tokens is None
        or self._hl_doc is not doc
        or self._hl_version != buf.content_version
        or self._hl_filetype != doc.filetype
    ):
        tokens = self._hl_tokens
        if tokens is None or self._hl_doc is not doc or self._hl_filetype != doc.filetype:
            self._schedule_highlight(0.0)
            return []
        # ── version lag (edit scenario) ──
        self._schedule_highlight(self._HIGHLIGHT_DEBOUNCE_S)
        
        # Line count changed too much (>5 lines added/removed): degrade to full stale reuse
        if (self._hl_line_snapshot is not None
            and abs(len(self._hl_line_snapshot) - buf.line_count) > 5):
            return tokens[row] if row < len(tokens) else []
        
        # Line count changed: snapshot mismatch, try rebuilding the snapshot
        if self._hl_line_snapshot is None or len(self._hl_line_snapshot) != buf.line_count:
            # No valid snapshot; degrade to old tokens + deduplicated tokenize_line cache
            return self._row_tokens_via_regex(row, tokens)
        
        # ── line-by-line snapshot comparison ──
        old_snap = self._hl_line_snapshot
        old_ml = self._hl_ml_states
        changed = [i for i in range(min(len(old_snap), buf.line_count))
                   if old_snap[i] != buf.lines[i]]
        if len(old_snap) != buf.line_count:
            changed.extend(range(min(len(old_snap), buf.line_count), buf.line_count))
        
        if not changed:
            # Snapshot unchanged (only the cursor moved); reuse old tokens directly
            return tokens[row] if row < len(tokens) else []
        
        # Only changed rows and subsequent rows possibly affected by multiline state need retokenizing
        # Starting from the first changed line, tokenize backward until the multiline state
        # returns to zero (or end of file is reached)
        first_changed = min(changed)
        start_state = old_ml[first_changed - 1] if (old_ml and first_changed > 0) else 0
        
        # Build the new tokens list: unchanged rows reuse old tokens; changed rows +
        # subsequent affected rows use regex
        new_tokens_list: list[list[Token]] = []
        current_state = start_state
        for r in range(buf.line_count):
            if r < first_changed:
                # Unchanged row; reuse old tokens
                new_tokens_list.append(tokens[r] if r < len(tokens) else [])
                # But still update the multiline state (run one regex pass to see the state)
                try:
                    _, current_state = tokenize_line_sync(buf.lines[r], doc.filetype, current_state)
                except Exception:
                    current_state = old_ml[r] if old_ml and r < len(old_ml) else 0
            else:
                # Changed row or subsequent rows; regex synchronous tokenize
                try:
                    line_tokens, current_state = tokenize_line_sync(
                        buf.lines[r], doc.filetype, current_state
                    )
                    new_tokens_list.append(line_tokens)
                except Exception:
                    new_tokens_list.append(tokens[r] if r < len(tokens) else [])
                # After the multiline state returns to zero, subsequent rows reuse old tokens
                if current_state == 0 and r > first_changed:
                    # From r+1 on, old tokens can be reused
                    for rest in range(r + 1, buf.line_count):
                        new_tokens_list.append(tokens[rest] if rest < len(tokens) else [])
                    break
        
        # Cache this rebuilt tokens list (subsequent renders within the debounce window reuse it)
        self._hl_tokens = new_tokens_list
        self._hl_doc = doc
        self._hl_version = buf.content_version
        self._hl_filetype = doc.filetype
        # Update the snapshot
        self._hl_line_snapshot = tuple(buf.lines)
        # Update the multiline state sequence in sync
        new_ml = []
        s = 0
        for r in range(buf.line_count):
            if r < len(new_tokens_list):
                try:
                    _, s = tokenize_line_sync(buf.lines[r], doc.filetype, s)
                except Exception:
                    pass
            new_ml.append(s)
        self._hl_ml_states = tuple(new_ml)
        
        return new_tokens_list[row]
    
    # Fully valid: return directly
    return self._hl_tokens[row] if row < len(self._hl_tokens) else []
```

Modify `_highlight_later` so that after tokenize completes it saves the snapshot and the multiline state sequence:

```python
self._hl_line_snapshot = tuple(buf.lines)
# Run one regex pass to get the full multiline state sequence (2.2μs × N lines ≈ acceptable)
new_ml = []
s = 0
for line in buf.lines:
    try:
        _, s = tokenize_line_sync(line, doc.filetype, s)
    except Exception:
        pass
    new_ml.append(s)
self._hl_ml_states = tuple(new_ml)
self._hl_tokens = tokens
self._hl_doc = doc
self._hl_version = version
self._hl_filetype = filetype
```

On doc/filetype switches, clear with `_hl_line_snapshot = _hl_ml_states = None`.

### Step 4: tree-sitter incremental parse (ts_backend/backend.py) 【python/shell performance optimization】

This is an **optional performance optimization** — line-level regex replacement already eliminates all flicker; incremental parse merely makes the worker finish faster within the debounce window (3.4ms → 0.6ms).

Add to `EditorView`:

```python
self._hl_ts_parser: Optional[Any] = None
self._hl_ts_tree: Optional[Any] = None
```

Add an incremental entry point in `ts_backend/backend.py` (reusing the Parser + passing old_tree):

```python
def _highlight_incremental(
    lines: list[str], loaded: LoadedLanguage,
    parser: Optional[Any] = None, old_tree: Optional[Any] = None,
) -> tuple[list[list[Token]], Any, Any]:
    """Incremental tree-sitter parse. Returns (tokens, parser, tree)."""
    ts = tree_sitter()
    if ts is None:
        return [[] for _ in lines], parser, old_tree
    if parser is None:
        parser = ts.Parser(loaded.language)
    text = "\n".join(lines)
    new_tree = parser.parse(text.encode("utf-8"), old_tree=old_tree)
    # ... query + token mapping logic identical to the existing _highlight ...
    return result, parser, new_tree
```

Call the incremental version in `_highlight_later` and save the Parser/Tree. Clear on doc/filetype switches.

### Step 5: Test additions (test_app_textual.py)

New tests (covering multiple token types, multiple languages):

1. **test_no_flicker_keyword_edit**: `.py` file, insert `X` in the middle of `def` in `def foo():` → `deXf foo():`; assert the keyword token boundary updates instantly (regex line-level replacement), with no decolor frame.
2. **test_no_flicker_string_edit**: `.py` file, type `X` before the closing quote of `"hello"` → `"helloX"`; assert the string token boundary updates instantly.
3. **test_no_flicker_number_edit**: `.py` file, type `3` after `42` → `423`; assert the number token boundary updates instantly.
4. **test_no_flicker_block_comment_c_edit**: `.c` file, type `X` before the `*/` of `/* comment */` → `/* comment X*/`; assert the block comment token boundary updates instantly.
5. **test_no_flicker_decorator_edit**: `.py` file, type `X` at the end of `@property` → `@propertyX`; assert the decorator token updates instantly.
6. **test_same_line_reuses_old_tokens**: cursor movement does not bump the version; assert the snapshot comparison hits the old tokens directly.

## Dependencies and Considerations

- **Coverage of line-level regex replacement**: the regex LangSpecs cover all high-frequency token types (comments, strings, numbers, keywords, constants, types, functions, decorators, operators) for all 15 languages, enough to eliminate end-of-line flicker for every token type. tree-sitter's more precise results (finer captures like `function.call`, `attribute.builtin`) replace in after the debounce window.
- **Multiline state propagation**: tokenize backward from the first changed line until the multiline state returns to zero. For block comments / triple quotes, this ensures all lines inside a multiline construct get correct tokens. 2.2μs/line; a 100-line block comment = 220μs, acceptable.
- **Drastic line-count changes**: when >5 lines are added/removed the snapshot line count mismatches, degrading to full stale reuse — but the worker finishes quickly (incremental parse 0.6ms / full regex is slow but debounced), so boundary drift appears only briefly.
- **Incremental parse degradation**: blocked tree-sitter (0.26.x) automatically falls back to the regex backend; line-level regex replacement still works.
- **Debounce constant**: unchanged at 0.08s. Line-level replacement eliminates boundary drift; incremental parse shortens the worker wait.
- **Memory**: `_hl_line_snapshot` ≈ 500 lines × 40 chars = 20KB; `_hl_ml_states` ≈ 500 integers = 2KB; Parser/Tree are allocated in C, with the Python side holding only references.
- **`_hl_ml_states` rebuild cost**: after tokenize completes, one full regex pass at 2.2μs × N lines ≈ 1ms/500 lines, acceptable.

## Validation

1. `python -m pytest tests` fully passes
2. pyright strict with zero diagnostics
3. **Manual verification of multiple token types** (.py file, 10 seconds each):
   - keyword: type in the middle of `def` in `def|foo():` → keyword boundary updates immediately
   - string: type before the quote in `"hello|"` → string boundary updates immediately
   - number: type after `42|` → number boundary updates immediately
   - comment: type in the middle of `# hello|` → comment boundary updates immediately
   - decorator: type at the end of `@property|` → decorator boundary updates immediately
   - block comment: C's `/* hello|*/` → block comment boundary updates immediately
   - multi-line block comment: type on a middle line; confirm tokens of subsequent lines are correct
4. **Manual verification of multiple languages**: .py (ts), .c (regex), .rs (regex), .sh (ts), .md (regex), .jsonc (regex)
5. **Headless screenshot verification** (optional): use textual-pilot-smoke to SVG-diff frames before/after editing in pilot mode

## Risks

| Risk | Handling |
|------|------|
| increased complexity of the `_tokens_for` version-lag branch | extract into an independent `_rebuild_tokens_on_edit(row)` method + thorough tests |
| multiline backward propagation still slow on very large files (>10k lines) | drastic line-count changes already degrade to stale reuse; line-level edits only affect a few dozen nearby lines |
| `_hl_ml_states` full regex pass ≈ 1ms/500 lines | run once after tokenize completes, acceptable; subsequent renders reuse it |
| regex retokenize overwrites the worker's unfinished result | the worker overwrites `_hl_tokens` when it completes; the next render uses the more precise tree-sitter result |
| unknown filetype with no regex LangSpec | when `lang_for()` returns None, degrade safely to old tokens |
| tree-sitter Parser/Tree leaks | GC cleanup on EditorView destruction; explicitly set to None on doc/filetype switches |
