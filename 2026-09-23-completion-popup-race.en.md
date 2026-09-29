# yate Code Review — Incidental Findings from the Completion-Popup Key-Passthrough Fix — 2026-09-23

## Incidental Findings from the Completion-Popup Key-Passthrough Fix — 2026-09-23

> Source: an adjacent race observed on-site while fixing "the completion popup swallows all key presses" (commit `bbeb5f6`); **not fixed** this round, only registered.
> The smoke test [`regress_completion_popup_keys`](../../tools/smoke_test/scenarios/regression.py) sidesteps it with a 0.3s settle wait,
> so that assertions only test "key division of labor" — it did not paper over the phenomenon itself.

- [x] **After Esc closes the completion popup, an in-flight autocomplete worker reopens it (Low, UX flicker)** — [`completion.py:128`](../../yate/completion.py)
  `popup.close()` only changes the popup state and does not cancel already-queued requests: `CompletionController._stale()`
  ([`completion.py:202-219`](../../yate/completion.py)) only compares document / line / column / prefix and mount state,
  without checking whether the popup was explicitly dismissed by the user, so once the worker lands it still calls `popup.show()`.
  When the 0.12s debounce query triggered by a key press (`_DEBOUNCE_S`, [`completion.py:38`](../../yate/completion.py))
  happens to fall after Esc, the popup reappears after about 0.1s: probe measurements showed `is_open=False` immediately after Esc,
  returning to `True` once the in-flight worker landed (the temporary probe script was deleted, not persisted).
  **Fix:** on close, record a "user has dismissed" flag (or increment a generation / cancel the in-flight worker),
  checked in both `_worker` and `_stale()`; clear it when the user actively triggers again (`Ctrl+Space`, or continued typing that changes the prefix).
  Note the distinction from the `schedule()` of `after_editor_key`: the latter is a guarded re-query on the active-input path and should be kept.
  *✅ Fixed (2026-09-24) — [completion.py](../../yate/completion.py) three-state flags (`_dismissed`/`_scheduled_open`/`_inflight_open`): `close()` records the dismissal, `schedule()` re-arms on active input, non-manual `request()` gives up when dismissed or when "open at schedule time but closed before firing", and `_stale()` gains an in-flight-closed suppression clause; calibration: the Esc branch calls `popup.close()` directly at the widget level in editor.py, bypassing the controller, handled via `is_open` diff detection (`_scheduled_open` + `_inflight_open`); guards: `test_esc_keeps_the_popup_closed_until_retriggered` plus debounce suppression and a gated-LSP-stub in-flight suppression, 3 tests in total.*
