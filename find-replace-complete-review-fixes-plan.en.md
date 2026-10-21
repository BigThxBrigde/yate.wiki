# find-replace-complete-review-fixes-plan

> Source record: [`.trae/reviews/2026-10-16-find-replace.md`](../reviews/2026-10-16-find-replace.md)

> (First-round PR pre-review, 2 MAJOR; third-round code-review-expert, 3 MAJOR + 4 MINOR).

> Fix scope: on-disk replacement path and regression tests (§2–§4); line-view consistency / reveal clamping /

> scroll-follow, etc. (§5); two leftover follow-ups (§6).

## 1. Goals and Non-Goals

### Goals

1. `_replace_on_disk` line fidelity: split only on `\n` (same semantics as `TextBuffer` /

   `SearchEngine`), byte-level round-trip (CRLF / LF / CR files unchanged byte-for-byte except near replacement hits),

   legal separators such as `\u2028` are no longer rewritten.

2. Atomic write: align with `Document.save`'s temp-file + `os.replace` +

   `copystat` convention, so a mid-write crash does not corrupt the original file.

### Non-Goals

- Two MINOR items (second disk read of hit files, empty-replacement guard) deferred and registered as follow-ups;

- Do not change the in-memory replacement path for open buffers (`_replace_open` behavior is correct).

## 2. Alternatives and Rejection Rationale

| # | Topic | Chosen | Rejected |
|---|---|---|---|
| F1 | Line-fidelity implementation | `text.split("\n")` + `"\n".join(...).encode()` + `write_bytes` semantics (binary write via temp file) | `splitlines` + `write_text(newline="")`: `splitlines` itself discards separator info (`\u2028` still split into lines), the splitting operator must be changed; `newline=""` only fixes translation, not splitting |
| F2 | Atomic-write implementation | Reproduce `Document.save` shape in place (`tempfile.mkstemp(dir=parent)` + `os.fdopen` + `copystat` + `os.replace`) | Extract a shared helper reusing `Document.save`: `save` semantics are bound to buffer/EOL/encoding, forcing it in would change the L0 public surface; file count is bounded by result set, repeating ~15 lines is acceptable (avoid premature abstraction) |

## 3. Step-by-Step Implementation

### Step 1: Modify `yate/editor_view/find_replace.py` `_replace_on_disk`

Input: review record MAJOR-1 / MAJOR-2.

Changes: split with `text.split("\n")`; the `new_lines is lines` no-write contract is unchanged;

`"\n".join(new_lines).encode("utf-8")` → `mkstemp(dir=path.parent,

prefix=path.name + ".yate-tmp-")` → `os.fdopen(fd, "wb")` write →

`shutil.copystat(path, tmp)` → `os.replace(tmp, path)`; in the OSError branch

`tmp.unlink(missing_ok=True)` + `log.warning`; add `os` / `shutil` /

`tempfile` imports.

Output: byte-level fidelity + atomic write.

Acceptance: Step 3 all green.

### Step 2: Regression cases (append 2 in `tests/test_app_find_replace.py`)

- `test_replace_on_disk_preserves_crlf_and_unicode_separators`:

  CRLF file + a line containing `\u2028`; replace needle with `a`; assert that disk bytes are identical to the original file except near the hit

  (`\r\n` fully preserved, `\u2028` as-is, replacement applied).

- `test_replace_on_disk_atomic_no_temp_left`: after replacement, no

  `*.yate-tmp-*` leftover in the target directory (success path `os.replace` consumes the temp file).

### Step 3: Acceptance commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_app_find_replace.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

All exit code 0.

## 4. Risks and Rollback

- After `split("\n")`, lines contain `\r` inline; `search_lines` column coordinates for `\r`-containing lines

  are inconsistent with the search phase (`splitlines`) — affects only display snippets (snippets still take lines via `splitlines`), replacement is unaffected (replace phase searches anew); case 1 anchors this.

- Rollback: single-commit revert (changes concentrated in `_replace_on_disk` + 2 tests).

## 5. Second-Round Fixes (code-review-expert round, 2026-10-16)

Input: three-round review record (code-review-expert: 3 MAJOR + 4 MINOR).

Non-goals: the two existing follow-ups (second disk read of hit files, empty-replacement guard) remain deferred;

do not change the backreference semantics of `SearchEngine.replace_all` (m1 only adds disclosure).

| # | Finding | Fix | File |
|---|---|---|---|
| F3 | M1 `reveal_match` line out-of-bounds: `buf.lines[row]` evaluated before `set_cursor` clamping; crash on enter after deleting lines in an unsaved buffer | Clamp before indexing: `row = min(row, len(buf.lines) - 1)` | editor.py |
| F4 | M2 Search-side / snippet-side `splitlines()` inconsistent with TextBuffer/replace-side `split("\n")` line view (reveal wrong line, CRLF `$` regex search/replace contradiction) | `_search_one_file` and snippet construction unified on `split("\n")` (docstring notes TextBuffer semantics); snippet lines only `rstrip("\r")` on display side; 2 engine tests + 1 pilot test aligned | project_search.py, find_replace.py |
| F5 | M3 Result panel has no scroll-follow: after hits exceed one screen the `>` cursor becomes invisible | `#fr-results` add `overflow-y: auto`; record `_cursor_line` (0-based content line number) at render time, then `scroll_to(y=..., animate=False)` after render; pilot test anchors | find_replace.py, find-replace-screen.tcss |
| F6 | m2 `walk` 5000-file cap silently truncates, results may be incomplete without notice | New constant `SCAN_FILE_CAP = 5_000` explicitly passed to `walk_files(limit=...)`; set `_truncated` when `len(paths) >= cap`; dim hint line at end of result panel; monkeypatch walk test | find_replace.py |
| F7 | m3 replace worker re-reads live input and options inside (`_query()` / `self._case`), drifting from the pattern snapshot of the disk path | `_replace_scope` builds the snapshot on the UI thread: engine (options finalized) + find text + replacement all passed to worker, `_replace_open` changed to accept params | find_replace.py |
| F8 | m4 `_replace_scope_all` dedups with `list + in`, O(n²) and on the UI thread | `list(dict.fromkeys(...))` preserves order while deduping | find_replace.py |
| F9 | m1 Assertion across match boundaries (lookaround exceeding the hit segment) inflates the count — consistent with the existing trade-off in `SearchEngine.replace_all` | Add one disclosure sentence to `replace_lines` docstring | project_search.py |

### New Tests

- engine (tests/test_project_search.py): `\u2028` file returns

  row/col under the `\n` view; CRLF file `$` anchor regex matches buffer view (no hit) + literal hit

  row/col correspondence.

- pilot (tests/test_app_find_replace.py): `\u2028` rendered line number `1:`;

  after several downs the `#fr-results` scroll offset > 0; monkeypatch walk with 5001 paths

  shows the truncation hint; open document, delete a line, then enter on a clamped line without crashing.

### Acceptance commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_project_search.py tests/test_app_find_replace.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

All exit code 0.

### Risks and Rollback

- After `split("\n")`, search-side line endings contain `\r`: literal queries are unaffected; `$` anchor regex changes

  from the contradictory state of "search hits / replace misses" to consistently missing on both sides (aligned with buffer semantics,

  the original behavior was the drift); snippet display `rstrip("\r")` is unaffected.

- `_cursor_line` scroll is a new render path; existing result-render tests (grouping/marking/snippets)

  anchor regression.

- Rollback: single-commit revert (changes concentrated in project_search.py / find_replace.py /

  editor.py / tcss + tests).

## 6. Leftover Follow-Up Fixes (2026-10-16, second batch)

Input: two MINOR follow-ups registered at the end of the first-round review record (second disk read of hit files,

empty-replacement string blocked by guard). Four manual verification items are out of scope this round (cannot run in headless environment).

### Goals

1. Eliminate the second disk read of hit files: `search_files` carries the hit line text along,

   `_scan` no longer re-reads files just to build snippets.

2. Make empty replacement reachable: "delete all matches" becomes a legal operation — remove the

   `replacement == ""` guard, keeping only the non-empty find guard (the guard decision in plan-c §4.2.12

   is overturned by the evidence in this section).

### Non-Goals

- Do not change `SearchEngine.replace_all` semantics or the F4-confirmed loop path;

- The bilingual manual has no such guard recorded (verified), so no manual sync item.

### Alternatives and Rejection Rationale

| # | Topic | Chosen | Rejected |
|---|---|---|---|
| F10 | Hit-line text carrying method | `FileMatch` adds `hit_lines: dict[int, str]` (row → raw line text under `split("\n")` view, including `\r` tail; default factory, zero-breakage incremental field) | Standalone function returning a `(matches, lines)` pair: caller must pair by path itself, more fragmented API surface; adding a text field to `LineMatch`: multiple matches on the same line carry the whole line repeatedly, and pollutes the pure-coordinate semantics |
| F11 | L2 snippet storage | Remove the redundant `self._snippets` dict; read `fm.hit_lines` directly at render time | Keep `_snippets` and fill by copying from hit_lines: two copies of state with no benefit |
| F12 | Empty-replacement decision | Remove the `replacement == ""` guard (`replace_lines` / `replace_all` both do `pattern.sub("")` i.e. delete, verified no obstacle); change guard message to "find field must be filled" | Keep disabled with docs added: plan-c set the guard without giving a reason; standard find-and-replace (delete) is universal semantics, disabling it sacrifices legal use cases; tests and manual both fail to anchor the old guard (verified) |

### Step-by-Step Implementation

Step 1: `yate/editor_core/project_search.py`

- `FileMatch` add `hit_lines: dict[int, str] = field(default_factory=dict)`;

- `_search_one_file` returns `(matches, hit_lines)` (after budget truncation

  `{m.row: lines[m.row] for m in matches}`, empty dict if no hits);

- `search_files` records as `FileMatch(path, matches, hit_lines)`;

  note "carried along" in the two docstrings.

Step 2: `yate/editor_view/find_replace.py`

- `_scan`: remove the second `read_bytes`/decode/split block, return

  `(results, truncated)`;

- `_search_worker`: remove the snippets param and `self._snippets` assignment;

- `__init__` / `_clear_results`: remove the `_snippets` attribute;

- `_render_results` / `_append_snippet`: change to pass line text

  `fm.hit_lines.get(m.row, "")`, with `rstrip("\r")` on the display side

  inside `_append_snippet`;

- `_replace_scope`: guard only `find == ""`, message "find field must be

  filled"; empty replacement flows into the existing worker (disk `replace_lines`, buffer

  `replace_all` both delete matches).

Step 3: Tests

- engine (tests/test_project_search.py):

  - `test_search_files_carries_hit_line_texts`: CRLF file asserts

    hit_lines' row keys and raw line text with `\r` tail;

  - `test_replace_lines_empty_replacement_deletes`: empty replacement deletes matches,

    preserves non-hit text.

- pilot (tests/test_app_find_replace.py):

  - `test_empty_replacement_deletes_matches_on_disk`: leave replace input

    empty, press `a`, disk matches are deleted, message "replaced 2".

### Acceptance commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_project_search.py tests/test_app_find_replace.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

All exit code 0.

### Risks and Rollback

- `hit_lines` is an incremental field (default factory), zero breakage to existing construction and tests;

- Snippet render source changed: existing snippet render tests ("needle" in plain, etc.) anchor regression;

- Memory magnitude unchanged: hit_lines deduped by row, total bounded by `max_matches=2000`,

  same profile as the original snippets dict, and avoids repeated disk reads;

- Empty replacement is a new behavior surface: no old guard to anchor (verified), plan-c decision overturned and registered with this plan;

- Rollback: single-commit revert (changes concentrated in project_search.py / find_replace.py +

  3 tests).
