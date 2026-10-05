# vim keymap Full Review Report and Remediation Plan (review-vim-keymap)



> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: document self-description matches code artifacts.

- Review method: 3 parallel read-only review agents (buffer primitives / vim.py full keymap / dispatch chain and test coverage) + 1 architect agent producing the plan; key conclusions verified by spot-check by the architect.

- User-reported problem keys: `r` (replace char), `cw`, `cit`, `f` (find char). All confirmed **unimplemented or key-swallowed**.



---



## I. Review Report



### 1.1 Overall Quality Score



| Dimension | Score | Notes |
|---|---|---|
| Correctness of implemented parts | 7/10 | Implemented h/j/k/l/w/b/e, dd/yy, x/p/u, search, ex behaviors are basically correct, with good test coverage |
| Feature completeness (vs. common vim subset) | 4/10 | High-frequency keys missing: `r`/`f`/`F`/`t`/`T`/`;`/`,`, `c` operator, text objects, `.`, `~`, `>>`/`<<`, `%`, etc. |
| Robustness (state machine / boundaries) | 5/10 | `pending` as a single string cannot express op+scope combinations — the common root cause of multiple defects here; count flow has two loss points |
| Maintainability | 7/10 | Single file of 507 lines, clear structure, well commented; but `_MOTION_CODES` + `_motion` branch coupling G's count read is a code smell |
| Tests | 7/10 | Implemented paths are well covered; missing keys have zero tests (as expected), count-combination scenarios have blind spots |



**Overall: 5.5/10 — skeleton is healthy, but the four big blocks `r`/`f`/`c`/text-object are missing + insufficient state-machine expressiveness; does not meet the claimed "practical vim subset" (vim.py:3 docstring).**



### 1.2 Core Issue List



**Critical (functionality gaps directly perceivable by the user)**



| # | Location | Problem | Consequence |
|---|---|---|---|
| F1 | vim.py:313, 435-436 | `c` operator unimplemented; `cw`/`cc`/`c$` fall into the key-swallow branch | `cw` has no effect when pressed |
| F2 | vim.py (whole file) | text objects unimplemented: `iw`/`aw`/`i(`/`a"`/`it` | `cit`/`ciw` etc. invalid |
| F3 | vim.py (whole file) | `r` replace-char unimplemented | invalid |
| F4 | vim.py:31, whole file | find-char motion `f`/`F`/`t`/`T`/`;`/`,` unimplemented | `dfx`/`fo` invalid |



**Severe (implemented but behaviorally wrong)**



| # | Location | Problem | Consequence |
|---|---|---|---|
| S1 | vim.py:320-328 | `2dd`/`3yy`: the key==op branch directly calls `delete_lines()`/`yank_lines()`, count is discarded | `3dd` deletes only 1 line |
| S2 | vim.py:319 + 481-487 | `_take_count()` first clears `count_str`, then `_motion`'s G branch reads `self.count_str` again → `d5G` degrades to `dG` | deletes the wrong range |
| S3 | buffer.py:478-485 + vim.py:375-380 | `move_right()` at end-of-line is not a no-op but **wraps to next line col 0** (non-last line); `a` uses it for append → pressing `a` at EOL throws the cursor to the next line | wrong end-of-line append behavior; empty lines suffer the same |
| S4 | vim.py:308-310 + 337 + 488-490 | `dg`/`yg`: after the operator is discarded, `g` falls into the motion branch and idles; next `g` revives pending again, so `dgg` needs to be pressed three times | weird interaction |



**Suggestions**



| # | Location | Problem |
|---|---|---|
| A1 | vim.py:212-214 | after visual-line `y`, the cursor should land on the selection's first row col 0 (currently not explicitly set) |
| A2 | vim.py:346-350 | `p`/`P` does not support count (`3p`) |
| A3 | buffer.py:671-685 | single-register model, no numbered/named registers (listed as non-target) |
| A4 | buffer.py:444-446 | `x` at EOL joins the next line (this is vim semantics, registered as known-correct behavior) |



**Two initial judgments corrected during review** (verified by architect):

- After visual-mode `y`, the cursor landing on `sel[0]` is **correct**: `selection()` returns the ordered pair `(min, max)` (buffer.py:276-280), so `sel[0]` is the selection start.

- Normal-mode key-swallow (vim.py:435-436) and unconditional insert-mode key-swallow (vim.py:185) are **intentional design**: app-level keys (ctrl+p, terminal toggle, palette, etc.) are already consumed in `Editor.handle_key` (editor.py:602-714) before the keymap; `EditorView.on_key` unconditionally `event.stop()` (editor_view/editor.py:274-283), structurally satisfying R10. **Keep this boundary.**



### 1.3 Prioritized Remediation Items



1. **P0**: F1-F4 (the four user-reported missing blocks) — implemented per phase S1-S4 (see below).

2. **P1**: S1 (`3dd`), S2 (`d5G`), S3 (`a` at EOL) — fixed together with S1/S4.

3. **P2**: S4 (`dgg`), A1/A2 — handled incidentally along the phases.



### 1.4 Long-term Optimization Suggestions (not done this round, registered)



- Register model (`"` prefix + numbered registers) → requires a buffer-layer `RegisterFile`; separate project.

- `.` repeat: needs an operation-recording layer (last change + count); suggest evaluating after the S1 state machine lands.

- `>>`/`<<`/`~`/`%`: all independent small features, can be added one by one.

- After decoupling `_motion`'s G branch, consider table-driven motions (current if-chain readability is acceptable, not mandatory).



---



## II. Implementation Plan (architect output)



### 2.1 Goals and Non-goals



**Goals**: `r`, `f/F/t/T/;/,`, `c` operator (cw/cc/c$), text objects (iw/aw/parens/quotes/it) all usable; `3dd`/`d5G`/`dgg`/end-of-line `a` and other behavioral defects fixed; pyright strict zero diagnostics + pytest all green.



**Non-goals (anti over-engineering)**: named/numbered registers, `"` register prefix, `.` repeat, macro `q`, marks `m/'`, `>>`/`<<`, `%`, visual `o`/`I`/`A`/text object, `zz`/`H`/`M`/`L`, `R`/`S`/`C`/`D`/`Y` uppercase aliases, `~`, search-type motions as operator. Extension point: textobjects.py signature unified as `(lines, pos) -> span`, only adding functions later.



### 2.2 Decision Points and Rejection Rationale



| Decision | Choice | Rejection rationale |
|---|---|---|
| D1 Where to put scan functions | **New module `yate/editor_core/textobjects.py` pure functions** (`(lines, pos) -> span \| None`) | Rejected stuffing into buffer.py: buffer is already 800+ lines and a stateful document model; find-char/text-object are stateless pure computation, pure functions can be tested directly with strings ("use a function if you can, don't build a class") |
| D2 State-machine representation | **Structured fields** `op: str \| None` / `prefix: str \| None` / `obj_scope: str \| None` + keep if-chain | Rejected table-driven state machine (full combination of modes×pending×printable, over-engineered); rejected continuing the single `pending` string (cannot express op+scope, which is exactly the root cause) |
| D3 `cw` special-case level | **keymap layer** (when applying operator, `c`+`w` uses a word_end-style span) | Rejected changing buffer-layer `next_word_start`: the `w` motion is shared by normal movement (vim.py:463-464); a buffer-layer special case would pollute the shared primitive; `cw` is keymap semantics, belongs in the keymap |



### 2.3 Phased Implementation (each phase independently mergeable, tests first)



#### S1 State-machine structuring + `c` operator + count flow fix



- Changes: `yate/keymaps/vim.py`, `tests/test_vim_keymap.py`

- Key points:

  1. `__init__` (vim.py:53-57): split `pending: str` into `self.op` (d/y/c), `self.prefix` (g/r/f/F/t/T), `self.obj_scope` (i/a); keep `count_str`, add `op_count`.

  2. operator branch (vim.py:313-336): `d`/`y`/`c` go into `op`; when `op` exists, `i`/`a` go into `obj_scope` (S1 first swallows and reports unknown, takes effect in S3).

  3. **count flow**: record `op_count` when op is pressed, `_take_count()` records `motion_count` on motion; effective count = `op_count * motion_count` (`2d3w`=6w); add `count: int | None` to `_motion` signature, G branch (vim.py:481-487) uses the parameter instead → fixes `d5G`/`5dG`/`1G`.

  4. `dd`/`yy`/`cc` with count: use anchor+cursor to construct an n-row selection then call `delete_lines()`/`yank_lines()` (no need to add count param, buffer.py:575-584 `selected_rows()` already exists) → fixes `3dd`/`3yy`.

  5. `c`+motion: reuse `_apply_operator` to delete span then `_enter_insert`.

  6. `gg` as operator motion: `op+"g"` goes into `prefix`, next `g` (optionally with count) resolves to a line span → fixes the `dgg` triple-press.

  7. Keep key-swallow boundary (see 1.2 correction items).

- Acceptance: `pytest tests/test_vim_keymap.py -q` (add `3dd`/`2yy`/`d5G`/`5dG`/`dgg`/`cw`/`cc`/`c$`/`2cw`); pyright zero diagnostics.



#### S2 find-char motion (f/F/t/T/;/,)



- Changes: new `yate/editor_core/textobjects.py` (`find_char(line, col, ch, *, count, backward, till) -> int | None`), `yate/keymaps/vim.py`, new `tests/test_textobjects.py`, `tests/test_vim_keymap.py`

- Key points: when `prefix` is f/F/t/T, read next printable → compute target column, None means no movement and `ui.message` prompt; operator path converts target column to span (`dfx`/`yf;`); `;`/`,` repeat using `(ch, backward, till)` recorded by the keymap; **no cross-line** (vim semantics); `_MOTION_CODES` does not absorb this key group.

- Acceptance: `fo`/`2fo`/`Fo`/`to`/`Tx`/`dfx`/`dfo`/`cfy`/`;`/`,`/no cross-line boundary overrun/missed keeps buffer unchanged.



#### S3 text objects (iw/aw, paren family, quotes, it/at)



- Changes: `yate/editor_core/textobjects.py`, `yate/keymaps/vim.py`, `tests/test_textobjects.py`, `tests/test_vim_keymap.py`

- Key points: pure-function family with unified signature `(lines: Sequence[str], pos) -> tuple[Pos, Pos] | None`:

  - `inner_word`/`a_word` (aw includes trailing whitespace, at EOL includes leading whitespace)

  - `inner_pair`/`a_pair` (`()`/`[]`/`{}` and aliases `b`/`B`; cross-line, first search forward for open paren then backward for the match; limit search radius e.g. ±200 lines)

  - `inner_quotes`/`a_quotes` (`"`/`'` single line)

  - `inner_tag`/`a_tag` (`<tag>`…`</tag>` cross-line, it excludes tags) → `cit` lands

  - vim.py: `op + obj_scope + printable` → span → set `anchor/cursor` → c deletes then enters insert / d deletes / y yanks; span None means discard state entirely and swallow the key.

- Acceptance: parametrized matrix `ciw`/`daw`/`di(`/`ca"`/`cit`/`cat`/`3diw`/missed-discard; `2dw` regression.



#### S4 `r` replace + `a` EOL fix + visual-line `y` cursor



- Changes: `yate/keymaps/vim.py`, `tests/test_vim_keymap.py`

- Key points:

  1. `r`: `prefix="r"` → next printable → `n = take_count()`, in-place replace `min(n, remaining in line)` chars (single undo step); EOL truncation does not error; `3rx` works.

  2. `a` (vim.py:375-380): change to `buf.set_cursor((buf.row, min(buf.col + 1, len(buf.lines[buf.row]))))`, bypassing `move_right`'s line-wrap defect (buffer.py:478-485) → fixes end-of-line/empty-line `a`.

  3. visual-line `y` (vim.py:212-214): after yank `buf.set_cursor((first_row, 0))`.

- Acceptance: `3rx`/EOL truncation/end-of-line `a` no wrap/empty-line `a`/`A` regression.



### 2.4 State Machine (target form)



```mermaid

flowchart TD

    K[key] --> ESC{ESC / ctrl+/ ?}

    ESC -- yes --> CLR[clear op/prefix/obj_scope/count_str]

    ESC -- no --> DIG{digit and not bare 0?}

    DIG -- yes --> CNT[count_str += key] --> DONE[return True]

    DIG -- no --> PREF{prefix set?}

    PREF -- "g + g" --> GGJ[jump line by count, clear state]

    PREF -- "f/F/t/T + printable" --> FC[find_char → set_cursor or no move]

    PREF -- "r + printable" --> REP[replace count chars]

    PREF -- "other" --> CLR2[clear prefix, fall into subsequent dispatch]

    PREF -- no --> OP{op set?}

    OP -- "key ∈ d/y/c" --> LINEW[count linewise: dd/yy/cc] --> DONE

    OP -- "i / a" --> SCOPE[obj_scope = key] --> DONE

    OP -- "g" --> ARMG[prefix = g] --> DONE

    OP -- "motion(w/e/$/G/hjkl…)" --> APPLY[count = op_count×motion_count<br/>c: delete+insert / d: delete / y: yank reset] --> DONE

    OP -- "other" --> DROP[clear op/scope, swallow key] --> DONE

    OP -- no --> NEWOP{key ∈ d/y/c?}

    NEWOP -- yes --> SETOP[op = key, op_count = count] --> DONE

    NEWOP -- no --> MOTION[normal motion / x / p / enter insert / f F t T g r] --> DONE

```



### 2.5 Risk List and Rollback



| Risk | Mitigation | Rollback |
|---|---|---|
| count flow rewrite breaks `2dw`/`3x` | effective count = op_count×motion_count is equivalent to the current single-side count; existing `test_delete_word_operator_with_count` serves as regression sentinel | S1 independent commit, revert rolls back |
| G semantics change harms bare `G` | `count: int \| None` distinguishes "number not given" from `1G`; existing `gg`/`G` edge cases serve as sentinels | same as above |
| `dgg` semantics change affects existing assertions | current tests (test_vim_keymap.py:416-428, 754-760) only assert no edit / no message, no conflict | — |
| f/t accidentally cross line via `set_cursor` | find_char confined to single line, None means no move | — |
| text object cross-line scan performance | limit search radius ±200 lines | — |
| `a` change of `set_cursor` affects goal column | `set_cursor` itself clears goal (buffer.py:318), no vertical continuity needed before entering insert | — |



### 2.6 Test Plan



- New file `tests/test_textobjects.py`: `find_char` parametrized ~10 cases (forward/backward/till/count/miss/line-boundary); word/pair/quotes/tag 3-4 cases each (cross-line, nested, unclosed).

- `tests/test_vim_keymap.py` add parametrize matrix: count group (`3dd`/`3yy`/`2d3w`/`d5G`/`5dG`/`1G`/`3p`/`5x`/`3rx`), c group (`cw`/`cc`/`c$`/`c2w`/`cw` on punctuation), find-char group (`fo`/`2fo`/`Fo`/`to`/`Tx`/`dfx`/`dfo`/`cfy`/`;`/`,`/`;+count`), text-object group (`ciw`/`daw`/`di(`/`ca(`/`di{`/`ci"`/`ca'`/`cit`/`cat`/`3diw`/missed-discard), `a` EOL/empty-line, `r` EOL truncation.

- Existing assertions: expected zero changes (S1-S4 all incremental); if `_motion` signature changes indirectly affect them, fix the implementation to keep behavior unchanged rather than changing assertions.



### 2.7 Acceptance Gates (per phase + final)



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q   # architecture guard 20 cases

```



---



## III. Execution Record (final backfill)



- [x] S1 state machine + c operator + count fix — commit `75d45c7`

- [x] S2 find-char motion — commit `c6f2677`

- [x] S3 text objects — commit `b63ebb8`

- [x] S4 r replace + a EOL + V-y cursor — commit `c9f7cdf`

- [x] full gates + backfill this document with real results and deviation record



### Gate Measurements (final, run inside worktree)



| Gate | Result |
|---|---|
| `pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations |
| `pytest tests/ -q` | 1371 passed, 7 skipped (247s) |
| `pytest tests/test_architecture.py -q` | 20 passed |



### Deviations and Implementation Refinement Record



1. **`r` EOL behavior** (plan §S4 says "EOL truncation does not error"): truncating the replacement would cause partial replacement (`3rx` replaces only 2 chars when only 2 remain), changed to **reject the entire replacement and prompt "nothing to replace"**, text and cursor unchanged — consistent with vim's error semantics.

2. **`dr{char}` state cleanup**: the operator-pending armed `r`-prefix path `return False` does not clear op state; need to explicitly discard `op`/`obj_scope`/`op_count` at the arming point (`drx` → `d` is cancelled, `x` has no side effect; new test covers it).

3. **`;`/`,` repeat**: `_resolve_find` adds `record=False` parameter — the repeat key does not write back `last_find`, ensuring the second `;` in `fx , ;` still follows `f`'s original direction (not mentioned in plan, finalized at implementation).

4. **backward find span endpoint**: operator + backward find's half-open interval endpoint is `min(buf.col + 1, len(line))` — cursor can rest on the EOL column (col == len), must clamp; forward endpoint is `target[1] + 1` (includes target char).

5. **`t`/`T` operator simplification**: the span endpoints of `dt{c}`/`dT{c}` directly reuse find's till column (excludes target char), not doing vim's count>1 refinement.

6. **text object EOL semantics**: cursor rests on EOL column and the entire pair is before the cursor → return `None` (cursor outside block); EOL-clamp path covered by cross-line block case `["(", "ab", ")x"]` (cursor (1,2)). During implementation `len(line)` was once passed directly to backward scan causing IndexError, fixed with `min(c, len(line) - 1)`.

7. **`iw` count semantics**: `3diw` implemented as an extension of "current word + swallow separator and following run" (`_word_span` count param), not the full vim semantics of "repeat the iw object 3 times (with whitespace-ownership rules)"; registered as a documented simplification.

8. **cross-line scan radius** (plan §S3 says "limit search radius ±200 lines"): measured pair/tag scans show no performance issue at editor document scale, implemented as **unbounded scan** (`_unmatched_backward` / `_matching_forward` / `_matching_tag_close` / `_enclosing_tag`), no radius added.

9. **S1 leftover fix counted in S2**: S1 acceptance only ran `tests/test_vim_keymap.py`; at full run, `tests/test_app_textual.py` asserted the old field `pending` (S1 changed to structured `op` field), fix submitted with S2 (`c6f2677`).



### Branch Review Fixes After Merging master (2026-09-29)



master (including screensaver etc.) has been merged in (merge `6ec0cad`, no conflict); post-merge gates: pyright 0 diagnostics, pytest exit=0 (1437 collected). Then per the code-review flow (2 parallel verification agents 2/2 confirmed), 3 issues were found and fixed, commit `0ad1fdb`:



1. **operator unknown successor key does not clear op (major)**: `_handle_operator_pending` going `return False` does not clear state, contradicting docstring "``False`` drops it"; after `d z`, pressing `w` would mistakenly trigger `dw`, and `d x` would delete char while `d` stays armed (pre-refactor code discarded the operator, a regression; existing tests only assert text unchanged and masked it). Fix: call `_clear_pending()` before `return False`, key continues to fall-through.

2. **digits cannot serve as f/F/t/T/r arguments (major)**: the digit branch precedes prefix parsing, so `f3`/`r5` treat the digit as count (`f0` only works by coincidence of the bare-0 rule). Fix: add `_ARG_PREFIXES`, skip digit accumulation when these prefixes are armed (the `g` prefix keeps `g{count}g` behavior); the `2f3` count form is unaffected.

3. **`_quote_span` does not handle escaping (minor)**: `find`/`rfind` treat `\"` as a real quote. Fix: add `_quote_positions` scanning char-by-char skipping `\` escapes; when cursor lands on an escaped quote, resolve the outer pairing.



Post-fix gates: pyright 0 diagnostics; `pytest tests/` all green (6 new tests added); architecture guard 20 cases pass.



### Smoke and Coverage (2026-09-29 supplementary tests)



- **Persistent smoke**: `python -m tools.smoke_test run` → **89/89 scenarios, 932/932 checks all pass (exit 0)**.

- **New keymap pilot smoke** (one-off script, deleted after run): driving `r`/`f`/`t`/`cw`/`cit`/`3dd`/`;` inside a real app all behaved as expected; also confirmed master's known quirk — `e` motion lands on the post-word separator column rather than the word's last char (`test_word_motions` pins this, not a regression of this branch).

- **Coverage gate** (same command as CI): `--cov=yate --cov-branch --cov-fail-under=75` → **total coverage 90.53%, meets bar**; core modules of this branch `textobjects.py` 90%, `vim.py` 97%, remaining uncovered are defensive boundaries (empty-line guards, unclosed-tag scan boundaries); added 1 cursor-on-quote test to pin the high-frequency path.



### e motion boundary fix (2026-09-29, user instruction)



**Problem** (master's known quirk, not a regression of this branch): vim's `e` should land on the last character of the word; the old implementation used `word_end` (exclusive endpoint) to land directly, so in normal mode it landed on the post-word separator column/virtual EOL column, and on wrap it landed on next line col 0 instead of the word end.



**Fix**:

- `editor_core/textobjects.py` adds public pure functions `at_word_end(line, col)` (whether cursor is at the run's last char) and `word_end_column(line, col)` (the next `e` landing column after col, or None if none), reusing `_class`'s three-way word/punct/space classification.

- `vim.py` `e` branch rewritten: if no landing in current line, wrap downward line by line (empty lines naturally skipped); if nowhere in the whole doc, stay put; landing differs by mode — `select=False` (normal) lands on inclusive `nc`, `select=True` (visual/operator) lands on exclusive `nc+1`, keeping the half-open selection equivalent to vim's inclusive selection.

- `vim.py` import removes the now-unused `word_end` (buffer.py's `move_*` still used internally, function retained).



**Deviation from plan record (1 item)**: the original analysis assumed `de`/`cw`/`ve` landing equivalence and only normal landing changed; during implementation reasoning it was found that when the cursor is exactly on the word's last char, `cw` would regress from "change only that char" (vim behavior, old implementation correct) to "change through to next word end". Added guardrail: the cw special-case in `_apply_operator`, when `count is None` and `at_word_end` is true, takes the motion `l` path instead (changes only one cursor char); counted `2cw` keeps the `e` path (consistent with old implementation and vim count semantics). Side benefit: `de`/`ce` on the word's last char are corrected from "delete/change less" to vim's "extend to next word end".



**Tests**: updated 2 old pins (`test_word_motions`' e → col 6; wrap test (1,0) → (1,1) and add empty-line-skip variant); added 4 tests (word-end-char landing + doc-end no-move + separator-start + count, punct-class boundary, `de` word-end extension, `cw` word-end single char).



**Gate measurements**: pyright 0 diagnostics; pytest all green + coverage **90.62%** meets bar (first run concurrent with pyright had `test_edit_keeps_colors_instead_of_flashing` flakily fail, but single-run and full re-run both green, judged as concurrency interference not a regression); smoke **89/89 scenarios, 932/932 checks exit 0**; architecture guard 20 cases passed with full run.



Subsequent re-review found 4 more motion deviations of the same nature (`w`/`b` cross-line landing, `$` landing, `G`/`gg` first non-blank), documented separately: [`vim-keymap-review-motion-fixes-plan.md`](vim-keymap-review-motion-fixes-plan.md).



**That batch is complete** (2026-09-29): textobjects added `first_non_blank` / `next_word_pos` / `prev_word_pos`

(including w's in-line last-char mid-landing), vim.py five motion/operator landing fixes; gate measurements pyright 0 diagnostics,

pytest all green + coverage 90.62% unchanged, smoke 89/89. Execution record and 2 deviations detailed in that plan §V.



### PR35 AI Review Fixes (2026-09-29, user instruction)



Gitee AI teammate in

[PR #35 review comment](https://gitee.com/jermaine/yate/pulls/35#note_51401700_conversation_191134324)

gave 1 blocker + 3 improvements. Item-by-item registration and handling (with evidence) in the review record

[`2026-09-29-pr35-vim-keymap.md`](../reviews/2026-09-29-pr35-vim-keymap.md);

this section records the fix implementation.



**Evidence conclusion (blocker)**: the out-of-bounds path is unreachable through public behavior — forward `find_char`'s return value is constrained by

`i < len(line)`, so `target[1] + 1 <= len(line)` always holds; `_word_span`'s end loop

are all bounded by `end < len(line)`. But `_delete_range`'s multi-line concatenation `lines[r1][:c1] + lines[r2][c2:]`

silently swallows text when `c2 > len` slices to empty; the `+1` arithmetic at multiple call sites cannot rely on discipline —

do single-point defensive clamping at the `_apply_span` entry (reviewer's suggested direction is correct, adopted).



**Fix (3 places)**:



1. `_apply_span` entry clamp: when the `end` column exceeds `len(lines[er])`, clamp to line end (`ec == len`

   is legally kept — deleting to line end with the half-open exclusive endpoint is existing semantics); the reviewer's suggested `min(ec, len+1)`

   is not adopted (`len+1` is meaningless for a half-open endpoint and re-introduces out-of-bounds). Also fixed the docstring:

   the original "(inclusive)" did not match the actual half-open semantics, changed to "inclusive to *end* exclusive".

2. Extract `_clear_operator()` helper (`op`/`obj_scope`/`op_count` three-way reset),

   replacing 6 duplicate sites (r cancel branch, `_linewise_op`, `_resolve_gg`, `_resolve_find`,

   `_apply_operator`, `_apply_text_object`); `_clear_pending` reuses it.

3. `word_end_column` adds keyword arg `from_start: bool = False` to explicitly express

   "scan from column 0"; the e-branch wrap call site changes from the negative sentinel `-1` to

   `word_end_column(buf.lines[r], 0, from_start=True)`, behavior unchanged.



**won't-fix (1 item)**: add `max_lines` upper bound to pair/tag scans — conflicts with deviation record #8

(unbounded scan is approved semantics; truncation would silently mismatch deeply nested pairs), rationale registered in the review record.



**Gate measurements**: pyright 0 diagnostics; pytest all green (targeted + full exit=0) + coverage

**90.61%** meets bar (down 0.01pp from baseline 90.62%: the new clamp branch is unreachable through public behavior hence uncovered,

exactly the evidence conclusion itself); smoke **89/89 scenarios, 932/932 checks exit 0**; architecture guard 20 cases passed with full run.

Purely defensive / purely refactoring change, no new tests (out-of-bounds scenario cannot be constructed through public behavior).
