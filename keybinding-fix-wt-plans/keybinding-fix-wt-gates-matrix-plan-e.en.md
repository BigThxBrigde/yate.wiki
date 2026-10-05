# SP5 — Full gating + real-device verification matrix + wrap-up


> **Implementation status**: 🟡 Partially implemented — 2026-10-05 full review: automated portion implemented; SP5 real-device matrix pending manual (see overview #10 above).

> ⚠️ This plan is only partially delivered; see the body for incomplete parts. Confirm a deliverable exists before referencing it.

> Estimate: 40min　|　Exclusive files: no product code (only runs gates, records results)



## Goal



Final gate before merge: full automated gating + real terminal manual matrix + architecture guard confirmation.



## Gating (all must pass)



```powershell

.venv\Scripts\python.exe -m pyright yate tests tools

$env:PYTHONDONTWRITEBYTECODE='1'; .venv\Scripts\python.exe -m pytest tests\ -q

.venv\Scripts\python.exe -m pytest tests\test_architecture.py -q   # 13 passed

                                                                                        # 2026-09-28 核对：现 20 passed

```



- pyright: **0 diagnostics** (hard merge threshold);

- pytest: all green; for flaky failures rerun to confirm first (history of concurrent pilot interference), do not modify assertions directly;

- Architecture guard: 13 cases passed (R2/R3/R6/naming guard etc. untouched). **(2026-09-28 check: 20 cases measured in practice —**

  **since then R12/R13, lazy log formatting, T1/T2 governance guards etc. were gradually added.)**



## Smoke (Textual pilot harness)



Use the textual-pilot-smoke skill or tools/smoke_test to run keybinding-related scenarios:

keymap switching (`ctrl+/`), quick open (`ctrl+p`), explorer/editor focus switching (`ctrl+shift+e`/`ctrl+1`).



## Real-device verification matrix (manual, check each item)



> **Helper script**: [verify_matrix.ps1](verify_matrix.ps1) — run in the terminal under test

> `powershell -ExecutionPolicy Bypass -File .trae\documents\keybinding-fix-wt\verify_matrix.ps1`:

> Phase 1 automatically captures per-key the character code/modifier keys reported by the console (root-cause forensics: ctrl+1 should show `0x31 + Control`),

> Phase 2 launches yate item-by-item per the matrix below to guide answers; results are written to matrix_results.md in the same directory; the script may be deleted after backfilling this file.

> Note: the script is UTF-8 with BOM (PowerShell 5.1 compatible); preserve the BOM after editing.



Run yate in a real terminal (the pilot cannot test the terminal byte layer; this matrix is indispensable).

Run through both the vim / vsc keymaps (`ctrl+/` switching the keymap itself is SP1's verification):



**Status: ⏳ Pending verification** (2026-09-26) — automated gating is all green (see wrap-up checklist), only this table remains;

Execute with [verify_matrix.ps1](verify_matrix.ps1); after each terminal run, backfill the conclusion from `matrix_results.md` per the table below

(☐ pending / ✅ as expected / ❌ not as expected; ❌ must include a description of the observed behavior):



| Key | Expected | WT | conhost | VS Code terminal |
|---|---|---|---|---|
| `ctrl+/` (keymap switch) | Toggle back and forth between the two keymaps | ☐ | ☐ | ☐ |
| `ctrl+p` (file panel) | Panel opens (vim/vsc dual keymap) | ☐ | ☐ | ☐ |
| `ctrl+q` / `ctrl+w` | Quit / close tab (regression) | ☐ | ☐ | ☐ |
| `ctrl+shift+e` / `ctrl+1` | Focus explorer / editor (`ctrl+1` see row below) | ☐ | ☐ | ☐ |
| `ctrl+1` (WT/conhost) | Expected to fail (documented); verify the alternative path `alt+shift+p` is reachable | ☐ | ☐ | n/a |



Phase 1 forensics reference (printed automatically by the script, verified manually): `ctrl+p/q/w` → `0x10/0x11/0x17`; `ctrl+/` → `0x1F`;

`ctrl+1` in WT/conhost/VS Code → `0x31 + Control` (evidence of modifier loss; passes if consistent with the root-cause analysis).



## Wrap-up checklist



- [x] All three gating items green (2026-09-26 measured: full pytest **1228 passed, 7 skipped** / pyright whole repo **0 diagnostics** / architecture guard **13 passed**; smoke **88/88 scenarios · 917/917 checks · exit 0**, see keybinding-fix-wt-plans/overview.md status table);

  **2026-09-28 recheck: full collection 1354, exit 0; pyright 0 diagnostics; architecture guard 20 passed; smoke 89/89 scenarios · 932/932 checks · exit 0.**

- [ ] Real-device matrix checked, consistent with expectations (`ctrl+1` failing in WT/conhost is expected) — pending verification; run [verify_matrix.ps1](verify_matrix.ps1) once each in WT / conhost / VS Code terminals, then backfill the table below after producing `matrix_results.md`;

- [x] Commit history clean (one commit per SP, verified with `git log --oneline`: `a9174fc`→`b03e40f`→`ff3cfc0`→`678c02c`→`f26e65d`→`ebee085`→`3a8a29b`);

- [ ] Ask the user before pushing; if requested, open a PR and link Gitee issue IKH1RA and the three plan documents in the description;

- [ ] Plan B kickoff reminder: next step is `win-keybinding-protocol-plan.md` P0 (probe); its sub-plan will be generated in the same style as this directory when the time comes.



## Rollback



This SP has no code changes; if gating fails, return to the corresponding SP, fix it, then rerun — do not patch within this SP.
