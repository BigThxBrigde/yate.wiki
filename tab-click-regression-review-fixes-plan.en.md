# tab-click-regression-review-fixes-plan

- Source: [`../reviews/2026-10-17-tab-click-regression.md`](../reviews/2026-10-17-tab-click-regression.md)

  (Regression reported by user on 2026-10-17: after full support for mouse click events was added, clicking a tab could no longer switch documents)

- Branch / worktree: `fix/tab-click-switch` / `../yate-tab-click-switch` (created from master `050f16f`,

  sandbox `.venv` rebuilt and self-verified to point to this worktree)

- Date: 2026-10-17

- Status: **Approved for execution** (user instruction "create branch and worktree, register and fix")

- Sole authoritative source: this plan + [`../reviews/2026-10-17-tab-click-regression.md`](../reviews/2026-10-17-tab-click-regression.md)

  - All 8 rule documents under [`../rules/`](../rules/) (each read in full before drafting)

## I. Goals and Non-Goals

**Goal**: Make **every** document-switching path (tab click / `:bn` / `gt` / reveal jump) complete the same switching teardown

(clear the old document's search highlights, close the completion popup, refresh the UI), fixing the regression where

"the rendered frame does not follow after a tab click"; and add a pilot render-level regression test case.

**Non-Goals**: Do not touch TabBar hit-testing and rendering implementation (`chrome.py` verified defect-free); do not touch the mouse event pipeline

(`support_mouse` gate / `mouse_flows` / PaneHost splitter drag verified defect-free); do not add new architecture rules.

## II. Investigation and Evidence (tested by the plan author, 2026-10-17)

| Evidence point | Test | Conclusion |
|---|---|---|
| Component hit-testing | `TabBar.on_mouse_down` (`chrome.py:147`) hits via `_regions` and calls back `on_activate`; probe confirmed `app.screen.get_widget_at(label screen coordinates)` returns `TabBar` | Component and wiring defect-free |
| `TabBar` wiring | `editor.py:184` `TabBar(ed.session, ed.document_flows.activate_doc, id="tabbar")` | Click goes through `activate_doc` |
| Mouse pipeline | `app.py:241` gate only drops when `support_mouse=False` (default True, `config.py:153`); `mouse_flows.handle_view_mouse` only affects EditorView; `panes.py:639` splitter drag only `stop()`s when the splitter is hit | Not the cause |
| Headless reproduction (control) | pilot three documents (alpha/bravo/charlie): after clicking the a.txt tab, `session.index=1`, active view buffer already a.txt, **but `render_strips()` frame still shows charlie**; after `cycle_tab(1)` the frame correctly becomes bravo | **Regression reproduced**: model switched, frame not refreshed |
| Path difference | `cycle_tab` ends with `reset_search() + completion.close() + _refresh_ui()`; `activate_doc` has no such teardown; although `_open_document` also goes through `activate_doc`, it has `_after_open()` (which contains `_refresh_ui`) as a fallback afterward | **The only switch path missing teardown = tab click** |
| Fix verification | After adding `_after_activate()` to `activate_doc`, rerunning the probe: frame shows alpha after click, bravo after cycle; new regression test passes in fixed state, and the negative drill (removing the teardown) yields `1 failed`, then reverted | Fix effective and test has teeth |

## III. Alternatives and Rejection Reasons

- **Option A (adopted)**: Extract the switch teardown into `document_flows._after_activate()`, shared by both `activate_doc` and `cycle_tab`. Reason: all switch paths behave consistently; the flow layer is the sole owner of the "switch document" responsibility; minimal change (1 new private method + 2 call sites).

- **Option B (rejected)**: Only wrap a refresh at the `TabBar` wiring (`editor.py:184` replaced with a teardown-carrying lambda). Rejection reason: reveal jumps (`editor.py:779`) and any future switch entry points would drift again; hiding the teardown inside the wiring violates the ownership of "flow owns the switch responsibility".

- **Option C (rejected)**: Patch `panes.apply_doc` to add the refresh. Rejection reason: `apply_doc` is a pane state operation; clearing search highlights and closing completion are flow responsibilities of document switching; and `panes.py` has had zero changes since the mouse feature was merged (84e27f9), so touching it here widens the verification surface.

## IV. Step-by-Step Implementation and Execution Log (executed)

| Step | Content | Result |
|---|---|---|
| Step 1 | Add `_after_activate()` (`reset_search` + `completion.close` + `_refresh_ui`) at the end of `document_flows.activate_doc`; change `cycle_tab` to reuse the shared teardown | Done |
| Step 2 | Regression test `tests/test_app_textual.py::test_tab_click_switches_the_rendered_document` (rendered frame assertion: `render_strips()` + `wait_until`, covering both click and keyboard paths) | Done |
| Step 3 | Negative drill: temporarily remove the teardown call in `activate_doc` → new test `1 failed` (exit 1) → reverted to pass | Done |
| Step 4 | Full gate (see §V) | All green |

## V. Acceptance Commands and Gate Results (run by main agent)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/test_app_textual.py -q -k "tab_click"

.venv\Scripts\python.exe -m pytest tests/ -q --cov --cov-fail-under=75

```

| Gate | Result |
|---|---|
| `pyright yate/ tests/ tools/` | 0 errors / 0 warnings / 0 informations, exit 0 |
| New regression test | Passed in fixed state; negative drill FAILED (exit 1) then reverted |
| `pytest tests/ -q --cov --cov-fail-under=75` | Fully passed, coverage **91.95%**, exit 0 |

Note: The focus round had a single failure of `test_syntax_highlight_and_theme_switch`, rerun twice per `subagent-workflow.md` §III.3, both passed, judged as a timing flake, no assertion changed.

## VI. Risks and Rollback

| Risk | Mitigation / Rollback |
|---|---|
| Duplicate teardown on the `_open_document` path (end of `activate_doc` + the same-name call inside `_after_open`) | Both call sets are idempotent (reset/close/refresh), full test suite green; if simplification is desired, file a separate task |
| Completion popup closed on switch affecting scenarios that depend on the popup | Consistent with `cycle_tab`'s existing behavior (keyboard path has always done this) |
| Rollback | `git revert <sha of this step's commit>`; temporary changes from the negative drill were not committed |
