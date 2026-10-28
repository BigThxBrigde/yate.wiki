# perf-audit-fixes-prompt-search-plan-h（Member C2：P8）

Overview: [overview.md](overview.md). Evidence source: [review record](../../reviews/2026-10-26-perf-audit.md) §Major P8.

## 一、Goal

**P8（major）**: Real-time search re-scans the entire document on every keystroke and lacks debouncing — `_live_search`

(prompt_flows.py:57-61) calls `Search.update()` synchronously on every keystroke in `on_input_changed` when searching prompts (search.py:50-64, walks every line with `finditer` to rebuild all matches).

Other long-task paths in this repo all have debouncing precedents (completion 0.12s, highlighting 0.08s, find & replace 0.3s, LSP 0.25s); this one alone is missing it.

## 二、Exclusive Files (only these may be changed; stop and report anything outside the list)

Product code:

- `yate/flows/prompt_flows.py`

Related tests (may modify / add cases):

- `tests/test_app_find.py`, `tests/test_modals.py`, `tests/test_app_render.py`

## 三、Implementation Notes

1. Add debouncing to `_live_search`: a module-level constant window (use 0.12s, aligned with the completion precedent), reschedule via `asyncio.get_running_loop().call_later` — on each input, cancel the old timer and schedule a new one (precedent: the timer pattern in manager.py's `notify_edit`; if there is already a similar debouncing precedent within prompt_flows, prefer aligning with it);

2. Keep the empty-query immediate-clear branch synchronous (clearing highlights is cheap, and users expect instant feedback when they empty the query);

3. When the debounced callback runs, use the **latest** query (the timer carries doc/prompt references, and the callback reads the current input value — keep consistent with the existing `_live_search` parameter-fetching approach to avoid stale queries);

4. Cancel the pending timer when the prompt closes/cancels (to prevent the callback from reaching an already-closed prompt — handle it at the flow lifecycle hook, referencing this file's existing cleanup pattern);

5. No changes to the `Search` core (editor_core/search.py) (owned by plan-e).

## 四、Acceptance Commands (within worktree)

```powershell

Set-Location d:\Programming\yate-perf-audit

.\.venv\Scripts\python.exe -m pyright yate/

.\.venv\Scripts\python.exe -m pytest tests/test_app_find.py tests/test_modals.py tests/test_app_render.py -q

```

Add test cases: continuous input triggers a full scan only once (after debouncing); clearing the query clears highlights instantly; timer does not reach the prompt after it is closed.

## 五、Report Format

Change list → command and result summary → deviations and unresolved items.

## 六、Risk and Rollback

The 0.12s debounce introduces a highlighting delay (imperceptible magnitude, consistent with the completion precedent).

Rollback: this member's output is committed separately and can be reverted independently.
