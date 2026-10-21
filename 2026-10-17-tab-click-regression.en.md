# 2026-10-17 tab click document switching regression (user-reported)

- Report: 2026-10-17, user's original words: "found a regression; after full mouse-click support was added, clicking a tab could switch documents, but now it can't."

- Disposition: [`../documents/tab-click-regression-review-fixes-plan.md`](../documents/tab-click-regression-review-fixes-plan.md)

  (branch `fix/tab-click-switch`, worktree `../yate-tab-click-switch`)

- Form: **read-only facts document** (records only findings and verification conclusions; no fix schedule)

## I. Symptoms and Environment

- Symptom: Clicking a document tab in the top tab row does not switch the document (the rendered frame stays on the old document; the tab highlight does not move).

- Environment: Real Windows terminal (ConPTY + Windows Terminal), default chord driver (`key_protocol != "legacy"`).

- Baseline: master `050f16f` (the regression reproduces under headless pilot; unrelated to the terminal).

## II. Evidence (verified by main agent)

1. **Component and wiring are sound**: `TabBar.on_mouse_down` (`chrome.py:147`) calls back `on_activate` after a hit on `_regions`; probe confirmed `app.screen.get_widget_at(tab screen coords)` returns `TabBar`; after pilot clicks the tab directly, `session.index` switches correctly.

2. **Render-level reproduction (controlled experiment, three documents alpha/bravo/charlie)**: after clicking the a.txt tab, `session.index=1` and `panes.active_view`'s buffer is already a.txt, **but `app.screen._compositor.render_strips()` still shows charlie in its frame**; switching to the keyboard path `cycle_tab(1)` then correctly shows bravo ⇒ "the model switched, but the frame didn't refresh."

3. **Path difference (root cause)**: the keyboard path `cycle_tab` ends with a set of switch finalization (`session.reset_search()` + `completion.close()` + `_refresh_ui()`, see `yate/flows/document_flows.py`), but **the tab-click path `activate_doc` lacks this finalization**; `_open_document` (`:e` / explorer open) also goes through `activate_doc`, but its following `_after_open()` includes `_refresh_ui` as a fallback ⇒ **tab click is the only switch path missing finalization**, which exactly matches the symptom "only tab click is broken."

4. **Exclusions** (all verified non-causes): the `support_mouse` gate (defaults to True, only `:set` can disable it), `mouse_flows` dispatch (only affects EditorView), PaneHost split-bar dragging (only `stop()`s when the split bar is hit), `a01ef20`'s `+N` overflow refactor (equivalent region accounting), `e1181f8`'s cell-width memo (pure-function equivalent), the chord driver `record_key_override` (only intercepts ctrl/alt; mouse SGR transparently-passed characters are unaffected).

## II.5 Commit Archaeology: no single commit "removed the refresh"; the defect is a latent defect + scroll masking

User asked "which commit caused this"; archaeology conclusion (commits checked one by one + masking mechanism demonstrated):

| Time | Commit | Fact |
|---|---|---|
| 2026-09-12 | `ecadd41` (introduces pane model Leaf/Split/ViewState) | `show_doc`/`apply_doc` **never contained** an explicit refresh from the start; redraw relied entirely on the watcher side effect of `view.scroll_to(...)` at the end of `apply_doc` |
| Textual semantics | version pin unchanged since initial commit | the non-animated branch of `_scroll_to` only triggers the watcher → refresh when the **scroll position actually changes**; returns silently if unchanged |
| 2026-09-29 | `0cff320` (flows extraction) | moved the finalization-less `activate_doc` as-is (`0cff320^` verified, function body has no refresh) |
| 2026-10-08 | `84e27f9` (mouse feature merged) | `activate_doc` still had no finalization (function body verified at the time); path-by-path patching began here: `cycle_tab` got finalization, `_after_open` got `_refresh_ui` |
| 2026-10-16 | `bc690ba` | the newly added reveal path (`reveal_match`) **separately** patched in `self.refresh_ui()` — yet another path-by-path patch for the same gap; tab click still uncovered |

**Masking mechanism demonstrated** (in fix-removed state, probe `probe_scroll_mask.py`):

- New and old documents have **different scroll positions** (c.txt scrolled to bottom, then click a.txt) → frame correctly shows alpha — the click "looks normal" (the `scroll_to` position change triggers the watcher refresh);

- New and old documents have the **same scroll position** (both at the top of the file) → frame stays on charlie — the click "has no effect."

Therefore: **there is no "some commit removed the refresh"**; the defect has been latent since the pane model was introduced (`ecadd41`), and "switchable / not switchable" depends on whether the new and old documents' scroll positions differ (long-file browsing usually differs → masked; newly opened short files are both at the top → manifests).

The fix consolidated the finalization into `_after_activate()` shared by all switch paths; redraw no longer depends on scroll side effects; the render-level regression case (equal scroll position scenario) permanently pins this behavior.

## III. Conclusion

- Severity: **MAJOR** (core interaction regression; model and render inconsistent).

- Root cause: `activate_doc` lacks the switch finalization of `cycle_tab`; the tab-click path does not schedule a redraw after switching the model.

- Fix: the finalization is extracted into `document_flows._after_activate()`, shared by both `activate_doc` and `cycle_tab`; added a render-level regression case (`tests/test_app_textual.py::test_tab_click_switches_the_rendered_document`, negative drill: after removing the finalization the case fails, after restoring it passes).

- Gate final state (run by main agent): `pyright yate/ tests/ tools/` 0/0/0 (exit 0); full `pytest tests/ -q --cov --cov-fail-under=75` **91.95%** (exit 0).
