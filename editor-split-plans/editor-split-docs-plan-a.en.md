# plan-a: Legacy Plan Doc Renaming Migration (docs)

> **Implementation Status**: ✅ Implemented — 2026-10-05 full verification: document self-description is consistent with code artifacts.

> Basis: new version of doc-naming.md (hyphen mandatory): main plan `<task>-plan.md`, subplan directory `<task>-plans/`, subplan `<task>-<subtask>-plan-<a|b|c...>.md`, overview overview.md.

## I. Input and Exclusive Files

`.trae/documents/editor-refactoring_plans/` currently contains 6 files (IKIPP2 five-wave plan, directory name keeps existing hyphen style):

| Current Name | New Name |
|---|---|
| `README.md` | `overview.md` |
| `plan_A_assembly.md` | `editor-refactoring-assembly-plan-a.md` |
| `plan_B_lsp_sync.md` | `editor-refactoring-lsp-sync-plan-b.md` |
| `plan_C_shell.md` | `editor-refactoring-shell-plan-c.md` |
| `plan_D_overlays.md` | `editor-refactoring-overlays-plan-d.md` |
| `plan_E_prompt_flows.md` | `editor-refactoring-prompt-flows-plan-e.md` |

Also fix repo-wide link text pointing to old names (expected only these cross-links; rule files reference `app-layering-refactoring-plans/`, unaffected).

## II. Steps

1. `git mv` one by one (preserve history).
2. Fix internal cross-links in the 6 docs and the `overview.md` index table.
3. Repo-wide grep to verify residual old names; fix each hit in place.
4. Commit: `docs(plans): rename editor refactoring plans to the naming convention`.

## III. Acceptance Commands (exit code 1 = pass, no hits)

```powershell

git grep -n -I "plan_A_assembly|plan_B_lsp_sync|plan_C_shell|plan_D_overlays|plan_E_prompt_flows" -- .trae

git grep -n "editor-refactoring_plans/README" -- .trae

Get-ChildItem .trae/documents/editor-refactoring_plans

```

## IV. Risks and Rollback

Missed links → dual-mode grep as fallback; accidental external reference change → scoped to exclusive list; rollback = single `git revert` (git mv preserves history).
