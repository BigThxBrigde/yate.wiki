# SP3 — editor_term Terminal (N7)

> Wave 1 · Scale S · [the P2 original](../code-review-fix-nice-to-have-plan-c.md) is the sole source of truth.

## Exclusive File List

**Product (explicitly authorized file-by-file in the task brief):**
- `yate/editor_term/emulator.py` (N7)

**Tests:** `tests/test_terminal_emulator.py` (additions only)

Do not touch any other files; report out-of-scope findings to the main agent.

## Step 0: Status Re-Verification

Check the P2 original N7 anchor: whether `_soft_reset` (ESC c) still fails to exit the alternate screen. Wave 2 of P1 just modified this file
(S6 wide-character last column, S16 dead branch), so take the current code as the baseline; if it is already fixed, skip implementation and only backfill.

## Item Execution

### N7 — `_soft_reset` (ESC c) Exits the Alternate Screen

1. **Input**: the N7 line in the P2 original (add `self._exit_alt_screen()` or an equivalent state reset, aligning with part of the xterm RIS semantics).
2. **Steps**:
   - Read the current implementations of `_soft_reset` and `_exit_alt_screen`, and confirm the reset state set is correct after reuse
     (alt screen exit + cursor/scroll-region etc. partial RIS reset semantics — defer to the existing methods, do not invent new state);
   - If `_exit_alt_screen` does not exist or its semantics are too broad, take the minimal change: just clear the alt screen flag, and report the deviation.
3. **Output**: after writing `ESC c` while in the alternate screen, `alt_screen` becomes False and the terminal returns to the primary screen.
4. **Acceptance**: new test case — enter alt screen → write `ESC c` → assert alt_screen is False;
   all existing emulator test cases stay green (including the S6 wide-character cases).

## Wrap-Up Checklist

- [ ] `.venv\Scripts\python.exe -m pyright yate/editor_term/emulator.py tests/test_terminal_emulator.py` → 0 diagnostics
- [ ] `.venv\Scripts\python.exe -m pytest tests/test_terminal_emulator.py -q` → exit 0
- [ ] Report: change list + actually-run commands and results + calibration log

## Calibration Log

(Implemented 2026-09-25)

- The N7 anchor still exists. **Method name calibration**: the plan-nominated `_exit_alt_screen()` does not exist; per pre-authorization, an
  equivalent reset path was used — `_soft_reset` calls `self._set_alt_screen(False, save_cursor=False)` on entry;
  the attribute's real name is `in_alt` (the plan wrote `alt_screen`). Guard test: `test_soft_reset_in_alternate_screen_returns_to_primary`.
