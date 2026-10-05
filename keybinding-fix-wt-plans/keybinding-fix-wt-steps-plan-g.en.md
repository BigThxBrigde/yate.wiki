# Plan v3 — Step-by-Step Execution Plan (Probe-Verified Revision)



> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documented claims are consistent with code artifacts.

> **(2026-09-28 audit correction: the original "Phase A in progress / Phase B pending" status was stale — Phase A (PA1–PA4 + PA2b) and the Phase B body (PB1–PB4, PB5-r1, PB6) are all ✅ in the execution status table; the 2026-10-01 status header was rewritten to match the execution status table. See the execution status table at the end of the document.)**

> Supersedes: the root-cause assumptions of §A1/A2 in `keybinding-fix-wt-key-reachability-plan-f.md` (disproven by the `_probe_vim.py` probe); Phase B retains and simplifies.

> Probe conclusions (2026-09-26, current branch code):

> - vim + editor focus + `ctrl+p` → panel **opens** (branch precedes keymap, `editor.py:624`, wiring `handle_key=self.handle_key` editor.py:227)

> - vim any mode + `\x1f` → **toggle succeeds** (`vim.py:123` is the handle_key entry, mode-independent check)

> - `ctrl+e`(\x05) → consumed by vim (scroll semantics), as expected

> ** ⇒ Most likely explanation for the real-machine failure: the tested build was the old installed code; next most likely: the WT win32 driver names the `event.key` for `\x1f`/`\x10` differently than the pilot synthesizes.**

> ** ⇒ PA1's entry logging + real-machine `YATE_TRACE=1` re-test resolves it in one shot.**



---



## Phase A — Dispatch Layer Hardening + Evidence Chain (4 steps, commit after verifying each)



### PA1 — Entry-Level Key Forensics Logging



- **Change**: `yate/editor.py`, at the start of `Editor.handle_key` (before L566 `has_modal_screen`):

  ```python

  log.debug(

      "key event: key=%s character=%r focused=%s",

      event.key, event.character,

      type(self.app.focused).__name__ if self.app.focused else None,

  )

  ```

  tracing is off by default, zero cost; with `YATE_TRACE=1` a single real-machine run captures all `event.key` names.

- **Verify**: pyright 0; pilot full-suite no regression.

- **Commit**: `feat(editor): log key events at entry for terminal diagnostics`



### PA2 — event.key Alias Hardening (defend against driver naming differences)



- **Change**: `yate/editor_view/keys.py`, `_CTRL_PUNCT` add `"slash": 0x1F` (some Textual paths name `/` as `ctrl+slash`; already covers `/`, this defends against a third win32-driver form); confirm `\x10` has no alias risk (C0 0x10 has the single unique name `ctrl+p` across the whole chain).

- **Test**: `test_app_textual.py` `test_ctrl_and_alt` append `textual_key_to_raw("ctrl+slash") == "\x1f"`.

- **Verify**: targeted 4-file pytest + pyright.

- **Commit**: `fix(keymap): accept ctrl+slash alias for the 0x1f toggle byte`



### PA3 — vim Mode Regression Guard (lock in the probe-proven behavior)



- **Change**: `tests/test_dispatch_guards.py` rewrite:

  1. Keep the vsc guard;

  2. Add vim cases: `handle_raw_key("\x1f")` toggles to vim → editor focus → `press("ctrl+p")` panel opens; `press("ctrl+/")` and `handle_raw_key("\x1f")` both toggle back to vsc; after explorer focus `press("ctrl+1")` returns to editor;

  3. Unit-level: `VimKeymap.handle_key(ctx, "\x11")` consumes and returns True (without truly exiting, to avoid the pilot closing the app);

  4. **Reverse drill**: comment out the ctrl+p branch in `editor.py` → the vim guard must go red → revert; write the drill result into the commit message.

- **Verify**: pytest for that file + full-suite + pyright.

- **Commit**: `test(editor): pin vim-mode reachability for global chords`



### PA4 — Documentation Backfill + Real-Machine Re-test Guide



- **Change**:

  - This document checks PA status and measured numbers;

  - `overview.md` status table updated (v2 assumption disproven → v3);

  - `keybinding-fix-wt-gates-matrix-plan-e.md` re-test guide adds the **`YATE_TRACE=1` environment variable step**: set it before the real-machine re-test, and after running paste the `key event:` lines from the trace back (to adjudicate "driver naming difference vs old code");

  - `wt-keybinding-fix-plan.md` status line points to this document.

- **Commit**: `docs(keybinding): record probe findings and v3 plan`



### Phase A Acceptance Criteria



- vsc/vim dual keybindings: ctrl+p / ctrl+/ locked green at the **pilot layer**;

- Real-machine re-test (per PA4 guide) yields one of two conclusions: ① all pass → close IKH1RA except ctrl+1 (previously a mis-test of old code); ② still fails → trace gives the real `event.key` name, add mapping by name (PA2 mode extension); only if still failing proceed to Phase B driver layer.



### Real-Machine Re-test Guide (decisive experiment, follow this)



```powershell

# In the terminal under test (WT), inside the worktree directory:

$env:YATE_TRACE='1'

.venv\Scripts\python.exe -m yate <test directory>

# Re-test vim/vsc dual keybindings: ctrl+p, ctrl+/, ctrl+1; after exit inspect the trace

# (tracing lands in ~/.yate/data/logs/yate-*.log, see yate/logs.py):

Get-Content ~\.yate\data\logs\yate-*.log | Select-String "key event:"

```



Interpretation:

- If trace shows `key=ctrl+p` and the panel opens → the application layer fully works, the **previous real-machine test ran old (installed) code**; reinstall or use the worktree entry point; IKH1RA leaves only ctrl+1 → Phase B;

- If trace shows `key=ctrl+underscore` / some other name followed by `unmapped key event` → paste the name back, add mapping in PA2 mode;

- If there are no `key event:` lines at all → the event never reached `Editor.handle_key`, driver-layer issue confirmed → prioritize Phase B PB2.0 probing.



---



## Phase B — Windows Input Channel (the only solution for physically lost/colliding keys)



> **Applicable key list (verified by real-machine trace, 2026-09-26):**

> 1. **ctrl+1 and similar ctrl+digit**: no event lines in trace — conhost does not encode C0, win32 driver only reads `uChar` and not `dwControlKeyState`;

> 2. **ctrl+` vs ctrl+space**: both collapse to NUL (`ctrl+@`) in WT — current trade-off (`editor.py:587` exclusion +

>    `terminal.py:49` full-name set): editor focus → completion; terminal focus → close terminal. Under win32-input-mode

>    VK_OEM_3 ≠ VK_SPACE can be distinguished, so each gets its own behavior;

> 3. **ctrl+e / ctrl+shift+e distinction**: both `\x05` in legacy terminal.

> alt+digit similar (Textual maps to chars like `¡`).



> Simplified insight: Textual's `XTermParser` may **natively support** win32-input-mode frames (`\x1b[vk;mods;...u` form, same family as kitty CSI-u).

> If supported, PB2 downgrades from "build a driver" to "enable the protocol at startup + map key names", halving the work. PB2.0 probing decides the approach.



### PB1 — `yate/keyproto/` L0 Sub-package



- **Modules**: `chords.py` (`KeyChord` frozen dataclass: `vk: int`, `ctrl/alt/shift: bool`, `char: str`), `aliases.py` (chord → Textual key-name normalization: `ctrl+1`, `ctrl+shift+e`…), `legacy.py` (absorb the C0-table logic of `editor_view/keys.py`, keys.py becomes a forwarder).

- **Constraints**: L0, does not import yate upper layers (R4); PEP 695/3.12 style; pyright strict 0.

- **Verify**: new `tests/test_keyproto.py` full coverage + 13 architecture-guard cases + pyright.

- **Commit**: `feat(keyproto): add key chord model and legacy codec package`



### PB2 — Driver-Layer Chord Delivery (probe first, then implement)



- **PB2.0 probing**: feed `XTermParser` win32-input-mode frames (`\x1b[49;5;1u` form, conpty output once WT enables it) → if a key name with modifiers is parsed, take **PB2-light**: `EditorSession`/startup sequence issues `\x1b[>1u` in WT to enable the protocol + complete `event_to_raw`/chord-name mapping; if not parsed, take **PB2-full**: `YateWindowsDriver(textual.drivers.win32.Win32Driver)` subclass, `KEY_EVENT_RECORD` reads `dwControlKeyState` (`LEFT_CTRL_PRESSED|LEFT_ALT_PRESSED|SHIFT_PRESSED`), synthesizes chord by VK → `aliases.name(chord)`.

- **Change (when PB2-full)**: new file `yate/keyproto/driver_windows.py`; inject `YateApp` class attribute `DRIVER_CLASS` (`app.py`, Textual `App.driver_class` mechanism, condition: Windows and not explicitly configured).

- **Verify**: unit test (forged INPUT_RECORD sequence) + pilot full regression + architecture guard.

- **Commit**: `feat(keyproto): deliver full chords on windows (vk + modifiers)`



### PB3 — Configuration and Fallback



- **Change**: `yate/config.py` `_KNOWN_OPTIONS` add `key_protocol = auto|win32-input|legacy` (default auto: WT → win32-input, others legacy); `auto` auto-falls-back to legacy on probe failure and logs `log.info` once.

- **Verify**: config unit test + pilot smoke.

- **Commit**: `feat(config): add key_protocol option with auto detection`



### PB4 — Docs + `:keys` Troubleshooting Panel



- **Change**: bilingual manual "Terminal Compatibility" section rewritten (ctrl+1 works in WT under auto mode); `yate/diagnostics.py` `:keys` panel shows the last 20 keypresses (reusing the PA1 logging pipeline); README status table.

- **Commit**: `docs(manual): document key_protocol and ctrl+digit availability`



### PB5 — Real-Machine Matrix Re-test + Release



- Run `verify_matrix.ps1` across three terminals WT / conhost / VS Code (upgraded: includes all ctrl+1 expectations);

- All green → close IKH1RA (citing PA1 evidence chain) → release `v0.4.0`.



### PB6 — win32-input-mode (`CSI ?9001h`) Frame Decoding Integration (probe-verified artifact)



**Motivation** (2026-09-26 probe + 22:11 trace verified): the chord driver only reads conpty-synthesized legacy records; WT loses the VK+modifier keys in the record for keys that have legacy encoding (ctrl+shift+e→`\x05`, ctrl+1→`1`); but once `?9001h` is enabled, WT emits lossless frames for **all** keys (probe measured `ctrl+shift+e → [69;18;5;1;56;1_`, `ctrl+1 → [49;2;0;1;40;1_`, `ctrl+space → [32;57;32;1;40;1_`), and conpty passes the frames through **as text** into the record's UnicodeChar stream.



**Steps**:



1. `keyproto/frames.py` (new, L0 pure logic): `Win32InputFrame` model (vk/scan/char/flags/state/count, fields are decimal) + `Win32FrameStream` (cross-batch buffered streaming decode: extract complete frames `\x1b\[[0-9;]+_`, hold back tail partial-frame prefixes, return other text as-is) + `frame_to_key_name` (chord name / navigation key name, modifier keys and key-up return None) + `frame_to_char` (printable/control chars returned to the legacy parser) + `NAV_VK_NAMES` (arrows/page-up-down/insert/delete/F1-F24 → Textual canonical names);

2. `chords.py`: promote `_CTRL_BITS/_ALT_BITS/_SHIFT_BIT/_MODIFIER_VKS` to public constants (shared by frames and driver, eliminating dual sources of truth);

3. `driver_windows.py`: `start_application_mode` writes `\x1b[?9001h`, `stop_application_mode` adds `\x1b[?9001l`; `ChordEventMonitor.run` passes in-batch chars through `Win32FrameStream` first, frames synthesize `Key` events (reusing the `chord:` VK-level log format), residual text feeds the legacy parser; tighten the discard condition for zero-VK records with modifiers to "and character is empty" (prevent frame text from being wrongly discarded when carrying modifier bits);

4. `TerminalView.on_key` consumption-point forensics logging (TOGGLE_KEYS/ctrl+1/forwarding-to-PTY all visible) — fixes the self-evidence blind spot of "ctrl+space not delivered yet a panel toggle was observed";

5. Tests: use the probe's real frames as fixtures; `pb6_real_input_harness.py` for unattended real-machine verification (SendInput injects into a real WT window + trace assertions).



**ctrl+space paradox conclusion** (written down here to prevent recurrence): yate has no ctrl+space→terminal path (`TOGGLE_KEYS` does not include `ctrl+space`; the editor branch does unconditional completion on ctrl+space). Under legacy, ctrl+space/ctrl+` are both NUL (`ctrl+@` ∈ TOGGLE_KEYS) — closing the terminal on ctrl+space only happens when it arrives **in terminal focus** as NUL, which is the collision trade-off already recorded in the docstring; the 22:11 trace's zero ctrl+space records (no driver-level `chord:` line) = never arrived (IME hotkey interception), and the observed toggle came from same-window ctrl+shift+2 keystrokes (two terminal open/close events at 22:14:20/35) overlapping in time.



---



## Execution Status



| Step | Status | commit | Measured |
|---|---|---|---|
| v3 plan generated | ✅ | (with PA4 commit) | probe disproved v2 §A1/A2 root-cause assumption |
| PA1 entry logging | ✅ | `5a73fc7` | 150 passed / pyright 0 |
| PA2 alias hardening | ✅ | `1d1f3d8` | 188 passed / pyright 0 |
| PA3 vim guard | ✅ | `34ab059` | 2 passed; **reverse drill succeeded**: comment out ctrl+p branch → vim guard red (assert 1==2) / vsc guard still green (masked by keymap `\x10` binding — SP2 blind spot confirmed and recorded) |
| PA4 doc backfill | ✅ | `beea5e0` | — |
| **PA2b C0 fallback (real-machine trace adjudication artifact)** | ✅ | `1db6175` | trace confirmed: WT win32 driver names ctrl+] as `ctrl+right_square_bracket` (character still carries `\x1d`), ctrl+6 → `ctrl+circumflex_accent` (`\x1e`) → `event_to_raw` adds fallback: ctrl-chord table lookup misses and `event.character` is C0 (<0x20) → use directly; one-shot coverage of all unknown punctuation names, ctrl+p trace shows `key=ctrl+p` (canonical name, no unmapped); 191 passed / pyright 0 |
| **Phase A real-machine acceptance** | ✅ | — | 2026-09-26 19:06 re-test trace: `ctrl+right_square_bracket`×4 / `ctrl+underscore`×8 / `ctrl+p` all **without unmapped lines** (vs pre-fix 18:59 segment) → ctrl+], ctrl+6, ctrl+//, ctrl+p all work on real WT; `escape` closes panel normally |
| **PB1 keyproto L0 package** | ✅ | `5cd97d1` | chords/aliases/legacy three modules; `editor_view/keys.py` fully migrated into `keyproto/legacy.py` (3 importers updated in sync); test caught a real gap: `ctrl+\``/`ctrl+grave`/`ctrl+grave_accent` three names never mapped to NUL → fixed; 4+21 passed / pyright 0 |
| **PB2.0 probe conclusion** | ✅ | (with PB2 commit) | this Textual version has **no XTermParser byte-stream entry** (Windows reads records directly); and `WindowsDriver.start_application_mode` already enables kitty `>1u` but WT/conpty does not respond (trace confirms no ctrl+1 event) → protocol route is a dead end, **PB2-full record reading concluded** |
| **PB2 chord driver** | ✅ | `ce93090` | `keyproto/driver_windows.py`: `record_key_override` (pure function, VK+dwControlKeyState→KeyChord, CapsLock/NumLock/modifier/navigation VK exclusion) + `ChordEventMonitor` (stock loop + sole chord branch) + `YateWindowsDriver`; `YateApp.get_driver_class` selects chord driver on Windows (pilot/headless explicit HeadlessDriver requests unaffected). **name-first delivery**: all goes through the existing dispatch table, dispatch layer unchanged; 1235 passed / pyright repo-wide 0 |
| **PB3 `key_protocol` config** | ✅ | `33f91e5` | `auto` (default, Windows→chord driver)/`legacy` (stock driver escape valve)/`win32-input`; yaterc validation + `YateApp.get_driver_class` selects by config (`self.config` assigned before `super().__init__()`, since driver resolution happens inside App.__init__); 94 passed / pyright 0 |
| **PB4 docs** | ✅ | (this commit) | bilingual manual "Terminal Compatibility" rewritten (chord driver default behavior + legacy fallback semantics) + README bilingual ctrl+1 line update. **Deviation from plan: `:keys` troubleshooting panel deferred** — PA1 entry logging (`YATE_TRACE=1`) already covers the forensics need, a new screen is a separate feature, logged as a future nice-to-have |
| **PB5-r1 NUL naming second round (real-machine trace adjudication artifact)** | ✅ | `54ab508` | 21:08 trace: `ctrl+shift+2 character='\x00'`×21 = chord driver's naming for the Ctrl+@ key (VK 0x32+ctrl+shift, grave at Shift+2 position or manually simulated ctrl+@), **already reached yate** but treated as completion/no-op; `ctrl+underscore`×2 = ctrl+_ C0 byte (test key, unrelated to ctrl+\`); **ctrl+1 zero trace lines = never reached yate** (suspected host workbench consumed it). Fix: move `ctrl+2`/`ctrl+shift+2` from completion branch into TOGGLE_KEYS (under chord driver ctrl+space has its own name, no semantic ambiguity); `ctrl+@` keeps legacy completion semantics; chord driver adds VK-level forensics log (`chord: vk=… state=… -> name`); new pilot test locks ctrl+2/ctrl+shift+2 terminal toggle. 217 passed / pyright 0 |
| **PB5 real-machine matrix re-test** | ⏳ | — | `verify_matrix.ps1` three-terminal re-test (this round expects ctrl+1 fully working on WT/conhost/VS Code, ctrl+` toggles terminal, ctrl+space completion); **note: VS Code integrated terminal consumes ctrl+1/ctrl+\` at the workbench layer (yate never receives them, host behavior) — re-test must run in a standalone Windows Terminal / conhost, in VS Code use ctrl+shift+2 instead**; all green → close IKH1RA → release |
| **PB6 9001h frame decode integration** | ✅ | `afaf000` + `7b08070` + `fe4d92c` | `keyproto/frames.py` streaming frame decode + driver integration `\x1b[?9001h/l` + TerminalView consumption-point log (fills forensics blind spot). **Unattended real-machine acceptance (2026-09-26 23:58, SendInput injects real WT + YATE_TRACE assertions) 12/12 PASS**: x/down/ctrl+p/ctrl+shift+e/ctrl+1/ctrl+space/ctrl+\`/ctrl+q all arrived and fired once, app exited normally. Two real defects caught and fixed during the process: ① key-up frames (bKeyDown=0) misjudged as pressed by `flags in (0,1)` → double-fire per key, tightened to `flags == 1`; ② harness INPUT union padding error → SendInput rejected (GLE 87). **ctrl+space paradox IME conclusion reproduced**: one run had IME in Chinese state, `x` was synthesized into a Chinese char (trace `key=先`), down was consumed as the candidate-selection key, ctrl+space was intercepted by the hotkey — harness added `ensure_english_layout` (WM_INPUTLANGCHANGEREQUEST → US) to eliminate it. 1256 passed / pyright repo-wide 0 |
