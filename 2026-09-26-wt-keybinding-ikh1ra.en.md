# yate Code Review — Windows Terminal Keybinding Failure (IKH1RA) — 2026-09-26



## Windows Terminal Keybinding Failure (IKH1RA) — 2026-09-26



- [x] **Under WT, `ctrl+p` / `ctrl+1` / `ctrl+/` fail, while `ctrl+q` / `ctrl+w` work normally**

  ([Gitee IKH1RA](https://gitee.com/jermaine/yate/issues/IKH1RA), branch `issues/keybinding-fix-wt`)

  **Root cause (empirically verified, Textual 8.2.8):** ① `ctrl+/`: the legacy terminal sends the C0 byte `\x1f`, and Textual names it `ctrl+underscore`, but `event_to_raw` only registers `ctrl+/` → the key is silently dropped; ② `ctrl+1`: conhost does not assign a C0 code to Ctrl+digit; Textual's win32 driver (`drivers/win32.py`) only reads `uChar` and not `dwControlKeyState`, so the modifier key is lost, and WT does not support kitty CSI-u → physically unreachable; ③ `ctrl+p`: at the time of filing the issue (09-19), there was no `event.key` branch before keymap dispatch; vsc had a `\x10` raw binding while vim had none and swallowed the key → only vsc works.

  **Remediation:** `ctrl+p` was fixed in the layered refactoring at `9fa5ac8` (`Editor.handle_key` global branch, vim/vsc dual keybindings take effect); `ctrl+/` was fixed by adding the `underscore` entry to `_CTRL_PUNCT` in `keys.py` and a display alias to `KEY_ALIASES` in `base.py` (all platforms, incidentally eliminating garbled text in the help panel); `ctrl+1` is documented as kitty/CSI-u-only (bilingual manual + README, alternative path `Alt+Shift+P`); a complete fix requires Plan B: building a custom input channel (`win-keybinding-plan.md`, scheduled separately).

  **Evidence:** targeted 255 / full 1228 passed, pyright 0 diagnostics; commits `b03e40f` `ff3cfc0` `678c02c` `f26e65d`; plan and execution records at [keybinding-fix-wt](../documents/keybinding-fix-wt-plans/overview.md).

  **On-device retest and Phase A (2026-09-26, `YATE_TRACE=1` forensics):** First round of retest: under vim only ctrl+q works → the probe confirmed the current code's pilot layer works fully (previously suspected to be a mis-test from old code) → the trace adjudicated the **true root cause**: the WT win32 driver names ctrl+punctuation as long names (`ctrl+right_square_bracket` / `ctrl+circumflex_accent` / `ctrl+underscore`) which `event_to_raw` does not recognize → key is dropped; but `event.character` still carries the correct C0 byte.

  Fix = PA2b generic fallback (table miss and character<0x20 → adopt directly, `1db6175`) + PA1 entry logging + PA3 vim guard (reverse drill effective). Retest trace: all four keys work, zero unmapped. **Remaining: ctrl+1 is lost at the physical layer** (no event line in trace); Phase B (win32-input-mode driver chord) is the only solution and is pending start.
