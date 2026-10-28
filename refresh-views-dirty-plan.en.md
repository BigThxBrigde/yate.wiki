# refresh-views-dirty-plan — on-demand dirty marking for `_refresh_views` (Gitee issue IKQQNQ)

- Source issue: <https://gitee.com/jermaine/yate/issues/IKQQNQ>

- Branch: `enh/refresh-views-dirty` (dedicated worktree, clean master baseline `4a20fc2`)

- Nature: enhancement (performance optimization), a leftover non-goal item after the conservative P3/P4 parts of the performance audit were merged

## I. Goals and Non-goals

**Goals**

1. `yate/editor.py`'s `_refresh_views` no longer unconditionally calls
   `content_changed()` on all pane views: **the active view is always
   refreshed**; **an inactive view is refreshed only when its document
   binding changes (doc identity) or `buffer.content_version` advances**.

2. Also clean up the double-marking of `reveal_cursor() + refresh()` inside
   `content_changed` (the trailing `self.refresh()` in `reveal_cursor` is
   removed, with repaint responsibility returned to the calling path).

3. Add a pilot counter test case: open documents A/B in two panes, type only
   in A, assert B's `refresh` count is 0 and A frames normally; existing
   `tests/test_app_render.py`, `tests/test_app_panes.py`,
   `tests/test_chrome.py` stay green.

4. Record the full list of dirty-marking sources in §IV of this plan and
   verify each item to prevent missing marks.

**Non-goals**

- Do not change Textual's frame-compositing mechanism, do not change the
  `render_line` rendering pipeline, do not touch the R9 (id freeze) / R10
  (single dispatch) guard surfaces;

- Do not touch the existing contracts of `TextBuffer.take_dirty_range`
  (consuming, highlighting-specific) and `dirty_range` (read-only peek,
  completion-specific);

- Do not implement LSP incremental sync / tree-sitter incremental parsing
  (already handled separately by IKQQNM / IKQQNO).

## II. Investigation Findings (file:line)

| Fact | Location |
|---|---|
| `_refresh_views` unconditionally `content_changed()` on all views | `yate/editor.py:745-752` |
| `handle_raw_key`: handled keys go through `refresh_ui()` (cursor movement also takes this path) | `yate/editor.py:880-898` (`:896`) |
| `after_pane_focus`: `refresh_ui()` after switching panes (new active view overwritten) | `yate/editor.py:1008-1011` |
| `content_changed` = `_update_virtual_size` + `reveal_cursor` + `refresh` | `yate/editor_view/editor.py:176-185` |
| `reveal_cursor` also calls `self.refresh()` at its end (double marking) | `yate/editor_view/editor.py:318` |
| `_apply_theme` → `content_changed` (theme broadcast explicit per view) | `yate/editor_view/editor.py:205-209` |
| `apply_doc` / `show_doc` / `document_closed` rebind leaf doc (incl. inactive leaves) | `yate/editor_view/panes.py:189-247` |
| LSP events explicitly `view.refresh()` on `all_views()` (not via `content_changed`) | `yate/flows/lsp_sync.py:79-93` |
| Highlight worker uses injected refresh callback (not via `content_changed`) | `yate/editor_view/highlighting.py:110-118,439,464` |
| Mouse path explicitly `content_changed()` per view | `yate/flows/mouse_flows.py:91,104,132` |
| Other callers of `reveal_cursor` always follow with a repaint | `yate/editor.py:975` (followed by `:981` refresh_ui), `yate/flows/prompt_flows.py:306` (followed by `:308` `self._refresh()`) |
| `content_version` monotonically increases; `mark_content_changed` for out-of-band buffer rewrites | `yate/editor_core/buffer.py:252-269` |
| `take_dirty_range` (consume) / `dirty_range` (peek) belong to highlighting and completion | `yate/editor_core/buffer.py:377-396` |
| Size guard: `editor.py` 1229 → 1238 lines (exempt list), `editor_view/editor.py` 670 lines after implementation (below 800 threshold) | `tests/test_architecture.py:341-347` (`SIZE_EXEMPT_FILES`, list only, no line-count assertion) |

## III. Alternative Approaches and Rejection Reasons

- **A (adopted) view-side version stamps**: `EditorView` records two private
  stamps `_painted_doc` / `_painted_version`, written only at the end of
  `content_changed()`; exposes read-only property `content_stale` (doc
  identity changed or version differs). L3 `_refresh_views` is unconditional
  for the active view, and the rest are gated by `content_stale`. Rationale:
  view-local repaints (scroll / highlight / LSP / mouse) do not advance
  `content_version`, so the stamp semantics are self-consistent; L3 needs no
  per-leaf shadow map; doc identity comparison naturally covers the rebinding
  from `show_doc` / `document_closed` (including inactive leaves).

- **B (rejected) L3 shadow map**: `dict[leaf_id, version]` in L3 — "last
  painted version" is decoupled from the view-local repaint path, dual-writes
  drift easily, and the map lifecycle must be maintained on view rebuild
  (split / rearrange); rejected.

- **C (rejected) dirty-range based dirty check**: the range gets consumed by
  the highlight worker via `take_dirty_range`, conflicting with the check;
  `content_version` is monotonic with no consumer and is sufficient; rejected.

- **D (rejected) skip inactive views entirely**: when two panes share the same
  document, the other pane would not update — a behavioral regression;
  rejected.

## IV. Dirty-marking Source List (hard acceptance requirement, verify item by item)

| # | Source | Current path | Behavior after gating |
|---|---|---|---|
| 1 | Keyboard editing (insert / delete / undo / redo / multi-cursor) | `handle_raw_key` → `refresh_ui` → `_refresh_views` → `content_changed` on all views | Active view unconditional; inactive view gated by version (shared-document viewers pass) |
| 2 | Pure cursor movement / visual selection | Same as #1 (no version advance) | Active view refreshes unconditionally, `reveal_cursor` as usual |
| 3 | Mouse (press / drag-select / double-click) | `mouse_flows` explicit `content_changed()` per view | Unchanged (explicit single view, not through gating) |
| 4 | Open / activate / switch tab (active leaf) | `document_flows` → `refresh_ui` | Active view unconditional |
| 5 | Document rebind into inactive leaf (`document_closed` / `target_leaf` open) | `refresh_ui` full chain | doc identity gate passes → repaint + `_update_virtual_size` |
| 6 | Split / close window / `:only` / switch focus | `panes` structural ops + `after_pane_focus` → `refresh_ui` | New view mount→`_apply_theme`→`content_changed` (writes stamp); new active view unconditional |
| 7 | Theme broadcast | `theme.subscribe` → per-view `_apply_theme` → `content_changed` | Unchanged (explicit per view, writes stamp) |
| 8 | LSP status / diagnostic events | `lsp_sync.on_event` → `all_views()` explicit `view.refresh()` | Unchanged (explicit, neither writes nor needs to write stamp — version unchanged) |
| 9 | Highlight worker produces tokens | `highlighting.py` injected refresh callback | Unchanged (same as #8) |
| 10 | Extension out-of-band buffer rewrite | `mark_content_changed` advances version, next `refresh_ui` | Version gate passes |
| 11 | Completion / `:line-number` jump after insertion | `prompt_flows` explicit `reveal_cursor()` + `self._refresh()` | After `reveal_cursor` drops inner refresh, covered by `self._refresh()` |
| 12 | Project search locate | `editor.py` `reveal_match`: `reveal_cursor()` + `refresh_ui()` | Same as above, covered by `refresh_ui` |
| 13 | Window resize | Textual `Resize` → `on_resize` → `_update_virtual_size` + refresh | Unchanged |
| 14 | which-key / terminal / status bar / chrome | Independent widgets, not through views | Unchanged |
| 15 | Extension out-of-band rewrite with **no subsequent** `refresh_ui` (`mark_content_changed` + `api.message` / `api.actions.run` neither repaints view) | No repaint trigger | Inactive pane waits for next `refresh_ui` to become visible — existing master behavior (not a regression from this gate); version gating guarantees the next `refresh_ui` will pass the affected pane |

```mermaid

flowchart TD

    KEYS["handle_raw_key (handled key)"] --> RUI[refresh_ui]

    DOC["document_flows 打开/切换"] --> RUI

    PANE["after_pane_focus 切窗格"] --> RUI

    RUI --> RV["_refresh_views (gated)"]

    RV -->|"active view: always"| CC[content_changed]

    RV -->|"inactive view"| STALE{"content_stale?"}

    STALE -->|"doc identity or version changed"| CC

    STALE -->|"unchanged"| SKIP["skip (no repaint)"]

    CC --> UVS[_update_virtual_size]

    CC --> REVEAL[reveal_cursor + refresh once]

    MOUSE["mouse_flows"] -->|"explicit"| CC

    THEME["theme broadcast"] -->|"explicit"| CC

    LSP["lsp_sync.on_event"] -->|"explicit view.refresh"| V[EditorView]

    HL["highlight worker"] -->|"injected refresh"| V

```

## V. Step-by-step Implementation

### S1 View-side dirty-marking API (`yate/editor_view/editor.py`)

- Input: §II / §IV of this plan.

- Changes:

  1. `__init__` adds private stamps `self._painted_doc: Document | None = None` and
     `self._painted_version: int = -1`;

  2. `content_changed()` writes both stamps at its end (`self.leaf.doc` / current
     `self.buffer.content_version`);

  3. `reveal_cursor()` removes the trailing `self.refresh()` (all three callers
     are followed by a repaint, see §II); docstring updated to state repaint
     belongs to the calling path;

  4. Add read-only property `content_stale -> bool`:
     `self.leaf.doc is not self._painted_doc
     or self.buffer.content_version != self._painted_version`, docstring
     explaining the gating semantics (L3-specific query, read state without an
     operation method).

- Output: on-demand dirty-marking query on the L2 side.

- Acceptance command: `.venv\Scripts\python.exe -m pyright yate/editor_view/editor.py`

### S2 Scheduling-side gating (`yate/editor.py`)

- Input: `content_stale` from S1.

- Change: rewrite `_refresh_views` so the active view calls `content_changed()`
  unconditionally; the remaining views call `content_changed()` only when
  `content_stale`. Docstring explains the gating semantics and that the
  `refresh_ui` full-entry path is retained (§IV #8/#9 explicit paths do not go
  through this gate).

- Output: multi-pane only repaints panes whose content changed.

- Acceptance command: `.venv\Scripts\python.exe -m pyright yate/editor.py`

### S3 Tests (`tests/test_app_panes.py`)

- Input: S1 / S2 output; reuse `pane_root` fixture and the split-window
  precedent of `test_vsplit_with_file_and_only`, and the monkeypatch counting
  precedent of `test_app_render.py:93-97`.

- New test cases:

  1. **Counter test case (issue acceptance criterion)**: two documents in two
     panes (A/B two files, `filetype` plain text), first wait for B's mount-time
     highlight worker to settle (there may be an explicit `refresh` within the
     debounce window), clear the counter then type only in A → assert B's
     `refresh` count is 0, A's count > 0 and the buffer content contains the
     typed character; switch to B and type → B refreshes normally.

  2. **Shared-view test case**: two panes on the same document, edit A → B also
     refreshes (version gate passes).

  - Settling means: multiple rounds of `pilot.pause()` / `wait_until` stable
    predicate; if still flaky, monkeypatch the highlight debounce constant to 0
    (real sleep assertions forbidden per `python-coding-style.md` §4.7).

- Existing regression: `tests/test_app_render.py`, `tests/test_app_panes.py`,
  `tests/test_chrome.py` all green.

- Acceptance command:

  `.venv\Scripts\python.exe -m pytest tests/test_app_panes.py tests/test_app_render.py tests/test_chrome.py -q -n auto`

### S4 Rule-text line-count backfill (`.trae/rules/architecture-boundaries.md`)

- Change: after S1/S2 land, measure the new line count of `yate/editor.py` and
  update the one-line retest count in the §III.7 exemption note (plain-text
  sync, guard set unchanged).

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q`
  all green (37 cases not reduced by this task).

### S5 Closing gate (main agent in person, outside executor scope)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/ pack/

.venv\Scripts\python.exe -m pytest tests/ -q -n auto

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov-branch -n auto

.venv\Scripts\python.exe -m tools.smoke_test run --jobs 4

```

- Coverage: repo gate `--cov-fail-under=75`; issue requires no less than 92%
  (current baseline); backfill §VI with the measured value.

## VI. Execution Log (backfill area)

- [x] S1 view-side API: results and measured numbers

  `yate/editor_view/editor.py`: `__init__` adds `_painted_doc: Document | None = None` /
  `_painted_version: int = -1` (around :130-134); `content_changed()` writes both
  stamps at its end; `reveal_cursor()` removes trailing `self.refresh()` and
  declares in its docstring that repaint belongs to the calling path; adds
  read-only property `content_stale -> bool` (doc identity + version compare).
  Acceptance `pyright yate/editor_view/editor.py` → `0 errors` (exit 0).

- [x] S2 scheduling-side gating: results

  `yate/editor.py` `_refresh_views` rewritten: active view unconditional
  `content_changed()`, the rest gated by `content_stale`; docstring states §IV
  #8/#9 explicit paths do not go through the gate. Acceptance
  `pyright yate/editor.py` → `0 errors` (exit 0).

- [x] S3 tests: new case names, regression results

  Added (`tests/test_app_panes.py`):

  `test_inactive_pane_skips_refresh_while_typing_elsewhere` (two documents two
  panes, monkeypatch `_HIGHLIGHT_DEBOUNCE_S = 0.0` to zero debounce +
  wait_until highlight settle, type in A B refresh count 0, A > 0; switch to B
  and type B refreshes normally — issue acceptance criterion),
  `test_shared_document_refreshes_every_showing_pane` (`sp` shared same
  document, edit A B version gate passes and syncs refresh). Helpers
  `_view_for_path` / `_tracked_refresh`.

  Regression: `pytest tests/test_app_panes.py tests/test_app_render.py tests/test_chrome.py -q -n auto`
  → 56 passed, exit 0.

- [x] S4 rule line-count backfill: before/after line counts

  `yate/editor.py` 1229 → **1238 lines** (guard口径 `splitlines()`),
  backfilled into `architecture-boundaries.md` §III.7 editor.py exemption note.

  `pytest tests/test_architecture.py -q` → 37 passed (count 37), exit 0.

- [x] S5 gate (main agent measured 2026-10-27, unified parallel口径):

  `pyright yate/ tests/ tools/ pack/` → `0 errors` (exit 0);

  `pytest tests/ -q -n auto` → exit 0 (all green, 9 skip consistent with baseline);

  `pytest tests/test_architecture.py -q` → 37 passed (exit 0);

  `pytest tests/ --cov=yate --cov-branch -n auto` → TOTAL **92.33%**

  (repo gate 75% met, issue-required 92% baseline met; exit 0);

  `tools.smoke_test run --jobs 4` → **117/117 scenarios, 1407/1407 checks**

  (exit 0).

- Deviation log: none (any deviation during execution must be registered here with measured evidence)

### Review record (code-review-expert R1, 2026-10-27)

- Conclusion: **mergeable** — 0 blocker / 0 major / 3 minor. Reviewer
  independently re-verified measurements: full 3151 tests / 9 skip / exit 0,
  pyright 0/0/0, architecture 37 passed.

- minor 1 (fixed): plan §II `editor_view/editor.py` line count drift 643 → 670,
  backfilled in this review pass.

- minor 2 (fixed): plan §IV added #15 line — the path where an extension's
  out-of-band rewrite has no subsequent `refresh_ui`; judged by the reviewer as
  existing master behavior (likewise does not trigger view repaint), a
  documentation addendum rather than a code change. Fix wave F1 further adds a
  "repaint timing" note in the extension manual (bilingual): changes outside the
  dispatch path only show on the next repaint trigger, `mark_content_changed()`
  only syncs the cache and does not itself trigger a repaint.

- minor 3 (fixed, F1 wave): counter refactored into a `_counting_refresh`
  window-scoped contextmanager — counts within the `with` block and restores the
  original method on exit, eliminating nesting and cross-window leakage;
  preserves strict refresh counting semantics (issue acceptance requires B's
  refresh count to be 0). Fix-wave measured: pyright full 0 errors (exit 0),
  `pytest tests/test_app_panes.py tests/test_app_render.py tests/test_chrome.py -q -n auto`
  56 passed (exit 0), architecture 37 passed (exit 0).

- Reviewer disclosure: under parallel runs, 1 hex-color class flake (present in
  main, unrelated to this change, passed on serial rerun); main agent's full
  parallel run exit 0 did not reproduce it.

## VII. Risk List and Rollback

- **Missing mark → stale screen (primary failure mode)**: verify §IV list item
  by item + S3 counter and shared-view cases + three existing render regression
  suites + S5 full gate as backstop;

- **Inactive pane `virtual_size` invalidation**: doc rebind goes through identity
  gate, line-count change goes through version gate (structural line add/remove
  always `_note_dirty` and advances version), both covered;

- **Gate too strict, harming explicit paths**: §IV #3/#7/#8/#9 are all explicit
  paths not going through `_refresh_views`, untouched by the change;

- **Rollback**: single-branch sequential commits, just `git revert` the
  corresponding commit, no data migration.

## VIII. Execution Waves

S1 → S2 → S3 serial (tests depend on the implementation API), S4 after S1/S2
land; a single `plan-executor` runs S1-S4 sequentially, S5 gate closed by the
main agent in person.
