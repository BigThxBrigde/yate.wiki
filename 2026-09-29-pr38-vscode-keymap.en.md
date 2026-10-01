# yate Code Review — Gitee PR #38 Review (vscode keymap review branch) — 2026-09-29



## Gitee PR #38 Review (vscode keymap review branch) — 2026-09-29



> **Scope**: PR #38 `review-vscode-keymap` → `master` (issue IKJ2V1 "Review vscode keymap":

> full audit of the vsc binding table + vim/vsc conflict check + ctrl-e/ctrl-shift-e same-byte dedup fix + 3 regression tests).

> Registered here: **Gitee AI teammate review** ([original comment](https://gitee.com/jermaine/yate/pulls/38#note_51409299_conversation_191192278)):

> Verdict **⚠️ no blockers, merge after optimization** — functionality and logic / security / performance all ✅ passed,

> maintainability ⚠️ needs optimization, risk level **low** (0 blockers / 1 improvement).

> See [review-vscode-keymap-plan.md](../documents/review-vscode-keymap-plan.md) for the branch plan and execution log.



### Item-by-item Registration and Handling of AI Findings



- [ ] **Improvement: insufficient diagnostic information in the duplicate key detection assertion (maintainability, low)** —

  [`tests/test_vsc_keymap.py`](../../tests/test_vsc_keymap.py)

  `test_vsc_has_no_duplicate_raw_keys` uses

  `assert len(keys) == len(set(keys))`, so on failure pytest only shows a count mismatch,

  **which makes it impossible to directly locate which raw key is duplicated** — yet this test exists precisely to guard against

  hard-to-trace defects like the `Keymap._index` silent override (last one wins), so the failure output should name the duplicate key directly.

  The reviewer suggests using `Counter` to explicitly list the duplicates:



  ```python

  from collections import Counter



  def test_vsc_has_no_duplicate_raw_keys() -> None:

      """Every raw key appears once: ``_index`` must never silently override."""

      vsc = VscKeymap()

      counts = Counter(b.key for b in vsc.bindings)

      dupes = [k for k, c in counts.items() if c > 1]

      assert not dupes, f"duplicate raw keys found: {dupes}"

  ```



  *🔧 Registered TODO (2026-09-29) — Low/maintainability, does not block merging; recommended to adopt before merging

  (the change is limited to the assertion style in that test file; test behavior and pass status remain unchanged).*
