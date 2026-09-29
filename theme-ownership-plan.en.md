# theme-ownership Refactoring Plan (Split; This File Is a Pointer)

> **This plan was split into a directory on 2026-09-27 per the app-layering-plans spec; the single source of plans has moved to:**
>
> **[theme-ownership-refactoring-plans/overview.md](theme-ownership-refactoring-plans/overview.md)**
> (Overview: factual baseline / problem statement / plan comparison / plan index / dependency surface / risks / audit log)
>
> | Booklet | Content |
> |---|---|
> | [theme-ownership-refactoring-theme-broadcast-plan-a.md](theme-ownership-refactoring-plans/theme-ownership-refactoring-theme-broadcast-plan-a.md) | Theme broadcast infrastructure (theme.py subscription/dispatch) |
> | [theme-ownership-refactoring-scrollbar-injection-plan-b.md](theme-ownership-refactoring-plans/theme-ownership-refactoring-scrollbar-injection-plan-b.md) | Per-widget scrollbar injection (T1) |
> | [theme-ownership-refactoring-widget-theme-selfhold-plan-c.md](theme-ownership-refactoring-plans/theme-ownership-refactoring-widget-theme-selfhold-plan-c.md) | Seven widgets self-holding theme + remove apply_theme (T2) |
> | [theme-ownership-refactoring-architecture-guards-plan-d.md](theme-ownership-refactoring-plans/theme-ownership-refactoring-architecture-guards-plan-d.md) | 2 architecture guards |
> | [theme-ownership-refactoring-gate-docs-plan-e.md](theme-ownership-refactoring-plans/theme-ownership-refactoring-gate-docs-plan-e.md) | Gates / baseline attribution / documentation backfill |
>
> Status: Plans A–E all completed (branch `ref/theme-ownership`). This file is no longer maintained.
