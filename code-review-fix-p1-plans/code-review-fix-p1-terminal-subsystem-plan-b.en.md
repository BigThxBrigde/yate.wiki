# SP2 — Terminal Subsystem Robustness (S6 + S10 + S16 + S32 + S43)



> **Implementation status**: ✅ Implemented — 2026-10-05 full cross-check: documentation statements are consistent with code artifacts.

> ](../code-review-fix-plans/code-review-fix-suggestions-plan-b.md)、](../code-review-fix-plans/code-review-fix-suggestions-plan-b.md)。

> See the unified gate in [README §5](overview.md).



## Items



| Item | Evidence anchor | Content | Size |

|---|---|---|---|

| S6 | [emulator.py:426-430](../../../yate/editor_term/emulator.py) | Wide character dropped at the last column (only sets autowrap) | M |

| S10 | [pty_proc.py:557-566](../../../yate/editor_term/pty_proc.py) | `_exit_code` three-state ambiguity (STILL_ACTIVE and API failure both map to None) | M |

| S16 | [terminal.py:280](../../../yate/editor_view/terminal.py) | Dead conditional branch `cell.char if cell.char != " " else " "` | S |

| S32 | [terminal.py:104-121](../../../yate/editor_view/terminal.py) | Panel stays permanently blank and cannot be revived after PTY spawn failure | M |

| S43 | [pty_proc.py:78](../../../yate/editor_term/pty_proc.py) | `except BaseException:` lacks a rationale comment (other broad catches in the same file all have one) | S |



## Exclusive file list (only these may be changed)



- `yate/editor_term/emulator.py`

- `yate/editor_term/pty_proc.py`

- `yate/editor_view/terminal.py`

- `tests/test_terminal_emulator.py`, `tests/test_pty_proc.py`, `tests/test_terminal.py` (new test cases)



## Implementation steps



1. **Step 0 — Review**: Confirm each of the five anchors one by one (key point: whether S32's `self.proc = proc` is still before `await proc.start()`).

2. **S6**: When a wide character is at `col == width - 1`, first perform a line break, then place it fully at col 0 of the new line, aligning with the existing autowrap deferred-line-break semantics (P1 strategy: break first, then place). Behavior of wide characters in the middle of a line is unchanged.

3. **S10**: Add an internal `_exit_code_or_failed()` to distinguish the three states `running / failed / code`; the public `exit_code` signature is unchanged; call sites (status bar polling) adopt the new method as needed.

4. **S16**: Simplify the branch to `cell.char`, removing the identity condition.

5. **S32**: In the spawn-failure branch, reset `proc=None`, `dead=True` so the panel returns to a respawnable state.

6. **S43**: Add a one-line rationale comment (re-raise does not swallow the exception; purely for compliance).

7. **Guard tests**: S6 wide char at line end → appears at the first column of the next line, middle-of-line unchanged; S10 one test per state (live process / exited / invalid handle, explicit skip where platform-inapplicable); S32 monkeypatch spawn to raise → dead state and respawn path reachable; S16 existing terminal rendering tests all green.

8. **Subagent gate**:

   ```Shell

   .venv\Scripts\python.exe -m pyright yate/editor_term/emulator.py yate/editor_term/pty_proc.py yate/editor_view/terminal.py tests/test_terminal_emulator.py tests/test_pty_proc.py tests/test_terminal.py

   .venv\Scripts\python.exe -m pytest tests/test_terminal_emulator.py tests/test_pty_proc.py tests/test_terminal.py -q

   ```



## Notes



- S10's Windows path (`STILL_ACTIVE`) cannot be tested on POSIX CI: follow the file's existing platform-skip convention.

- S6 involves terminal semantics; before changing, document in the report the interaction order with the existing autowrap (write first, then wrap).
