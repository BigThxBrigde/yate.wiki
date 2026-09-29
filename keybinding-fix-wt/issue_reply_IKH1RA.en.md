# Issue IKH1RA Reply Draft (for manual pasting, not auto-published)

> **2026-09-28 Verification Warning (draft unpublished; update the wording per this before pasting)**:
> 1. `editor_view/keys.py` written in paragraph 1 has been migrated to `yate/keyproto/legacy.py` by PB1 (original file deleted);
> 2. Paragraph 3's "`ctrl+1` is physically unreachable under WT/conhost" **is outdated**: after chord-driven + win32-input-mode
>    frame decoding (PB2/PB6) landed, `ctrl+1` is reachable on Windows (real-machine 12/12 PASS, see the PB6 row in `keybinding-fix-wt-steps-plan-g.md`);
>    the current user-facing wording is in `yate/resources/manual.en.md:374-385` / `manual.zh.md:358-368`;
> 3. The verification numbers (255 targeted / 1228 full) are values as of 2026-09-26; the 2026-09-28 measurement was 1354 collected in total, exit 0.
> The draft body is preserved as history and has not been rewritten.

> Original: https://gitee.com/jermaine/yate/issues/IKH1RA
> "Some KeyBindings fail under Windows Terminal: `ctrl+p`, `ctrl+1`, `ctrl+/`, etc., but `ctrl+q`, `ctrl+w` work fine"

---

Thanks for the report; the issue has been located and fixed (branch `issues/keybinding-fix-wt`). The three keys actually fall into two categories of causes:

**1. `ctrl+/` — naming drift (fixed, all platforms)**

Traditional terminals encode `ctrl+/` as the C0 byte `\x1f`; after receiving it, Textual names it `ctrl+underscore`
instead of `ctrl+/`, but yate's `event_to_raw` mapping table only registered the latter, so the keypress was silently dropped.
The mapping has been added (`editor_view/keys.py`), a display entry was added to the alias table (`keymaps/base.py`) as well,
and this also fixed the garbled display of that key in the help panel (F1). After the fix, `ctrl+/` toggles keymaps in all terminals.

**2. `ctrl+p` — dispatch-layer issue (fixed along with the layering refactor)**

At the time the issue was filed, keypresses first went through the keymap's raw dispatch: the vsc keymap has a `ctrl+p` binding so it worked, while the vim keymap
had no binding and unrecognized keys were swallowed, so it failed. After the layering refactor, `ctrl+p` was promoted to a global dispatch branch (ahead of
the keymap), and it now works under both vim/vsc keymaps.

**3. `ctrl+1` — terminal limitation (documented; a definitive fix is scheduled separately)**

conhost does not encode `Ctrl`+digit as C0 bytes (digit keys have no historical encoding under Ctrl), and Textual's
Windows driver only reads characters, not keyboard state bits, so modifier information is lost before it reaches the application; Windows
Terminal also does not currently support the kitty keyboard protocol (CSI-u). So `ctrl+1` is physically unreachable under WT/conhost,
and only CSI-u terminals such as kitty / WezTerm can use it. The manual and README note the compatibility and alternative paths
(`Alt+Shift+P` command palette / `:` command line). A complete solution requires building a Windows input channel that reads
`dwControlKeyState` (win32-input-mode); a refactor plan exists and is scheduled separately.

`ctrl+q` / `ctrl+w` have always worked because they have standard C0 encodings (`\x11` / `\x17`) and are not affected by either of the above two problems.

Verification: 255 targeted / 1228 full tests passed, pyright strict with zero diagnostics; the real-machine matrix is in the plan document
`.trae/documents/keybinding-fix-wt/`.
