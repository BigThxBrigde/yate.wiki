# 2026-10-16 find-replace (PR Pre-review and Fix Loop)

- Scope: branch `feat/find-replace-complete`, `c326922..HEAD` (6 feature commits),

  corresponding to Gitee issue IKL7AT. Mode: pr-review `review`.

- Conclusion: **REQUEST_CHANGES** (2 MAJOR, no BLOCKER).

- Fix plan: [`.trae/documents/find-replace-complete-review-fixes-plan.md`](../documents/find-replace-complete-review-fixes-plan.md)

  (2 MAJOR fixed; final state in the second-round re-review at the end of the document).

## Hard Gate Actual Results (all green)

| Gate | Result | Exit Code |

|---|---|---|

| `python -m pyright yate/ tests/ tools/` | 0 errors, 0 warnings | 0 |

| `python -m pytest tests/ -q` | all green (8 existing skips) | 0 |

| `python -m pytest tests/test_architecture.py -q` | 31 passed | 0 |

## Architecture Boundary Check (no violations)

R2 no new Protocol; R3 `find_replace.py` depends only on editor_core/textual/theme;

R6 no TYPE_CHECKING/Any; R9 new screen self-contains DEFAULT_CSS (does not touch shell app.tcss);

R10 only consume keys then stop+prevent_default; R11 `UI_FROZEN_FILES` already registered

`yate.editor_view.find_replace`; R12 all logging via tracing lazy %;

R13 theme self-contained via `theme.attach`. No names like `*Feature/*Host/*Ops/*Delegate/*Controller`.

## Findings

### [MAJOR] yate/editor_view/find_replace.py:453-459 — disk replacement path corrupts line-ending and separator fidelity

Problem: `_replace_on_disk` splits lines with `text.splitlines(keepends=False)`,

joins with `"\n".join`, then `write_text` (without passing `newline`). Three consequences:

1. `splitlines` treats `\r`, `\v`, `\f`, `\x1c`-`\x1e`, `\x85`, `\u2028`,

   `\u2029` all as line boundaries — these bytes that legitimately exist in a file (e.g. `\u2028`) would be

   split and re-joined with `\n`, **content outside the replacement region is also rewritten**;

2. `write_text` defaults to `newline=None`, translating every `\n` to `os.linesep`:

   on Windows an LF file is silently changed to CRLF, on POSIX a CRLF file is changed to LF

   (the editor's own `Document.save` writes back using the EOL recorded at open time, inconsistent with this);

3. line semantics diverge from `TextBuffer` (which splits only on `\n`), so the same replacement behaves

   differently on the "open buffer" vs. "disk file" paths.

Fix direction: use `text.split("\n")` instead (same semantics as buffer, inverse of `join("\n")`,

byte-level round-trip), and use `write_bytes` to persist, bypassing newline translation.

### [MAJOR] yate/editor_view/find_replace.py:457-462 — direct write_text is non-atomic persistence

Problem: the repo's own durability standard is in `yate/editor_core/document.py:190-259`

(`Document.save` docstring states "a mid-write crash / full disk must not corrupt the original file",

implemented as sibling temp file + `os.replace` + permission-bit inheritance). Project replace bypasses

this standard for writing unopened files, so a crash could truncate the user's file.

Fix direction: align with `Document.save`'s temp-file + `os.replace` atomic write

(including `shutil.copystat` permission inheritance; timestamp taken fresh per save convention).

### [MINOR] yate/editor_view/find_replace.py:240-258 — hit file re-read from disk (deferred)

`_scan` re-reads each hit file once more (to fetch snippets) after `search_files` has already read it once.

Scale is bounded by `max_matches=2000`, acceptable; later could let `search_files` also

return the hit line text. Registered as follow-up, not fixed in this round.

### [MINOR] yate/editor_view/find_replace.py:379-381 — empty replacement string blocked by guard (deferred)

The guard `find == "" or replacement == ""` makes the legitimate use case of "delete all matches" (empty replacement)

unreachable. Plan plan-c §4.2.12 explicitly prescribes this guard (an approved

decision); follow the plan; register as follow-up issue candidate, not fixed in this round.

## Strengths

- Confirmed loop-termination proof is written into the docstring and anchored at both engine-level and pilot-level;

- `replace_lines` and `SearchEngine.replace_all` have golden-aligned per-match sub semantics

  (D4b risk closed cleanly);

- reveal timing (async open worker covers cursor) has dedicated use-case evidence;

- gates genuinely run; architecture guards cover new files with zero exemptions.

## Second-round Re-review (fix diff `2f2c652` + `3d2f2f6`)

- Scope: `_replace_on_disk` fidelity/atomicity refactor + 2 regression cases + review doc.

- Gates: pyright 0 errors; `pytest tests/ -q` exit code 0; architecture 31 passed.

- New issue found and fixed on the spot: `mkstemp` was outside the try block; if the target file disappeared

  between search and replace, a `FileNotFoundError` would abort the entire batch replace, violating the docstring's skip contract

  (`3d2f2f6` changes it to stage inside the guard + skip the file and continue).

- Re-verified items: `split("\n")`/`join("\n")` bijection (CRLF/LF/CR byte-level round-trip,

  anchored by test cases); atomic write aligned with `Document.save` (permission-bit inheritance, fresh timestamp,

  `os.replace` same-volume atomic swap, temp file cleaned on failure path); no architecture violations.

- Conclusion: **no remaining issues**; 2 MINOR remain deferred (follow-up, do not block merge).

## Third-round Re-review (code-review-expert, full-branch diff, 2026-10-16)

- Scope: `4380528...HEAD` (30 files, +3462/-20, 12 commits). Skill:

  python-code-review + TRAE-code-review combined dual checklist.

- Gates actually run all green (pyright 0 / pytest 0 / architecture 31).

- Conclusion: **REQUEST_CHANGES** — 3 MAJOR + 4 MINOR:

  - M1 `reveal_match` line out of bounds: `buf.lines[row]` evaluated before `set_cursor` clamp,

    crash on enter after buffer-deleted unsaved lines (see [editor.py](../../yate/editor.py));

  - M2 search/snippet side `splitlines()` inconsistent with TextBuffer/replace side `split("\n")`

    line view: reveal mis-aligned lines, CRLF `$` anchor search hits / replace misses contradiction;

  - M3 result panel no scroll-follow: 1fr Static produces no virtual overflow, after hits exceed one screen

    the `>` cursor is invisible (probe confirms virtual_size always equals container height);

  - m1 cross-match-boundary assertion count inflated (consistent with `replace_all` existing tradeoff, disclosure only);

    m2 walk 5000-file cap silently truncates; m3 replace worker re-reads live input vs.

    disk path snapshot drift; m4 `_replace_scope_all` O(n²) dedup.

- Fix: `d3c7c94` (F3-F9, see

  [find-replace-complete-review-fixes-plan.md](../documents/find-replace-complete-review-fixes-plan.md)

  §5) — unified line view `split("\n")` + snippet `rstrip("\r")`, reveal clamps line first,

  `VerticalScroll` container hosts auto-height result panel and scrolls to follow cursor, worker

  takes engine snapshot instead, `dict.fromkeys` dedup, truncation hint, docstring disclosure;

  added 6 tests (engine 2 + pilot 4).

- Gate re-test: pyright 0 errors; `pytest tests/ -q` exit code 0; architecture 31 passed.

## Fourth-round Re-review (pr-review skill, full branch, 2026-10-16)

- Scope: `4380528...HEAD` (31 files, 13 commits, baseline master).

- Gates actually run all green (pyright 0 / pytest 0 / architecture 31).

- Six dimensions (functional/security/performance/maintainability/architecture/gates) checked item by item: **zero findings**;

  fixed items and the two follow-ups are not restated per the false-positive rule.

- Conclusion: **APPROVE** — no BLOCKER/MAJOR/MINOR remaining,

  the "register → plan → fix → re-review until no issues" loop is achieved; merge decided by human.

## Remaining follow-up fixes (2026-10-16 second batch)

- Input: two MINOR follow-ups registered in the first round; plan in

  [find-replace-complete-review-fixes-plan.md](../documents/find-replace-complete-review-fixes-plan.md)

  §6 (including alternatives and vetoes, risk rollback).

- Hit file re-read from disk: `FileMatch` incrementally carries `hit_lines` (row →

  `split("\n")` view raw line text, zero-break default factory), `_scan` removes the

  second `read_bytes`; L2 redundant `_snippets` dict removed, snippet rendering reads directly from

  `hit_lines` (display side `rstrip("\r")`).

- Empty replacement guard: remove the `replacement == ""` block — plan-c §4.2.12 decision

  overturned (`replace_lines` / `replace_all` both natively support empty-replacement deletion in practice,

  tests and manual were not anchored to the old guard), "delete all matches" reachable; guard keeps only find

  non-empty, message changed to "find field must be filled".

- Added 3 tests (engine 2 + pilot 1); four manual verification items not in this round

  (cannot run in headless environment).

- Gate re-test: pyright 0 errors; `pytest tests/ -q` exit code 0;

  architecture 31 passed.

- Conclusion: two follow-ups closed, review loop has no remaining issues.
