# Input Flicker Fix: Syntax Highlighting Debounce and Stale Cache Reuse — Implementation Plan



> **Implementation Status**: ✅ Implemented — 2026-10-05 full review: document description and code artifacts are consistent.

>

> - `yate/editor_view/editor.py` already has `_HIGHLIGHT_DEBOUNCE_S = 0.08`,
>
>   `_hl_timer`, `_hl_scheduled_key`; `_tokens_for` reuses the previous tokens
>   when "same doc / same filetype / only `content_version` is behind" and
>   rebuilds the timer keyed by `(doc, filetype, version)`;
>   `_schedule_highlight()` / `_launch_highlight()` / `_highlight_later()`
>   are implemented accordingly.
>
> - Therefore the "full-screen decolor frame" has been eliminated (the first
>   render / doc switch / filetype switch still use delay=0 and are unaffected).
>
> - **Still not implemented**: its follow-up plan
>   `highlight-comment-flicker-plan.md` (regex sync replacement of changed lines
>   + multiline backward propagation), so the **end-of-line token boundary drift**
>   within the debounce window still exists by design.



## Problem



review.md (formerly issues.md), item 1: flickering on screen while typing, degrading the typing experience; a debounce mechanism needs to be added.



## Repository Research (Investigation Findings)



### Refresh Chain After a Keypress



1. ](../../yate/editor_view/editor.py#L169-L225) `EditorView.on_key` → ](../../yate/app.py#L684-L689) `YateApp.handle_raw_key`: after the keymap modifies the buffer (`content_version += 1`), it calls `ui_refresh()`.

2. ](../../yate/app.py#L691-L711) `ui_refresh()` calls `content_changed()` on all pane views → `_update_virtual_size()` + `reveal_cursor()` + `refresh()`.

3. During rendering `render_line` → `_syntax_kinds` → ](../../yate/editor_view/editor.py#L263-L289).



### Root Cause of Flicker (Confirmed)



](../../yate/editor_view/editor.py#L263-L289) — as soon as it detects a `content_version` change (any single edit), it immediately discards the token cache for the **entire document** and returns `[]` (editor.py:288):



- First frame after an edit: all visible lines are drawn in the default foreground color with **no syntax coloring**;

- Then a background thread re-tokenizes the **entire document** (](../../yate/editor_view/editor.py#L291-L314)) and only after completion calls `refresh()` to repaint in color.



Every keystroke = two frames of "colored → full-screen colorless → colored"; during fast typing the worker keeps getting cancelled/restarted, colors keep flipping back and forth, and the terminal must rewrite a large number of cells — manifesting as full-screen flicker (especially noticeable on large files / slow terminals / Windows conhost).



### Factors Already Ruled Out



- Textual coalesces multiple `refresh()` calls within the same frame ([widget.py:4334](.venv/Lib/site-packages/textual/widget.py#L4324-L4376)), and the compositor diffs the Strips and only outputs changed cells — the number of `refresh()` calls per se is not the main cause; **the real content change between frames (color loss) is**.

- The completion popup ([completion.py](yate/app_features/completion.py#L64-L73), 0.12s debounce) and the LSP `notify_edit` (](../../yate/editor_lsp/manager.py#L301-L316), `call_later`) already have debounce and are unrelated to this flicker.

- Cursor movement does not bump `content_version`, so the cache already survives (covered by the existing test `test_highlight_cache_survives_cursor_movement`), and there is no flicker.



### Safety Basis



- Stale tokens are colored by character ranges; ](../../yate/editor_view/editor.py#L316-L325) already clamps the cell count; ](../../yate/editor_view/theme.py#L512-L522) is naturally safe for indices beyond the line length (the loop ends and returns the total width), and line-level access already has the out-of-bounds guard `row < len(tokens)` (editor.py:289).

- Textual `set_timer` is attached to the widget's MessagePump and stops automatically when the widget is unmounted (message_pump.py:533-535), making it suitable for view-level debounce.



## Files and Modules



- ](../../yate/editor_view/editor.py): refactor the `EditorView` highlight cache scheduling logic (the only production-code file to be changed).

- ](../../tests/test_app_textual.py): add debounce / stale-cache reuse tests.



## Implementation Steps



1. **Adjust the highlight scheduling state in `EditorView.__init__`**

   - Remove `self._hl_scheduled: bool`;

   - Add `self._hl_timer: Optional[Timer]` (Textual `message_pump.Timer`) and `self._hl_scheduled_key: Optional[tuple[object, str, int]]` (`(doc, filetype, content_version)`, representing the target of the pending / running coloring task);

   - Add the class constant `_HIGHLIGHT_DEBOUNCE_S = 0.08` (coalescing window for fast typing, same order of magnitude as the completion debounce of 0.12s).

   - Keep the attribute names `_hl_tokens / _hl_doc / _hl_version / _hl_filetype` (existing tests depend on them directly).



2. **Rewrite the cache-invalidation branch of `_tokens_for` (core)**

   - Cache fully valid (doc / filetype / version all match): return the line's tokens as before;

   - **Same doc and same filetype, only version behind (edit scenario): return the previous tokens to keep coloring (return `[]` on line out-of-bounds), instead of returning full-screen `[]`**;

   - No cache / doc switch / filetype switch: cache cannot be reused, return `[]`;

   - Both invalidation cases above call the new scheduling entry, but keyed by `(doc, filetype, version)`: repeated calls for multiple lines within the same frame, as well as repeated renders for the same version, do not rebuild the timer; only a version change (a new edit) cancels the old timer and restarts the countdown — implementing a trailing debounce.



3. **Add `_schedule_highlight(delay: float)` and `_launch_highlight()`**

   - `_schedule_highlight`: after `timer.stop()` on the old timer, rebuild with `self.set_timer(delay, self._launch_highlight, name="highlight-debounce")`;

   - The edit-reuse path uses delay = `_HIGHLIGHT_DEBOUNCE_S` (0.08s);

   - The no-cache / first-frame / doc-switch / filetype-switch paths use delay = `0.0`, preserving the current experience of "first coloring as soon as possible after opening a file";

   - `_launch_highlight`: clear `_hl_timer`, then after an `is_mounted` guard, start with the existing `run_worker(self._highlight_later(), group="highlight", exclusive=True, exit_on_error=False)` (keeping a separate group per widget to avoid multiple panes cancelling each other).



4. **Adjust `_highlight_later`**

   - Remove `self._hl_scheduled = False`;

   - When version/doc matches: write the cache, clear `_hl_scheduled_key`, `refresh()` (keep as-is);

   - When stale: keep the `is_mounted` check and `self.refresh()` — the repaint goes through `_tokens_for`, which decides via the scheduling key whether a reschedule is needed (no redundant scheduling when a newer edit has already hung a new timer), and eventually some worker converges to the latest version.



5. **Add tests (tests/test_app_textual.py, reusing the pilot + wait_until style)**

   - Colorless-frame elimination: after highlighting is ready, press one edit character and **do not wait for the debounce**, assert that `_tokens_for(0)` immediately returns the old non-empty tokens, and that the keyword color is still present in the `render_line(0)` segment colors (no "full-screen decolor frame");

   - Debounce coalescing: only one pending timer exists for the same frame / consecutive renders (`_hl_timer` singleton, `_hl_scheduled_key` is the latest version);

   - Final consistency: after `wait_until`, assert `_hl_version == app.buffer.content_version` and that the tokens are swapped to a new object (the existing `test_highlight_cache_survives_cursor_movement` already partially covers this; needs confirmation it still passes under the new 0.08s delay — its timeout=5.0 is sufficient);

   - Isolation: a filetype switch (`set filetype=`) and switching to another document do not reuse stale tokens (immediately return `[]`, then color normally).



## Dependencies and Considerations



- The only runtime dependency is the installed textual>=8.0; `set_timer` / `Timer.stop()` are both stable APIs of it.

- Cost of stale cache: the edited line itself may show slightly stale color for about 80ms, auto-correcting after a pause — this is a common practice among VS Code / vim syntax plugins, far better than full-screen decolor flicker.

- Across multiple panes: the scheduling state and worker group are each per-widget, so multiple views of the same document color independently without cancelling each other (keeping the status quo).

- Extensions that directly modify `buffer.lines` and then call `mark_content_changed()` (](../../yate/services/extensions.py#L19)) also bump the version and automatically take the new debounce path, requiring no change.

- Python 3.10 compatible (project requires >=3.10); use `Optional`/`tuple` for type annotations.



## Validation



- `python -m pytest tests` passes fully (focus on the highlight-related cases in test_app_textual.py).

- pyright strict zero diagnostics (the `[tool.pyright] typeCheckingMode = "strict"` gate).

- Manual verification: `python -m yate <a fairly large .py file>`, in insert mode hold or rapidly type characters, confirm no more full-screen color flashing white; after a ~0.1s pause the colors are correct; after switching themes, `:set filetype=`, multiple panes, undo/redo the highlighting is eventually consistent.

- Optional: use `.trae/skills/textual-pilot-smoke` for headless screenshots (SVG) comparing frames before and after editing, confirming no full-frame decolor.



## Risks



- **Risk: coloring briefly stale during debounce** → only affects the local color of the edited line, corrected after ~0.08s; first frame / doc switch are not debounced (delay=0), so the coloring speed when opening a file is unaffected.

- **Risk: timer/worker race causing coloring to never happen** → the scheduling-key design guarantees: after a worker goes stale, refresh reschedules based on the latest version; final consistency is doubly guarded by the new tests and the existing `test_highlight_cache_survives_cursor_movement`; the timer stops automatically when the widget is unmounted, and worker completion has both `is_mounted` and doc/version double checks.

- **Risk: frequent worker cancellation during fast typing (exclusive group)** → consistent with the status quo and only decreasing, not increasing: within the debounce window a worker is not even started, and the number of thread tokenizations during fast typing drops significantly, which is an added benefit.
