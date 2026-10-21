# plan-a: project_search Engine (wave-1)

> See [overview.md](overview.md) for the master plan. Wave: wave-1 (no dependencies, can run in parallel with plan-b

> — no data dependency between them, files do not overlap).

## I. Input

- Master-plan F1-F4 (SearchEngine semantics), D4/D4b (position and regex semantics decisions);

- [search.py](../../yate/editor_core/search.py) in full (174 lines): `_compile`

  (L41-51) is the only compilation point; the per-match `pattern.sub` semantics of `replace_all`

  (L158).

## II. Exclusive File Change List

| File | Action |
|---|---|
| `yate/editor_core/project_search.py` | New (≤250 lines) |
| `yate/editor_core/search.py` | Modify (`_compile` delegation, approx ±6 lines) |
| `tests/test_project_search.py` | New (test file, not counted in change criteria) |
| `tests/test_editor_core.py` | Append 2 cases (test file) |

Not changed: `yate/editor_core/__init__.py` (§ III.5, `project_search` does not enter the package root,

consumers are only internal to yate).

## III. Specific Modifications

### 3.1 New `yate/editor_core/project_search.py`

Module docstring states: "Project-wide search primitives over plain line

lists. File traversal, decoding and disk-write policy belong to the

caller (L0 pure text algorithms; no Textual, no Workspace import)."

```python

from __future__ import annotations



import re

from collections.abc import Callable, Sequence

from dataclasses import dataclass

from pathlib import Path



from yate.logs import tracing



log = tracing.get_logger(__name__)



#: Called with the number of files scanned so far (worker progress).

type ProgressFn = Callable[[int], None]





@dataclass(frozen=True)

class LineMatch:

    """One hit inside a file: 0-based row plus start/end columns."""



    row: int

    start: int

    end: int





@dataclass(frozen=True)

class FileMatch:

    """All hits in one file, in document order."""



    path: Path

    matches: list[LineMatch]

```

Public functions (all pure functions, § III.6 favors functions over classes):

1. `def compile_query(query: str, *, case_sensitive: bool = False,

   use_regex: bool = False, whole_word: bool = False) ->

   re.Pattern[str] | None` — sink from `SearchEngine._compile` (search.py L41-51)

   **as-is** (empty query → None; non-regex first `re.escape`; whole_word

   wraps `rf"(?:(?<=\W)|^){pattern}(?=\W|$)"`; flags; `re.error` → None).

   docstring notes "single source of compile semantics; SearchEngine

   delegates here".

2. `def search_lines(lines: Sequence[str], pattern: re.Pattern[str]) ->

   list[LineMatch]` — `finditer` collects line by line, skip when `start == end` (aligned with

   the empty-match guard at search.py L63).

3. `def search_files(paths: Sequence[Path], query: str, *,

   case_sensitive: bool = False, use_regex: bool = False,

   whole_word: bool = False, max_file_bytes: int = 2_000_000,

   max_matches: int = 2000, progress: ProgressFn | None = None) ->

   list[FileMatch]`:

   - `compile_query` is None → return `[]`;

   - per file: `read_bytes()` (`OSError` → `log.debug` + skip),

     `len(data) > max_file_bytes` → skip, `data.decode("utf-8")`

     (`UnicodeDecodeError` → skip — binary and differently-encoded files are naturally excluded);

   - `splitlines()` then `search_lines`; stop once accumulated matches reach `max_matches`

     (`log.debug("project search stopped at %d matches", ...)`);

   - `progress(done)` after each file is processed; collect only non-empty `FileMatch`.

4. `def replace_lines(lines: list[str], pattern: re.Pattern[str],

   replacement: str) -> tuple[list[str], int]` — **per-match concatenation algorithm**

   (D4b, aligned in shape with `SearchEngine.replace_all` L151-163):

   - per line, `search_lines` collects non-empty matches; lines with no match are kept as-is;

   - for each match: `pattern.sub(replacement, line[m.start:m.end])`

     (backreference is relative to the single-match text, consistent with replace_all L158);

   - concatenate into new line; return `(new_lines, count)`; **when there is no match at all, return

     `(lines, 0)` — the same object** (caller uses `is` to decide to skip disk write).

### 3.2 Modify `yate/editor_core/search.py`

- Add at top `from yate.editor_core import project_search` (absolute intra-package import,

  § VI #29 forbids relative imports).

- Replace `_compile` (L41-51) entirely with a thin delegation:

```python

def _compile(self, query: str) -> re.Pattern[str] | None:

    return project_search.compile_query(

        query,

        case_sensitive=self.case_sensitive,

        use_regex=self.use_regex,

        whole_word=self.whole_word,

    )

```

The rest (`Match` / `update` / `next` / `current` / `replace_current` /

`replace_all`) is left untouched.

## IV. Output

- The L0 engine is independently testable; `SearchEngine` behavior is unchanged (delegation is equivalent);

- The `search_files` / `replace_lines` API for plan-c is ready.

## V. Test Cases (detailed three elements)

New `tests/test_project_search.py`:

| Case | Precondition | Action | Assertion |
|---|---|---|---|
| `test_compile_query_empty_returns_none` | — | `compile_query("", case_sensitive=False, use_regex=False, whole_word=False)` | returns `None` |
| `test_compile_query_invalid_regex_returns_none` | — | `compile_query("(", use_regex=True, ...)` | `None`, no raise |
| `test_search_lines_finds_all_occurrences` | lines `["foo bar foo"]`, pattern `compile_query("foo")` | `search_lines` | 2 `LineMatch`: `(0,0,3)`, `(0,8,11)` |
| `test_search_lines_whole_word_skips_substring` | lines `["category cat"]`, `whole_word=True` | `search_lines` | only `(0,9,12)` |
| `test_search_lines_case_flag` | lines `["FOO foo"]` | case-insensitive → 2 hits; case-sensitive → 1 hit | — |
| `test_search_lines_skips_empty_matches` | pattern `compile_query("a*", use_regex=True)` | `search_lines(["bab"])` | no zero-length matches (aligned with the L63 guard in update) |
| `test_search_files_skips_binary_and_oversize` | tmp_path: `a.txt` (contains needle), `b.bin` (`b"\x00needle"`), `c.txt` (4 MB all zeros) | `search_files([a,b,c], "needle")` | only the `a.txt` group |
| `test_search_files_unreadable_is_skipped` | tmp_path: one non-existent Path + one normal file | `search_files` | no raise, returns normal-file result |
| `test_search_files_stops_at_max_matches` | 3 files each with 100 needles | `max_matches=150` | accumulated ≤ 150 |
| `test_search_files_reports_progress` | 2 files | `progress` callback | last callback value == 2 |
| `test_replace_lines_replaces_and_counts` | `["foo bar", "x foo"]`, `foo`→`qux` | `replace_lines` | `(["qux bar", "x qux"], 2)` |
| `test_replace_lines_regex_backreference_per_match` | `["a@x b@x"]`, `(\w+)@x`→`\1` | `replace_lines` | `(["a b"], 2)` |
| `test_replace_lines_no_change_returns_same_object` | no matching line set | `replace_lines` | returned object `is` input (basis for skipping disk write) |
| `test_replace_lines_matches_engine_replace_all` | same buffer line set, same query/options | `replace_lines` vs `buffer.lines` after `SearchEngine.update+replace_all` | equal line by line (golden case for semantic alignment) |

Append 2 cases to `tests/test_editor_core.py`:

| Case | Precondition | Action | Assertion |
|---|---|---|---|
| `test_engine_compile_delegates_with_same_options` | `SearchEngine` four option combinations | `engine._compile(q)` vs `project_search.compile_query(q, ...)` | each `==` (prevent sink drift) |
| `test_engine_next_skips_text_inside_replaced_match` | buffer `"foo foo foo"`, update `foo` | `next()` selects 1st → `replace_current(buffer, "foofoo")` → `next()` | selected is the original 3rd (row 0, start ≥ 7), not falling inside the replaced text (master-plan R2 infinite-loop defense; confirm loop termination is guaranteed by plan-b's counting) |

## VI. Acceptance Commands (all green at end of this wave)

```powershell

.venv\Scripts\python.exe -m pytest tests/test_project_search.py tests/test_editor_core.py -q

.venv\Scripts\python.exe -m pyright yate/editor_core/

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

Pass criterion: all three exit codes 0 (architecture guard auto-applies to new files: size / lazy logging / R12 / absolute import).

## VII. Risks and Rollback

- Drift risk: see master-plan R6 (four-option combination equivalence test + golden alignment case as double insurance);

- Rollback: `git revert` a single commit — `project_search.py` is a pure new file, revert has

  zero side effects; `search.py`'s `_compile` is restored to the original 10-line implementation.
