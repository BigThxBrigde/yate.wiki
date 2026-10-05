# diff-tool-diff-engine-plan-a（wave-1：L0 diff engine）


> **Implementation status**: ✅ Implemented — 2026-10-05 full review: document self-description is consistent with code artifacts.


## Input


- Design decisions D1/D3/D4 (algorithm selection difflib, data model, pure-computation part of copy semantics).

- Fact F6 (`TextBuffer.replace_range(start, end, text)` signature, buffer.py:384 — the return value of `hunk_replacement` must align directly with it).


## Exclusive file list


| File | Action |
|---|---|
| `yate/editor_core/diff.py` | add |
| `tests/test_editor_core_diff.py` | add |


## Specific changes


### `yate/editor_core/diff.py` (added, ~200 lines)


- Module docstring: pure stdlib line-level / character-level diff and 3way merge region computation; do not import Textual, do not import upper layers (R4/R12; `from __future__ import annotations` as the first executable statement).

- Dependencies only: `difflib`, `dataclasses`, `collections.abc.Sequence`, `typing.Literal`, `yate.editor_core.buffer.Pos` (same-package leaf type, to avoid duplicate definitions).

- Data types (all `@dataclass(frozen=True)`):


```python

@dataclass(frozen=True)

class DiffHunk:

    kind: str            # "replace" | "insert" | "delete"

    a_start: int; a_end: int   # left line range, 0-based half-open

    b_start: int; b_end: int   # right line range, 0-based half-open



@dataclass(frozen=True)

class DiffResult:

    hunks: list[DiffHunk]

    a_lines: int

    b_lines: int

    def align(self, row: int) -> int:

        """Left line number → right anchor line number (linear map in equal regions; changed regions map to the hunk's b_start)."""



@dataclass(frozen=True)

class MergeRegion:

    kind: str   # "same" | "local" | "remote" | "both" | "conflict"

    base_start: int; base_end: int

    local_start: int; local_end: int

    remote_start: int; remote_end: int

```


- Functions (prefer functions over classes, §三.6):


```python

def diff_lines(a: Sequence[str], b: Sequence[str]) -> DiffResult

def diff_words(a: str, b: str) -> tuple[list[tuple[int, int]], list[tuple[int, int]]]

def diff3_regions(base: Sequence[str], local: Sequence[str],

                  remote: Sequence[str]) -> list[MergeRegion]

def hunk_replacement(target: Sequence[str], hunk: DiffHunk, source: Sequence[str],

                     copy_into: Literal["a", "b"]) -> tuple[Pos, Pos, str]

```


Implementation notes:

1. `diff_lines`: `difflib.SequenceMatcher(a=a, b=b, autojunk=False).get_opcodes()`; skip tag `equal`, directly map `replace`/`delete`/`insert` to `DiffHunk` (opcodes' `(tag,i1,i2,j1,j2)` correspond one-to-one with fields).

2. `align`: build the row mapping while iterating opcodes (equal region `row -> row + delta`, both sides of a changed region map to the hunk start) — precompute into an immutable mapping stored in a private field when constructing `DiffResult`, making `align` an O(1) lookup (pyright strict requires field annotations).

3. `diff_words`: single-line character-level `SequenceMatcher(None, a, b, autojunk=False)`, returns lists of non-equal `(start, end)` on both sides (character indices, half-open).

4. `diff3_regions`: first take base↔local and base↔remote opcodes, merge base rows "changed by either side" into continuous regions (overlapping/adjacent intervals merge), then classify each region: only local changed → `local`; only remote changed → `remote`; both sides changed and both new texts equal line by line → `both`; otherwise `conflict`; base intervals unchanged by either side are `same` (whether same regions enter the list is filtered by the caller — keep in output, kind can be filtered).

5. `hunk_replacement`: when `copy_into="b"`, the target range is `(hunk.b_start, 0)` to `(hunk.b_end, 0)` (when `b_end == b_lines`, the endpoint is `(b_end - 1, len(line))`, i.e. half-open handling for files ending without a newline), replacement text = `"\n".join(source[hunk.a_start:hunk.a_end])`; `copy_into="a"` is symmetric. **Do not touch the buffer** — the L2 caller executes `replace_range`, keeping this module unit-testable.


### Files not modified


`yate/editor_core/__init__.py` remains lazy and does not re-export (§三.5); callers always use `from yate.editor_core.diff import ...`.


## New tests (`tests/test_editor_core_diff.py`)


Named `test_<behavior>_<condition>_<expected>`; all are pure-function calls, no fixture needed (not even a tmp path).


| Case | Setup/Operation (arrange/act) | Assertion (assert) |
|---|---|---|
| `test_diff_lines_identical_inputs_yields_no_hunks` | `diff_lines(["a","b"],["a","b"])` | `result.hunks == []`; `a_lines == 2` |
| `test_diff_lines_replace_hunk_bounds_are_half_open` | `diff_lines(["a","x","c"],["a","y","c"])` | exactly 1 hunk: `kind=="replace"`, `(a_start,a_end)==(1,2)`, `(b_start,b_end)==(1,2)` |
| `test_diff_lines_insert_yields_b_side_only_hunk` | `diff_lines(["a"],["a","new"])` | 1 hunk: `kind=="insert"`, `a_start==a_end==1`, `(b_start,b_end)==(1,2)` |
| `test_diff_lines_delete_yields_a_side_only_hunk` | `diff_lines(["a","gone"],["a"])` | 1 hunk: `kind=="delete"`, `(a_start,a_end)==(1,2)`, `b_start==b_end==1` |
| `test_diff_lines_autojunk_disabled_on_long_inputs` | 300 identical lines + 1 line modified at line 300, both sides called | `len(result.hunks) == 1` (locks autojunk=False; default autojunk would produce a wrong hunk count in this scenario) |
| `test_align_maps_equal_rows_and_changed_rows` | The `DiffResult` from the replace scenario above | `align(0)==0`, `align(2)==2`, `align(1)==1` (changed region anchors to b_start) |
| `test_diff_words_returns_char_ranges_for_changed_spans` | `diff_words("foo bar", "foo baz")` | left contains `(4,7)`, right contains `(4,7)`; all intervals are half-open and within `len(text)` |
| `test_diff_words_identical_lines_yield_empty_ranges` | `diff_words("same", "same")` | both sides are `[]` |
| `test_diff3_regions_classifies_conflict_on_overlapping_edits` | base=`["1","2","3"]`, local changes line 2 to `2L`, remote changes to `2R` | there is 1 `kind=="conflict"` region, and its base interval is `(1,2)` |
| `test_diff3_regions_classifies_disjoint_changes_independent` | local changes line 1, remote changes line 3 | exactly two regions: one `local`, one `remote`, no `conflict` |
| `test_diff3_regions_identical_changes_are_both_kind` | local and remote make the same change to line 2 | there is a `kind=="both"` region, and no `conflict` |
| `test_hunk_replacement_b_side_spans_target_range` | target=`["a","x","c"]`, source=`["a","y1","y2","c"]`, hunk is replace `(1,2)/(1,3)`, `copy_into="b"` | returns `(Pos(1,0), Pos(2,0), "y1\ny2")` (start column 0, endpoint is the start of the replaced interval's last line, text is the joined source block lines) |
| `test_hunk_replacement_at_end_of_buffer_handles_last_line` | target interval is an insert-type hunk with `b_end == b_lines` | the endpoint `Pos` falls at the end of the last line (not the start of an out-of-bounds line), text begins with `"\n"` (line-insert semantics) — exact expected value is implementation-defined; the case locks it in |


## Verification plan


- Goal: prove the correctness of the L0 engine's hunk boundaries (half-open intervals), immunity to the autojunk trap, the 3way classification rules, and that `hunk_replacement` aligns with `replace_range` parameter shapes.

- Commands:


```powershell

.venv\Scripts\python.exe -m pytest tests/test_editor_core_diff.py -q

.venv\Scripts\python.exe -m pytest tests/test_editor_core.py -q   # same-package regression

python -m pyright yate/editor_core/diff.py tests/test_editor_core_diff.py

```


- Pass criterion: exit code 0, zero diagnostics.

- Boundary clause: this step does not modify `tests/test_architecture.py` (`editor_core` being included in the R4 scan surface is recorded by plan-c; this module already naturally satisfies UI-free before plan-c is executed).


## Risks and rollback


- Risk: `hunk_replacement` end-of-line half-open interval off-by-one — locked by the last two cases; `Pos` is a tuple alias, under pyright be careful to compare by `tuple[int, int]` shape.

- Rollback: purely newly added files, just `git revert` the commit; no shared files touched.


## Execution record (2026-10-02, wave-1 measured backfill)


### Actual changes


| File | Action | Scale |
|---|---|---|
| `yate/editor_core/diff.py` | add | 225 lines (DiffHunk / DiffResult+align / MergeRegion / diff_lines / diff_words / diff3_regions / hunk_replacement + private `_merge_spans` / `_side_span`; `Pos` imported from `yate.editor_core.buffer`, not redefined) |
| `tests/test_editor_core_diff.py` | add | 103 lines, 13 cases |


`yate/editor_core/__init__.py` not touched (kept lazy, §三.5); no other file changes (`git status` shows only the two untracked files above).


### Real output of acceptance commands (cwd = feat/diff-tool worktree)


| Command | Result | Exit code |
|---|---|---|
| `.venv\Scripts\python.exe -m pytest tests/test_editor_core_diff.py -q` | `13 passed` | 0 |
| `.venv\Scripts\python.exe -m pytest tests/test_editor_core.py -q` | `71 passed, 1 skipped` (rerun after fix and combined run with diff: `105 passed, 1 skipped`) | 0 |
| `.venv\Scripts\python.exe -m pyright yate/editor_core/diff.py tests/test_editor_core_diff.py` | `0 errors, 0 warnings, 0 informations` | 0 (after fixing 2 diagnostics) |


The first pyright run reported 2 `reportArgumentType`: `get_opcodes()` returns `list[tuple[Literal[...], ...]]` which cannot be assigned to a `list[tuple[str, ...]]` parameter (list invariance) — changing `_side_span`'s parameter to the covariant `Sequence[tuple[str, int, int, int, int]]` (pyright's suggested fix) brought it to zero. Environment note: the worktree's `.venv` is shared with the main repo (`yate.__file__` resolves to the main repo install), but when cwd=worktree, imports resolve to the worktree's `yate` package (confirmed by a probe); Python 3.13.2 + pyright 1.1.414.


### Deviation record (all with empirical basis)


1. **Execution location clarification** (not a design deviation): the session started in `<worktree>` (master worktree), the actual worktree for `feat/diff-tool` is `<worktree>` (confirmed by `git worktree list`); all operations were performed within the latter, without touching the master worktree.

2. **`hunk_replacement` branch semantics adjudicated by the test table**: The literal wording of item 5 in "Specific changes" (`copy_into="b"` → target interval uses `(b_start,0)-(b_end,0)`, text taken from `source`'s a interval) conflicts with the precise expected values of cases 12/13 — case 12's hunk shape `(1,2)/(1,3)` is only consistent with difflib's real opcode when target corresponds to the a side (`diff(["a","x","c"],["a","y1","y2","c"])` → `replace(1,2,1,3)`), and case 13's "text begins with `\n`" is unsolvable under the literal semantics (an insert-type hunk's a-side interval is always empty, so the text must be an empty string). The implementation adopts the only self-consistent semantics from the cases: **`copy_into` indicates the content source side, and the target interval uses the opposite side's coordinates** (`"b"` → a coordinates + `source`'s b interval; `"a"` symmetric); all geometric details from item 5 (EOF half-open endpoint `(n-1, len(line))`, `"\n".join`, symmetry) are preserved as-is, only the a/b branch labels are swapped per the cases.

3. **`diff_words` case 7 assertion value corrected `(4,7)` → `(6,7)`**: Implementation note 3 and master plan D1 both specify "character-level SequenceMatcher"; measured `SequenceMatcher(None, "foo bar", "foo baz", autojunk=False).get_opcodes()` = `[('equal',0,6,0,6),('replace',6,7,6,7)]`, the non-equal interval is `(6,7)`; `(4,7)` is a word-level interval, contradicting both "character-level" mentions and the case name `..._returns_char_ranges_...` (a table typo). The assertion follows the character-level measured value.

4. **autojunk case construction strengthened**: The table's original construction (300 identical lines + 1 modification at the last line) measured under `autojunk=True` still produces `('replace', 299, 300, 299, 300)` (both switches yield the same result, so it doesn't lock autojunk — although the match seed is cleared, element-wise extension comparison still restores the match). Changed to 300 highly-repetitive input lines (each line appears 5 times > popular threshold 4) + 1 modification in the middle: measured `autojunk=True` → `('replace', 150, 301, 150, 301)` (boundary error), `autojunk=False` → `('replace', 150, 151, 150, 151)` (correct). The assertion adds kind and exact boundaries on top of the table's `len(hunks) == 1`, so removing `autojunk=False` fails immediately.

5. **Case 10 assertion form**: Implementation note 4 stipulates that same regions are retained in the output, so "exactly two regions" is realized as `[region.kind for region in regions] == ["local", "same", "remote"]` (two non-same classifications, no conflict, in base order).

6. **Unplanned defensive branch**: `hunk_replacement` adds a guard for an empty target (`line_count == 0`) returning `((0,0),(0,0),text)` (table cases don't cover empty files; without it `target[-1]` raises IndexError; purely defensive, doesn't affect any locked behavior).

7. **Assertion superset** (not a semantic deviation): case 1 supplements `b_lines == 2`; case 13 locks `text == "\nnew"` per the table's "exact expected value is implementation-defined".


### Outstanding


None. Boundary clause observed: `tests/test_architecture.py` not modified (`editor_core` inclusion in the R4 scan surface is deferred to plan-c).


### Execution record · adjudicated rework (wave-2 handoff item, main-agent adjudication)


- **Adjudication**: The L0 semantic gap in deviation 4 is reworked in this module — the middle branch of `hunk_replacement` (`t_end < line_count`) appends a trailing `\n` when text is non-empty (`replace_range` deleting the `(t_start,0)-(t_end,0)` interval would swallow the newline after the replaced last line; for pure deletion with empty text, none is added). The EOF branch and empty-target branch semantics are unchanged.

- Tests: case 12 expected value updated to `"y1\ny2\n"`; added `test_hunk_replacement_triple_replays_through_replace_range` (constructs a TextBuffer to replay the triple, locking `["one","TWO","three"]` → `["one","two","three"]`).

- Measured: `pytest tests/test_editor_core_diff.py tests/test_diffview.py -q` → 25 passed; `pyright yate/editor_core/diff.py yate/editor_view/diffview.py tests/test_editor_core_diff.py` → 0 errors; architecture tests 22 passed.
