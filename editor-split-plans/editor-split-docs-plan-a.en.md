# plan-a: Renaming and Migrating Legacy Plan Documents (docs)

> Parent overview: [overview.md](overview.md) · wave-1 (parallel with plan-b, zero file overlap)

> Basis: the new version of doc-naming.md (hyphens mandatory): main plan `<task>-plan.md`, sub-plan directory

> `<task>-plans/`, sub-plan `<task>-<subtask>-plan-<a|b|c...>.md`, overview `overview.md`.

## I. Inputs and Exclusive Files

`.trae/documents/editor-refactoring_plans/` currently contains 6 files (five waves of IKIPP2 plans; the directory name

keeps its existing hyphenated style):

| Current name | New name |
|---|---|
| `README.md` | `overview.md` |
| `plan_A_assembly.md` | `editor-refactoring-assembly-plan-a.md` |
| `plan_B_lsp_sync.md` | `editor-refactoring-lsp-sync-plan-b.md` |
| `plan_C_shell.md` | `editor-refactoring-shell-plan-c.md` |
| `plan_D_overlays.md` | `editor-refactoring-overlays-plan-d.md` |
| `plan_E_prompt_flows.md` | `editor-refactoring-prompt-flows-plan-e.md` |

Also fix repo-wide link text pointing to the old names (expected to be only these cross-links; rule files reference

`app-layering-refactoring-plans/`, so they are unaffected).

## II. Steps

1. `git mv` one by one (preserves history).
2. Fix the internal cross-links in the 6 documents and the `overview.md` index table.
3. Run a repo-wide grep to check for leftover old names, and fix each hit.
4. Commit: `docs(plans): rename editor refactoring plans to the naming convention`.

## III. Acceptance Commands (exit code 1 = no hits = pass)

```powershell

git grep -n -I "plan_A_assembly|plan_B_lsp_sync|plan_C_shell|plan_D_overlays|plan_E_prompt_flows" -- .trae

git grep -n "editor-refactoring_plans/README" -- .trae

Get-ChildItem .trae/documents/editor-refactoring_plans

```

## IV. Risks and Rollback

Missed links → dual-mode grep as a fallback; accidental modification of external references → constrained by the exclusive file list; rollback = a single

`git revert` (git mv preserves history).
