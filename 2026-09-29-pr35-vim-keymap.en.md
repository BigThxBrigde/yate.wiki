# yate Code Review — Gitee PR #35 Review (vim keymap fidelity branch) — 2026-09-29

## Gitee PR #35 Review (vim keymap fidelity branch) — 2026-09-29

> **Scope**: PR #35 `review/vim-keymap` → `master` (vim keymap fidelity batch:
> w/b/$/G motion boundaries, e/word_end_column rewrite, textobjects extensions, etc.).
> This entry registers the **Gitee AI teammate review** ([original comment](https://gitee.com/jermaine/yate/pulls/35#note_51401700_conversation_191134324)):
> verdict **1 blocking item + 3 improvement suggestions**; blocking-item risk **high**
> (functional and logical). Fix plans and execution records are in
> [vim-keymap-review-plan.md §三 PR35 batch](../documents/vim-keymap-review-plan.md).

### AI Findings: Item-by-Item Registration and Disposition

- [x] **Blocking item: operator exclusive endpoint not clamped, can corrupt buffer data (functional and logical, high)** —
  [`vim.py`](../../yate/keymaps/vim.py) `_resolve_find` forward branch constructs a half-open end
  point via `target[1] + 1` and `_apply_text_object` passes `span[1]` straight through, neither clamped;
  `_apply_span` bypasses `set_cursor` clamping via the direct assignment `buf.cursor = end`, while
  `TextBuffer._delete_range` joins multi-line deletions with `lines[r1][:c1] + lines[r2][c2:]` — when
  `c2 > len(lines[r2])` the slice is empty and trailing text is silently swallowed.
  *Forensics (2026-09-29): the specific out-of-bounds path is **unreachable** through public behavior —
  the forward `find_char` return value is constrained by `i < len(line)`, so `target[1] + 1 <= len(line)`
  always holds (exactly `len` on an EOL hit, which is legal); `_word_span`'s end loops are all bounded by
  `end < len(line)`, so text-object spans cannot exceed bounds. But multiple call sites each perform
  `+1`/pass-through arithmetic, leaving endpoint legality to caller discipline; clamping at the
  `_apply_span` entry is the correct single-point defense. **Fix adopted**: clamp the `end` column at
  entry with `min(ec, len(lines[er]))` (`ec == len` is kept as legal — an exclusive half-open endpoint
  deleting to end-of-line is the existing semantics; the reviewer's suggested `min(ec, len+1)` is not
  adopted — `len+1` is meaningless for a half-open endpoint and would reintroduce the out-of-bounds).
  Also found and corrected the `_apply_span` docstring saying "(inclusive)", which contradicted the
  actual half-open semantics.*

- [x] **Improvement 1: operator state cleanup duplicated in 6 places (maintainability)** —
  The triple reset of `op` / `obj_scope` / `op_count` is scattered across
  `_linewise_op` / `_resolve_gg` / `_resolve_find` / `_apply_operator` /
  `_apply_text_object` / the r-key cancel branch, with high drift risk.
  *✅ Fix adopted — extracted a `_clear_operator()` helper to unify the triple reset,
  and `_clear_pending` reuses it.*

- [x] **Improvement 2: `word_end_column(lines[r], -1)` negative sentinel coupling is fragile (functional and logical)** —
  [`vim.py`](../../yate/keymaps/vim.py) the e-branch cross-line wrap scan relies on `col=-1`
  depending on `range`'s implicit behavior for negative starts (`range(0, n)`) to achieve "scan from
  line start"; the intent is unclear.
  *✅ Fix adopted — `word_end_column` gained the keyword argument `from_start: bool = False`
  to explicitly express "scan from column 0"; the call site changed to
  `word_end_column(buf.lines[r], 0, from_start=True)`, behavior unchanged.*

- [x] **Improvement 3: pairing/tag scans have no search-radius cap (performance)** —
  [`textobjects.py`](../../yate/editor_core/textobjects.py)
  `_unmatched_backward` / `_matching_forward` / `_enclosing_tag` scan exhaustively with no cap;
  extreme input could stall the UI main thread; the AI suggested an optional `max_lines` fallback.
  *⛔ won't-fix — directly conflicts with approved deviation record #8
  ([vim-keymap-review-motion-fixes-plan.md §五](../documents/vim-keymap-review-motion-fixes-plan.md)):
  that record explicitly **removed the ±200-line search radius** and established exhaustive-scan
  semantics (correctness first; truncation would make deeply nested pairs silently mismatch).
  Re-adding a parameter to reinstate a limit that was deliberately abandoned, disabled by default
  no less, is over-engineering. If extreme-input stalls actually occur, they should be re-evaluated
  as a separate issue.*
