# Fix: Folder deletion not notifying LSP

> **Implementation status**: ✅ Implemented — verified 2026-10-05: document description matches code artifacts.

>

> Original implementation was in `yate/app_features/explorer.py::apply_delete(app: AppProtocol, ...)`,

> which has been deleted in the "layered refactoring". Current logic migrated to `yate/editor_view/explorer.py`

> and `yate/session.py` (`EditorSession.close_under`), using concrete objects

> (`EditorSession` / `LspManager`) instead of `AppProtocol`.

>

> **Still-pending follow-ups**: The rename-not-notifying-LSP issue mentioned in "Follow-up Suggestion 3" of this document

> may still exist and needs checking against the current `ExplorerTree` rename flow.

>

---

## Fix plan: LSP not notified when closing tabs on folder deletion

### Problem localization

**File:** `yate/session.py` — `EditorSession.close_under()` (lines 182–197); the deletion entry point is in `yate/editor_view/explorer.py::submit_delete()` (lines 537–550). The original `yate/app_features/explorer.py::apply_delete` was deleted in the layered refactoring; logic migrated here (verified 2026-09-28).

**Root cause:** When deleting a folder closes multiple open tabs, lines 134–135 directly filter out the affected documents via list comprehension and update `app.docs`, but do **not** call `lsp.on_document_closed()` for these closed documents. By contrast, `Editor.close_tab()` in `editor.py` (from line 499) correctly notifies LSP through `self.session.close_active()` (eventually via `EditorSession._notify_closed` → the `on_closed` callback `Editor._lsp_documents_closed` injected at `editor.py:113`, which calls `self.lsp.on_document_closed` at `editor.py:1335–1339`) (verified 2026-09-28).

**Impact:** The LSP server keeps stale `didOpen` state; reopening a tab on the same file later may produce duplicate diagnostics, incorrect completion context, and similar issues.

---

### Task 1: Fix missing LSP notification in `apply_delete` function

#### Steps

**Modify file:** `yate/session.py` (`EditorSession.close_under`, lines 182–197) (verified 2026-09-28: original `app_features/explorer.py` deleted, logic migrated here).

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

**Fix approach:** Before filtering out `kept`, explicitly collect the list of closed documents first, then for each document with a `path` call `app.run_worker(app.lsp.on_document_closed(doc), group="lsp-sync", exclusive=False, exit_on_error=False)`.

**Fixed code structure:**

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

#### Verification methods

1. **Static code check:** `AppProtocol` no longer exists (deleted in `interfaces.py` during the layered refactoring; `AppProtocol` is explicitly forbidden by the architecture guard `tests/test_architecture.py::test_no_app_protocol`); `lsp` is the concrete `LspManager` on `Editor`/`YateApp`, and `run_worker` is provided by Textual's `Widget`/`App`. Passing type checking (pyright strict, 0 diagnostics) is sufficient (verified 2026-09-28).

2. **Manual integration test scenario:**

   - Open a workspace containing a subfolder

   - Open 2–3 file tabs inside that folder

   - Trigger the delete-folder action and confirm

   - Observe: after tabs close, reopen one of the files → confirm no duplicate diagnostics / no error logs from the LSP server

3. **Compare with existing `close_tab()` implementation:** Keep call parameters (`group="lsp-sync"`, `exclusive=False`, `exit_on_error=False`) exactly identical to ensure symmetric behavior.

---

### Task 2: Add unit test coverage (optional but recommended)

#### Steps

**Modify file:** `tests/test_lsp.py` (or create new `tests/test_explorer_lsp.py`)

Write a test verifying that `apply_delete` correctly triggers the `didClose` notification:

```python

async def test_apply_delete_notifies_lsp_did_close(tmp_path):

    """Deleting a folder with open tabs sends didClose for each."""

    # 1. 创建测试文件夹结构

    folder = tmp_path / "folder"

    folder.mkdir()

    file_a = folder / "a.py"

    file_b = folder / "b.py"

    file_a.write_text("x = 1\n")

    file_b.write_text("y = 2\n")



    # 2. Mock app：docs 列表包含两个有 path 的文档

    mock_docs = [

        Document(str(file_a), TextBuffer("x = 1\n")),

        Document(str(file_b), TextBuffer("y = 2\n")),

        Document(None, TextBuffer("scratch\n")),  # 无路径，不受影响

    ]

    app = make_mock_app_with_lsp(mock_docs)



    # 3. 调用 apply_delete

    apply_delete(app, folder, "y")



    # 4. 断言：LSP 收到了 2 次 didClose

    closed_uris = [m[1]["textDocument"]["uri"]

                   for m in app.lsp.client.sent

                   if m[0] == "textDocument/didClose"]

    assert len(closed_uris) == 2

    assert str(file_a.resolve()) in closed_uris[0]  # URI 包含路径

    assert str(file_b.resolve()) in closed_uris[1]

    # 无路径的 scratch buffer 不应触发 didClose

```

#### Verification methods

1. **Run `pytest`**: confirm the new test passes

2. **Regression test**: confirm the existing `on_document_closed`-related tests in `tests/test_lsp.py` (lines 703, 829) still pass (verified 2026-09-28).

3. **Run the full test suite**: `pytest tests/` to confirm no regressions

---

### Risk analysis

| Risk | Probability | Impact | Mitigation |
| --- | --- | --- | --- |
| **Call ordering issue**: calling `on_document_closed` only after updating `app.docs = kept` may cause LSP internal state to desync from actual documents | Low | Medium | In the code, call `on_document_closed` **before** assigning `app.docs = kept`, consistent with the `close_tab()` pattern |
| **`run_worker` async scheduling issue**: multiple `run_worker` calls may be deferred by the scheduler | Low | Low | `close_tab()` uses the same `group="lsp-sync"` pattern; Textual's worker groups ensure in-group tasks execute in order |
| **Empty folder / folder with no open tabs deletion**: `closed_docs` is empty, skip the notification loop | Low | No impact | The `if closed_docs:` guard correctly handles the edge case |
| **Interface compatibility**: `EditorSession`/`Editor` use concrete types (`LspManager`, etc.), no `AppProtocol`; `run_worker` provided by Textual | Very low | Low | `interfaces.py` deleted, `AppProtocol` forbidden by architecture guard (verified 2026-09-28) |

---

### Follow-up suggestions

1. **Unified entry point for LSP close notification:** Consider extracting the "close multiple documents and notify LSP" logic into a private method on `YateApp` (e.g. `_close_docs_with_lsp_notification(docs)`), shared by `close_tab()` and `apply_delete()`, to avoid the two implementations drifting apart.

2. **Diagnostics cleanup verification:** After the fix, observe in real use whether the LSP diagnostics panel correctly clears the diagnostics for the affected files when deleting a folder, as an end-to-end validation.

3. **Same-family issue investigation:** Suggest checking whether `apply_rename` in `app_features/explorer.py` (lines 98–118) also needs LSP notification — a rename should `didClose` the old URI before `didOpen` the new URI; the current implementation appears to only update `doc.path` without notifying LSP.

---
