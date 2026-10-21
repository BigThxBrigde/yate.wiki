# SP7 — Toolchain (S22 + S23 + S25 + S27)

> **Implementation Status**: ✅ Implemented — full verification on 2026-10-05: documentation statements are consistent with code artifacts.

> ](../code-review-fix-plans/code-review-fix-suggestions-plan-b.md)、](../code-review-fix-plans/code-review-fix-suggestions-plan-b.md).

> Only involves `tools/` and `tests/`, no product source authorization needed, can be directly dispatched to subagents.

> See [README §5](overview.md) for unified gate.

## Items

| Item | Evidence Anchor | Content | Scale |
|---|---|---|---|
| S22 | [changelog/cli.py:92](../../../tools/changelog/cli.py) | `generate()` uses `date.today()`, output is not reproducible | S |
| S23 | tests/test_changelog_tool.py | `--limit` has no tests | S |
| S25 | [segments.py:102、:122](../../../tools/changelog/segments.py) | `position` has two meanings (segment index vs commit position) | S |
| S27 | [release/cli.py:63-75](../../../tools/release/cli.py) | `files_dirty` has rough porcelain parsing for paths with spaces/quotes | M |

## Exclusive File List (only these may be modified)

- `tools/changelog/cli.py`

- `tools/changelog/segments.py`

- `tools/release/cli.py`

- `tests/test_changelog_tool.py`、`tests/test_release_tool.py` (new cases)

## Implementation Steps

1. **Step 0 Review**: Confirm each of the four anchors one by one (focus on S27: whether the current parsing is still

   `line[3:].strip().strip('"')`; note that release/cli.py already includes the C6 fix

   `_default_branch` / `--branch`, must not be reverted).

2. **S22**: `generate(..., date: Optional[str] = None)`; add `--date YYYY-MM-DD` to CLI;

   keep `today()` when not provided. Acceptance: passing `--date` asserts the output segment header date; omitting falls back to today.

3. **S23**: Add two cases to `tests/test_changelog_tool.py` — `--limit 1` outputs only the latest 1 entry;

   `--limit 0` / negative is asserted per implementation (error or empty output, based on actual test results and noted).

4. **S25**: Rename loop variable to `seg_index` (segments.py:102-110), keep `position` at :122;

   pure rename with zero behavioral change.

5. **S27**: Change `files_dirty` to parse `git status --porcelain -z` (NUL-separated, no quote ambiguity);

   return signature unchanged. Acceptance: create a dirty file with spaces / quoted filename in a temp repo, assert the exact path is returned

   (case goes in `tests/test_release_tool.py`, reusing the existing real temp git repo + skip mode).

6. **Subagent Gate**:

   ```Shell

   .venv\Scripts\python.exe -m pyright tools/changelog/cli.py tools/changelog/segments.py tools/release/cli.py tests/test_changelog_tool.py tests/test_release_tool.py

   .venv\Scripts\python.exe -m pytest tests/test_changelog_tool.py tests/test_release_tool.py -q




```



## Notes

- `tools/release/cli.py` and `tools/changelog/cli.py` have just completed P0 C6/C7 fixes:

  changes must be layered on top of them; read the current files first before starting to confirm the P0 artifacts are in place.

- S27 has no conflict with C6's `--branch`, but changes to the same file are recommended to be completed in a single commit for easy rollback.
