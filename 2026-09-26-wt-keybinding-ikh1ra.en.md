# yate Code Review — Windows Terminal Keybinding Failures (IKH1RA) — 2026-09-26

## Windows Terminal Keybinding Failures (IKH1RA) — 2026-09-26

- [x] **Under WT, `ctrl+p` / `ctrl+1` / `ctrl+/` fail while `ctrl+q` / `ctrl+w` work fine**
  ([Gitee IKH1RA](https://gitee.com/jermaine/yate/issues/IKH1RA), branch `issues/keybinding-fix-wt`)
  **Root cause (verified on-site, Textual 8.2.8):** ① `ctrl+/`: legacy terminals send the C0 byte `\x1f`, which Textual names
  `ctrl+underscore`, while `event_to_raw` only registers `ctrl+/` → the key is silently dropped; ② `ctrl+1`: conhost does not assign
  a C0 code for Ctrl+digits, and Textual's win32 driver (`drivers/win32.py`) reads only `uChar`, not `dwControlKeyState`,
  so modifiers are lost; WT also does not support kitty CSI-u → physically unreachable; ③ `ctrl+p`: at the time the issue was filed (09-19) there was no event.key branch before
  keymap dispatch; vsc had a `\x10` raw binding while vim had no binding and swallowed the key → only vsc worked.
  **Resolution:** `ctrl+p` was fixed by the layered refactor in `9fa5ac8` (`Editor.handle_key` global branch, both vim/vsc keybindings work);
  `ctrl+/` was fixed by adding an `underscore` entry to `_CTRL_PUNCT` in `keys.py` plus a display alias in `KEY_ALIASES` in `base.py`
  (all platforms, incidentally eliminating garbled text in the help panel); `ctrl+1` was documented as kitty/CSI-u-only
  (bilingual manual + README, alternative path `Alt+Shift+P`); a complete cure requires plan B — a self-built input channel
  (`win-keybinding-plan.md`, scheduled separately).
  **Evidence:** targeted 255 / full suite 1228 passed, pyright 0 diagnostics; commits `b03e40f` `ff3cfc0` `678c02c`
  `f26e65d`; see [keybinding-fix-wt](../documents/keybinding-fix-wt/overview.md) for the plan and execution records.
  **Real-machine retest and Phase A (2026-09-26, evidence gathered with `YATE_TRACE=1`):** in the first retest round only ctrl+q worked under vim →
  probes proved the current code passes fully at the pilot layer (the earlier failure was suspected to be a mis-test on old code) → trace adjudication surfaced the **real root cause**: the WT win32
  driver names ctrl+punctuation keys with long names (`ctrl+right_square_bracket` / `ctrl+circumflex_accent` /
  `ctrl+underscore`) which the `event_to_raw` table does not recognize → keys dropped; however `event.character` still carries the correct C0 byte.
  Fix = PA2b generic fallback (table miss and character<0x20 → adopt it directly, `1db6175`) + PA1 entry logging +
  PA3 vim guard (reverse drill effective). Retest trace: all four keys pass, zero unmapped. **Remaining: ctrl+1 lost at the physical layer**
  (no event line in trace); Phase B (win32-input-mode driver chord) is the only solution, pending kickoff.
