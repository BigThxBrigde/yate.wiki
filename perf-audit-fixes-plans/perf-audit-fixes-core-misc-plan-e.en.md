# perf-audit-fixes-core-misc-plan-e (Member B2: P12 + P18 + P16)

Overview: [overview.md](overview.md). Evidence source: [review record](../../reviews/2026-10-26-perf-audit.md) §Minor P12/P18/P16.

## I. Goals

1. **P12 (minor)**: `Search.replace_current` (search.py:129-131) — after a single-line replace, `self.update(self.query, buffer)` rescans the entire document.

2. **P18 (minor)**: Word movement (words.py:15-49) — the scan loop calls `_WORD_CHARS.match(ch)` once per character, giving a linear slope an order of magnitude steeper than whole-segment matching.

3. **P16 (minor)**: `ChunkedBinaryFile.read` (chunked.py:318-329) iterates the entire `_dirty` dict for each block read; `apply_edit` (332-340) only grows the dict without clearing it → O(edit count²).

## II. Exclusive Files (only these may be changed; stop and report anything outside this list)

Product code:

- `yate/editor_core/search.py`

- `yate/editor_core/words.py`

- `yate/editor_core/chunked.py`

Related tests (may modify / may add cases):

- `tests/test_project_search.py`, `tests/test_chunked.py`,

  `tests/test_hex_view.py`, `tests/test_app_find.py`,

  `tests/test_app_find_replace.py`

## III. Implementation Notes

### P12 (search.py)

1. After `replace_current` performs the replacement, no longer call `self.update(...)` to rescan everything.

2. Instead: rescan only that line (rebuild the line's matches via `pattern.finditer` on the line); subsequent matches in the same row are shifted by the column delta `len(replacement) - (match.end - match.start)`; later rows are unchanged.

3. Preserve the semantics of `index` (active match index): the match ordinal after the replacement point is adjusted accordingly, per the existing behavior-based tests (after replacement it usually still points to the "next" match — aligning with current behavior).

### P18 (words.py)

1. Change the scan loops in `next_word_start` / `prev_word_start` / `word_end`, etc. to whole-segment greedy matching: `m = _WORD_CHARS.match(line, i)` consumes an entire word segment at once (or use `_WORD_RE.findall` with position advancement), reducing the per-character regex call to one call per word.

2. Zero semantic change: word boundary results must be exactly identical to the per-character version (underlying tests + vim word-movement behavior test guardrails).

3. Non-word character segments are handled the same way (if currently driven by non-word matching, also make it whole-segment).

### P16 (chunked.py)

1. Change `_dirty: dict[int, int]` (offset → byte) to block-bucketed: `dict[int, dict[int, int]]` (block_index → {offset: byte}).

2. `read` path: only check the bucket for the current block index (no bucket means the whole block is clean).

3. `apply_edit` writes to the corresponding block bucket; after save (flush/write-through) succeeds, clear the corresponding bucket per the existing clearing semantics (confirm the existing save path's clearing point for `_dirty`, keeping behavior aligned).

4. Zero change to external behavior (read bytes include dirty overlays, saved data persists to disk).

## IV. Acceptance Commands (within worktree)

```powershell

Set-Location d:\Programming\yate-perf-audit

.\.venv\Scripts\python.exe -m pyright yate/

.\.venv\Scripts\python.exe -m pytest tests/test_project_search.py tests/test_chunked.py tests/test_hex_view.py tests/test_app_find.py tests/test_app_find_replace.py -q

```

Additional cases: P12 — match sequence and active index semantics across consecutive `replace_current`; P16 — multi-block dirty byte reads and clearing after save; P18 — word-movement results identical to the per-character version (comparison assertions may be added).

## V. Report Format

Change list → command and result summary → deviations and unresolved items.

## VI. Risks and Rollback

P12/P16 are both index/cache refactors with sufficient behavior guardrails (5 test files); P18's semantic consistency relies on comparison tests. Rollback: this member's deliverables are committed separately and can be reverted independently.
