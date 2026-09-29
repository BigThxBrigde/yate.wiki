# vim keymap Full-Review Report and Fix Plan (review-vim-keymap)

- Branch / worktree: `review-vim-keymap` @ `D:\Programming\yate-vim-review` (based on `d2622ea`)
- Review method: 3 parallel read-only review agents (buffer primitives / full vim.py keymap / dispatch chain and test coverage) + 1 architect agent producing the plan; key conclusions spot-checked and verified by the architect.
- User-reported problem keys: `r` (replace character), `cw`, `cit`, `f` (find character). All confirmed **unimplemented or key-swallowed**.

---

## I. Review Report

### 1.1 Overall Quality Score

| Dimension | Score | Notes |
|---|---|---|
| Correctness of implemented parts | 7/10 | Implemented h/j/k/l/w/b/e, dd/yy, x/p/u, search, and ex behavior are basically correct, with good test coverage |
| Feature completeness (vs. the common vim subset) | 4/10 | High-frequency keys missing: `r`/`f`/`F`/`t`/`T`/`;`/`,`, the `c` operator, text objects, `.`, `~`, `>>`/`<<`, `%`, etc. |
| Robustness (state machine / edges) | 5/10 | The `pending` single string cannot express op+scope combinations — the common root cause of several defects this round; count flow has two loss points |
| Maintainability | 7/10 | Single file of 507 lines, clear structure, good comments; but the `_MOTION_CODES` + `_motion` branch coupling G's count reading is a code smell |
| Tests | 7/10 | Implemented paths well covered; missing keys have zero tests (naturally), and count-combination scenarios have blind spots |

**Overall: 5.5/10 — healthy skeleton, but the four missing blocks `r`/`f`/`c`/text-object + insufficient state-machine expressiveness fall short of the "practical vim subset" claim (vim.py:3 docstring).**

### 1.2 Core Issue List

**Critical (user-perceivable feature gaps)**

| # | Location | Problem | Consequence |
|---|---|---|---|
| F1 | vim.py:313, 435-436 | `c` operator unimplemented; `cw`/`cc`/`c$` fall into the key-swallowing branch | `cw` does nothing |
| F2 | vim.py (whole file) | Text objects unimplemented: `iw`/`aw`/`i(`/`a"`/`it` | `cit`/`ciw` etc. ineffective |
| F3 | vim.py (whole file) | `r` replace-character unimplemented | ineffective |
| F4 | vim.py:31, whole file | find-char motions `f`/`F`/`t`/`T`/`;`/`,` unimplemented | `dfx`/`fo` ineffective |

**Major (implemented but behaviorally wrong)**

| # | Location | Problem | Consequence |
|---|---|---|---|
| S1 | vim.py:320-328 | `2dd`/`3yy`: the key==op branch calls `delete_lines()`/`yank_lines()` directly, count is dropped | `3dd` deletes only 1 line |
| S2 | vim.py:319 + 481-487 | `_take_count()` clears `count_str` first, then `_motion`'s G branch reads `self.count_str` → `d5G` degenerates to `dG` | wrong deletion range |
| S3 | buffer.py:478-485 + vim.py:375-380 | `move_right()` at line end is not a no-op but **wraps to next line col 0** (non-final line); `a` is implemented with it → `a` at line end moves the cursor to the next line | wrong end-of-line append behavior; same problem on empty lines |
| S4 | vim.py:308-310 + 337 + 488-490 | `dg`/`yg`: after the operator is dropped, `g` falls into the motion branch and spins; the next `g` revives pending again; `dgg` requires pressing g three times | bizarre interactions |

**Suggestions**

| # | Location | Problem |
|---|---|---|
| A1 | vim.py:212-214 | After visual-line `y`, the cursor should land at col 0 of the first line of the selection (currently not set explicitly) |
| A2 | vim.py:346-350 | `p`/`P` do not support count (`3p`) |
| A3 | buffer.py:671-685 | Single-register model, no numbered/named registers (listed as non-goal) |
| A4 | buffer.py:444-446 | `x` at line end joins the next line (this is vim semantics; logged as known-correct behavior) |

**Two initial findings corrected during review** (verified by the architect):
- After visual-mode `y`, landing the cursor on `sel[0]` is **correct**: `selection()` returns the ordered pair `(min, max)` (buffer.py:276-280), and `sel[0]` is the selection start.
- Normal-mode key swallowing (vim.py:435-436) and unconditional insert-mode swallowing (vim.py:185) are **intentional design**: application-level keys (ctrl+p, terminal toggle, palette, etc.) are already consumed in `Editor.handle_key` (editor.py:602-714) before the keymap; `EditorView.on_key` unconditionally calls `event.stop()` (editor_view/editor.py:274-283), so R10 is satisfied structurally. **This boundary is retained.**

### 1.3 Prioritized Remediation

1. **P0**: F1-F4 (the four missing blocks reported by the user) — implemented per the S1-S4 phases (see below).
2. **P1**: S1 (`3dd`), S2 (`d5G`), S3 (`a` at line end) — fixed alongside S1/S4.
3. **P2**: S4 (`dgg`), A1/A2 — along the way within the phases.

### 1.4 Long-Term Optimization Suggestions (Not This Round; Logged)

- Register model (`"` prefix + numbered registers) → needs a buffer-layer `RegisterFile`; separate project.
- `.` repeat: needs an operation-record layer (last change + count); suggest evaluating after the S1 state machine lands.
- `>>`/`<<`/`~`/`%`: all independent small features; can be added one by one.
- After decoupling `_motion`'s G branch, a table-driven motion approach could be considered (the current if chain is readable enough; not required).

---

## II. Implementation Plan (Architect Output)

### 2.1 Goals and Non-Goals

**Goals**: `r`, `f/F/t/T/;/,`, the `c` operator (cw/cc/c$), and text objects (iw/aw/brackets/quotes/it) all working; behavioral defects like `3dd`/`d5G`/`dgg`/end-of-line `a` fixed; pyright strict zero diagnostics + pytest all green.

**Non-goals (to prevent over-engineering)**: named/numbered registers, the `"` register prefix, `.` repeat, macros `q`, marks `m/'`, `>>`/`<<`, `%`, visual `o`/`I`/`A`/text object, `zz`/`H`/`M`/`L`, the uppercase aliases `R`/`S`/`C`/`D`/`Y`, `~`, search-type motions as operators. Extension point: textobjects.py signatures uniformly `(lines, pos) -> span`; later additions are functions only.

### 2.2 Decision Points and Rejection Rationales

| Decision | Choice | Rejection rationale |
|---|---|---|
| D1 where scanning functions go | **New module `yate/editor_core/textobjects.py` with pure functions** (`(lines, pos) -> span \| None`) | Rejecting stuffing into buffer.py: buffer is already 800+ lines and is a stateful document model; find-char/text-object are stateless pure computations, and pure functions can be tested directly against strings ("prefer a function over building a class") |
| D2 state-machine expression | **Structured fields** `op: str \| None` / `prefix: str \| None` / `obj_scope: str \| None` + keeping the if chain | Rejecting a lookup-table state machine (full combination of modes×pending×printable is over-engineering); rejecting another single `pending` string (cannot express op+scope — precisely the root cause of the defects) |
| D3 `cw` special-case level | **keymap layer** (when applying the operator, `c`+`w` uses a word_end-style span) | Rejecting changing `next_word_start` at the buffer layer: the `w` motion is shared with normal movement (vim.py:463-464), and a buffer-layer special case would pollute the shared primitive; `cw` is keymap semantics and belongs to the keymap |

### 2.3 Phased Implementation (Each Phase Independently Mergeable, Tests First)

#### S1 State-Machine Structuring + `c` Operator + Count-Flow Fix

- Changes: `yate/keymaps/vim.py`, `tests/test_vim_keymap.py`
- Key points:
  1. `__init__` (vim.py:53-57): split `pending: str` into `self.op` (d/y/c), `self.prefix` (g/r/f/F/t/T), `self.obj_scope` (i/a); keep `count_str`, add `op_count`.
  2. Operator branch (vim.py:313-336): `d`/`y`/`c` enter `op`; when `op` exists, `i`/`a` enter `obj_scope` (S1 swallows with an "unknown" report; takes effect in S3).
  3. **Count flow**: when an op is pressed, record `op_count`; during a motion, `_take_count()` records `motion_count`; effective count = `op_count * motion_count` (`2d3w`=6w); `_motion` signature gains `count: int | None`, and the G branch (vim.py:481-487) uses the parameter → fixes `d5G`/`5dG`/`1G`.
  4. `dd`/`yy`/`cc` with count: construct an n-line selection with anchor+cursor then call `delete_lines()`/`yank_lines()` (no count parameter needed; buffer.py:575-584 `selected_rows()` already exists) → fixes `3dd`/`3yy`.
  5. `c`+motion: reuse `_apply_operator` to delete the span, then `_enter_insert`.
  6. `gg` as an operator motion: `op+"g"` enters `prefix`; the next `g` (possibly with count) resolves to a line span → fixes the triple-press of `dgg`.
  7. Key-swallowing boundary retained (see 1.2 corrections).
- Acceptance: `pytest tests/test_vim_keymap.py -q` (new `3dd`/`2yy`/`d5G`/`5dG`/`dgg`/`cw`/`cc`/`c$`/`2cw`); pyright zero diagnostics.

#### S2 find-char motion (f/F/t/T/;/,)

- Changes: new `yate/editor_core/textobjects.py` (`find_char(line, col, ch, *, count, backward, till) -> int | None`), `yate/keymaps/vim.py`, new `tests/test_textobjects.py`, `tests/test_vim_keymap.py`
- Key points: when `prefix` is f/F/t/T, read the next printable → compute the target column; if None, don't move and show a `ui.message` hint; the operator path converts the target column to a span (`dfx`/`yf;`); `;`/`,` repeat using the `(ch, backward, till)` recorded by the keymap; **no cross-line** (vim semantics); `_MOTION_CODES` does not absorb this group of keys.
- Acceptance: `fo`/`2fo`/`Fo`/`to`/`Tx`/`dfx`/`dfo`/`cfy`/`;`/`,`/no cross-line overrun/buffer unchanged on miss.

#### S3 text objects (iw/aw, bracket family, quotes, it/at)

- Changes: `yate/editor_core/textobjects.py`, `yate/keymaps/vim.py`, `tests/test_textobjects.py`, `tests/test_vim_keymap.py`
- Key points: the pure-function family shares the signature `(lines: Sequence[str], pos) -> tuple[Pos, Pos] | None`:
  - `inner_word`/`a_word` (aw includes trailing whitespace, or leading whitespace at line end)
  - `inner_pair`/`a_pair` (`()`/`[]`/`{}` and aliases `b`/`B`; cross-line: search backward for the opener then forward for the pair; search radius limited, e.g. ±200 lines)
  - `inner_quotes`/`a_quotes` (`"`/`'`, single line)
  - `inner_tag`/`a_tag` (`<tag>`…`</tag>` cross-line; it excludes the tag) → lands `cit`
  - vim.py: `op + obj_scope + printable` → span → set `anchor/cursor` → c deletes then enters insert / d deletes / y yanks; if span is None, drop all state and swallow the key.
- Acceptance: parameterized matrix `ciw`/`daw`/`di(`/`ca"`/`cit`/`cat`/`3diw`/drop on miss; `2dw` regression.

#### S4 `r` Replace + `a` End-of-Line Fix + visual-line `y` Cursor

- Changes: `yate/keymaps/vim.py`, `tests/test_vim_keymap.py`
- Key points:
  1. `r`: `prefix="r"` → next printable → `n = take_count()`, replace `min(n, remaining in line)` characters in place (single undo step); EOL truncation raises no error; `3rx` works.
  2. `a` (vim.py:375-380): change to `buf.set_cursor((buf.row, min(buf.col + 1, len(buf.lines[buf.row]))))`, bypassing `move_right`'s wrap defect (buffer.py:478-485) → fixes end-of-line/empty-line `a`.
  3. visual-line `y` (vim.py:212-214): after yank, `buf.set_cursor((first line, 0))`.
- Acceptance: `3rx`/EOL truncation/end-of-line `a` does not wrap/empty-line `a`/`A` regression.

### 2.4 State Machine (Target Shape)

```mermaid
flowchart TD
    K[key] --> ESC{ESC / ctrl+/ ?}
    ESC -- yes --> CLR[clear op/prefix/obj_scope/count_str]
    ESC -- no --> DIG{digit and not bare 0?}
    DIG -- yes --> CNT[count_str += key] --> DONE[return True]
    DIG -- no --> PREF{prefix set?}
    PREF -- "g + g" --> GGJ[jump lines by count, clear state]
    PREF -- "f/F/t/T + printable" --> FC[find_char → set_cursor or stay]
    PREF -- "r + printable" --> REP[replace count characters]
    PREF -- "other" --> CLR2[clear prefix, fall into later dispatch]
    PREF -- no --> OP{op set?}
    OP -- "key ∈ d/y/c" --> LINEW[count lines linewise: dd/yy/cc] --> DONE
    OP -- "i / a" --> SCOPE[obj_scope = key] --> DONE
    OP -- "g" --> ARMG[prefix = g] --> DONE
    OP -- "motion(w/e/$/G/hjkl…)" --> APPLY[count = op_count×motion_count<br/>c:delete+enter insert / d:delete / y:yank reset] --> DONE
    OP -- "other" --> DROP[clear op/scope, swallow key] --> DONE
    OP -- no --> NEWOP{key ∈ d/y/c?}
    NEWOP -- yes --> SETOP[op = key, op_count = count] --> DONE
    NEWOP -- no --> MOTION[ordinary motion / x / p / enter insert / f F t T g r] --> DONE
```

### 2.5 Risk List and Rollback

| Risk | Mitigation | Rollback |
|---|---|---|
| Count-flow rewrite breaking `2dw`/`3x` | effective count = op_count×motion_count is equivalent to the current single-sided count; existing `test_delete_word_operator_with_count` serves as a regression sentinel | S1 is an independent commit; revert to roll back |
| G semantics change accidentally breaking bare `G` | `count: int \| None` distinguishes "no count given" from `1G`; existing `gg`/`G` edge cases as sentinels | Same as above |
| `dgg` semantics change affecting existing assertions | Existing tests (test_vim_keymap.py:416-428, 754-760) only assert no edit/no message; no conflict | — |
| f/t unexpectedly crossing lines via `set_cursor` | find_char is limited to a single line; None means stay | — |
| text-object cross-line scan performance | search radius limited to ±200 lines | — |
| `a` switching to `set_cursor` affecting the goal column | `set_cursor` itself clears goal (buffer.py:318); no vertical continuity needed before entering insert | — |

### 2.6 Test Plan

- New file `tests/test_textobjects.py`: `find_char` parameterized ~10 cases (forward/backward/till/count/miss/line bounds); word/pair/quotes/tag with 3-4 cases each (cross-line, nesting, unclosed).
- `tests/test_vim_keymap.py` new parametrize matrices: count group (`3dd`/`3yy`/`2d3w`/`d5G`/`5dG`/`1G`/`3p`/`5x`/`3rx`), c group (`cw`/`cc`/`c$`/`c2w`/`cw` on punctuation), find-char group (`fo`/`2fo`/`Fo`/`to`/`Tx`/`dfx`/`dfo`/`cfy`/`;`/`,`/`;+count`), text-object group (`ciw`/`daw`/`di(`/`ca(`/`di{`/`ci"`/`ca'`/`cit`/`cat`/`3diw`/drop on miss), end-of-line/empty-line `a`, `r` EOL truncation.
- Existing assertions: expected zero changes (S1-S4 are all incremental); if a `_motion` signature change indirectly affects them, fix the implementation keeping behavior unchanged rather than changing assertions.

### 2.7 Acceptance Gates (Each Phase + Wrap-Up)

```powershell
.venv\Scripts\python.exe -m pyright yate/ tests/ tools/
.venv\Scripts\python.exe -m pytest tests/ -q
.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q   # 20 architecture-guard cases
```

---

## III. Execution Record (Backfilled at Wrap-Up)

- [x] S1 state machine + c operator + count fix — commit `75d45c7`
- [x] S2 find-char motion — commit `c6f2677`
- [x] S3 text objects — commit `b63ebb8`
- [x] S4 r replace + a end-of-line + V-y cursor — commit `c9f7cdf`
- [x] Full gates + backfilling this document with actual results and deviation records

### Measured Gates (Wrap-Up, Executed in the Worktree)

| Gate | Result |
|---|---|
| `pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations |
| `pytest tests/ -q` | 1371 passed, 7 skipped (247s) |
| `pytest tests/test_architecture.py -q` | 20 passed |

### Deviation and Implementation-Refinement Records

1. **`r` EOL behavior** (plan §S4 wrote "EOL truncation raises no error"): truncating replacement causes partial replacement (`3rx` changes only 2 characters when only 2 remain); changed to **reject the entire replacement with a "nothing to replace" message**, text and cursor unchanged — consistent with vim's error semantics.
2. **`dr{char}` state cleanup**: the operator-pending path that arms the `r` prefix returns `False` without cleaning op state; the arming site must explicitly drop `op`/`obj_scope`/`op_count` (`drx` → `d` is cancelled, `x` has no side effect; new tests cover it).
3. **`;`/`,` repeat**: `_resolve_find` gains a `record=False` parameter — repeats do not write back `last_find`, ensuring that in `fx , ;` the second `;` still follows `f`'s original direction (not mentioned in the plan; finalized during implementation).
4. **backward find span endpoint**: the operator + backward find half-open interval endpoint is `min(buf.col + 1, len(line))` — the cursor may rest on the EOL column (col == len), so clamping is required; the forward endpoint is `target[1] + 1` (including the target character).
5. **`t`/`T` operator simplification**: the span endpoints of `dt{c}`/`dT{c}` reuse find's till column directly (excluding the target character); vim's count>1 refinement was not done.
6. **text object EOL semantics**: cursor on the EOL column with the entire pair before the cursor → return `None` (cursor outside the block); the EOL-clamp path is covered by the cross-line block case `["(", "ab", ")x"]` (cursor (1,2)). During implementation, passing `len(line)` directly to the backward scan caused an IndexError, fixed with `min(c, len(line) - 1)`.
7. **`iw` count semantics**: `3diw` is implemented as "current word + swallowing separators and the following run" extension (`_word_span` count parameter), not vim's full semantics of "repeating the iw object 3 times (with whitespace attribution rules)"; logged as a documented simplification.
8. **Cross-line scan radius** (plan §S3 wrote "search radius limited to ±200 lines"): measured pair/tag scans have no performance problem at editor document scale; implemented as **unbounded scans** (`_unmatched_backward` / `_matching_forward` / `_matching_tag_close` / `_enclosing_tag`), no radius added.
9. **S1 leftover fix counted into S2**: S1's acceptance only ran `tests/test_vim_keymap.py`; the full run revealed `tests/test_app_textual.py` asserting the old field `pending` (S1 changed it to the structured `op` field); the fix was committed with S2 (`c6f2677`).

### Post-Merge-to-Master Branch Review Fixes (2026-09-29)

master (including screensaver etc.) was merged (merge `6ec0cad`, no conflicts); post-merge gates: pyright 0 diagnostics, pytest exit=0 (1437 collected). The code-review process (2 parallel verification agents, 2/2 confirmed) then found and fixed 3 issues, commit `0ad1fdb`:

1. **Unknown operator-followup key does not clear op (major)**: `_handle_operator_pending`'s `return False` path does not clean state, contradicting the docstring "``False`` drops it"; after `d z`, pressing `w` would falsely trigger `dw`, and `d x` would delete a character while `d` remains armed (pre-refactor code dropped the operator; a regression; existing tests only asserted text unchanged and masked it). Fix: call `_clear_pending()` before `return False`, and the key continues to fall through.
2. **Digits cannot be f/F/t/T/r arguments (major)**: the digit branch precedes prefix parsing, so `f3`/`r5` treated digits as count (`f0` worked only by accident of the bare-0 rule). Fix: added `_ARG_PREFIXES`; when these prefixes are armed, digit accumulation is skipped (the `g` prefix keeps `g{count}g` behavior); the counted form `2f3` is unaffected.
3. **`_quote_span` does not handle escapes (minor)**: `find`/`rfind` treated `\"` as a real quote. Fix: added `_quote_positions`, scanning character by character and skipping `\` escapes; when the cursor rests on an escaped quote, the outer pair is resolved.

Post-fix gates: pyright 0 diagnostics; `pytest tests/` all green (6 new tests); 20 architecture-guard cases passed.

### Smoke and Coverage (Supplemented 2026-09-29)

- **Resident smoke**: `python -m tools.smoke_test run` → **89/89 scenarios, 932/932 checks all pass (exit 0)**.
- **New keybinding pilot smoke** (one-off script, deleted after running): driving `r`/`f`/`t`/`cw`/`cit`/`3dd`/`;` inside the real app all behaved as expected; incidentally confirmed a pre-existing master quirk — the `e` motion lands on the separator column after the word rather than on the word's last character (`test_word_motions` pins it; not a regression of this branch).
- **Coverage gate** (CI's same command): `--cov=yate --cov-branch --cov-fail-under=75` → **total coverage 90.53%, passing**; this branch's core modules: `textobjects.py` 90%, `vim.py` 97%; remaining uncovered are defensive edges (empty-line guards, unclosed tag scan boundaries); 1 cursor-on-quote test added to pin the high-frequency path.

### e Motion Boundary Fix (2026-09-29, User Instruction)

**Problem** (a pre-existing master quirk, not a regression of this branch): vim's `e` should land on a word's last character; the old implementation used `word_end` (exclusive endpoint) to position directly, so normal mode landed on the separator column after the word / the virtual EOL column, and on wrap it landed on next-line col 0 rather than the word end.

**Fix**:
- `editor_core/textobjects.py` adds public pure functions `at_word_end(line, col)` (whether the cursor is on a run's last character) and `word_end_column(line, col)` (the column where the next `e` after col lands, or None), reusing `_class`'s word/punct/space three-way classification.
- The `e` branch of `vim.py` is rewritten: if the current line has no landing point, wrap downward line by line (empty lines naturally skipped); if nowhere in the whole document, stay put; landing points differ by mode — `select=False` (normal) lands on the inclusive position `nc`, `select=True` (visual/operator) lands on the exclusive position `nc+1`, keeping the half-open selection equivalent to vim's inclusive selection.
- `vim.py` imports remove the now-unused `word_end` (buffer.py's `move_*` still uses it internally; the function is retained).

**Deviation-from-plan record (1)**: the original analysis held that `de`/`cw`/`ve` were position-for-position equivalent and only the normal landing point changed; implementation reasoning found that when the cursor is exactly on a word's last character, `cw` would regress from "change only that character" (vim behavior; the old implementation was correct) to "change up to the next word end". New guard: the cw special case in `_apply_operator` switches to the motion `l` (changing only the cursor's single character) when `count is None` and `at_word_end` is true; counted `2cw` keeps going through `e` (consistent with the old implementation and vim's count semantics). Incidental benefit: `de`/`ce` on a word's last character are corrected from "delete/change too little" to vim's "extend to the next word end".

**Tests**: updated 2 old pinpoints (`test_word_motions`'s e → col 6; wrap test (1,0) → (1,1) plus an empty-line-skip variant); added 4 tests (word-last-character landing + no movement at doc end + starting from a separator + count, punct-class edges, `de` word-end extension, `cw` word-end single character).

**Measured gates**: pyright 0 diagnostics; pytest all green + coverage **90.62%** passing (in the first run alongside pyright, `test_edit_keeps_colors_instead_of_flashing` failed sporadically; both the solo run and the full re-run were green — judged concurrent interference, not a regression); smoke **89/89 scenarios, 932/932 checks exit 0**; 20 architecture-guard cases passed with the full run.

A follow-up re-review found 4 more same-nature motion deviations (`w`/`b` cross-line landing, `$` landing, `G`/`gg` first non-blank); the fix plan is documented separately: [`vim-keymap-review-motion-fixes-plan.md`](vim-keymap-review-motion-fixes-plan.md).

**That batch is complete** (2026-09-29): textobjects adds `first_non_blank` / `next_word_pos` / `prev_word_pos`
(including w's mid-word last-character landing), and vim.py gets five motion/operator landing-point corrections; measured gates: pyright 0 diagnostics,
pytest all green + coverage 90.62% flat, smoke 89/89. Execution records and the 2 deviations are in that plan's §V.

### PR35 AI Review Fixes (2026-09-29, User Instruction)

The Gitee AI teammate, in
[PR #35 review comments](https://gitee.com/jermaine/yate/pulls/35#note_51401700_conversation_191134324),
gave 1 blocking item + 3 improvement items. Per-item logging and disposition (with evidence) are in the review record
[`2026-09-29-pr35-vim-keymap.md`](../reviews/2026-09-29-pr35-vim-keymap.md);
this section records the fix implementation.

**Evidence conclusion (blocking item)**: the out-of-bounds path is unreachable via public behavior — the forward `find_char` return value is constrained by
`i < len(line)`, so `target[1] + 1 <= len(line)` always holds; `_word_span`'s end loops
are all bounded by `end < len(line)`. But `_delete_range`'s multi-line concatenation `lines[r1][:c1] + lines[r2][c2:]`
silently swallows text when `c2 > len` makes the slice empty, and the `+1` arithmetic at multiple call sites should not rely on discipline —
a single-point defensive clamp at `_apply_span`'s entry is warranted (the reviewer's suggested direction was correct; adopted).

**Fixes (3)**:

1. Clamp at `_apply_span` entry: when the `end` column exceeds `len(lines[er])`, clamp to line end
   (`ec == len` is legally retained — a half-open exclusive endpoint deleting to line end is existing semantics);
   the reviewer's suggested `min(ec, len+1)` was not adopted (`len+1` is meaningless for a half-open endpoint and reintroduces the out-of-range).
   Also corrected the docstring: the original "(inclusive)" did not match the actual half-open semantics, changed to "inclusive to *end* exclusive".
2. Extracted the `_clear_operator()` helper (triple reset of `op`/`obj_scope`/`op_count`),
   replacing 6 duplicated sites (the r-cancel branch, `_linewise_op`, `_resolve_gg`, `_resolve_find`,
   `_apply_operator`, `_apply_text_object`); `_clear_pending` reuses it.
3. `word_end_column` gains the keyword argument `from_start: bool = False` to explicitly express
   "scan from column 0"; the e-branch wrap call site changed from the negative sentinel `-1` to
   `word_end_column(buf.lines[r], 0, from_start=True)`, behavior unchanged.

**won't-fix (1 item)**: adding a `max_lines` cap to pair/tag scans — conflicts with deviation record #8
(unbounded scans are approved semantics; truncation would silently mis-pair deeply nested pairs); rationale logged in the review record.

**Measured gates**: pyright 0 diagnostics; pytest all green (targeted + full exit=0) + coverage
**90.61%** passing (down 0.01pp from the 90.62% baseline: the new clamp branch is unreachable via public behavior and therefore uncovered,
which is exactly the evidence conclusion itself); smoke **89/89 scenarios, 932/932 checks exit 0**; 20 architecture-guard cases passed with the full run.
Pure-defensive/pure-refactor changes; no new tests (out-of-bounds scenarios cannot be constructed via public behavior).
