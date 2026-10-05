# SP3 — editor_term Terminal (N7)

> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documentation self-description is consistent with code artifacts.

## Exclusive File List

**Product (explicitly authorized file-by-file in the task spec):**

- `yate/editor_term/emulator.py` (N7)

**Tests:** `tests/test_terminal_emulator.py` (additions only)

Do not touch any other files; report anything found outside scope to the main agent.

## Step 0: Current State Review

Verify the P2 original N7 anchor: whether `_soft_reset` (ESC c) still fails to exit the alternate screen. P1 wave two just modified this file (S6 wide-character last column, S16 dead branch), so use the current code as the baseline; if already fixed, skip implementation and only backfill.

## Item Execution

### N7 — `_soft_reset` (ESC c) exits the alternate screen

1. **Input**: P2 original N7 line (add `self._exit_alt_screen()` or equivalent state reset, aligned with xterm RIS partial semantics).

2. **Steps**:

   - Read the current implementations of `_soft_reset` and `_exit_alt_screen`, confirm that the state-reset set after reuse is correct (alternate screen exit + RIS partial reset semantics for cursor/scroll region, using existing methods as the basis, do not invent new state);

   - If `_exit_alt_screen` does not exist or its semantics are too broad, apply the minimal change: just clear the alternate screen flag, and report the deviation.

3. **Output**: After writing `ESC c` in the alternate screen, `alt_screen` is False and returns to the primary screen.

4. **Acceptance**: Add a test case — enter alt screen → write `ESC c` → assert alt_screen False; existing emulator tests all pass (including the S6 wide-character case).

## Closing Checklist

- [ ] `.venv\Scripts\python.exe -m pyright yate/editor_term/emulator.py tests/test_terminal_emulator.py` → 0 diagnostics

- [ ] `.venv\Scripts\python.exe -m pytest tests/test_terminal_emulator.py -q` → exit 0

- [ ] Report: change list + actual commands run and results + calibration record

## Calibration Record

(2026-09-25 implementation)

- N7 anchor still exists. **Method name calibration**: the planned `_exit_alt_screen()` does not exist, so per pre-authorization an equivalent reset path was adopted — `_soft_reset` entry calls `self._set_alt_screen(False, save_cursor=False)`; the actual attribute name is `in_alt` (the plan wrote `alt_screen`). Guard: `test_soft_reset_in_alternate_screen_returns_to_primary`.
