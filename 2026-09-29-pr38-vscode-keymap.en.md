# yate Code Review — Gitee PR #38 Review (vscode keymap review branch) — 2026-09-29



## Gitee PR #38 Review (vscode keymap review branch) — 2026-09-29



> **Scope**: PR #38 `review-vscode-keymap` → `master` (issue IKJ2V1 "Review vscode keymap":

> Full verification of vsc bindings + vim/vsc conflict investigation + ctrl-e/ctrl-shift-e same-byte deduplication fix + 3 regression-prevention tests).

> This review registers the **Gitee AI teammate review** ([original comment](https://gitee.com/jermaine/yate/pulls/38#note_51409299_conversation_191192278)):

> Conclusion **⚠️ No blocking issues, mergeable after optimization** — Functionality and logic / security / performance all ✅ pass,

> Maintainability ⚠️ pending optimization, risk level **low** (0 blocking / 1 improvement).

> Branch plan and execution log: see [review-vscode-keymap-plan.md](../documents/review-vscode-keymap-plan.md).



### Itemized Registration and Disposition of AI Findings



- [x] **Improvement: insufficient diagnostic info in duplicate-key detection assertion (maintainability, low)** —

  [`tests/test_vsc_keymap.py`](../../tests/test_vsc_keymap.py)

  `test_vsc_has_no_duplicate_raw_keys` uses

  `assert len(keys) == len(set(keys))`; on failure pytest only shows the count mismatch,

  **cannot directly pinpoint which raw key was duplicated** — yet this test guards precisely against

  hard-to-find defects like `Keymap._index` silently overriding (last one wins); the failure output should name the duplicate key directly.

  The reviewer suggested using `Counter` to explicitly list duplicates:



  ```python

  from collections import Counter



  def test_vsc_has_no_duplicate_raw_keys() -> None:

      """Every raw key appears once: ``_index`` must never silently override."""

      vsc = VscKeymap()

      counts = Counter(b.key for b in vsc.bindings)

      dupes = [k for k, c in counts.items() if c > 1]

      assert not dupes, f"duplicate raw keys found: {dupes}"

  ```



  *✅ Fixed (2026-10-01, `3c1cee2`) — adopted the Counter form given in the review:

  `test_vsc_has_no_duplicate_raw_keys` changed to `Counter` counting + `dupes` list +

  `assert not dupes, f"duplicate raw keys found: {dupes}"`; failure output now names the duplicate key directly;

  test behavior and pass status unchanged. (Remediation source:

  [reviews-open-issues-fixes-plan.md](../documents/reviews-open-issues-fixes-plan.md))*
