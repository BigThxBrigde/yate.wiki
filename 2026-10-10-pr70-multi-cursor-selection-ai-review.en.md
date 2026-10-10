# Gitee PR !70 AI Teammate Review Round 3 (multi-cursor selection coexistence) — 2026-10-10



> Source: [PR !70 comment note 51515103](https://gitee.com/jermaine/yate/pulls/70#note_51515103_conversation_191772130)

> (AI teammate "PR Observer" `pull_review_bot_2f642dd39f557e6f`, responding to `jermaine`'s `/review` command

> [note 51515102](https://gitee.com/jermaine/yate/pulls/70#note_51515102_conversation_191772130),

> created 2026-10-10 20:27:38 / completed 20:42:18, body retrieved via Gitee API, page does not expand comments;

> review scope is the full diff after the round-2 fixes (M1 remapping + O2 variable extraction) were merged into master `dfaebca`).



## I. Review Conclusion (Bot's Self-Assessment)



**⛔ Found 1 blocking item and 3 improvement items. Please fix before merging. Risk level: high

(correctness: when a selection coexists with extra cursors, multi-point deletion leaves the anchor dangling, and cut/copy can trigger

IndexError).**



| Review Rule | Conclusion |
|---|---|
| Functionality & Logic | ❌ Failed |
| Security | ✅ Passed |
| Performance | ✅ Passed |
| Maintainability | ⚠️ To be optimized (3 items, see below) |



## II. Disposition of Blocking and Improvement Items



| # | Level | Issue | Bot's Suggestion | Verification Conclusion (2026-10-10) | Disposition |
|---|---|---|---|---|---|
| M2 | 🚫 Blocking | When a selection coexists with extra cursors, multi-point deletion leaves the anchor dangling, and cut/copy can trigger IndexError (`yate/editor_core/buffer.py` / `yate/actions.py` / `yate/flows/mouse_flows.py`): under vsc, first ALT+click to create points, then shift+click to create a selection, so selection and extra_cursors coexist; Backspace goes through `delete_at_points()`, the column-0-and-previous-line branch deletes the line but never writes back `self.anchor`, leaving the anchor row out of bounds; `cut`/`copy` only check `has_selection()` with no multi-cursor guard, and `selected_text()` indexing `self.lines[r1]` raises IndexError | Have the three multi-point primitive entry points explicitly clear the main selection, and carry the "selection axis and extra-cursor axis are mutually exclusive" invariant through the editing phase; add regression tests for the crash path | ✅ **Verified true.** `mouse_flows.py:82-84` non-meta shift+click only calls `set_cursor(select=True)` to set the anchor and does not clear `extra_cursors` (coexistence is reachable); the three primitives (`buffer.py:649/681/723`) assign nothing to `self.anchor` anywhere in the range; the parallel branch (`:700-711`) deletes the line and only remaps `new_pos`; `has_selection()` (`:281`) only compares anchor≠cursor; `selected_text()` (`:295-300`) and `yank_selection()` (`:921-922`) have no row clamping; `actions.py:148/165` cut/copy have no guard | ✅ **Fixed** (2026-10-10, commit `370bbd5`, plan [multi-cursor-review-fixes-plan.md](../documents/multi-cursor-review-fixes-plan.md) §7): the three primitive entry points (after `_ensure_writable`, before `_snapshot`) uniformly set `self.anchor = None` (insert's empty-text no-op returns early, producing no side effects); added 2 regression test cases pinning the crash path and the three primitive entry-point cleanups |
| O3 | ⚠️ Improvement | The last sentence of `_remap_after_insert`'s docstring is ambiguous about the actual call order (`yate/editor_core/buffer.py`): "Call this *before* recording the current point's own position" reads as if the caller should move the recording action, but the remapping target is a record item from an earlier iteration | Rewrite the last sentence to accurately describe the remapped target | ✅ **Verified true** (`buffer.py:74-75` vs `insert_at_points` loop `:672-675`: `_apply_text` gets recorded → remap → writes `new_pos[pos]`) | ✅ **Fixed** (commit `5ca3b34`): last sentence changed to "Remaps entries recorded by *earlier* loop iterations; the caller writes *pos*'s own entry right after." |
| O4 | ⚠️ Improvement | `actions.py`'s `newline`/`delete_backward`/`delete_forward` three-level ternary lambdas reached the switch condition preset in plan-c §5 for readability; `add_cursor_below`'s registered lambda returns bool, inconsistent with the rest of the handlers in the same file returning None | Land named small functions in the `cut`/`copy` style, and `add_cursor_below` discards the return value | ✅ **Verified true** (`actions.py:36-63,119-123`; plan-c risk table original text: "if over 100 columns or the review finds it hard to read, land it as a module-level `_newline(ctx)` function (same style as `cut`/`copy`)") | ✅ **Fixed** (commit `ffd4c9a`): named functions `_newline` / `_delete_backward` / `_delete_forward` / `_add_cursor_below` inside populate (same style as `cut`/`copy`/`_clear_selection`), return value unified to None |
| O5 | ⚠️ Improvement | The vim-side `<alt-c>` help binding and the actual dispatch hardcoded branch easily drift (`yate/keymaps/vim.py`): the help entry registers `KeyBinding(parse_key("<alt-c>"), ...)`, while the real dispatch is the hardcoded `if key == "\x1bc"` branch in `_handle_normal`; later maintainers may mistake this entry for participating in dispatch | Add a comment next to the KeyBinding line clarifying that the entry is for help indexing only | ✅ **Verified true** (`vim.py:171-174` vs `:458-460`) | ✅ **Fixed** (commit `77e823a`): noted above the KeyBinding that it is help-only, with the real dispatch location and NORMAL silent semantics |



## III. Related



- Fix plan: [multi-cursor-review-fixes-plan.md](../documents/multi-cursor-review-fixes-plan.md) §7

- Round-2 review (same source, M1/O1/O2): [2026-10-10-pr70-multi-cursor-ai-review.md](2026-10-10-pr70-multi-cursor-ai-review.md)

- Round-1 internal review (code-review-expert): [2026-10-10-multi-cursor.md](2026-10-10-multi-cursor.md)

- Review precedent: #67 ([2026-10-09-pr67-big-module-split-ai-review.md](2026-10-09-pr67-big-module-split-ai-review.md))
