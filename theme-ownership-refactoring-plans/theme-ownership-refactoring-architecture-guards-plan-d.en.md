# Plan D — Architecture Guard: Lock in T1/T2 Governance Results

> **Implementation Status**: ✅ Implemented — 2026-10-05 full verification: document self-description is consistent with code artifacts.

> [Plan C](theme-ownership-refactoring-widget-theme-selfhold-plan-c.md) · Next: [Plan E](theme-ownership-refactoring-gate-docs-plan-e.md)

> Exclusive file: `tests/test_architecture.py`

> Gate: `pytest tests/test_architecture.py -q` → **20 passed** (18 original + 2 this round)

---

## D.1 Background

The anti-regression convention for the layered refactoring (`architecture-boundaries.md` §六): **architecture test failure = blocks merge, must not be bypassed with exemption comments**. The T1/T2 governance is a "deletion-type" change — deletions are most afraid of regressions (someone re-adds the patch, or rewrites `styles.*` directly back), so it must be solidified with guards.

## D.2 Deliverables (2 new guards)

### `test_no_class_level_scrollbar_renderer_patch` (locks T1)

- Scans all source in `_yate_files()`, fails on regex match `(?m)^\s*ScrollBar\.renderer\s*=`.
- Error message points to: `use editor_view.scrollbars.apply_slim_scrollbars(widget)`.
- **Does not false-positive on instance attribute assignment**: regex anchors to line start (`^\s*`), so assignment with a receiver like `widget.vertical_scrollbar.renderer = ...` naturally does not match.

### `test_editor_does_not_paint_widget_styles` (locks T2)

- Asserts against `yate/editor.py` source that all 4 forbidden fragments are absent:
  `def apply_theme`, `def update_sidebar_head`, `.styles.background =`, `.styles.scrollbar_`.
- Error message: `widgets paint themselves`.
- **Does not false-positive on layout properties**: only forbids the two categories of background/scrollbar coloring; `Editor`'s own layout responsibilities (terminal dock height, etc.) are unaffected.

## D.3 Design Notes

1. **Text-level assertions are sufficient**: Both guards target the prohibition that "a specific writing style must not reappear"; regex/substring matching is more direct than AST traversal and yields more readable failure messages. The existing cases in `test_architecture.py` (R1/R5, etc.) already use the same pattern.
2. **Add missing `import re`**: The file originally had no `re` import; it is added this round.
3. **docstring references the governance source**: Both cases' docstrings note `review_ui_refine_20260927` + T1/T2 numbers, completing the traceability chain.

## D.4 Old → New Comparison (guard coverage increment)

| Tension | Pre-governance guard | Post-governance guard |
|---|---|---|
| T1 class-level patch | None (code review only) | `test_no_class_level_scrollbar_renderer_patch` |
| T2 L3 direct edit | None (code review only) | `test_editor_does_not_paint_widget_styles` |

## D.5 Acceptance Evidence

- `pytest tests/test_architecture.py -q` → **20 passed** (18 existing all green + 2 new).
- Guard effectiveness is implicitly verified: if `install_slim_scrollbars` or `apply_theme` were restored verbatim, both cases would immediately go red (regex/substring directly hit the historical writing style).
