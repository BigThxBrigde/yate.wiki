# perf-audit-fixes-terminal-plan-b (Member A2: P9)

Overview: [overview.md](overview.md). Evidence source: [review record](../../reviews/2026-10-26-perf-audit.md) §Major P9.

## I. Objective

**P9 (major)**: The integrated terminal's VT parsing runs on the UI event loop — the read thread dispatches each output chunk (up to 64KB) via `call_soon_threadsafe`, and `_on_output` (editor_view/terminal.py:195-205) synchronously calls `emulator.feed(data)` (emulator.py:201-211, character-by-character `_consume → _ground → _print → _char_width`, with 2 `unicodedata` calls per printed character plus one 8-field Cell allocation per character), with no budget cap. Under burst output the main loop is saturated by parsing, causing UI stalls.

## II. Exclusive Files (only these may be changed; stop and report anything outside the list)

Product code:

- `yate/editor_term/emulator.py` (only touch if the implementation needs to expose a batch interface; the work is expected mainly on the component side)

- `yate/editor_view/terminal.py`

Related tests (may modify / may add cases):

- `tests/test_terminal_emulator.py`, `tests/test_terminal.py`,

  `tests/test_pty_proc.py`, `tests/test_app_terminal.py`

## III. Implementation Notes

1. Change `TerminalPanel._on_output` (terminal.py:195-205) to: append the chunk to an instance-level `bytearray` buffer, then `self.call_after_refresh(self._drain_output)` (dedupe: if a pending drain already exists, do not schedule another); `_drain_output` feeds the entire buffer to the emulator each frame and clears it.

2. Buffer cap: e.g. 1 MiB — when exceeded, `_on_output` drains synchronously immediately (to prevent unbounded growth when output rate exceeds frame rate); name the cap constant at module level.

3. The semantics of `self._grid_seq += 1; self.refresh()` after `feed` remain unchanged (still inside drain).

4. Do not change the parsing algorithm itself in emulator.py (the ASCII batch fast path is out of scope); if the feed interface needs no change, this file gets zero modifications.

5. Multi-instance / shutdown timing: if a pending drain exists when the panel is removed, prevent the `call_after_refresh` callback from reaching an unmounted component after unmount (Textual is usually safe, but still check liveness at the start of drain).

## IV. Acceptance Commands (within worktree)

```powershell

Set-Location d:\Programming\yate-perf-audit

.\.venv\Scripts\python.exe -m pyright yate/

.\.venv\Scripts\python.exe -m pytest tests/test_terminal_emulator.py tests/test_terminal.py tests/test_pty_proc.py tests/test_app_terminal.py -q

```

Add test cases: continuous multi-chunk output merged per frame yields correct final content (parsed result after concatenating multiple chunks matches per-chunk parsing); the buffer-overflow path drops no bytes.

## V. Report Format

Change list → command and result summary → deviations and unresolved items.

## VI. Risks and Rollback

Frame merging introduces single-frame parsing latency (imperceptible under normal output volume); the cap serves as a safety net against growth.

Rollback: this member's deliverable is committed separately and can be reverted independently.
