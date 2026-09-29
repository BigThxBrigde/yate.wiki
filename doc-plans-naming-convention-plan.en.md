# doc_plans_naming_convention_plan

## Goal

Unify the naming convention for plans and subplans under `.trae/documents/`:

- Subplans: `<task>_[subtask]_plan_<a|b|c...>.md` (subtask omitted where applicable);
- Wave markers (SP0-SP4 / P0-P2 / PLAN_B_v2 etc.) uniformly converted to letter order
  `a,b,c...`;
- Each subplan directory's `README.md` overview is renamed to `overview.md` without
  exception;
- **Directory names untouched** (to avoid a reference explosion).

## Non-goals

- No directory renames; no merging/rewriting of any document content;
- Non-plan files untouched (scripts `.py` / `.ps1` / `.svg`, reply drafts);
- Directories unique to other worktree branches not touched
  (e.g. `editor-refactoring_plans/`).

## Alternatives and rejection reasons

- **Keep SP/P0 wave markers**: deviates from the pure letter-order convention; rejected
  by the user (2026-09-29 decision);
- **Underscore directory names in sync**: doubles the repo-wide reference-update volume;
  rejected by the user.

## Mapping master table (the single source of truth)

### Root directory (2 of 38 changed; the rest already conform to `<task>_plan.md`)

| Old name | New name |
|---|---|
| `logging_for_layers_plan.md` | `logging_for_layers_plan.md` |
| `readonly_option_plan.md` | `readonly_option_plan.md` |

### app-layering-refactoring-plans/ (task=app_layering_refactoring)

| Old name | New name |
|---|---|
| `README.md` | `overview.md` |
| `app_layering_refactoring_leaf_models_plan_a.md` | `app_layering_refactoring_leaf_models_plan_a.md` |
| `app_layering_refactoring_widget_selfhold_plan_b.md` | `app_layering_refactoring_widget_selfhold_plan_b.md` |
| `app_layering_refactoring_functional_tables_plan_c.md` | `app_layering_refactoring_functional_tables_plan_c.md` |
| `app_layering_refactoring_shell_wiring_plan_d.md` | `app_layering_refactoring_shell_wiring_plan_d.md` |
| `app_layering_refactoring_tests_tools_plan_e.md` | `app_layering_refactoring_tests_tools_plan_e.md` |
| `app_layering_refactoring_gate_docs_plan_f.md` | `app_layering_refactoring_gate_docs_plan_f.md` |
| `app_layering_refactoring_pane_model_to_session_plan_g.md` | `app_layering_refactoring_pane_model_to_session_plan_g.md` |

### code-review-fix-plans/ (task=code_review_fix)

| Old name | New name |
|---|---|
| `code_review_fix_critical_plan_a.md` | `code_review_fix_critical_plan_a.md` |
| `code_review_fix_suggestions_plan_b.md` | `code_review_fix_suggestions_plan_b.md` |
| `code_review_fix_nice_to_have_plan_c.md` | `code_review_fix_nice_to_have_plan_c.md` |

### fancy_sym_plans/ (task=fancy_sym; roster.svg untouched)

| Old name | New name |
|---|---|
| `README.md` | `overview.md` |
| `fancy_sym_sprites_plan_a.md` | `fancy_sym_sprites_plan_a.md` |
| `fancy_sym_rosters_tool_plan_b.md` | `fancy_sym_rosters_tool_plan_b.md` |
| `fancy_sym_config_plan_c.md` | `fancy_sym_config_plan_c.md` |
| `fancy_sym_screen_plan_d.md` | `fancy_sym_screen_plan_d.md` |
| `fancy_sym_docs_plan_e.md` | `fancy_sym_docs_plan_e.md` |
| `fancy_sym_final_plan_f.md` | `fancy_sym_final_plan_f.md` |

### keybinding-fix-wt/ (task=keybinding_fix_wt; scripts and issue_reply_IKH1RA.md untouched)

| Old name | New name |
|---|---|
| `README.md` | `overview.md` |
| `keybinding_fix_wt_steps_plan_g.md` | `keybinding_fix_wt_steps_plan_g.md` |
| `keybinding_fix_wt_key_reachability_plan_f.md` | `keybinding_fix_wt_key_reachability_plan_f.md` |
| `keybinding_fix_wt_ctrl_slash_mapping_plan_a.md` | `keybinding_fix_wt_ctrl_slash_mapping_plan_a.md` |
| `keybinding_fix_wt_dispatch_guards_diag_plan_b.md` | `keybinding_fix_wt_dispatch_guards_diag_plan_b.md` |
| `keybinding_fix_wt_manual_terminal_notes_plan_c.md` | `keybinding_fix_wt_manual_terminal_notes_plan_c.md` |
| `keybinding_fix_wt_docs_backfill_plan_d.md` | `keybinding_fix_wt_docs_backfill_plan_d.md` |
| `keybinding_fix_wt_gates_matrix_plan_e.md` | `keybinding_fix_wt_gates_matrix_plan_e.md` |

> Note: this directory had two execution rounds (SP1-SP5 → a-e, PLAN_B_v2 → f, PLAN_v3
> master steps → g); letter positions continue in execution order;
> `wt_keybinding_fix_plan.md` (root, already conformant) remains the master plan.

### python-312-upgrade-plans/ (task=python_312_upgrade)

| Old name | New name |
|---|---|
| `README.md` | `overview.md` |
| `python_312_upgrade_plan_a.md` | `python_312_upgrade_plan_a.md` |
| `python_312_upgrade_plan_b.md` | `python_312_upgrade_plan_b.md` |
| `python_312_upgrade_plan_c.md` | `python_312_upgrade_plan_c.md` |
| `python_312_upgrade_plan_d.md` | `python_312_upgrade_plan_d.md` |
| `python_312_upgrade_plan_e.md` | `python_312_upgrade_plan_e.md` |

### theme-layer-refactor-plans/ (task=theme_layer_refactor)

| Old name | New name |
|---|---|
| `README.md` | `overview.md` |
| `theme_layer_refactor_baseline_plan_a.md` | `theme_layer_refactor_baseline_plan_a.md` |
| `theme_layer_refactor_decouple_plan_b.md` | `theme_layer_refactor_decouple_plan_b.md` |
| `theme_layer_refactor_guard_docs_plan_c.md` | `theme_layer_refactor_guard_docs_plan_c.md` |
| `theme_layer_refactor_gate_commit_plan_d.md` | `theme_layer_refactor_gate_commit_plan_d.md` |

### theme-ownership-refactoring-plans/ (task=theme_ownership_refactoring)

| Old name | New name |
|---|---|
| `README.md` | `overview.md` |
| `theme_ownership_refactoring_theme_broadcast_plan_a.md` | `theme_ownership_refactoring_theme_broadcast_plan_a.md` |
| `theme_ownership_refactoring_scrollbar_injection_plan_b.md` | `theme_ownership_refactoring_scrollbar_injection_plan_b.md` |
| `theme_ownership_refactoring_widget_theme_selfhold_plan_c.md` | `theme_ownership_refactoring_widget_theme_selfhold_plan_c.md` |
| `theme_ownership_refactoring_architecture_guards_plan_d.md` | `theme_ownership_refactoring_architecture_guards_plan_d.md` |
| `theme_ownership_refactoring_gate_docs_plan_e.md` | `theme_ownership_refactoring_gate_docs_plan_e.md` |
| `theme_ownership_refactoring_theme_gap_terminal_message_plan_f.md` | `theme_ownership_refactoring_theme_gap_terminal_message_plan_f.md` |

47 files renamed in total (6 `README.md` → `overview.md`; 41 subplans/2 root files renamed).

## Step-by-step implementation

1. **Rename**: `git mv` per the mapping table (preserving history).
2. **Reference updates**: repo-wide `grep` for each old name (entire yate repo,
   including `.trae/`, `tests/`, `tools/`), replacing file names and relative links one
   by one with the new names; relative path prefixes stay as-is, only file names change.
3. **Acceptance commands**:
   - repo-wide `grep` of old names → 0 hits (measured via `git grep`);
   - link-resolution script: markdown relative links across `.trae/reviews/` + root
     CHANGELOG + all documents directories all resolvable (this pass extended the scan
     to `.trae/documents`);
   - `git status` confirms all entries are renames.
4. **Commit**: `docs(plans): unify plan and subplan naming convention`.

## Risks and rollback

- Risk: narrative in-text mentions of old names (non-links) read stiff after same-word
  replacement — acceptable as-is, expected;
- Risk: cross-branch references (docs on master or other worktrees pointing at these
  file names) — the renames land only on this branch; after merging, other branches'
  stale references are handled by those branches themselves (this branch doesn't
  overreach);
- Rollback: revert the single commit.

## Execution record (backfilled 2026-09-29)

- **62 files renamed** (46 in round one + 16 missed items added in round two); git
  recognized all as renames;
- **References updated in 85 files** (77 in round one + 8 in round two);
- **Measured acceptance**:
  - `git grep` over the 50 old-name patterns → 0 hits; `<dir>/README.md` forms → 0 hits;
    the only remnant is the zh changelog's **description of a historical commit**
    ("overview README plus plan_SP0-SP4" — the file really bore that name at the time),
    kept as-is per the historical-fidelity principle; the changelog entry for this
    rename is recorded separately;
  - link baseline comparison (same checks run against a `git archive HEAD` export):
    227 broken links at HEAD → 220 in the working tree, **zero new breakage from this
    change**, plus 8 fixed in passing;
- **3 deviations from plan** (all verified by measurement):
  1. `code-review-fix-plans/` never had an overview README, so the overview rename was
     actually 5 rather than 6;
  2. the survey missed `code-review-fix-plans/P1_subplans/` and `/P2_subplans/`
     (7 SP subplans each + 1 overview), added in round two, named
     `code_review_fix_p1|p2_<topic>_plan_<a-g>.md`;
  3. 8 historical broken links fixed in passing (`../../issues/review.md` etc., relative
     paths pointing at the since-split review, forms missed earlier by the literal
     `.trae/issues/` grep) → retargeted to the split files
     (`2026-09-16-full-review.md` / `2026-09-27-ui-refine.md` / `reviews/README.md`);
- **Outstanding registrations** (untouched; pre-existing, unrelated to this change):
  in `code_review_fix_p2_editor_dispatch_components_plan_f.md`, the
  `../../../tools/smoke_test/scenarios/integration.py` path is one level short
  (broken at HEAD too).
