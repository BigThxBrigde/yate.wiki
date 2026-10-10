# closure-sweep-style-plan-a (Task 2: python-coding-style compliance review)


Source: User instruction "Review compliance with .trae/rules/python-coding-style.md".

Forensic baseline: 2026-10-09 master `25e17d3`, measured in worktree.


## I. Audit Conclusion (Measured Evidence)


| Check Item | Rule Clause | Measured Result | Conclusion |
|---|---|---|---|
| pyright strict zero diagnostics | §4.2 | `python -m pyright yate/ tests/ tools/` → `0 errors, 0 warnings, 0 informations` (exit 0) | ✅ |
| `from __future__ import annotations` | §4.1 | Enforced repo-wide, pyright + architecture guard in place | ✅ |
| `TYPE_CHECKING` | §4.3 / R6 | 0 occurrences repo-wide (mentioned only in architecture test docstring) | ✅ |
| `Optional[` / `Union[` | §3.2 | 0 occurrences repo-wide | ✅ |
| Bare `except:` | §4.5 | 0 occurrences | ✅ |
| Lazy log `%` placeholders | §4.6 | Guard case `test_log_calls_use_lazy_percent_formatting` in place and passing | ✅ |
| `print()` debugging | §4.6 | Only CLI output paths (`cli.py` / `diagnostics.py` / `logs.py:104` stderr / tools CLI), not for debugging | ✅ |
| `# type: ignore` / `# pyright: ignore` | §4.2 (prohibited; exceptions require a stated reason) | **15 occurrences** (see §II) | ⚠️ Some lack reason comments |


## II. Sole Remediation Item: Completing ignore Comment Reasons (§4.2 requires "accompany with a comment stating the reason")


Measured inventory (full-repo search; listing only those lacking reasons):


1. `yate/editor_view/themes.py:483,485,490,511` —— `# pyright: ignore[reportUnnecessaryIsInstance]`:

   Runtime validation of dynamic data in external theme files; type narrowing cannot be expressed statically. Add one line of reason comment.

2. `yate/editor_syntax/engine.py:83` —— `# type: ignore[no-any-return]`: optional dependency

   Dynamic import return value from py-tree-sitter. Add reason comment.

3. `tools/smoke_test/harness.py:56` —— `# pyright: ignore[reportPrivateUsage]`:

   Reusing Textual's private `_wait` to implement deterministic waits. Add reason comment.

4. `yate/editor_term/pty_proc.py:228-232,430,577` —— POSIX-module platform-restricted imports and

   ctypes `attr-defined`: `import-not-found` / `attr-defined` semantics are self-evident, but still add a short phrase comment to unify wording.

5. `tests/test_app_manual.py:138,167`, `tests/test_theme_palettes.py:343,358`,

   `tests/test_workspace_filter.py:57`, `tests/test_pty_proc.py:83` —— negative test cases /

   ctypes stub `arg-type` / `attr-defined`: add short phrase comments.


All changes are comment lines only; no executable statements are altered; pyright / pytest behavior is unchanged.


## III. Implementation Steps


- Input: §II inventory.

- Files to change: the 9 files listed above.

- Output: each ignore site accompanied by a short reason comment (`# <reason>`, on the same line as or above the ignore comment).

- Acceptance commands:

  ```powershell

  .venv\Scripts\python.exe -m pyright yate/ tests/ tools/

  .venv\Scripts\python.exe -m pytest tests/ -q -x -k "theme or pty or smoke or engine"

  ```


## IV. Alternatives and Rejections


| Alternative | Rejection Reason |
|---|---|
| Delete all ignores and rewrite types | Platform-restricted imports / dynamic data validation have no alternative form under pyright strict; would introduce broader `Any` |
| Use §4.2 "extremely rare scenarios" batch-exemption registration as policy | Conflicts with the "zero ignore" red line; per-site reason comments are the form required by the rule text |


## V. Risk and Rollback


Zero behavioral risk (comment-only). Rollback: revert a single commit.


## VI. Execution Result Backfill (2026-10-09)


Re-review evidence (context-aware grep of all 14 occurrences): **all ignore comments now have reason comments attached**

(themes.py block comment / pty_proc.py:227, :429, :576 / harness.py:55 /

engine.py:82 / inline comments in each test file) —— the §II inventory was a false positive from the initial scan without context;

this round made zero code changes; compliance conclusion upgraded from ⚠️ to ✅; pyright repo-wide (including pack/) shows 0 diagnostics.
