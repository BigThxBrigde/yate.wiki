# plan SP2 — Rule 3.12-ification and Tool Introduction (Docs-only Wave)


> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: the document's self-description is consistent with the code artifacts.

> **The rule revision was landed first on 2026-09-25 (commit 4fe388c)**; the remaining actions of this wave = review + tooling in place.



## 1. Review Checklist for Landed Revisions ([python-coding-style.md](../../rules/python-coding-style.md))



Verify item by item against `git show 4fe388c -- .trae/rules/python-coding-style.md`:



- §Scope of application `3.10+` → `3.12+`; §1.3 import examples, §2.3 docstring examples de-`Optional`-ified;

- **§3.2 flipped**: nullable annotation `X | None` (PEP 604), union `X | Y` (including runtime aliases),
  added `typing.Self` guidance; forward reference example `"YateConfig" | None` synced;

- **§3.5 rewritten**: PEP 695 generics / `type` alias statements are preferred for new code; §1.2 type variable lines synced;

- §Five quick checklist added entries for 「`X | None` / `X | Y` / `@override`」.



Fill any gaps found in place (the filled-in parts are committed separately as `docs(rules)`).



## 2. Tool Introduction (One-time codemod, not part of dev extras)



- `pip install pyupgrade` (install into `.venv`; can be uninstalled after SP3 completes, leaving no dependency);

- SP3 fixed command: `.venv\Scripts\pyupgrade.exe --py312-plus --keep-percent-format <files...>`

  (`--keep-percent-format` prevents `%` formatting from being rewritten to f-strings, violating §4.6 lazy logging evaluation — rationale see the overall tooling strategy assessment).



## 3. Architecture Rule Cross-check



- `architecture-boundaries.md`: no Optional/version-number related statements (§Seven only cross-references the TYPE_CHECKING clause) → **no change**;

- `tests/test_architecture.py`: does not involve type style → **no change**.



## 4. Verification Commands (Gate, downgraded for docs-only wave)



```powershell

.venv\Scripts\python.exe -m pyright yate tests tools   # 0 (no code changed)

.venv\Scripts\python.exe -m pytest tests/ -q           # all green once (double run yields no incremental info)

```



Plus manual review: no internal contradictions within the rule docs (examples consistent with clauses).



## 5. Commits



- If the review finds fill-in items: `docs(rules): <fill-in content>` committed separately;

- Otherwise this wave has **zero commits** (4fe388c already covers all clause-level revisions).
