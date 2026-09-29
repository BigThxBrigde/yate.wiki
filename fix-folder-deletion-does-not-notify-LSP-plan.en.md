# Fix Folder Deletion Not Notifying LSP

> **Implementation status (verified 2026-09-23): ✅ Implemented, but the implementation has been relocated.**
>
> The original implementation lived in `yate/app_features/explorer.py::apply_delete(app: AppProtocol, ...)`;
> that directory was removed during the "layered refactoring". The current logic has been moved to
> `yate/editor_view/explorer.py` and `yate/session.py` (`EditorSession.close_under`), using concrete
> objects (`EditorSession` / `LspManager`) instead of `AppProtocol`.
>
> **Follow-up still pending**: the rename-does-not-notify-LSP issue mentioned in
> "Follow-up suggestions 3" of this document may still exist; the rename flow of the current
> `ExplorerTree` needs to be checked.

> 

---

## Fix Plan: Folder Deletion Closing Tabs Does Not Notify LSP

### Problem Localization

**Files:** `yate/session.py` — `EditorSession.close_under()` (lines 182–197); the deletion entry point is `yate/editor_view/explorer.py::submit_delete()` (lines 537–550). The original `yate/app_features/explorer.py::apply_delete` was removed during the layered refactoring and the logic migrated here (verified and corrected 2026-09-28).

**Root cause:** When deleting a folder causes multiple open tabs to close, lines 134–135 filter out the affected documents via a list comprehension and update `app.docs`, but do **not** call `lsp.on_document_closed()` for those closed documents. Compare with `Editor.close_tab()` in `editor.py` (from line 499), which correctly notifies the LSP via `self.session.close_active()` (ultimately going through `EditorSession._notify_closed` → the `on_closed` callback `Editor._lsp_documents_closed` injected at `editor.py:113`, which calls `self.lsp.on_document_closed` at `editor.py:1335–1339`) (verified and corrected 2026-09-28).

**Impact:** The LSP server retains stale `didOpen` state; later opening tabs on the same file may produce duplicated diagnostics, wrong completion context, and similar issues.

---

### Task 1: Fix the Missing LSP Notification in the `apply_delete` Function

#### Steps

**File to modify:** `yate/session.py` (`EditorSession.close_under`, lines 182–197) (verified and corrected 2026-09-28: the original `app_features/explorer.py` has been deleted and the logic migrated here).

**Current code (problematic section):**

```python
    # close tabs whose file lived under the deleted path
    target = path.resolve()
    kept = [d for d in app.docs
            if d.path is None or not d.path.resolve().is_relative_to(target)]
    closed = len(app.docs) - len(kept)
    if closed:
        app.docs = kept
        ...
```

**Fix approach:** Before filtering out `kept`, explicitly collect the list of documents being closed, then call `app.run_worker(app.lsp.on_document_closed(doc), group="lsp-sync", exclusive=False, exit_on_error=False)` for every document that has a `path`.

**Code structure after the fix:**

```python
    # close tabs whose file lived under the deleted path
    target = path.resolve()
    closed_docs = [d for d in app.docs
                   if d.path is not None and d.path.resolve().is_relative_to(target)]
    kept = [d for d in app.docs if d not in closed_docs]
    if closed_docs:
        # Notify LSP for each closed document BEFORE removing from app.docs
        for doc in closed_docs:
            app.run_worker(
                app.lsp.on_document_closed(doc),
                group="lsp-sync", exclusive=False, exit_on_error=False,
            )
        app.docs = kept
        if not app.docs:
            app.new_buffer(show=False)
        app.doc_index = max(0, min(app.doc_index, len(app.docs) - 1))
        app.search = SearchEngine()
        app.message(f"closed {len(closed_docs)} open tab(s)", kind="warn")
```

#### Verification Method

1. **Static code check:** There is no `AppProtocol` anymore (`interfaces.py` was deleted during the layered refactoring, and `AppProtocol` is explicitly forbidden by the architecture guard `tests/test_architecture.py::test_no_app_protocol`); `lsp` is a concrete `LspManager` on `Editor`/`YateApp`, and `run_worker` is provided by Textual's `Widget`/`App`. Type checking (pyright strict, 0 diagnostics) passing is sufficient (verified and corrected 2026-09-28).
2. **Manual integration test scenario:**
   - Open a workspace containing subfolders
   - Open 2–3 file tabs in that folder
   - Trigger the folder deletion operation and confirm
   - Observe: after the tabs close, reopen one of the files → confirm there are no duplicated diagnostics / no error logs from the LSP server
3. **Compare with the existing `close_tab()` implementation:** The call parameters (`group="lsp-sync"`, `exclusive=False`, `exit_on_error=False`) must remain exactly identical to ensure symmetric behavior.

---

### Task 2: Add Unit Test Coverage (Optional but Recommended)

#### Steps

**File to modify:** `tests/test_lsp.py` (or create a new `tests/test_explorer_lsp.py`)

Write a test verifying that `apply_delete` correctly triggers `didClose` notifications:

```python
async def test_apply_delete_notifies_lsp_did_close(tmp_path):
    """Deleting a folder with open tabs sends didClose for each."""
    # 1. Create the test folder structure
    folder = tmp_path / "folder"
    folder.mkdir()
    file_a = folder / "a.py"
    file_b = folder / "b.py"
    file_a.write_text("x = 1\n")
    file_b.write_text("y = 2\n")

    # 2. Mock app: the docs list contains two documents with a path
    mock_docs = [
        Document(str(file_a), TextBuffer("x = 1\n")),
        Document(str(file_b), TextBuffer("y = 2\n")),
        Document(None, TextBuffer("scratch\n")),  # no path, unaffected
    ]
    app = make_mock_app_with_lsp(mock_docs)

    # 3. Call apply_delete
    apply_delete(app, folder, "y")

    # 4. Assert: the LSP received 2 didClose messages
    closed_uris = [m[1]["textDocument"]["uri"]
                   for m in app.lsp.client.sent
                   if m[0] == "textDocument/didClose"]
    assert len(closed_uris) == 2
    assert str(file_a.resolve()) in closed_uris[0]  # URI contains the path
    assert str(file_b.resolve()) in closed_uris[1]
    # The pathless scratch buffer must not trigger a didClose
```

#### Verification Method

1. **Run `pytest`**: confirm the new test passes
2. **Regression test**: confirm the existing `on_document_closed`-related tests in `tests/test_lsp.py` (line 703, line 829) still pass (verified and corrected 2026-09-28).
3. **Run the full test suite**: `pytest tests/` to confirm no regressions

---

### Risk Analysis

| Risk | Probability | Impact | Mitigation |
| --------------------------------------------------------------------------------- | --- | --- | -------------------------------------------------------------------------- |
| **Ordering issue**: calling `on_document_closed` only after updating `app.docs = kept` may leave LSP internal state out of sync with the actual documents | Low | Medium | The code calls `on_document_closed` **first**, then assigns `app.docs = kept`, matching the `close_tab()` pattern |
| **`run_worker` async scheduling issue**: multiple `run_worker` calls may be deferred by the scheduler | Low | Low | `close_tab()` uses the same `group="lsp-sync"` pattern; Textual's worker groups guarantee in-order execution of tasks in the same group |
| **Empty folder / folder with no open tabs**: `closed_docs` is empty and the notification loop is skipped | Low | No impact | The `if closed_docs:` guard handles the edge case correctly |
| **Interface compatibility**: `EditorSession`/`Editor` use concrete types (`LspManager` etc.), with no `AppProtocol`; `run_worker` is provided by Textual | Very low | Low | `interfaces.py` has been deleted and `AppProtocol` is forbidden by the architecture guard (verified and corrected 2026-09-28) |

---

### Follow-up Suggestions

1. **A single entry point for LSP close notifications:** Consider extracting the "close multiple documents and notify the LSP" logic into a private method on `YateApp` (e.g. `_close_docs_with_lsp_notification(docs)`) shared by `close_tab()` and `apply_delete()`, to avoid implementation drift between the two places.
2. **Diagnostic cleanup verification:** After the fix, observe during real usage whether the LSP diagnostics panel correctly clears the diagnostics for the affected files when a folder is deleted, as an end-to-end verification.
3. **Investigate issues in the same family:** It is recommended to check whether `apply_rename` (lines 98–118) in `app_features/explorer.py` also needs LSP notification — a rename should first `didClose` the old URI then `didOpen` the new URI, while the current implementation appears to only update `doc.path` without notifying the LSP.

---
