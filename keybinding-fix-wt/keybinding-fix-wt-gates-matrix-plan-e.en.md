# SP5 — Full gates + real-terminal verification matrix + wrap-up

> Prerequisites: SP1–SP4 committed
> Estimate: 40min　|　Exclusive files: no product code (only run gates and record results)

## Goal

The last gate before merge: full automated gates + real-terminal manual matrix + architecture-guard confirmation.

## Gates (all must pass)

```powershell
d:\Programming\yate\.venv\Scripts\python.exe -m pyright yate tests tools
$env:PYTHONDONTWRITEBYTECODE='1'; d:\Programming\yate\.venv\Scripts\python.exe -m pytest tests\ -q
d:\Programming\yate\.venv\Scripts\python.exe -m pytest tests\test_architecture.py -q   # 13 passed
                                                                                        # 2026-09-28 check: now 20 passed
```

- pyright: **0 diagnostics** (hard merge threshold);
- pytest: all green; for sporadic failures, rerun to confirm first (history of concurrent-pilot interference); do not
  change assertions directly;
- Architecture guard: 13 cases pass (R2/R3/R6/naming guards etc. untouched). **(2026-09-28 check: measured 20 cases —
  R12/R13, lazy log formatting, T1/T2 governance and other guards have since been added.)**

## Smoke (Textual pilot harness)

Use the `textual-pilot-smoke` skill or `tools/smoke_test` to run keybinding-related scenarios:
keymap switching (`ctrl+/`), quick open (`ctrl+p`), explorer/editor focus switching (`ctrl+shift+e`/`ctrl+1`).

## Real-terminal verification matrix (manual, check item by item)

> **Helper script**: [verify_matrix.ps1](verify_matrix.ps1) — run it in the **terminal under test**:
> `powershell -ExecutionPolicy Bypass -File .trae\documents\keybinding-fix-wt\verify_matrix.ps1`:
> Phase one automatically captures the character codes/modifiers reported by the console for each key
> (root-cause forensics: ctrl+1 should show `0x31 + Control`); phase two launches yate and collects answers item by
> item per the matrix below, writing results to `matrix_results.md` in the same directory. After back-filling this
> file, the script can be deleted.
> Note: the script is UTF-8 with BOM (PowerShell 5.1 compatible); preserve the BOM after editing.

Run yate in a **real terminal** (pilot cannot see the terminal byte layer; this matrix cannot be skipped).
Go through both keymaps, vim / vsc (switching keymaps with `ctrl+/` itself is SP1's verification):

**Status: ⏳ pending verification** (2026-09-26) — automated gates are all green (see wrap-up checklist); only this
table remains; use [verify_matrix.ps1](verify_matrix.ps1) to execute, and after each terminal run, back-fill the
conclusions from `matrix_results.md` into the table below
(☐ pending / ✅ as expected / ❌ mismatch; ❌ must include a description of the symptoms):

| Key | Expected | WT | conhost | VS Code terminal |
|---|---|---|---|---|
| `ctrl+/` (keymap switch) | Toggles between the two keymaps | ☐ | ☐ | ☐ |
| `ctrl+p` (file panel) | Panel opens (both vim/vsc keymaps) | ☐ | ☐ | ☐ |
| `ctrl+q` / `ctrl+w` | Quit / close tab (regression) | ☐ | ☐ | ☐ |
| `ctrl+shift+e` / `ctrl+1` | Focus explorer / editor (`ctrl+1` see next row) | ☐ | ☐ | ☐ |
| `ctrl+1` (WT/conhost) | **Expected failure** (already documented); verify the alternative path `alt+shift+p` works | ☐ | ☐ | n/a |

Phase-one forensics reference (printed automatically by the script, verified manually): `ctrl+p/q/w` →
`0x10/0x11/0x17`; `ctrl+/` → `0x1F`; `ctrl+1` in WT/conhost/VS Code → `0x31 + Control` (evidence of lost modifier;
passes if consistent with the root-cause analysis).

## Wrap-up checklist

- [x] All three gates green (measured 2026-09-26: full pytest **1228 passed, 7 skipped** / full-repo pyright
  **0 diagnostics** / architecture guard **13 passed**; smoke **88/88 scenarios · 917/917 checks · exit 0**, see the
  status table in keybinding-fix-wt/overview.md);
  **2026-09-28 re-check: full collection 1354, exit 0; pyright 0 diagnostics; architecture guard 20 passed; smoke
  89/89 scenarios · 932/932 checks · exit 0.**
- [ ] Real-terminal matrix fully checked and matching expectations (`ctrl+1` failing in WT/conhost is expected) —
  **pending verification**; run [verify_matrix.ps1](verify_matrix.ps1) once each in WT / conhost / VS Code terminals,
  produce `matrix_results.md`, then back-fill the table below;
- [x] Clean commit history (one commit per SP, verified via `git log --oneline`:
  `a9174fc`→`b03e40f`→`ff3cfc0`→`678c02c`→`f26e65d`→`ebee085`→`3a8a29b`);
- [ ] Ask the user before pushing; if the user requests it, open a PR linking Gitee issue IKH1RA and the three plan
  documents in the description;
- [ ] Plan B kickoff reminder: the next step is `win-keybinding-protocol-plan.md` P0 (probe); its subplans will then
  be generated in the same style as this directory.

## Rollback

This SP has no code changes; if a gate fails, go back to the corresponding SP to fix and rerun — do not patch within
this SP.
