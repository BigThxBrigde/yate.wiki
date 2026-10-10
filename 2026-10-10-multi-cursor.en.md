# Review Record: Multi-Cursor Task (issue IKKJHH)


- Date: 2026-10-10

- Reviewer: code-review-expert (the python-code-review skill tool was unavailable in this environment; executed per the role's built-in 6-dimension review + 3-tier severity framework)

- Scope: branch feat/multi-cursor, baseline master 5d0c9ea, git diff 5d0c9ea..HEAD totaling 6 commits (85b5079 - 7ca2c87, +2578/-39)

- Plan overview: [.trae/documents/multi-cursor-plans/overview.md](../documents/multi-cursor-plans/overview.md) (its §六 adoption/exclusion list is the red line)

- Specification sources: .trae/rules/architecture-boundaries.md (R1-R13), python-coding-style.md, doc-conventions.md


## Conclusion


No blocker (CRITICAL); 2 majors (WARNING, W-1/W-2) recommended to be addressed before merge; the rest are minors (SUGGESTION). Product code correctness, architecture red lines, and all gate checks passed in practice.


### Gate Checks (re-run by reviewer in person, not citing self-reported numbers)


| Command | Result | Exit Code |
|---|---|---|
| pyright yate/ tests/ tools/ | 0 errors, 0 warnings, 0 informations | 0 |
| pytest tests/ -q (background re-run with persisted output, 2107 collected) | all green | 0 |
| pytest tests/test_architecture.py -q | 28 passed | 0 |
| pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75 | TOTAL 91% (branch mode, threshold 75 met) | 0 |
| tools.smoke_test run --no-color --fail-only | 109/109 scenarios, 1323/1323 checks (including new scenarios vim_multi_cursor_ops / vsc_multi_cursor_mouse) | 0 |


Note 1: The pytest background-redirected summary line was not persisted (progress lines stop at 100%); the exit code 0 is the source of truth. The first foreground run showed 1 F at collection position 44, located at tests/test_app_explorer.py::test_new_file_and_folder_from_explorer (a Textual pilot timing-sensitive case not touched by this branch); re-run was all green, judged as an environment flake, unrelated to this branch.

Note 2: New/changed file coverage detail: buffer.py 98% (missing lines 457-458 are pre-existing type_char branches; 640/669-671/696 see W-2), mouse_flows.py 90%, statusbar.py 94%, actions.py 98%.


## Verification of Executor's Registered Deviations (all confirmed)


1. plan-b assertion typo fix: plan §四 originally asserted lines[1][:4] == gamX, contradicting the implementation behavior (gamma delta, column 2 insert X yields gaXmma delta); the executor corrected it to lines[1][:3] == gaX (tests/test_vim_keymap.py:714-715). Confirmed.

2. Arrow-key non-clearing ruling: plan-b §3.2.5 text is ambiguous (clearing at entry vs. parenthetical noting arrow keys belong to the original operation); the executor chose non-clearing, consistent with overview §二 "arrow keys preserve the original operation (only move the primary cursor)", and pinned by a test (test_motion_keeps_extra_cursors_and_moves_primary_only; vim.py _handle_insert's _ARROW branch is annotated to preserve points). Confirmed.

3. plan-c _on_down ordering: matches plan §3.2 code block line by line (pos None check returns early; vim type check before the meta branch). Confirmed.

4. clear_selection action dual semantics: landed as-is from plan-c §3.1.5 (module-level _clear_selection in actions.py clears points first then the selection, action registration name unchanged). Confirmed.

5. plan-e manual path: the plan wrote yate/docs/manual.*.md as a typo; actual is yate/resources/manual.*.md; bilingual pair added, section structure aligned. Confirmed.


## Overview §六 Red-Line Item-by-Item Check (all passed)


| Red Line | Conclusion | Evidence |
|---|---|---|
| No full block-selection model (block flag / begin_block_selection / block_region / selected_block_text / yank_block / delete_block / insert_block / replace_block) | Pass | full git diff grep: keywords appear only in .trae/documents plan text, zero code hits |
| No VimMode.VISUAL_BLOCK / Ctrl+V entry | Pass | vim.py enum and binding table not introduced |
| No alt+shift pipeline port (select_block_* / _MOD_ARROWS line padding / parse_key combination branch) | Pass | same as above, zero code hits |
| type_char unchanged | Pass | buffer.py diff only adapts 3 call sites for the _apply_text signature (:475/:487/:492); pairing/skip/wrap logic unchanged line by line |
| Mouse Alt uses event.meta channel | Pass | mouse_flows.py _on_down checks event.meta and not isinstance(keymap, VimKeymap); does not use the non-existent event.alt |
| R4: keymaps import no editor_view | Pass | keymaps/* import surface only editor_core / session / keymaps internal / services.clipboard |
| R13: no new direct .styles edits | Pass | statusbar's self.styles.background is a pre-existing line (L2 component self-held, compliant); editor.py has no style write points |
| R10 / R11 / R12: no new dispatch points, mouse_flows frozen import surface not expanded, lazy percent logging | Pass | buffer.py new log.debug all use lazy % placeholders (:643/:662/:690); 28 architecture cases all green back it up |
| Architecture guards 28 cases | Pass | measured 28 passed, exit code 0 |
| Plan-before-execute | Pass | 5 sub-plans + overview complete; wave discipline and exclusive-file list observed in diff (no cross-plan file boundary crossing) |


## Findings List (sorted by severity)


### W-1 [WARNING] plan-d commit accidentally deleted a pre-existing test's closing assertion (must fix before merge)


- Location: tests/test_app_render.py:337-340 (introduced in commit 4ebbe8f, located via git log -S)

- Problem: the last three lines of test_doc_search_enter_flushes_pending_query_immediately (S40: enter flushes search immediately) — await pilot.press(enter) / await pilot.pause() / assert calls == [key] — were deleted wholesale when a new render case was inserted; the function now ends after asyncio.run right after pilot.press(k, e, y). The test still passes but runs empty: it neither submits the query nor asserts, silently losing the S40 regression semantics.

- Suggestion: restore the three assertion lines; hereafter, when inserting new cases into an existing test file, the diff must not touch existing function bodies.


### W-2 [WARNING] two behavior branches of the new multi-point primitives have zero test coverage


- Location: yate/editor_core/buffer.py:669-671 (delete_at_points column 0 merge-previous-row branch), :696 (delete_forward_at_points document-last-row no-op branch), :640 (insert_at_points empty text guard, trivial)

- Problem: branch coverage not covered in practice (cov-report term-missing). Among them, 669-671 is behavior explicitly promised in the docstring (At column 0 the point joins the previous row), a core path of multi-point backspace, yet has no case (all existing cases' points are at column ≥1); 696 is the last-row forward-delete no-op. The 91% overall coverage gate masks these two new-code gaps.

- Suggestion: add 2 cases: first, a point at (r, 0) (r greater than 0) plus another row point, after backspace the rows merge and a single undo restores; second, a point at the document's last-row end-of-line, forward delete is a no-op. plan-a §四 case table itself also misses these two cells — a plan-level gap; suggest backfilling plan-a.


### S-1 [SUGGESTION] add_cursor_at does not reject points overlapping the primary cursor


- Location: yate/editor_core/buffer.py:296-308

- Problem: the duplicate check only looks at extra_cursors, not self.cursor. An ALT+click on the primary cursor's position adds a redundant point: has_extra_cursors() becomes True, causing the status bar to show V-COLUMN but it is effectively a single cursor; the render layer editor_view/editor.py:385-390 end-of-line padding may double-append — one cell for the primary cursor and one for the extra point. The edit path self-heals via deduplication in _multi_points (:612-626), no correctness risk.

- Suggestion: add_cursor_at should also return False for positions equal to the primary cursor, or normalize before rendering.


### S-2 [SUGGESTION] _restore clamp may produce duplicate points


- Location: yate/editor_core/buffer.py:191-198

- Problem: during undo restore, per-point clamp does not deduplicate; two different points may be clamped to the same position, producing the same render and chip semantics distortion as S-1.

- Suggestion: do not-in deduplication inside the restore loop.


### S-3 [SUGGESTION] ALT+click does not clear extra points in vim mode


- Location: yate/flows/mouse_flows.py _on_down else branch

- Problem: vim-mode meta+click falls into the else branch, where not event.meta is False, so it does not clear points — under vim a normal click clears points while ALT+click preserves the point set, making the two click behaviors inconsistent. By design vim does not take mouse multi-cursor (plan-b §3.2.6); this gap is not covered by the plan.

- Suggestion: add a comment explaining it, or make vim-mode meta+click also take the clearing path.


### S-4 [SUGGESTION] vim and vsc have inconsistent multi-point semantics for the Delete key


- Location: yate/keymaps/vim.py _handle_insert (\x1b[3~ branch calls _exit_multi first then single-point delete) vs yate/actions.py delete_forward multi-point branch (vsc Delete goes through delete_forward_at_points)

- Problem: both key bindings individually comply with plan-b / plan-c, but cross-key behavior is inconsistent (vim's Delete exits multi-cursor, vsc's Delete does multi-point delete); neither overview §二 nor the manual's known-limitations section registers this difference.

- Suggestion: add a sentence to the manual's known limitations, or align it in a follow-up task.


### S-5 [SUGGESTION] smoke scenario docstring does not match tags


- Location: tools/smoke_test/scenarios/multi_cursor.py:1 (docstring lists tags edit and select) and :1039 (vsc_multi_cursor_mouse registers only edit)

- Suggestion: align one to the other.


## Highlights (positive confirmations)


- The multi-point primitives' descending (row, col) processing + deduplication design is correct, with sharp scenarios including newline insertion, two points on the same row, adjacent-point backspace, and (0,0) no-op all pinned by cases (test_editor_core.py TestMultiCursor 16 cases);

- undo snapshot extension uses fields with defaults (extra_cursors: tuple[Pos, ...] = ()), zero disruption to existing position construction, no-op determination and char-merge semantics auto-extend with the snapshot;

- the refactoring that removed _delete_range's cursor side effects was checked point-by-point per plan-a §3.3 with no omissions (insert_text / replace_range / type_char / cut_selection / delete_to_line_start all explicitly write back), fully backed by regression;

- key-clearing rules cover all branches listed in plan-b (x / p / P / u / ctrl-r / J / page-scroll / d y c / v V / o O / shift-indent / ? : n N), _exit_multi helper avoids 13 duplicate spots;

- smoke scenarios enter and exit via user paths (:vim / :vsc) and restore keymap state, meeting the harness invariant cleanup requirement;

- commit messages comply with git-commit-message.md conventions (type(scope): summary + body), each wave independently committable for separate revert.


## Severity Level Mapping


Per the python-code-review skill's three-tier marking: in this report W- = [WARNING] (old major), S- = [SUGGESTION] (old minor); this review has no [CRITICAL] (old blocker).
