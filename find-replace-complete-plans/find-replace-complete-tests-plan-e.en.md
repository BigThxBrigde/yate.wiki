# plan-e: Integration Testing and Full Regression (wave-4)

> See [overview.md](overview.md) for the master plan. Wave: wave-4; depends on plan-a–d all

> being landed. Test files are not counted against the change criteria, but this wave is the **integration acceptance layer for cross-subplan behavior**.

## I. Inputs

- All deliverables of plan-a (engine primitives), plan-b (confirm loop), plan-c (Screen component),

  and plan-d (wiring), together with their in-wave tests (already green);

- This wave only supplements **cross-wave interaction** cases and negative paths; it does not repeat unit behavior already covered in-wave.

## II. Exclusive Change File List

| File | Action |
|---|---|
| `tests/test_app_find_replace.py` | Append post-wiring integration cases (plan-c created, plan-d appended 5; this wave continues appending, serial exclusive) |
| `tests/test_app_find.py` | Only patch gaps if plan-b cases have omissions (left untouched by default) |

## III. New Cases (detailed three-element spec)

Append to `tests/test_app_find_replace.py`:

| Case | Preconditions & Operations | Assertions |
|---|---|---|
| `test_project_replace_end_to_end_open_edit_replace` | tmp_path workspace with three files each containing needle; ctrl+h to open; enter find/replace; `a`; escape; before enter, first open file 1 | All files persisted correctly; opened file's buffer swapped and dirty; message contains replaced statistics |
| `test_project_replace_enter_jumps_to_match_row_col` | Single file with multiple lines and multiple matches; ctrl+h → enter → result area down to 2nd match → enter | Open document `buffer.cursor` == 2nd match `(row, end)`; view scrolled into view (visibility assertion after `reveal_cursor`) |
| `test_ctrl_h_from_search_prompt_state_recovers` | First `/needle` to enter live search (prompt active); escape; then ctrl+h | Screen opens normally; after closing, prompt behavior normal (no dangling `on_key` hook) |
| `test_f4_confirm_loop_then_ctrl_h_coexist` | F4 confirm loop halfway, exit with `q`; then ctrl+h to open Screen | Screen opens successfully; confirm state fields cleared (`_confirm_total == 0`) |
| `test_project_replace_readonly_open_doc_refuses` | read-only opened document contains needle + normal document; `a` | read-only document unchanged and readonly prompt appears; normal document replaced |
| `test_project_replace_regex_option_end_to_end` | File contains `a@x b@x`; `alt+r` to enable regex; find `(\w+)@x`, repl `\1`; `a` | Disk content `"a b"` (backreference per-match semantics consistent across three layers) |
| `test_unmatched_printable_keys_fall_through_in_screen` | Screen open, focus in result area; `press "z"` | No exception, no replacement, cursor unmoved (R10 fall-through) |
| `test_f4_no_matches_then_replace_all_still_works` | F4 enters unmatched query → warn; then F4 enters matched query → `a` | Second loop replaces normally (no residual state after warn) |

Negative paths (exception flows) are already covered by plan-b/c in-wave cases: read-only (one each in b, c),

binary/oversize (c), no workspace (d). This wave does not repeat them.

## IV. Verification Plan

| Target | Command | Pass Criterion |
|---|---|---|
| engine behavior & boundaries | `.venv\Scripts\python.exe -m pytest tests/test_project_search.py tests/test_editor_core.py -q` | exit code 0 |
| confirm loop full path | `.venv\Scripts\python.exe -m pytest tests/test_app_find.py -q` | exit code 0 |
| Screen + wiring integration | `.venv\Scripts\python.exe -m pytest tests/test_app_find_replace.py -q` | exit code 0 |
| architecture guards (31 cases + new files auto-faced this round) | `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | exit code 0 |
| full regression | `.venv\Scripts\python.exe -m pytest tests/ -q` | exit code 0 |
| type gate | `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | zero diagnostics |

Parts that cannot be automated (real terminal ctrl+h key sequence, theme switch visuals, `.gitignore`

deep directory behavior) are executed per the master plan §VIII manual checklist, with results recorded by the executor in the closing report.

## V. Risks and Rollback

- This wave does not change product code: defects exposed by integration cases that require rework belong to the corresponding wave (a–d) rework,

  handled via that wave's rollback path; this wave's own appended cases can be reverted independently.
