# Code Review Fix Plan (atomic save / undo cap / dirty flag / desired column / workspace trust)

> **Implementation status (verified 2026-09-23): ✅ All implemented (Issues 1–7 + regression fix,
> 4 commits).**
>
> | Commit | Content |
> |---|---|
> | `05106d5` `fix(editor-core)` | Issues 1/2/3/6/7: atomic save, undo cap, O(1) dirty flag, logging for swallowed exceptions, symlink-cycle protection |
> | `5190225` `fix(editor-core)` | Fix for the `undo_redo` smoke regression introduced by the first version of Issue 3 (undo weight aligned with edit count) |
> | `b0d154d` `feat(editor-core)` | Issue 4: desired column for vertical movement |
> | `a89a720` `feat(extensions)` | Issue 5: workspace trust gating for project extensions (`:trust`) |
>
> Final verification: pyright strict zero diagnostics · pytest 628 passed / 15 skipped ·
> smoke 651/651 checks (62/62 scenarios).

> Source: the 2026-09-23 full-project code review (security → architecture → business logic →
> docs), fixes ordered by severity. Principles: minimal changes, no breaking of layer boundaries
> (`architecture-boundaries.md` R1–R11), and a regression test for every item.

---

## Issue 1 — `Document.save()` is not an atomic write (High, data integrity)

### Current state and root cause

`save()` in [document.py](../../yate/editor_core/document.py) uses
`self.path.write_bytes(data)` to write directly: it first truncates the original file, then
writes the new content. If the process crashes, power is lost, or the disk fills mid-write →
**the original file is destroyed and only half the new content is written**. The author already
guarded against an encoding error throwing mid-write (`encode` happens before touching disk), but
not against an I/O interruption. vim / VS Code both use temp + rename.

### Fix strategy (temp + `os.replace` atomic replacement)

```python
# Before:
self.path.write_bytes(data)

# After:
tmp = self.path.with_name(self.path.name + ".yate-tmp")
try:
    tmp.write_bytes(data)
    os.replace(tmp, self.path)
except BaseException:
    tmp.unlink(missing_ok=True)   # 失败时清理临时文件
    raise
```

- `os.replace` is atomic on the same volume; on crash the original file is either intact or
  holds the new content;
- Encoding errors still throw before touching disk (`data = text.encode(self.encoding)` runs
  first);
- The temp file lives in the same directory as the target, guaranteeing the same volume
  (`os.replace` does not silently degrade across volumes).

### Tests

- `test_save_is_atomic_and_leaves_no_temp_file`: save semantics + no `.yate-tmp` residue;
- `test_failed_save_keeps_previous_contents`: an encoding failure does not destroy the original
  file.

---

## Issue 2 — The undo stack has no depth cap (Medium, unbounded memory growth)

### Current state and root cause

Every edit in [buffer.py](../../yate/editor_core/buffer.py) pushes a full
`_Snapshot(tuple(self.lines))` and never evicts. A long session on a 100k-line file: hundreds of
KB resident per keystroke, memory grows without bound.

### Fix strategy

Add a public constant `MAX_UNDO_STEPS = 1000`; `_commit` evicts the oldest step beyond the cap:

```python
self._undo.append(_Edit(before, after, kind, weight))
if len(self._undo) > MAX_UNDO_STEPS:
    del self._undo[0]
```

### Tests

- `test_undo_stack_is_capped`: exactly 1000 steps are retained.

---

## Issue 3 — `doc.modified` does an O(full-text) comparison on every keystroke (Medium, performance)

### Current state and root cause

`modified` in [document.py](../../yate/editor_core/document.py) uses
`get_text() != self._saved_text`: executed on every `refresh_ui → refresh_status` and per doc in
the tab bar, large files join the full text multiple times per keystroke.

### Fix strategy (edit count + exact fallback, a two-layer verdict)

1. `TextBuffer.content_edits`: content change +1, undo −1, redo +1;
   `Document` records the count at save time; `modified` compares counts first (O(1));
2. **When counts do not match, fall back to an exact line-tuple comparison** — covering edges
   that a count cannot express in principle, such as "the save landed in the middle of a
   coalesced step" or "the undo stack was truncated"; always a ground truth, with no full-text
   join allocation.

```python
@property
def modified(self) -> bool:
    if self.buffer.content_edits == self._saved_edits:
        return False
    return tuple(self.buffer.lines) != self._saved_lines
```

### Regression and second fix (`5190225`)

The first, count-only version was caught by the smoke scenario `undo_redo`
(`clean_after_undo` expected False, got True): consecutive typing is **coalesced** into a single
undo step (typing 5 characters = count +5), so one undo only subtracts 1 and the count can never
return to the save point.

**Fix:** `_Edit` gained a `weight` field (the number of line changes folded into that step,
accumulated across coalesced typing); undo/redo adjust the count by `edit.weight`, aligning with
the actual number of reverted changes; the two-layer verdict in `Document.modified`
(count fast path + exact fallback) is unchanged.

### Tests

- `test_modified_tracks_undo_back_to_saved_state`: non-coalesced edits return exactly to the
  save point (including going dirty past the save point and redoing back to clean);
- `test_modified_with_coalesced_typing_since_creation`: a mirror of the smoke path
  (type → undo → redo);
- `test_modified_when_save_lands_inside_coalesced_step`: the fallback path when the save lands
  mid-coalesced-step;
- `test_cursor_only_edits_do_not_mark_document_modified`: pure cursor movement does not mark
  dirty.

---

## Issue 4 — Vertical movement loses the desired column (Medium, editor semantics)

### Current state and root cause

`move_up`/`move_down` in [buffer.py](../../yate/editor_core/buffer.py) directly call
`set_cursor((r, c))`: once the column is clamped by a short line, it is **lost forever** —
moving down from column 80 through a 10-character line and then down again leaves the cursor at
10 rather than returning to 80. vim / VS Code both have the desired-column semantics.

### Fix strategy (`_goal_col` tracking + clearing on every path)

- `TextBuffer` gains private state `_goal_col`: vertical movement targets the remembered column
  (the first move in a continuous sequence falls back to the current column), restored after
  `set_cursor` clamps;
- **Clear points** (to prevent stale goal columns from resurrecting): `set_cursor` (covering
  horizontal movement, home/end, mouse clicks, explicit keymap positioning), `_commit` (content
  edits), `_restore` (undo/redo), `set_text`, `mark_content_changed` (extensions mutating lines
  directly), `select_all`.

```python
def move_down(self, select: bool = False) -> None:
    r, c = self.cursor
    goal = self._goal_col if self._goal_col is not None else c
    if r < len(self.lines) - 1:
        r += 1
    self.set_cursor((r, goal), select)
    self._goal_col = goal   # set_cursor 会清除；此处恢复以维持连续追踪
```

### Tests

- The goal column survives crossing a short line;
- Horizontal movement resets it; edits reset it;
- With `select=True` (shift+arrows) the selection extends correctly as well.

---

## Issue 5 — Extensions silently auto-load from the CWD (Medium, supply chain / arbitrary code execution)

### Current state and root cause

`load_startup_extensions` in [extensions.py](../../yate/services/extensions.py) unconditionally
loads every `.py` under `Path.cwd() / "extensions"`: starting `yate` in any repo containing a
malicious `extensions/` directory executes arbitrary code — exactly why VS Code introduced
Workspace Trust. yaterc is similar (project rc auto-discovery), but that is a vimrc-style design
stated explicitly in the docs; `./extensions` loading silently has no such notice.

### Fix strategy (trust list + explicit `:trust` confirmation)

**Product decision**: do not use a first-run confirmation dialog (it would interrupt the TUI
startup flow); adopt "skip at startup + message-bar hint + explicit load via `:trust`".

1. Add [trust.py](../../yate/services/trust.py) (an L0 leaf service): the trust list lives in
   `~/.yate/trusted_workspaces`, one resolved absolute path per line, `#` comments allowed;
   removing the line revokes trust;
2. At startup, project `./extensions` loads **only in a trusted workspace**; if untrusted, skip
   and hint
   `extensions: skipped untrusted <path> (run :trust to load them)`;
3. Add the `:trust` command (`Editor.trust_cwd_extensions`): records trust and loads
   immediately; idempotent (the loader dedupes by resolved path, repeated runs only report the
   newly loaded count);
4. **Boundary**: rc-declared paths, `--ext` / `--ext-dir`, and `~/.yate/extensions` are explicit
   user actions and are not gated — the only thing gated is code brought in by the passive act
   of "opening a repo".

### Docs

- `yate/docs/extensions.en/zh.md`: add a "Workspace trust（:trust）" section, and mark the gate
  at step 3 of the load order;
- `yate/docs/yaterc.en/zh.md`: note the trust requirement where default directory scanning is
  described.

### Tests

- `tests/test_trust.py`: store read/write, roundtrip (`.` spelling resolves to the same
  directory), idempotent append, comment/blank-line skipping;
- `tests/test_extensions.py`: untrusted skip (with the hint message) / load after trust;
- `tests/test_app_textual.py::test_disabled_extensions_skip_bundled_not_project_dir` becomes a
  two-path case: untrusted skip + load after `:trust` + the store file persisted.

---

## Issue 6 — Six `except Exception: pass` silently swallow exceptions (Low)

### Current state and root cause

Isolating failures is correct, but the logs on the shutdown path are the only means of diagnosing
problems like "why did the LSP not shut down cleanly", violating project rule §4.5 (no silent
exception swallowing).

### Fix strategy (keep isolation, add logging)

| File | Location | Handling |
|---|---|---|
| [editor.py](../../yate/editor.py) | extension teardown | `log.exception` (module logger already exists) |
| [manager.py](../../yate/editor_lsp/manager.py) | LSP server stop | `log.exception("server %s failed to stop", name)` |
| [extensions.py](../../yate/services/extensions.py) | load failure | `log.exception` |
| [pty_proc.py](../../yate/editor_term/pty_proc.py) | PTY shutdown | add a module logger (wired to `yate.logs.tracing`, silent by default) |
| [fonts.py](../../yate/services/fonts.py) | backup/write-back | add a module logger |

All loggers go through `tracing.get_logger(__name__)`: zero output by default, so normal session
behavior is unchanged; diagnosable once `yate_trace` is enabled.

---

## Issue 7 — `walk_files` does not guard against symlink cycles (Low)

### Current state and root cause

`walk_files` in [workspace.py](../../yate/services/workspace.py) uses `is_dir()` (following
symlinks), so a cycle like `ln -s . loop` causes infinite recursion (the 5000-file cap does not
stop a pure directory cycle).

### Fix strategy

`walk_files` does not descend into symlinked directories:

```python
if child.is_dir() and not child.is_symlink():
    stack.append(child)
```

### Tests

- `test_walk_files_does_not_follow_symlinked_directories`: auto-skips on Windows without
  privileges (Symlinks require admin/developer mode).

---

## Change list summary (4 commits, 11 + 3 + 2 + 10 = 20 files cumulative)

| Commit | Production code | Tests | Docs |
|---|---|---|---|
| `05106d5` | document.py / buffer.py / editor.py / manager.py / extensions.py / pty_proc.py / fonts.py / workspace.py | test_editor_core.py / test_workspace_filter.py | — |
| `5190225` | buffer.py / document.py | test_editor_core.py | — |
| `b0d154d` | buffer.py | test_editor_core.py | — |
| `a89a720` | trust.py (new) / extensions.py / editor.py / commands.py | test_trust.py (new) / test_extensions.py / test_app_textual.py | extensions.en/zh.md / yaterc.en/zh.md |

## Verification strategy (executed)

1. `python -m pyright yate/ tests/ tools/` → zero diagnostics (hard gate);
2. `python -m pytest tests/ -q` → 628 passed, 15 skipped (platform-dependent);
3. `python -m tools.smoke_test run` → 651/651 checks, 62/62 scenarios;
4. The smoke regression `undo_redo` was introduced by the first version of Issue 3 and fixed by
   `5190225` — confirming the smoke suite's value in guarding dirty-flag semantics.

## Risk assessment

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| `.yate-tmp` temp file left behind on crash | Low | Low | Fixed name, visible in the same directory, overwritten by the next save; no doc mention needed |
| Undo truncated to 1000 steps, older steps no longer undoable | Very low | Low | vim defaults to 1000; industry convention |
| Cost of the `modified` exact fallback on large files | Low | Low | Only triggers when counts mismatch (the instant dirty flips), far below the old per-keystroke full-text join |
| `_goal_col` stale after extensions mutate lines directly | Very low | Low | `mark_content_changed` already clears it |
| Trust gating changes existing user workflows (project extensions no longer load silently) | Medium | Low | The startup message clearly points to `:trust`; one confirmation is permanent; the behavior change is recorded in the CHANGELOG |
---
