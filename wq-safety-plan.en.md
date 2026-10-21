# :wq Data-Loss Residual Fix Plan

> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: the document's self-description matches the code artifacts.

>

> - **Issue 1**: `yate/app_features/commands.py::_wq` now only calls `host.quit()` (with **no `force=True`**) when `host.doc.modified` is still False after `save_document()`, relying on `quit()`'s internal unified interception of all dirty buffers (vim E37 semantics) — unsaved changes in other tabs will not be silently discarded.

> - **Issue 2**: The two `except` blocks in `save_document()` and `_do_save_as()` in `yate/app.py` both now cover `except (OSError, UnicodeError)`; when encoding is not representable it goes through `message("save failed: ...", kind="error")`, the buffer stays in memory, and the process does not crash.

> - Tests: The `:wq` cases in `tests/test_app_textual.py` (including multi-tab dirty and cp1252 + emoji encoding failure) are covered.

> Goal: Fix two similar data-loss paths not covered by the previous `:wq` guard fix — **unsaved changes in other tabs being silently discarded**, and **Unicode encoding error crashes**.

>

> Principle: Minimal changes, local fixes, aligned with the existing `quit(force)` semantics and except pattern.

---

## 1. Current Facts (Code Evidence)

| # | Fact | Evidence |
|---|------|------|
| F1 | `_wq` calls `save_document()` first, then after the `doc.modified` guard it calls **`app.quit(force=True)`** | [commands.py:61](../yate/app_features/commands.py#L61) |
| F2 | `quit(force=False)` has a built-in multi-tab dirty interception: `any(doc.modified for doc in self.docs)` → prompts `:q! to quit anyway`; **but `force=True` skips all of this** | ](../../yate/app.py#L1605-L1610) |
| F3 | The except in `save_document()` only covers `OSError`, **not `UnicodeError`** | ](../../yate/app.py#L543) `except OSError as exc:` |
| F4 | `_do_save_as()` likewise only catches `OSError` | ](../../yate/app.py#L565) `except OSError as exc:` |
| F5 | `Document.save()` internally calls `self.path.write_text(text, encoding=self.encoding, newline="\n")`; **when the buffer contains characters the current file encoding cannot represent, it raises `UnicodeEncodeError`** (`UnicodeError` subclass → `ValueError` subclass, not an `OSError`) | ](../../yate/editor_core/document.py#L102) |
| F6 | File encoding is sniffed by `Document.open`, with candidate set `utf-8 → locale → cp1252`; **cp1252/gbk files containing emoji (😀), CJK extension-region characters, etc. will inevitably trigger UnicodeEncodeError** | ](../../yate/editor_core/document.py#L51-L60) |
| F7 | `run_command` has no fallback; any uncaught exception enters Textual's crash handler → process terminates (user work is lost) | ](../../yate/app.py#L1546-L1563) (confirmed in previous review) |
| F8 | Of the 5 `:wq` tests added in the current commit, **two mock quit and assert `quit_calls == [True]`** (force=True) — after fixing Issue 1 the assertions must be updated in sync | [changes.diff:75](../changes.diff) `assert quit_calls == [True]` (two places, approx. line 75 and line 190) |
| F9 | The `doc.modified` guard in `_wq` only covers the **current doc**, and is completely unaware of other tabs' dirty state | [commands.py:59](../yate/app_features/commands.py#L59) |

## 2. Root Cause Analysis

### Issue 1: `:wq` silently discards unsaved changes in other tabs

**Root cause:** `_wq` uses `quit(force=True)`, bypassing the built-in multi-tab dirty interception in `quit()`.

Control flow (current):

```

:wq → save_document() → current doc becomes clean

    → doc.modified == False → guard passes

    → quit(force=True) → any(dirty)? skipped → exit()

    → dirty buffers in other tabs are silently discarded

```

Control flow (vim `:wq` semantics):

```

:wq → save current buffer

    → if other buffers dirty → report E37 "No write since last change" → do not exit

    → user must explicitly :q! to discard / save separately then exit

```

**Fix strategy:** Change `quit(force=True)` to `quit(force=False)`, i.e. `quit()`. The current doc is already clean, so the `any(doc.modified ...)` inside `quit()` will only block due to other tabs — precisely aligning with vim's `:w + :q` behavior.

### Issue 2: Unicode encoding error causes crash and loss of work

**Root cause:** The except scope in `save_document()` and `_do_save_as()` only includes `OSError`, but when encoding is incompatible `write_text` raises `UnicodeEncodeError` (`ValueError` subclass; Python 3.11+ inheritance chain: `UnicodeError → ValueError → Exception`), which is not an `OSError`. The exception passes through the command handler into Textual's crash flow → process terminates → all in-memory buffers are lost.

**Fix strategy:** Expand both except blocks from `except OSError` to `except (OSError, UnicodeError)`. `UnicodeError` covers both encode and decode cases (decode is not on the save path this time, but a future path switch might reuse the same except block), giving sufficient coverage without introducing runtime mis-catching (UnicodeError is an extremely narrow exception set).

## 3. Implementation Steps

### Step 1 — commands.py: remove force

**File:** `yate/app_features/commands.py`

**Location:** line 61

**Change:**

```python

# Before:

app.quit(force=True)




# After:

app.quit()

```

No need to modify the guard — the guard still ensures the current doc is clean after save; `quit()` internally handles the dirty interception for other tabs automatically.

### Step 2 — app.py: expand the two except blocks

**File:** `yate/app.py`

**Location A:** `save_document()` line 543

```python

# Before:

except OSError as exc:




# After:

except (OSError, UnicodeError) as exc:

```

**Location B:** `_do_save_as()` line 565

```python

# Before:

except OSError as exc:




# After:

except (OSError, UnicodeError) as exc:

```

After both changes, write failures (permission, directory, encoding) uniformly go to `message("save failed: ...", kind="error")`, the buffer stays in memory, and there is no crash.

### Step 3 — Update existing tests in sync

**File:** `tests/test_app_textual.py`

The following two tests mock quit and assert `quit_calls == [True]` (force=True), and must be updated in sync to `[False]`:

| Test function | Location | Old assertion | New assertion |
|---------|------|--------|--------|
| `test_wq_saves_and_quits_when_save_succeeds` | changes.diff ~line 75 | `assert quit_calls == [True]` | `assert quit_calls == [False]` |
| `test_wq_quits_for_clean_named_buffer` | changes.diff ~line 190 | `assert quit_calls == [True]` | `assert quit_calls == [False]` |

The four tests that do not mock quit (save failed / unnamed dirty / unnamed clean / ...) are unaffected — they test the guard-blocked path, which never reaches quit regardless of force.

### Step 4 — Add Issue 1 multi-tab test

**File:** `tests/test_app_textual.py`, appended to the end of the existing `:wq` test block

**Scenario:** Two tabs are open, the current tab is clean, and another tab is dirty; `:wq` should not exit, but should prompt about unsaved changes.

```python

def test_wq_does_not_quit_when_other_tab_is_dirty(tmp_path: Path) -> None:

    """Current doc saved successfully, but another tab has unsaved

    changes. :wq must NOT force-quit — the user should be prompted to

    save/close that tab first (vim E37 semantics)."""





    async def scenario() -> None:

        saved = tmp_path / "saved.txt"

        other = tmp_path / "other.txt"

        saved.write_text("already", encoding="utf-8")

        other.write_text("pristine", encoding="utf-8")



        app = YateApp(target=saved, keymap="vim")

        async with app.run_test(size=(100, 30)) as pilot:

            await pilot.pause()

            # open second tab

            app.run_command(f"edit {other}")

            await pilot.pause()

            assert len(app.docs) >= 2

            # dirty the second tab

            await pilot.press("i", "edit", "escape")

            await pilot.pause()

            second_doc = app.doc  # after edit command, current is the second

            assert second_doc.modified



            # switch back to saved.txt (the first tab, clean)

            app.activate_doc(app.docs[0])

            assert not app.doc.modified



            quit_calls: list[bool] = []

            def _record_quit(force: bool = False) -> None:

                quit_calls.append(force)

            cast(Any, app).quit = _record_quit



            app.run_command("wq")

            await pilot.pause()



            # quit was called non-force, so internal any(dirty) check

            # fired and blocked the quit — quit_calls stays empty

            assert quit_calls == [], f"quit should have been blocked, got {quit_calls}"

            assert app.is_running



    asyncio.run(scenario())

```

### Step 5 — Add Issue 2 Unicode encoding test

**File:** `tests/test_app_textual.py`, appended after Step 4

**Scenario:** Open a cp1252-encoded file, insert an emoji, and `:wq` should report an error and stay in the editor (without crashing).

```python

def test_wq_does_not_crash_on_unicode_encode_error(tmp_path: Path) -> None:

    """When the file's detected encoding cannot represent the buffer

    content (cp1252 + emoji), :wq must surface a friendly error message

    and keep the editor alive — NOT crash via Textual's exception handler."""



    async def scenario() -> None:

        target = tmp_path / "cp1252.txt"

        # Write a file that Python's detect_encoding would sniff as cp1252

        # (contains 0x80-0xff bytes that are valid cp1252 but not UTF-8)

        target.write_bytes("caf\xe9".encode("cp1252"))  # café in cp1252

        app = YateApp(target=target, keymap="vim")

        async with app.run_test(size=(100, 30)) as pilot:

            await pilot.pause()

            # Verify encoding was sniffed as cp1252

            assert app.doc.encoding.lower().startswith("cp1252") or \

                   app.doc.encoding.lower().startswith("windows-1252")



            # Insert emoji — cp1252 cannot encode this

            await pilot.press("end")

            await pilot.pilot.paste("😀")

            await pilot.pause()

            assert app.doc.modified



            app.run_command("wq")

            await pilot.pause()



            # Must still be running — save failed, editor alive

            assert app.is_running

            assert app.doc.modified  # buffer untouched

            assert "save failed" in _message_text(app) or "Unicode" in _message_text(app)



    asyncio.run(scenario())

```

## 4. Change Summary

| # | File | Location | Change type | Line |
|---|------|------|---------|------|
| 1 | `yate/app_features/commands.py` | `_wq` function | Remove `force=True` | 61 |
| 2 | `yate/app.py` | `save_document()` | except expanded to `(OSError, UnicodeError)` | 543 |
| 3 | `yate/app.py` | `_do_save_as()` | except expanded to `(OSError, UnicodeError)` | 565 |
| 4 | `tests/test_app_textual.py` | `test_wq_saves_and_quits_when_save_succeeds` | Assertion `[True] → [False]` | ~75 |
| 5 | `tests/test_app_textual.py` | `test_wq_quits_for_clean_named_buffer` | Assertion `[True] → [False]` | ~190 |
| 6 | `tests/test_app_textual.py` | End of `:wq` test block | New multi-tab dirty test | New |
| 7 | `tests/test_app_textual.py` | End of `:wq` test block | New Unicode crash test | New |

**Estimated change size:** ~3 lines of production code; ~130 lines of tests (2 new cases + 2 minor assertion tweaks).

## 5. Verification Strategy

1. Run all 7 `test_wq_*` tests, which must pass (original 5 + new 2 + 2 assertion tweaks).

2. Run the full pytest suite to ensure no regressions.

3. Manual smoke test:

   - Open two tabs, tab B dirty, run `:wq` from tab A → should prompt unsaved changes.

   - Open a cp1252 file (Windows Notepad saved as ANSI), paste an emoji, `:w` → should see save failed, editor session does not crash.

   - Normal file saved normally → behavior unchanged.

## 6. Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|------|------|------|
| `quit()` non-force blocks scenarios it shouldn't in some edge cases (e.g. `:wq` on welcome page) | Extremely low | Low | A clean buffer's `modified` is always False; `any()` only blocks dirty tabs |
| `UnicodeError` catch scope too broad | Extremely low | Low | UnicodeError has only two subclasses, UnicodeEncodeError / UnicodeDecodeError; the save path only raises the former; even if the latter is caught it still fits the "friendly save-failure prompt" semantics |
| After `activate_doc` switches in the Step 4 multi-tab test, the current doc reference is misaligned | Low | Low | The test saves the `app.docs[0]` reference, and activate uses that reference rather than the index, avoiding index invalidation caused by tab count changes |

Plan contents:

**Issue 1 — `:wq` silently discards other tabs' dirty buffers**

- commands.py:61 change `quit(force=True)` to `quit()`

- Let `quit()`'s built-in `any(doc.modified ...)` interception take effect, aligning with vim E37 semantics

- The two mock-quit test assertions sync from `[True] → [False]`

- Add a multi-tab dirty scenario test

**Issue 2 — UnicodeError crash loses work**

- app.py:543 (save_document) and app.py:565 (_do_save_as) both change `except OSError` → `except (OSError, UnicodeError)`

- Cover scenarios where cp1252/gbk files cannot encode characters such as emoji

- Add a cp1252 + emoji save test, verifying no crash and a friendly prompt remains

**Total change size:** 3 lines of production code; ~130 lines of tests (2 new cases + 2 minor assertion tweaks)
