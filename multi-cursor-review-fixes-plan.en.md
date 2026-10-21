# multi-cursor Review Fix Plan (PR !70 AI Teammate Review)

> Source review record: Round 2 [.trae/reviews/2026-10-10-pr70-multi-cursor-ai-review.md](../reviews/2026-10-10-pr70-multi-cursor-ai-review.md)

> (Gitee note 51507419: 1 blocking + 2 improvements); Round 3

> [.trae/reviews/2026-10-10-pr70-multi-cursor-selection-ai-review.md](../reviews/2026-10-10-pr70-multi-cursor-selection-ai-review.md)

> (Gitee note 51515103: 1 blocking + 3 improvements, §7). Execution branch: `feat/multi-cursor`

> (worktree, continuing work reusing its `.venv`).

## I. Goals and Non-Goals

**Goals**

1. **M1 (blocking)**: `insert_at_points` / `delete_at_points` / `delete_forward_at_points`

   the three multi-point primitives must remap the recorded `new_pos` when subsequent operations shift line/column numbers,

   so that extra cursors no longer drift; add tests that pin down coordinates.

2. **O1 (improvement)**: verify `add_cursor_below` semantics (conclusion in §3) — no behavior change,

   document the invariant in its docstring.

3. **O2 (improvement)**: extract an `adds_point` local variable in `mouse_flows._on_down`, with zero behavioral change.

**Non-Goals**

- Do not add write-back deduplication: after remapping, when two points converge to the same position, `extra_cursors` is allowed to contain duplicates —

  `_multi_points()` deduplicates on read, and duplicate range with same cell and id at the render end is harmless; the undo restore path

  already allows this form (registered in round 1 S-2). Keep the change minimal.

- Do not touch the round-1-registered S-1/S-3/S-4/S-5 (out of scope for this review round).

- Do not change keybindings, actions, rendering, or the manual.

## II. Fact Sheet (Investigation Evidence)

- `yate/editor_core/buffer.py:626-706` three primitives: descending processing protects unprocessed source positions,

  `new_pos` is only written but never remapped. Reproduction: three points `(0,0)(1,0)(2,0)` insert `"\n"`,

  extra cursors write back `(2,0)(3,0)`, correct is `(3,0)(5,0)` — review M1 is accurate.

- Same-row column drift (uncovered by bot): `"ABCDE"` points `(0,3)`+`(0,5)` backspace,

  `(0,5)` records `(0,4)` then `(0,3)` deletes one more cell, `(0,4)` becomes invalid (out of bounds of `len("ABD")`) —

  **the bot's `_shift_recorded` (which only shifts line numbers) is insufficient to fix M1**.

- The render end directly consumes the raw `extra_cursors`

  (`yate/editor_view/editor.py:387,565`); drifted positions would draw misaligned cursor blocks, confirming high risk.

- `add_cursor_below` (`buffer.py:312-327`) target point line number = lowest point's line + 1,

  strictly greater than all existing point line numbers (`_multi_points()` already clamps + deduplicates) → structurally unreachable for duplicates.

- `yate/flows/mouse_flows.py:74,86`: `event.meta and not isinstance(keymap, VimKeymap)`

  is computed twice; O2 is accurate.

- Existing test baseline: `tests/test_editor_core.py::TestMultiCursor` 19 cases;

  among them `test_insert_at_points_descending_order_with_newline` only asserts row content, not coordinates

  (exactly the reason M1 slipped through), its function body must not be changed (lesson from round 1 W-1); add independent new cases.

## III. Alternative Approaches and Rejection Rationale

**M1 remapping strategy**

- **Approach A (adopted): precise per-operation remapping**. Each primitive remaps its `new_pos` inline after its own operation branch,

  with rules derived from the exact effect that operation has on the document (see §4 rule table); the insert remapping logic

  is the most complex (cross-row / same-row × single-line / multi-line text, 4 quadrants), extracted into the module-level pure function `_remap_after_insert`.

- Approach B (rejected): the bot's suggested unified `_shift_recorded(new_pos, r, c, delta)` only shifts line numbers,

  cannot handle same-row column shifts (counter-example in fact sheet item 2), copying it would leave a half-fixed state.

- Approach C (rejected): switch to ascending processing + remap unprocessed source positions — the symmetric problem still requires remapping,

  and would overturn the existing descending design and its 19-case test baseline, a larger change surface.

- Approach D (rejected): content-marker tracking (sentinel characters) — intrusive to text content, pollutes undo snapshots

  and LSP sync, disproportionate complexity.

**O1**

- The bot's suggested deduplication check (rejected): the target line is strictly greater than all existing point lines, the check never triggers,

  it is dead code and would become a permanent branch-coverage hole.

- Adopted: document in the docstring the invariant that "target line = lowest point line + 1, so no deduplication is needed".

**Remapping correctness essentials (invariants under descending processing)**

- `insert_at_points`: when processing `(r,c)`, recorded keys have line number `pr ≥ r`; on the same row `pc > c`.

- `delete_at_points` join (`(r,0)` merges into previous row): recorded keys `pr ≥ r`

  (same-row `(r,c0>0)` and lower rows processed first); points with `pr == r` merge into `(r-1, seam+pc)`,

  `pr > r` moves up one row. The join point's own recorded `(r-1, seam)` is taken over by subsequent same-row operation remapping.

- `delete_forward_at_points` join (`(r,len)` merges into next row): recorded keys `pr ≥ r+1`;

  `pr == r+1` merges into `(r, c+pc)`, `pr > r+1` moves up one row; its own recorded `(r, c)` is likewise

  taken over by subsequent same-row operation.

## IV. Step-by-Step Implementation

### Step 1: M1 — buffer.py remapping + pinned-point tests

Input: §2 facts and §3 approach A rule table. Files to change:

- `yate/editor_core/buffer.py`

  - Add module-level pure function `_remap_after_insert(new_pos: dict[Pos, Pos], pos: Pos, parts: list[str]) -> None`:

    for a recorded `(pr, pc)`: `pr < r` or (`pr == r` and `pc < c`) → unchanged; `pr > r` →

    `(pr+k, pc)`; `pr == r` and `k == 0` → `(r, pc + len(parts[0]))`;

    `pr == r` and `k > 0` → `(r+k, pc - c + len(parts[-1]))` (`k = len(parts) - 1`).

    Called by `insert_at_points` after each `_apply_text`.

  - `delete_at_points`: after the same-row delete branch `pr == r and pc >= c → (r, pc-1)`;

    after the join branch `pr == r → (r-1, seam+pc)`, otherwise `pr → pr-1` (else form,

    to avoid coverage holes from unreachable branches).

  - `delete_forward_at_points`: after the same-row delete branch `pr == r and pc > c → (r, pc-1)`;

    after the join branch `pr == r+1 → (r, c+pc)`, otherwise `pr → pr-1`.

  - Add one sentence of remapping explanation to each of the three primitives' docstrings; document the

    O1 invariant in `add_cursor_below`'s docstring.

- `tests/test_editor_core.py`: add 6 cases (do not touch existing function bodies), all asserting

  `cursor` / `extra_cursors` coordinates and `lines`:

  1. `test_insert_at_points_newline_remaps_recorded_positions` — the bot's original reproduction:

     three points insert `"\n"` → `(1,0)/(3,0)/(5,0)`;

  2. `test_insert_at_points_remaps_recorded_row_on_same_row_split` — two same-row points insert

     `"X\nY"`, the earlier-recorded point moves down one row as the later same-row split occurs;

  3. `test_delete_at_points_remaps_same_row_recorded_column` — two same-row points backspace,

     the earlier-recorded column shifts left with the deletion (`(0,4)→(0,3)`);

  4. `test_delete_at_points_join_remaps_recorded_points` — combined join + same-row + lower-row three points,

     covering both the `pr == r` and `pr > r` branches;

  5. `test_delete_forward_at_points_join_remaps_recorded_points` — same-row + join +

     deeper-lower-row combination, covering `pr == r+1`, `pr > r+1`, and same-row taking over the join's own record;

  6. `test_delete_forward_at_points_remaps_same_row_recorded_column` — two same-row points forward-delete.

Output: `pytest tests/test_editor_core.py -q` all green (6 new cases pass, 19 existing cases no regression);

`pytest tests/test_editor_core.py --cov=yate/editor_core --cov-branch --cov-report=term-missing`

no missing branches for newly added code in buffer.py.

Acceptance commands (inside worktree):

```powershell

.venv\Scripts\python.exe -m pytest tests/test_editor_core.py -q

.venv\Scripts\python.exe -m pyright yate/editor_core/buffer.py

```

Commit: `fix(editor-core): remap recorded multi-point positions after shifts`

### Step 2: O2 — mouse_flows.py extract local variable

Input: `yate/flows/mouse_flows.py:65-87`. Change: in `_on_down` extract

`adds_point = event.meta and not isinstance(keymap, VimKeymap)`,

reused by the branch condition and `self._dragging = not adds_point`; zero behavioral change,

existing mouse tests (`tests/test_mouse_flows.py` etc.) regress as acceptance.

Acceptance commands:

```powershell

.venv\Scripts\python.exe -m pytest tests/test_mouse_flows.py -q

.venv\Scripts\python.exe -m pyright yate/flows/mouse_flows.py

```

Commit: `refactor(flows): extract adds_point local in mouse down`

### Step 3: Closing Gate + Documentation Backfill

- Full gate (worktree `.venv`, first self-prove sandbox

  `.venv\Scripts\python.exe -c "import yate; print(yate.__file__)"` points to worktree):

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75

.venv\Scripts\python.exe -m tools.smoke_test run --no-color --fail-only

```

- Backfill this plan's §5 execution record and the review record disposition column (M1/O1/O2 landing results),

  commit `docs(plans): backfill the multi-cursor review fix results`.

## V. Execution Record (Closing Backfill)

- Step 1: **Done** (commit `30f82e4`). `_remap_after_insert` + three-primitive remapping landed;

  added 7 test cases (6 planned + 1 unplanned empty-text guard clause), `tests/test_editor_core.py`

  all green (exit 0); pyright `buffer.py` + `test_editor_core.py` 0 diagnostics.

- Step 2: **Done** (commit `5d3c83a`). `adds_point` local variable extracted, zero behavioral change;

  `test_app_mouse.py` / `test_support_mouse.py` / `test_action_table.py` all green (exit 0);

  pyright `mouse_flows.py` 0 diagnostics.

- Step 3 (full gate, worktree `.venv` sandbox self-proved pointing to worktree):

| Command | Result | Exit Code |

|---|---|---|

| pyright yate/ tests/ tools/ | 0 errors, 0 warnings, 0 informations | 0 |

| pytest tests/ -q | all green | 0 |

| pytest tests/test_architecture.py -q | 28 passed | 0 |

| pytest tests --cov=yate --cov-branch --cov-fail-under=75 | TOTAL 92% (91.54%), meets threshold | 0 |

| tools.smoke_test run --no-color --fail-only | 109/109 scenarios, 1323/1323 checks | 0 |

- Deviation record (all with empirical basis):

  1. `_remap_after_insert` landed as a two-branch form (`pr > r` shift / otherwise same-row right shift),

     the `pr < r`, `pc < c` guards and the `k>0 and pr == r` quadrant from the plan's rule table were not implemented —

     under the descending invariant these three are unreachable (the return position of multi-line text must be below the edited row, same-row records only come from single-line text), keeping them would be dead branches + coverage holes (same class of issue as round 1 W-2); behavior is equivalent to the rule table,

     buffer.py branch coverage measured no new holes (92%, missing lines are all untouchable existing branches).

  2. The three primitives unified the order "remap recorded items first, then record this point's position": if the join/forward-delete branch recorded first,

     this point's position would be shifted a second time by this operation (implementation refinement; the plan did not explicitly state the order).

  3. Unplanned addition of `test_insert_at_points_empty_text_is_noop`: the empty-text guard clause coverage gap registered in round 1 W-2,

     closed incidentally this time.

  4. Plan §4 cases 4/5 expanded from three points to four-point combinations: together covering the path "the position recorded by the join operation itself

     is taken over by a subsequent same-row operation" (this path was confirmed by manual deduction to exist; the original three-point scenario does not pass through it).

### Round 2: Expert Re-review Disposition (2026-10-10)

Code re-review (per-branch deduction + inductive proof + gate measurement) concluded MINOR ISSUES: M1 remapping arithmetic

is correct, remapping vs. recording order is correct, the four deviations are accepted; additionally 1 WARNING + 2 suggestions,

all disposed after user confirmation:

1. WARNING (size-exemption register distortion) → fixed. §3.7 formally exempts the originally missing enum

   `editor_core/buffer.py`, and line count stopped at 994 (re-review actually 1051). buffer.py

   has been added to the rule text's formal list (1051 lines, text model / undo / multi-point primitives single responsibility) and the caliber note synced;

   `SIZE_EXEMPT_FILES` already contains this key, no change needed. Correction: the re-review report's claim that "neither of the two rule-text places was updated" is partly outdated — the 994 re-test note was already present (verified after merge), the real gap was the missing formal

   enum and the stale line count after the fix.

2. Suggestion (`_remap_after_insert` else branch hardcodes `r`) → fixed. Changed to `(pr, pc +

   len(parts[0]))`: under the descending invariant`pr == r` always holds, zero behavioral change, removing the implicit coupling on

   "the invariant is never eroded".

3. Suggestion (no test for consecutive join remapping chain) → fixed. Added 2 cases:

   `test_delete_at_points_consecutive_joins_fold_join_records` and

   `test_delete_forward_at_points_consecutive_joins_fold_join_records` —

   the seam record of the first join is folded/taken over again by the second join (backspace `pr == r`

   fold, forward `pr == r+1` fold), expected values verified by manual deduction.

Post-re-review full gate re-run (worktree, including state after master merge `dfaebca`):

| Command | Result | Exit Code |

|---|---|---|

| pyright yate/ tests/ tools/ | 0 errors, 0 warnings, 0 informations | 0 |

| pytest tests/ --cov=yate --cov-branch --cov-fail-under=75 | all green, TOTAL 92% (91.56%), buffer.py holds 99% | 0 |

The split route suggested by the re-review report (extract multi-point primitives to `editor_core/multi_cursor.py`) was not adopted:

this round is handled as "registered exemption"; splitting is a structural initiative, consistent with the round-1 rejection rationale for this suggestion.

## VI. Risks and Rollback

| Risk | Mitigation |

|---|---|

| Remapping rules err in sharp scenarios (adjacent points, multi-point convergence, `(0,0)`/last-row no-op mixes) | §4 6 pinned cases + existing 19-case regression + smoke `vim_multi_cursor_ops` / `vsc_multi_cursor_mouse`; rule table manually deduced per quadrant |

| Join branch's own recorded position depends on subsequent same-row operation take-over, high comprehension cost | docstring and inline comments state the invariant (lower bound of recorded key line numbers under descending order) |

| undo snapshot path affected | do not touch `_snapshot`/`_restore`; existing cases like `test_undo_restores_extra_cursors_clamped_after_shrink` regress as endorsement |

Rollback: the three commits are independent and each `git revert`able; Step 1 and Step 2 have no file intersection.

```mermaid

flowchart LR

    A["Descending processing of point p=(r,c)"] --> B{"Operation type"}

    B -->|insert| C["after _apply_text<br/>_remap_after_insert<br/>(cross-row k / same-row column)"]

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

1. **M2 (blocking)**: when a selection coexists with extra cursors, the three multi-point primitives leave a dangling

   `anchor` after deleting rows, and `cut`/`copy` index out-of-bounds rows via `selected_text()`/`yank_selection()`

   raising `IndexError`. Fix: clear the primary selection explicitly at each primitive's entry, carrying the invariant "selection axis and extra-cursor axis

   are mutually exclusive" from the moment of entry (`add_cursor_at`/`add_cursor_below`) through to the editing phase;

   add regression cases for the crash path.

2. **O3 (improvement)**: rewrite the last sentence of `_remap_after_insert`'s docstring to an accurate description

   (the remapped object is records from earlier iterations), pure comment zero behavior.

3. **O4 (improvement)**: turn the three ternary lambdas `newline`/`delete_backward`/`delete_forward` in `actions.py`

   into named functions; unify `add_cursor_below` return value to None. Zero behavioral change

   (the `registry.execute` contract already discards handler return values, `registries.py:65-71`).

4. **O5 (improvement)**: add a help-only comment to the `<alt-c>` help entry in `keymaps/vim.py`,

   pure comment zero behavior.

**Non-Goals**

- Do not add guards or clamps to `cut`/`copy`/`selected_text`: after M2 roots out the problem at the state-creation point,

  dangling anchors no longer exist, and defensive checks at the consumption end are masking (see 7.3 rejection).

- Do not change `cut`/`copy` semantics in multi-cursor mode (current behavior of whole-row operations when no selection exists is preserved).

- Do not touch the mouse_flows click branch (shift+click building a selection without clearing `extra_cursors` is

  reasonable interaction: click-collapse is the responsibility of the plain click branch).

### 7.2 Fact Sheet (Round 3 Investigation Evidence)

- Coexistence is reachable: `yate/flows/mouse_flows.py:82-84` — non-meta shift+click goes through

  `set_cursor(pos, select=True)` which only sets `anchor` (`buffer.py:369-371`), not clearing

  `extra_cursors`; after ALT+click builds a point, shift+click makes the two axes coexist.

- Primitives do not clear anchor: `yate/editor_core/buffer.py:649/681/723` within the three primitives' ranges

  there is no `self.anchor` assignment at all (full Grep evidence); `delete_at_points` join branch

  (`:700-711`) deletes rows only remapping `new_pos`.

- Crash chain: `has_selection()` (`buffer.py:281`) only compares `anchor != cursor`;

  `selected_text()` (`:295-300`) indexes `self.lines[r1]` directly with no clamp;

  `yank_selection()` (`:921-922`) same path; cut/copy in `actions.py:148/165`

  only judge `has_selection()`. Reproduction: three-line document, three points `(0,0)(1,0)(2,0)`,

  `anchor=(2,5)`, `delete_at_points()` → rows 2/1 deleted leaving 1 row →

  `Ctrl+X` → `lines[2]` IndexError.

- undo linkage: `_snapshot`/`_restore` (`buffer.py:194-203`) record and restore

  anchor — clearing anchor must happen before `_snapshot()`, otherwise undo resurrects the dangling selection.

- O3: the last sentence of `_remap_after_insert`'s docstring (`buffer.py:74-75`) and the

  `insert_at_points` loop (`:672-675`, `_apply_text` gets recorded → remap →

  write `new_pos[pos]`) are ambiguously worded.

- O4: `actions.py:36-63` three ternary lambdas; `:119-123` `add_cursor_below`

  returns bool; same file `cut`/`copy` (`:136-171`) / `_clear_selection` (`:125-127`)

  are named-function paradigms. plan-c §5 risk table (`multi-cursor-plans/multi-cursor-actions-mouse-plan-c.md:162`)

  preset: "if over 100 cols or review finds it hard to read, land a module-level `_newline(ctx)` function".

  `registry.execute` (`registries.py:65-71`) discards handler return values —

  `test_action_table.py:276`'s `is True` assertion is about registration existence, O4 has no related change.

- O5: `keymaps/vim.py:171-174` help entry has no comment; `:458-460` `_handle_normal`

  hardcodes the `if key == "\x1bc"` branch (with a behavior comment).

- Test baseline: `tests/test_editor_core.py::TestMultiCursor` (from `:1331`,

  `_buffer()` three-line sample), after the last round a total of 19+9+2 cases all green.

### 7.3 Alternative Approaches and Rejection Rationale

**M2 fix point**

- **Approach A (adopted): clear anchor at the three primitives' entry**. After `_ensure_writable()`,

  before `_snapshot()`, add one line `self.anchor = None` to each. The invariant closes at the state-creation point,

  one fix covers all current and future consumers (cut/copy/delete_selection/rendering);

  the undo snapshot records the post-clear state, not resurrecting the dangling selection.

- Approach B (rejected): add `has_extra_cursors()` guard to cut/copy — only blocks two consumption ends,

  the dangling anchor state itself remains (the render end's `selected_rows` etc. can equally reach it),

  misplaced defense point.

- Approach C (rejected): clamp line numbers in `selected_text()`/`yank_selection()` — masks

  state rot, treats the symptom not the cause.

**O4 form**

- Adopted: named functions inside populate `_newline` / `_delete_backward` /

  `_delete_forward` / `_add_cursor_below` (same style as existing `cut`/`copy`/

  `_clear_selection`; plan-c writes both "module-level" and "same style as cut/copy",

  follow the actual paradigm landing inside populate).

- Rejected: only wrap add_cursor_below with `-> None` while keeping the three ternary lambdas —

  the readability issue pointed out by the review is unresolved, half-fixed.

**M2 state flow**

```mermaid

flowchart LR

    A["ALT+click builds point<br/>add_cursor_at clears anchor"] --> B["shift+click builds selection<br/>set_cursor(select=True)<br/>anchor and extra_cursors coexist"]

    B --> C{"Backspace<br/>delete_at_points"}

    C -->|"before fix"| D["join branch deletes row<br/>anchor=(2,5) dangling<br/>cut/copy → IndexError"]

    C -->|"after fix"| E["primitive entry anchor=None<br/>has_selection False<br/>cut/copy take whole-row branch"]

    style D fill:#ffcdd2,color:#b71c1c

    style E fill:#c8e6c9,color:#1a5e20

```

### 7.4 Step-by-Step Implementation

#### Step 1: M2 — buffer.py three-primitive entry clears anchor + regression cases

Files to change:

- `yate/editor_core/buffer.py`: `insert_at_points` / `delete_at_points` /

  `delete_forward_at_points` insert `self.anchor = None` after `self._ensure_writable()`

  and before `points = self._multi_points()`;

  add one sentence of selection-mutual-exclusion explanation to each of the three primitives' docstrings.

- `tests/test_editor_core.py` (add 2 cases inside `TestMultiCursor`, do not touch existing cases):

  1. `test_delete_at_points_clears_stale_anchor_before_join` — the review's original crash

     path: three points + manually set `anchor=(2,5)`, after backspace join assert

     `anchor is None`, `selected_text() is None`, `yank_selection()` returns normally

     the whole-row text (before the fix this call raised IndexError);

  2. `test_multi_point_primitives_clear_selection_anchor` — after setting anchor, call respectively

     `insert_at_points` and `delete_forward_at_points` (join-delete-row path),

     assert anchor is cleared, pinning the three-primitive-entry unified invariant.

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

Acceptance: the pytest command from Step 1 regresses all green. Commit:

`docs(editor-core): clarify insert remap docstring wording`

#### Step 3: O4 — actions.py named functions

Change: `yate/actions.py` editing block defines at top `_newline` / `_delete_backward`

/ `_delete_forward` (`ctx: ActionContext` annotation, returns None, internal if/else dispatch to

multi-point primitive or single-cursor method); selection block `_add_cursor_below` discards bool return.

Four reg calls pass the named functions, description text unchanged.

Acceptance:

```powershell

.venv\Scripts\python.exe -m pytest tests/test_action_table.py -q

.venv\Scripts\python.exe -m pyright yate/actions.py

```

Commit: `refactor(actions): name the multi-cursor dispatch handlers`

#### Step 4: O5 — vim.py help-only comment

Change: `yate/keymaps/vim.py:171` above KeyBinding add two lines of comment: help-only entry,

real dispatch is the hardcoded `\x1bc` branch in `_handle_normal` (NORMAL silently). Pure comment.

Acceptance: `pytest tests/test_vim_keymap.py -q` (if filename mismatches, run the keymaps-related

test file) all green. Commit: `docs(keymaps): mark alt-c help entry as help-only`

#### Step 5: Closing Gate + Documentation Backfill

Full gate (worktree `.venv`):

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75

.venv\Scripts\python.exe -m tools.smoke_test run --no-color --fail-only

```

Backfill this §7.5 execution record and the round-3 review record disposition column, commit:

`docs(plans): backfill the multi-cursor round-3 review results`

### 7.5 Execution Record (Closing Backfill)

- Step 1 (M2): **Done** (commit `370bbd5`). The three primitives' entry (after `_ensure_writable`,

  before `_snapshot`) unified `self.anchor = None` + three docstring mutual-exclusion notes;

  added 2 regression cases (crash path + insert/forward entry clearing), `tests/test_editor_core.py`

  all green (exit 0), pyright `buffer.py` + `test_editor_core.py` 0 diagnostics.

- Step 2 (O3): **Done** (commit `5ca3b34`). docstring last sentence rewritten, regression all green.

- Step 3 (O4): **Done** (commit `ffd4c9a`). `_newline` / `_delete_backward` /

  `_delete_forward` / `_add_cursor_below` named functions landed, `test_action_table.py`

  all green (exit 0), pyright `actions.py` 0 diagnostics.

- Step 4 (O5): **Done** (commit `77e823a`). help-only comment landed,

  `test_vim_keymap.py` all green (exit 0).

- Step 5 (full gate, worktree `.venv` sandbox self-proved pointing to worktree):

| Command | Result | Exit Code |

|---|---|---|

| pyright yate/ tests/ tools/ | 0 errors, 0 warnings, 0 informations | 0 |

| pytest tests/ -q | 2111 passed, 9 skipped | 0 |

| pytest tests/test_architecture.py -q | 28 passed | 0 |

| pytest tests --cov=yate --cov-branch --cov-fail-under=75 | TOTAL 92% (91.54%), buffer.py 99% (missing lines all existing untouched branches), meets threshold | 0 |

| tools.smoke_test run --no-color --fail-only | 109/109 scenarios, 1323/1323 checks | 0 |

- Deviation record: no material deviation. One implementation refinement: `insert_at_points`'s `self.anchor = None`

  lands after the empty-text no-op check (still within the `_ensure_writable`-after /

  `_multi_points`-before interval stated by the plan) — empty insertion has zero side effects, no state cleanup.

### 7.6 Risks and Rollback

| Risk | Mitigation |

|---|---|

| Clearing anchor at primitive entry changes existing case expectations (undo restore / selection interaction) | existing 30 TestMultiCursor cases regression + 2 new cases; `_snapshot` shoots after clearing, undo semantics self-consistent |

| O4 named-function change touches the action-table registration surface | `test_action_table.py` existing assertions (incl. `execute is True` registration existence) regress; zero behavioral change |

| After clearing anchor, cut/copy semantics in multi-cursor mode questioned | non-goal explicit: preserve current whole-row-op-no-selection behavior; mutual-exclusion invariant consistent with `add_cursor_at` docstring's existing declaration |

Rollback: the four fix commits are independent and each `git revert`able; Steps 1-4 file intersection only buffer.py

(Step 1/2, pure comments can be rolled back together).

## VIII. Round 4: PR !70 AI Teammate Review (note 51515577)

> Review record: [2026-10-10-pr70-multi-cursor-doc-hygiene-ai-review.md](../reviews/2026-10-10-pr70-multi-cursor-doc-hygiene-ai-review.md)

> (3 maintainability improvements O6/O7/O8, no blocking, low risk; user instruction explicit "fix item by item per suggestion → backfill → single commit", the instruction chain is approval, simplify closure without a NotifyUser step.)

### 8.1 Goals and Non-Goals

Goals:

1. O6: backfill the two `buffer.py` exemption-registered line counts in the rule text per measurement;

2. O7: fold the over-long single line of `delete_forward_at_points`'s docstring (≤88 cols);

3. O8: add vim meta-click intent comment to `mouse_flows.py`'s else branch.

Non-Goals: any behavior change (all three are pure doc/comment); the §5 historical execution

records of 994/1051 are preserved unchanged.

### 8.2 Fact Sheet (Round 4 Investigation Evidence)

- `buffer.py` measured `splitlines()` = 1061 (at review time; after master merge `eaa5dbc`

  - and round-3 docstring fixes) — the bot's reported 948 is based on a pre-master-merge snapshot,

  equally distorted; the rule-text `:181` registered 1051 is also a stale value.

- `buffer.py:735` "remapped through each later deletion …" paragraph was squeezed into a

  ~150-col over-long single line, verified accurate (a long line inherited from round-3 edits).

- `mouse_flows.py:81-84` else branch: in vim mode meta-click, because `meta=True`,

  falls into the neither-add-nor-clear-point path (consistent with round-1 S-3 known non-goal), with no comment, verified accurate.

- O7 folding makes `buffer.py` gain one line → re-measure after fix settles at 1062 (splitlines basis).

### 8.3 Step-by-Step Implementation (mechanical fixes, single commit)

1. O6: `architecture-boundaries.md` formal list (1051→final 1062) and caliber

   note (append round-4 re-test chain 1061→O7 fold +1→1062);

2. O7: fold that docstring sentence into three lines, longest 81 cols;

3. O8: add two lines of comment at the else branch head (adopt bot wording);

4. Verify changed-surface coverage + backfill this section + single commit.

### 8.4 Execution Record (Closing Backfill)

- O6: **Done**. Formal list and caliber note both backfilled to final 1062 (review-time 1061,

  O7 fold adds one line); review-record O6 disposition column synced to final-state wording.

- O7: **Done**. Folded into three lines, longest 81 cols; `buffer.py` from 1061 → 1062 lines.

- O8: **Done**. Two-line comment landed (vim multi-cursor only comes from ALT+C, meta-click intentionally

  stays single-cursor).

- Verification (changed-surface coverage):

| Command | Result | Exit Code |

|---|---|---|

| pyright yate/editor_core/buffer.py yate/flows/mouse_flows.py | 0 errors, 0 warnings, 0 informations | 0 |

| pytest tests/test_editor_core.py tests/test_app_mouse.py tests/test_support_mouse.py tests/test_architecture.py | 193 passed, 1 skipped | 0 |

- Deviation record: O6 registered number was not finalized at review-time 1061, but at the post-O7-fold final

  1062 — rule §3.7 requires "when modifying a file, line count must be synced", after O7 adds a line 1061 immediately

  becomes stale; the caliber note preserves the 1061 re-test chain for traceability.

### 8.5 Risks and Rollback

| Risk | Mitigation |

|---|---|

| Line-count registration distorts again with later evolution | caliber note preserves re-test chain (994→1051→1061→1062), later review has evidence |

| Pure-comment change affects behavior | none: pyright + related test regression all green |

Rollback: the single commit can be wholly `git revert`ed.
