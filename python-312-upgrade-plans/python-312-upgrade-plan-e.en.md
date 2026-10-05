# Plan SP4 — `typing.override` Rollout + Rule Solidification (3.12 Core Benefit)

> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documentation statements are consistent with code artifacts.

> Syntax-rewriting tools such as pyupgrade **cannot** perform inheritance-chain semantic judgment (General Strategy Tooling Assessment, item 3); this wave was handled by the main agent file-by-file using the pyright `reportImplicitOverride` diagnostic list as work tickets.

## 1. Input

The precise landing-point checklist from SP0 (file:line:method; estimated ≈55+, with 17 yate files as the core; tests/tools counted separately).

## 2. Steps (Execute by D1 branch)

- **Branch A (≤150 sites, default)**: Add `from typing import override` + `@override` to each overriding method file-by-file; then permanently write `reportImplicitOverride = "error"` into [pyproject.toml](../../../pyproject.toml)`[tool.pyright]` to prevent regressions.

- **Branch B (>150 sites)**: Decorate only the L2 component chain (editor_view/*, app.py) + editor_term/editor_lsp; keep `reportImplicitOverride` off and register it as a follow-up item; acceptance for this branch is downgraded to "pyright 0 + spot-check 10 sites for correctness."

## 3. Decoration Judgment Boundary (Ticket Execution Rules)

- **Add**: Methods that genuinely override a base class — Textual's `on_*` / `compose` / `render` / `watch_*` / `key_*`, dunder overrides.

- **Do not add**: `action_*` named-dispatch methods (not base-class overrides).

- Imports: per file `from typing import override`, placed according to rule §1.3 import grouping and alphabetical order.

## 4. Boundary

Pure decoration with zero runtime behavior change (`typing.override` is a pure annotation decorator); no method bodies or signatures are modified.

## 5. Verification Commands (Gate)

```powershell

.venv\Scripts\python.exe -m pyright yate tests tools         # 0 (Branch A includes 0 after the new rule takes effect)

.venv\Scripts\python.exe -m pytest tests/ -q                 # two consecutive full runs all green

.venv\Scripts\python.exe -m tools.smoke_test run --fail-only # exit 0

git diff                                                     # review: no non-decoration line changes

```

## 6. Commit

- Single commit: `refactor(types): annotate overrides with typing.override`

- Branch A message body add one line: enable `reportImplicitOverride = "error"` in pyright config to prevent regressions.
