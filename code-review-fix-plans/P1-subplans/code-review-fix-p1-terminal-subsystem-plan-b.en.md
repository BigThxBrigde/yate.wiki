# SP2 — Terminal Subsystem Robustness (S6 + S10 + S16 + S32 + S43)

> Sources: [P1 batch two (S6/S10)](../code-review-fix-suggestions-plan-b.md),
> [batch three (S16)](../code-review-fix-suggestions-plan-b.md),
> [batch four (S43)](../code-review-fix-suggestions-plan-b.md),
> [batch six (S32)](../code-review-fix-suggestions-plan-b.md).
> For the unified gates see [README §5](overview.md).

## Items

| Item | Evidence anchor | Content | Size |
|---|---|---|---|
| S6 | [emulator.py:426-430](../../../../yate/editor_term/emulator.py) | Wide characters dropped at the last column (only autowrap is set) | M |
| S10 | [pty_proc.py:557-566](../../../../yate/editor_term/pty_proc.py) | `_exit_code` three-state ambiguity (STILL_ACTIVE and API failure both yield None) | M |
| S16 | [terminal.py:280](../../../../yate/editor_view/terminal.py) | Dead conditional branch `cell.char if cell.char != " " else " "` | S |
| S32 | [terminal.py:104-121](../../../../yate/editor_view/terminal.py) | After PTY spawn failure the panel stays blank forever and cannot be revived | M |
| S43 | [pty_proc.py:78](../../../../yate/editor_term/pty_proc.py) | `except BaseException:` lacks a rationale comment (other broad catches in the same file have one) | S |

## Exclusive File List (only these may be modified)

- `yate/editor_term/emulator.py`
- `yate/editor_term/pty_proc.py`
- `yate/editor_view/terminal.py`
- `tests/test_terminal_emulator.py`, `tests/test_pty_proc.py`, `tests/test_terminal.py`
  (new cases)

## Implementation Steps

1. **Step 0 Re-verification**: confirm all five anchors one by one (focus: whether S32's
   `self.proc = proc` is still before `await proc.start()`).
2. **S6**: when a wide character hits `col == width - 1`, wrap first, then place it
   fully at column 0 of the new line, semantically aligned with the existing delayed
   autowrap mechanism (P1 policy: wrap first, place second). Behavior for wide
   characters mid-line is unchanged.
3. **S10**: add an internal `_exit_code_or_failed()` distinguishing the three states
   `running / failed / code`; the public `exit_code` signature is unchanged; call sites
   (status bar polling) adopt the new method as needed.
4. **S16**: simplify the branch to `cell.char`, deleting the tautological condition.
5. **S32**: on the spawn-failure branch reset `proc=None`, `dead=True`, returning the
   panel to a revivable state.
6. **S43**: add a one-line rationale comment (re-raise, no exception swallowing; pure
   compliance).
7. **Guard tests**: S6 wide character at end of line → appears at column 0 of the next
   line, mid-line unchanged; S10 one case per state (live process / exited / invalid
   handle, explicit skip where the platform does not apply); S32 monkeypatch spawn to
   raise → dead state and revival path reachable; S16 existing terminal rendering cases
   all green.
8. **Sub-agent gates**:
   ```Shell
   .venv\Scripts\python.exe -m pyright yate/editor_term/emulator.py yate/editor_term/pty_proc.py yate/editor_view/terminal.py tests/test_terminal_emulator.py tests/test_pty_proc.py tests/test_terminal.py
   .venv\Scripts\python.exe -m pytest tests/test_terminal_emulator.py tests/test_pty_proc.py tests/test_terminal.py -q
   ```

## Notes

- S10's Windows path (`STILL_ACTIVE`) cannot be tested on POSIX CI: follow the file's
  existing platform-skip convention.
- S6 touches terminal semantics; before changing, state in the report the interaction
  order with the existing autowrap (write first, wrap second).
