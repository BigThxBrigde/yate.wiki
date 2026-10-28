# perf-audit-fixes-mouse-completion-plan-g (Member C1: P4 + P7)

Overview: [overview.md](overview.md). Evidence source: [review record](../../reviews/2026-10-26-perf-audit.md) §Major P4/P7.

## 一、Goals

1. **P4 (major)**: Each MouseMove triggered during mouse drag selection invokes a full `refresh_ui` of the entire application

   (mouse_flows.py:92-100; `_on_down`:88, `_on_click`:127 follow the same pattern but at low frequency) —

   MouseMove can fire up to hundreds of times per second, and each one performs a full repaint of all panes + full rebuild of all chrome + LSP sync;

2. **P7 (major)**: No LSP completion word cache keyed by `content_version` (completion.py:295-307),

   each keystroke advances the version → every query necessarily recomputes in full

   `[set(_WORD_RE.findall(line)) for line in buf.lines]`, and the worker runs on the event loop.

## 二、Exclusive files (only these may be modified; anything outside the list must be stopped and reported)

Product code:

- `yate/flows/mouse_flows.py`

- `yate/editor.py` (only add `refresh_ui_soon()`; Wave b's plan-f has already modified this file,

  waves run serially with no conflict — modify based on its latest state)

- `yate/editor_view/completion.py`

- `yate/flows/completion_flows.py` (only touch if P7 implementation requires it; expected to be mainly in completion.py)

Related tests (may modify / may add cases):

- `tests/test_app_mouse.py`, `tests/test_completion_popup.py`,

  `tests/test_prompt_completion.py`, `tests/test_app_render.py`,

  `tests/test_app_panes.py`

## 三、Implementation notes

### P4

1. Add `refresh_ui_soon()` to `Editor`: `call_after_refresh` merges and deduplicates — an instance-level

   pending flag (or holding the returned timer handle); when pending, return immediately;

   on callback execution, clear the flag and call `refresh_ui()`;

2. `mouse_flows._on_move` (92-100) changed to call `refresh_ui_soon()` (`self._refresh`

   is the injected `editor.refresh_ui` — injection point is around editor.py:260; change it to inject

   `refresh_ui_soon` or inject a paired method; keep the injection pattern, do not go through `self.app`);

3. `_on_down` / `_on_click` / `_on_up` keep synchronous refresh (low frequency, interaction endpoints need immediate feedback);

4. During dragging, the dragged view's `content_changed()` still calls synchronously (marking dirty is cheap, refresh is expensive);

   frame emission is unified by `refresh_ui_soon`.

### P7

1. Change `_row_word_cache` to a row-level structure: `WeakKeyDictionary[TextBuffer, _RowWords]`,

   `_RowWords` holds `content_version`, `rows: dict[int, frozenset[str]]` (or

   list + lazy None slots);

2. On query: if version is the same, return directly; if different, only recompute the "lines whose content may have changed" —

   consume `buf.take_dirty_range()` delivered by plan-d (use it if Wave b has already merged;

   if not merged yet, fall back to a conservative path of "diff lines vs old version unknown → recompute all once"

   and register it in the report, to be reviewed by the main agent after Wave b);

   Note: `take_dirty_range` is a consume-once semantics — once consumed by the completion query, plan-j's

   highlight sync will not be able to retrieve the range. **Coordination ruling (decided by main agent)**: P7 does not consume the dirty range,

   instead provide a **non-consuming** read-only access `last_dirty_range` property on the buffer (plan-d

   contract extension: `take_dirty_range()` keeps consume semantics for plan-j, and additionally expose

   a `dirty_range` read-only property or `peek_dirty_range()`); C1 implements per this and registers it in the report,

   and the main agent verifies after Wave b is reclaimed whether plan-d has landed per the extended contract; if not, the

   main agent patches it (buffer.py belongs under plan-d).

3. Union logic (`_words_from_buffer`:272-285 area) unchanged; worker thread model unchanged.

## 四、Acceptance commands (within worktree)

```powershell

Set-Location d:\Programming\yate-perf-audit

.\.venv\Scripts\python.exe -m pyright yate/

.\.venv\Scripts\python.exe -m pytest tests/test_app_mouse.py tests/test_completion_popup.py tests/test_prompt_completion.py tests/test_app_render.py tests/test_app_panes.py -q

```

Add cases: frame-merging of refresh during drag selection (counting assertion N moves ≤ refresh_ui frame count);

row-level word cache only recomputes changed lines (counting assertion).

## 五、Report format

Change list → command and result summary → deviations (especially the landing status of the dirty-range contract extension) and unresolved items.

## 六、Risks and rollback

P4 frame-merging may delay drag-selection highlight by one frame (low perceptibility, synchronous refresh at interaction endpoints as fallback);

P7 depends on the plan-d contract — execute per the above coordination ruling, unlanded parts to be patched by the main agent.

Rollback: this member's output is committed separately and can be reverted independently.
