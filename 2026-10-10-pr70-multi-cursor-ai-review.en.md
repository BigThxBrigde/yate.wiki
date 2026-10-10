# Gitee PR !70 AI Teammate Review Round 2 (multi-cursor) — 2026-10-10



> Source: [PR !70 comment note 51507419](https://gitee.com/jermaine/yate/pulls/70#note_51507419_conversation_191719613)

> (AI teammate "PR Watcher" `pull_review_bot_2f642dd39f557e6f`, responding to `jermaine`'s `/review` command

> [note 51507416](https://gitee.com/jermaine/yate/pulls/70#note_51507416_conversation_191719613),

> created 2026-10-10 13:57:01 / completed 14:01:11, body retrieved via Gitee API, page does not expand comments;

> PR !70 is the worktree branch `feat/multi-cursor`, titled

> `docs(plan): backfill the multi-cursor execution record`).

> Review target: the multi-cursor mode based on `TextBuffer.extra_cursors` (redesigned after the column-mode branch was abandoned:

> buffer multi-point insert/delete primitives, vim/vsc keybinding integration, editor_view multi-point rendering and `V-COLUMN` hint).

> The bot confirms that blocking items W-1/W-2 from the first review round have been fixed in the diff.



## I. Review Conclusion (Bot Self-Assessment)



**⛔ Found 1 blocking item and 2 improvement items. Please fix before merging. Risk level: high

(multi-point Enter or cross-line deletion leaves extra cursors on the wrong line, breaking the core usability of multi-cursor collaborative editing).**



| Review Rule | Conclusion |
|---|---|
| Functionality & Logic | ❌ Not passed |
| Security | ✅ Passed |
| Performance | ✅ Passed |
| Maintainability | ⚠️ To be optimized (2 items, see below) |



## II. Disposition of Blocking and Improvement Items



| # | Level | Issue | Bot Suggestion | Disposition |
|---|---|---|---|---|
| M1 | 🚫 Blocking | The multi-point primitives do not remap recorded positions after line-count changes, causing extra cursors to drift (`yate/editor_core/buffer.py`): `insert_at_points` / `delete_at_points` / `delete_forward_at_points` process in descending order to protect unprocessed source positions, but the recorded `new_pos` is not shifted in line number alongside later insertions/merges of lines above. After executing `insert_at_points("\n")` on three points `(0,0)(1,0)(2,0)`, the content correctly becomes `["",A,"",B,"",C"]`, with primary cursor `(1,0)` and extra cursors rewritten to `(2,0)(3,0)`, whereas the correct values should be `(3,0)(5,0)` | After every operation that changes the line count, uniformly remap the recorded positions (insert shifts down, delete shifts up), and add tests that pin coordinates | ✅ **Fixed** (2026-10-10, commit `30f82e4`, plan [multi-cursor-review-fixes-plan.md](../documents/multi-cursor-review-fixes-plan.md)). Verified true, and testing showed the drift is not limited to cross-line cases: subsequent backspace/forward-delete on the same line also invalidates the recorded column number (the bot's proposed `_shift_recorded` only shifts line number, which is insufficient); implemented as joint row-and-column remapping + 7 coordinate-pinning tests |
| O1 | ⚠️ Improvement | `add_cursor_below` does no deduplication check, inconsistent with the semantics of `add_cursor_at` (`yate/editor_core/buffer.py`): when the next line is shorter and the column is clamped, it may collide with an existing extra point, producing a duplicate point | Before appending, check `point in self.extra_cursors or point == self.cursor` to keep semantics consistent | 🔍 **Verification does not hold, behavior unchanged** (2026-10-10). Structural proof: `add_cursor_below` takes the maximum point (lowest row) of `_multi_points()` as the base, target row = lowest row + 1, strictly greater than the row number of all existing points (including the primary cursor), so a duplicate is structurally unreachable; adding the check would be a dead branch that never triggers (and would become a permanent hole in branch coverage). Disposition: the docstring now documents this invariant (commit `30f82e4`) |
| O2 | ⚠️ Improvement | Repeated computation of a conditional expression in `mouse_flows._on_down` (`yate/flows/mouse_flows.py`): `event.meta and not isinstance(keymap, VimKeymap)` appears once in the branch condition and once at the `_dragging` assignment | Extract a local variable `adds_point` | ✅ **Fixed** (2026-10-10, commit `5d3c83a`): extracted a local variable, zero behavioral change |



## III. References



- Fix plan: [multi-cursor-review-fixes-plan.md](../documents/multi-cursor-review-fixes-plan.md)

- First-round internal review (code-review-expert): [2026-10-10-multi-cursor.md](2026-10-10-multi-cursor.md)

- Precedent for review suggestions: #67 (same-source AI teammate review, see [2026-10-09-pr67-big-module-split-ai-review.md](2026-10-09-pr67-big-module-split-ai-review.md)).
