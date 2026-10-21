# Plan: Read-only Option and Command (issue IKHAD5)

> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: documentation self-description is consistent with code artifacts.

Gitee issue [IKHAD5](https://gitee.com/jermaine/yate/issues/IKHAD5) requires yate to add read-only capability:

1. CLI option `--readonly`: `yate path/to/file --readonly` opens the file as read-only; **only valid for file arguments, not directory arguments**.

2. ex command `:set readonly=true` / `:set readonly=false` toggles the current document's read-only state.

Confirmed with user: **block editing + block saving** (VS Code-style read-only: input/delete/paste/undo and all edits are intercepted with a status bar notice; `:w`/`:saveas` refuse to write to disk).

Branch: `issues/readonly-opt-impl` (exists, local=origin, is an ancestor of master: ahead 0 / behind 130 commits).

## 2. Architecture Design

### State and Interception Points

The single source of truth for the read-only flag: `TextBuffer.read_only: bool` (L0, `yate/editor_core/buffer.py`). All write paths converge to `TextBuffer`'s public mutation methods, intercepted uniformly at L0 which raises `BufferReadOnlyError`; user-visible feedback is given uniformly at three L3 dispatch/entry points.

```mermaid

flowchart TD

    subgraph 只读态的设置

        CLI["cli.py --readonly"] --> APP["YateApp(readonly=...)"] --> ED["Editor.startup_readonly"]

        ED --> OT["_open_target(): 参数是文件?"]

        OT -->|file| S1["doc.buffer.read_only = True"]

        OT -->|dir| SKIP["忽略（issue 规定）"]

        CMD[":set readonly=true/false"] --> SR["Editor.set_readonly()"] --> S2["session.doc.buffer.read_only = True/False"]

    end

    subgraph 拦截点（L0 护栏）

        S1 --> BUF["TextBuffer 公共变更方法<br/>_ensure_writable() → raise BufferReadOnlyError"]

        S2 --> BUF

    end

    subgraph 用户反馈（L3 捕获）

        KEY["按键（输入/vim 操作/action/补全接受）"] --> HK["Editor.handle_key() try/except"]

        PAL["命令面板 / 扩展触发 action"] --> EA["Editor.execute_action() try/except"]

        HK --> BUF

        EA --> BUF

        SAVE[":w / :saveas"] --> PS["前置检查 read_only → 拒绝"]

        REP["查找替换提交"] --> PR["前置检查 read_only → 拒绝"]

    end

    BUF -->|raise| MSG["message('buffer is read-only ...', warn)"]

    PS --> MSG

    PR --> MSG

```

### Interception Coverage Matrix

| Write path | Entry | Interception method |

|---|---|---|

| Key input (vsc typing `keymaps/base.py:277`, vim `keymaps/vim.py:183`), action table editing, completion acceptance | `Editor.handle_key` | try/except + message, returns True (key consumed, per R10) |

| Command palette / extension bridge directly triggering action | `Editor.execute_action` (editor.py:643) | try/except + message |

| Save `:w` / unnamed save-as | `Editor.save_document` (:510) / `_submit_save_as` (:538) | pre-check + message |

| Find-replace single/all (`SearchEngine.replace_one/replace_all`, around editor.py:916) | replace prompt submit handler | handler pre-check + message; search.py's two methods additionally raise defensively at top (prevents partial corruption from "modify line first then commit") |

| Extension API (`insert_text`/`replace_range`/`set_text`) | extension calls L0 method | L0 raises, surfaced via extension's existing error channel; extension docs add note |

| Out-of-band direct `buffer.lines` edit + `mark_content_changed()` | extension contract | **Not intercepted** (attribute assignment cannot be intercepted, part of existing contract), documented |

### Architecture Compliance Checklist

- The flag is placed in L0 `TextBuffer`: pure data + self-contained behavior, no UI dependency; `Document`/`EditorSession`/`EditorView` structure unchanged (status bar only reads `buf.read_only`).

- No new Protocol / TYPE_CHECKING / Any; dependency direction all downward (editor.py → editor_core existing imports, only adding exception class import).

- R10: `handle_key` returns True after catching, no secondary dispatch.

- `:set readonly` granularity = current active document (same granularity as `:set filetype`, reuses `set_filetype` (editor.py:1073) setter+message+refresh_ui pattern); split panes share the same `Document`, auto-synced.

## 3. Implementation Steps

### Phase 0 — Worktree Preparation and Merge

1. `git worktree add <worktree> issues/readonly-opt-impl`

2. `git -C <worktree> merge master` → expected fast-forward to `a0a416c` (branch is master ancestor, zero conflict).

3. Prepare interpreter in worktree (aligning with yate-refine-arch's existing practice): if `.venv` does not exist, create it and `pip install -e .`. **Must not** reinstall and point the main repo's `.venv` to the worktree (editable install resolves `yate` back to main repo code, tests would target the wrong object).

4. Move this plan document into the worktree's `.trae/documents/` (committed with the branch, per repo docs(plans) convention).

Acceptance: `git -C <worktree> log --oneline -1` = a0a416c; `git status` clean; `.venv\Scripts\python.exe -m pytest tests/ -q` all green (post-merge baseline).

### Phase 1 — L0 Read-only Guardrail (editor_core)

Files: `yate/editor_core/buffer.py`, `yate/editor_core/search.py`, `yate/editor_core/__init__.py`

1. `buffer.py` top: define `class BufferReadOnlyError(Exception)` (with docstring: raised when a read-only buffer rejects a change).

2. `TextBuffer.__init__` add keyword arg `read_only: bool = False`, stored as `self.read_only`.

3. Add private method `_ensure_writable(self) -> None`: when `read_only` is true, `raise BufferReadOnlyError("buffer is read-only")`.

4. Explicitly call `_ensure_writable()` at the entry of the following **public mutation methods** (internal helpers `_delete_range`/`_apply_text` not added, they are only called by already-guarded methods):

   `set_text`, `undo`, `redo`, `insert_text`, `replace_range`, `delete_selection`, `delete_backward`, `delete_forward`, `indent_selection`, `outdent_selection`, `delete_lines`, `duplicate_line`, `move_line`, `join_lines`, `delete_to_line_start`, `paste` (`insert_newline`/`insert_tab`/`paste` covered indirectly via `insert_text`, public entries also add one defensive line).

   `mark_content_changed` **not added** (see interception matrix).

5. `search.py`: `replace_one` (around :110) and `replace_all` (:115) add the same `buffer._ensure_writable()` check at the start (reuse exception, to prevent failure midway through snapshot→direct line edit→commit).

6. `editor_core/__init__.py` export `BufferReadOnlyError`.

Acceptance: `pyright yate/` zero diagnostics; `pytest tests/test_editor_core.py tests/test_session.py -q` all green.

### Phase 2 — L3/L4 Semantic Wiring

Files: `yate/editor.py`, `yate/app.py`, `yate/cli.py`, `yate/commands.py`, `yate/prompt_completion.py`

1. `Editor.__init__` (:87) add `readonly: bool = False` keyword arg, stored as `self.startup_readonly` (docstring notes: only affects the startup file argument).

2. `_open_target` (:348): the two file branches (including the "create if not exists" branch) take the doc returned by `_open_document`; if not None and `startup_readonly` is true, set `doc.buffer.read_only = True` and `log.info("opened read-only: %s", path)`; directory branch untouched.

3. `Editor.handle_key` (:641, at end of method body) wrap whole body in `try/except BufferReadOnlyError` → `self.message("buffer is read-only (toggle with :set readonly=false)", kind="warn")` + `return True`.

4. `Editor.execute_action` (:643) similarly wrap try/except → message + `return True`.

5. `save_document` (:510) start: `if doc.buffer.read_only: self.message("cannot save: buffer is read-only", kind="warn"); return`; `_submit_save_as` (:538) same pre-check.

6. Find-replace submit handler (locate the method containing editor.py:916 `replace_all` call and single-replace branch): add `read_only` pre-check at start → message + return.

7. Add `Editor.set_readonly(self, value: bool) -> None` (modeled on `set_filetype` :1073: set `session.doc.buffer.read_only`, `message(f"readonly: {'on' if value else 'off'}", kind="ok")`, `self.refresh_ui()`).

8. `YateApp.__init__` (app.py:79) add `readonly: bool = False`, pass through to `Editor(...)`.

9. `cli.py`: `build_parser` add `--readonly` (store_true, help notes only valid for file arguments); both `YateApp(...)` calls in `main` (diag :308 and normal run :320) pass `readonly=args.readonly`.

10. `commands.py` `_set` (:125): add `elif key == "readonly":` branch — strictly validate value (true/on/1/yes → True; false/off/0/no → False; others warn), call `editor.set_readonly(val)`; sync update usage hint text and `reg("set", ...)` (:198) description.

11. `prompt_completion.py`: `_SET_OPTIONS` (:21) add `"readonly"`; value completion branch add `elif key == "readonly": vals = ("true", "false")` (modeled on show_hidden :76).

Acceptance: `pyright yate/ tests/` zero diagnostics; `pytest tests/test_cli.py tests/test_prompt_completion.py tests/test_app_textual.py -q` all green.

### Phase 3 — L2 Status Bar Indicator

Files: `yate/editor_view/icons.py`, `yate/editor_view/statusbar.py`

1. `icons.py` add `LOCK = "\uf023"` (Nerd Font lock, same family as existing icons).

2. `statusbar.py` `refresh_status`: when `buf.read_only` is true, append `LOCK` marker next to doc name/modified dot (DOT :125-126) (prominent color, e.g. `t.yellow`/`t.red`), and include its width in the budget calc at :107-110 (same method as `dot_cells`).

Acceptance: pyright zero diagnostics; use textual-pilot smoke test asserting lock marker appears in status bar when read-only.

### Phase 4 — Tests and Documentation

Tests (new/extended):

| File | Content |

|---|---|

| `tests/test_editor_core.py` | read_only defaults False; ctor arg takes effect; guard methods each assert raising `BufferReadOnlyError` and content/`content_edits`/undo stack unchanged; editable after release; `replace_one`/`replace_all` raise and buffer not partially modified |

| `tests/test_cli.py` | `build_parser` parses `--readonly` (default False / set True) |

| `tests/test_prompt_completion.py` | `:set` key completion includes readonly; `:set readonly=` value completion true/false |

| `tests/test_app_textual.py` (or new pilot case) | pilot: after `:set readonly=true` input chars invalid and status bar has lock; `:set readonly=false` restores; `--readonly` startup file typing invalid, `:w` prompts refusal |

| `tools/smoke_test/scenarios/view.py` (around :101 `:set` matrix) | add readonly=true/false two lines message assertion |

Docs (when implementing, locate manual/changelog bilingual files by actual load path of `yate/editor_view/manual.py`):

- User manual en/zh: CLI option table add `--readonly`; `:set` options section add `readonly=true|false`.

- changelog en/zh: append this feature per existing entry format.

- `yate/docs/extensions.en.md` / `extensions.zh.md`: buffer API table note "mutation methods of a read-only buffer raise `BufferReadOnlyError`; `mark_content_changed` is not restricted".

- `yaterc.en/zh.md` **unchanged** (readonly not in yaterc, pure runtime switch).

Acceptance: `.venv\Scripts\python.exe -m pyright yate/ tests/` zero diagnostics; `.venv\Scripts\python.exe -m pytest tests/ -q` all green (run at worktree root, using worktree's own .venv).

### Phase 5 — Commit (English conventional, see git-commit-message rule)

Suggested split (adjust as needed, no push):

1. `feat(editor-core): guard buffer mutations behind a read-only flag`

2. `feat(editor): add --readonly startup flag and :set readonly option` (editor/app/cli/commands/completion/statusbar)

3. `test(editor): cover the read-only buffer, command and startup flows`

4. `docs: document the readonly option in manual, changelog and extension notes`

## 4. Edge Cases

- `--readonly` + directory argument → ignored, no error (issue states "invalid").

- `--readonly` + non-existent file path → newly created buffer is read-only; user can `:set readonly=false` to unlock (consistent, predictable behavior).

- Read-only interception does not break undo stack and coalescing (interception happens before any snapshot).

- Welcome page and normal new buffers are never affected by `--readonly`.

- Split panes share the same Document → read-only state syncs across panes, as expected.

- Extension out-of-band `lines` modification channel keeps existing contract (cannot be intercepted), documented.

## 5. Review Handling Log (2026-09-26)

### 5.1 Local Review (pre-PR self-check; commits 8b6b1b4, d960a08)

| Problem | Handling |

|---|---|

| `statusbar.refresh_status`'s `name_budget` missed subtracting `lock_cells`: read-only + long filename truncation overflows right block by 2 columns and gets clipped | budget subtraction added; added 100-char filename pilot test anchor |

| `Editor.set_readonly` docstring said "Toggle" but actually sets by explicit value; manual en/zh same issue | three places unified to "Set" |

| `Editor._open_readonly` docstring claimed unnamed/welcome no-op case (unreachable path) | docstring rewritten to actual case (this method later removed by 5.2 blocker1 refactor) |

| `Editor.execute_action` did not record "returns True when action rejected due to read-only" contract (R10 related) | docstring added |

| vim `i/I/a/A` still entered INSERT in read-only buffer (then warned per key), inconsistent with `o/O` entry rejection | `_handle_normal`'s insert entry branch (`keymaps/vim.py:381`) entry pre-check raises `BufferReadOnlyError` (vim E21 alignment); 6-key unit test |

| extension docs did not note `doc.save()` direct call bypasses read-only | first add note; with 5.2 improvement6 tightened to guardrail semantics (see below) |

### 5.2 Gitee PR #24 Review (1 blocker + 8 improvements; commits 1f82fae, dd47be0)

| # | Review comment | Handling |

|---|---|---|

| Blocker1 | `--readonly` only affects startup file argument, documents opened later in session don't inherit | adopted plan (a): flag sinks to `_open_document` / `_open_document_async` (convergence point of all open paths), newly opened documents always inherit; `session.is_open` reused for detection — reopening an unlocked document does not re-lock; `_open_readonly` removed; manual en/zh changed to session semantics |

| Improvement1 | `execute_action` didn't refresh UI after catching | added `refresh_ui()` (rejected action may have moved cursor before raising) |

| Improvement2 | status bar `name_budget` missed subtracting `lock_cells` | already fixed by 5.1 commit 8b6b1b4 (review based on old HEAD), verified equivalent |

| Improvement3 | save rejection message misleads user into overwriting source after unlock; lacks proper "save-as" exit | message changed to guide to `:saveas`; added `:saveas` command and `Editor.save_as` (didn't exist before); `_submit_save_as` for read-only buffer unlocks first then writes, rolls back on write failure (vim `:sav` semantics); manual en/zh add `:saveas` line and command quick-reference |

| Improvement4 | readonly and show_hidden boolean parsing conventions split | `commands.py` extracted module-level `_TRUTHY` / `_FALSY` + `_parse_bool` shared; show_hidden invalid value changed from silent False to warning |

| Improvement5 | `accept_completion` and key path handling asymmetric | added `refresh_ui()`; popup already closed before writing buffer, no state residue |

| Improvement6 | `Document.save()` can be directly called by extension to bypass read-only | review suggested "note in docs", actually tightened to L0 guardrail: raises `BufferReadOnlyError` when read-only; extension doc note changed to "release flag first then persist (`:saveas` does this)" |

| Improvement7 | `icons.py` comment glyph lost (review tool didn't render Nerd Font glyph) | script restored `# <glyph> (description)` convention (PLUG/LOCK two places, repr verified) |

| Improvement8 | test hardcoded `"\uf023"` and status bar text concatenation duplicated | assertion changed to reference `icons.LOCK`; added `_status_strip` helper |

### 5.3 Deviations and Additional Findings

- `:saveas` is a newly added command this time (prerequisite of improvement3). First version description text contained `t-h-e-m-e` fuzzy subsequence, causing command palette input "theme" to match one extra entry, breaking existing `filtered_count == 1` assertion; description rewritten to text without that subsequence.

- Tests added 3 cases: session-level inheritance (including reuse without re-lock), `:saveas` save-as unlock (source file untouched), `Document.save` L0 guardrail; status bar assertion shares `_status_strip` helper.

- changelog still not hand-edited: generated by tool from git history, refreshed uniformly in release process.

### 5.4 Gate (measured, 2026-09-26)

- `python -m pyright yate/ tests/ tools/`: 0 errors, 0 warnings, 0 informations

- `python -m pytest tests/ -q`: 1239 passed, 7 skipped in 201.67s (pytest 9.1.1's `-q` no longer outputs summary line, count verified via `-o addopts=""`)

- `python -m pytest tests/test_architecture.py -q`: 13 passed

- Commit chain: cfd9d12 → 3799aa3 → 944c0a5 → ed4f924 (initial) → c3fcd6f (merged into master) → 8b6b1b4 → d960a08 (local review) → 1f82fae → dd47be0 (PR review) → this section (docs)
