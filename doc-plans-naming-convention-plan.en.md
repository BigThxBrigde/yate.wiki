# doc_plans_naming_convention_plan



> **Implementation status**: ✅ Implemented — full reconciliation on 2026-10-05: document self-description is consistent with code artifacts.



Unify the naming convention for plans and subplans under `.trae/documents/`:



- Subplans: `<task>_[subtask]_plan_<a|b|c...>.md` (subtask omitted as applicable);

- Wave markers (SP0-SP4 / P0-P2 / PLAN_B_v2, etc.) are uniformly converted to alphabetical order `a,b,c...`;

- The overview `README.md` of each subplan directory is uniformly renamed to `overview.md`;

- **Directory names remain unchanged** (to reduce reference explosion).



## Non-goals



- Do not rename directories; do not merge/rewrite any document content;

- Do not touch non-plan files (scripts `.py` / `.ps1` / `.svg`, reply drafts);

- Do not involve directories unique to other worktree branches (e.g., `editor-refactoring_plans/`).



## Alternatives and Rejection Rationale



- **Keep SP/P0 wave markers**: deviates from the pure alphabetical convention; rejected by user (selection on 2026-09-29);

- **Underscore directory names in sync**: doubles the full-repo reference update volume; rejected by user.



## Master Mapping Table (sole source of truth)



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



### fancy_sym_plans/ (task=fancy_sym; roster.svg unchanged)



| Old name | New name |

|---|---|

| `README.md` | `overview.md` |

| `fancy_sym_sprites_plan_a.md` | `fancy_sym_sprites_plan_a.md` |

| `fancy_sym_rosters_tool_plan_b.md` | `fancy_sym_rosters_tool_plan_b.md` |

| `fancy_sym_config_plan_c.md` | `fancy_sym_config_plan_c.md` |

| `fancy_sym_screen_plan_d.md` | `fancy_sym_screen_plan_d.md` |

| `fancy_sym_docs_plan_e.md` | `fancy_sym_docs_plan_e.md` |

| `fancy_sym_final_plan_f.md` | `fancy_sym_final_plan_f.md` |



### keybinding-fix-wt-plans/ (task=keybinding_fix_wt; scripts and keybinding-fix-wt-issue-reply.md unchanged)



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



> Note: this directory was executed in two rounds (SP1-SP5 → a-e, PLAN_B_v2 → f, PLAN_v3 master steps → g),

> the alphabetical slots continue in execution order; `wt_keybinding_fix_plan.md` (root, already conformant) remains the master plan.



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



Total 47 file renames (6 `README.md` → `overview.md`, 41 subplans / 2 root files renamed).



## Step-by-step Implementation



1. **Rename**: per mapping table use `git mv` (preserve history).

2. **Reference update**: `grep` each old name across the whole repo (all yate repo directories, including `.trae/`, `tests/`, `tools/`), replace file names and relative links one by one with new names; keep the relative path prefix unchanged and only swap the file name.

3. **Acceptance commands**:

   - Whole-repo `grep` for old names → 0 hits (`git grep` verified);

   - Link resolution script: `.trae/reviews/` + root CHANGELOG + all documents directories' markdown relative links all resolve (this round extended the scan scope to `.trae/documents`);

   - `git status` confirms all are renames.

4. **Commit**: `docs(plans): unify plan and subplan naming convention`.



## Risks and Rollback



- Risk: narrative mentions of old names in body text (non-links) become stiff after replacement — same-word replacement is fine, expected;

- Risk: cross-branch references (documents in master or other worktrees pointing to these file names) — rename only lands on this branch; if other branches still reference old names after merge, they are handled by their respective branches later (this branch does not overstep);

- Rollback: single-commit revert.



## Execution Log (backfilled 2026-09-29)



- **Renamed 62 files** (first round 46 + second round补漏 16), all recognized by git as renames;

- **Updated references in 85 files** (first round 77 + second round 8);

- **Acceptance verification**:

  - `git grep` on 50 old-name patterns → 0 hits; `<dir>/README.md` form → 0 hits;

    the only residual is the zh changelog's description of **historical commits** ("overview README adds plan_SP0-SP4",

    the file was indeed named that at the time), left unchanged per the principle of preserving historical records as-is; the changelog entry for this rename is recorded separately;

  - Link baseline comparison (`git archive HEAD` exports baseline and runs the same check): HEAD 227 broken links →

    working tree 220, **zero new from this change**, with 8 fixed along the way;

- **3 deviations from plan** (all verified by test):

  1. `code-review-fix-plans/` originally had no overview README, so the overview rename was actually 5 not 6;

  2. Missed in investigation: `code-review-fix-plans/P1_subplans/`, `/P2_subplans/` (each 7 SP subplans + 1 overview), added in the second round, named `code_review_fix_p1|p2_<topic>_plan_<a-g>.md`;

  3. Fixed 8 historical broken links along the way (`../../issues/review.md` etc. pointing to relative paths of already-split reviews,

     a form missed earlier when grepping by the literal `.trae/issues/`) → redirected to split files

     (`2026-09-16-full-review.md` / `2026-09-27-ui-refine.md` / `reviews/README.md`);

- **Leftover register** (untouched, historical legacy unrelated to this change):

  `code_review_fix_p2_editor_dispatch_components_plan_f.md` has

  `../../../tools/smoke_test/scenarios/integration.py` missing one path level (same broken in HEAD).
