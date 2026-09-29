# Typing Flicker Fix: Syntax Highlighting Debounce and Stale Cache Reuse Implementation Plan

> **Implementation status (verified 2026-09-22): ✅ Implemented.**
>
> - `yate/editor_view/editor.py` now has `_HIGHLIGHT_DEBOUNCE_S = 0.08`,
>   `_hl_timer`, `_hl_scheduled_key`; `_tokens_for` reuses the previous
>   version's tokens when "same doc / same filetype, only `content_version`
>   behind" and rebuilds the timer keyed by `(doc, filetype, version)`;
>   `_schedule_highlight()` / `_launch_highlight()` / `_highlight_later()`
>   implemented accordingly.
> - As a result, the "full-screen uncolored frame" has been eliminated
>   (first paint / doc switch / filetype switch still use delay=0 and are
>   unaffected).
> - **Still not implemented**: its follow-up plan
>   `highlight-comment-flicker-plan.md` (synchronous regex replacement of
>   changed lines + multiline backward propagation), so **end-of-line token
>   boundary drift** within the debounce window still exists by design.

## Problem

review.md (formerly issues.md) item 1: the screen flickers while typing,
hurting the typing experience; a debounce mechanism is needed.

## Repository Research (Findings)

### Refresh chain after a keypress

1. [editor.py](yate/editor_view/editor.py#L169-L225) `EditorView.on_key` →
   [app.py](yate/app.py#L684-L689) `YateApp.handle_raw_key`: after the keymap
   modifies the buffer (`content_version += 1`), it calls `ui_refresh()`.
2. [app.py](yate/app.py#L691-L711) `ui_refresh()` calls `content_changed()` on
   all pane views → `_update_virtual_size()` + `reveal_cursor()` + `refresh()`.
3. During rendering, `render_line` → `_syntax_kinds` →
   [`_tokens_for`](yate/editor_view/editor.py#L263-L289).

### Flicker root cause (confirmed)

Once [`_tokens_for`](yate/editor_view/editor.py#L263-L289) detects a
`content_version` change (on any edit), it immediately discards the token
cache for the **entire document** and returns `[]` (editor.py:288):

- First frame after an edit: all visible lines are drawn with the default
  foreground color, **without syntax colors**;
- A background thread then re-tokenizes the **entire document**
  ([`_highlight_later`](yate/editor_view/editor.py#L291-L314)), and on
  completion another `refresh()` repaints it in color.

Each keystroke = the two-frame sequence "colored → entire screen colorless →
colored"; during fast typing the worker keeps being cancelled/restarted,
colors keep flipping back and forth, and the terminal has to rewrite a large
number of cells — manifesting as full-screen flicker (especially noticeable on
large files / slow terminals / Windows conhost).

### Factors already ruled out

- Textual coalesces multiple `refresh()` calls within the same frame
  ([widget.py:4334](.venv/Lib/site-packages/textual/widget.py#L4324-L4376)),
  and the compositor diffs Strips, outputting only changed cells — the number
  of `refresh()` calls itself is not the main cause; **the real content change
  between frames (loss of color) is**.
- The completion popup
  ([completion.py](yate/app_features/completion.py#L64-L73), 0.12s debounce)
  and LSP `notify_edit`
  ([manager.py:316](yate/editor_lsp/manager.py#L301-L316), `call_later`)
  already have debouncing and are unrelated to this flicker.
- Cursor movement does not bump `content_version`, so the cache already
  survives (covered by the existing test
  `test_highlight_cache_survives_cursor_movement`); no flicker.

### Safety rationale

- Stale tokens color by character ranges; [_syntax_kinds](yate/editor_view/editor.py#L316-L325)
  already clamps cell counts; [char_to_cell](yate/editor_view/theme.py#L512-L522)
  is naturally safe for indices beyond line length (returns the total width when
  the loop ends); row-level access already has an out-of-bounds guard
  `row < len(tokens)` (editor.py:289).
- Textual `set_timer` attaches to the widget's MessagePump and is automatically
  stopped when the widget is unmounted (message_pump.py:533-535), making it
  suitable for view-level debouncing.

## Files and Modules

- [yate/editor_view/editor.py](yate/editor_view/editor.py): rework the
  `EditorView` highlight cache scheduling logic (the only production code file
  changed).
- [tests/test_app_textual.py](tests/test_app_textual.py): new debounce/stale
  cache reuse tests.

## Implementation Steps

1. **Adjust highlight scheduling state in `EditorView.__init__`**
   - Remove `self._hl_scheduled: bool`;
   - Add `self._hl_timer: Optional[Timer]` (Textual `message_pump.Timer`) and
     `self._hl_scheduled_key: Optional[tuple[object, str, int]]`
     (`(doc, filetype, content_version)`, representing the target of the
     pending/running coloring task);
   - Add the class constant `_HIGHLIGHT_DEBOUNCE_S = 0.08` (coalescing window
     for rapid typing, same magnitude as the completion debounce of 0.12s).
   - Keep the `_hl_tokens / _hl_doc / _hl_version / _hl_filetype` attribute
     names (existing tests depend on them directly).

2. **Rewrite the cache invalidation branches of `_tokens_for` (core)**
   - Cache fully valid (doc / filetype / version all match): return that
     line's tokens as before;
   - **Same doc and same filetype, only version behind (edit scenario):
     return the previous version's tokens and keep coloring (return `[]` for
     out-of-bounds rows), no longer returning a full-screen `[]`**;
   - No cache / doc switch / filetype switch: the cache cannot be reused,
     return `[]`;
   - Both invalidation cases above invoke the new scheduling entry, but keyed
     by `(doc, filetype, version)`: repeated calls for multiple lines within
     the same frame, and repeated renders against the same version, do not
     rebuild the timer; only a version change (a new edit) cancels the old
     timer and restarts the countdown — implementing a trailing debounce.

3. **Add `_schedule_highlight(delay: float)` and `_launch_highlight()`**
   - `_schedule_highlight`: after `timer.stop()` on the old timer, rebuild via
     `self.set_timer(delay, self._launch_highlight, name="highlight-debounce")`;
   - The edit-reuse path uses delay = `_HIGHLIGHT_DEBOUNCE_S` (0.08s);
   - The no-cache / first-frame / doc-switch / filetype-switch paths use
     delay = `0.0`, preserving the current "color as soon as possible after
     opening a file" experience;
   - `_launch_highlight`: clear `_hl_timer`, guard with `is_mounted`, then
     start via the existing
     `run_worker(self._highlight_later(), group="highlight", exclusive=True, exit_on_error=False)`
     (keeping the per-widget group to avoid panes cancelling each other).

4. **Adjust `_highlight_later`**
   - Remove `self._hl_scheduled = False`;
   - On version/doc match: store the cache, clear `_hl_scheduled_key`,
     `refresh()` (as currently);
   - When expired: keep the `is_mounted` check and `self.refresh()` — the
     repaint goes through `_tokens_for`, which decides whether another
     schedule is needed per the scheduled key (no duplicate scheduling when a
     newer edit has already mounted a new timer); in the end some worker always
     converges to the latest version.

5. **New tests (tests/test_app_textual.py, following the pilot + wait_until style)**
   - Colorless-frame elimination: after highlighting is ready, press an
     editing character and, **without waiting for the debounce**, assert that
     `_tokens_for(0)` immediately returns the old non-empty tokens and that
     the keyword color is still present among the `render_line(0)` segment
     colors (no "full-screen uncolored frame");
   - Debounce coalescing: within the same frame / across consecutive renders,
     only one pending timer exists (`_hl_timer` singleton,
     `_hl_scheduled_key` holds the latest version);
   - Eventual consistency: after `wait_until`, `_hl_version ==
     app.buffer.content_version` and the tokens are a new object (the existing
     `test_highlight_cache_survives_cursor_movement` already partially covers
     this; confirm it still passes with the new 0.08s delay; its timeout=5.0
     is ample);
   - Isolation: no reuse of stale tokens on filetype switch (`set filetype=`)
     or switching to another document (immediately return `[]`, then color
     normally).

## Dependencies and Considerations

- The only runtime dependency is the already-installed textual>=8.0;
  `set_timer` / `Timer.stop()` are both stable APIs.
- Stale cache cost: edited lines may show slightly stale colors for about
  80ms, corrected automatically once typing pauses — the standard practice of
  VS Code/vim syntax plugins, far better than full-screen uncolored flicker.
- Multiple panes: scheduling state and worker group are per-widget, so
  multiple views of the same document each color independently without
  cancelling each other (as currently).
- Extensions that modify `buffer.lines` directly and then call
  `mark_content_changed()`
  ([extensions.py:19](yate/services/extensions.py#L19)) also bump the version,
  automatically going through the new debounce path; no change needed.
- Python 3.10 compatibility (project requires >=3.10); type annotations use
  `Optional`/`tuple`.

## Validation

- `python -m pytest tests` passes in full (focus on highlight-related cases in
  test_app_textual.py).
- pyright strict zero diagnostics (`[tool.pyright] typeCheckingMode = "strict"`
  gate).
- Manual verification: `python -m yate <a larger .py file>`, hold down / rapidly
  type characters in insert mode, and confirm no full-screen color flash;
  colors are correct after a ~0.1s pause; highlighting is eventually consistent
  after theme switches, `:set filetype=`, multi-pane, and undo/redo.
- Optional: use `.trae/skills/textual-pilot-smoke` for headless screenshots
  (SVG) comparing frames before and after edits, confirming no full-frame
  decolorization.

## Risks

- **Risk: coloring briefly stale during the debounce window** → affects only
  the edited lines' local colors, corrected after ~0.08s; first frame / doc
  switch are not debounced (delay=0), so file-open coloring speed is unaffected.
- **Risk: timer/worker race leading to never coloring** → the scheduling key
  design guarantees: after a worker expires, a refresh reschedules by the
  latest version; eventual consistency is doubly guarded by the new tests and
  the existing `test_highlight_cache_survives_cursor_movement`; timers stop
  automatically on widget unmount, and worker completion has both `is_mounted`
  and doc/version checks.
- **Risk: workers frequently cancelled during rapid typing (exclusive group)**
  → same as the current state and strictly reduced: within the debounce window
  no worker is started at all, so thread tokenization counts drop sharply
  during rapid typing — an additional benefit.
