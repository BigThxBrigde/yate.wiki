# Plan A — Theme Broadcast Infrastructure: `theme.py` Subscribe/Dispatch Mechanism

> Status: ✅ **Completed** (2026-09-27) · Prerequisites: none · Successor:
> [Plan C](theme-ownership-refactoring-widget-theme-selfhold-plan-c.md)
> Exclusive files: `yate/editor_view/theme.py`, `tests/test_theme_subscribe.py`
> Gates: `pytest tests/test_theme_subscribe.py -q` → **4 passed**;
> `pyright yate/ tests/ tools/` → 0 diagnostics

---

## A.1 Background

Before the refactor, `theme.set_theme()` only mutated the process-level global `_active`
and returned immediately — **there was no notification mechanism at all** (master plan
F7). Components either refreshed passively via the L3 `apply_theme` (the root of the T2
tension) or read once at mount time and never updated again. To let components hold
their own theme state (Plan C), `theme.py` must first provide the "theme changed"
broadcast primitive.

## A.2 Deliverables

| Symbol | Form | Responsibility |
|---|---|---|
| `subscribe(listener) -> Callable[[], None]` | function | Registers a listener and returns an **unsubscribe function**; unsubscription is idempotent (repeated removals do not raise `ValueError`), so components need no coordination in `on_unmount` |
| `_listeners: list[Callable[[], None]]` | module-level list | Subscriber container (non-exported symbol) |
| `_notify()` | function | Synchronously dispatches after `set_theme` succeeds: each listener wrapped in try/except isolation; an exception from a single subscriber is logged via `log.warning` without interrupting the broadcast |
| `set_theme(name)` | function (extended) | After validation + updating `_active`, appends a `_notify()` call; an unknown theme raises `KeyError` first, **no notification** |

Design constraint alignment:

- **Callback list rather than an EventBus** (Rule 4's whitelisted mechanism for "1:N
  low-frequency broadcast → callback list"): same-thread synchronous dispatch, no string
  event names, no global bus.
- `log = tracing.get_logger(__name__)` (project logging convention; `%` placeholders for
  lazy formatting).
- `collections.abc.Callable` import (pyright strict full-annotation requirement).

## A.3 Design Points

1. **The unsubscribe function is returned by `subscribe`**, and components hold it as a
   `_theme_unsubscribe` attribute (the unified pattern for Plan C), avoiding exposing
   `_listeners` for external deletion during traversal.
2. **Exception isolation inside `_notify`**: one bad subscriber must not block the others
   (vim colorscheme switching should never be wedged by a single widget's bug);
   exceptions are swallowed but logged, not silenced.
3. **No notification on failure**: `set_theme` raises `KeyError` first for an unknown
   theme; the broadcast only happens after "the switch actually happened" — subscribers
   never need to handle phantom "switch failed" events.
4. **Broadcast timing = after the state update**: inside a subscriber callback,
   `theme.active()` is guaranteed to return the new theme; there is no race where "the
   notification arrives but a stale value is read".

## A.4 Acceptance Evidence (`tests/test_theme_subscribe.py`, 4 cases)

| Case | Assertions |
|---|---|
| `test_subscribe_listener_notified_on_set_theme` | After subscribing, each of two `set_theme` calls triggers one callback |
| `test_unsubscribe_stops_notifications_and_is_idempotent` | No more callbacks after unsubscribing; a second unsubscribe is a no-op, not a `ValueError` |
| `test_failing_listener_does_not_block_broadcast` | A subscriber raises `RuntimeError`; subscribers after it still receive callbacks |
| `test_failed_set_theme_does_not_notify` | An unknown theme raises `KeyError` and subscribers receive zero callbacks |

Measured: `pytest tests/test_theme_subscribe.py -q` → **4 passed**.

## A.5 Test Hygiene

All cases unsubscribe in `finally` and reset with `set_theme("mocha")` — the theme is
**process-global state** (a known pitfall of the textual-pilot-smoke skill), so leakage
between cases must be prevented.
