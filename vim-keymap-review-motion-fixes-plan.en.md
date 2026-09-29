# Fix plan for vim motion boundary deviations (w/b/$/G, review-vim-keymap follow-up)

> Source review: [`vim-keymap-review-plan.md`](vim-keymap-review-plan.md) (findings from the re-check
> following §3 "e motion boundary fixes"). This file is a standalone plan for that review's fix batch.

## 1. Goals and non-goals

**Goals**: fix the 4 pre-existing motion deviations on master found by the re-check (all are L0 buffer primitive behavior; the vim keymap is merely a caller):

1. `w` crossing lines lands on col 0 of the next line → vim lands on the **first non-blank character** of the next line;
2. `b` crossing lines lands on the virtual end-of-line column of the previous line → vim lands on the **start of the last word** of the previous line;
3. `$` lands on the virtual EOL column `len` → vim normal lands on the **last character** `len-1` (operator/visual keep the virtual column; `d$`/`c$` unchanged);
4. `G`/`gg` lands on col 0 of the target line → vim normal lands on the **first non-blank character** (operator/visual keep col 0 and their existing `min(1,len)` correction).

Collateral defect (found during implementation reasoning, must be fixed together): for `dw`/`db`/`yw`/`cw`, when the cursor is on the last/first word within a line, the w/b cross-line wrap makes the half-open selection **delete across lines including the newline**; vim's exclusive rule is to **stop at the line boundary** (`dw` on an end-of-line word = `d$` semantics, not swallowing the newline). Visual-mode `w`/`b` crossing lines is vim behavior and stays unchanged.

**Non-goals**: the linewise semantics of d{count}G (currently charwise, kept as is); registers/`.`/`>>`/`%` and other registered non-goals; the `e` fix (already completed in `df5a179`).

## 2. Alternatives and rejection reasons

- **Modify the L0 buffer primitives** (cross-line scanning in `move_right(word=True)` etc.): rejected — the vsc keymap and other editor paths share these primitives; leaking vim-specific word-motion semantics into the common layer makes the blast radius uncontrollable.
- **Put everything inline in vim.py's if chain**: rejected — cross-line scanning is pure-function logic, same kind as the `e` fix; placing it in textobjects.py (the home of "vim-style motions") makes it testable and reusable.

## 3. Step-by-step implementation

### S1 textobjects.py: cross-line word-start scanning helpers

Add two pure functions (reusing the existing `_is_word` semantics via the buffer's `next_word_start` / `prev_word_start` — note the import direction: textobjects and buffer are both L0, and textobjects may import buffer):

- `next_word_pos(lines, row, col) -> Pos | None`: within-line `next_word_start`; none within the line → walk down line by line; empty lines (len==0) stop at (r, 0) (vim treats empty lines as stop points), whitespace-only lines are skipped, lines with content land on the first non-blank; if no landing point exists at the bottom, return None.
- `prev_word_pos(lines, row, col) -> Pos | None`: within-line `prev_word_start` (must be < col); none within the line → walk up line by line; empty lines stop at (r, 0), whitespace-only lines are skipped, lines with content land on the **start of the last word** (back-derive `prev_word_start(line, non-blank col + 1)` from the first non-blank at the end of the line); if no landing point exists at the top, return None.

Acceptance: the new unit tests in `pytest tests/test_textobjects.py -q` all green.

### S2 vim.py: motion branches + operator special cases

- `_motion`'s `w`/`b` branches switch to `next_word_pos` / `prev_word_pos`: no landing point → stay in place; the landing point is a word start (including the tail position), normal and select share the same column (the half-open selection `[start, word start)` is exactly vim's `dw` semantics), no ±1 needed.
- `_apply_operator` gains line-boundary special cases (same pattern as the cw special case):
  - `code == "w"` and no next word start within the current line from the cursor → `code = "$"` (`dw`/`cw`/`yw` stop at end of line, not swallowing the newline);
  - `code == "b"` and no previous word start within the current line → `code = "0"` (`db`/`cb` stop at start of line).
- `$` branch: `select=True` keeps `move_line_end` (virtual column); normal changes to land at `(r, max(0, len-1))`. Existing wrap tests verified compatible (after `$` lands at `len-1`, `e` still wraps correctly to (1,1)).
- `G` branch count landing and `_resolve_gg`: normal lands on the first non-blank of the target line (reuse a small helper or inline `next((i for i,ch in enumerate(line) if not ch.isspace()), 0)`); `select=True` keeps col 0 (visual selects to line start, the operator `min(1,len)` correction unchanged).

Changed files: `yate/keymaps/vim.py`, `yate/editor_core/textobjects.py`, `tests/test_textobjects.py`, `tests/test_vim_keymap.py` (new: w/b cross-line landing points, empty-line stops, dw/db end-of-line special cases, $ normal landing, G/gg first non-blank; update pinning tests where they conflict).

### S3 Gates + wrap-up

- `python -m pyright yate/ tests/ tools/` (0 diagnostics);
- `python -m pytest tests --cov=yate --cov-branch --cov-fail-under=75 -q` (all green, coverage does not regress);
- `python -m tools.smoke_test run` (89/89);
- Backfill the plan documents (this file + an addendum in vim-keymap-review-plan.md) → commit in separate commits per git-commit-message.

## 4. Risks and rollback

- The `$` landing-point change may trigger other tests' pinning: when implementing, run the full test suite first to locate them, verify the semantics at each spot before changing assertions; silently changing assertions is forbidden.
- The `dw`/`db` special cases only affect the operator path; visual `w`/`b` cross-line behavior is kept — if tests reveal different visual expectations, record the deviation against vim's actual behavior.
- Rollback: a single revert of the fix commit suffices; no data migration.

## 5. Execution record (backfilled 2026-09-29)

**S1 textobjects.py**: added 3 pure functions (the plan wrote 2; the extra `first_non_blank` serves the G/gg
landing point and stands alone for easier unit testing): `first_non_blank` / `next_word_pos` / `prev_word_pos`.

Deviation record 1 — `w`'s intermediate landing on the last in-line character: the plan's original text said
"no next word start within the line → walk down line by line"; after implementation, targeted tests
(the expected `w` column on single-line "aaa"/"abc") exposed vim's real behavior: **land on the current
line's last character first, and only cross lines on the next keypress**. `next_word_pos` gained the
intermediate landing point `col < len(row)-1 → (row, len(row)-1)`, noted in the docstring. Along the way,
`prev_word_pos` confirmed that b has **no** intermediate landing point (it crosses lines directly),
and col 0 only counts as a landing point when it is truly a word start (the sentinel 0 of
`prev_word_start` must be distinguished).

Deviation record 2 — the `dw` line-boundary special-case predicate: the plan's original text reads
"no next word start within the current line from the cursor → `code = "$"`"; the initial implementation
mistakenly used the `next_word_pos` landing row (`pos[0] != start[0]`) as the criterion, exposed by
`test_delete_word_stops_at_the_line_end` failing: under intermediate-landing semantics (0,3) lands at
(0,4) (within the line), so the landing row no longer equates to whether raw w crosses lines. Corrected
to the direct predicate
`not start[1] < next_word_start(row, start[1]) < len(row)` (newly imported
`buffer.next_word_start`), matching the plan's original semantics — only the means of determination was
fixed. The `db` special case keeps the `prev_word_pos` landing-row criterion (b has no intermediate
landing point, so the row is equivalent). The cw last-character case is subsumed by the `$` rewrite,
equivalent to the original `l` special case (`test_cw_on_the_last_char_changes_only_that_char`
verified passing).

**S2 vim.py**: `_motion`'s w/b branches switch to `next_word_pos`/`prev_word_pos` (no landing point → stay
in place); `$` normal lands at `(r, max(0, len-1))`, select keeps the `move_line_end` virtual column; `G`
normal lands on `first_non_blank`, select without count lands on the virtual column / with count lands on col 0;
`_resolve_gg`'s normal path lands on `first_non_blank`; operator w/b line-boundary special cases as above.

**Tests**: `tests/test_textobjects.py` +3 (first_non_blank, the next_word_pos landing chain with 8 assertions,
prev_word_pos with 4 assertions); `tests/test_vim_keymap.py` +6 new (w wrap intermediate landing, w empty-line
stop, b wrap, dw not swallowing the newline at end of line, db not moving at start of line, G first non-blank),
the `$` assertions changed to (0,2)/(1,1), the `G` pinning assertion corrected to (2,0), and 3 old pinning
assertions updated per the new landing chain ((0,2) / (0,1) / col==2).

**Measured gates** (all exit codes 0):

| Gate | Result |
|---|---|
| `pyright yate/ tests/ tools/` | 0 errors, 0 warnings |
| `pytest tests --cov -q --cov-fail-under=75` | all green; coverage **90.62%** (on par with the baseline, no regression) |
| `tools.smoke_test run` | **89/89** scenarios, **932/932** checks |
| Architecture tests (included in the full pytest run) | 20 cases passed |

Rollback path: a single revert of the fix commit (not triggered).
