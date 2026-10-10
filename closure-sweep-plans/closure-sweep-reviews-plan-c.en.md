# closure-sweep-reviews-plan-c (Task 4: Verification and Fix of Non-Closed Items under reviews)

Source: User instruction "Fix the non-closed items under reviews; unless unfixable, fix all of them regardless of whether they were marked as 'won't fix' or registered as such."

Verification baseline: 2026-10-09 code (two read-only exploration passes for evidence, see overview).

Index sources: `.trae/reviews/README.md` §一 (40-item master index) + `legacy-issues.md`.



## I. Summary of Verification Conclusions



- Still valid and fixed in this round: R1–R16 (§二).

- Already eliminated by subsequent refactors, closed with registration: VISUAL `>` count semantics (vim.py already correct), diff tab line

  highlight offset (diff_pane.py already changed character-index mapping), `os.replace` failure path (document.py

  docstring already documented), wiki.py `import io` coexistence (no longer exists, but two test-side files still coexist → R13).

- Unfixable / maintaining already-approved tradeoffs, closed with registration (§三): 7 groups.



## II. Fix List



### Wave C1 (Main Agent, `yate/` + directly coupled tests)



| # | Source | Fix | File |
|---|---|---|---|
| R1 | #16.1 | `_submit_save_as`: move `saved = True` to immediately after `doc.save()` succeeds ("write means success"), so subsequent `set_root`/`refresh_tree` failures no longer revert the lock | `yate/flows/document_flows.py` |
| R2 | #26 | Add a leading `.strip()` before the `_strip_quotes` call in `_saveas` / `_split` / `_vsplit` | `yate/commands.py` |
| R3 | #8 | `_apply_theme` drops `refresh_tree()`: add a lightweight `_retheme` (structure-preserving re-label + background color), so theme switching no longer rebuilds the whole tree / rescans the directory | `yate/editor_view/explorer.py` |
| R4 | #16.3 | blocked-build message `%s` → `%r`, sync test assertion | `yate/editor_syntax/ts_backend/languages.py`, `tests/test_syntax_engine.py` |
| R5 | #23.1 | Split invariant bare `assert` → explicit `ValueError` (`-O` safe) | `yate/session.py` |
| R6 | #18.3 | vsc `cut` atomicity: get text first → delete → then write register/clipboard (aligned with vim `_store_deleted`); add a read-only cut non-pollution-of-register regression case | `yate/actions.py`, `tests/test_clipboard.py` |
| R7 | #21.3 | Add `@override`: diffview.py `on_mount`/`on_unmount`, `diff_pane.py` `on_unmount`, `explorer.py` `on_unmount` | the 3 corresponding files |
| R8 | #21.2 | `render_line` pre-truncates overlong lines (cap `text_w * 2 + tab_width`) before expansion; visible-region output unchanged | `yate/editor_view/diff_pane.py` + rendering case |
| R9 | legacy tradeoff 2 | `_stringified_imprecise` upgraded to nested-stringification annotation detection (substring/recursive); negative drill `"list[App[Any]]"` intercepted | `tests/test_architecture.py` |



### Wave C2 (Subagents in parallel, tools/tests exclusive files)



| # | Source | Fix | File (exclusive) |
|---|---|---|---|
| R10 | #23.2 | Deduplicate `_pkg_path` and `SpecInputs.pkg_path` (unify to a method) | `pack/_common.py`, `tests/test_pack_spec.py` |
| R11 | #23.3 | `read_tags` changed to NUL-separated parsing | `tools/changelog/gitdata.py`, `tests/test_changelog_tool.py` |
| R12 | #30 M3 | `test_smoke_cli.py` adds autouse global-state isolation fixtures (aligned with test_smoke_harness) | `tests/test_smoke_cli.py` |
| R13 | #34 M3 | Clean up `import io` and `from io import StringIO` coexistence (unify to `from io import StringIO`) | `tests/test_pack_wiki_errors.py`, `tests/test_pack_wiki_parallel.py` |
| R14 | #34 M2 | AST-structure guard adds a "refactor must sync" warning comment | `tests/test_pack_wiki_errors.py` |
| R15 | #40 M1 | Drain timeout `5.0` extracted to `_DRAIN_TIMEOUT_S` constant | `tools/smoke_test/scenarios/_base.py` |
| R16 | #40 M2/M3 | Name `0x1000` as `PROCESS_QUERY_LIMITED_INFORMATION`; derive `pause(0.15)` from `_SEARCH_DEBOUNCE_S` | `tests/test_shell.py`, `tests/test_app_manual.py`, `tests/test_app_palette.py` |



Subagents must follow subagent-workflow §二 task-book discipline: only modify the exclusive listed files; use the verification command

`worktree .venv\Scripts\python.exe -m pytest <relevant file> -q`; report the change list + actual command results.

After the main agent reclaims, rerun its own-name tests (only accept on-disk results).



## III. Closure Registration (Unfixable / Maintaining Approved Tradeoffs, with Reasons)



| Source | Item | Registration Reason |
|---|---|---|
| #4 | Gitee Go 3.12 pipeline verification | Triggered by external infrastructure, not executable locally |
| #10 | PB5 three-terminal manual matrix | Requires real-device manual retest, not executable in an unattended session |
| #14 | logs.py bridge handler factory defined inline | textual lazy-loading hard constraint (top-level `import textual` in module violates R12 import surface), the only viable implementation shape |
| #9 | scrollbars replicate upstream 1/8 algorithm | Intentional replication + `tests/test_scrollbars.py` regression guard, not a defect |
| #11 | textobjects unbounded scan | Bound to an already-approved deviation record: a truncation cap would silently mismatch deeply nested pairs (correctness > performance) |
| #18.3.2 | vsc paste read-only silent return | Conflicts with the current explicit-throw contract, `test_paste_action_on_read_only_buffer_does_not_prime_register` already anchored; adoption would require overturning the contract first, not decidable this round |
| #25 | G9-3 `closes_block` not wired / G9-2 mean baseline | Experimental seam already marked (docstring); mean baseline is a deliberate choice in the review's self-assessment (500× margin) |
| #31 | R-09/R-10/R-13 accepted as risk | Fix methods conflict with settled semantics (R-05 drain invariant / `translate_via_cmd` public signature), retained with rationale |
| #33 | O-1 shell=True grandchild process / O-2 kill-resistant thread leak | Process group / Job Object belong to a selection-change-level engineering effort, registered separately (O-3 docstring precision merged into R12's file and handled incidentally) |
| #7 | Input-thread broad except residue suggestion | `log.exception` already captures the stack; tension between UI notification/reset drive and stock-replication baseline, maintain pending upstream alignment |
| #35 | A12 plugin event subscription / A19 sprites merge | New feature development / role count below evaluation threshold, original registration still valid |



## IV. Wrap-up



1. Gates: pyright 0 + `pytest tests/ -q` all green + 28+ architecture cases + coverage `--cov-fail-under=75` + smoke.

2. Backfill: `reviews/README.md` §一 updates each item's disposition status (including newly registered closure reasons); this plan §五 execution results;

   `overview.md` checkbox status.

3. Commit: split by theme into multiple `fix(...) / test(...) / refactor(...) / docs(...)` entries, English conventional.



## V. Execution Results Backfill (2026-10-09 Wrap-up)



### 5.1 Commit List (branch fix/closure-sweep, worktree ../yate-closure-sweep)



| Commit | Content | Corresponding Item |
|---|---|---|
| ac70997 | fix(flows): saveas lift immediately after write | R1 (#16.1) |
| 0882770 | fix(commands): ex args strip before stripping quotes | R2 (#26) |
| 03613ff | fix(view): explorer theme switch in-place re-label | R3 (#8) |
| b368f1c | fix(syntax): blocked-build warning unified to %r | R4 (#16.3) |
| c88074f | refactor(session): split invariant ValueError | R5 (#23.1) |
| 9f8cb42 | fix(actions): cut deletes before writing register + read-only regression | R6 (18 round #1) |
| bb278fd | perf(view): diff line expansion pre-truncated by visible window | R8 (#21.2) |
| c7503b7 | refactor(pack): pkg_path single source of truth | R10 (#23.2) |
| 577a26a | fix(changelog): tag ref NUL-separated parsing | R11 (#23.3) |
| a2b4f16 | refactor(smoke): _DRAIN_TIMEOUT_S constant | R15 (#40 M1) |
| cef2fdb | test(wiki): io import unified + refactor guard warning | R13/R14 (#34) |
| daf7183 | test(smoke): CLI test theme isolation fixture | R12 (#30 M3) |
| d9d8422 | test: win32 constant naming + debounce pause derivation | R16 (#40 M2/M3) |
| 7781cf7 | test(arch): nested App[Any] guard + tools size guard + rule sync | R9 + plan-b S2 |
| d0e6cc6 | docs(wiki): interruption path note declaration + emit line-break precision | F-O + O-3 |



### 5.2 Gate Measurements (Executed by Main Agent Personally, All Exit Codes 0)



| Gate | Result |
|---|---|
| pyright yate/ tests/ tools/ pack/ | 0 errors / 0 warnings / 0 informations |
| pytest tests/ -q | All green (0 failures) |
| pytest tests/ --cov=yate --cov-branch --cov-fail-under=75 | Coverage **91.41%** |
| tools.smoke_test run | **107/107** scenarios, 1286/1286 checks, exit 0 |
| Negative drill 1 (R9) | Nested `"list[App[Any]]"` captured by guard (temp file :3) |
| Negative drill 2 (S2) | After removing exemption, size guard captured `tools/pack/wiki.py` (1487) |



### 5.3 Deviation-from-Plan Record



1. **Specified model unavailable**: DeepSeek-V40-Pro / GLM-5.3-Flash could not be satisfied—runtime has no model-selection capability; planning and execution were carried by the current session, declared to the user.

2. **R7 (#21.3 @override) reversed**: pyright strict empirically shows `Screen` / `Tree` base classes have no same-named `on_mount` / `on_unmount` hook, so `@override` is illegal (4 × reportGeneralTypeIssues); re-review conclusion changed to "review misjudgment, maintain status quo", backfilled into reviews/README #21 line.

3. **plan-b S1 reversed**: Re-measuring the exemption list line count (splitlines basis) proved the original list correct; the "line count stale" was a false positive from the initial scan where `Measure-Object -Line` doesn't count empty lines; buffer.py maintains exemption.

4. **R11 substep no target**: test_changelog_tool.py verified via grep that monkeypatch injects TagRef at the function boundary, with no forged raw lines to modify; subagent truthfully reported zero changes, accepted.

5. **R16-M3 narrowed**: Of the 4 `pause(0.15)` occurrences, only 1 is search debounce (test_app_manual:295); the other 3 have different wait semantics, kept as-is per the "verify each individually" instruction.

6. **Subagent retry**: First round 2 coder spawns aborted by runtime (code=10003); per subagent-workflow §五.4 switched to plan-executor role and retried once, both batches successfully reclaimed (104 passed / pyright 0; 1 timing flake rerun excluded); main agent reran its own-name full pytest re-review, passed.

7. **Maintained registrations**: The 11 groups listed in §三 are maintained per their registration reasons (the applicable set of "except unfixable"), and have been publicly deployed in a note section at the tail of reviews/README.md §一.
