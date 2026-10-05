# Plan: Read-Only Option and Command (issue IKHAD5)


> **Implementation status**: ✅ Implemented — verified in full on 2026-10-05: documentation self-statement is consistent with code artifacts.



Gitee issue [IKHAD5](https://gitee.com/jermaine/yate/issues/IKHAD5) requests adding read-only capability to yate:


1. CLI option `--readonly`: `yate path/to/file --readonly` opens the file as read-only; **only valid for file arguments, not directory arguments**.

2. ex command `:set readonly=true` / `:set readonly=false` toggles the read-only state of the current document.



Confirmed semantics with the user: **editing forbidden + saving forbidden** (VS Code-style read-only: input/delete/paste/undo and all other edits are intercepted with a status-bar hint; `:w`/`:saveas` refuse to write to disk).



Branch: `issues/readonly-opt-impl` (already exists, local = origin, is an ancestor of master: 0 ahead / 130 behind).



## II. Architecture Design


### State and Interception Surfaces


Single source of truth for the read-only flag: `TextBuffer.read_only: bool` (L0, `yate/editor_core/buffer.py`). All write paths ultimately converge on `TextBuffer`'s public mutation methods, which are intercepted uniformly at L0 and raise `BufferReadOnlyError`; user-visible feedback is given uniformly at the three L3 dispatch/entry points.



```mermaid

flowchart TD

    subgraph Setting the read-only state

        CLI["cli.py --readonly"] --> APP["YateApp(readonly=...)"] --> ED["Editor.startup_readonly"]

        ED --> OT["_open_target(): is the argument a file?"]

        OT -->|file| S1["doc.buffer.read_only = True"]

        OT -->|dir| SKIP["ignored (per issue)"]

        CMD[":set readonly=true/false"] --> SR["Editor.set_readonly()"] --> S2["session.doc.buffer.read_only = True/False"]

    end

    subgraph Interception points (L0 guardrail)

        S1 --> BUF["TextBuffer public mutation methods<br/>_ensure_writable() → raise BufferReadOnlyError"]

        S2 --> BUF

    end

    subgraph User feedback (L3 capture)

        KEY["keypress (input/vim operation/action/completion accept)"] --> HK["Editor.handle_key() try/except"]

        PAL["command palette / extension triggers action"] --> EA["Editor.execute_action() try/except"]

        HK --> BUF

        EA --> BUF

        SAVE[":w / :saveas"] --> PS["pre-check read_only → reject"]

        REP["find & replace commit"] --> PR["pre-check read_only → reject"]

    end

    BUF -->|raise| MSG["message('buffer is read-only ...', warn)"]

    PS --> MSG

    PR --> MSG

```



### Interception Coverage Matrix


| Write path | Entry | Interception method |
|---|---|---|
| Keypress input (vsc typing `keymaps/base.py:277`, vim `keymaps/vim.py:183`), action-table editing, completion accept | `Editor.handle_key` | try/except + message, return True (key consumed, per R10) |
| Command palette / extension bridge directly triggering action | `Editor.execute_action` (editor.py:643) | try/except + message |
| Save `:w` / save-as unnamed | `Editor.save_document` (:510) / `_submit_save_as` (:538) | pre-check + message |
| Find & replace single/all (`SearchEngine.replace_one/replace_all`, editor.py:916 area) | replace prompt commit handler | handler pre-check + message; two methods in search.py additionally raise defensively at top (prevent mid-way corruption from "edit line first, then commit") |
| Extension API (`insert_text`/`replace_range`/`set_text`) | extension calls L0 method | L0 raises, surfaced via extension's existing error channel; extension docs add a note |
| Out-of-band direct edit `buffer.lines` + `mark_content_changed()` | extension contract | **not intercepted** (attribute assignment cannot be intercepted, an existing contract), documented |


### Architecture Compliance Checklist


- Flag placed on L0 `TextBuffer`: pure data + self-contained behavior, no UI dependency; `Document`/`EditorSession`/`EditorView` structure unchanged (status bar reads `buf.read_only`).

- No new Protocol / TYPE_CHECKING / Any; all dependency directions point downward (editor.py → editor_core existing imports, only adding the exception class import).

- R10: after `handle_key` catches, `return True`, no secondary dispatch.

- `:set readonly` granularity = current active document (same granularity as `:set filetype`, reusing the setter+message+refresh_ui pattern of `set_filetype` (editor.py:1073)); split panes share the same `Document`, synchronized automatically.



## III. Implementation Steps


### Phase 0 — worktree Preparation and Merge


1. `git worktree add <worktree> issues/readonly-opt-impl`

2. `git -C <worktree> merge master` → expect fast-forward to `a0a416c` (branch is an ancestor of master, zero conflicts).

3. Prepare the interpreter inside the worktree (aligning with yate-refine-arch's existing practice): if `.venv` does not exist, create it and `pip install -e .`. **Do not** reinstall the main repo's `.venv` to point at the worktree (an editable install resolves `yate` back to the main repo code, so tests would target the wrong object).

4. Move this plan document into the worktree's `.trae/documents/` (committed with the branch, following the repo's docs(plans) convention).


Acceptance: `git -C <worktree> log --oneline -1` = a0a416c; `git status` clean; `.venv\Scripts\python.exe -m pytest tests/ -q` all green (post-merge baseline).



### Phase 1 — L0 Read-Only Guardrail (editor_core)


Files: `yate/editor_core/buffer.py`, `yate/editor_core/search.py`, `yate/editor_core/__init__.py`


1. `buffer.py` top: define `class BufferReadOnlyError(Exception)` (with docstring: raised when a mutation is rejected on a read-only buffer).

2. `TextBuffer.__init__` add keyword argument `read_only: bool = False`, stored as `self.read_only`.

3. Add private method `_ensure_writable(self) -> None`: when `read_only` is true, `raise BufferReadOnlyError("buffer is read-only")`.

4. Explicitly call `_ensure_writable()` at the entry of the following **public mutation methods** (internal helpers `_delete_range`/`_apply_text` are not guarded — they are only called by already-guarded methods):

   `set_text`, `undo`, `redo`, `insert_text`, `replace_range`, `delete_selection`, `delete_backward`, `delete_forward`, `indent_selection`, `outdent_selection`, `delete_lines`, `duplicate_line`, `move_line`, `join_lines`, `delete_to_line_start`, `paste` (`insert_newline`/`insert_tab`/`paste` are indirectly covered via `insert_text`; public entries still add a defensive line).

   `mark_content_changed` is **not** guarded (see interception matrix).

5. `search.py`: at the start of `replace_one` (~:110) and `replace_all` (~:115) add the same `buffer._ensure_writable()` check (reusing the exception, to prevent failure mid-way after snapshot→direct line edit→commit).

6. `editor_core/__init__.py` export `BufferReadOnlyError`.


Acceptance: `pyright yate/` zero diagnostics; `pytest tests/test_editor_core.py tests/test_session.py -q` all green.



### Phase 2 — L3/L4 Semantic Wiring


Files: `yate/editor.py`, `yate/app.py`, `yate/cli.py`, `yate/commands.py`, `yate/prompt_completion.py`


1. `Editor.__init__` (:87) add `readonly: bool = False` keyword argument, stored as `self.startup_readonly` (docstring notes: only affects the startup file argument).

2. `_open_target` (:348): the two file branches (including the "create new if not exists" branch) take the doc returned by `_open_document`, and when non-None and `startup_readonly`, set `doc.buffer.read_only = True` and `log.info("opened read-only: %s", path)`; the directory branch is untouched.

3. `Editor.handle_key` (:641, end of method body) wrap the whole body in `try/except BufferReadOnlyError` → `self.message("buffer is read-only (toggle with :set readonly=false)", kind="warn")` + `return True`.

4. `Editor.execute_action` (:643) likewise wrap in try/except → message + `return True`.

5. `save_document` (:510) start: `if doc.buffer.read_only: self.message("cannot save: buffer is read-only", kind="warn"); return`; `_submit_save_as` (:538) same pre-check.

6. Find & replace commit handler (locate the method in editor.py:916 around the `replace_all` call and the single-replace branch): at start pre-check `read_only` → message + return.

7. Add `Editor.set_readonly(self, value: bool) -> None` (modeled on `set_filetype` :1073: set `session.doc.buffer.read_only`, `message(f"readonly: {'on' if value else 'off'}", kind="ok")`, `self.refresh_ui()`).

8. `YateApp.__init__` (app.py:79) add `readonly: bool = False`, forwarded to `Editor(...)`.

9. `cli.py`: `build_parser` add `--readonly` (store_true, help notes it is only valid for file arguments); the two `YateApp(...)` calls in `main` (diag :308 and normal run :320) both pass `readonly=args.readonly`.

10. `commands.py` `_set` (:125): add `elif key == "readonly":` branch — strictly validate value (true/on/1/yes → True; false/off/0/no → False; otherwise warn), call `editor.set_readonly(val)`; update the usage hint text and the `reg("set", ...)` (:198) description accordingly.

11. `prompt_completion.py`: `_SET_OPTIONS` (:21) add `"readonly"`; in the value-completion branch add `elif key == "readonly": vals = ("true", "false")` (modeled on show_hidden :76).


Acceptance: `pyright yate/ tests/` zero diagnostics; `pytest tests/test_cli.py tests/test_prompt_completion.py tests/test_app_textual.py -q` all green.



### Phase 3 — L2 Status Bar Indicator


Files: `yate/editor_view/icons.py`, `yate/editor_view/statusbar.py`


1. `icons.py` add `LOCK = "\uf023"` (Nerd Font lock glyph, same family as existing icons).

2. `statusbar.py` `refresh_status`: when `buf.read_only`, append the `LOCK` marker next to the document name / modification dot (DOT :125-126) (prominent color, e.g. `t.yellow`/`t.red`), and count its width into the budget calculation at :107-110 (same method as `dot_cells`).


Acceptance: pyright zero diagnostics; use textual-pilot smoke test to assert the lock marker appears on the status bar when read-only.



### Phase 4 — Testing and Documentation


Tests (new/extended):


| File | Content |
|---|---|
| `tests/test_editor_core.py` | read_only defaults to False; ctor argument takes effect; assert guard methods each raise `BufferReadOnlyError` and content/`content_edits`/undo stack are unchanged; editable after clearing; `replace_one`/`replace_all` raise and buffer is not partially modified |
| `tests/test_cli.py` | `build_parser` parses `--readonly` (default False / set True) |
| `tests/test_prompt_completion.py` | `:set ` key completion includes readonly; `:set readonly=` value completion true/false |
| `tests/test_app_textual.py` (or new pilot case) | pilot: after `:set readonly=true` input is ineffective and status bar shows lock; `:set readonly=false` restores; `--readonly` startup file typing is ineffective, `:w` shows rejection |
| `tools/smoke_test/scenarios/view.py` (~:101, `:set` matrix) | add message assertions for readonly=true/false rows |


Documentation (when implementing, locate the manual/changelog bilingual files via the actual load path in `yate/editor_view/manual.py`):


- User manual en/zh: add `--readonly` to the CLI options table; add `readonly=true|false` to the `:set` options section.

- changelog en/zh: append this feature per the existing entry format.

- `yate/docs/extensions.en.md` / `extensions.zh.md`: buffer API table note "mutation methods on a read-only buffer raise `BufferReadOnlyError`; `mark_content_changed` is not restricted".

- `yaterc.en/zh.md` **unchanged** (readonly does not enter yaterc, it is a pure runtime switch).


Acceptance: `.venv\Scripts\python.exe -m pyright yate/ tests/` zero diagnostics; `.venv\Scripts\python.exe -m pytest tests/ -q` all green (run at the worktree root, using the worktree's own .venv).



### Phase 5 — Commit (English conventional, see git-commit-message rule)


Suggested split (adjust as needed, do not push):


1. `feat(editor-core): guard buffer mutations behind a read-only flag`

2. `feat(editor): add --readonly startup flag and :set readonly option` (editor/app/cli/commands/completion/statusbar)

3. `test(editor): cover the read-only buffer, command and startup flows`

4. `docs: document the readonly option in manual, changelog and extension notes`



## IV. Edge Cases


- `--readonly` + directory argument → ignored, no error (issue says "invalid").

- `--readonly` + non-existent file path → new buffer is read-only from creation; user can `:set readonly=false` to unlock (consistent, predictable behavior).

- Read-only interception does not corrupt the undo stack or coalescing (interception happens before any snapshot).

- The welcome page and ordinary new buffers are never affected by `--readonly`.

- Split panes share the same Document → read-only state syncs across panes, as expected.

- Extension out-of-band `lines` editing channel keeps its existing contract (cannot be intercepted), documented.



## V. Review Handling Record (2026-09-26)


### 5.1 Local Review (self-check before PR; commits 8b6b1b4, d960a08)


| Issue | Handling |
|---|---|
| `statusbar.refresh_status`'s `name_budget` missed subtracting `lock_cells`: when read-only + long filename truncation, the right block overflowed by 2 columns and was clipped | Added the subtraction to the budget; added a 100-char filename pilot test as an anchor |
| `Editor.set_readonly` docstring said "Toggle" but actually sets by explicit value; manual en/zh had the same flaw | Unified the three places to "set/Set" |
| `Editor._open_readonly` docstring claimed unnamed/welcome no-op cases (that path is unreachable) | Rewrote docstring to the actual case (this method was later refactored away and deleted in 5.2 blocker 1) |
| `Editor.execute_action` did not document the "returns True when an action is rejected due to read-only" contract (R10-related) | Added docstring note |
| vim `i/I/a/A` still entered INSERT on a read-only buffer (then warned per key), inconsistent with `o/O` entry rejection | Added a pre-check at the insert entry branch of `_handle_normal` (`keymaps/vim.py:381`) raising `BufferReadOnlyError` (aligns with vim E21); 6 single tests |
| Extension docs did not note that `doc.save()` direct call bypasses read-only | Added a note first; with 5.2 improvement 6 tightened to guardrail semantics (see below) |


### 5.2 Gitee PR #24 Review (1 blocker + 8 improvements; commits 1f82fae, dd47be0)


| # | Review comment | Handling |
|---|---|---|
| Blocker1 | `--readonly` only affects the startup file argument; documents opened later in the session do not inherit it | Adopted approach (a): sink the flag into `_open_document` / `_open_document_async` (the convergence point of all open paths), so newly opened documents always inherit; reuse `session.is_open` detection — reopening an already-unlocked document does not re-lock it; `_open_readonly` deleted; manual en/zh changed to session semantics |
| Improve1 | `execute_action` did not refresh UI after catching | Added `refresh_ui()` (a rejected action may have moved the cursor before raising) |
| Improve2 | Status bar `name_budget` missed subtracting `lock_cells` | Already fixed by 5.1 commit 8b6b1b4 (review was based on an old HEAD); verified equivalent in scope |
| Improve3 | Save-rejection text misled users into overwriting the source after unlock; lacked a proper "save as" exit | Text now guides to `:saveas`; added `:saveas` command and `Editor.save_as` (did not exist before); `_submit_save_as` unlocks a read-only buffer before writing, and rolls back on write failure (vim `:sav` semantics); manual en/zh adds `:saveas` line and command quick-reference |
| Improve4 | readonly and show_hidden boolean parsing conventions diverged | `commands.py` extracted module-level `_TRUTHY` / `_FALSY` + `_parse_bool` shared; show_hidden illegal values changed from silently treated as False to a warning |
| Improve5 | `accept_completion` and keypress path handling were asymmetric | Added `refresh_ui()`; popup already closed before writing to buffer, no state residue |
| Improve6 | `Document.save()` could be directly called by extensions to bypass read-only | Review suggested "document in docs"; actually tightened to an L0 guardrail: raises `BufferReadOnlyError` when read-only; extension docs note changed to "clear the flag first then persist (as `:saveas` does)" |
| Improve7 | `icons.py` comment glyphs lost (review tool did not render Nerd Font glyphs) | Restored `# <glyph> (description)` convention via script (PLUG/LOCK, verified by repr) |
| Improve8 | Tests hardcoded `"\uf023"` and status bar text concatenation was duplicated | Assertions changed to reference `icons.LOCK`; added `_status_strip` helper |


### 5.3 Deviations and Additional Findings


- `:saveas` is a newly added command for this task (prerequisite of improvement 3). The first-version description text contained a fuzzy subsequence `t-h-e-m-e`, causing an extra match when typing "theme" in the command palette and failing the existing `filtered_count == 1` assertion; the description was rewritten to text without that subsequence.

- 3 new tests added: session-level inheritance (including reuse without re-locking), `:saveas` save-as unlock (source file untouched), and `Document.save` L0 guardrail; status bar assertions share the `_status_strip` helper.

- changelog still not hand-edited: generated by tooling from git history, refreshed uniformly in the release process.



### 5.4 Gate (measured, 2026-09-26)


- `python -m pyright yate/ tests/ tools/`: 0 errors, 0 warnings, 0 informations

- `python -m pytest tests/ -q`: 1239 passed, 7 skipped in 201.67s (pytest 9.1.1's `-q` no longer outputs a summary line; count obtained via `-o addopts=""` cross-check)

- `python -m pytest tests/test_architecture.py -q`: 13 passed

- Commit chain: cfd9d12 → 3799aa3 → 944c0a5 → ed4f924 (initial) → c3fcd6f (merged to master) → 8b6b1b4 → d960a08 (local review) → 1f82fae → dd47be0 (PR review) → this section (docs)
