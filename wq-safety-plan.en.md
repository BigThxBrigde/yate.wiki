
# :wq Data-Loss Residue Fix Plan

> **Implementation status (verified 2026-09-22): ✅ Implemented (both Issue 1 and Issue 2 are fixed).**
>
> - **Issue 1**: `yate/app_features/commands.py::_wq` now calls `host.quit()` only when
>   `host.doc.modified` is still false after `save_document()`
>   (**without `force=True`**), letting the unified interception of all dirty
>   buffers inside `quit()` take effect (vim E37 semantics) —
>   unsaved changes in other tabs are no longer silently discarded.
> - **Issue 2**: both except blocks in `save_document()` and `_do_save_as()`
>   in `yate/app.py` have been widened to `except (OSError, UnicodeError)`;
>   when a character cannot be represented in the file's encoding, it goes to
>   `message("save failed: ...", kind="error")`, the buffer stays in memory, no crash.
> - Tests: the `:wq` cases in `tests/test_app_textual.py` (including multi-tab dirty and
>   cp1252 + emoji encoding failure) already cover this.

> Goal: fix two more data-loss paths of the same kind that the earlier `:wq` guard fix
> did not cover — **dirty buffers in other tabs being silently discarded**, and
> **crashes caused by Unicode encoding errors**.
>
> Principle: minimal change, local fix, aligned with the existing `quit(force)`
> semantics and the existing except pattern.

---

## 1. Current Facts (Code Evidence)

| # | Fact | Evidence |
|---|------|------|
| F1 | `_wq` calls `save_document()` first, and after the `doc.modified` guard it calls **`app.quit(force=True)`** | [commands.py:61](../yate/app_features/commands.py#L61) |
| F2 | `quit(force=False)` has built-in multi-tab dirty interception: `any(doc.modified for doc in self.docs)` → prompts `:q! to quit anyway`; **but `force=True` skips all of this** | [app.py:1605-1610](../yate/app.py#L1605-L1610) |
| F3 | The except of `save_document()` only covers `OSError` and **does not catch `UnicodeError`** | [app.py:543](../yate/app.py#L543) `except OSError as exc:` |
| F4 | `_do_save_as()` likewise only catches `OSError` | [app.py:565](../yate/app.py#L565) `except OSError as exc:` |
| F5 | `Document.save()` internally calls `self.path.write_text(text, encoding=self.encoding, newline="\n")`, and **raises `UnicodeEncodeError` when the buffer contains characters that the file's encoding cannot represent** (`UnicodeError` subclass → `ValueError` subclass, not part of `OSError`) | [document.py:102](../yate/editor_core/document.py#L102) |
| F6 | File encoding is sniffed and fixed by `Document.open`; the candidate set is `utf-8 → locale → cp1252`; **cp1252/gbk files containing emoji (😀) or CJK extension characters will inevitably trigger UnicodeEncodeError** | [document.py:51-60](../yate/editor_core/document.py#L51-L60) |
| F7 | `run_command` has no fallback; any uncaught exception enters the Textual crash handler → process terminates (user's work lost) | [app.py:1546-1563](../yate/app.py#L1546-L1563) (confirmed in the previous review round) |
| F8 | Of the 5 new `:wq` tests added by the current commit, **two mock quit and assert `quit_calls == [True]`** (force=True) — after Issue 1 is fixed, these assertions must be updated in sync | [changes.diff:75](../changes.diff) `assert quit_calls == [True]` (two places, around line 75 and line 190) |
| F9 | The `doc.modified` guard in `_wq` only covers the **current doc** and is entirely unaware of other tabs' dirty state | [commands.py:59](../yate/app_features/commands.py#L59) |

## 2. Root-Cause Analysis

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
    → if other buffers are dirty → report E37 "No write since last change" → do not exit
    → user must explicitly :q! to discard / save each before quitting
```

**Fix strategy:** change `quit(force=True)` to `quit(force=False)`, i.e. plain `quit()`. The current doc is already clean, so the internal `any(doc.modified ...)` in `quit()` will only block because of other tabs — semantics precisely aligned with vim's `:w + :q` behavior.

### Issue 2: Unicode encoding error causes a crash and lost work

**Root cause:** the except scope of `save_document()` and `_do_save_as()` only contains `OSError`, but `write_text` raises `UnicodeEncodeError` (a `ValueError` subclass; Python 3.11+ inheritance chain: `UnicodeError → ValueError → Exception`) when the encoding is incompatible — it is not part of `OSError`, so the exception escapes the command handler into the Textual crash flow → the process terminates → all in-memory buffers are lost.

**Fix strategy:** widen both excepts from `except OSError` to `except (OSError, UnicodeError)`. `UnicodeError` covers both encode and decode errors (decode is not in the save path this time, but a future path may reuse the same except block), which is sufficient coverage without introducing false runtime catches (UnicodeError is an extremely narrow exception family).

## 3. Implementation Steps

### Step 1 — commands.py: drop force

**File:** `yate/app_features/commands.py`

**Location:** line 61

**Change:**
```python
# Before:
app.quit(force=True)

# After:
app.quit()
```

No change needed to the guard — the guard still ensures the current doc is clean after save; `quit()` internally takes care of dirty interception for other tabs automatically.

### Step 2 — app.py: widen both excepts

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

After both changes, a failed write to disk (permissions, directory, encoding) uniformly reaches `message("save failed: ...", kind="error")`, the buffer stays in memory, and there is no crash.

### Step 3 — Update existing tests in sync

**File:** `tests/test_app_textual.py`

The following two tests mock quit and assert `quit_calls == [True]` (force=True); they must be changed to `[False]` in sync:

| Test function | Location | Old assertion | New assertion |
|---------|------|--------|--------|
| `test_wq_saves_and_quits_when_save_succeeds` | changes.diff ~line 75 | `assert quit_calls == [True]` | `assert quit_calls == [False]` |
| `test_wq_quits_for_clean_named_buffer` | changes.diff ~line 190 | `assert quit_calls == [True]` | `assert quit_calls == [False]` |

The four tests that do not mock quit (save failure / unnamed dirty / unnamed clean / ...) are unaffected — they test guard-blocked paths, which never reach quit regardless of force.

### Step 4 — Add Issue 1 multi-tab test

**File:** `tests/test_app_textual.py`, appended at the end of the existing `:wq` test block

**Scenario:** two tabs are open, the current tab is clean, the other tab is dirty; `:wq` must not quit, but should report unsaved changes.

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

**Scenario:** open a cp1252-encoded file, insert an emoji; `:wq` should report an error and stay in the editor (no crash).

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

## 4. Change List Summary

| # | File | Location | Change type | Line |
|---|------|------|---------|------|
| 1 | `yate/app_features/commands.py` | `_wq` function | remove `force=True` | 61 |
| 2 | `yate/app.py` | `save_document()` | widen except to `(OSError, UnicodeError)` | 543 |
| 3 | `yate/app.py` | `_do_save_as()` | widen except to `(OSError, UnicodeError)` | 565 |
| 4 | `tests/test_app_textual.py` | `test_wq_saves_and_quits_when_save_succeeds` | assertion `[True] → [False]` | ~75 |
| 5 | `tests/test_app_textual.py` | `test_wq_quits_for_clean_named_buffer` | assertion `[True] → [False]` | ~190 |
| 6 | `tests/test_app_textual.py` | end of the `:wq` test block | add multi-tab dirty test | new |
| 7 | `tests/test_app_textual.py` | end of the `:wq` test block | add Unicode crash test | new |

**Estimated change size:** ~3 lines of production code; ~130 lines of tests (2 new cases + 2 assertion tweaks).

## 5. Verification Strategy

1. Run all 7 `test_wq_*` tests; all must pass (original 5 + new 2, after the 2 assertion tweaks)
2. Run the full pytest suite to ensure no regression
3. Manual smoke:
   - Open two tabs with tab B dirty, run `:wq` from tab A → should report unsaved changes
   - Open a cp1252 file (saved as ANSI in Windows Notepad), paste an emoji, `:w` → should show save failed, with the editing session not crashing
   - Normal files save normally → behavior unchanged

## 6. Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|------|------|------|
| Non-force `quit()` blocks a scenario that should not be blocked in some edge case (e.g. `:wq` on the welcome page) | Very low | Low | A clean buffer's `modified` is always False; `any()` only blocks dirty tabs |
| `UnicodeError` catch scope is too broad | Very low | Low | UnicodeError has only two subclasses, UnicodeEncodeError / UnicodeDecodeError; the save path only raises the former; even if the latter is caught, it fits the "friendly save-failed message" semantics |
| After activate_doc switching in the Step 4 multi-tab test, the current doc reference is misaligned | Low | Low | The test saves a reference to `app.docs[0]` and activates with that reference rather than an index, avoiding index invalidation when the tab count changes |

Plan contents:

**Issue 1 — `:wq` silently discarding other tabs' dirty buffers**
- commands.py:61 change `quit(force=True)` to `quit()`
- Let the built-in `any(doc.modified ...)` interception in `quit()` take effect, aligning with vim E37 semantics
- The two tests that mock quit get their assertions changed in sync from `[True] → [False]`
- Add a multi-tab dirty scenario test

**Issue 2 — UnicodeError crash and lost work**
- app.py:543 (save_document) and app.py:565 (_do_save_as): both `except OSError` → `except (OSError, UnicodeError)`
- Covers the scenario of writing emoji and other unencodable characters to cp1252/gbk files
- Add a cp1252 + emoji save test, verifying no crash and a friendly message

**Total change size:** 3 lines of production code; ~130 lines of tests (2 new cases + 2 assertion tweaks)
---
