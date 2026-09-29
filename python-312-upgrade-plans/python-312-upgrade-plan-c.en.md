# plan SP2 — Rule 3.12 Modernization and Tool Introduction (Documentation-Only Wave)

> Subordinate to [the master plan](overview.md); prerequisite: SP1.
> **The rule revisions were already committed ahead of schedule on 2026-09-25 (commit 4fe388c)**; the remaining actions in this wave = review + tool setup.

## 1. Review Checklist for Already-Committed Revisions ([python-coding-style.md](../../rules/python-coding-style.md))

Verify each item against `git show 4fe388c -- .trae/rules/python-coding-style.md`:

- §Scope of applicability `3.10+` → `3.12+`; §1.3 import examples and §2.3 docstring examples de-`Optional`-ized;
- **§3.2 flipped**: nullable annotations `X | None` (PEP 604), unions `X | Y` (including runtime aliases),
  new `typing.Self` guidance added; the forward-reference example `"YateConfig" | None` updated in sync;
- **§3.5 rewritten**: PEP 695 generics / `type` alias statements as the preferred choice for new code; §1.2 type variable lines updated in sync;
- §5 quick checklist gains new entries for "`X | None` / `X | Y` / `@override`".

Fill in any gaps found during the review in place (commit the additions separately as `docs(rules)`).

## 2. Tool Introduction (One-Time Codemod, Not Added to dev Extras)

- `pip install pyupgrade` (install into `.venv`; it can be uninstalled after SP3 completes, leaving no dependency behind);
- Fixed command for SP3: `.venv\Scripts\pyupgrade.exe --py312-plus --keep-percent-format <files...>`
  (`--keep-percent-format` prevents `%` formatting from being rewritten into f-strings, which would violate §4.6 lazy log evaluation — see the master plan's tooling strategy assessment for the rationale).

## 3. Architecture Rule Cross-Check

- `architecture-boundaries.md`: no Optional/version-number-related wording (§7 only cross-references the TYPE_CHECKING clause) → **leave unchanged**;
- `tests/test_architecture.py`: does not involve type style → **leave unchanged**.

## 4. Verification Commands (Gates, Downgraded for Documentation-Only Wave)

```powershell
.venv\Scripts\python.exe -m pyright yate tests tools   # 0 (no code touched)
.venv\Scripts\python.exe -m pytest tests/ -q           # one all-green run (a double run adds no information)
```

Plus a manual review: no internal contradictions in the rules documentation (examples consistent with the clauses).

## 5. Commits

- If the review uncovers additions to make: commit them separately as `docs(rules): <added content>`;
- Otherwise this wave has **zero commits** (4fe388c already covers all clause-level revisions).
