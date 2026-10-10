# support-mouse Master Plan (Gitee issue IKJRFK: Comprehensive Mouse Operation Support)


Main task: Enable comprehensive mouse operation for yate — available regardless of vsc/vim keymap; yaterc adds a new `support_mouse` boolean switch (when disabled, no mouse interaction is responded to at all); support single-click, double-click, drag selection (including pane drag resize); tabbar / explorer / statusbar / terminal / command line / scrollbar / buffer text area all have corresponding mouse responses.


The plan consists of 5 sub-plans, written to disk in this directory; this document is the master plan (the sole basis for wave scheduling).


## I. Investigation Findings (all verified within the worktree; line numbers are based on HEAD f8d0aa9)


### Configuration Pipeline


- Option whitelist `KNOWN_OPTIONS`: `yate/config.py:34-38`; `YateConfig` fields `yate/config.py:122-173`; `:set` option table `SET_OPTION_SPECS` `yate/config.py:259-309` (the boolean parser `_parse_bool_option` already exists at `yate/config.py:250-252` and can be reused).
- rc extraction `_extract_options`: starting at `yate/yaterc.py:552`; boolean template follows the `show_hidden` branch (`yate/yaterc.py:619-626`); `load_config` `yate/yaterc.py:127-190`; CLI loading (N30 callback injection) `yate/cli.py:319-323`; resolved startup log `yate/cli.py:344-349`; `YateApp.__init__` receives config `yate/app.py:85-100`.
- Bilingual manual option table: `yate/docs/yaterc.en.md:65-87` (zh.md is paired).


### Existing Mouse Surface


- TabBar click to switch tabs: `yate/editor_view/chrome.py:119-128` (`on_mouse_down` calls `event.stop()` after hitting `_regions`).
- Scrollbar: `meta={"@mouse.down": ...}` preserves Textual drag semantics at `yate/editor_view/scrollbars.py:60-74`; the built-in grab/scroll requires no changes.
- Terminal only forwards the wheel: `yate/editor_view/terminal.py:268-276`; `TerminalView` `can_focus = True` (`yate/editor_view/terminal.py:72-75`) but has no click-to-focus.
- Screensaver MouseMove response: `yate/editor_view/screensaver.py:323-335` (preserved as-is).
- **Zero mouse implementation in the text area**: `EditorView` (`yate/editor_view/editor.py:123`, a ScrollView subclass) has no `on_mouse_*` handler at all; the only `MouseDown` consumption point in the entire codebase is at chrome.py:119.
- keymaps have zero association with the mouse, and there is no disable mechanism either — the current state is "no mouse pathway" rather than "disabled".


### Text-Area Coordinate and Selection Mapping Essentials


- Render geometry: `render_line` locates the buffer row at `y + scroll_offset.y` (`yate/editor_view/editor.py:625`), manages horizontal `scroll_col` internally (`editor.py:167/681`), and the text window origin = `_gutter_w()` (`editor.py:612/681`).
- Reverse mapping already exists: `cell_to_char` (`yate/editor_view/theme.py:780-790`, tab/wide-character aware) — mouse x → character column needs no new algorithm.
- Cursor/selection write path: `TextBuffer.set_cursor(pos, select=False)` (`yate/editor_core/buffer.py:327-342`, with complete clamp+anchor semantics, also used by keymaps); `anchor/cursor` is the selection state (buffer.py:292-321); keyboard selection (shift+arrows / v mode) ultimately all land on `set_cursor(..., select=True)`. **The mouse should reuse the same path**; do not create a separate selection state.
- Pure word-boundary functions already exist: `_is_word` / `prev_word_start` / `word_end` (`yate/editor_core/buffer.py:46-79`) — double-click word selection only needs one combined `word_span` function.
- vim mode machine: `VimMode` enum, `self.mode` (`yate/keymaps/vim.py:98`), visual entry at `vim.py:586-593`; missing a public method to "exit visual on click".


### Pane Model and Separator Shape


- The separator is **not an independent widget**: `PaneHost._build` (`yate/editor_view/panes.py:489-501`) nests leaves using `Vertical/Horizontal` containers; the separator line is the child widget's CSS border class `pane-sep-h` (border-bottom) / `pane-sep-v` (border-right) (`yate/resources/pane-host.tcss:15-20`, only attached to the preceding child of each pair).
- Keyboard resize: `PaneManager.resize` (`yate/editor_view/panes.py:381-404`) + `find_axis_split` (`yate/session.py:356-374`); constants `MIN_FRACTION=0.12` / `RESIZE_STEP=0.08` (`yate/session.py:230-233`); fraction applied back to the widget tree via `PaneHost.apply_sizes` (`yate/editor_view/panes.py:552-569`).


### Textual 8.2.8 Runtime Facts (verified against the actual .venv installation)


- `Click.chain`: consecutive click counter, 2=double-click 3=triple-click (`textual/events.py:641,674`); chain is synthesized by `App.on_event` on MouseUp (`textual/app.py:4086-4117`).
- Drag capture: `Widget.capture_mouse()` / `release_mouse()` (`textual/widget.py:4614/4624`) — after capture, MouseMove keeps being delivered to the capturing widget.
- **App.on_event is the only forwarding point for unforwarded mouse events** (`textual/app.py:4060-4082` `self.screen._forward_event(event)`) — this is where the `support_mouse=false` global gate lands; yate's `YateApp.on_event` already overrides this hook (`yate/app.py:223-235`).
- Tree has built-in click-to-select (`textual/widgets/_tree.py:1453 _on_click`), Input has built-in click-to-position-cursor — the click behavior for explorer and command line is obtained for free.
- Pilot test surface: `mouse_down` / `mouse_up` / `click` / `double_click` / `hover` (`textual/pilot.py:100,147,192,251,349`); the move step uses `_post_mouse_events` (pilot.py:383, the underlying mechanism shared by the public methods).
- The terminal emulator has **no mouse tracking** (grep for 1000/1002/1006 inside `yate/editor_term/` yields zero hits): programs inside the terminal never request mouse events, so yate's click/wheel has no capture conflict.


## II. Goals and Non-Goals


### Goals


1. Full chain for the `support_mouse` config option: yaterc → `YateConfig` → `:set` table → bilingual manual → startup log.
2. Buffer text area: single-click to move cursor (including gutter click clamped to column 0), left-button drag to select, double-click to select word, triple-click to select line, shift+click to extend selection, click to focus/activate pane.
3. vim mode coordination: correct click and selection semantics under normal/visual/insert (visual click exits back to NORMAL; insert click stays INSERT; drag = character selection).
4. Pane drag resize: hold and drag the separator border, fraction updates in real time (clamped at `MIN_FRACTION`).
5. Other components: terminal click-to-focus; explorer click-to-open (built-in); command line click (built-in); tabbar/scrollbar/screensaver kept as-is.
6. `support_mouse=false` global gate: a single App-layer entry point drops all MouseEvents.
7. Architecture guard: register the new flows module + gate guard test cases.


### Non-Goals


- statusbar / breadcrumbs click actions (presentational elements with no interaction semantics; a click landing on nothing is the intended design behavior; the issue's "corresponding mouse response" is satisfied by "clickable areas all have semantics or explicitly land on nothing", rationale in plan-d §II).
- TabBar double-click to close, middle-button to close tab.
- Mouse forwarding for applications inside the terminal (DECSET 1000/1002/1006): the emulator does not support it, and there is no requesting side either.
- Mouse enhancements inside the diffview pop-up.
- Cursor styles (e.g., changing to a cross on hover) and hover tooltips.
- Edge auto-scroll during drag (cursor clamping already guarantees staying in bounds).


## III. Default Value and Disable Semantics (decided)


- **Default `True`**: mouse support is a purely additive capability; Textual apps enabling mouse by default is an ecosystem convention; turning it off is an explicit opt-out for vim veterans / ssh scenarios.
- **Disable semantics = complete silence**: `YateApp.on_event` drops all `MouseEvent` before Textual forwards them (including built-in widget scrollbar drag, Tree click, screensaver MouseMove, terminal wheel). Rationale:
  1. The most direct implementation of "no mouse interaction is responded to when disabled" is zero events arriving;
  2. The mouse handling of Textual's built-in widgets (ScrollBar/Tree/Input) is inside the framework; a per-component gate is both incomplete and requires checks buried in every component;
  3. A single entry point = one guard + one guard test.
- Cost: auxiliary interactions like wheel-scrolling the terminal history are also disabled — an explicit choice by the rc author, which is acceptable.


## IV. Sub-Plan Index and Wave Table


| Sub-plan | Topic | Exclusive files (under yate/) | Wave |
|---|---|---|---|
| `support-mouse-config-plan-a.md` | `support_mouse` config pipeline | `config.py` `yaterc.py` `cli.py` `docs/yaterc.en.md` `docs/yaterc.zh.md` | wave-1 |
| `support-mouse-pane-resize-plan-b.md` | Pane drag resize | `editor_view/panes.py` | wave-1 |
| `support-mouse-text-area-plan-c.md` | Text-area mouse + keymap coordination | `editor_view/editor.py` `flows/mouse_flows.py` (new) `editor.py` `keymaps/vim.py` `editor_core/buffer.py` `tests/test_architecture.py` (registration) | wave-2 |
| `support-mouse-components-plan-d.md` | Other-component mouse | `editor_view/terminal.py` | wave-2 |
| `support-mouse-gate-plan-e.md` | Global gate + architecture guard + wrap-up | `app.py` `tests/test_architecture.py` (guard) | wave-3 |


Wave rules:


- **wave-1: plan-a ∥ plan-b** (zero file overlap, can run in parallel).
- **wave-2: plan-c ∥ plan-d** (zero file overlap; plan-c depends on plan-a's `config.support_mouse` field and plan-b's `pane-sep-h/v` class-name contract; plan-d is independent).
- **wave-3: plan-e** (depends on a/b/c/d all passing acceptance; `tests/test_architecture.py` is touched by plan-c in wave-2 and by plan-e in wave-3 in sequence, no conflict across waves).
- A wave only advances to the next when all sub-plans' acceptance commands exit with code 0; once a wave is approved it must not be reordered mid-execution; any adjustment must be written back to this document with empirical evidence attached.


### Dependency Graph


```mermaid

flowchart TD

    A["plan-a 配置管线<br/>config/yaterc/cli/docs"] --> C["plan-c 文本区鼠标<br/>editor_view + flows/mouse_flows + vim"]

    B["plan-b 面板拖拽 resize<br/>panes.py"] --> C

    B --> E["plan-e 全局闸门+守卫<br/>app.py"]

    A --> E

    C --> E

    D["plan-d 其余组件<br/>terminal.py"] --> E

    E --> F["全量门禁回归<br/>pyright + pytest + 架构测试"]

    C -.契约.-> B2["pane-sep-h/v 类名<br/>(b 定义, c 消费)"]

```


## V. Global Risk List


| Risk | Impact | Mitigation | Rollback |
|---|---|---|---|
| Coordinate mapping misalignment (gutter/horizontal scroll_col/wide chars) | Click landing deviation | Reuse `cell_to_char` (theme.py:780) and existing render essentials (same source, same formula); plan-c cases cover gutter/tab/wide-char boundaries | Restore editor_view/editor.py + flows/mouse_flows.py in a single commit |
| Drag events swallowed by child widget | resize/selection failure | Verify App.on_event forwarding chain (textual/app.py:4060-4082) + `capture_mouse` semantics; plan-b/c each have pilot cases | See each sub-plan's rollback |
| vim state machine disrupted by mouse | visual/insert semantics drift | Convergence state transitions into a single `VimKeymap.drop_visual` method; all buffer operations go through the existing `set_cursor` semantics | Restore the single vim.py method |
| Gate collateral damage (screensaver/scrollbar) | Disabled-state behavior dispute | Semantics decided as "complete silence" (this document §III); plan-e guard cases nail it down | Restore app.py on_event |
| Architecture guard regression | Merge blocker | plan-c registers UI_FROZEN_FILES; `MouseFlows` holds no App handle (§III.8 checklist gone through item by item) | Register together with code in the same commit |
| Cost of full refresh_ui on every MouseMove | Drag lag on large files | `lsp.notify_edit` version guard (`yate/editor_lsp/manager.py:379-385` no-op when unchanged), `doc_shown_later` early return (`yate/flows/lsp_sync.py:66-74`), same cost as the keyboard path; if still laggy in practice, downgrade to only `status_bar.refresh_status()` (plan-c fallback step) | Choose one of the two fallback steps |


## VI. Unified Acceptance Commands (wrap-up gate for each sub-plan)


```powershell

.venv\Scripts\python.exe --version             # confirm .venv (3.12)

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```


- pyright strict with zero diagnostics (pyproject `[tool.pyright]` include covers the whole repo).
- pytest all green; architecture tests show no violations (merge blocker).
- Pure documentation steps (manual tables) are exempt from testing per `misc-rules.md` §III, but they must still go through the full gate together with the code steps of their sub-plan (mixed changes cannot be exempted).


## VII. Execution and Review Backfill (2026-10-08)


### Commit List (enh/support-mouse)


| commit | Content |
|---|---|
| `0b8a919` | docs(plans): 6 plan documents in this directory |
| `b87ab80` | feat(config): support_mouse config pipeline (plan-a) |
| `0aa1e3a` | feat(panes): separator drag resize (plan-b) |
| `0e4b217` | feat(editor): text-area mouse and selection + MouseFlows + vim drop_visual (plan-c) |
| `248fe81` | feat(terminal): terminal click-to-focus + explorer sentinel (plan-d) |
| `b711b36` | feat(app): support_mouse global gate + architecture guard (plan-e) |


### Execution Deviations (summary, all recorded in sub-plans)


- plan-a: `yate/commands.py` gained `_apply_support_mouse` (an unplanned file) — the existing guard `test_set_option_specs_cover_all_dispatched_options` pins `SET_OPTION_SPECS` and `commands.SET_APPLY` key sets 1:1; without an apply entry the existing test would fail.
- plan-b: multi-character pilot press must be done character by character; case 6 prepends `ctrl+w h` to focus the clicked pane (Textual click-to-focus framework behavior).
- plan-c: `word_span` reverted to directly pushing back via `_is_word` (`prev_word_start` would skip inter-word spaces, violating its own test semantics); drag test move explicitly uses `button=1`; double-click offset fix.
- plan-e: disabled-state cases are injected via `app.post_message` (the pilot mouse helper empirically bypasses `App.on_event`, textual/pilot.py:463); click offset aligned with plan-c's caliber.


### Review Conclusion (code-review-expert, 2026-10-08)


**Mergeable, no blocker / major.** Gate measured live: pyright 0 diagnostics; pytest all green (1 skip); architecture tests 26 passed; branch-mode coverage 91.45% (≥75); smoke test `tools.smoke_test run` 107/107 scenarios 1286/1286 checks. All key concerns received empirical conclusions (separator coordinates/fraction conversion correct, coordinate mapping shares the same source as rendering, vim linkage, gate ordering necessary, capture mutual exclusion, reconcile failure path harmless, R10 compliant).

Known concern decided: the intermittent failure of `test_close_command_closes_active_pane` is an **existing flaky test** (reconcile and render callbacks race for the window; reproducible on master too; this change did not touch that call chain and the new code deliberately avoids it with the non-strict `views.get`).


### Review Fixes (landed with this commit)


- W1: sync architecture rule docs — add `mouse_flows.py` to the §I L3 list; §VI count 25→26, add the 26th guard row to the table, add `flows/mouse_flows.py` to the R11 entry, add a new support_mouse gate entry.
- S1: `PaneHost.on_mouse_move` adds an `event.button != 1` check (consistent with other handlers); drag test injection synced to `button=1`.
- S3/S4: remove the unused module-level `log` in `mouse_flows.py`; drop the always-False redundant defense `len(self._drag) != 4`.
- S5: tests side registers closure comments for Textual private APIs (`_post_mouse_events` / `_get_mouse_message_arguments`) (verified on 8.2.8; must sync on upgrade).


### Leftover TODOs (review minor / suggestion, non-blocking for merge)


- S2: after double/triple-click selection, vim is in NORMAL + has selection, and the operator dispatches by mode rather than selection (`d` won't delete the selected word) — contrary to gvim's "double-click enters visual" intuition, this is semantic polish; if to be done, add an `enter_visual` public method to VimKeymap via a separate small plan.
- S6: missing test coverage for panes.py rejection branches — horizontal-axis separator drag, non-left-button down, hit miss, zero-displacement move, and the `end <= start` branch for mouse_flows double-click on blank; the main path is already covered (mouse_flows 86% / panes 87% / editor_view editor 85%), follow-up tests can be added later.


### python-code-review Fixes (2026-10-08, second-round framework review)


6-dimension structured review conclusion LOOKS GOOD (0 CRITICAL / 0 WARNING / 4 SUGGESTION), handled item by item per user instructions:


1. **Fixed (capture-on-consume)**: `EditorView.on_mouse_down` now dispatches, and only after consumption calls `capture_mouse()` + stop; unconsumed (empty buffer pos=None) is no longer captured, and the event is released per R10. Previously "capture first then dispatch" relied on MouseUp as a fallback release; now the semantics are consistent.
2. **Fixed (LEFT_BUTTON constant)**: the left-button magic number `1` was scattered across 5 places, now consolidated into the module-level `LEFT_BUTTON` in `yate/editor_view/editor.py` (defined at L2 package level; mouse_flows references it via the existing frozen import surface `yate.editor_view.editor`, panes.py / terminal.py are same-package references, zero new UI_FROZEN_FILES registrations, zero cycles — editor.py does not import panes/terminal).
3. **Fixed (MouseFlows signature shrink)**: removed the unused `session` / `_message` parameters and attributes after injection (the plan originally said "shrink if pyright complains", which didn't trigger; this review round upgraded it to proactive shrinking); the constructor drops to 3 params; `_build_pane_stack` wiring synced.
4. **Withdrawn after factual correction (classes substring matching)**: the original suggestion was to change `"pane-sep-v" in self.classes` into a `split()` token set — after implementation, 3 tests immediately failed, empirically proving that Textual 8.2.8's `Widget.classes` is itself a **frozenset** (members are exact tokens, no substring false positives), so the original implementation is correct. Reverted; only left a one-line empirical comment in `_is_pane_border` to prevent future mistaken changes.


Gate rerun: pytest all green (2042 passed / 1 skip), pyright 0 diagnostics, architecture tests 26 passed. Lesson logged: assumptions in review suggestions about the shape of third-party APIs (here the `classes` type) must be empirically verified before changing code.


### TRAE-code-review Handling (2026-10-08, third-round framework review)


Dual-validation-agent cross-verification (3 candidates, 1 disproven, 2 minors retained, including a mermaid overview diagram), all fixed per the user instruction "Fix All Issues":


1. **Fixed (drag flag lingering)**: `MouseFlows.handle_view_mouse`'s `support_mouse` gate early-return branch now adds `self._dragging = False` — when `:set support_mouse off` is issued mid-drag, the gate closes and MouseUp no longer enters `_on_up`; the original implementation would leave `_dragging` permanently True; after re-enabling, the first MouseMove would conjure up a continued selection. Now the state is cleared as soon as the gate closes.
2. **Fixed (MouseUp button gate)**: `PaneHost.on_mouse_up` adds an `event.button != LEFT_BUTTON` early return, aligned with `on_mouse_move`'s button gate — when dragging a separator with the left button, releasing other buttons (chording) must not prematurely terminate the drag (premature `release_mouse()` would cause subsequent left-button MouseMove to lose capture).


Gate rerun: pytest all green, pyright 0 diagnostics, architecture tests 26 passed.


### Gitee PR#66 Review Handling (2026-10-08, fourth round · Gitee AI review bot, note 51471140)


1 blocker + 3 improvement items; the blocker was double-verified against the R10 clause text and the Textual 8.2.8 source as a false positive, handled per user instruction "disprove + regression test":


1. **Blocker disproven (on_mouse_down unconsumed not forwarded → claimed R10 violation)**: The original meaning of R10 is "one key press dispatched only once" — preventing the same event from being dispatched twice; the clause text targets `on_key` (key events stop unconditionally, EditorView docstring: "stopped whether or not the key was consumed"); the R10 analogue for the mouse path is explicitly defined in the `_forward_mouse` docstring as "stop only the events the dispatcher consumed" — unconsumed means not stopped, i.e., released. A bare `return` does not swallow the event: Textual 8.2.8 `MouseDown` is `bubble=True` (textual/events.py:581), and after dispatch without stop it automatically bubbles to the parent (textual/message_pump.py:833-839), reaching PaneHost (the plan-b separator drag test goes through the same bare-return bubble path, verified end-to-end). The review's suggested `else: _forward_mouse(event)` would dispatch the same MouseDown to MouseFlows a second time (deterministically returning False again for the same event+state), which is exactly the "one event dispatched only once" violation. Handling: logic unchanged; added a bubble-semantics comment to the unconsumed branch (editor.py); added regression test `test_unconsumed_press_bubbles_to_pane_host` pinning "unconsumed bubbles exactly once to PaneHost, cursor unmoved, no re-dispatch" (support_mouse=False gate + pilot.click screen-level injection to create the unconsumed path; spy uses a class-level patch — Textual dispatch looks up handlers via cls.__dict__ MRO, so an instance-level patch does not take effect).
2. **Improvement 1 adopted (coordinate mapping consistency test)**: added `test_mouse_click_maps_columns_after_horizontal_scroll` (scroll_col=3: cell = x − gutter + scroll_col, including gutter click clamped to 0 after scrolling) and `test_mouse_click_maps_rows_after_vertical_scroll` (scroll_offset.y=5: row = y + scroll_offset.y) — the render/reverse-calc same-source geometry (two gutter widths, row/column scroll offsets) is pinned end-to-end; the doubt about `_gutter_w` having no extra border offset is jointly covered by the existing _GUTTER=6 caliber case (scroll 0) and the new case (after scrolling).
3. **Improvement 2 not changed (_on_move full refresh)**: the review itself acknowledged "the current implementation cost is on the same order as keyboard movement, an acceptable design trade-off"; the master plan §V risk table already registered the downgrade fallback (status_bar refresh only), not triggered without measured lag data.
4. **Improvement 3 references existing S2** (after double/triple-click selection, vim operator dispatches by mode, `d` doesn't delete the selected word): the previous round's "Leftover TODO" S2 already registered "separate small plan", handling unchanged.


Gate rerun: pyright 0 diagnostics; pytest all green (2046 passed / 1 skip, 2047 collected); architecture tests 26 passed.


### code-review-expert Re-review (2026-10-08, fifth round · review of the fourth-round handling commit)


Conclusion LOOKS GOOD (0 CRITICAL / 0 WARNING / 2 SUGGESTION). Gate measured fully green: pyright 0 diagnostics; pytest 2047 collected all pass + 1 skip; architecture tests 26 passed; branch-mode coverage 91.39% (≥75); smoke 107/107 scenarios 1286/1286 checks. Key checks (class-level patch mechanism, unconsumed path creation, comment and scroll-state determinism, registration number consistency) all verified true against source. Both SUGGESTIONs adopted and landed:


1. **Strengthen dispatch-count spy**: `test_unconsumed_press_bubbles_to_pane_host` adds a `MouseFlows.handle_view_mouse` spy (counting only MouseDown; MouseUp also goes through `_forward_mouse`, must be filtered) asserting "dispatched exactly once" — the original `len(calls)==1` could only disprove "event swallowed", not pin the re-dispatch variant (under a closed gate, a second dispatch has no side effect and still goes green); wiring relies on `Editor._on_view_mouse` using runtime attribute lookup `self.mouse_flows.handle_view_mouse(...)` (editor.py), so the instance-level patch takes effect. Added the reverse case `test_consumed_press_does_not_reach_pane_host`: the consumed-stop half, PaneHost spy count is 0 (`_forward_mouse` docstring contract pinned bidirectionally).
2. **Module docstring adds new test surface**: appended self-documenting descriptions for the two case types — unconsumed-bubble contract and scroll coordinate mapping.


Rerun gate: pytest all green (14 cases in this file), pyright 0 diagnostics.


### Gitee PR#66 Review Handling (2026-10-08, sixth round · review bot second round, note 51475815)


1 blocker + 3 improvement items:


1. **Fixed (_on_up button gate, blocker valid)**: `MouseFlows._on_up` adds an `event.button != LEFT_BUTTON` early return, aligned with `_on_move` / the third-round `PaneHost.on_mouse_up` fix — while dragging a selection with the left button, releasing other buttons (chording) must not clear `_dragging` and prematurely end the drag. The same commit also covers an unnamed same-type omission flagged by the review: `EditorView.on_mouse_up`'s `release_mouse()` was originally called unconditionally, so a non-left-button MouseUp would prematurely lose capture (the same failure mechanism registered in the third round, "subsequent left-button MouseMove loses capture"), now gated by the left-button check. Regression test `test_right_button_up_during_drag_keeps_drag_alive`: left press enters drag → right MouseUp → left MouseMove continues extending selection → left MouseUp finishes, asserting the selection is intact (this test failed under the old implementation).
2. **Improvement 1 adopted (word_span EOL boundary test)**: `tests/test_editor_core.py` adds `test_word_span_at_eol_boundary` (`word_span("hello", 5) == (5, 5)`), explicitly pinning the exact boundary col == len(line) (guarding the half-open-interval semantics of `0 <= col < len(line)`).
3. **Improvement 2 not changed (_get_mouse_message_arguments private API)**: the existing closure comment already registers "verified on 8.2.8; revisit on upgrades", same containment discipline as `keyproto/textual_internals.py`; a try/except fallback would require hand-copying kwargs construction — on upgrade breakage it would still error out (TypeError), gaining no net safety benefit while masking contract drift; pyproject already pins the textual version, so an upgrade PR would necessarily touch that test file.
4. **Improvement 3 not changed (_on_move full refresh)**: same topic as the fourth round; §V risk table already registered the "same order as keyboard movement" conclusion and the downgrade fallback, not triggered without measured lag data.


Gate rerun: pyright 0 diagnostics; pytest all green (the test_shell timeout-kill case hit a scheduling-timing flaky on first run; single-file and full reruns both green, unrelated to this change); architecture tests 26 passed.


### Gitee PR#66 Review Handling (2026-10-08, seventh round · review bot third round, note 51476655)


Review conclusion: **no blockers**, risk low, 2 improvement suggestions. Both have been fixed per the review suggestions:


1. **Improvement 1 fixed (widget-layer capture left behind when `:set support_mouse off` mid-drag)**: `_apply_support_mouse` (commands.py) calls `Editor.cancel_mouse_state()` when disabling (editor.py, a cross-collaborator operation, belongs at the L3 orchestration point) — it releases the screen-level capture via `app.capture_mouse(None)` (Textual 8.2.8 public API, regardless of whether capture is in the view or PaneHost), `MouseFlows.cancel_drag()` clears the text-drag flag (after the app gate closes, MouseUp can't arrive, and re-enabling would conjure up a continued selection), and `PaneHost.cancel_drag()` clears the separator-drag record and releases its capture (`Widget.release_mouse` is a guard-style no-op, safe when nothing is captured). The selection itself is not moved (config switch does not roll back document state). Regression tests: `test_toggle_off_mid_drag_cancels_text_drag` (under the old implementation a ghost drag would expand a selection), `test_toggle_off_mid_drag_cancels_separator_drag`, `test_set_support_mouse_on_off_roundtrip` extended (fake object mirrors the new interface, pinning "only off triggers cleanup").
2. **Improvement 2 fixed (the box returned by `_separator_hit` was discarded, move did a second linear search)**: `PaneHost._drag` changed to `_SepDrag(NamedTuple)` (box, split, child_index, axis, last); `on_mouse_down` stores the hit-test box, and `on_mouse_move` directly uses `drag.box` — the plan-b "return in one place" contract is realized, and the `next(...)` re-search is removed. The field name uses `child_index` rather than the review draft's `index` (a NamedTuple field `index` conflicts with the `tuple.index` method, confirmed by pyright reportIncompatibleMethodOverride). Regression test `test_separator_drag_record_keeps_hit_box` (box/split identity assertion + MouseUp finish).


Gate rerun: pyright 0 diagnostics; pytest fully green; architecture tests 26 passed.


### Gitee PR#66 Review Registration (2026-10-08, seventh round · review bot third round, note 51476655)


(Record registered first, then handled the same day; see the previous section.)
