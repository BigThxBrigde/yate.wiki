# Code Review Remediation Plan (Atomic Save / undo Cap / Dirty Flag / Desired Column / Workspace Trust)



> **Implementation Status**: ✅ Implemented — full verification on 2026-10-05: documentation self-statement consistent with code artifacts.

>

> | Commit | Content |
> |---|---|
> | `05106d5` `fix(editor-core)` | Issue 1/2/3/6/7: atomic save, undo cap, O(1) dirty flag, swallow-exception logging, symlink loop guard |
> | `5190225` `fix(editor-core)` | Issue 3 initial regression fix for `undo_redo` smoke (undo weight aligned with edit count) |
> | `b0d154d` `feat(editor-core)` | Issue 4: vertical move desired column |
> | `a89a720` `feat(extensions)` | Issue 5: workspace trust gating for project extensions (`:trust`) |
>

> Final verification: pyright strict zero diagnostics · pytest 628 passed / 15 skipped · smoke 651/651 checks (62/62 scenarios).



> Source: 2026-09-23 full-project code review (security → architecture → business logic → docs), fixes sorted by severity. Principles: minimal change, no violation of layering boundaries (`architecture-boundaries.md` R1–R11), each item with regression test.



---



## Issue 1 — `Document.save()` Non-Atomic Write (High, Data Integrity)



### Current State and Root Cause



[document.py](../../yate/editor_core/document.py) `save()` uses `self.path.write_bytes(data)` for direct write: truncates the original file first then writes new content. Process crash, power loss, or disk-full mid-write → **original file corrupted, new content only half-written**. The author already guards against encoding errors raised mid-way (encode first then write to disk), but not against I/O interruption. vim / VS Code both use temp + rename.



### Fix Strategy (temp + `os.replace` atomic replace)



```python

# Before:

self.path.write_bytes(data)



# After:

tmp = self.path.with_name(self.path.name + ".yate-tmp")

try:

    tmp.write_bytes(data)

    os.replace(tmp, self.path)

except BaseException:

    tmp.unlink(missing_ok=True)   # clean up temp file on failure

    raise

```



- `os.replace` is atomic on the same volume; on crash the original file is either intact or fully new;
- encoding errors are still raised before touching disk (`data = text.encode(self.encoding)` first);
- temp file in same directory as target, guaranteeing same volume (`os.replace` won't degrade across volumes).



### Tests



- `test_save_is_atomic_and_leaves_no_temp_file`: save semantics + no `.yate-tmp` residue;
- `test_failed_save_keeps_previous_contents`: encoding failure doesn't destroy original file.



---



## Issue 2 — undo Stack Has No Depth Cap (Medium, Unbounded Memory Growth)



### Current State and Root Cause



[buffer.py](../../yate/editor_core/buffer.py) on every edit `_Snapshot(tuple(self.lines))` pushes a full snapshot onto the stack and never evicts. For a 100k-line file in a long session: each keystroke holds hundreds of KB resident, memory grows unbounded.



### Fix Strategy



Add public constant `MAX_UNDO_STEPS = 1000`; `_commit` evicts oldest step when over limit:



```python

self._undo.append(_Edit(before, after, kind, weight))

if len(self._undo) > MAX_UNDO_STEPS:

    del self._undo[0]

```



### Tests



- `test_undo_stack_is_capped`: exactly 1000 steps retained.



---



## Issue 3 — `doc.modified` O(full text) Comparison per Keystroke (Medium, Performance)



### Current State and Root Cause



[document.py](../../yate/editor_core/document.py) `modified` uses `get_text() != self._saved_text`: executed per `refresh_ui → refresh_status` and per-doc in the tab bar, large files join full text multiple times per keystroke.



### Fix Strategy (Edit Counting + Precise Fallback, Two-Layer Check)



1. `TextBuffer.content_edits`: content change +1, undo −1, redo +1; `Document` records the count at save time, `modified` compares count first (O(1));
2. **When counts mismatch, fall back to precise line-tuple comparison** — covers edges that counting fundamentally cannot express such as "save lands inside a coalesced step" and "undo stack truncation"; always the ground truth, and no full-text join allocation.



```python

@property

def modified(self) -> bool:

    if self.buffer.content_edits == self._saved_edits:

        return False

    return tuple(self.buffer.lines) != self._saved_lines

```



### Regression and Secondary Fix (`5190225`)



The initial pure-counting scheme was caught by smoke scenario `undo_redo` (`clean_after_undo` expected False but got True): consecutive typing is **coalesced** into one undo step (typing 5 chars = count +5), one undo only −1, count never returns to save point.



**Fix:** `_Edit` gains a `weight` field (number of line changes folded into that step, accumulated for coalesced typing); undo/redo adjust the count by `edit.weight`, aligned with the actual number of changes reverted; `Document.modified`'s two-layer check (count fast path + precise fallback) is preserved.



### Tests



- `test_modified_tracks_undo_back_to_saved_state`: non-coalesced edits precisely return to save point (includes crossing save point to dirty, redo back to clean);
- `test_modified_with_coalesced_typing_since_creation`: smoke path mirror (type → undo → redo);
- `test_modified_when_save_lands_inside_coalesced_step`: fallback path when save lands inside a coalesced step;
- `test_cursor_only_edits_do_not_mark_document_modified`: pure cursor moves don't mark dirty.



---



## Issue 4 — Vertical Move Loses Desired Column (Medium, Editor Semantics)



### Current State and Root Cause



[buffer.py](../../yate/editor_core/buffer.py) `move_up`/`move_down` directly `set_cursor((r, c))`: col is permanently lost after being truncated by a short line — moving down from column 80 through a 10-char line then down again, the cursor stops at 10 instead of returning to 80. vim / VS Code both have desired column semantics.



### Fix Strategy (`_goal_col` Tracking + Full-Path Clearing)



- `TextBuffer` adds private state `_goal_col`: vertical moves target the remembered column (first move in a sequence falls back to current column), `set_cursor` restores after truncation;
- **Clearing timing** (prevent stale target column from resurrecting): `set_cursor` (covers horizontal move, home/end, mouse click, keymap explicit positioning), `_commit` (content edit), `_restore` (undo/redo), `set_text`, `mark_content_changed` (extension direct line edits), `select_all`.



```python

def move_down(self, select: bool = False) -> None:

    r, c = self.cursor

    goal = self._goal_col if self._goal_col is not None else c

    if r < len(self.lines) - 1:

        r += 1

    self.set_cursor((r, goal), select)

    self._goal_col = goal   # set_cursor will clear; restore here to maintain continuous tracking

```



### Tests



- target column survives crossing short line;
- horizontal move resets; edit resets;
- `select=True` (shift+arrow) selection extension also correct.



---



## Issue 5 — Extensions Silently Auto-Loaded from CWD (Medium, Supply Chain / Arbitrary Code Execution)



### Current State and Root Cause



[extensions.py](../../yate/services/extensions.py) `load_startup_extensions` unconditionally loads all `.py` under `Path.cwd() / "extensions"`: any user who starts `yate` inside a repo containing a malicious `extensions/` directory executes arbitrary code — exactly why VS Code introduced Workspace Trust. yaterc is similar (project rc auto-discovery), but that is a vimrc-style design explicitly documented; `./extensions` silent loading has no equivalent notice.



### Fix Strategy (Trust List + `:trust` Explicit Confirmation)



**Product decision**: no first-launch confirmation dialog (would interrupt TUI startup flow); instead use "skip at startup + message bar hint + `:trust` explicit load".



1. Add [trust.py](../../yate/services/trust.py) (L0 leaf service): trust list stored at `~/.yate/trusted_workspaces`, one resolved absolute path per line, `#` comments allowed; remove the corresponding line to revoke trust;
2. At startup project `./extensions` is loaded **only in trusted workspaces**; if untrusted, skip and hint `extensions: skipped untrusted <path> (run :trust to load them)`;
3. Add `:trust` command (`Editor.trust_cwd_extensions`): record trust and load immediately; idempotent (loader dedupes by resolved path, repeated runs only report newly loaded count);
4. **Boundary**: paths declared by rc, `--ext` / `--ext-dir`, `~/.yate/extensions` are user-initiated actions, not gated — only the passive action of "opening a repo" bringing in code is gated.



### Docs



- `yate/docs/extensions.en/zh.md`: add "Workspace trust (:trust)" section, mark gating at step 3 of load order;
- `yate/docs/yaterc.en/zh.md`: mark trust requirement at default directory scan.



### Tests



- `tests/test_trust.py`: store read/write, roundtrip (`.` spelling resolves same directory), idempotent append, comment/blank-line skip;
- `tests/test_extensions.py`: untrusted skip (with hint message) / load after trust;
- `tests/test_app_textual.py::test_disabled_extensions_skip_bundled_not_project_dir` expanded to dual path: untrusted skip + load after `:trust` + store file persisted.



---



## Issue 6 — 6 `except Exception: pass` Silently Swallow Exceptions (Low)



### Current State and Root Cause



Isolating failures is correct, but the shutdown path's logs are the only means to diagnose problems like "why didn't LSP exit cleanly", violating project rule §4.5 (no silent exception swallowing).



### Fix Strategy (Keep Isolation, Add Logging)



| File | Location | Handling |
|---|---|---|
| [editor.py](../../yate/editor.py) | extension teardown | `log.exception` (existing module logger) |
| [manager.py](../../yate/editor_lsp/manager.py) | LSP server stop | `log.exception("server %s failed to stop", name)` |
| [extensions.py](../../yate/services/extensions.py) | load failure | `log.exception` |
| [pty_proc.py](../../yate/editor_term/pty_proc.py) | PTY shutdown | new module logger (wired to `yate.logs.tracing`, silent by default) |
| [fonts.py](../../yate/services/fonts.py) | backup/rewrite | new module logger |



All loggers go through `tracing.get_logger(__name__)`: zero output by default, no change to normal session behavior; diagnosable once `yate_trace` is enabled.



---



## Issue 7 — `walk_files` Doesn't Guard Against Symlink Loops (Low)



### Current State and Root Cause



[workspace.py](../../yate/services/workspace.py) `walk_files` uses `is_dir()` check (follows symlinks), loops like `ln -s . loop` cause infinite recursion (the 5000-file cap can't stop purely directory loops).



### Fix Strategy



`walk_files` doesn't descend into symlinked directories:



```python

if child.is_dir() and not child.is_symlink():

    stack.append(child)

```



### Tests



- `test_walk_files_does_not_follow_symlinked_directories`: auto-skip on Windows without privilege (Symlink requires admin/developer mode).



---



## Change Summary (4 commits, 11 + 3 + 2 + 10 = file-level cumulative 20)



| Commit | Production Code | Tests | Docs |
|---|---|---|---|
| `05106d5` | document.py / buffer.py / editor.py / manager.py / extensions.py / pty_proc.py / fonts.py / workspace.py | test_editor_core.py / test_workspace_filter.py | — |
| `5190225` | buffer.py / document.py | test_editor_core.py | — |
| `b0d154d` | buffer.py | test_editor_core.py | — |
| `a89a720` | trust.py (new) / extensions.py / editor.py / commands.py | test_trust.py (new) / test_extensions.py / test_app_textual.py | extensions.en/zh.md / yaterc.en/zh.md |



## Verification Strategy (Executed)



1. `python -m pyright yate/ tests/ tools/` → zero diagnostics (hard gate);
2. `python -m pytest tests/ -q` → 628 passed, 15 skipped (platform-dependent);
3. `python -m tools.smoke_test run` → 651/651 checks, 62/62 scenarios;
4. Smoke regression `undo_redo` introduced by Issue 3 initial version, fixed by `5190225` — confirms the protective value of the smoke suite for dirty-flag semantics.



## Risk Assessment



| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| `.yate-tmp` temp file lingering on crash | Low | Low | fixed name, visible in same dir, overwritten on next save; no doc mention needed |
| old steps unrecoverable after undo truncation to 1000 | Very low | Low | vim default 1000, industry convention |
| `modified` precise fallback overhead on large files | Low | Low | triggered only on count mismatch (instant of dirty-state flip), far below old per-keystroke full-text join |
| `_goal_col` stale after extension direct line edit | Very low | Low | cleared by `mark_content_changed` |
| trust gating changes existing user workflow (project extensions no longer silently loaded) | Medium | Low | startup message clearly directs to `:trust`; one confirmation permanent; CHANGELOG records behavior change |

---
