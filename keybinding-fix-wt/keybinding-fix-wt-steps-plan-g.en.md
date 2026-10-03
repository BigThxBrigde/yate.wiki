# Plan v3 — Step-by-Step Execution Plan (Probe-Evidenced Revision)



> Status: **Phase A ✅ / Phase B main body ✅, only PB5 on-device matrix (three-terminal manual retest) ⏳**

> **(2026-09-28 review correction: the original "Phase A in progress / Phase B pending" status is outdated — Phase A (PA1–PA4 + PA2b) and the Phase B main body (PB1–PB4, PB5-r1, PB6) are all ✅ in the execution status table; the status header on 2026-10-01 was rewritten per the execution status table. See the execution status table at the end of the document.)**

> Supersedes: the root-cause assumptions in `keybinding-fix-wt-key-reachability-plan-f.md` §A1/A2 (falsified by the `_probe_vim.py` probe); Phase B is retained and simplified.

> Probe findings (2026-09-26, current branch code):

> - vim + editor focused + `ctrl+p` → panel **opens** (branch precedes keymap, `editor.py:624`, wiring `handle_key=self.handle_key` editor.py:227)

> - vim any mode + `\x1f` → **toggle succeeds** (`vim.py:123` is the handle_key entry point, mode-independent check)

> - `ctrl+e`(\x05) → consumed by vim (scroll semantics), as expected

> ** ⇒ Most likely explanation for the on-device failure: the installed (old) code was tested; second most likely: the WT win32 driver names `event.key` for `\x1f`/`\x10` differently from the pilot synthesis.**

> ** ⇒ PA1's entry logging + on-device `YATE_TRACE=1` retest gives a one-shot ruling.**



---



## Phase A — Dispatch Layer Hardening + Evidence Chain (4 steps, commit after verifying each)



### PA1 — Entry-Level Key Forensics Logging



- **Change**: at the start of `Editor.handle_key` in `yate/editor.py` (before L566 `has_modal_screen`):

  ```python

  log.debug(

      "key event: key=%s character=%r focused=%s",

      event.key, event.character,

      type(self.app.focused).__name__ if self.app.focused else None,

  )

  ```

  tracing is off by default, zero cost; with `YATE_TRACE=1` a single on-device run yields all `event.key` real names.

- **Verify**: pyright 0; pilot full run no regression.

- **Commit**: `feat(editor): log key events at entry for terminal diagnostics`



### PA2 — event.key Alias Hardening (defend against driver naming differences)



- **Change**: in `yate/editor_view/keys.py`, add `"slash": 0x1F` to `_CTRL_PUNCT` (some Textual paths name `/` as `ctrl+slash` rather than `ctrl+slash` → `/` already covered; this defends against the third win32 driver form); verify `\x10` has no alias risk (C0 0x10 has the single chain-wide name `ctrl+p`).

- **Test**: in `test_app_textual.py`, `test_ctrl_and_alt` add `textual_key_to_raw("ctrl+slash") == "\x1f"`.

- **Verify**: targeted 4-file pytest + pyright.

- **Commit**: `fix(keymap): accept ctrl+slash alias for the 0x1f toggle byte`



### PA3 — Vim-Mode Regression Guard (lock the probe-proven behavior)



- **Change**: rewrite `tests/test_dispatch_guards.py`:

  1. Keep the vsc guard;

  2. Add vim case: `handle_raw_key("\x1f")` toggles to vim → editor focused → `press("ctrl+p")` panel opens; `press("ctrl+/")` and `handle_raw_key("\x1f")` both toggle back to vsc; after explorer focused, `press("ctrl+1")` returns to editor;

  3. Unit-level: `VimKeymap.handle_key(ctx, "\x11")` consumes and returns True (does not truly exit, to avoid pilot closing the app);

  4. **Reverse drill**: comment out the ctrl+p branch in `editor.py` → the vim guard must turn red → revert; write the drill result into the commit message.

- **Verify**: pytest for that file + full suite + pyright.

- **Commit**: `test(editor): pin vim-mode reachability for global chords`



### PA4 — Documentation Backfill + On-Device Retest Guide



- **Change**:

  - Tick PA status and measured numbers in this file;

  - Update status table in `overview.md` (v2 assumption falsified → v3);

  - Add **`YATE_TRACE=1` environment variable step** to the retest guide in `keybinding-fix-wt-gates-matrix-plan-e.md`: set before on-device retest, and after running paste back the `key event:` lines from the trace (to rule on "driver naming difference vs old code");

  - Point the status line in `wt-keybinding-fix-plan.md` to this file.

- **Commit**: `docs(keybinding): record probe findings and v3 plan`



### Phase A Acceptance Criteria



- vsc/vim dual bindings: ctrl+p / ctrl+/ locked by all-green guards at the **pilot layer**;

- On-device retest (PA4 guide) yields one of two conclusions: ① all pass → close out IKH1RA except ctrl+1 (previously a false test of old code); ② still fails → trace gives the real event.key name, add mapping by name (PA2 pattern extension); only if still failing proceed to Phase B driver layer.



### On-Device Retest Guide (decisive experiment, follow exactly)



```powershell

# In the terminal under test (WT), under the worktree directory:

$env:YATE_TRACE='1'

d:\Programming\yate\.venv\Scripts\python.exe -m yate <test directory>

# Retest vim/vsc dual bindings: ctrl+p, ctrl+/, ctrl+1; after exiting inspect the trace

# (tracing lands in ~/.yate/data/logs/yate-*.log, see yate/logs.py):

Get-Content ~\.yate\data\logs\yate-*.log | Select-String "key event:"

```



Interpretation:

- If trace shows `key=ctrl+p` and the panel opens → app layer fully passes, **the previous on-device test ran old (installed) code**; reinstall or use the worktree entry; IKH1RA remaining ctrl+1 → Phase B;

- If trace shows `key=ctrl+underscore` / another name followed by `unmapped key event` → paste the name back, add mapping via PA2 pattern;

- If there are no `key event:` lines at all → the event never reached `Editor.handle_key`, driver-layer issue confirmed → Phase B PB2.0 probe takes priority.



---



## Phase B — Windows Input Channel (the only solution for physically lost/colliding keys)



> **Applicable key list (on-device trace evidence, 2026-09-26):**

> 1. **ctrl+1 and similar ctrl+digit**: no event lines in trace —— conhost does not encode C0, win32 driver only reads `uChar` not `dwControlKeyState`;

> 2. **ctrl+` vs ctrl+space**: both collapse to NUL in WT (`ctrl+@`) —— current trade-off (`editor.py:587` exclusion +

>    `terminal.py:49` full-name set): editor focused → completion; terminal focused → close terminal. Under win32-input-mode

>    VK_OEM_3 ≠ VK_SPACE can be distinguished, so each gets its own behavior;

> 3. **ctrl+e / ctrl+shift+e distinction**: legacy terminal maps both to `\x05`.

> alt+digit is similar (Textual maps to chars like `¡`).



> Simplified insight: Textual's `XTermParser` may **natively support** win32-input-mode frames (the `\x1b[vk;mods;...u` form is in the same family as kitty CSI-u).

> If so, PB2 downgrades from "build own driver" to "enable protocol at startup + key-name mapping", halving the work. PB2.0 probe decides.



### PB1 — `yate/keyproto/` L0 subpackage



- **Modules**: `chords.py` (`KeyChord` frozen dataclass: `vk: int`, `ctrl/alt/shift: bool`, `char: str`),

  `aliases.py` (chord → Textual key-name normalization: `ctrl+1`, `ctrl+shift+e`…), `legacy.py` (absorbs the C0-table logic from `editor_view/keys.py`, keys.py becomes a forwarder).

- **Constraint**: L0, do not import yate upper layers (R4); PEP 695/3.12 style; pyright strict 0.

- **Verify**: new `tests/test_keyproto.py` full coverage + 13 architecture-guard cases + pyright.

- **Commit**: `feat(keyproto): add key chord model and legacy codec package`



### PB2 — Driver-Layer Chord Delivery (probe first, then implement)



- **PB2.0 probe**: feed `XTermParser` a win32-input-mode frame (the `\x1b[49;5;1u` form, output by conpty after WT enables it) → if a key name with modifiers is parsed, take **PB2-light**: `EditorSession`/startup sequence sends `\x1b[>1u` on WT to enable the protocol + complete `event_to_raw`/chord-name mapping; if not parsed, take **PB2-full**: subclass `YateWindowsDriver(textual.drivers.win32.Win32Driver)`, read `dwControlKeyState` from `KEY_EVENT_RECORD` (`LEFT_CTRL_PRESSED|LEFT_ALT_PRESSED|SHIFT_PRESSED`), synthesize chord by VK → `aliases.name(chord)`.

- **Change (when PB2-full)**: new file `yate/keyproto/driver_windows.py`; inject `YateApp` class attribute `DRIVER_CLASS` (`app.py`, Textual `App.driver_class` mechanism, condition: Windows and not explicitly configured).

- **Verify**: unit test (faked INPUT_RECORD sequence) + pilot full regression + architecture guard.

- **Commit**: `feat(keyproto): deliver full chords on windows (vk + modifiers)`



### PB3 — Configuration and Fallback



- **Change**: add `key_protocol = auto|win32-input|legacy` to `_KNOWN_OPTIONS` in `yate/config.py` (default auto: WT → win32-input, others legacy); on `auto` detection failure, automatically fall back to legacy and `log.info` once.

- **Verify**: config unit test + pilot smoke test.

- **Commit**: `feat(config): add key_protocol option with auto detection`



### PB4 — Docs + `:keys` Troubleshooting Panel



- **Change**: rewrite the bilingual manual "Terminal Compatibility" section (ctrl+1 available on WT under auto mode); the `:keys` panel in `yate/diagnostics.py` shows the last 20 key presses (reuses the PA1 log pipeline); README status table.

- **Commit**: `docs(manual): document key_protocol and ctrl+digit availability`



### PB5 — On-Device Matrix Retest + Release



- Run `verify_matrix.ps1` on three terminals (WT / conhost / VS Code) (upgraded: includes all ctrl+1 expectations);

- All green → close out IKH1RA (cite PA1 evidence chain) → release `v0.4.0`.



### PB6 — win32-input-mode (`CSI ?9001h`) Frame Decoding Integration (probe-evidenced product)



**Motivation** (2026-09-26 probe + 22:11 trace evidence): the chord driver only reads the legacy records synthesized by conpty; WT loses the VK+modifier keys in the record for keys with legacy encoding (ctrl+shift+e→`\x05`, ctrl+1→`1`) and VK+modifier keys; whereas after enabling `?9001h`, WT emits lossless frames for **all** keys (probe-measured `ctrl+shift+e → [69;18;5;1;56;1_`, `ctrl+1 → [49;2;0;1;40;1_`, `ctrl+space → [32;57;32;1;40;1_`), conpty passes the frames **through as text** into the record's UnicodeChar stream.



**Steps**:



1. `keyproto/frames.py` (new, L0 pure logic): `Win32InputFrame` model (vk/scan/char/flags/state/count, fields are decimal) + `Win32FrameStream` (cross-batch buffered streaming decode: complete frames `\x1b\[[0-9;]+_` extracted, trailing suspected frame prefixes held back, other text returned as-is) + `frame_to_key_name` (chord name / navigation key name; modifier-only and key-up return None) + `frame_to_char` (printable/control chars returned to the legacy parser) + `NAV_VK_NAMES` (arrow keys/page-up-down/insert/delete/F1-F24 → Textual canonical names);

2. `chords.py`: promote `_CTRL_BITS/_ALT_BITS/_SHIFT_BIT/_MODIFIER_VKS` to public constants (shared by frames and driver, eliminating duplicate sources of truth);

3. `driver_windows.py`: `start_application_mode` writes `\x1b[?9001h`, `stop_application_mode` adds `\x1b[?9001l`; `ChordEventMonitor.run` passes in-batch characters through `Win32FrameStream` first, frames synthesize `Key` events (reusing the `chord:` VK-level log format), residual text feeds the legacy parser; the "zero VK + has modifier" record-discard condition is tightened to "and character is empty" (to prevent frame text from being wrongly discarded when carrying modifier bits); terminals that don't support it (conhost/VS Code) ignore 9001h → all go through the original path, zero regression;

4. Forensics logging at the consumption point in `TerminalView.on_key` (TOGGLE_KEYS/ctrl+1/PTY forwarding all visible) — fixes the forensics blind spot where "ctrl+space not delivered yet panel toggle observed" could not be self-evidenced;

5. Tests: use the probe's real frames as fixtures; `pb6_real_input_harness.py` for unattended on-device verification (SendInput injects into a real WT window + trace assertions).



**ctrl+space paradox conclusion** (written here in stone, to prevent recurrence): yate has no ctrl+space→terminal path (`TOGGLE_KEYS` does not contain `ctrl+space`; the editor branch does unconditional completion on ctrl+space). Under legacy ctrl+space/ctrl+` are both NUL (`ctrl+@` ∈ TOGGLE_KEYS); **when terminal is focused** ctrl+space arrives as NUL and only then closes the terminal — this is the collision trade-off already recorded in the docstring; the 22:11 trace shows zero ctrl+space records (no driver-level `chord:` line) = never arrived (intercepted by IME hotkey); the observed toggle came from the same-window ctrl+shift+2 key press (two terminal open/close events at 22:14:20/35) attributed to timing overlap.



---



## Execution Status



| Step | Status | commit | Measured |
|---|---|---|---|
| v3 plan generated | ✅ | (committed with PA4) | probe falsified v2 §A1/A2 root-cause assumption |
| PA1 entry logging | ✅ | `5a73fc7` | 150 passed / pyright 0 |
| PA2 alias hardening | ✅ | `1d1f3d8` | 188 passed / pyright 0 |
| PA3 vim guard | ✅ | `34ab059` | 2 passed; **reverse drill succeeded**: commenting out the ctrl+p branch → vim guard red (assert 1==2) / vsc guard still green (masked by keymap `\x10` binding — SP2 blind spot confirmed and recorded) |
| PA4 doc backfill | ✅ | `beea5e0` | — |
| **PA2b C0 fallback (on-device trace adjudication product)** | ✅ | `1db6175` | trace confirmed: WT win32 driver names ctrl+] as `ctrl+right_square_bracket` (character still carries `\x1d`), ctrl+6 → `ctrl+circumflex_accent` (`\x1e`) → `event_to_raw` gains a fallback: if the ctrl-chord table lookup misses and `event.character` is C0 (<0x20) → adopt directly; covers all unknown punctuation names at once; ctrl+p trace shows `key=ctrl+p` (canonical name, no unmapped); 191 passed / pyright 0 |
| **Phase A on-device acceptance** | ✅ | — | 2026-09-26 19:06 retest trace: `ctrl+right_square_bracket`×4 / `ctrl+underscore`×8 / `ctrl+p` all **with no unmapped lines** (vs the pre-fix 18:59 segment) → ctrl+], ctrl+6, ctrl+/, ctrl+p all pass on WT real device; `escape` closes panel normally |
| **PB1 keyproto L0 package** | ✅ | `5cd97d1` | chords/aliases/legacy three modules; `editor_view/keys.py` fully migrated into `keyproto/legacy.py` (3 import sites updated in sync); tests caught a real gap: the three names `ctrl+`/`ctrl+grave`/`ctrl+grave_accent` were never mapped to NUL → filled in; 4+21 passed / pyright 0 |
| **PB2.0 probe verdict** | ✅ | (committed with PB2) | This Textual version **has no XTermParser byte-stream entry** (Windows reads records directly); and `WindowsDriver.start_application_mode` already enabled kitty `>1u` but WT/conpty does not respond (trace confirms no ctrl+1 event) → protocol route is a dead end, **PB2-full record reading finalized** |
| **PB2 chord driver** | ✅ | `ce93090` | `keyproto/driver_windows.py`: `record_key_override` (pure function, VK+dwControlKeyState→KeyChord, excludes CapsLock/NumLock/modifier/navigation VKs) + `ChordEventMonitor` (stock loop + sole chord branch) + `YateWindowsDriver`; `YateApp.get_driver_class` selects the chord driver on Windows (pilot/headless explicitly requesting HeadlessDriver unaffected). **name-first delivery**: all go through the existing dispatch table, zero dispatch-layer changes; 1235 passed / pyright 0 repo-wide |
| **PB3 `key_protocol` config** | ✅ | `33f91e5` | `auto` (default, Windows→chord driver) / `legacy` (stock driver escape hatch) / `win32-input`; yaterc validation + `YateApp.get_driver_class` selects by config (`self.config` assigned before `super().__init__()` because driver parsing happens inside App.__init__); 94 passed / pyright 0 |
| **PB4 docs** | ✅ | (this commit) | Bilingual manual "Terminal Compatibility" section rewritten (chord driver default behavior + legacy fallback semantics) + README bilingual ctrl+1 line updated. **Deviation from plan: `:keys` troubleshooting panel deferred** — PA1 entry logging (`YATE_TRACE=1`) already covers the forensics need; a new screen is a standalone feature, logged as a future nice-to-have |
| **PB5-r1 NUL naming round 2 (on-device trace adjudication product)** | ✅ | `54ab508` | 21:08 trace: `ctrl+shift+2 character='\x00'`×21 = the chord driver's name for the Ctrl+@ key (VK 0x32+ctrl+shift, grave at Shift+2 position or manually simulating ctrl+@), **already reached yate** but treated as completion/miss; `ctrl+underscore`×2 = the C0 byte of ctrl+_ (test key, unrelated to ctrl+`); **ctrl+1 zero trace lines = never reached yate** (suspected host workbench consumed it). Fix: move `ctrl+2`/`ctrl+shift+2` from the completion branch into TOGGLE_KEYS (under the chord driver ctrl+space is named separately, unambiguous semantics); `ctrl+@` keeps legacy completion semantics; chord driver gains VK-level forensics logging (`chord: vk=… state=… -> name`); new pilot test locks ctrl+2/ctrl+shift+2 terminal toggle. 217 passed / pyright 0 |
| **PB5 on-device matrix retest** | ⏳ | — | `verify_matrix.ps1` retest on three terminals (this round expects ctrl+1 to fully pass on WT/conhost/VS Code, ctrl+` to toggle terminal, ctrl+space to complete); **note: the VS Code integrated terminal consumes ctrl+1/ctrl+` at the workbench layer (yate never receives them, host behavior) — retest must be done in a standalone Windows Terminal / conhost; under VS Code use ctrl+shift+2 instead**; all green → close out IKH1RA → release |
| **PB6 9001h frame decoding integration** | ✅ | `afaf000` + `7b08070` + `fe4d92c` | `keyproto/frames.py` streaming frame decode + driver integration of `\x1b[?9001h/l` + TerminalView consumption-point logging (fills forensics blind spot). **Unattended on-device acceptance (2026-09-26 23:58, SendInput injects real WT + YATE_TRACE assertion) 12/12 PASS**: x/down/ctrl+p/ctrl+shift+e/ctrl+1/ctrl+space/ctrl+`/ctrl+q all arrived and single-triggered, app exited normally. Two real defects caught and fixed during this: ① key-up frame (bKeyDown=0) was misjudged as pressed by `flags in (0,1)` → double-trigger per key, tightened to `flags == 1`; ② harness INPUT union padding error → SendInput rejected (GLE 87). **ctrl+space paradox IME conclusion reproduced confirmed**: in one run the IME was in Chinese state, `x` was synthesized into a Chinese char (trace `key=先`), down was treated as the candidate-select key, ctrl+space was intercepted by the hotkey — eliminated after the harness added `ensure_english_layout` (WM_INPUTLANGCHANGEREQUEST → US). 1256 passed / pyright 0 repo-wide |
