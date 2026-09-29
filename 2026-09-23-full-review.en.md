# yate Code Review — Full Code Review — 2026-09-23

## Full Code Review — 2026-09-23

> All 7 findings fixed; plans and verification records are in
> [`.trae/documents/code-review-fixes-plan.md`](../documents/code-review-fixes-plan.md)
> (commits `05106d5` / `5190225` / `b0d154d` / `a89a720`).

- [x] **`Document.save()` non-atomic write (High, data integrity)** — a crash or full disk could destroy the original file.
  Switched to temp + `os.replace` atomic replacement (`05106d5`).
- [x] **Undo stack has no depth limit (Medium)** — full snapshots grow without bound.
  Added `MAX_UNDO_STEPS = 1000` to evict the oldest steps (`05106d5`).
- [x] **`doc.modified` performs an O(n) full-text comparison on every keypress (Medium)** — the same as Suggestion item 3 above.
  `content_edits` counter + precise fallback (`05106d5`, regression fixed by `5190225`).
- [x] **Vertical movement loses the desired column (Medium)** — once truncated by a short line, the column is permanently lost.
  `_goal_col` tracking, cleared on all paths such as edits/horizontal movement/undo (`b0d154d`).
- [x] **Extensions silently auto-loaded from CWD (Medium, supply chain)** — opening a repository executes the repository's own code.
  Workspace trust gating: `~/.yate/trusted_workspaces` + explicit `:trust` confirmation (`a89a720`).
- [x] **6 instances of `except Exception: pass` silently swallowing exceptions (Low)** — violates rule §4.5.
  Isolation semantics preserved; `log.exception` added everywhere (`05106d5`).
- [x] **`walk_files` does not guard against symlink loops (Low)** — `ln -s . loop` recurses infinitely.
  No longer enters symlinked directories (`05106d5`, the loop part of Suggestion item 11 above).
