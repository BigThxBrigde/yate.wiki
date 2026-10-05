# input-assist Plan (issue IKJMQ2: Input Assistance — auto-pairing of bracket symbols / smart skip / pair deletion / selection wrapping / Python auto-indent)



> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: the original status header "Pending user approval (no product code written yet)" is void; `editor_core/indentation.py`, `tests/test_input_assist.py`, and the bilingual manual §3.5 have all landed.

- **Branch / worktree**: `enh/input-assist` @ `../yate-input-assist`

- **Status**: Pending user approval (no product code written yet)



## I. Goals and Non-Goals



### Goals (mapped one-to-one to issue acceptance items)



| # | issue requirement | landing point |

|---|---|---|

| G1 | `(`/`[`/`{`/`'`/`"` auto-complete the matching closing symbol | `TextBuffer.type_char` |

| G2 | Cursor before right symbol, continue typing the matching right symbol → only move right one position (no duplicate insertion) | `TextBuffer.type_char` |

| G3 | Cursor between a pair of symbols, press Backspace → delete both at once | `TextBuffer.delete_backward` |

| G4 | When there is a selection, type a left symbol → wrap the selection | `TextBuffer.type_char` |

| G5 | Python: trailing `:` then Enter → +1 level; blank lines preserved; `return`/`break` etc. no extra indent | `TextBuffer.insert_newline(language=…)` |

| G6 | VSC `Tab`/`Shift+Tab`, VIM `>`/`<` increase/decrease one level, multi-line uniform, outdent never below 0 | `insert_tab` / `indent_selection` / `outdent_selection` + VIM new bindings |

| G7 | Paste does not trigger completion; read-only disables all completion and indentation logic | changes only land on key and action paths (see §IV) |

| G8 | Auto-inserted left/right symbols = one undo node | single `snapshot()`+`commit()` |

| G9 | Single keypress < 5ms | algorithm O(1), no new O(n) scan; dedicated benchmark test |

| G10 | Indent unit configurable 2/4/Tab | **already exists** `tab_width` + `use_spaces` (`yate/config.py:593-604`), this round only supplements docs |



### Non-Goals (explicitly not doing)



- No lexical state suppression (issue is explicit: also active inside strings/comments).

- No syntax-level dedent (`else:`/`elif:`/`except:`/`finally:`) — issue allows V1 to defer this.

- No new yaterc option (G10 already covered by `tab_width` / `use_spaces`); do not touch config parsing.

- No indentation rules for JS/Go/C (only leave extension points, see §III R3).

- Do not change the input path of diffview / read-only manual view (its buffer is read-only, guardrail naturally rejects).



## II. Alternative Approaches and Rejection Rationale



### R1 Pairing logic placed in the L2 view layer (`editor_view/editor.py`'s `on_key`) — **rejected**



- The view layer has no unified entry for "key → action": printable characters are consumed in two places

  (`keymaps/base.py:307-312`'s `handle_unbound`, `keymaps/vim.py:278-280`'s `_handle_insert`),

  doing it in the view would either miss keys or duplicate implementation.

- Violates the layering responsibility of R11/R13 (text algorithms don't belong in rendering components), and tests would need to spin up Textual pilot, high cost.

- Conclusion: algorithm sinks to L0 `editor_core`, the key layer only does a one-line call replacement.



### R2 Intercept characters via Textual's `Binding` / custom widget — **rejected**



- R10 (one keypress dispatches only once) conflicts with the existing "keys belong to the dispatch layer"; and `EditorView` already

  unconditionally `stop()` + `prevent_default()` at `yate/editor_view/editor.py:288-297`, inserting another layer would break the shield.



### R3 Language rules scattered in `buffer.py` via `if language == "python"` — **rejected**



- Issue requires "reserve extension to JS/Go/C". Scattered ifs cannot extend, and `buffer.py` is already 760 lines.

- Adopt a standalone leaf module `yate/editor_core/indentation.py`: symbol pairs + language rules table (dataclass),

  `buffer.py` only looks up the table. Adding a language = adding one table entry, no buffer change.



### R4 Record the source of "auto-inserted right symbol" during completion (skip/delete only effective for self-inserted) — **rejected for this round**



- Would need to maintain provenance on the buffer (mark by position), incompatible with snapshot-based undo (`_Snapshot` only stores lines/cursor/anchor)

  the change surface far outweighs the benefit.

- Instead: skip/pair-deletion judged by **character value** (the character immediately after the cursor is the right symbol to be typed).

  Deviation note: a hand-typed `)` will also be skipped (same semantics as VS Code). Recorded in §VI risk table.



### R5 Place auto-indent in keymap / action layer to concatenate strings — **rejected**



- `insert_newline` is a pre-existing buffer API (called by LSP, completion acceptance, vim insert mode), keeping indent computation in

  the buffer makes it apply consistently across all call sites; the language parameter uses a **keyword argument with default value**, not breaking existing call sites.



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



Not placed in `__init__.py` (§III.5 lazy), callers use `from yate.editor_core.indentation import ...`.



### 3.2 `buffer.py` additions / changes (all within the `_ensure_writable()` guardrail)



| Member | Change | Description |

|---|---|---|

| `type_char(ch, *, language="plaintext") -> None` | new | the sole entry for issue's G1/G2/G4: selection wrap → else pair completion → else right-symbol skip → else original `insert_text` |

| `delete_backward(word=False)` | changed | not word, no selection, cursor left/right form a pair → delete two chars at once (single commit, G8) |

| `insert_newline(*, language="plaintext") -> None` | changed | keep "copy current line indent"; `opens_block` appends one more unit level; `closes_block` and blank lines no extra indent |

| `insert_tab()` | changed | single-line non-empty selection also indents the whole line (VS Code semantics of G6), multi-line selection behavior unchanged |



`type_char`'s branch order (order is priority, implemented as flat guard clauses):



1. `ch` is not a single char / not printable → fall back to `insert_text`;

2. selection exists and `ch` is a left symbol → `replace_range(sel, f"{ch}{text}{right}")`, cursor stops before `right` (G4; issue says "end", taking "end of wrapped content" = before the closing symbol, consistent with mainstream editors);

3. selection exists but `ch` is not a left symbol → normal replace insertion;

4. no selection, `ch` is a left symbol → insert `ch + right`, cursor stops in the middle (G1);

5. no selection, `ch` is a right symbol and the same char is immediately after cursor → `move_right()` (G2);

6. other → `insert_text(ch)`.



### 3.3 Key / action wiring (minimal changes across 3 files)



- `yate/keymaps/base.py::handle_unbound`: printable branch changed to

  `ctx.buffer.type_char(key, language=ctx.doc.filetype)`.

- `yate/keymaps/vim.py::_handle_insert`: printable branch replaced likewise (insert mode and modeless behave consistently).

- `yate/keymaps/vim.py::_handle_normal` / `_handle_visual`: add `>` / `<` branches →

  `indent_selection()` / `outdent_selection()`, supporting `3>` count (`_take_count()`), and add

  two help entries in `build_bindings` (EDT class).

- `yate/actions.py`: `newline` action changed to `lambda ctx: ctx.buffer.insert_newline(language=ctx.doc.filetype)`

  (`ActionContext.doc` already exists, `keymaps/base.py:229-232`).



### 3.4 Data flow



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



## IV. Proof of Where Issue Constraints Land



- **Paste does not trigger (G7)**: this round only changes `type_char` (key path), `insert_newline` (key/action path),

  `insert_tab`/`indent`/`outdent` (key path). Paste goes through `TextBuffer.paste()`

  (`buffer.py:727`, called by `paste` in `actions.py:133-150` and `p`/`P` in `keymaps/vim.py:484-495`),

  no intersection with `type_char` → structurally guaranteed, pinned with a test.

- **Read-only disabled (G7)**: `type_char` / `delete_backward` / `insert_newline` / `insert_tab` first line

  `self._ensure_writable()` (`buffer.py:150-153`) → raises `BufferReadOnlyError`, converted to a notice by

  `Editor.handle_raw_key` (`editor.py:649-653`). Pinned with a test.



## V. Step-by-Step Implementation Plan (parallel within waves, serial across waves)



> Acceptance commands run uniformly inside worktree `../yate-input-assist`, interpreter `.venv\Scripts\python.exe`.

> Each step's artifact is committed separately per `git-commit-message.md` (**commit only, no push**).



### Wave 1 (L0 algorithm, parallelizable)



**Step 1.1 — `yate/editor_core/indentation.py` (new)**



- Input: issue §5 indentation rules, §1 symbol pairs; existing `tab_width` / `use_spaces` from `buffer.py`.

- Files changed: `yate/editor_core/indentation.py` (exclusive).

- Output: module-level constants + `LanguageRules` + 6 pure functions, full type annotations + docstring (prose style).

- Acceptance:

  ```powershell

  .venv\Scripts\python.exe -m pyright yate/editor_core/indentation.py

  .venv\Scripts\python.exe -m pytest tests/test_input_assist.py -q

  ```



**Step 1.2 — `yate/editor_core/buffer.py` (change)**



- Input: API from step 1.1.

- Files changed: `yate/editor_core/buffer.py` (exclusive).

- Output: `type_char` added; `delete_backward` pair deletion; `insert_newline(language=)`;

  `insert_tab` indents whole line for single-line selection.

- Acceptance: same as above (two commands) + `tests/test_editor_core.py` all green.



### Wave 2 (wiring + tests, parallelizable)



**Step 2.1 — Key and action wiring (change)**



- Input: buffer API from wave 1.

- Files changed: `yate/keymaps/base.py`, `yate/keymaps/vim.py`, `yate/actions.py` (exclusive).

- Output: two printable branches switch to `type_char`; vim `>`/`<` (normal + visual + count + help entries);

  `newline` action passes through `language`.

- Acceptance:

  ```powershell

  .venv\Scripts\python.exe -m pyright yate/

  .venv\Scripts\python.exe -m pytest tests/test_vsc_keymap.py tests/test_vim_keymap.py tests/test_action_table.py -q

  ```



**Step 2.2 — `tests/test_input_assist.py` (new, depends on 2.1 semantics)**



- Input: real behavior after step 2.1 lands.

- Files changed: `tests/test_input_assist.py` (exclusive) + if necessary **only** fix existing tests broken by behavior change

  (the `insert_tab` series in `tests/test_editor_core.py`).

- Output: the 8 acceptance scenarios from issue §"Reproduction Steps" as individual tests + read-only disabled + paste not triggered + single undo node +

  performance benchmark (see step 3.2).

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_input_assist.py -q`



### Wave 3 (docs + closing gate)



**Step 3.1 — Bilingual doc sync (change)**



- Files changed: `yate/resources/manual.zh.md` + `yate/resources/manual.en.md` (**must be paired**),

  `yate/docs/yaterc.zh.md` + `yaterc.en.md`

  (the description that `tab_width` / `use_spaces` are the indent unit, paired).

- **Deviation (2026-10-04, found after approval before execution)**: the planned `CHANGELOG.md` /

  `CHANGELOG.zh.md` edits are **canceled** — both are rendered from git history by `python -m tools.changelog generate`,

  the file header states "do not edit by hand" (see `tools/changelog/cli.py` module docstring), and `render.unreleased_lag`

  allows `[Unreleased]` to lag until release for unified refresh;

  this task's entries are auto-generated by the release process from this branch's commits.

- Output: one "input assistance" subsection per language (symbol pair table, skip/pair deletion/wrap, Python indent rules,

  VSC/VIM indent keys, read-only and paste exceptions).

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_isolation.py tests/test_pack_wiki.py -q`



**Step 3.2 — Closing gate (run by main agent personally, exit code must be 0)**



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-report=term-missing --cov-fail-under=75

```



Performance item (G9): add a **loose threshold** benchmark inside `tests/test_input_assist.py`

(1000 `type_char` calls averaging < 5ms, i.e. a single call far below the 5ms budget, threshold leaves 10x margin against CI jitter),

exceeding the threshold fails rather than skips.



## VI. Risk List and Rollback



| # | Risk | Mitigation |

|---|---|---|

| Q1 | Undo merge: `(` and adjacent char input merged into one `char` step, Ctrl+Z deletes the whole string at once | consistent with mainstream editors; test only pins "one Ctrl+Z removes at least this pair and leaves no orphan symbol" |

| Q2 | Hand-typed `)` gets skipped (R4 deviation) | document in the "input assistance" subsection; introduce provenance if user feedback |

| Q3 | `insert_tab` single-line selection behavior change breaks existing tests | only fix the affected tests in wave 2 and document the deviation |

| Q4 | vim `>`/`<` conflicts with existing "unbound keys silently swallowed" tests | same as above, verify `tests/test_vim_keymap.py` one by one |

| Q5 | `filetype` only has suffix (`py`), `:set filetype=python` needs to be recognized too | `rules_for` accepts both `py` / `python` |

| Q6 | Performance: `_Snapshot` copies entire lines on every keypress | pre-existing behavior, this round adds no new snapshots; performance test as backstop |

| Rollback | — | single branch single topic, just `git revert` the wave commits; no data migration, no config items |



## VII. Execution Log (closing backfill, 2026-10-04)



### 7.1 Approval and Scope



- User approval: **2026-10-04** ("continue execution"), issue <https://gitee.com/jermaine/yate/issues/IKJMQ2>.

- Branch / worktree: `enh/input-assist` @ `../yate-input-assist` (worktree builds its own `.venv`,

  `import yate` actually points to this worktree).

- Execution method: within a wave, dispatch to sub-agents by **non-overlapping files** (`core-autopair` / `key-wiring` /

  `docs-input-assist`); gate and backfill executed by main agent personally.



### 7.2 Gate measurements (run by main agent personally, exit codes all 0)



| Command | Result |

|---|---|

| `python -m pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |

| `python -m pytest tests/test_architecture.py` | `22 passed` |

| `python -m pytest tests/ --cov=yate --cov-report=term-missing --cov-fail-under=75` | `1739 passed, 7 skipped`, coverage **91.32%** (threshold 75) |



- Test scale: baseline `1681 passed / 7 skipped` → closing `1739 / 7` (new `tests/test_input_assist.py` with

  **58** test cases).

- Performance (G9): 1000 `type_char` calls on a 500-line buffer measured **≈ 0.008–0.010 ms/call**,

  roughly 1/500~1/600 of the 5 ms budget; benchmark threshold hard-coded at 5 ms (exceeding fails, not skip).

- `pyproject.toml`'s `addopts` already includes `-q`: adding `-q` on the command line becomes `-qq` **swallowing the stats line**,

  do not duplicate `-q` when reading numbers.



### 7.3 Deliverables (committed separately by wave)



| Wave | Commit scope | Files |

|---|---|---|

| 1 | `feat(editor-core)` | `yate/editor_core/indentation.py` (new), `yate/editor_core/buffer.py` |

| 2 | `feat(keymaps)` | `yate/keymaps/base.py`, `yate/keymaps/vim.py`, `yate/actions.py` |

| 2 | `test(input-assist)` | `tests/test_input_assist.py` (new) |

| 3 | `docs(input-assist)` | `yate/resources/manual.{zh,en}.md`, `yate/docs/yaterc.{zh,en}.md` |

| Closing | `docs(input-assist)` | this file (execution log + deviations) |



### 7.4 Deviations from Plan (with rationale and measured evidence)



| # | Deviation | Rationale and measured evidence |

|---|---|---|

| D1 | **canceled** manual edit of `CHANGELOG.md` / `CHANGELOG.zh.md` | both files are rendered from git history by `python -m tools.changelog generate`, the file header states do not edit by hand (`tools/changelog/cli.py` docstring), `render.unreleased_lag` allows `[Unreleased]` to lag until release refresh; entries are auto-generated by the release process from this branch's commits |

| D2 | `insert_newline` **does not call** `closes_block` (the §3.2 line "`closes_block` and blank lines no extra indent" is intent, not the implementation call graph) | G5's "`return`/`break` no extra indent" is actually achieved by `opens_block` returning False. Wiring it would make `else:` Enter become a dedent = syntax-level dedent, which the issue explicitly lists as a "V1 optional, deferred" non-goal; deleting the function would also cut the extension point required by §3.1. Therefore ruling: **keep as an unwired extension point**, contract pinned directly by `test_closes_block_matches_the_python_dedent_keywords`, docstring states "not wired in this version"; `else:` line Enter still +1 level pinned by `test_enter_after_else_colon_still_indents_in_v1` |

| D3 | `closes_block` judgment relaxed to "first word with trailing colon stripped" | implementation was inconsistent with its own docstring (`else:` has a colon, first-word comparison would inevitably miss). Changed to `words[0].rstrip(":") in dedent_keywords`, `else:` / `elif cond:` / `except ValueError:` / `finally:` all hit (sub-agent measured 12 groups); `x = returned` / `a::b` / `::` / blank lines don't falsely hit |

| D4 | `type_char` branch order: **skip check placed before pair completion** | review found in practice: quote's `pair_for` returns itself, completion-first makes the skip branch permanently unreachable for `'` / `"` (typing `"` again in the middle of `""` yields `""""`), and contradicts the manual's "smart skip" entry. After adjustment, measured `""` + `"` → `""` (col=2); on empty buffer typing `'` still yields `''`, end-of-line still completes the pair, selection still prioritized for wrapping. Documented in `buffer.py` comment and manual (one line each zh/en) |

| D5 | vim `>` / `<` inside `_handle_normal` **first builds a whole-line selection** then calls `indent_selection` | `indent_selection()` with no selection falls back to `insert_tab()` which pads to the next tab stop at the **cursor** (`["abc"]` @col2 → `["ab  c"]`), not satisfying issue's "increase/decrease one level on current line". Not changing `indent_selection`'s existing semantics (vsc `<ctrl-]>` relies on it), only supplementing on the vim side; measured `>` indents the whole line from any column, blank line falls back to `insert_tab`, `3>` = 3 levels, `<` bottoms out at 0 |

| D6 | visual `>` / `<` branch adds `self.count_str = ""` | this branch returns before the motions' final return, `3v>` would leave residual count and concatenate with the next number key. After adding cleanup, pinned test discriminates (removing it fails) |

| D7 | `_shift_row` building selection changed to two `set_cursor` calls | when writing `anchor` / `cursor` directly, `_goal_col` cleanup only relied on the downstream `_commit` side effect; `set_cursor((row, 0))` + `set_cursor((row, len), select=True)` is guaranteed by the invariant itself (a single `select=True` takes the current cursor as anchor, so must first land at line start) |

| D8 | `>` / `<` branch pending cleanup uses `_clear_pending()`, but **count must be read first** | the task spec premise was wrong: `_clear_pending()` (line 240 of `vim.py`) clears `count_str`. Sub-agent corrected to `count = _take_count()` → `_clear_pending()` → `_shift_row(buf, key, count)`, otherwise `3>` silently degrades to 1 level. Measured `3>` = 12 spaces, `>` = 4 spaces |

| D9 | `type_char`'s `language` parameter kept but V1 doesn't read it | review judged it YAGNI. Ruling to keep: it's the sole seam for "dispatching symbol pairs by language" (issue requires reserving extension for JS/Go/C), docstring rewritten from "unused" to a seam note; key layer still passes through `Document.filetype` as usual |

| D10 | when `Tab` has a selection the selection **expands to the whole line**, unchanged this time | `indent_selection`'s existing semantics (multi-line selection has always been like this); adding a special case only for single-line selection would instead create inconsistency. Documented in manual §3.5 and solidified with `test_tab_on_a_single_line_selection_widens_it_to_the_whole_row`. Review's claim "vim insert-mode `Tab` destroys text" is **unfounded**: text is not lost, only the selection coverage grows (subsequent input replaces the selected segment, consistent with VS Code) |

| D11 | the **expected breakage** of risks Q3 / Q4 **did not occur** | `insert_tab` single-line selection change and vim `>`/`<` new bindings broke no existing tests; `tests/test_editor_core.py` etc. **passed as-is, correction power not exercised** (baseline test count unchanged by comparison) |

| D12 | another minor from review: always-true assertion `count("(") == count(")")` | changed to assert exact text (after one Ctrl+Z it is `""`); scanning the same 58 tests found no other always-true assertion |

| D13 | manual adds VIM / VSC indent key differences (3 places, zh/en paired) | VISUAL cursor stops at end of last line, selection retained (vim convention); NORMAL cursor lands on first non-whitespace column; built-in `indent` / `outdent` action (vsc `<ctrl-]>`) with no selection pads to next tab stop by cursor column; minimum outdent 0 holds for all three. **VISUAL ignores count prefix per vim convention** — the two tables in 3.5 and 5.2 have been split synchronously into NORMAL / VISUAL rows (previously merged as "both support count" was a factual error, now corrected) |

| D14 | suspected isolation pollution observed at closing (**not reproduced**) | sub-agent saw 2 failures in each of two full runs: `test_app_textual.py::test_vsplit_with_file_and_only` (asyncio error), `test_architecture.py::test_devtools_bridge_follows_app_lifecycle` (handler count 1 == 2). Running individually 2 passed, same group all green, main agent's closing full run not reproduced, judged as an occasional isolation issue under full-run order, **no assertions changed** |



### 7.5 Leftover items (registered as-is, no embellishment)



1. **Two temporary probe files remain in the worktree**, both matched by `.gitignore:152 /_*.py`,

   `git status --untracked-files=all` does not show them, **they will not enter commits**:

   `_tmp_probe_input_assist.py` (core-autopair), `_probe_old_order.py` (key-wiring).

   Sub-agent's `delete_file` was rejected as "worktree outside workspace", two `Remove-Item`

   approval requests both timed out unapproved → needs a manual run of

   `Remove-Item <worktree>\_tmp_probe_input_assist.py, <worktree>\_probe_old_order.py -Force`.

2. **This task is not pushed** (per closed-loop discipline: commit only, no push).

3. Disposition of the two majors raised in review: M2 **fixed** (D4); M1 (`closes_block` not wired) and

   M3 (selection expansion) **no code change**, instead disposed via "test intent declaration + doc note + plan deviation record" (D2 / D10).
