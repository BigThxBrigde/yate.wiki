# yate Code Review — Invalidated Items (review baseline 2026-09-23)

## Invalidated Items

> Record of review items verified to no longer hold; archived only. Review baseline: the code as of 2026-09-23
> (after the layered refactoring L4→L0 was completed).

| Original item | Original location | Reason for invalidation |
|---|---|---|
| `is_relative_to()` requires Python 3.9+ | formerly `app_features/explorer.py:104` | The project now requires Python 3.10+ (`pyproject.toml`), so the compatibility concern no longer exists; the code now lives in `yate/editor_view/explorer.py` |
| Chinese docstrings inconsistent with the English codebase | formerly `app.py:1690` | The layered refactoring removed these along with the documentation's switch to English; no Chinese docstrings can be found in the current `yate/app.py` |
| Unused import `replace` (from dataclasses) | formerly `editor_view/panes.py:11` | The import no longer exists; `replace_node`, which panes.py now imports from `pane_types`, has an actual call at [panes.py:235](../../yate/editor_view/panes.py) (originally a false positive) |
