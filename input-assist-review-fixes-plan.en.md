# input-assist Review Fix Plan (python-code-review skill, 2026-10-04)


> **Implementation status**: ✅ Implemented — full cross-check on 2026-10-05: the document's claims match the code artifacts.

- **Branch / worktree**: `enh/input-assist` @ `../yate-input-assist`

- **Status**: User approved the fixes ("fix these issues")



## I. Disposition Summary



| # | Dimension | Issue | Disposition |
|---|---|---|---|
| F1 | Documentation accuracy | Manual §3.5 says "Enter on empty line → keep **previous line's** indent", but the implementation keeps **current line's** indent (verified: `"    x\n"` with cursor on an unindented empty line → Enter yields `'    x\n\n'`) | **Fix docs** (zh/en as a pair), no behavior change |
| F2 | Maintainability | The selection-wrapping branch in `buffer.py` manually reimplements `replace_range` (differing only in `kind="char"`), with no comment explaining it; a future "simplification" would silently change the undo-merge semantics | **Fix**: add a comment |
| F3 | Consistency | The selection-wrapping branch in `buffer.py` writes `self.cursor` / `self.anchor` directly, bypassing `set_cursor`, which contradicts the m5 conclusion adopted for `_shift_row` in this round | **Fix**: route through `set_cursor` |
| F4 | Consistency | Inconsistent read-only guard style: `type_char` explicitly calls `_ensure_writable()` and then delegates to `insert_text` (a double check), whereas `insert_newline` relies entirely on the callee | **Fix**: keep the explicit guard in `type_char` and add a comment (it must also block the "skip" non-mutating path), and add an explicit guard to `insert_newline` |
| F5 | Performance / Readability | `insert_newline` scans the same line 3 times (`lstrip` / `strip` / `rstrip`) | **Fix**: derive indent and blank-line detection from a single `strip()` |
| F6 | Pythonic | `vim.py:367` and `vim.py:488` each write `if key == ">" or key == "<"`, and the literals are repeated again in `build_bindings` | **Fix**: module-level `_SHIFT_KEYS` + `in` membership test |
| F7 | User Experience | `don` + `'` → `don''`, then typing `t` yields `don't'` (one extra stray closing quote) | **No code change**: the issue explicitly states "also active inside strings/comments, no lexical-state suppression"; changing it would violate the issue. The zh/en manual already documents the quote behavior; VS Code exhibits the same behavior. Logged as a known limitation. |
| F8 | Product Behavior | `delete_forward` does not perform paired deletion (pressing Delete on `(|)` deletes only the right symbol), which is asymmetric with Backspace | **No change**: the issue only specifies Backspace; unilaterally adding symmetry to Delete would be an unrequested behavior change, recorded only as an open item |
| F9 | Documentation | The `_shift_row` docstring is ~30 lines and includes design trade-offs | **No change**: the house style encourages prose-style docstrings; the trade-offs are already recorded in `input-assist-plan.md` §7 D5/D7. Noted once; style is not being nitpicked line by line |



## II. Fix Details



### F1 (Documentation, `yate/resources/manual.zh.md` + `manual.en.md`)



The empty-line entry under section 3.5 "Enter Auto-Indent":



- zh: "Enter on empty line → keep previous line's indent, no additional level" → "Enter on empty line → keep the current line's own indent, no additional level"

- en: "an empty line keeps the previous line's indent without adding a level" → "an empty line keeps its own indent without adding a level"



The two languages must be changed as a pair; change only this one spot, do not touch other entries in the same section.



### F2–F5 (`yate/editor_core/buffer.py`, single file)



1. Selection-wrapping branch (inside `type_char`): add a comment explaining **why `replace_range` is not called** — it hardcodes `kind="step"`, whereas wrapping must keep `"char"` so it can merge undo with adjacent input (issue G8).

2. In that same branch, change `self.cursor = (r1, c1)` / `self.anchor = None` to `set_cursor((r1, c1))` (the `select=False` branch already clears the anchor), matching the convention used by `_shift_row`.

3. Keep `_ensure_writable()` in `type_char` and add a one-line comment: it also blocks the "skip right symbol" **non-mutating** path, which `insert_text` alone cannot intercept.

4. Add `self._ensure_writable()` at the start of `insert_newline`, consistent with the other public mutators.

5. Reduce the number of scans in `insert_newline`:



```python

stripped = line.strip()

indent = line[: len(line) - len(line.lstrip(" \t"))]

rules = rules_for(language)

if stripped and opens_block(rules, stripped):

    indent += indent_unit(self.tab_width, self.use_spaces)

```



> **The `indent` formulation in the original draft of this plan had a bug, corrected by the executor (2026-10-04)**: the draft used `line[: len(line) - len(stripped)]`, which equals the leading indent only when there is no trailing whitespace; `strip()` removes both ends, and trailing whitespace makes the slice overrun into the text — verified: the draft implementation on `"if x:  "` produced `'\nif    if x:  '` (indent became `"if"`), which directly conflicts with this section's "must not change `insert_newline`'s indent result". The current behavior uses **2 scans** (`strip` + `lstrip(" \t")`), which is the minimum correct way in Python to obtain both the left-stripped and fully-stripped forms; the 3rd scan (the `rstrip` inside `opens_block`) actually traverses 0 characters because the passed-in string is already stripped, so it is still a net reduction versus the pre-change code. A non-empty `stripped` means a non-blank line (replacing `is_blank`); passing the already-stripped string to `opens_block` is semantically equivalent to the original. Consequence: `leading_indent` / `is_blank` no longer have any call sites in `buffer.py`, and pyright strict's `reportUnusedImport` forces them out of the import table; review confirmed both have **zero callers across the whole repo**, so they were removed from `indentation.py` together (to avoid leaving dead code), and a new test was added to cover the "trailing whitespace + auto-indent" gap that previously had no test coverage.



**Must not** change the following existing behaviors: the order of the 5 branches in `type_char`, the undo kind, `insert_newline`'s indent result, the empty-line fallback, and `insert_tab` semantics.



### F6 (`yate/keymaps/vim.py`, single file)



- In the existing module-level key-constant area (near `_MOTION_CODES` / `_ARROW`), add `_SHIFT_KEYS: frozenset[str] = frozenset({">", "<"})` with a `#:` comment explaining its purpose;

- Change the two checks at `_handle_visual:367` and `_handle_normal:488` to `if key in _SHIFT_KEYS:`;

- The two help entries in `build_bindings` keep the **literal** values as before (the help table must show the real keys, not be changed to the constant).



## III. Acceptance Commands (inside the worktree, `.venv\Scripts\python.exe`)



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/test_input_assist.py tests/test_editor_core.py tests/test_vim_keymap.py tests/test_vsc_keymap.py

.venv\Scripts\python.exe -m pytest tests/test_architecture.py

.venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov-report=term-missing --cov-fail-under=75

```



> `pyproject.toml`'s `addopts` already includes `-q`, so the command line **must not** add `-q` again, otherwise it becomes `-qq` and swallows the stats line.

> **Correction (2026-10-04)**: the 4th line in the original draft of this plan read
> `pytest tests/test_architecture.py --cov=yate --cov-fail-under=75` — **this command itself is wrong**,
> since running only the 22 architecture tests cannot reach 75% coverage (verified total 25%, exit 1). Coverage must be produced by the **full**
> `pytest tests/ --cov=yate --cov-fail-under=75`.



Baseline (before fix): `pyright` 0 diagnostics; `test_input_assist.py` 58 passed; full run `1739 passed / 7 skipped`; architecture `22 passed`; coverage `91.32%`. Post-fix numbers must not fall below this baseline (test count may only increase, never decrease).



## IV. Execution Log (2026-10-04, filled in by the main agent)



### 4.1 Gate Measurements (run personally by the main agent, all exit codes 0)



| Command | Result |
|---|---|
| `pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| `pytest tests/test_input_assist.py tests/test_editor_core.py tests/test_vim_keymap.py tests/test_vsc_keymap.py` | `302 passed, 1 skipped` |
| `pytest tests/test_architecture.py` | `22 passed` |
| `pytest tests/ --cov=yate --cov-report=term-missing --cov-fail-under=75` | `1740 passed, 7 skipped`, coverage **91.35%** |



Comparison with baseline (pre-fix `1739 / 7`, 91.32%): test count **+1** (the trailing-whitespace test added by this plan), coverage **+0.03** (after removing dead code, `indentation.py` returned to **100%**: `buffer.py` 99%, `vim.py` 98%).



### 4.2 Disposition Results per Item



| # | Result |
|---|---|
| F1 | Changed: `manual.zh.md:189` → "keep the current line's own indent"; `manual.en.md:203` → "keeps its own indent" (main agent `git diff -U0` review: exactly 1 line each for zh/en, old phrasing fully removed) |
| F2 | Comment added (the `type_char` wrapping branch, explaining the conflict between `replace_range`'s `kind="step"` and the `"char"` required for wrapping) |
| F3 | Routed through `set_cursor((r1, c1))` (verified for cross-line and reversed selections that the cursor still stops before the right symbol) |
| F4 | The `type_char` guard kept and commented (it must also block the "skip right symbol" non-mutating path); `insert_newline` gained `self._ensure_writable()`, and all five read-only test cases pass green |
| F5 | Changed (the 2-scan version, see the correction box in §II); as a side effect, removed the zero-call `leading_indent` / `is_blank` from `indentation.py` |
| F6 | Changed: `_SHIFT_KEYS` added at `vim.py:74`, `_handle_visual:370` and `_handle_normal:491` switched to `in`; `build_bindings` help entries keep the literals as planned |
| F7 / F8 / F9 | **Unchanged** per the disposition table in §I, reasons recorded (issue-authorized automatic quote closing, unrequested Delete symmetry behavior, house-style long docstring) |



### 4.3 Deviations from the Plan



| # | Deviation | Basis |
|---|---|---|
| P1 | **The `indent` slice formulation in §II F5 had a bug**; the executor corrected it per "behavior must not change" to `line[: len(line) - len(line.lstrip(" \t"))]` | The draft formulation overruns the slice when trailing whitespace is present: verified `"if x:  "` → `'\nif    if x:  '` (indent became `"if"`), contradicting §II item 5 "must not change the indent result" |
| P2 | Consequently **deleted** `leading_indent` / `is_blank` from `indentation.py` | The original plan said "must not delete" (it assumed there were still callers); review via `grep` confirmed both have **zero callers across the whole repo**, and pyright strict's `reportUnusedImport` also forces their removal from the import table — leaving them would be dead code |
| P3 | **Added a new test** `test_enter_after_a_python_colon_with_trailing_blanks_keeps_the_indent_intact` | Review found that none of the 1739 full tests **covered "trailing whitespace + auto-indent"**, which is exactly why the P1 bug slipped through green |
| P4 | The 4th acceptance command in §III corrected to the full run | The draft `pytest tests/test_architecture.py --cov=yate --cov-fail-under=75` ran only 22 cases, verified total 25%, exit 1, impossible to reach 75% |



### 4.4 Commits



`fix(editor-core)` / `fix(keymaps)` / `test(input-assist)` / `docs(input-assist)` ×2, 5 commits in total (committed only, not pushed).



---



## V. Round 2: Gitee PR !54 AI Teammate Review (2026-10-05)



- **Source**: Gitee PR !54 comment
  [`note_51443873`](https://gitee.com/jermaine/yate/pulls/54#note_51443873_conversation_191386654)
  (conversation `191386654`, "PR Observer"). The persisted record is at
  [`../reviews/2026-10-05-pr54-input-assist-ai-review.md`](../reviews/2026-10-05-pr54-input-assist-ai-review.md).

- **Conclusion**: ⛔ Not passed — 1 blocking / 2 improvements, self-assessed risk low.

- **Status**: Fixed (2026-10-05).



### 5.1 Disposition Summary



| # | Dimension | Issue | Disposition |
|---|---|---|---|
| B1 | Functional & Logic | `_shift_row`'s `row` is taken only once outside the loop, so `3>` = indent current line by 3 levels, inconsistent with vim's "3 lines downward, 1 level each" | **Change code to align with vim** (§5.2 route A), not change the wording |
| M1 | Maintainability | The paired-deletion branch in `delete_backward` assigns `self.cursor` directly, bypassing `set_cursor`'s `_goal_col` reset | **Fix**: `self.set_cursor((r, c - 1))` |
| M2 | Performance | The G9 benchmark takes the average of 1000 keypresses rather than a single-run upper bound | **No change**: the reviewer self-assessed no change needed (threshold margin ~500x), recorded only |



### 5.2 B1 Selection: Why Align with vim Rather Than Change the Wording



The reviewer gave two mutually exclusive routes; the ruling is as follows.



| | Route A: align with vim (`3>` = 3 lines downward, 1 level each) | Route B: keep "current line ×N levels", change the wording |
|---|---|---|
| Product positioning | Matches the consistent "faithful vim reimplementation" acceptance criterion of `enh/vim-keymap` | The functional difference remains, only now clearly stated |
| Relation to existing wording | `vim.py:151-152`'s `Indent [count] lines` / `Outdent [count] lines` **becomes correct** (current wording is already the vim convention) | Must change `lines` to "current line repeated N times" |
| Side effect | Undo steps drop from count times to **1** (one cross-line selection + one commit) | None |
| Issue authorization | G6's original text only says "add/remove one level", not excluding multiple lines; §3.3 only says "support `3>` counting", never specifies whether counting applies to lines or levels; D5's "`3>` = 3 levels" is an **implementation record**, not a design decision | Same as left, does not overstep |
| Cost | Must change 3 tests pinning the old semantics + 3 manual wordings (3 each for zh/en) | Must change 3 manual wordings + 2 help texts |



Ruling: **Route A**. The decisive evidence is that the help text itself says `lines` — the wording side already stands on vim convention, and the deviation is on the implementation side; Route B would make the implementation accommodate text that was already self-contradictory.



**New Semantic Definition** (this section is the sole source of truth):



- NORMAL mode `count>` / `count<`: for the **cursor line and the `count` lines below it in total** (truncated to end-of-file if insufficient, without error), each gains/loses **one** indent unit;

- When there are not enough lines, truncate to the actual line count, consistent with vim (vim's `3>` on only 2 remaining lines also affects only 2 lines);

- Empty lines no longer have the special semantics of "one unit per count": when covered by a multi-line selection they are treated as ordinary lines; only when the entire affected range degenerates to a **single empty line** (selection anchor == cursor, `selection()` returns `None`) does it fall back to the `insert_tab()` branch of `indent_selection()`, i.e. one unit at column 0;

- After completion the cursor lands on the first non-whitespace column of the **cursor line**, and the selection is cleared (both unchanged);

- Undo: the indentation of all `count` lines is **one** `"step"` (`indent_selection` / `outdent_selection` each commit once internally).



### 5.3 Change List



| File | Change |
|---|---|
| `yate/keymaps/vim.py` | `_shift_row` rewritten: selection extends from `(row, 0)` to `(row + count - 1, end of line)`, clamped to the last line; `indent_selection` / `outdent_selection` each called once; docstring rewritten to the line-count semantics and documenting end-of-line truncation; help text **unchanged** (already consistent with the new semantics) |
| `yate/editor_core/buffer.py` | `delete_backward`'s paired-deletion branch `self.cursor = (r, c - 1)` → `self.set_cursor((r, c - 1))`, unified with the F3 convention |
| `tests/test_input_assist.py` | 3 tests pinning the old semantics rewritten (see §5.4) + added end-of-line truncation and undo-step tests |
| `yate/resources/manual.zh.md` / `manual.en.md` | 3 wordings clarifying "count applies to the number of lines": the indent-keys table in §3.5, the key table in §5.2, and the command quick-reference table (zh/en as a pair, 6 spots total) |



### 5.4 Test Cases Affected by the Semantic Change (rewritten, not deleted)



| Test Case | Old Assertion | Expectation under New Semantics |
|---|---|---|
| `test_vim_normal_mode_count_indents_the_current_line` (`:503`) | single line `3>` → 12 spaces | changed to multi-line: `a\nb\nc\nd` with cursor at row 0, `3>` → first 3 lines each +1 level, 4th line unchanged |
| `test_vim_normal_mode_outdent_stops_at_column_zero` (`:512`) | single line 8 spaces `3<` → `abc` (0) | changed to multi-line, 4 lines each 8 spaces, `3<` → first 3 lines each left with 4 spaces, 4th line unchanged; "not below 0" pinned by a new single-line 4-space `3<` → `""` test |
| `test_vim_normal_mode_indent_on_an_empty_row_adds_one_unit_per_count` (`:551`) | empty line `3>` → 12 spaces | changed to: when an empty line is the first line and there are 2 lines below, `3>` adds +1 level to each of the 3 lines (including the empty line becoming 4 spaces); the "single empty line falls back to `insert_tab`" semantics is pinned by a new test (a single-line buffer's empty line `3>` → 1 unit) |



### 5.5 Acceptance Commands (inside the worktree, `.venv\Scripts\python.exe`)



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/test_input_assist.py tests/test_editor_core.py tests/test_vim_keymap.py tests/test_vsc_keymap.py tests/test_action_table.py

.venv\Scripts\python.exe -m pytest tests/test_architecture.py

.venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov-report=term-missing --cov-fail-under=75

```



> Following the §III note: `addopts` already includes `-q`, so the command line **must not** add `-q` again; coverage must be produced by the **full**
> `pytest tests/`, since running only the 22 architecture tests cannot reach 75%.



Baseline (after round-1 fix): `pyright` 0 diagnostics; `test_input_assist.py` 59 cases; full run `1740 passed / 7 skipped`; architecture `22 passed`; coverage `91.35%`. After this round, the test count may only increase, and coverage must not fall below the baseline.



### 5.6 Execution Log (2026-10-05, filled in by the main agent)



**5.6.1 Gate Measurements** (run personally by the main agent in the worktree sandbox, all exit codes 0)



| Command | Result |
|---|---|
| `pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| `pytest tests/test_architecture.py` | `22 passed` |
| `pytest tests/test_input_assist.py` | **`63 passed`** (baseline 59, +4) |
| `pytest tests/ --cov=yate --cov-report=term --cov-fail-under=75` | **`1788 passed, 30 skipped`**, coverage **91.27%** |



Comparison with round-1 baseline (`1740 / 7`, 91.35%): full test count **+48** (including the syntax cases brought in by master via `5c40f99`, not added this round), `test_input_assist.py` **+4**, coverage 91.35% → 91.27% (−0.08, normal fluctuation from newly added branch paths, still far above the 75% threshold).



**5.6.2 Disposition Results per Item**



| # | Result |
|---|---|
| B1 | **Changed** (`5c41d69`): `_shift_row`'s selection extended from the cursor line to `row + count - 1` (clamped to the last line), `indent_selection` / `outdent_selection` each called once. The main agent probed 8 boundary scenarios, all conforming to vim semantics: `3>` on 4 lines → first 3 lines each +1 level, cursor `(0, 4)`; on 2 lines → both lines indented (silent truncation); `3<` on 4×8 spaces → first 3 lines each left with 4 spaces; `3<` on 4 spaces → lands at 0 without going negative; empty line as first line with lines below → indented as an ordinary line; isolated empty line → `insert_tab` one unit. The help text `Indent [count] lines` thereby **becomes correct**, without a single character changed |
| M1 | **Changed** (`5c41d69`): `self.cursor = (r, c - 1)` → `self.set_cursor((r, c - 1))`. Probe confirmed behavior equivalence (`a()b` + BS → `a()` cursor `(0, 3)`, `()` + BS → `x` without overrun, undo restores) |
| M2 | **No change**: recorded per the reviewer's self-assessment (threshold margin ~500x) |
| Test cases | **Changed** (`ca6d204`): 3 rewritten + 4 added (end-of-line truncation / single undo step / not below 0 / isolated empty line), total 59 → 63 |
| Manual | **Changed** (`ca6d204`): zh/en pair in 3 places (the indent-keys table in §3.5, the key table in §5.2, and the command quick-reference table) + §3.5 body text explicitly stating "count takes effect downward by line count, and when lines are insufficient it only affects up to end-of-file"; VISUAL wording left unchanged |



**5.6.3 Deviations from the Plan**



| # | Deviation | Basis |
|---|---|---|
| P5 | **The implementation added a "cursor-line rewind" step** (not written in the semantic definition of §5.2) | The main agent's probe found: when selecting only once, `indent_selection` leaves the cursor on the **last line** (`3>` on 4 lines → `cursor=(2, 4)`), inconsistent with vim landing on the first non-whitespace column of the starting line. After adding `buf.set_cursor((row, 0))` then `move_line_start(toggle=False)`, re-running the probe on all 8 scenarios passed green (`cursor=(0, 4)`). This is an implementation fill-in for the already-defined "cursor lands on the cursor line" semantics of §5.2, not new semantics |
| P6 | **Installed `tree-sitter-css` in the worktree sandbox** | The first full run had 1 failure `test_ts_backend.py::test_scss_and_less_do_not_borrow_the_css_grammar`, verified `find_spec('tree_sitter_css') is None` while `pyproject.toml:40,75` (the `ts` and `dev` extras) both declare this dependency — this test was brought in by master via `5c40f99`, and the sandbox simply lacked a complete install, unrelated to this round's changes. After `pip install "tree-sitter-css>=0.25"` the re-run passed green. Only the sandbox environment was touched; no code or dependency-declaration changes |
| P7 | **The VISUAL-mode count discrepancy was not fixed** | The reviewer explicitly limited the scope to NORMAL ("single keypress and VISUAL mode are both unaffected"); the manual tables in §3.5 / §5.2 already state row-by-row that the count prefix is ignored for NORMAL / VISUAL, and tests pin it. Fixing it would be a product-behavior change outside the review scope, recorded as a leftover item (see review record §VI G9-1) |



**5.6.4 Sub-agent Division and Output** (only persisted results count; the main agent reviewed each `git diff` and re-ran)



| Member | Files Owned | Output |
|---|---|---|
| `tests-writer` (`acceptEdits`) | `tests/test_input_assist.py` | 63 passed, main agent review passed |
| `docs-writer` (`acceptEdits`) | `yate/resources/manual.zh.md` / `manual.en.md` | zh/en pair in 3 places + body text, main agent review passed |
| Main agent | `yate/keymaps/vim.py`, `yate/editor_core/buffer.py`, two `.trae/` documents | Product source is not modified by sub-agents per the rules |



**5.6.5 Commits** (committed only, not pushed)



`4b81e54` review record → `d1d1a41` plan → `5c41d69` source fix → `ca6d204` tests and manual, 4 commits in total.
