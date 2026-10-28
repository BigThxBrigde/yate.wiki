# perf-audit-fixes-highlighting-plan-j (Member D1: P2, depends on plan-d's P2-API)

Overview: [overview.md](overview.md). Evidence source: [review record](../../reviews/2026-10-26-perf-audit.md) §Major P2.

## 1. Goal

**P2 (major)**: Synchronous re-tokenization on the render path — after each edit advances `content_version`,

`_rebuild_tokens_on_edit` (editor_view/highlighting.py:254-312) performs a diff over all

lines on the render path (line 257 set comprehension does a full-line scan `snapshot[i] != lines[i]`), and

rebuilds `rebuilt`/`states` wholesale (from line 273), plus a full `tuple(lines)` snapshot

copy (line 310). The line-level O(1) reuse (281-294) only saves tokenization, not the diff

or the copy. A 100k-line file costs tens of milliseconds per keystroke (main loop).

Prerequisite: plan-d (Wave b's B1) has landed the `TextBuffer.take_dirty_range()` contract

(overview §3 B1 line; includes range maintenance for all content-change paths).

## 2. Exclusive Files (only these may be changed; anything outside the list must be halted and reported)

Product code:

- `yate/editor_view/highlighting.py`

Related tests (may modify / add cases):

- `tests/test_highlighting.py`, `tests/test_highlight.py`,

  `tests/test_syntax_engine.py`, `tests/test_app_render.py`

## 3. Implementation Notes

1. At the start of `_rebuild_tokens_on_edit`, call `buf.take_dirty_range()`:

   - None (no range recorded, e.g. out-of-band version bump): keep the existing

     "early exit on no change" logic (semantics of lines 259-266 preserved);

   - Range `(lo, hi)` present: restrict the diff to that range (lines outside the

     range are treated as unchanged and their tokens/states are reused directly —

     the only difference from the current full-line diff at line 257 is skipping

     comparisons outside the range; results are equivalent; reuse of out-of-range

     lines via `rebuilt = list(tokens[:first])` is naturally covered);

2. The lower bound of `first = min(changed)` is constrained by `lo` (lines before

   the range are necessarily unchanged);

   `changed.update(range(common, cur_count))` (the line-count growth portion) is kept;

3. Full snapshot (line 310 `tuple(lines)`): switch to a range snapshot — only record

   the "line-content fingerprint outside the range is infeasible" (lines shift as a

   whole); use a lightweight approach instead: the snapshot still stores the full-line

   list reference `list(lines)` (reference copy O(N) but no element copy — `tuple(lines)`

   itself is a reference copy, which is unavoidable), **what is eliminated is the

   full-line per-row comparison at line 257 and the full-list rebuild at line 273**;

   if measurement shows the reference copy can also be avoided (e.g. switch to a

   versioned scheme storing `(version, dirty_range, out-of-range reuse)`), keep it

   simple per implementation as long as behavior is unchanged;

4. After the background worker's full recompute replaces the cache, reset the range

   state on the sync path (aligned with the existing `_hl_version` invalidation

   mechanism);

5. Merging multiple edits into a range is maintained on the buffer side (plan-d

   contract); this file only consumes it.

## 4. Acceptance Commands (within worktree)

```powershell

Set-Location d:\Programming\yate-perf-audit

.\.venv\Scripts\python.exe -m pyright yate/

.\.venv\Scripts\python.exe -m pytest tests/test_highlighting.py tests/test_highlight.py tests/test_syntax_engine.py tests/test_app_render.py -q

```

Add cases: after a single-line edit, the sync-tokenization result matches the full-diff

path (assertion by comparison); after line insertion/deletion (out-of-range lines shift),

token reuse is correct; after undo (buffer range comes from _restore), re-tokenization

is correct.

## 5. Report Format

Change list → command and result summary → deviations and unresolved items.

## 6. Risk and Rollback

Range diff interacting with the debounced worker cache (worker replaces cache, range

state goes stale) — reset point aligned with the existing version mechanism, covered by

test guardrails. Rollback: this member's output is committed separately and can be

reverted independently; if plan-d's `take_dirty_range` was not landed per contract, this

member halts and reports to the lead agent (must not modify buffer.py on its own).
