# Issue IKH1RA Reply Draft (for manual pasting, not auto-published)



> **Implementation status**: ✅ Implemented — full cross-check on 2026-10-05: documentation statements are consistent with code artifacts.

> 1. The `editor_view/keys.py` referenced in the first paragraph of the body has been migrated to `yate/keyproto/legacy.py` along with PB1 (original file deleted);

> 2. The claim in paragraph 3 that "`ctrl+1` is physically unreachable under WT/conhost" is **outdated**: after the chord driver + win32-input-mode frame decoding

>    (PB2/PB6) landed, `ctrl+1` is now reachable on Windows (real-device 12/12 PASS, see `keybinding-fix-wt-steps-plan-g.md` PB6 row);

>    the current user-facing statement is in `yate/resources/manual.en.md:374-385` / `manual.zh.md:358-368`;

> 3. The verification numbers (255 targeted / 1228 full-suite) are point-in-time values from 2026-09-26; the 2026-09-28 measured run was full-suite 1354 collected, exit 0.

> The draft body is preserved as historical and has not been rewritten.



> Original: https://gitee.com/jermaine/yate/issues/IKH1RA

> "Some KeyBindings fail under Windows Terminal: `ctrl+p`, `ctrl+1`, `ctrl+/`, etc., but `ctrl+q`, `ctrl+w` work normally"



---



Thanks for the report. The problem has been identified and fixed (branch `issues/keybinding-fix-wt`). The three keys actually fall into two categories of root causes:



**1. `ctrl+/` — naming drift (fixed, all platforms)**



Traditional terminals encode `ctrl+/` as the C0 byte `\x1f`; when Textual receives it, it names it `ctrl+underscore`

rather than `ctrl+/`, while yate's `event_to_raw` mapping table only registered the latter, causing the key to be silently dropped.

The mapping has been added (`editor_view/keys.py`), and a display entry was added to the alias table (`keymaps/base.py`),

which also fixed the issue where the key showed garbled text in the help panel (F1). After the fix, `ctrl+/` can switch keymaps in all terminals.



**2. `ctrl+p` — dispatch layering issue (fixed along with the layering refactor)**



When the issue was filed, key presses first went through the keymap's raw dispatch: the vsc keymap has a `ctrl+p` binding so it worked, but the vim keymap

had no binding and unrecognized keys were swallowed, so it failed. After the layering refactor, `ctrl+p` was promoted to a global dispatch branch (ahead of

the keymap), and it works under both vim and vsc keymaps.



**3. `ctrl+1` — terminal limitation (documented; a proper fix is scheduled separately)**



conhost does not encode `Ctrl`+digit as a C0 byte (digit keys have no historical encoding under Ctrl), and Textual's

Windows driver only reads characters, not keyboard state bits, so the modifier information is lost before it reaches the application; Windows

Terminal also does not currently support the kitty keyboard protocol (CSI-u). Therefore `ctrl+1` is physically unreachable under WT/conhost,

and only CSI-u terminals such as kitty / WezTerm can use it. The manual and README already mark the compatibility and alternative paths

(`Alt+Shift+P` command palette / `:` command line). A complete solution requires building a custom Windows input channel to read

`dwControlKeyState` (win32-input-mode); a refactor plan exists and is scheduled separately.



`ctrl+q` / `ctrl+w` have always worked normally, because they have standard C0 encodings (`\x11` / `\x17`) and are not subject to the two categories above.



Verification: 255 targeted / 1228 full-suite tests passed, pyright strict with zero diagnostics; the real-device matrix is in the plan document

`.trae/documents/keybinding-fix-wt-plans/`.
