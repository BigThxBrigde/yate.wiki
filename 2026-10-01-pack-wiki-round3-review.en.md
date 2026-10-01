# Gitee PR #39 Third-Round AI Review Record (wiki generator + translate module) — 2026-10-01

> Source: Gitee PR #39 comment `note_51421951` (conversation_191280605),

> Initiated by the AI teammate (pull_review_bot) at 2026-10-01 08:02 and completed at 08:07.

> Review targets: `tools/pack/wiki.py`, `tools/translate/` (cli/runner),

> `tools/pack/cli.py` registration, unit/integration tests, plan docs and README updates

> (i.e., all changes in the `689ce9e..63e87d3` range of this branch).

## I. Four-Dimension Conclusion

| Review Rule | Conclusion |
|---|---|
| Functionality and logic | ✅ Pass |
| Security | ✅ Pass |
| Performance | ✅ Pass |
| Maintainability | ⚠️ Needs optimization |

**Overall conclusion**: ⚠️ No blocking issues; 1 improvement suggestion found, can be merged after optimization. Risk level low.

**Risk and impact (summary from the original review)**: The overall logic is rigorous and error handling is sufficient, with only a minimal crash risk in the extreme case of concurrent modification of source files; there are explicit declarations and isolation measures for both untrusted document injection and shell execution risks; short-circuit reads and a single pass for cleaning up orphan files make it efficient.

## II. Improvement Item (the only one, 🔧 to be fixed)

### TOCTOU (Time-of-check to time-of-use) race in `_collect_bilingual`

- **Location**: `tools/pack/wiki.py` (`_collect_bilingual` collection phase + `run()` write branch)

- **Problem**: The collection phase checks `en_src.exists()` and assigns `page.en_source`;

  later, when `run()` processes that page, it directly calls `page.en_source.read_bytes()`. If

  the en source file is deleted/moved between the two steps, an uncaught `FileNotFoundError`

  is raised and the entire generation flow crashes.

- **Suggested fix from the review**: Catch `OSError` when reading `en_source` and degrade to

  the missing-page path (falling into the translation path) instead of crashing:

```python

if page.en_source is not None:

    try:

        en_path.write_bytes(page.en_source.read_bytes())

    except OSError:

        # Fall through to translation path instead of crashing

        pass

    else:

        manifest.pop(page.zh_target, None)

        kept += 1

        continue

```

- **Trigger condition**: Only the extreme scenario of "the bilingual en source being

  concurrently deleted/moved between collection and write"; the review classifies it as a

  maintainability improvement rather than a defect.

- **Test requirement**: Cover the "delete en source after collection" scenario (construct a

  bilingual pair → delete the en source after collection → `run()` does not crash and the

  page follows the missing path into translation).

## III. Handling Status

- 🔧 **To be fixed** (Low / maintainability): The fix is clear and the change is small

  (try/except + 1 regression test case), pending user confirmation before implementation.

- Record trail: This file is the sole registry (it was originally mis-registered in

  `.trae/documents/translate-cmd-tool-plan.md` §XI, and was reverted and moved to this

  directory as requested by the user, see `3b4b889` revert).
