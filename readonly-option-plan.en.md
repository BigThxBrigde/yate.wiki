# Plan: Read-only option and command (issue IKHAD5)

## 1. Background

Gitee issue [IKHAD5](https://gitee.com/jermaine/yate/issues/IKHAD5) asks yate to gain read-only capability:

1. CLI option `--readonly`: files opened via `yate path/to/file --readonly` are read-only; **effective only for file arguments, ignored for directory arguments**.
2. ex command `:set readonly=true` / `:set readonly=false` toggles the current document's read-only state.

Semantics confirmed with the user: **no editing + no saving** (VS Code-style read-only: typing/deletion/paste/undo and every other edit is intercepted with a status-bar hint, and `:w`/`:saveas` refuse to write to disk).

Branch: `issues/readonly-opt-impl` (already exists, local = origin, an ancestor of master: 0 ahead / 130 behind).

## 2. Architecture design

### State and interception surface

The single source of truth for the read-only flag: `TextBuffer.read_only: bool` (L0, `yate/editor_core/buffer.py`). All write paths ultimately funnel into `TextBuffer`'s public mutation methods, where L0 intercepts uniformly and raises `BufferReadOnlyError`; user-visible feedback is given uniformly at the three dispatch/entry points in L3.

```mermaid
flowchart TD
    subgraph Setting the read-only state
        CLI["cli.py --readonly"] --> APP["YateApp(readonly=...)"] --> ED["Editor.startup_readonly"]
        ED --> OT["_open_target(): is the argument a file?"]
        OT -->|file| S1["doc.buffer.read_only = True"]
        OT -->|dir| SKIP["ignore (per the issue)"]
        CMD[":set readonly=true/false"] --> SR["Editor.set_readonly()"] --> S2["session.doc.buffer.read_only = True/False"]
    end
    subgraph Interception points (L0 guardrails)
        S1 --> BUF["TextBuffer public mutation methods<br/>_ensure_writable() → raise BufferReadOnlyError"]
        S2 --> BUF
    end
    subgraph User feedback (caught in L3)
        KEY["keystrokes (typing/vim actions/action/completion accept)"] --> HK["Editor.handle_key() try/except"]
        PAL["command palette / extension-triggered action"] --> EA["Editor.execute_action() try/except"]
        HK --> BUF
        EA --> BUF
        SAVE[":w / :saveas"] --> PS["pre-check read_only → refuse"]
        REP["find-and-replace commit"] --> PR["pre-check read_only → refuse"]
    end
    BUF -->|raise| MSG["message('buffer is read-only ...', warn)"]
    PS --> MSG
    PR --> MSG
```

### Interception coverage matrix

| Write path | Entry point | Interception method |
|---|---|---|
| Key input (vsc typing `keymaps/base.py:277`, vim `keymaps/vim.py:183`), action-table edits, completion accept | `Editor.handle_key` | try/except + message, return True (key consumed, honoring R10) |
| Command palette / extension bridge directly triggering an action | `Editor.execute_action` (editor.py:643) | try/except + message |
| Saving `:w` / save-as for unnamed buffers | `Editor.save_document` (:510) / `_submit_save_as` (:538) | pre-check + message |
| Find-and-replace single/all (`SearchEngine.replace_one/replace_all`, around editor.py:916) | the replace prompt bar's commit handler | handler pre-check + message; the two methods in search.py additionally raise defensively at the top (preventing "mutate the line first, then commit" mid-way corruption) |
| Extension API (`insert_text`/`replace_range`/`set_text`) | extensions calling L0 methods | L0 raises; surfaced through the extension's existing error channel; noted in the extensions docs |
| Out-of-band direct mutation of `buffer.lines` + `mark_content_changed()` | extension contract | **not intercepted** (attribute assignment cannot be intercepted; an existing contract), documented |

### Architecture compliance checklist

- The flag lives in L0 `TextBuffer`: pure data + self-contained behavior, no UI dependency; `Document`/`EditorSession`/`EditorView` structures untouched (the status bar only reads `buf.read_only`).
- No new Protocol / TYPE_CHECKING / Any; all dependency directions point downward (editor.py → existing editor_core imports, only the exception class import added).
- R10: after `handle_key` catches, `return True`, no secondary dispatch.
- `:set readonly` granularity = the current active document (same granularity as `:set filetype`, reusing the setter+message+refresh_ui pattern of `set_filetype` (editor.py:1073)); split panes share the same `Document` and stay in sync automatically.

## 3. Implementation steps

### Phase 0 — worktree preparation and merge

1. `git worktree add D:\Programming\yate-readonly-opt-impl issues/readonly-opt-impl`
2. `git -C D:\Programming\yate-readonly-opt-impl merge master` → expected fast-forward to `a0a416c` (the branch is an ancestor of master, zero conflicts).
3. Prepare an interpreter inside the worktree (following the established practice of yate-refine-arch): if `D:\Programming\yate-readonly-opt-impl\.venv` does not exist, create it and `pip install -e .`. **Do not** re-point the main repo's `.venv` at the worktree (an editable install would resolve `yate` back to the main repo's code, so tests would test the wrong object).
4. Move this plan document into the worktree's `.trae/documents/` (committed with the branch, following the repo's docs(plans) convention).

Acceptance: `git -C <worktree> log --oneline -1` = a0a416c; `git status` clean; `.venv\Scripts\python.exe -m pytest tests/ -q` all green (post-merge baseline).

### Phase 1 — L0 read-only guardrails (editor_core)

Files: `yate/editor_core/buffer.py`, `yate/editor_core/search.py`, `yate/editor_core/__init__.py`

1. At the top of `buffer.py`, define `class BufferReadOnlyError(Exception)` (with a docstring: raised when a read-only buffer refuses mutation).
2. `TextBuffer.__init__` gains a keyword argument `read_only: bool = False`, stored as `self.read_only`.
3. New private method `_ensure_writable(self) -> None`: raises `BufferReadOnlyError("buffer is read-only")` when `read_only` is true.
4. Explicitly call `_ensure_writable()` at the entry of the following **public mutation methods** (internal helpers `_delete_range`/`_apply_text` are excluded — they are only called by already-guarded methods):
   `set_text`, `undo`, `redo`, `insert_text`, `replace_range`, `delete_selection`, `delete_backward`, `delete_forward`, `indent_selection`, `outdent_selection`, `delete_lines`, `duplicate_line`, `move_line`, `join_lines`, `delete_to_line_start`, `paste` (`insert_newline`/`insert_tab`/`paste` are covered indirectly via `insert_text`, but the public entries get a defensive line too).
   `mark_content_changed` is **excluded** (see the interception matrix).
5. `search.py`: `replace_one` (around :110) and `replace_all` (:115) add an equivalent `buffer._ensure_writable()` check at the top (reusing the exception, preventing failure only mid-way through snapshot→direct line mutation→commit).
6. `editor_core/__init__.py` exports `BufferReadOnlyError`.

Acceptance: `pyright yate/` zero diagnostics; `pytest tests/test_editor_core.py tests/test_session.py -q` all green.

### Phase 2 — L3/L4 semantic wiring

Files: `yate/editor.py`, `yate/app.py`, `yate/cli.py`, `yate/commands.py`, `yate/prompt_completion.py`

1. `Editor.__init__` (:87) gains the keyword argument `readonly: bool = False`, stored as `self.startup_readonly` (docstring notes: applies only to the startup file argument).
2. `_open_target` (:348): in both file branches (including the "create if missing" branch), take the doc returned by `_open_document`; if it is not None and `startup_readonly` is set, do `doc.buffer.read_only = True` and `log.info("opened read-only: %s", path)`; the directory branch is untouched.
3. Wrap the whole body of `Editor.handle_key` (the method ending at :641) in `try/except BufferReadOnlyError` → `self.message("buffer is read-only (toggle with :set readonly=false)", kind="warn")` + `return True`.
4. `Editor.execute_action` (:643) gets the same try/except → message + `return True`.
5. At the top of `save_document` (:510): `if doc.buffer.read_only: self.message("cannot save: buffer is read-only", kind="warn"); return`; `_submit_save_as` (:538) gets the same pre-check.
6. Find-and-replace commit handlers (locate the method containing the `replace_all` call around editor.py:916 and the single-replace branch): pre-check `read_only` at the top → message + return.
7. New `Editor.set_readonly(self, value: bool) -> None` (modeled on `set_filetype` :1073: set `session.doc.buffer.read_only`, `message(f"readonly: {'on' if value else 'off'}", kind="ok")`, `self.refresh_ui()`).
8. `YateApp.__init__` (app.py:79) gains `readonly: bool = False`, passed through to `Editor(...)`.
9. `cli.py`: `build_parser` gains `--readonly` (store_true, help notes it applies only to file arguments); both `YateApp(...)` call sites in `main` (diag :308 and the normal run :320) pass `readonly=args.readonly`.
10. `commands.py` `_set` (:125): a new `elif key == "readonly":` branch — strict value validation (true/on/1/yes → True; false/off/0/no → False; anything else warns), calling `editor.set_readonly(val)`; also update the usage hint text and the `reg("set", ...)` (:198) description.
11. `prompt_completion.py`: `_SET_OPTIONS` (:21) gains `"readonly"`; the value-completion branch gains `elif key == "readonly": vals = ("true", "false")` (modeled on show_hidden :76).

Acceptance: `pyright yate/ tests/` zero diagnostics; `pytest tests/test_cli.py tests/test_prompt_completion.py tests/test_app_textual.py -q` all green.

### Phase 3 — L2 status bar indicator

Files: `yate/editor_view/icons.py`, `yate/editor_view/statusbar.py`

1. `icons.py` gains `LOCK = "\uf023"` (Nerd Font lock glyph, same family as existing icons).
2. `statusbar.py` `refresh_status`: when `buf.read_only`, append a `LOCK` marker next to the document name/modification dot (DOT :125-126) in a prominent color (e.g. `t.yellow`/`t.red`), and count its width in the budget computation at :107-110 (same method as `dot_cells`).

Acceptance: pyright zero diagnostics; a textual-pilot smoke test asserting the lock marker appears in the status bar when read-only.

### Phase 4 — Tests and documentation

Tests (new/extended):

| File | Content |
|---|---|
| `tests/test_editor_core.py` | read_only defaults to False; ctor argument takes effect; guarded methods each assert raising `BufferReadOnlyError` with content/`content_edits`/undo stack unchanged; editable again after clearing; `replace_one`/`replace_all` raise and the buffer is not partially modified |
| `tests/test_cli.py` | `build_parser` parses `--readonly` (default False / set True) |
| `tests/test_prompt_completion.py` | `:set ` key completion includes readonly; `:set readonly=` value completion offers true/false |
| `tests/test_app_textual.py` (or new pilot cases) | pilot: after `:set readonly=true`, typing characters has no effect and the status bar shows the lock; `:set readonly=false` restores; starting with `--readonly` on a file, typing has no effect and `:w` reports refusal |
| `tools/smoke_test/scenarios/view.py` (the :set matrix around :101) | add message assertions for readonly=true/false rows |

Documentation (at implementation time, locate the manual/changelog bilingual files via the actual load path in `yate/editor_view/manual.py`):

- User manual en/zh: the CLI options table gains `--readonly`; the `:set` options section gains `readonly=true|false`.
- changelog en/zh: append this feature following the existing entry format.
- `yate/docs/extensions.en.md` / `extensions.zh.md`: the buffer API table notes "mutation methods on a read-only buffer raise `BufferReadOnlyError`; `mark_content_changed` is unrestricted".
- `yaterc.en/zh.md` **unchanged** (readonly does not go into yaterc; it is a pure runtime switch).

Acceptance: `.venv\Scripts\python.exe -m pyright yate/ tests/` zero diagnostics; `.venv\Scripts\python.exe -m pytest tests/ -q` all green (run from the worktree root, using the worktree's own .venv).

### Phase 5 — Commits (English conventional, see the git-commit-message rules)

Suggested split (adjust as needed, no push):

1. `feat(editor-core): guard buffer mutations behind a read-only flag`
2. `feat(editor): add --readonly startup flag and :set readonly option` (editor/app/cli/commands/completion/statusbar)
3. `test(editor): cover the read-only buffer, command and startup flows`
4. `docs: document the readonly option in manual, changelog and extension notes`

## 4. Edge cases

- `--readonly` + a directory argument → ignored, no error (the issue says "no effect").
- `--readonly` + a non-existent file path → the new buffer is read-only; the user can unlock with `:set readonly=false` (consistent, predictable behavior).
- Read-only interception does not break the undo stack or coalescing (interception happens before any snapshot).
- The welcome page and ordinary new buffers are never affected by `--readonly`.
- Split panes share the same Document → the read-only state syncs across panes, as expected.
- The extension out-of-band channel that mutates `lines` directly keeps its existing contract (cannot be intercepted), documented.

## 5. Review handling record (2026-09-26)

### 5.1 Local review (pre-PR self-check; commits 8b6b1b4, d960a08)

| Issue | Handling |
|---|---|
| `statusbar.refresh_status`'s `name_budget` failed to subtract `lock_cells`: with read-only + a long truncated filename the right block overflowed 2 columns and got clipped | budget fixed; new 100-character-filename pilot test anchors it |
| `Editor.set_readonly` docstring said "Toggle" but it actually sets an explicit value; manual en/zh had the same problem | all three places changed to "set/Set" |
| `Editor._open_readonly`'s docstring claimed an unnamed/welcome no-op case (that path was unreachable) | docstring rewritten to the actual behavior (the method was later removed by the 5.2 blocker-1 refactor) |
| `Editor.execute_action` did not document the contract "returns True when an action is refused due to read-only" (R10 related) | docstring added |
| vim `i/I/a/A` still entered INSERT on a read-only buffer (warning on each subsequent key), inconsistent with `o/O` entry refusal | the insert entry branch of `_handle_normal` (`keymaps/vim.py:381`) pre-checks at entry and raises `BufferReadOnlyError` (aligned with vim E21); unit tests for all 6 keys |
| Extension docs did not note that `doc.save()` called directly bypasses read-only | note added first; then tightened to guardrail semantics by 5.2 improvement 6 (see below) |

### 5.2 Gitee PR #24 review (1 blocker + 8 improvements; commits 1f82fae, dd47be0)

| # | Review comment | Handling |
|---|---|---|
| Blocker 1 | `--readonly` only affected the startup file argument; documents opened later in the session did not inherit it | Adopted option (a): the flag moved down into `_open_document` / `_open_document_async` (the convergence point of all open paths), so all newly opened documents inherit it; `session.is_open` reuse detection — reopening an unlocked document does not re-lock; `_open_readonly` removed; manual en/zh changed to session semantics |
| Improvement 1 | `execute_action` did not refresh the UI after catching | added `refresh_ui()` (a refused action may have moved the cursor before raising) |
| Improvement 2 | The status bar's `name_budget` failed to subtract `lock_cells` | already fixed by 5.1 commit 8b6b1b4 (the review was based on an older HEAD); verified the reasoning is equivalent |
| Improvement 3 | The save-refusal message misled users into overwriting the source file after unlocking; no proper "save as" exit existed | message now guides to `:saveas`; new `:saveas` command and `Editor.save_as` (previously non-existent); `_submit_save_as` unlocks a read-only buffer before writing and rolls back on write failure (vim `:sav` semantics); manual en/zh gains the `:saveas` row and command quick reference |
| Improvement 4 | readonly and show_hidden had diverging boolean parsing conventions | `commands.py` extracts module-level `_TRUTHY` / `_FALSY` + `_parse_bool` shared by both; show_hidden's invalid values changed from silently treating as False to warning |
| Improvement 5 | `accept_completion` handled asymmetrically versus the keystroke path | added `refresh_ui()`; the popup is already closed before the buffer is written, no state residue |
| Improvement 6 | `Document.save()` could be called directly by extensions to bypass read-only | the review suggested "document it"; actually tightened to an L0 guardrail: raise `BufferReadOnlyError` when read-only; the extension doc note changed to "clear the flag before persisting (`:saveas` does exactly this)" |
| Improvement 7 | `icons.py` comment glyphs lost (the review tool does not render Nerd Font glyphs) | a script restored the `# <glyph> (description)` convention (PLUG/LOCK, verified via repr) |
| Improvement 8 | Tests hard-coded `"\uf023"` and status-bar text assembly was duplicated | assertions now reference `icons.LOCK`; new `_status_strip` helper |

### 5.3 Deviations and additional findings

- `:saveas` is a new command added in this round (a prerequisite of improvement 3). The first version's description text contained the fuzzy subsequence `t-h-e-m-e`, causing the command palette to match one extra entry for the input "theme" and breaking the existing `filtered_count == 1` assertion; the description was rewritten without that subsequence.
- 3 new tests: session-level inheritance (including no-re-lock on reuse), `:saveas` save-as unlock (source file untouched), and the `Document.save` L0 guardrail; status-bar assertions share the `_status_strip` helper.
- The changelog is still not hand-edited: it is generated from git history by a tool and refreshed uniformly during the release process.

### 5.4 Gates (measured, 2026-09-26)

- `python -m pyright yate/ tests/ tools/`: 0 errors, 0 warnings, 0 informations
- `python -m pytest tests/ -q`: 1239 passed, 7 skipped in 201.67s (pytest 9.1.1's `-q` no longer prints a summary line; the counts were re-verified via `-o addopts=""`)
- `python -m pytest tests/test_architecture.py -q`: 13 passed
- Commit chain: cfd9d12 → 3799aa3 → 944c0a5 → ed4f924 (initial) → c3fcd6f (merged into master) → 8b6b1b4 → d960a08 (local review) → 1f82fae → dd47be0 (PR review) → this section (docs)
