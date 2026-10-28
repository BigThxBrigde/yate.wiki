# perf-audit-fixes-lsp-diag-plan-i (Member C3: P11)

Overview: [overview.md](overview.md). Evidence source: [review record](../../reviews/2026-10-26-perf-audit.md) §Minor P11.

## I. Goal

**P11 (minor → major when diagnostics are numerous)**: diagnostic queries copy the entire table and linearly filter the whole table on every call —

`diagnostics_on_line` (manager.py:605-637's `diagnostics_for`/`diagnostics_on_line`)

Each call to `list(self._diagnostics.get(...))` copies and filters the whole table; the render loop calls it once per visible line

(editor_view/editor.py:415), so per-frame cost = number of lines × number of diagnostics; pyright may publish hundreds of diagnostics for a file with errors. The same-file search match already has `_matches_for_row` (editor_view/editor.py:603-621)

which uses row-bucketed caching as a precedent — diagnostics have none.

## II. Exclusive Files (only these may be changed; stop and report anything outside the list)

Product code:

- `yate/editor_lsp/manager.py` (Wave a's plan-a already modified this file; waves run serially with no conflict,

  modify based on its latest state)

- `yate/editor_view/editor.py` (only touch if the render call site needs adaptation; expected to remain unchanged after O(1) optimization)

Associated tests (may modify / add cases):

- `tests/test_lsp.py`, `tests/test_app_lsp.py`, `tests/test_highlight.py`,

  `tests/test_app_render.py`

## III. Implementation Notes

1. On the manager side, at the diagnostic publish point (where publish/writing to `self._diagnostics` occurs), also rebuild

   the per-line index for that uri: `dict[str, dict[int, list[Diagnostic]]]` — for multi-line diagnostics

   (start_row ≠ end_row) register them on every covered line (or register the range start + render-line query

   hits by range — prefer simplicity and correctness: per-line registration is the simplest implementation, and the entire index is rebuilt when the diagnostic table changes;

   publish frequency is low (server-push driven), so the cost is acceptable);

2. `diagnostics_on_line(doc, row)`: index lookup is O(1) to fetch that line's list; **preserve copy-on-read semantics externally**

   (return a new list to prevent callers from mutating and corrupting the index);

3. `diagnostics_for` stays as-is (external callers need the full-table copy);

4. When a document is closed / diagnostics are cleared, remove the corresponding index synchronously (aligned with `_diagnostics`'s existing cleanup points

   manager.py:379-381, 169-181);

5. The render call site in `editor_view/editor.py` (415) is expected to require zero changes — if adaptation is needed (e.g. method

   rename), keep the change minimal and record it in the report.

## IV. Acceptance Commands (within worktree)

```powershell

Set-Location d:\Programming\yate-perf-audit

.\.venv\Scripts\python.exe -m pyright yate/

.\.venv\Scripts\python.exe -m pytest tests/test_lsp.py tests/test_app_lsp.py tests/test_highlight.py tests/test_app_render.py -q

```

Add cases: multi-line diagnostics hit correctly by line (each line in the covered range is queryable); after publishing, the index rebuild yields results consistent with the old query; after closing the document the index is cleared accordingly.

## V. Report Format

Change list → command and result summary → deviations and unresolved items.

## VI. Risks and Rollback

If the index and the full table become out of sync, diagnostics may be missed — index rebuild is bound to the `_diagnostics` write point (single source of truth),

and test guards cover the publish/clear paths. Rollback: this member's output is committed separately and can be reverted independently.
