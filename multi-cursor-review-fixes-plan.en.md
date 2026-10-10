# multi-cursor Review Fix Plan (PR !70 AI Teammate Review)



> Source review record: Round 2 [.trae/reviews/2026-10-10-pr70-multi-cursor-ai-review.md](../reviews/2026-10-10-pr70-multi-cursor-ai-review.md)

> (Gitee note 51507419: 1 blocker + 2 improvements); Round 3

> [.trae/reviews/2026-10-10-pr70-multi-cursor-selection-ai-review.md](../reviews/2026-10-10-pr70-multi-cursor-selection-ai-review.md)

> (Gitee note 51515103: 1 blocker + 3 improvements, §七). Execution branch: `feat/multi-cursor`

> (worktree, continues reusing its `.venv`).



## I. Goals and Non-Goals



**Goals**



1. **M1 (blocker)**: `insert_at_points` / `delete_at_points` / `delete_forward_at_points`

   — when subsequent operations shift line/column numbers, the three multi-point primitives remap the already-recorded `new_pos`, so extra cursors no longer drift; add pinned-coordinate tests.

2. **O1 (improvement)**: verify `add_cursor_below` semantics (conclusion in §III) — behavior unchanged, docstring notes the invariant.

3. **O2 (improvement)**: extract an `adds_point` local variable in `mouse_flows._on_down`, with zero behavioral change.



**Non-Goals**



- No write-back deduplication: after remapping, when two points converge to the same position, `extra_cursors` is allowed to contain duplicates —

  `_multi_points()` deduplicates on read, and duplicate ranges at the same cell with the same id are harmless on the render side; the undo restore path

  already permits this shape (registered as S-2 in Round 1). Keep the change minimal.

- Do not touch the S-1/S-3/S-4/S-5 registered in Round 1 (outside the scope of this review round).

- Do not change keybindings, actions, rendering, or the manual.



## II. Fact List (Investigation Evidence)



- `yate/editor_core/buffer.py:626-706` — the three primitives: descending-order processing protects unprocessed source positions;

  `new_pos` is only written, never remapped. Reproduction: three points `(0,0)(1,0)(2,0)` insert `"\n"`,

  the extra cursors write back `(2,0)(3,0)`, but the correct result is `(3,0)(5,0)` — review M1 is confirmed.

- Same-row column drift (uncovered by the robot): `"ABCDE"` points `(0,3)`+`(0,5)` backspace,

  `(0,5)` records `(0,4)`, then `(0,3)` deletes one more cell, and `(0,4)` becomes invalid (out of bounds past `len("ABD")`) —

  **the robot's `_shift_recorded` (which only shifts line numbers) is insufficient to fix M1**.

- The render side consumes raw `extra_cursors` directly

  (`yate/editor_view/editor.py:387,565`); drifted positions draw misaligned cursor blocks, confirming high risk.

- `add_cursor_below` (`buffer.py:312-327`): target point line number = lowest point line + 1,

  strictly greater than all existing point line numbers (`_multi_points()` already clamps + deduplicates) → structurally unreachable as a duplicate.

- `yate/flows/mouse_flows.py:74,86`: `event.meta and not isinstance(keymap, VimKeymap)`

  is computed twice — O2 is confirmed.

- Existing test base: `tests/test_editor_core.py::TestMultiCursor` 19 cases;

  among them `test_insert_at_points_descending_order_with_newline` only asserts row content, not coordinates

  (exactly the reason M1 slipped through); its function body must not be modified (lesson from Round 1 W-1), add an independent new case.



## III. Alternative Options and Rejection Rationale



**M1 Remapping Strategy**



- **Option A (adopted): precise per-operation remapping**. Each primitive remaps `new_pos` inline after its own operation branch,

  with rules derived from that operation's exact effect on the document (see §IV rule table); the insertion remapping logic

  is the most complex (cross-row / same-row × single-line / multi-line text, 4 quadrants), so it is factored into the module-level pure function `_remap_after_insert`.

- Option B (rejected): the robot's suggested unified `_shift_recorded(new_pos, r, c, delta)` only shifts line numbers,

  and cannot handle same-row column shifts (counter-example in Fact List item 2); copying it verbatim would leave a half-fixed state.

- Option C (rejected): switch to ascending processing + remapping unprocessed source positions — the symmetric problem still requires remapping,

  and would overturn the existing descending design and its 19-case test base, making the change larger.

- Option D (rejected): content-marker tracking (sentinel characters) — intrusive into text content, polluting undo snapshots

  and LSP sync, with disproportionate complexity.



**O1**



- The robot's suggested deduplication check (rejected): the target line is strictly greater than all existing point line numbers, so the check never triggers,

  making it a dead branch and a permanent branch-coverage hole.

- Adopted: docstring notes the invariant "target line = lowest point line + 1, hence no deduplication needed".



**Remapping Correctness Essentials (invariants under descending-order processing)**



- `insert_at_points`: when processing `(r,c)`, the line number `pr` of any already-recorded key satisfies `pr ≥ r`; for the same row, `pc > c`.

- `delete_at_points` join (`(r,0)` merges into the previous row): recorded keys satisfy `pr ≥ r`

  (same-row `(r,c0>0)` and lower rows are processed first); a point with `pr == r` merges with row content into `(r-1, seam+pc)`,

  a point with `pr > r` moves up one row. The join point's own recorded `(r-1, seam)` is taken over by the remapping of a subsequent same-row operation.

- `delete_forward_at_points` join (`(r,len)` merges into the next row): recorded keys satisfy `pr ≥ r+1`;

  `pr == r+1` merges into `(r, c+pc)`, `pr > r+1` moves up one row; its own recorded `(r, c)` is likewise

  taken over by a subsequent same-row operation.



## IV. Step-by-Step Implementation



### Step 1: M1 — buffer.py remapping + pinned-point tests



Input: §II facts and §III Option A rule table. Files changed:



- `yate/editor_core/buffer.py`

  - Add module-level pure function `_remap_after_insert(new_pos: dict[Pos, Pos], pos: Pos, parts: list[str]) -> None`:

    for an already-recorded `(pr, pc)`: `pr < r` or (`pr == r` and `pc < c`) → unchanged; `pr > r` →

    `(pr+k, pc)`; `pr == r` and `k == 0` → `(r, pc + len(parts[0]))`;

    `pr == r` and `k > 0` → `(r+k, pc - c + len(parts[-1]))` (`k = len(parts) - 1`).

    Called after every `_apply_text` in `insert_at_points`.

  - `delete_at_points`: after the same-row deletion branch `pr == r and pc >= c → (r, pc-1)`;

    after the join branch `pr == r → (r-1, seam+pc)`, otherwise `pr → pr-1` (else form,

    to avoid unreachable branches creating coverage holes).

  - `delete_forward_at_points`: after the same-row deletion branch `pr == r and pc > c → (r, pc-1)`;

    after the join branch `pr == r+1 → (r, c+pc)`, otherwise `pr → pr-1`.

  - Add one sentence of remapping explanation to each of the three primitives' docstrings; `add_cursor_below` docstring notes

    the O1 invariant.

- `tests/test_editor_core.py`: add 6 cases (do not touch existing function bodies), all asserting

  `cursor` / `extra_cursors` coordinates and `lines`:

  1. `test_insert_at_points_newline_remaps_recorded_positions` — the robot's original reproduction:

     three points insert `"\n"` → `(1,0)/(3,0)/(5,0)`;

  2. `test_insert_at_points_remaps_recorded_row_on_same_row_split` — two same-row points insert

     `"X\nY"`, the earlier-recorded point moves down one row as the later same-row split occurs;

  3. `test_delete_at_points_remaps_same_row_recorded_column` — two same-row points backspace,

     the earlier-recorded column shifts left with the deletion (`(0,4)→(0,3)`);

  4. `test_delete_at_points_join_remaps_recorded_points` — a combination of join + same-row + lower-row three points,

     covering both the `pr == r` and `pr > r` branches;

  5. `test_delete_forward_at_points_join_remaps_recorded_points` — same-row + join +

     lower-lower-row combination, covering `pr == r+1`, `pr > r+1`, and same-row taking over the join's own record;

  6. `test_delete_forward_at_points_remaps_same_row_recorded_column` — two same-row points delete-forward.



Output: `pytest tests/test_editor_core.py -q` all green (6 new cases pass, 19 existing cases no regression);

`pytest tests/test_editor_core.py --cov=yate/editor_core --cov-branch --cov-report=term-missing`

shows no missing for the new branches in buffer.py.



Acceptance commands (inside worktree):



```powershell

.venv\Scripts\python.exe -m pytest tests/test_editor_core.py -q

.venv\Scripts\python.exe -m pyright yate/editor_core/buffer.py

```



Commit: `fix(editor-core): remap recorded multi-point positions after shifts`



### Step 2: O2 — mouse_flows.py extract local variable



Input: `yate/flows/mouse_flows.py:65-87`. Change: `_on_down` extracts

`adds_point = event.meta and not isinstance(keymap, VimKeymap)`,

the branch condition and `self._dragging = not adds_point` reuse it; zero behavioral change,

existing mouse tests (`tests/test_mouse_flows.py` etc.) passing on regression is the acceptance criterion.



Acceptance commands:



```powershell

.venv\Scripts\python.exe -m pytest tests/test_mouse_flows.py -q

.venv\Scripts\python.exe -m pyright yate/flows/mouse_flows.py

```



Commit: `refactor(flows): extract adds_point local in mouse down`



### Step 3: Closing Gate + Doc Backfill



- Full gate (worktree `.venv`, first self-verify the sandbox

  `.venv\Scripts\python.exe -c "import yate; print(yate.__file__)"` points to the worktree):



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75

.venv\Scripts\python.exe -m tools.smoke_test run --no-color --fail-only

```



- Backfill this plan's §V execution record and the review-record disposition column (M1/O1/O2 landing results),

  commit `docs(plans): backfill the multi-cursor review fix results`.



## V. Execution Record (Closing Backfill)



- Step 1: **Done** (commit `30f82e4`). `_remap_after_insert` + the three primitives' remapping landed;

  added 7 test cases (6 planned + 1 unplanned empty-text guard clause), `tests/test_editor_core.py`

  all green (exit 0); pyright on `buffer.py` + `test_editor_core.py` 0 diagnostics.

- Step 2: **Done** (commit `5d3c83a`). `adds_point` local variable extracted, zero behavioral change;

  `test_app_mouse.py` / `test_support_mouse.py` / `test_action_table.py` all green (exit 0);

  pyright on `mouse_flows.py` 0 diagnostics.

- Step 3 (full gate, worktree `.venv` sandbox self-verified to point to worktree):



| Command | Result | Exit Code |
|---|---|---|
| pyright yate/ tests/ tools/ | 0 errors, 0 warnings, 0 informations | 0 |
| pytest tests/ -q | all green | 0 |
| pytest tests/test_architecture.py -q | 28 passed | 0 |
| pytest tests --cov=yate --cov-branch --cov-fail-under=75 | TOTAL 92% (91.54%), meets threshold | 0 |
| tools.smoke_test run --no-color --fail-only | 109/109 scenarios, 1323/1323 checks | 0 |



- Deviation record (all with measured evidence):

  1. `_remap_after_insert` landed as a two-branch form (`pr > r` parallel / otherwise same-row right shift),

     not implementing the plan's rule-table guards `pr < r`, `pc < c` and the `k>0 and pr == r` quadrant —

     under the descending invariant these three are unreachable (multi-line text's return position must be below the edited row, same-row records only come from

     single-line text); keeping them would be dead branches + coverage holes (same type of problem as Round 1 W-2); behavior is equivalent to the rule table,

     buffer.py branch coverage measured with no new holes (92%, missing lines are all untouched pre-existing branches).

  2. The three primitives uniformly adopt the order "remap recorded items first, then record this point's position": if the join/delete-forward branch recorded first,

     this point's position would be shifted a second time by this operation (implementation refinement; the plan did not explicitly state the order).

  3. Unplanned new `test_insert_at_points_empty_text_is_noop`: the empty text

     guard-clause coverage gap registered in Round 1 W-2, closed opportunistically this time.

  4. Planned §IV cases 4/5 expanded from three points to a four-point combination: together covering the path "the join operation's own recorded position

     is taken over by a subsequent same-row operation" (this path was confirmed by manual deduction to exist; the original three-point scenario did not pass through it).



### Round 2: Expert Re-review Disposition (2026-10-10)



Code re-review (branch-by-branch deduction + inductive proof + measured gate) concluded MINOR ISSUES: M1 remapping arithmetic

is correct, remapping and recording order are correct, and the four deviation registrations were acknowledged; additionally 1 WARNING + 2 suggestions were reported,

all disposed of after user confirmation:



1. WARNING (size-exemption registration distorted) → fixed. §三.7 formally exempts the enumeration which was missing

   `editor_core/buffer.py`, and the line count stopped at 994 (re-review actual 1051). buffer.py has been

   added to the rule text's formal list (1051 lines, single responsibility for text model / undo / multi-point primitives) and the wording

   note synchronized; `SIZE_EXEMPT_FILES` already contains the key, no change needed. Correction: the re-review report's claim that "both places in the rule text

   were not updated" is partly outdated — the 994 re-test note was already present (verified after merge), the real gap was the missing formal

   enumeration and the stale line count after the fix.

2. Suggestion (`_remap_after_insert` else branch hardcoded `r`) → fixed. Changed to `(pr, pc +

   len(parts[0]))`: under the descending invariant `pr == r` always holds, zero behavioral change, eliminating the implicit coupling on

   "the invariant is never eroded".

3. Suggestion (no test for the consecutive join remapping chain) → fixed. Added 2 cases:

   `test_delete_at_points_consecutive_joins_fold_join_records` and

   `test_delete_forward_at_points_consecutive_joins_fold_join_records` —

   the seam record of the first join is folded/taken over again by the second join (backspace `pr == r`

   fold, forward `pr == r+1` fold), expected values verified by manual deduction.



Full gate re-run after re-review (worktree, including post master-merge `dfaebca` state):



| Command | Result | Exit Code |
|---|---|---|
| pyright yate/ tests/ tools/ | 0 errors, 0 warnings, 0 informations | 0 |
| pytest tests/ --cov=yate --cov-branch --cov-fail-under=75 | all green, TOTAL 92% (91.56%), buffer.py holds 99% | 0 |



The split route suggested in the re-review report (multi-point primitives split into `editor_core/multi_cursor.py`) was not adopted:

this round disposed of it as "registered exemption"; splitting is a structural initiative, consistent with the rejection rationale for that suggestion in Round 1.



## VI. Risks and Rollback



| Risk | Mitigation |
|---|---|
| Remapping rules err in sharp scenarios (adjacent points, multi-point convergence, `(0,0)`/last-row no-op mix) | §IV 6 pinned cases + 19 existing regression cases + smoke `vim_multi_cursor_ops` / `vsc_multi_cursor_mouse`; rule table manually deduced per quadrant |
| The join branch's own recorded position depends on a subsequent same-row operation taking it over, high comprehension cost | docstring and inline comments state the invariant (lower bound of recorded key line numbers under descending order) |
| undo snapshot path affected | do not touch `_snapshot`/`_restore`; existing cases like `test_undo_restores_extra_cursors_clamped_after_shrink` back it up via regression |



Rollback: the three commits are each independently `git revert`-able; Step 1 and Step 2 have no file overlap.



```mermaid

flowchart LR

    A["descending-order process point p=(r,c)"] --> B{"operation type"}

    B -->|insert| C["after _apply_text<br/>_remap_after_insert<br/>(cross-row k / same-row col)"]

    B -->|delete same-row| D["pr==r and pc>=c<br/>→ pc-1"]

    B -->|delete join| E["pr==r → (r-1, seam+pc)<br/>otherwise pr-1"]

    C --> F["write back cursor / extra_cursors"]

    D --> F

    E --> F

    F --> G["one undo commit"]

```



## VII. Round 3: PR !70 AI Teammate Review (note 51515103)



> Source: [.trae/reviews/2026-10-10-pr70-multi-cursor-selection-ai-review.md](../reviews/2026-10-10-pr70-multi-cursor-selection-ai-review.md) (registered 2026-10-10).



### 7.1 Goals and Non-Goals



**Goals**



1. **M2 (blocker)**: when a selection coexists with extra cursors, the three multi-point primitives leave a dangling

   `anchor` after row deletion, and `cut`/`copy` index out-of-bounds rows via `selected_text()`/`yank_selection()`,

   throwing `IndexError`. Fix: each primitive's entry explicitly clears the main selection, carrying the invariant "selection axis and extra-cursor axis

   are mutually exclusive" from the moment of entry (`add_cursor_at`/`add_cursor_below`) through to the edit phase;

   add regression cases for the crash path.

2. **O3 (improvement)**: rewrite the last sentence of `_remap_after_insert` docstring to describe accurately

   (the remapped object is an item recorded by an earlier iteration), pure comment, zero behavior.

3. **O4 (improvement)**: turn the `newline`/`delete_backward`/`delete_forward` ternary lambdas in `actions.py`

   into named functions; unify `add_cursor_below` return value to None. Zero behavioral change

   (the `registry.execute` contract already discards handler return values, `registries.py:65-71`).

4. **O5 (improvement)**: add a help-only comment to the `<alt-c>` help entry in `keymaps/vim.py`,

   pure comment, zero behavior.



**Non-Goals**



- Do not add guards or clamps to `cut`/`copy`/`selected_text`: after M2 roots out the problem at the state-creation site,

  the dangling anchor no longer exists, so defense at the consumption point is concealment (see 7.3 rejection).

- Do not change `cut`/`copy` semantics in multi-point mode (the current behavior of whole-row operations when no selection exists is preserved).

- Do not touch the mouse_flows click branch (shift+click building a selection without clearing `extra_cursors` is

  reasonable interaction: click-collapse is handled by the plain click branch).



### 7.2 Fact List (Round 3 Investigation Evidence)



- Coexistence is reachable: `yate/flows/mouse_flows.py:82-84` — a non-meta shift+click goes through

  `set_cursor(pos, select=True)` which only sets `anchor` (`buffer.py:369-371`), not clearing

  `extra_cursors`; after ALT+click builds a point, a shift+click makes the two axes coexist.

- Primitives do not clear anchor: `yate/editor_core/buffer.py:649/681/723` — within the three primitives' ranges

  there is no `self.anchor` assignment at all (full Grep evidence); the `delete_at_points` join branch

  (`:700-711`) deletes rows and only remaps `new_pos`.

- Crash chain: `has_selection()` (`buffer.py:281`) only compares `anchor != cursor`;

  `selected_text()` (`:295-300`) indexes `self.lines[r1]` directly with no clamp;

  `yank_selection()` (`:921-922`) follows the same path; cut/copy in `actions.py:148/165`

  only check `has_selection()`. Reproduction: three-line document, three points `(0,0)(1,0)(2,0)`,

  `anchor=(2,5)`, `delete_at_points()` → rows 2/1 deleted leaving 1 row →

  `Ctrl+X` → `lines[2]` IndexError.

- undo linkage: `_snapshot`/`_restore` (`buffer.py:194-203`) record and restore

  anchor — clearing anchor must happen before `_snapshot()`, otherwise undo resurrects the dangling selection.

- O3: the last sentence of `_remap_after_insert` docstring (`buffer.py:74-75`) and

  the `insert_at_points` loop (`:672-675`, `_apply_text` gets recorded → remap →

  write `new_pos[pos]`) are ambiguous.

- O4: `actions.py:36-63` three ternary lambdas; `:119-123` `add_cursor_below`

  returns bool; same file's `cut`/`copy` (`:136-171`) / `_clear_selection` (`:125-127`)

  are named-function paradigms. plan-c §V risk table (`multi-cursor-plans/multi-cursor-actions-mouse-plan-c.md:162`)

  preset: "if over 100 columns or the review finds it hard to read, land it as a module-level `_newline(ctx)` function".

  `registry.execute` (`registries.py:65-71`) discards handler return values —

  `test_action_table.py:276`'s `is True` assertion is about registration existence, so O4 has no连带 changes.

- O5: `keymaps/vim.py:171-174` help entry has no comment; `:458-460` `_handle_normal`

  hardcodes the `if key == "\x1bc"` branch (with a behavioral comment).

- Test base: `tests/test_editor_core.py::TestMultiCursor` (from `:1331`,

  `_buffer()` three-line sample), after last round a total of 19+9+2 cases all green.



### 7.3 Alternative Options and Rejection Rationale



**M2 Fix Point**



- **Option A (adopted): clear anchor at the three primitives' entry**. After `_ensure_writable()`,

  before `_snapshot()`, add one line `self.anchor = None` to each. The invariant closes at the state-creation site,

  fixing all current and future consumers (cut/copy/delete_selection/rendering) in one shot;

  the undo snapshot records the post-clear state, so it does not resurrect the dangling selection.

- Option B (rejected): add a `has_extra_cursors()` guard to cut/copy — only plugs two consumption points,

  the dangling anchor state itself remains (the render side's `selected_rows` etc. can still reach it),

  misplaced defense.

- Option C (rejected): clamp row numbers in `selected_text()`/`yank_selection()` — conceals

  state rot, treats the symptom not the cause.



**O4 Form**



- Adopted: named functions `_newline` / `_delete_backward` /

  `_delete_forward` / `_add_cursor_below` inside populate (same style as existing `cut`/`copy`/

  `_clear_selection`; plan-c says both "module-level" and "same style as cut/copy",

  follow the real paradigm and land them inside populate).

- Rejected: only wrap `add_cursor_below` with `-> None` while keeping the three ternary lambdas —

  the readability problem pointed out by the review is not solved, half-fixed.



**M2 State Flow**



```mermaid

flowchart LR

    A["ALT+click build point<br/>add_cursor_at clears anchor"] --> B["shift+click build selection<br/>set_cursor(select=True)<br/>anchor coexists with extra_cursors"]

    B --> C{"Backspace<br/>delete_at_points"}

    C -->|"before fix"| D["join branch deletes row<br/>anchor=(2,5) dangling<br/>cut/copy → IndexError"]

    C -->|"after fix"| E["primitive entry anchor=None<br/>has_selection False<br/>cut/copy take whole-row branch"]

    style D fill:#ffcdd2,color:#b71c1c

    style E fill:#c8e6c9,color:#1a5e20

```



### 7.4 Step-by-Step Implementation



#### Step 1: M2 — buffer.py clear anchor at three primitives' entry + regression cases



Files changed:



- `yate/editor_core/buffer.py`: `insert_at_points` / `delete_at_points` /

  `delete_forward_at_points` insert `self.anchor = None` after `self._ensure_writable()`

  and before `points = self._multi_points()`;

  add one sentence of selection-mutual-exclusion explanation to each of the three primitives' docstrings.

- `tests/test_editor_core.py` (add 2 cases inside `TestMultiCursor`, do not touch existing cases):

  1. `test_delete_at_points_clears_stale_anchor_before_join` — the review's original crash

     path: three points + manually set `anchor=(2,5)`, after backspace join assert

     `anchor is None`, `selected_text() is None`, `yank_selection()` normally returns

     the whole-row text (this call threw IndexError before the fix);

  2. `test_multi_point_primitives_clear_selection_anchor` — after setting anchor, separately

     call `insert_at_points` and `delete_forward_at_points` (join row-deletion path),

     assert anchor is cleared, pinning the unified invariant at the three primitives' entry.



Acceptance:



```powershell

.venv\Scripts\python.exe -m pytest tests/test_editor_core.py -q

.venv\Scripts\python.exe -m pyright yate/editor_core/buffer.py tests/test_editor_core.py

```



Commit: `fix(editor-core): clear stale selection anchor at multi-point entry`



#### Step 2: O3 — _remap_after_insert docstring rewrite



Change: `yate/editor_core/buffer.py:74-75` last sentence changed to

"Remaps entries recorded by *earlier* loop iterations; the caller writes

*pos*'s own entry right after." (consistent with the loop's actual order). Pure comment.



Acceptance: the Step 1 pytest command regression all green. Commit:

`docs(editor-core): clarify insert remap docstring wording`



#### Step 3: O4 — actions.py named functions



Change: `yate/actions.py` editing block defs prepend `_newline` / `_delete_backward`

/ `_delete_forward` (`ctx: ActionContext` annotation, return None, internal if/else dispatch

to multi-point primitives or single-cursor methods); selection block `_add_cursor_below` drops the bool return.

The four reg calls changed to pass the named functions, description text unchanged.



Acceptance:



```powershell

.venv\Scripts\python.exe -m pytest tests/test_action_table.py -q

.venv\Scripts\python.exe -m pyright yate/actions.py

```



Commit: `refactor(actions): name the multi-cursor dispatch handlers`



#### Step 4: O5 — vim.py help-only comment



Change: `yate/keymaps/vim.py:171` above the KeyBinding add two lines of comment: help-only entry,

real dispatch is the hardcoded `\x1bc` branch in `_handle_normal` (NORMAL silent). Pure comment.



Acceptance: `pytest tests/test_vim_keymap.py -q` (if the filename does not match, run the keymaps-related

test file) all green. Commit: `docs(keymaps): mark alt-c help entry as help-only`



#### Step 5: Closing Gate + Doc Backfill



Full gate (worktree `.venv`):



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75

.venv\Scripts\python.exe -m tools.smoke_test run --no-color --fail-only

```



Backfill this §7.5 execution record and the Round 3 review-record disposition column, commit:

`docs(plans): backfill the multi-cursor round-3 review results`



### 7.5 Execution Record (Closing Backfill)



- Step 1 (M2): **Done** (commit `370bbd5`). At the three primitives' entry (after `_ensure_writable`,

  before `_snapshot`) uniformly `self.anchor = None` + three docstring mutual-exclusion notes;

  added 2 regression cases (crash path + insert/forward entry cleanup), `tests/test_editor_core.py`

  all green (exit 0), pyright on `buffer.py` + `test_editor_core.py` 0 diagnostics.

- Step 2 (O3): **Done** (commit `5ca3b34`). docstring last sentence rewritten, regression all green.

- Step 3 (O4): **Done** (commit `ffd4c9a`). `_newline` / `_delete_backward` /

  `_delete_forward` / `_add_cursor_below` named functions landed, `test_action_table.py`

  all green (exit 0), pyright on `actions.py` 0 diagnostics.

- Step 4 (O5): **Done** (commit `77e823a`). help-only comment landed,

  `test_vim_keymap.py` all green (exit 0).

- Step 5 (full gate, worktree `.venv` sandbox self-verified to point to worktree):



| Command | Result | Exit Code |
|---|---|---|
| pyright yate/ tests/ tools/ | 0 errors, 0 warnings, 0 informations | 0 |
| pytest tests/ -q | 2111 passed, 9 skipped | 0 |
| pytest tests/test_architecture.py -q | 28 passed | 0 |
| pytest tests --cov=yate --cov-branch --cov-fail-under=75 | TOTAL 92% (91.54%), buffer.py 99% (missing lines are all pre-existing untouched branches), meets threshold | 0 |
| tools.smoke_test run --no-color --fail-only | 109/109 scenarios, 1323/1323 checks | 0 |



- Deviation record: no substantive deviation. One implementation refinement: `insert_at_points`'s `self.anchor = None`

  lands after the empty-text no-op check (still within the interval the plan specified — after `_ensure_writable`,

  before `_multi_points`) — empty insertion has zero side effects, so it does not clear state.



### 7.6 Risks and Rollback



| Risk | Mitigation |
|---|---|
| Clearing anchor at the primitives' entry changes existing cases' expectations (undo restore / selection interaction) | 30 existing TestMultiCursor regression cases + 2 new cases; `_snapshot` taken after clearing, undo semantics self-consistent |
| O4 named-function change touches the action-table registration surface | `test_action_table.py` existing assertions (incl. `execute is True` registration existence) regression; zero behavioral change |
| After clearing anchor, cut/copy semantics in multi-point mode are questioned | Non-Goal is explicit: preserve the no-selection whole-row operation status quo; mutual-exclusion invariant consistent with `add_cursor_at` docstring's existing declaration |



Rollback: the four fix commits are each independently `git revert`-able; Steps 1-4 file overlap is only buffer.py

(Steps 1/2, pure comments can be reverted together).



## VIII. Round 4: PR !70 AI Teammate Review (note 51515577)



> Review record: [2026-10-10-pr70-multi-cursor-doc-hygiene-ai-review.md](../reviews/2026-10-10-pr70-multi-cursor-doc-hygiene-ai-review.md)

> (3 maintainability improvements O6/O7/O8, no blocker, low risk; user instruction explicitly "fix item-by-item per suggestion

> → backfill → single commit", the instruction chain is the approval itself, simplified closure without a NotifyUser step.)



### 8.1 Goals and Non-Goals



Goals:

1. O6: backfill the two `buffer.py` exemption-registration line counts in the rule text per measured values;

2. O7: wrap the over-long single line in `delete_forward_at_points` docstring (≤88 columns);

3. O8: add a vim meta-click intent comment to the else branch in `mouse_flows.py`.



Non-Goals: any behavioral change (all three are pure doc/comment); the §V 994/1051 historical execution

records are preserved unchanged.



### 8.2 Fact List (Round 4 Investigation Evidence)



- `buffer.py` measured `splitlines()` = 1061 (at review time; after master merge `eaa5dbc`

  + Round 3 docstring fix) — the robot's reported 948 was based on a pre-master-merge snapshot,

  also distorted; the rule text's `:181` registered 1051 is also a stale value.

- `buffer.py:735` "remapped through each later deletion …" paragraph is squeezed into

  a ~150-column over-long single line, confirmed true (the pre-existing long line inherited from Round 3 edits).

- `mouse_flows.py:81-84` else branch: in vim mode a meta-click, because `meta=True`,

  falls into the "neither add nor clear point" path (consistent with the known non-goal S-3 from Round 1), with no comment explaining it, confirmed true.

- O7 wrapping adds one line to `buffer.py` → re-measured final 1062 after fix (splitlines basis).



### 8.3 Step-by-Step Implementation (mechanical fix, single commit)



1. O6: the formal list in `architecture-boundaries.md` (1051→final 1062) and the basis

   note (append Round 4 re-test chain 1061→O7 wrap +1→1062);

2. O7: wrap that docstring sentence into three lines, longest 81 columns;

3. O8: add two lines of comment at the head of the else branch (adopt the robot's wording);

4. Verify the changed-surface coverage + backfill this section + single commit.



### 8.4 Execution Record (Closing Backfill)



- O6: **Done**. The formal list and the basis note, both backfilled to final 1062 (review-time 1061,

  O7 wrap added one line); the O6 disposition column in the review record synced to the final wording.

- O7: **Done**. Wrapped into three lines, longest 81 columns; `buffer.py` goes from 1061 → 1062 lines.

- O8: **Done**. Two lines of comment landed (vim multi-cursor only comes from ALT+C, meta-click intentionally

  stays single-cursor).

- Verification (changed-surface coverage):



| Command | Result | Exit Code |
|---|---|---|
| pyright yate/editor_core/buffer.py yate/flows/mouse_flows.py | 0 errors, 0 warnings, 0 informations | 0 |
| pytest tests/test_editor_core.py tests/test_app_mouse.py tests/test_support_mouse.py tests/test_architecture.py | 193 passed, 1 skipped | 0 |



- Deviation record: O6's registered number was not finalized at review-time 1061, but at the post-O7-wrap final

  1062 — rule §三.7 requires "update the line count when modifying a file", and after O7 added a line 1061 immediately

  became distorted; the basis note retains the 1061 re-test chain for traceability.



### 8.5 Risks and Rollback



| Risk | Mitigation |
|---|---|
| Line-count registration distorts again with later evolution | basis note retains the re-test chain (994→1051→1061→1062), giving a basis for later review |
| Pure comment changes affect behavior | Zero: pyright + related test regression all green |



Rollback: the single commit can be wholly `git revert`-ed.
