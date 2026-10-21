# input-assist Plan (issue IKJMQ2: Input Assistance — Auto-completion of Paired Symbols / Smart Skip / Paired Deletion / Selection Wrapping / Python Auto-indentation)

> **Implementation Status**: ✅ Implemented — full verification on 2026-10-05: the original status header "Awaiting user approval (no product code written yet)" is void; `editor_core/indentation.py`, `tests/test_input_assist.py`, and the bilingual manual §3.5 have all landed.

- **Branch / worktree**: `enh/input-assist` @ `../yate-input-assist`

- **Status**: Awaiting user approval (no product code written yet)

## I. Goals and Non-Goals

### Goals (mapped one-to-one to each issue acceptance item)

| # | issue requirement | landing point |

|---|---|---|

| G1 | Auto-complete the right symbol for `(`/`[`/`{`/`'`/`"` | `TextBuffer.type_char` |

| G2 | When the cursor is before the right symbol and the corresponding right symbol is typed again → move right by one cell only (no duplicate insertion) | `TextBuffer.type_char` |

| G3 | With the cursor between a pair of symbols, pressing Backspace → deletes both at once | `TextBuffer.delete_backward` |

| G4 | When there is a selection and a left symbol is typed → wrap the selection | `TextBuffer.type_char` |

| G5 | Python: `:` at line end + Enter → indent one level; blank lines preserved; `return`/`break` etc. get no extra indentation | `TextBuffer.insert_newline(language=…)` |

| G6 | VSC `Tab`/`Shift+Tab`, VIM `>`/`<` increase/decrease one level, applied uniformly to multiple lines, outdent never below 0 | `insert_tab` / `indent_selection` / `outdent_selection` + new VIM bindings |

| G7 | Paste does not trigger completion; read-only disables all completion and indentation logic | changes confined to the key and action paths (see §IV) |

| G8 | The auto-inserted left and right symbols = one undo node | a single `snapshot()`+`commit()` |

| G9 | Single keypress < 5ms | algorithm O(1), no new O(n) scan; dedicated benchmark test |

| G10 | Indentation unit configurable to 2/4/Tab | **already exists** `tab_width` + `use_spaces` (`yate/config.py:593-604`), this round only adds docs |

### Non-Goals (explicitly not doing)

- No lexical-state suppression (issue is explicit: it also takes effect inside strings/comments).

- No syntax-level dedent indentation (`else:`/`elif:`/`except:`/`finally:`) — issue allows V1 to defer this.

- No new yaterc option (G10 already covered by `tab_width` / `use_spaces`); leave config parsing untouched.

- No indentation rules for JS/Go/C (only leave an extension point, see §III R3).

- No changes to the input path of diffview / read-only manual view (its buffer is read-only; the guard naturally rejects).

## II. Alternative Approaches and Rejection Rationale

### R1 Pairing logic in the L2 view layer (`editor_view/editor.py`'s `on_key`) — **rejected**

- The view layer cannot get a unified entry for "key → action": printable characters are consumed in two places

  (`keymaps/base.py:307-312`'s `handle_unbound`, `keymaps/vim.py:278-280`'s `_handle_insert`),

  doing it in the view would either miss keys or duplicate implementation.

- Violates the layering responsibilities of R11/R13 (text algorithms do not belong in rendering components), and tests would need to spin up a Textual pilot, which is costly.

- Conclusion: sink the algorithm down to L0 `editor_core`; the key layer only does a one-line call replacement.

### R2 Intercept characters via Textual's `Binding` / custom widget — **rejected**

- R10 (one keypress dispatched only once) conflicts with the existing "keys belong to the dispatch layer"; moreover `EditorView` already, at

  `yate/editor_view/editor.py:288-297`, unconditionally `stop()` + `prevent_default()`, and inserting another layer would break the defense.

### R3 Language rules scattered through `buffer.py` as `if language == "python"` — **rejected**

- The issue requires "leaving room to extend to JS/Go/C". Scattered ifs cannot be extended, and `buffer.py` is already 760 lines.

- Adopt an independent leaf module `yate/editor_core/indentation.py`: symbol pairs + language rule table (dataclass),

  `buffer.py` only looks up the table. Adding a language = adding one table entry, no change to buffer.

### R4 Record the source of the "auto-inserted right symbol" during auto-completion (skip/delete only applies to self-inserted ones) — **rejected for this round**

- Would require maintaining provenance on the buffer (marked by position), which is incompatible with snapshot-based undo (`_Snapshot` only stores lines/cursor/anchor)

  ; the change surface is far larger than the benefit.

- Instead: skip/paired-deletion is decided by **character value** (the character immediately after the current cursor is the right symbol being typed).

  Deviation note: a hand-typed `)` would also be skipped (same semantics as VS Code). Recorded in the §VI risk table.

### R5 Put auto-indentation in the keymap / action layer by string concatenation — **rejected**

- `insert_newline` is an existing buffer API (called by LSP, completion acceptance, and vim insert mode); keeping indentation computation in

  the buffer keeps it consistent across all call sites; the language parameter uses a **keyword argument with a default value**, preserving existing call sites.

## III. Design

### 3.1 New L0 module `yate/editor_core/indentation.py`

```python

#: 成对符号（左 → 右），V1 对所有语言生效。

PAIRS: dict[str, str] = {"(": ")", "[": "]", "{": "}", "'": "'", '"': '"'}



@dataclass(frozen=True)

class LanguageRules:

    """一行文本对"回车后缩进"的影响。"""

    block_openers: tuple[str, ...]      # 行尾出现即开块（Python: (":",)）

    dedent_keywords: frozenset[str]     # 行首关键字：块在此结束，不额外缩进



def rules_for(language: str) -> LanguageRules: ...   # "py"/"python" → PYTHON；其余 → DEFAULT

def indent_unit(tab_width: int, use_spaces: bool) -> str: ...

def leading_indent(line: str) -> str: ...

def opens_block(rules: LanguageRules, line: str) -> bool: ...

def closes_block(rules: LanguageRules, line: str) -> bool: ...

def is_blank(line: str) -> bool: ...

def pair_for(ch: str) -> str | None: ...          # PAIRS.get

def is_pair_of(left: str, right: str) -> bool: ... # PAIRS.get(left) == right

```

Do not place an `__init__.py` (lazy per §III.5); callers use `from yate.editor_core.indentation import ...`.

### 3.2 Additions / changes to `buffer.py` (all within the `_ensure_writable()` guard)

| member | change | description |

|---|---|---|

| `type_char(ch, *, language="plaintext") -> None` | new | the sole entry point for issue G1/G2/G4: selection wrap → else paired completion → else right-symbol skip → else original `insert_text` |

| `delete_backward(word=False)` | changed | if not word, no selection, and a pair on both sides of cursor → delete two chars at once (single commit, G8) |

| `insert_newline(*, language="plaintext") -> None` | changed | keep "copy current line indent"; `opens_block` adds one more unit level; `closes_block` and blank lines get no extra indent |

| `insert_tab()` | changed | a single-line non-empty selection is also indented as a whole line (VS Code semantics per G6); multi-line selection behavior unchanged |

The branch order of `type_char` (order is priority, implemented with flat guard clauses):

1. `ch` is not a single char / not printable → fall back to `insert_text`;

2. selection exists and `ch` is a left symbol → `replace_range(sel, f"{ch}{text}{right}")`, cursor stops before `right` (G4; issue says "end", interpreted as "end of wrapped content" = before the closing symbol, consistent with mainstream editors);

3. selection exists but `ch` is not a left symbol → normal replace-insert;

4. no selection, `ch` is a left symbol → insert `ch + right`, cursor stops in the middle (G1);

5. no selection, `ch` is a right symbol and the same char immediately follows the cursor → `move_right()` (G2);

6. otherwise → `insert_text(ch)`.

### 3.3 Key / action wiring (minimal changes to 3 files)

- `yate/keymaps/base.py::handle_unbound`: the printable branch is changed to

  `ctx.buffer.type_char(key, language=ctx.doc.filetype)`.

- `yate/keymaps/vim.py::_handle_insert`: the printable branch is replaced the same way (insert mode behaves identically to modeless).

- `yate/keymaps/vim.py::_handle_normal` / `_handle_visual`: add `>` / `<` branches →

  `indent_selection()` / `outdent_selection()`, supporting `3>` counts (`_take_count()`), and in

  `build_bindings` add two help entries (EDT class).

- `yate/actions.py`: the `newline` action is changed to `lambda ctx: ctx.buffer.insert_newline(language=ctx.doc.filetype)`

  (`ActionContext.doc` already exists, `keymaps/base.py:229-232`).

### 3.4 Data Flow

```mermaid

flowchart TD

    A["Key 事件<br/>EditorView.on_key (yate/editor_view/editor.py:288)"] --> B["Editor.handle_key<br/>→ event_to_raw"]

    B --> C["keymaps.active.handle_key"]

    C -->|modeless 可打印| D["Keymap.handle_unbound<br/>(keymaps/base.py:307)"]

    C -->|vim INSERT| E["VimKeymap._handle_insert<br/>(keymaps/vim.py:250)"]

    C -->|vim NORMAL > 或 <| F["indent_selection / outdent_selection"]

    D --> G["TextBuffer.type_char<br/>(editor_core/buffer.py)"]

    E --> G

    G --> H["indentation.rules_for<br/>PAIRS / LanguageRules"]

    F --> I["indent unit = tab_width / use_spaces"]

    G --> J["单次 snapshot + commit<br/>→ 一个 undo 节点"]

    style G fill:#bbdefb,color:#0d47b1

    style H fill:#c8e6c9,color:#1a5e20

    style J fill:#fff3e0,color:#e65100

```

## IV. Proof of Where the Issue Constraints Land

- **Paste does not trigger (G7)**: this round only changes `type_char` (key path), `insert_newline` (key/action path),

  `insert_tab`/`indent`/`outdent` (key path). Paste goes through `TextBuffer.paste()`

  (`buffer.py:727`, called by `paste` in `actions.py:133-150` and `p`/`P` in `keymaps/vim.py:484-495`),

  which has no overlap with `type_char` → structurally guaranteed, pinned by tests.

- **Read-only disabled (G7)**: the first line of `type_char` / `delete_backward` / `insert_newline` / `insert_tab`

  is `self._ensure_writable()` (`buffer.py:150-153`) → raises `BufferReadOnlyError`, which is

  turned into a notice by `Editor.handle_raw_key` (`editor.py:649-653`). Pinned by tests.

## V. Step-by-Step Implementation Plan (parallel within waves, serial across waves)

> Acceptance commands are unified within the worktree `../yate-input-assist`, using the interpreter `.venv\Scripts\python.exe`.

> Each step's output is committed separately per `git-commit-message.md` (**commit only, do not push**).

### Wave 1 (L0 algorithm, parallelizable)

**Step 1.1 — `yate/editor_core/indentation.py` (new)**

- Input: issue §5 indentation rules, §1 symbol pairs; `buffer.py`'s existing `tab_width` / `use_spaces`.

- File changed: `yate/editor_core/indentation.py` (exclusive).

- Output: module-level constants + `LanguageRules` + 6 pure functions, fully type-annotated + docstrings (prose style).

- Acceptance:

  ```powershell

  .venv\Scripts\python.exe -m pyright yate/editor_core/indentation.py

.venv\Scripts\python.exe -m pytest tests/test_input_assist.py -q

  ```



**Step 1.2 — `yate/editor_core/buffer.py` (change)**



- Input: the API from Step 1.1.

- File changed: `yate/editor_core/buffer.py` (exclusive).

- Output: `type_char` added; `delete_backward` paired deletion; `insert_newline(language=)`;

  `insert_tab` indents single-line selection as a whole line.

- Acceptance: same as above (two commands) + `tests/test_editor_core.py` all green.



### Wave 2 (wiring + tests, parallelizable)



**Step 2.1 — Key and action wiring (change)**



- Input: the buffer API from Wave 1.

- Files changed: `yate/keymaps/base.py`, `yate/keymaps/vim.py`, `yate/actions.py` (exclusive).

- Output: both printable branches reroute to `type_char`; vim `>`/`<` (normal + visual + count + help entries);

  the `newline` action passes through `language`.

- Acceptance:

  

  ```powershell

  .venv\Scripts\python.exe -m pyright yate/

.venv\Scripts\python.exe -m pytest tests/test_vsc_keymap.py tests/test_vim_keymap.py tests/test_action_table.py -q

  ```

**Step 2.2 — `tests/test_input_assist.py` (new, depends on the semantics of 2.1)**

- Input: the real behavior after Step 2.1 lands.

- File changed: `tests/test_input_assist.py` (exclusive) + if necessary **only** fix existing cases broken by the behavior change

  (the `insert_tab` series in `tests/test_editor_core.py`).

- Output: each of the 8 acceptance scenarios from issue §"Reproduction Steps" as individual cases + read-only disabled + paste not triggered + single undo node +

  performance benchmark (see Step 3.2).

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_input_assist.py -q`

### Wave 3 (docs + closing gate)

**Step 3.1 — Bilingual documentation sync (change)**

- Files changed: `yate/resources/manual.zh.md` + `yate/resources/manual.en.md` (**must be in pairs**),

  `yate/docs/yaterc.zh.md` + `yaterc.en.md`

  (the description of `tab_width` / `use_spaces` as the indentation unit, in pairs).

- **Deviation (2026-10-04, discovered after approval before execution)**: the originally planned `CHANGELOG.md` /

  `CHANGELOG.zh.md` editing is **cancelled** — both are rendered from git history by `python -m tools.changelog generate`, and the file header states "do not edit by hand" (see `tools/changelog/cli.py`

  module docstring), and `render.unreleased_lag` allows `[Unreleased]` to lag until release refresh;

  the entries for this task are auto-generated by the release process from this branch's commits.

- Output: one "Input Assistance" subsection per language (symbol pair table, skip/paired-deletion/wrap, Python indentation rules,

  VSC/VIM indent keys, read-only and paste exceptions).

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_isolation.py tests/test_pack_wiki.py -q`

**Step 3.2 — Closing gate (run personally by the main agent; exit code must be 0)**

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-report=term-missing --cov-fail-under=75

```

Performance item (G9): add a **lenient-threshold** benchmark in `tests/test_input_assist.py`

(1000 `type_char` calls averaging < 5ms, i.e. far below the 5ms single-call budget, with a 10x margin on the threshold to avoid CI flakiness),

failing (not skipping) on exceeding the threshold.

## VI. Risk List and Rollback

| # | risk | mitigation |

|---|---|---|

| Q1 | Undo merge: `(` and adjacent characters are merged into one `char` step, Ctrl+Z deletes the whole string at once | consistent with mainstream editors; tests only pin "one Ctrl+Z removes at least this pair and leaves no orphan symbol" |

| Q2 | Hand-typed `)` gets skipped (R4 deviation) | documented in the manual's "Input Assistance" subsection; introduce provenance later if user feedback warrants |

| Q3 | `insert_tab` single-line selection behavior change breaks existing cases | only fix the affected cases in Wave 2 and document the deviation |

| Q4 | vim `>`/`<` conflicts with existing "unbound keys silently swallowed" cases | same as above, verify `tests/test_vim_keymap.py` case by case |

| Q5 | `filetype` only has a suffix (`py`), `:set filetype=python` must also be recognized | `rules_for` accepts both `py` / `python` |

| Q6 | Performance: `_Snapshot` copies the entire lines on every keypress | pre-existing behavior, no new snapshots added this round; performance tests as a safety net |

| rollback | — | single branch, single topic; just `git revert` the wave commits; no data migration, no config items |

## VII. Execution Log (closing backfill, 2026-10-04)

### 7.1 Approval and Scope

- User approval: **2026-10-04** ("continue execution"), issue <https://gitee.com/jermaine/yate/issues/IKJMQ2>.

- Branch / worktree: `enh/input-assist` @ `../yate-input-assist` (a self-built `.venv` inside the worktree,

  `import yate` actually points to this worktree per testing).

- Execution method: within each wave, dispatched to subagents by **non-overlapping files** (`core-autopair` / `key-wiring` /

  `docs-input-assist`); the gate and backfill were executed personally by the main agent.

### 7.2 Gate Measurements (run personally by the main agent, all exit codes 0)

| command | result |

|---|---|

| `python -m pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |

| `python -m pytest tests/test_architecture.py` | `22 passed` |

| `python -m pytest tests/ --cov=yate --cov-report=term-missing --cov-fail-under=75` | `1739 passed, 7 skipped`, coverage **91.32%** (threshold 75) |

- Test scale: baseline `1681 passed / 7 skipped` → closing `1739 / 7` (added `tests/test_input_assist.py`

  **58** cases).

- Performance (G9): 1000 `type_char` calls on a 500-line buffer measured **≈ 0.008–0.010 ms/call**,

  about 1/500~1/600 of the 5 ms budget; the benchmark case hard-codes a 5 ms threshold (fails, not skips, on exceeding it).

- `pyproject.toml`'s `addopts` already includes `-q`: adding `-q` again on the command line turns it into `-qq` **swallowing the statistics line**,

  so do not write `-q` twice when reading the numbers.

### 7.3 Deliverables (committed wave by wave)

| wave | commit scope | file |

|---|---|---|

| 1 | `feat(editor-core)` | `yate/editor_core/indentation.py` (new), `yate/editor_core/buffer.py` |

| 2 | `feat(keymaps)` | `yate/keymaps/base.py`, `yate/keymaps/vim.py`, `yate/actions.py` |

| 2 | `test(input-assist)` | `tests/test_input_assist.py` (new) |

| 3 | `docs(input-assist)` | `yate/resources/manual.{zh,en}.md`, `yate/docs/yaterc.{zh,en}.md` |

| closing | `docs(input-assist)` | this file (execution log + deviations) |

### 7.4 Deviations from the Plan (with rationale and measured evidence)

| # | deviation | rationale and measured evidence |

|---|---|---|

| D1 | **cancel** manual editing of `CHANGELOG.md` / `CHANGELOG.zh.md` | Both files are rendered from git history by `python -m tools.changelog generate`; the file header states "do not edit by hand" (`tools/changelog/cli.py` docstring), and `render.unreleased_lag` allows `[Unreleased]` to lag until release refresh; the entries for this task are auto-generated by the release process from this branch's commits |

| D2 | `insert_newline` **does not call** `closes_block` (the §3.2 line "`closes_block` and blank lines get no extra indent" is intent, not an implementation call graph) | G5's "`return`/`break` get no extra indent" is actually achieved by `opens_block` returning False. Wiring it would make `else:` + Enter become a dedent = syntax-level dedent indentation, which the issue explicitly lists as a "V1 optional, deferred" non-goal; removing the function would also cut the extension point required by §3.1. Therefore the ruling: **keep it as an unwired extension point**, pinned directly by `test_closes_block_matches_the_python_dedent_keywords`, with the docstring stating "not wired in this version"; `else:` + Enter still +1 level is pinned by `test_enter_after_else_colon_still_indents_in_v1` |

| D3 | `closes_block` determination relaxed to "first word with trailing colon stripped" | Implementation was inconsistent with its own docstring (`else:` has a colon, first-word comparison would always miss). Changed to `words[0].rstrip(":") in dedent_keywords`; `else:` / `elif cond:` / `except ValueError:` / `finally:` all hit (subagent tested 12 groups); `x = returned` / `a::b` / `::` / blank lines do not false-hit |

| D4 | `type_char` branch order: **skip check precedes paired completion** | Review testing found: quote's `pair_for` returns itself, prioritizing completion would make the skip branch permanently unreachable for `'` / `"` (typing `"` inside `""` yields `""""`), and it contradicts the manual's "smart skip" entry. After adjustment, measured `""` + `"` → `""` (col=2); pressing `'` on an empty buffer still yields `''`, still completes a pair at line end, and selection still wraps first. Documented in `buffer.py` comments and the manual (one line each in zh/en) |

| D5 | vim `>` / `<` in `_handle_normal` **first builds a whole-line selection** then calls `indent_selection` | `indent_selection()` with no selection falls back to `insert_tab()` which pads to the next tab stop based on the **cursor position** (`["abc"]` @col2 → `["ab  c"]`), not satisfying the issue's "increase/decrease one level for the current line". Without changing `indent_selection`'s existing semantics (vsc `<ctrl-]>` depends on it), only patch on the vim side; measured `>` indents whole line from any column, blank line falls back to `insert_tab`, `3>` = 3 levels, `<` bottoms out at 0 |

| D6 | visual `>` / `<` branch adds `self.count_str = ""` | This branch returns before the motions teardown, so `3v>` would leave a residual count concatenated with the next digit key. After adding cleanup, a pin case distinguishes (removing it fails) |

| D7 | `_shift_row` building selection switches to two `set_cursor` calls | Directly writing `anchor` / `cursor` only relies on the downstream `_commit` side effect to clear `_goal_col`; `set_cursor((row, 0))` + `set_cursor((row, len), select=True)` is guaranteed by the invariant itself (a single `select=True` takes the anchor at the current cursor, so the line start must be landed first) |

| D8 | the pending cleanup in `>` / `<` branches uses `_clear_pending()`, but **the count must be read first** | The task brief had a wrong premise: `_clear_pending()` (line 240 of `vim.py`) clears `count_str`. The subagent corrected it to `count = _take_count()` → `_clear_pending()` → `_shift_row(buf, key, count)`, otherwise `3>` silently degrades to 1 level. Measured `3>` = 12 spaces, `>` = 4 spaces |

| D9 | `type_char`'s `language` parameter is retained but unread in V1 | Review judged it YAGNI. Ruling: retain it — it is the only seam for "dispatching symbol pairs by language" (issue requires reserving extension for JS/Go/C); the docstring was rewritten from "unused" to a seam description; the key layer still passes through `Document.filetype` as usual |

| D10 | `Tab` with a selection expands the selection **to the whole line**; not changed this round | The existing semantics of `indent_selection` (multi-line selection has always been this way); adding a special case only for single-line selection would create inconsistency instead. Documented in manual §3.5 and pinned with `test_tab_on_a_single_line_selection_widens_it_to_the_whole_row`. The review's claim that "vim insert-mode `Tab` corrupts text" **does not hold**: text is not lost, only the selection coverage grows larger (subsequent input replaces the selected segment, consistent with VS Code) |

| D11 | the **expected breakage of risks Q3 / Q4 did not occur** | Neither the `insert_tab` single-line selection change nor the new vim `>`/`<` bindings broke any existing case; `tests/test_editor_core.py` etc. **passed as-is, without exercising the fix right** (compare baseline case count unchanged) |

| D12 | another minor from review: the always-true assertion `count("(") == count(")")` | Changed to assert the exact text (after one Ctrl+Z it is `""`); a scan of the 58 cases found no other always-true assertion |

| D13 | manual adds VIM / VSC indent key differences (3 places, zh/en in pairs) | VISUAL cursor stays at end of last line, preserving selection (vim convention); NORMAL cursor lands on the first non-whitespace column; built-in `indent` / `outdent` actions (vsc `<ctrl-]>`), with no selection, pad to the next tab stop based on cursor column; outdent floor of 0 applies to all three. **VISUAL ignores the count prefix per vim convention** — the two tables in §3.5 and §5.2 have been split into separate NORMAL / VISUAL rows (previously merged as "both support count" was a factual error, now fixed) |

| D14 | suspected isolation pollution observed at closing (**not reproduced**) | The subagent saw 2 failures in each of two full runs: `test_app_textual.py::test_vsplit_with_file_and_only` (asyncio error), `test_architecture.py::test_devtools_bridge_follows_app_lifecycle` (handler count 1 == 2). Single run 2 passed, same group all green, main agent's closing full run did not reproduce, judged as an occasional isolation issue under full-run ordering, **no assertion changed** |

### 7.5 Leftover Items (recorded truthfully, no embellishment)

1. **Two temporary probe files remain in the worktree**, both hit by `.gitignore:152 /_*.py`,

   `git status --untracked-files=all` does not show them, and they **will not enter commits**:

   `_tmp_probe_input_assist.py` (core-autopair), `_probe_old_order.py` (key-wiring).

   The subagent's `delete_file` was rejected because "worktree is outside the workspace"; two `Remove-Item`

   approval requests both timed out unapproved → requires a manual one-time execution of

   `Remove-Item <worktree>\_tmp_probe_input_assist.py, <worktree>\_probe_old_order.py -Force`.

2. **This task was not pushed** (per closed-loop discipline: commit only, do not push).

3. Disposition of the two majors raised in review: M2 **fixed** (D4); M1 (`closes_block` unwired) and

   M3 (selection expansion) **no code change**, instead disposed via "test intent statement + documentation + plan deviation record" (D2 / D10).
