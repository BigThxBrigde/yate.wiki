# Vim Motion Boundary Deviation Fix Plan (w/b/$/G, follow-up to review-vim-keymap)



> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: documentation self-description matches code artifacts.

> (Found during re-review after the "boundary fix".) This file is the independent plan for this review/fix batch.



## I. Goals and Non-Goals



**Goal**: Fix the 4 pre-existing motion deviations found during re-review (all are L0 buffer primitive behaviors; the vim keymap is just the caller):



1. `w` crossing lines lands on next line col 0 → vim lands on the **first non-blank character** of the next line;

2. `b` crossing lines lands on the previous line's virtual end-of-line column → vim lands on the **last word-start** of the previous line;

3. `$` lands on virtual EOL column `len` → vim normal lands on the **last character** `len-1` (operator/visual keep the virtual column; `d$`/`c$` unchanged);

4. `G`/`gg` land on target line col 0 → vim normal lands on the **first non-blank character** (operator/visual keep col 0 and their existing `min(1,len)` correction).



Collateral defect (discovered during implementation reasoning, must be fixed together): when the `dw`/`db`/`yw`/`cw` cursor is on the last/first word in a line, the cross-line wrap of w/b makes the half-open selection **delete across lines including the newline**; vim's exclusive rule is to **stop at the line boundary** (`dw` on an end-of-line word = `d$` semantics, does not consume the newline). The cross-line `w`/`b` in visual mode is vim behavior, kept unchanged.



**Non-goals**: linewise semantics of `d{count}G` (currently charwise, kept); registers/`.`/`>>`/`%` etc. already registered as non-goals; `e` fix (already completed `df5a179`).



## II. Alternatives and Rejection Rationale



- **Modify L0 buffer primitives** (`move_right(word=True)` etc. to do cross-line scanning): rejected — the vsc keymap and other editor paths share these primitives; vim-specific word-movement semantics would leak into the general layer, with an uncontrollable blast radius.

- **Inline everything in vim.py if-chain**: rejected — cross-line scanning is pure-function logic, same as the `e` fix; placing it in textobjects.py (the "home of vim-style motions") makes it testable and reusable.



## III. Step-by-Step Implementation



### S1 textobjects.py: cross-line word-start scan helper



Add two pure functions (reuse the existing `_is_word` semantics via the buffer's `next_word_start` / `prev_word_start` — note the import direction: textobjects and buffer are both L0, so textobjects may import buffer):



- `next_word_pos(lines, row, col) -> Pos | None`: in-line `next_word_start`; if none in line → go down line by line, empty line (len==0) stops at (r, 0) (vim treats empty lines as stop points), skip only whitespace lines, content lines land on first non-blank; reaching the bottom with no landing returns None.

- `prev_word_pos(lines, row, col) -> Pos | None`: in-line `prev_word_start` (must be < col); if none in line → go up line by line, empty line stops at (r, 0), skip only whitespace lines, content lines land on the **last word-start** (reverse-derive from the first non-blank at line end via `prev_word_start(line, non-blank-col+1)`); reaching the top with no landing returns None.



Acceptance: `pytest tests/test_textobjects.py -q` new unit tests all green.



### S2 vim.py: motion branches + operator special cases



- The `w`/`b` branches of `_motion` use `next_word_pos` / `prev_word_pos`: no landing → stay in place; landing is a word-start (including trailing position), normal and select share the same column (the half-open selection `[start, word-start)` is exactly vim `dw` semantics), no ±1 needed.

- `_apply_operator` adds a line-boundary special case (same pattern as the cw special-case):

  - `code == "w"` and the current line has no next word-start from the cursor within the line → `code = "$"` (`dw`/`cw`/`yw` stop at end-of-line, do not consume the newline);

  - `code == "b"` and the current line has no previous word-start within the line → `code = "0"` (`db`/`cb` stop at line start).

- `$` branch: `select=True` keeps `move_line_end` (virtual column); normal changes to land on `(r, max(0, len-1))`. Existing wrap tests confirmed compatible (after `$` lands on `len-1`, `e` still correctly wraps to (1,1)).

- `G` branch count landing, `_resolve_gg`: normal lands on the target line's first non-blank (reuse a small helper or inline `next((i for i,ch in enumerate(line) if not ch.isspace()), 0)`); `select=True` keeps col 0 (visual selects to line start, operator `min(1,len)` correction unchanged).



Files changed: `yate/keymaps/vim.py`, `yate/editor_core/textobjects.py`, `tests/test_textobjects.py`, `tests/test_vim_keymap.py` (new: w/b cross-line landing, empty-line stop points, dw/db end-of-line special cases, `$` normal landing, G/gg first non-blank; update pinned assertions if conflicts).



### S3 Gate + Wrap-up



- `python -m pyright yate/ tests/ tools/` (0 diagnostics);

- `python -m pytest tests --cov=yate --cov-branch --cov-fail-under=75 -q` (all green, coverage does not regress);

- `python -m tools.smoke_test run` (89/89);

- Backfill the plan document (this file + vim-keymap-review-plan.md addendum) → commit in separate batches per git-commit-message.



## IV. Risks and Rollback



- `$` landing change may trigger other test pinnings: when implementing, run the full test suite first to locate, verify semantics at each site before changing assertions; do not silently change assertions.

- The `dw`/`db` special cases only affect the operator path; visual `w`/`b` cross-line behavior is kept — if tests reveal different visual expectations, record the deviation based on vim's actual behavior.

- Rollback: a single revert of the fix commit suffices; no data migration.



## V. Execution Log (backfilled 2026-09-29)



**S1 textobjects.py**: Added 3 pure functions (plan wrote 2; the extra `first_non_blank` serves G/gg landing, split into its own function for easy unit testing): `first_non_blank` / `next_word_pos` / `prev_word_pos`.



Deviation record 1 — intermediate landing of `w` at the last character within a line: the plan text said "no next word-start in line → go down line by line", but after implementation, targeted tests (single-line `w` expected columns for "aaa"/"abc") exposed vim's real behavior as **first landing on the last character of the current line, crossing lines only on the next keypress**. `next_word_pos` added the intermediate landing `col < len(row)-1 → (row, len(row)-1)`, noted in the docstring. Relatedly, `prev_word_pos` confirmed that `b` has **no** intermediate landing (crosses lines directly), and col 0 counts as a landing only when it is truly a word-start (the sentinel 0 of `prev_word_start` must be distinguished).



Deviation record 2 — the predicate for the `dw` line-boundary special case: the plan text was "current line has no next word-start from cursor within the line → `code = "$"`". The initial implementation mistakenly used the landing row of `next_word_pos` (`pos[0] != start[0]`) as the criterion, which `test_delete_word_stops_at_the_line_end` failed to expose: under the intermediate-landing semantics, (0,3) lands on (0,4) (within the line), so the landing row no longer equals whether raw `w` crosses lines. Corrected to the direct predicate `not start[1] < next_word_start(row, start[1]) < len(row)` (added import `buffer.next_word_start`), consistent with the plan text's semantics, only the judgment means was corrected. The `db` special case keeps the `prev_word_pos` landing-row criterion (b has no intermediate landing, rows are equivalent). The cw last-char case is covered by the `$` rewrite, equivalent to the original `l` special-case result (`test_cw_on_the_last_char_changes_only_that_char` verified passing).



**S2 vim.py**: The `w`/`b` branches of `_motion` use `next_word_pos`/`prev_word_pos` (no landing → stay in place); `$` normal lands on `(r, max(0, len-1))`, select keeps the `move_line_end` virtual column; `G` normal lands on `first_non_blank`, select without count lands on virtual column / with count lands on col 0; `_resolve_gg` normal path lands on `first_non_blank`; operator w/b line-boundary special cases as above.



**Tests**: `tests/test_textobjects.py` +3 (first_non_blank, next_word_pos landing chain 8 assertions, prev_word_pos 4 assertions); `tests/test_vim_keymap.py` added 6 (w wrap intermediate landing, w empty-line stop, b wrap, dw end-of-line not consuming newline, db line-start no move, G first non-blank), `$` assertions changed to (0,2)/(1,1), `G` pinned assertion corrected to (2,0), 3 old pinnings updated per the new landing chain ((0,2) / (0,1) / col==2).



**Gate measurements** (all exit code 0):



| Gate | Result |
|---|---|
| `pyright yate/ tests/ tools/` | 0 errors, 0 warnings |
| `pytest tests --cov -q --cov-fail-under=75` | all green; coverage **90.62%** (flat vs baseline, no regression) |
| `tools.smoke_test run` | **89/89** scenarios, **932/932** checks |
| Architecture tests (included in full pytest) | 20 cases passed |



Rollback path: single revert of the fix commit (not triggered).
