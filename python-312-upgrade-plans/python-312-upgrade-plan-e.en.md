# plan SP4 — Landing `typing.override` + Rule Consolidation (Core 3.12 Benefit)

> Subordinate to [the master plan](overview.md); prerequisites: SP3 + the D1 decision (the precise touchpoint list produced by SP0).
> Syntax-rewriting tools such as pyupgrade **cannot** make inheritance-chain semantic judgments (item 3 of the master plan's tooling strategy assessment), so in this wave the main agent
> works through the files one by one using the pyright `reportImplicitOverride` diagnostic list as the work order.

## 1. Input

SP0's precise touchpoint list (file:line:method; estimated ≈55+, with 17 yate files as the core, plus tests/tools counted separately).

## 2. Steps (Executed per the D1 Branch)

- **Branch A (≤150 sites, default)**: add `from typing import override` + `@override` to overridden methods file by file;
  then permanently write `reportImplicitOverride = "error"` into the `[tool.pyright]` section of [pyproject.toml](../../../pyproject.toml)
  to prevent regressions.
- **Branch B (>150 sites)**: only decorate the L2 component chains (editor_view/*, app.py) + editor_term/editor_lsp;
  keep `reportImplicitOverride` disabled and register it as a follow-up item; acceptance for this branch is downgraded to "pyright 0 + spot-check 10 sites for correctness".

## 3. Decoration Decision Boundary (Work Order Execution Rules)

- **Decorate**: methods that genuinely override a base class — Textual's `on_*` / `compose` / `render` / `watch_*` / `key_*`,
  dunder overrides;
- **Do not decorate**: `action_*` name-dispatch methods (not base-class overrides);
- Imports: `from typing import override` per file, placed according to rule §1.3 import grouping and alphabetical order.

## 4. Boundaries

Pure decoration, zero runtime behavior change (`typing.override` is a pure annotation decorator); do not modify method bodies or signatures.

## 5. Verification Commands (Gates)

```powershell
.venv\Scripts\python.exe -m pyright yate tests tools         # 0 (Branch A: 0 after the new rule takes effect)
.venv\Scripts\python.exe -m pytest tests/ -q                 # two consecutive full all-green runs
.venv\Scripts\python.exe -m tools.smoke_test run --fail-only # exit 0
git diff                                                     # review: no changes to any non-decoration lines
```

## 6. Commit

- Single commit: `refactor(types): annotate overrides with typing.override`
- Branch A adds one line to the commit body: enable `reportImplicitOverride = "error"` in pyright config to prevent regressions.
