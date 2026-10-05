# Full Syntax Highlighting Input Flicker One-Time Fix Implementation Plan



> **Implementation Status**: ❌ Not implemented —— 2026-10-05 full review: no dedicated artifacts found; prerequisite `typing-flicker-debounce-plan.md` is implemented but this document is not.

> ⚠️ This plan is **not yet implemented**; please confirm the existence of any referenced artifacts before using them.

>

> - `yate/editor_syntax/regex_backend.py` only has the private `_tokenize_code_line()`

>   (line 451), and has **no** public `tokenize_line()` / pattern LRU cache;

>   `yate/editor_syntax/engine.py` has no `tokenize_line_sync`;

>   `yate/editor_view/editor.py` has no `_hl_line_snapshot` / `_hl_ml_states`

>   (Step 3's line-level snapshot + changed-line regex replacement + multiline backward propagation); the tree-sitter

>   backend also lacks `_highlight_incremental` (Step 4's incremental parse).

> - Therefore "changed-line regex synchronous replacement to eliminate **all token type** end-of-line boundary flicker" is not in place,

>   and the flicker described in this document still exists by design.

> - What is implemented is its **prerequisite plan** `typing-flicker-debounce-plan.md`

>   (0.08s debounce + stale token reuse, eliminating full-screen decolorization frames).



## Problem



The previous typing-flicker-debounce-plan implemented stale token reuse + 0.08s debounce, eliminating full-screen decolorization frames, but **all languages and all token types exhibit local end-of-line flicker when typing**: the just-typed 1–2 characters briefly display the default foreground color within the debounce window and only recover the correct color after the debounce completes. Comments are the most noticeable because they are often at line ends, but any token at a line end — keywords, strings, numbers, decorators, functions, etc. — flickers.



## Repository Research (Investigation Findings)



### Root Cause of Flicker: Stale Token Boundary Mismatch (Architectural Level, Common to All Languages and All Tokens)



](../../yate/editor_view/editor.py#L276-L304) `_tokens_for` returns the **previous version's** token list when `content_version` is behind. The token's `start`/`end` character offsets are computed based on the **old content**. When typing at a line end:



```

Version N:   def foo(x): return 42    (keyword "def": 0-3, number "42": 25-27)

Version N+1: def foo(x): return 423   (keyword "def": 0-3, number "423": 25-28)

                                              ↑ number boundary drifted

```



```

Version N:   # hello world            (comment: 0-12)

Version N+1: # helloX world           (comment: 0-13)

                                         ↑ comment boundary drifted

```



```

Version N:   "hello"                  (string: 0-7)

Version N+1: "helloX"                 (string: 0-8)

                                        ↑ string boundary drifted

```



Any token (keyword / string / number / decorator / function / comment / operator...) as long as it is at a line end, typing a new character lands after the old token's `end` → displays the default foreground color within the debounce window → flicker.



### Why the Previous Stale Token Reuse Was Insufficient



The previous approach returned old tokens after editing to keep coloring (avoiding full-screen decolorization frames), but the old token's `end` was 1 (or more) characters shorter than the actual line length → the new character falls outside the token's coverage → displays the default foreground color. The worker returns precise tokens after 0.08s + tokenize time → color recovers → flickers once.



During rapid typing this process repeats continuously → persistent flicker.



### All Languages Are Affected



**Backend selection** (](../../yate/editor_syntax/engine.py)): tree-sitter preferred, otherwise regex.



| Language | Backend | Full tokenize cost | Flicker severity |
|------|---------|-------------|-----------|
| python | tree-sitter | 3.4ms / 500 lines | High (boundary drift + 3.4ms wait) |
| shell | tree-sitter | ~3ms / 500 lines | High |
| c/cpp/java/rust/go/js/ts | regex | ~44ms / 1000 lines | Medium (boundary drift, full tokenize also slow) |
| json/jsonc/markdown/toml/ini/yaml | regex | ~30ms / 1000 lines | Medium |



Regardless of backend, **stale token boundary drift** is the common root cause.



### Performance Baseline (Measured)



| Path | Cost | Runnable synchronously? |
|------|------|-----------|
| regex single-line tokenize | **2.2 μs** | ✅ Fully |
| regex 10-line tokenize | ~20 μs | ✅ |
| regex 100-line tokenize | ~0.5 ms | ✅ |
| regex 1000-line full tokenize | 44 ms | ❌ No (perceptible latency) |
| regex 5000-line full tokenize | 199 ms | ❌ |
| tree-sitter 500-line full parse | 3.4 ms | ⚠️ Barely (to_thread scheduling + parse) |
| tree-sitter incremental parse (single-char change) | **0.6 ms** | ⚠️ Near-synchronous |



**Key insight**: regex single-line tokenize at 2.2μs is fast enough to run synchronously on the UI thread. regex full tokenize is too slow on large files (44ms/1k lines) to run synchronously. Therefore **line-level replacement is the only viable synchronous precise-coloring solution**.



### General Fix Path (Covers All Token Types, All Languages)



The regex backend has complete LangSpec registrations for **all 15 languages** (including line_comment, block_comment, triple_strings, keywords, builtins, constants, types). Therefore:



1. **Changed lines**: regex tokenize the line synchronously (2.2μs), with boundaries precisely matching the current content → boundaries for all token types (keyword/string/number/decorator/function/comment/...) are correct → **eliminates end-of-line flicker for all token types**

2. **Unchanged lines**: directly reuse old tokens (snapshot comparison), boundaries are already correct → zero cost

3. **Multiline construct backward propagation**: if the changed line is in a multiline state (block comment / triple string), tokenize line by line from the changed line backward until the state returns to zero → ensures tokens for all lines within the multiline construct are correct

4. **Full re-tokenize**: after the debounce window the worker runs a full tokenize (tree-sitter precise / regex full), replacing it with a more precise result (tree-sitter captures like decorator/function.call are more precise than regex)



### Code Locations



- Core rendering path: `EditorView.render_line` → `_syntax_kinds` → `_tokens_for`

- Highlight scheduling: `_schedule_highlight` / `_launch_highlight` / `_highlight_later`

- tree-sitter full parse: ](../../yate/editor_syntax/ts_backend/backend.py#L55-L74) each time a new Parser + `parser.parse(text)`

- regex single-line tokenize: ](../../yate/editor_syntax/regex_backend.py#L451-L499) `_tokenize_code_line` (includes multiline state machine)



## Files and Modules



| File | Change | Scope |
|------|------|---------|
| `yate/editor_view/editor.py` | Line snapshot + changed-line regex replacement + multiline backward propagation | **All languages, all token types** |
| `yate/editor_syntax/regex_backend.py` | Expose `tokenize_line` public function + pattern LRU cache | **All languages** |
| `yate/editor_syntax/engine.py` | Add `tokenize_line_sync` entry point | **All languages** |
| `yate/editor_syntax/ts_backend/backend.py` | Introduce incremental parse reusing Parser/Tree | **python, shell** (performance optimization) |
| `tests/test_app_textual.py` | Add multi-token-type flicker elimination tests | Test coverage |



## Implementation Steps



### Step 1: regex backend exposes single-line tokenize (regex_backend.py)



```python

import functools



# 新增 pattern LRU 缓存（避免每次 _code_line_pattern 重新编译）

@functools.lru_cache(maxsize=64)

def _get_code_pattern_cached(spec: LangSpec) -> re.Pattern[str]:

    return _code_line_pattern(spec)



# 新增公开函数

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



### Step 2: engine-layer synchronous entry point (engine.py)



```python

def tokenize_line_sync(line: str, filetype: str, multiline_state: int = 0) -> tuple[list[Token], int]:

    """Sync single-line tokenize via regex backend.



    

    Used by EditorView._tokens_for to replace stale tokens on changed rows.

    Always uses the regex backend (fast, synchronous, covers all 15 built-in

    languages) — tree-sitter precision comes later from the debounced worker.

    """

    return regex_backend.tokenize_line(line, filetype, multiline_state)

```



### Step 3: Line-level snapshot + changed-line regex replacement + multiline backward propagation (editor.py) [Core]



In `EditorView.__init__` add:



```python

self._hl_line_snapshot: Optional[tuple[str, ...]] = None

# regex 全量 tokenize 最后一次的 multiline 状态序列

# _hl_ml_states[r] = regex tokenize 第 r 行后的 multiline state

# 用于从变化行向后继续 tokenize，确保多行构造内所有行的 token 正确

self._hl_ml_states: Optional[tuple[int, ...]] = None

```



Modify the version-behind branch of `_tokens_for` (**the core logic for eliminating all token type flicker**):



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

        # ── version 落后（编辑场景） ──

        self._schedule_highlight(self._HIGHLIGHT_DEBOUNCE_S)

        

        # 行数变化太大（>5 行增删）：退化为全量 stale 复用

        if (self._hl_line_snapshot is not None

            and abs(len(self._hl_line_snapshot) - buf.line_count) > 5):

            return tokens[row] if row < len(tokens) else []

        

        # 行数变化：快照不匹配，尝试重建快照

        if self._hl_line_snapshot is None or len(self._hl_line_snapshot) != buf.line_count:

            # 无有效快照，退化为旧 token + 排重 tokenize_line 缓存

            return self._row_tokens_via_regex(row, tokens)

        

        # ── 逐行快照比对 ──

        old_snap = self._hl_line_snapshot

        old_ml = self._hl_ml_states

        changed = [i for i in range(min(len(old_snap), buf.line_count))

                   if old_snap[i] != buf.lines[i]]

        if len(old_snap) != buf.line_count:

            changed.extend(range(min(len(old_snap), buf.line_count), buf.line_count))

        

        if not changed:

            # 快照没变化（只动了光标），直接复用旧 token

            return tokens[row] if row < len(tokens) else []

        

        # 只有变化行和后续可能被 multiline 状态影响的行需要重 tokenize

        # 从第一个变化行开始，向后 tokenize 直到 multiline 状态归零

        # （或到达文件末尾）

        first_changed = min(changed)

        start_state = old_ml[first_changed - 1] if (old_ml and first_changed > 0) else 0

        

        # 构建新的 tokens 列表：未变化行复用旧 token，变化行 + 后续受影响行用 regex

        new_tokens_list: list[list[Token]] = []

        current_state = start_state

        for r in range(buf.line_count):

            if r < first_changed:

                # 未变化行，复用旧 token

                new_tokens_list.append(tokens[r] if r < len(tokens) else [])

                # 但仍需更新 multiline state（用 regex 跑一行看状态）

                try:

                    _, current_state = tokenize_line_sync(buf.lines[r], doc.filetype, current_state)

                except Exception:

                    current_state = old_ml[r] if old_ml and r < len(old_ml) else 0

            else:

                # 变化行或后续行，regex 同步 tokenize

                try:

                    line_tokens, current_state = tokenize_line_sync(

                        buf.lines[r], doc.filetype, current_state

                    )

                    new_tokens_list.append(line_tokens)

                except Exception:

                    new_tokens_list.append(tokens[r] if r < len(tokens) else [])

                # multiline 状态归零后，后续行复用旧 token

                if current_state == 0 and r > first_changed:

                    # 从 r+1 开始可以复用旧 token

                    for rest in range(r + 1, buf.line_count):

                        new_tokens_list.append(tokens[rest] if rest < len(tokens) else [])

                    break

        

        # 缓存这份重建的 tokens（debounce 窗口内后续 render 复用）

        self._hl_tokens = new_tokens_list

        self._hl_doc = doc

        self._hl_version = buf.content_version

        self._hl_filetype = doc.filetype

        # 更新快照

        self._hl_line_snapshot = tuple(buf.lines)

        # 同步更新 multiline 状态序列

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

    

    # 完全有效：直接返回

    return self._hl_tokens[row] if row < len(self._hl_tokens) else []

```



Modify `_highlight_later` to save the snapshot and multiline state sequence after tokenization completes:



```python

self._hl_line_snapshot = tuple(buf.lines)

# 用 regex 跑一遍拿到完整的 multiline 状态序列（2.2μs × N 行 ≈ 可接受）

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



On doc/filetype switch, clear `_hl_line_snapshot = _hl_ml_states = None`.



### Step 4: tree-sitter incremental parse (ts_backend/backend.py) [python/shell performance optimization]



This is an **optional performance optimization** — line-level regex replacement already eliminates all flicker; incremental parse only lets the worker finish faster within the debounce window (3.4ms → 0.6ms).



Add to `EditorView`:



```python

self._hl_ts_parser: Optional[Any] = None

self._hl_ts_tree: Optional[Any] = None

```



Add an incremental entry point in `ts_backend/backend.py` (reusing Parser + passing old_tree):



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

    # ... query + token 映射逻辑与现有 _highlight 完全相同 ...

    return result, parser, new_tree

```



In `_highlight_later`, call the incremental version and save Parser/Tree. Clear on doc/filetype switch.



### Step 5: Test supplements (test_app_textual.py)



Add tests (covering multiple token types and multiple languages):



1. **test_no_flicker_keyword_edit**: `.py` file, insert `X` in the middle of `def` in `def foo():` → `deXf foo():`, assert keyword token boundary updates immediately (regex line-level replacement), no decolorization frame.

2. **test_no_flicker_string_edit**: `.py` file, type `X` before the closing quote of `"hello"` → `"helloX"`, assert string token boundary updates immediately.

3. **test_no_flicker_number_edit**: `.py` file, type `3` after `42` → `423`, assert number token boundary updates immediately.

4. **test_no_flicker_block_comment_c_edit**: `.c` file, type `X` before `*/` in `/* comment */` → `/* comment X*/`, assert block comment token boundary updates immediately.

5. **test_no_flicker_decorator_edit**: `.py` file, type `X` at the end of `@property` → `@propertyX`, assert decorator token updates immediately.

6. **test_same_line_reuses_old_tokens**: cursor movement does not bump version, assert snapshot comparison directly hits old tokens.



## Dependencies and Considerations



- **Coverage of line-level regex replacement**: the regex LangSpec covers all high-frequency token types across all 15 languages (comments, strings, numbers, keywords, constants, types, functions, decorators, operators), enough to eliminate end-of-line flicker for all token types. tree-sitter precise results (finer captures like `function.call`, `attribute.builtin`) are substituted back after the debounce window.

- **Multiline state propagation**: tokenize backward from the first changed line until the multiline state returns to zero. For block comments / triple-quotes, this ensures tokens for all lines within the multiline construct are correct. 2.2μs/line, a 100-line block comment = 220μs, acceptable.

- **Drastic line-count change**: when more than 5 lines are added/removed the snapshot line count mismatches, degrading to full stale reuse — but the worker finishes quickly (incremental parse 0.6ms / regex full is slow but has debounce), so boundary drift only appears briefly.

- **Incremental parse fallback**: a blocked tree-sitter (0.26.x) automatically degrades to the regex backend, and line-level regex replacement still works.

- **Debounce constant**: 0.08s unchanged. Line-level replacement eliminates boundary drift, and incremental parse shortens the worker wait time.

- **Memory**: `_hl_line_snapshot` ≈ 500 lines × 40 chars = 20KB; `_hl_ml_states` ≈ 500 integers = 2KB; Parser/Tree are allocated by C, with Python only holding references.

- **`_hl_ml_states` rebuild cost**: after tokenization completes, running regex over the full file 2.2μs × N lines ≈ 1ms/500 lines, acceptable.



## Validation



1. `python -m pytest tests` all pass

2. pyright strict zero diagnostics

3. **Manual verification of multiple token types** (.py file, 10 seconds each):

   - keyword: `def|foo():` type in the middle of `def` → keyword boundary updates immediately

   - string: `"hello|"` type before the quote → string boundary updates immediately

   - number: `42|` type after → number boundary updates immediately

   - comment: `# hello|` type in the middle → comment boundary updates immediately

   - decorator: `@property|` type at the end → decorator boundary updates immediately

   - block comment: C's `/* hello|*/` → block comment boundary updates immediately

   - multi-line block comment: type on a middle line, confirm subsequent line tokens are correct

4. **Manual verification across languages**: .py (ts), .c (regex), .rs (regex), .sh (ts), .md (regex), .jsonc (regex)

5. **Headless screenshot verification** (optional): use textual-pilot-smoke to do an SVG diff on frames before and after editing in pilot mode



## Risks



| Risk | Handling |
|------|------|
| `_tokens_for` version-behind branch logic grows more complex | Extract into a standalone `_rebuild_tokens_on_edit(row)` method + thorough testing |
| Multiline backward propagation still slow on very large files (>10k lines) | Already degrades to stale reuse on drastic line-count change; line-level edits only affect nearby dozens of lines |
| `_hl_ml_states` running regex over full file ≈ 1ms/500 lines | Run once after tokenization completes, acceptable; reused by subsequent renders |
| regex re-tokenize overwrites results the worker hasn't finished | After the worker completes it overwrites `_hl_tokens`; the next render uses the more precise tree-sitter result |
| Unknown filetype has no regex LangSpec | `lang_for()` returns None and safely degrades to old tokens |
| tree-sitter Parser/Tree leak | Cleaned up by GC when EditorView is destroyed; explicitly set to None on doc/filetype switch |
