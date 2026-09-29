# Plan D — Architecture Guards: Pinning the T1/T2 Governance Outcomes

> Status: ✅ **Completed** (2026-09-27) · Prerequisites: [Plan B](theme-ownership-refactoring-scrollbar-injection-plan-b.md),
> [Plan C](theme-ownership-refactoring-widget-theme-selfhold-plan-c.md) · Follow-up: [Plan E](theme-ownership-refactoring-gate-docs-plan-e.md)
> Exclusive files: `tests/test_architecture.py`
> Gate: `pytest tests/test_architecture.py -q` → **20 passed** (original 18 + 2 from this round)

---

## D.1 Background

Per the anti-regression convention of the layered refactoring (`architecture-boundaries.md` §6): **architecture test failure = merge blocked;
never bypass with exemption comments**. T1/T2 governance is "deletion-type" work — deletions fear regression the most (someone re-adding the patch,
or writing the `styles.*` direct modifications back), so they must be pinned with guards.

## D.2 Deliverables (2 new guards)

### `test_no_class_level_scrollbar_renderer_patch` (pins T1)

- Scans all source files from `_yate_files()`; fails on any hit of the regex `(?m)^\s*ScrollBar\.renderer\s*=`.
- The error message points the way: `use editor_view.scrollbars.apply_slim_scrollbars(widget)`.
- **No false positives on instance attribute assignments**: the regex anchors to line start (`^\s*`), so assignments
  with a receiver like `widget.vertical_scrollbar.renderer = ...` naturally do not match.

### `test_editor_does_not_paint_widget_styles` (pins T2)

- Asserts against the `yate/editor.py` source that all 4 forbidden fragments are absent:
  `def apply_theme`, `def update_sidebar_head`, `.styles.background =`, `.styles.scrollbar_`.
- Error message: `widgets paint themselves`.
- **No false positives on layout properties**: only background/scrollbar painting is forbidden; `Editor`'s own
  layout responsibilities (terminal dock height, etc.) are unaffected.

## D.3 Design Points

1. **Text-level assertions suffice**: both guards target the ban on "specific code patterns reappearing"; regex/substring matching is more
   direct than AST traversal and gives more readable failure messages; existing cases in `test_architecture.py` (R1/R5, etc.) already follow the same pattern.
2. **`import re` added**: the file previously had no `re` import; added in this round.
3. **Docstrings reference the governance source**: the docstrings of both cases note
   `review_ui_refine_20260927` + the T1/T2 numbers, keeping the traceability chain complete.

## D.4 Old → New Comparison (guard coverage increment)

| Tension | Guard before governance | Guard after governance |
|---|---|---|
| T1 class-level patch | none (code review only) | `test_no_class_level_scrollbar_renderer_patch` |
| T2 L3 direct writes | none (code review only) | `test_editor_does_not_paint_widget_styles` |

## D.5 Acceptance Evidence

- `pytest tests/test_architecture.py -q` → **20 passed** (all 18 pre-existing green + 2 new).
- Guard effectiveness is implicitly verified: if `install_slim_scrollbars` or `apply_theme` were restored as-is,
  both cases would go red immediately (regex/substring directly hits the historical patterns).
