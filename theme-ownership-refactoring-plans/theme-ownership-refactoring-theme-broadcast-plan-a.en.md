# Plan A — Theme Broadcast Infrastructure: `theme.py` Subscribe/Dispatch Mechanism


> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: documentation self-description matches code artifacts.

> Exclusive files: `yate/editor_view/theme.py`, `tests/test_theme_subscribe.py`

> Gate: `pytest tests/test_theme_subscribe.py -q` → **4 passed**; `pyright yate/ tests/ tools/` → 0 diagnostics


---


## A.1 Background


Before the refactoring, `theme.set_theme()` only updated the process-level global `_active` and returned directly — **there was no notification mechanism**

(overview F7). Each component either relied on passive refresh via L3 `apply_theme` (the root of tension T2), or read the value once at mount and never updated again. To let components hold their own theme (Plan C), `theme.py` must first provide a broadcast primitive for "the theme has changed."


## A.2 Deliverables


| Symbol | Form | Responsibility |
|---|---|---|
| `subscribe(listener) -> Callable[[], None]` | Function | Register a listener and return an **unsubscribe function**; unsubscribe is idempotent (repeated removal does not raise `ValueError`), so components' `on_unmount` needs no coordination |
| `_listeners: list[Callable[[], None]]` | Module-level list | Subscriber container (non-exported symbol) |
| `_notify()` | Function | Synchronously dispatch after `set_theme` succeeds: isolated per-call via try/except, a single subscriber's exception is logged via `log.warning` and does not interrupt the broadcast |
| `set_theme(name)` | Function (extended) | After validation + updating `_active`, append the `_notify()` call; unknown theme raises `KeyError` first, **no notification** |


Design constraints aligned:


- **Callback list rather than EventBus** (Rule Four "1:N low-frequency broadcast → callback list" whitelist mechanism): same-thread synchronous dispatch, no string event names, no global bus.

- `log = tracing.get_logger(__name__)` (project logging convention; lazy `%` placeholder formatting).

- `collections.abc.Callable` import (pyright strict full-annotation requirement).


## A.3 Design Highlights


1. **The unsubscribe function is returned by `subscribe`**, and the component holds it as the `_theme_unsubscribe` attribute (Plan C's unified pattern), avoiding exposing `_listeners` to external deletion/iteration.

2. **Exception isolation is inside `_notify`**: one bad subscriber must not block the rest (vim's colorscheme switch should never be stuck by a single widget's bug); exceptions are swallowed but logged, not silently ignored.

3. **No notification on failure**: `set_theme` raises `KeyError` first for unknown themes, and broadcast only happens after "a real switch occurred" — subscribers don't need to handle phantom "switch failed" events.

4. **Broadcast timing = after state update**: reading `theme.active()` inside a subscriber callback is guaranteed to get the new theme, with no race where "notification received but old value read."


## A.4 Acceptance Evidence (`tests/test_theme_subscribe.py`, 4 cases)


| Case | Assertion |
|---|---|
| `test_subscribe_listener_notified_on_set_theme` | After subscribing, two `set_theme` calls each trigger the callback once |
| `test_unsubscribe_stops_notifications_and_is_idempotent` | No trigger after unsubscribe; second unsubscribe is a no-op, not `ValueError` |
| `test_failing_listener_does_not_block_broadcast` | A subscriber raises `RuntimeError`, yet subscribers after it still receive the callback |
| `test_failed_set_theme_does_not_notify` | Unknown theme raises `KeyError` and subscribers get zero callbacks |


Measured: `pytest tests/test_theme_subscribe.py -q` → **4 passed**.


## A.5 Test Hygiene


All cases unsubscribe in `finally` + reset via `set_theme("mocha")` — the theme is **process-global state** (a known pitfall of the textual-pilot-smoke skill), so cross-case leakage must be prevented.
