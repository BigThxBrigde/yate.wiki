# diff-tool-diff-engine-plan-a（wave-1：L0 diff engine）

Main plan: [../diff-tool-plan.md](../diff-tool-plan.md) · Overview: [overview.md](overview.md)

## Input

- Design decisions D1/D3/D4 (algorithm selection difflib, data model, and the pure-computation portion of the copy semantics).

- Fact F6 (`TextBuffer.replace_range(start, end, text)` signature, buffer.py:384 — the return value of `hunk_replacement` must align with it directly).

## Exclusive File List

| File | Action |
|---|---|
| `yate/editor_core/diff.py` | Add |
| `tests/test_editor_core_diff.py` | Add |

## Specific Changes

### `yate/editor_core/diff.py` (new, ~200 lines)

- Module docstring: pure stdlib line-level/character-level diff and 3way merge region computation; does not import Textual, does not import upper layers (R4/R12; `from __future__ import annotations` as the first executable statement).

- Dependencies only: `difflib`, `dataclasses`, `collections.abc.Sequence`, `typing.Literal`, `yate.editor_core.buffer.Pos` (same-package leaf type, to avoid redefinition).

- Data types (all `@dataclass(frozen=True)`):

```python

@dataclass(frozen=True)

class DiffHunk:

    kind: str            # "replace" | "insert" | "delete"

    a_start: int; a_end: int   # left-side line range, 0-based half-open

    b_start: int; b_end: int   # right-side line range, 0-based half-open



@dataclass(frozen=True)

class DiffResult:

    hunks: list[DiffHunk]

    a_lines: int

    b_lines: int

    def align(self, row: int) -> int:

        """Left-side line number → right-side anchor line number (identity region linear mapping; diff region maps to that hunk's b_start)."""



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

1. `diff_lines`: `difflib.SequenceMatcher(a=a, b=b, autojunk=False).get_opcodes()`, skip tag `equal`, map `replace`/`delete`/`insert` directly to `DiffHunk` (the opcodes' `(tag,i1,i2,j1,j2)` correspond one-to-one with the fields).

2. `align`: while iterating opcodes, build the line mapping synchronously (identity region `row -> row + delta`, both sides of a diff region map to the hunk start) — precompute into an immutable mapping stored in a private field when constructing `DiffResult`, so `align` is an O(1) lookup (pyright strict requires field annotations).

3. `diff_words`: single-line character-level `SequenceMatcher(None, a, b, autojunk=False)`, return both sides' non-equal `(start, end)` lists (character indices, half-open).

4. `diff3_regions`: first obtain base↔local and base↔remote opcodes, merge the base-line intervals "changed by either side" into continuous regions (overlapping/adjacent intervals merge), then classify each region: only local changed → `local`; only remote changed → `remote`; both sides changed and both new texts equal line-by-line → `both`; otherwise `conflict`; base intervals unchanged by either side → `same` (whether to include same regions in the list is filtered by the caller — retained in output, kind can be filtered).

5. `hunk_replacement`: when `copy_into="b"`, the target interval is `(hunk.b_start, 0)` to `(hunk.b_end, 0)` (when `b_end == b_lines`, the endpoint is `(b_end - 1, len(line))`, i.e. half-open handling for a file ending without a trailing newline); replacement text = `"\n".join(source[hunk.a_start:hunk.a_end])`; `copy_into="a"` is symmetric. **Does not touch the buffer** — the caller at L2 executes `replace_range`, keeping this module unit-testable.

### Files Not Modified

`yate/editor_core/__init__.py` stays lazy and does not re-export (§三.5); callers always use `from yate.editor_core.diff import ...`.

## New Tests (`tests/test_editor_core_diff.py`)

Named `test_<behavior>_<condition>_<expected>`; all pure function calls, no fixture needed (not even tmp paths).

| Case | Arrange/Act | Assert |
|---|---|---|
| `test_diff_lines_identical_inputs_yields_no_hunks` | `diff_lines(["a","b"],["a","b"])` | `result.hunks == []`; `a_lines == 2` |
| `test_diff_lines_replace_hunk_bounds_are_half_open` | `diff_lines(["a","x","c"],["a","y","c"])` | exactly 1 hunk: `kind=="replace"`, `(a_start,a_end)==(1,2)`, `(b_start,b_end)==(1,2)` |
| `test_diff_lines_insert_yields_b_side_only_hunk` | `diff_lines(["a"],["a","new"])` | 1 hunk: `kind=="insert"`, `a_start==a_end==1`, `(b_start,b_end)==(1,2)` |
| `test_diff_lines_delete_yields_a_side_only_hunk` | `diff_lines(["a","gone"],["a"])` | 1 hunk: `kind=="delete"`, `(a_start,a_end)==(1,2)`, `b_start==b_end==1` |
| `test_diff_lines_autojunk_disabled_on_long_inputs` | 300 identical lines + 1 line modified at line 300, call both sides | `len(result.hunks) == 1` (locks in autojunk=False; default autojunk produces wrong hunk count in this scenario) |
| `test_align_maps_equal_rows_and_changed_rows` | `DiffResult` from the replace scenario above | `align(0)==0`, `align(2)==2`, `align(1)==1` (diff region anchors to b_start) |
| `test_diff_words_returns_char_ranges_for_changed_spans` | `diff_words("foo bar", "foo baz")` | left contains `(4,7)`, right contains `(4,7)`; all intervals half-open and within `len(text)` |
| `test_diff_words_identical_lines_yield_empty_ranges` | `diff_words("same", "same")` | both sides `[]` |
| `test_diff3_regions_classifies_conflict_on_overlapping_edits` | base=`["1","2","3"]`, local changes line 2 to `2L`, remote changes it to `2R` | there is 1 `kind=="conflict"` region, and its base interval is `(1,2)` |
| `test_diff3_regions_classifies_disjoint_changes_independent` | local changes line 1, remote changes line 3 | exactly two regions: one `local`, one `remote`, no `conflict` |
| `test_diff3_regions_identical_changes_are_both_kind` | local and remote make the same change to line 2 | there is a `kind=="both"` region, and no `conflict` |
| `test_hunk_replacement_b_side_spans_target_range` | target=`["a","x","c"]`, source=`["a","y1","y2","c"]`, hunk is replace `(1,2)/(1,3)`, `copy_into="b"` | returns `(Pos(1,0), Pos(2,0), "y1\ny2")` (start column 0, end at the start of the replaced interval's end row, text is the source block lines joined) |
| `test_hunk_replacement_at_end_of_buffer_handles_last_line` | target interval `b_end == b_lines` insert-type hunk | the end `Pos` falls at end-of-line of the last row (not an out-of-bounds row start), text starts with `"\n"` (line-insertion semantics) — exact expected values are implementation-defined; the case locks them in |

## Verification Plan

- Goal: prove the L0 engine's hunk-boundary correctness (half-open intervals), autojunk trap immunity, 3way classification rules, and `hunk_replacement`/`replace_range` parameter-shape alignment.

- Commands:

```powershell

.venv\Scripts\python.exe -m pytest tests/test_editor_core_diff.py -q

.venv\Scripts\python.exe -m pytest tests/test_editor_core.py -q   # same-package regression

python -m pyright yate/editor_core/diff.py tests/test_editor_core_diff.py

```

- Pass criteria: exit code 0, zero diagnostics.

- Boundary clause: this step does not modify `tests/test_architecture.py` (`editor_core` entering the R4 scan surface is handled by plan-c tables; before executing plan-c this module already naturally satisfies UI-free).

## Risks and Rollback

- Risk: `hunk_replacement` last-line half-open interval off-by-one — locked in by the last two cases; `Pos` is a tuple alias, under pyright note to compare by `tuple[int, int]` shape.

- Rollback: purely newly added files, `git revert` that commit, no shared files touched.

## Execution Log (2026-10-02, wave-1 actual backfill)

### Actual Changes

| File | Action | Scale |
|---|---|---|
| `yate/editor_core/diff.py` | Add | 225 lines (DiffHunk / DiffResult+align / MergeRegion / diff_lines / diff_words / diff3_regions / hunk_replacement + private `_merge_spans` / `_side_span`; `Pos` imported from `yate.editor_core.buffer`, not redefined) |
| `tests/test_editor_core_diff.py` | Add | 103 lines, 13 cases |

`yate/editor_core/__init__.py` not touched (stays lazy, §三.5); no other file changes (`git status` shows only the two untracked files above).

### Real Acceptance Command Output (cwd = feat/diff-tool worktree)

| Command | Result | Exit Code |
|---|---|---|
| `.venv\Scripts\python.exe -m pytest tests/test_editor_core_diff.py -q` | `13 passed` | 0 |
| `.venv\Scripts\python.exe -m pytest tests/test_editor_core.py -q` | `71 passed, 1 skipped` (rerun after fix, combined with diff: `105 passed, 1 skipped`) | 0 |
| `.venv\Scripts\python.exe -m pyright yate/editor_core/diff.py tests/test_editor_core_diff.py` | `0 errors, 0 warnings, 0 informations` | 0 (after fixing 2 diagnostics) |

First pyright reported 2 `reportArgumentType`: `get_opcodes()` returns `list[tuple[Literal[...], ...]]` which cannot be assigned to a `list[tuple[str, ...]]` parameter (list invariance) — after changing `_side_span`'s parameter to covariant `Sequence[tuple[str, int, int, int, int]]` (per pyright's hint) it dropped to zero. Environment note: the worktree's `.venv` is shared with the main repo (`yate.__file__` resolves to the main repo install), but with cwd=worktree, imports resolve to the worktree's `yate` package (confirmed by probe), Python 3.13.2 + pyright 1.1.414.

### Deviation Record (all with empirical basis)

1. **Execution location clarification** (not a design deviation): the session started at `d:\Programming\yate` (master worktree), but the actual worktree for `feat/diff-tool` is `D:\Programming\yate-diff-tool` (confirmed by `git worktree list`); everything ran inside the latter, the master worktree was not touched.

2. **`hunk_replacement` branch semantics adjudicated by the test table**: item 5 of this plan's "Specific Changes" literally (`copy_into="b"` → target interval uses `(b_start,0)-(b_end,0)`, text taken from `source`'s a-range) conflicts with the exact expected values of cases 12/13 — case 12's hunk shape `(1,2)/(1,3)` is only consistent with difflib's real opcode when target corresponds to the a-side (`diff(["a","x","c"],["a","y1","y2","c"])` → `replace(1,2,1,3)`), and case 13's "text starts with `\n`" has no solution under the literal semantics (an insert-type hunk's a-side range is always empty, so the text must be an empty string). The implementation adopts the only self-consistent semantics from the cases: **`copy_into` indicates the content's source side, and the target interval uses the opposite side's coordinates** (`"b"` → a coordinates + `source`'s b-range; `"a"` symmetric); all geometric details of item 5 (EOF half-open endpoint `(n-1, len(line))`, `"\n".join`, symmetry) are kept as-is, only the a/b branch labels are swapped per the cases.

3. **`diff_words` case 7 assertion value corrected `(4,7)` → `(6,7)`**: implementation note 3 and main plan D1 both state "character-level SequenceMatcher"; actual `SequenceMatcher(None, "foo bar", "foo baz", autojunk=False).get_opcodes()` = `[('equal',0,6,0,6),('replace',6,7,6,7)]`, the non-equal interval is `(6,7)`; `(4,7)` is a word-level interval, contradicting both "character-level" statements and the case name `..._returns_char_ranges_...` (a table typo). The assertion is set to the character-level measured value.

4. **autojunk case construction strengthened**: the table's original construction (300 identical lines + 1 modification at the last line) actually also produced `('replace', 299, 300, 299, 300)` under `autojunk=True` (both switches agree, so autojunk is not locked — although the matching seeds were cleared, element-wise extension comparison still restores the match). Changed to 300 lines of highly repetitive input (each line appears 5 times > popular threshold 4) + 1 modification in the middle: measured `autojunk=True` → `('replace', 150, 301, 150, 301)` (boundary error), `autojunk=False` → `('replace', 150, 151, 150, 151)` (correct). The assertion, on top of the table's `len(hunks) == 1`, adds kind and exact boundaries, so removing `autojunk=False` fails immediately.

5. **Case 10 assertion shape**: implementation note 4 specifies that same regions are retained in the output, so "exactly two regions" is realized as `[region.kind for region in regions] == ["local", "same", "remote"]` (two non-same classifications, no conflict, in base order).

6. **Out-of-plan defensive branch**: `hunk_replacement` adds a guard returning `((0,0),(0,0),text)` for an empty target (`line_count == 0`) (the table cases do not cover an empty file; without it `target[-1]` raises IndexError; purely defensive, does not affect any locked behavior).

7. **Assertion superset** (not a semantic deviation): case 1 adds `b_lines == 2`; case 13 locks `text == "\nnew"` per the table's "exact expected values are implementation-defined".

### Leftover

None. Boundary clause honored: `tests/test_architecture.py` not modified (`editor_core` entering the R4 scan surface deferred to plan-c).

### Execution Log · Adjudication Rework (wave-2 handoff, main agent adjudicated)

- **Adjudication**: the L0 semantic gap of deviation 4 is reworked into this module — `hunk_replacement`'s middle branch (`t_end < line_count`) appends a trailing `\n` when text is non-empty (`replace_range` deleting the `(t_start,0)-(t_end,0)` interval swallows the newline after the replaced last line; pure deletion with empty text adds none). EOF branch and empty-target branch semantics unchanged.

- Tests: case 12 expected value updated to `"y1\ny2\n"`; added `test_hunk_replacement_triple_replays_through_replace_range` (constructs a TextBuffer replaying the triple, locking `["one","TWO","three"]` → `["one","two","three"]`).

- Measured: `pytest tests/test_editor_core_diff.py tests/test_diffview.py -q` → 25 passed; `pyright yate/editor_core/diff.py yate/editor_view/diffview.py tests/test_editor_core_diff.py` → 0 errors; architecture tests 22 passed.
