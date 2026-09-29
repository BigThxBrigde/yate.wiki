# SP7 — Toolchain (S22 + S23 + S25 + S27)

> Source: [P1 batch five (S22/S27)](../code-review-fix-suggestions-plan-b.md),
> [batch four (S23)](../code-review-fix-suggestions-plan-b.md), [batch two (S25)](../code-review-fix-suggestions-plan-b.md).
> Touches only `tools/` and `tests/`, no product source authorization needed; can be dispatched directly to subagents.
> For the unified gate, see [README §5](overview.md).

## Items

| Item | Evidence anchor | Content | Size |
|---|---|---|---|
| S22 | [changelog/cli.py:92](../../../../tools/changelog/cli.py) | `generate()` uses `date.today()`, output is not reproducible | S |
| S23 | tests/test_changelog_tool.py | `--limit` has no tests | S |
| S25 | [segments.py:102, :122](../../../../tools/changelog/segments.py) | `position` has two meanings in one name (segment index vs commit position) | S |
| S27 | [release/cli.py:63-75](../../../../tools/release/cli.py) | `files_dirty` parsing of porcelain output is crude for paths with spaces/quotes | M |

## Exclusive file list (only these may be changed)

- `tools/changelog/cli.py`
- `tools/changelog/segments.py`
- `tools/release/cli.py`
- `tests/test_changelog_tool.py`, `tests/test_release_tool.py` (new test cases)

## Implementation steps

1. **Step 0 review**: confirm the four anchors one by one (focus on S27: whether the current parsing is still
   `line[3:].strip().strip('"')`; note that release/cli.py already contains the C6 fix
   `_default_branch` / `--branch`, which must not be regressed).
2. **S22**: `generate(..., date: Optional[str] = None)`; CLI adds `--date YYYY-MM-DD`;
   when not given, keep `today()`. Acceptance: pass `--date` and assert the output section header date; without it, fall back to today.
3. **S23**: add two cases to `tests/test_changelog_tool.py` — `--limit 1` outputs only the latest 1 entry;
   for `--limit 0` / negative values, solidify the actual behavior as an assertion (error or empty output; base it on real testing and note it).
4. **S25**: rename the loop variable to `seg_index` (segments.py:102-110); keep the `position` at :122;
   pure rename with zero behavior change.
5. **S27**: change `files_dirty` to parse `git status --porcelain -z` (NUL-separated, no quote ambiguity);
   return signature unchanged. Acceptance: create dirty files with spaces / quotes in file names in a temporary repo, and assert the returned paths are exact
   (put the case in `tests/test_release_tool.py`, following the existing real temporary git repo + skip pattern).
6. **Subagent gate**:
   ```Shell
   .venv\Scripts\python.exe -m pyright tools/changelog/cli.py tools/changelog/segments.py tools/release/cli.py tests/test_changelog_tool.py tests/test_release_tool.py
   .venv\Scripts\python.exe -m pytest tests/test_changelog_tool.py tests/test_release_tool.py -q
   ```

## Notes

- `tools/release/cli.py` and `tools/changelog/cli.py` just received the P0 C6/C7 fixes:
  changes must be layered on top of them; before starting, read the current files to confirm the P0 artifacts are in place.
- S27 has no conflict with C6's `--branch`, but changes to the same file are recommended to be completed within a single commit for easy rollback.
