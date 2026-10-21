# Plan v3 — Step-by-Step Execution Plan (Probe-Empirical Revised Edition)

> **Implementation status**: ✅ Implemented — 2026-10-05 full reconciliation: document self-description is consistent with code artifacts.

> **(2026-09-28 reconciliation correction: the original "Phase A in progress / Phase B pending" status was stale — Phase A (PA1–PA4 + PA2b) and the Phase B main body (PB1–PB4, PB5-r1, PB6) are all ✅ in the execution status table; the status header was rewritten per the execution status table on 2026-10-01. See the execution status table at the end of the document.)**

> Supersedes: the root-cause assumptions of §A1/A2 in `keybinding-fix-wt-key-reachability-plan-f.md` (falsified by the `_probe_vim.py` probe); Phase B retains and simplifies the probe conclusions (2026-09-26, current branch code):

> - vim + editor focused + `ctrl+p` → panel **opens** (branch precedes keymap, `editor.py:624`, wiring `handle_key=self.handle_key` editor.py:227)

> - vim any mode + `\x1f` → **toggle succeeds** (`vim.py:123` is the handle_key entry, mode-independent check)

> - `ctrl+e`(\x05) → consumed by vim (scroll semantics), as expected

> ** ⇒ Most likely explanation for the real-machine failure: the installed/old code was being tested; second most likely: the WT win32 driver's event.key naming for `\x1f`/`\x10` differs from the pilot synthesis.**

> ** ⇒ One-shot adjudication via PA1's entry logging + real-machine `YATE_TRACE=1` retest.**

---

## Phase A — Dispatch Layer Hardening + Evidence Chain (4 steps, commit after verifying each)

### PA1 — Entry-Level Key Forensics Logging

- **Change**: `yate/editor.py` at the start of `Editor.handle_key` (before L566 `has_modal_screen`):

  ```python

  log.debug(

      "key event: key=%s character=%r focused=%s",

      event.key, event.character,

      type(self.app.focused).__name__ if self.app.focused else None,

  )

  ```

  tracing is off by default, zero cost; with `YATE_TRACE=1` a single real-machine run captures all `event.key` real names.

- **Verify**: pyright 0; pilot full run no regression.

- **Commit**: `feat(editor): log key events at entry for terminal diagnostics`

### PA2 — event.key Alias Hardening (defend against driver naming differences)

- **Change**: `yate/editor_view/keys.py` `_CTRL_PUNCT` add `"slash": 0x1F` (some Textual paths name `/` as `ctrl+slash` rather than `ctrl+slash` → already covers `/`; here defend against the win32 driver's third form); verify `\x10` has no alias risk (C0 0x10 has the single naming `ctrl+p` throughout the chain).

- **Test**: `test_app_textual.py` `test_ctrl_and_alt` add `textual_key_to_raw("ctrl+slash") == "\x1f"`.

- **Verify**: targeted 4-file pytest + pyright.

- **Commit**: `fix(keymap): accept ctrl+slash alias for the 0x1f toggle byte`

### PA3 — vim Mode Regression Guard (lock in the probe-proven behavior)

- **Change**: `tests/test_dispatch_guards.py` rewrite:

  1. Keep the vsc guard;

  2. Add vim case: `handle_raw_key("\x1f")` toggles vim → editor focused → `press("ctrl+p")` panel opens; `press("ctrl+/")` and `handle_raw_key("\x1f")` toggle back to vsc via both paths; after explorer focused `press("ctrl+1")` returns to editor;

  3. Unit-level: `VimKeymap.handle_key(ctx, "\x11")` consumes and returns True (does not actually exit, to avoid pilot closing the app);

  4. **Reverse drill**: comment out the `editor.py` ctrl+p branch → the vim guard must go red → revert; write the drill result into the commit message.

- **Verify**: that file's pytest + full run + pyright.

- **Commit**: `test(editor): pin vim-mode reachability for global chords`

### PA4 — Documentation Backfill + Real-Machine Retest Guide

- **Change**:

  - This file checks PA status and measured numbers;

  - `overview.md` status table updated (v2 assumption falsified → v3);

  - `keybinding-fix-wt-gates-matrix-plan-e.md` retest guide adds the **`YATE_TRACE=1` environment variable step**: set before real-machine retest, paste the `key event:` lines from the trace back after running (to adjudicate "driver naming difference vs old code");

  - `wt-keybinding-fix-plan.md` status line points to this file.

- **Commit**: `docs(keybinding): record probe findings and v3 plan`

### Phase A Acceptance Criteria

- vsc/vim dual keybindings: ctrl+p / ctrl+/ are locked green by **pilot-layer** guards;

- Real-machine retest (PA4 guide) yields one of two conclusions: ① all pass → close IKH1RA except ctrl+1 (previously a false test of old code); ② still fails → trace gives the real `event.key` name, add mapping by name (PA2 pattern extension); only if still failing proceed to Phase B driver layer.

### Real-Machine Retest Guide (adjudicative experiment, execute per this)

```powershell

# In the terminal under test (WT), inside the worktree directory:

$env:YATE_TRACE='1'

.venv\Scripts\python.exe -m yate <test directory>

# Retest vim/vsc dual keybindings: ctrl+p, ctrl+/, ctrl+1; view trace after exit

# (tracing lands at ~/.yate/data/logs/yate-*.log, see yate/logs.py):

Get-Content ~\.yate\data\logs\yate-*.log | Select-String "key event:"

```

Interpretation:

- If trace shows `key=ctrl+p` and panel opens → application layer fully passes, **the earlier real-machine test ran old (installed) code**; reinstall or use the worktree entry; IKH1RA leaves ctrl+1 → Phase B;

- If trace shows `key=ctrl+underscore` / another name followed by `unmapped key event` → paste the name back, PA2 pattern adds mapping;

- If there are no `key event:` lines at all → the event did not enter `Editor.handle_key`, driver-layer problem confirmed → Phase B PB2.0 probing takes priority.

---

## Phase B — Windows Input Channel (the only solution for physically lost/colliding keys)

> **Applicable key list (real-machine trace evidence, 2026-09-26):**

> 1. **ctrl+1 and similar ctrl+digit**: no event lines in trace — conhost does not encode C0, win32 driver only reads `uChar` and not `dwControlKeyState`;

> 1. **ctrl+`vs ctrl+space**: both collapse to NUL (`ctrl+@`) in WT — current trade-off (`editor.py:587` exclusion +

>    `terminal.py:49` full-name set): editor focused → completion; terminal focused → close terminal. Under win32-input-mode

>    VK_OEM_3 ≠ VK_SPACE is distinguishable, so each can have its own role;

> 1. **ctrl+e / ctrl+shift+e distinction**: both `\x05` in legacy terminal.

> alt+digit is similar (Textual maps to `¡` etc. characters).

> Simplification insight: Textual's `XTermParser` may **natively support** win32-input-mode frames (`\x1b[vk;mods;...u` form, same family as kitty CSI-u).

> If supported, PB2 downgrades from "build your own driver" to "enable protocol at startup + key-name mapping", halving the work. PB2.0 probing decides the plan.

### PB1 — `yate/keyproto/` L0 Subpackage

- **Modules**: `chords.py` (`KeyChord` frozen dataclass: `vk: int`, `ctrl/alt/shift: bool`, `char: str`),

  `aliases.py` (chord → Textual key name normalization: `ctrl+1`, `ctrl+shift+e`…), `legacy.py` (absorb the C0 table logic of `editor_view/keys.py`, keys.py changed to forward).

- **Constraints**: L0, does not import yate upper layers (R4); PEP 695/3.12 style; pyright strict 0.

- **Verify**: new `tests/test_keyproto.py` full coverage + architecture guard 13 cases + pyright.

- **Commit**: `feat(keyproto): add key chord model and legacy codec package`

### PB2 — Driver-Layer Chord Delivery (probe first, then implement)

- **PB2.0 probing**: script feeds `XTermParser` win32-input-mode frames (`\x1b[49;5;1u` form, conpty output after WT enables) → if a key name with modifiers is parsed, take **PB2-light**: `EditorSession`/startup sequence sends `\x1b[>1u` in WT to enable the protocol + `event_to_raw`/chord name mapping completion; if not parsed, take **PB2-full**: `YateWindowsDriver(textual.drivers.win32.Win32Driver)` subclass, `KEY_EVENT_RECORD` reads `dwControlKeyState` (`LEFT_CTRL_PRESSED|LEFT_ALT_PRESSED|SHIFT_PRESSED`), synthesize chord by VK → `aliases.name(chord)`.

- **Change (when PB2-full)**: new file `yate/keyproto/driver_windows.py`; inject `YateApp` class attribute `DRIVER_CLASS` (`app.py`, Textual `App.driver_class` mechanism, condition: Windows and not explicitly configured).

- **Verify**: unit test (faked INPUT_RECORD sequence) + pilot full regression + architecture guard.

- **Commit**: `feat(keyproto): deliver full chords on windows (vk + modifiers)`

### PB3 — Configuration and Degradation

- **Change**: `yate/config.py` `_KNOWN_OPTIONS` add `key_protocol = auto|win32-input|legacy` (default auto: WT → win32-input, others legacy); `auto` auto-degrades to legacy on probe failure and logs `log.info` once.

- **Verify**: config unit test + pilot smoke.

- **Commit**: `feat(config): add key_protocol option with auto detection`

### PB4 — Documentation + `:keys` Troubleshooting Panel

- **Change**: bilingual manual "Terminal Compatibility" section rewritten (ctrl+1 available in WT under auto mode); `yate/diagnostics.py` `:keys` panel shows the last 20 keystrokes (reuses the PA1 logging pipeline); README status table.

- **Commit**: `docs(manual): document key_protocol and ctrl+digit availability`

### PB5 — Real-Machine Matrix Retest + Release

- WT / conhost / VS Code three terminals run `verify_matrix.ps1` (upgraded: includes all expectations for ctrl+1);

- All green → close IKH1RA (reference PA1 evidence chain) → release `v0.4.0`.

### PB6 — win32-input-mode (`CSI ?9001h`) Frame Decoding Integration (probe-empirical artifact)

**Motivation** (2026-09-26 probe + 22:11 trace evidence): the chord driver only reads the legacy record synthesized by conpty; WT loses the VK+modifier for keys with legacy encoding (ctrl+shift+e→`\x05`, ctrl+1→`1`) in the record; whereas after enabling `?9001h` WT sends lossless frames for **all** keys (probe measured `ctrl+shift+e → [69;18;5;1;56;1_`, `ctrl+1 → [49;2;0;1;40;1_`, `ctrl+space → [32;57;32;1;40;1_`), and conpty passes the frame **through as text** into the record's UnicodeChar stream.

**Steps**:

1. `keyproto/frames.py` (new, L0 pure logic): `Win32InputFrame` model (vk/scan/char/flags/state/count, fields decimal) + `Win32FrameStream` (streaming decode with cross-batch buffering: extract complete frames `\x1b\[[0-9;]+_`, hold back trailing疑似 frame prefix, return other text as-is) + `frame_to_key_name` (chord name / navigation key name, modifier keys and key-up return None) + `frame_to_char` (return printable/control characters to the legacy parser) + `NAV_VK_NAMES` (arrows/page-up-page-down/insert/delete/F1-F24 → Textual canonical names);

2. `chords.py`: promote `_CTRL_BITS/_ALT_BITS/_SHIFT_BIT/_MODIFIER_VKS` to public constants (shared by frames and driver, eliminating dual sources of truth);

3. `driver_windows.py`: `start_application_mode` writes `\x1b[?9001h`, `stop_application_mode` adds `\x1b[?9001l`; `ChordEventMonitor.run` passes in-batch characters through `Win32FrameStream` first, frames synthesize `Key` events (reusing `chord:` VK-level log format), residual text feeds the legacy parser; tighten the discard condition for records with zero VK + modifiers to "and character is empty" (prevent frame text from being wrongly discarded when carrying modifier bits);

   unsupported terminals (conhost/VS Code) ignore 9001h → all go through the original path, zero regression;

4. `TerminalView.on_key` consumption-point forensics logging (TOGGLE_KEYS/ctrl+1/forward-to-PTY all visible) —

   fixes the self-evidencing blind spot of "ctrl+space not delivered yet panel switch observed";

5. Test: use the probe's real frames as fixtures; `pb6_real_input_harness.py` unattended real-machine verification (SendInput injects real WT window + trace assertions).

**ctrl+space paradox conclusion** (written down here to prevent recurrence): yate has no ctrl+space→terminal path (`TOGGLE_KEYS` does not contain `ctrl+space`; editor branch ctrl+space unconditionally completes). Under legacy ctrl+space/ctrl+`are both NUL (`ctrl+@` ∈ TOGGLE_KEYS); **when terminal is focused** ctrl+space arriving as NUL closes the terminal — this is the collision trade-off already recorded in the docstring; the 22:11 trace's zero ctrl+space records (no driver-level `chord:` line) = not arrived (intercepted by IME hotkey), the observed switch comes from same-window ctrl+shift+2 keystrokes (22:14:20/35 two terminal open/close) time-overlap attribution.

---

## Execution Status

| Step | Status | commit | Measured |
|---|---|---|---|
| v3 plan generated | ✅ | (with PA4 commit) | probe falsified v2 §A1/A2 root-cause assumption |
| PA1 entry logging | ✅ | `5a73fc7` | 150 passed / pyright 0 |
| PA2 alias hardening | ✅ | `1d1f3d8` | 188 passed / pyright 0 |
| PA3 vim guard | ✅ | `34ab059` | 2 passed; **reverse drill succeeded**: comment out ctrl+p branch → vim guard red (assert 1==2) / vsc guard still green (keymap `\x10` binding masked it — SP2 blind spot confirmed and recorded) |
| PA4 doc backfill | ✅ | `beea5e0` | — |
| **PA2b C0 fallback (real-machine trace adjudication artifact)** | ✅ | `1db6175` | trace confirmed: WT win32 driver names ctrl+] as `ctrl+right_square_bracket` (character still carries `\x1d`), ctrl+6 → `ctrl+circumflex_accent` (`\x1e`) → `event_to_raw` adds fallback: ctrl-chord table lookup misses and `event.character` is C0 (<0x20) → use directly; one-shot covers all unknown punctuation naming, ctrl+p trace shows `key=ctrl+p` (canonical name, no unmapped); 191 passed / pyright 0 |
| **Phase A real-machine acceptance** | ✅ | — | 2026-09-26 19:06 retest trace: `ctrl+right_square_bracket`×4 / `ctrl+underscore`×8 / `ctrl+p` all **no unmapped lines** (vs pre-fix 18:59 segment) → ctrl+], ctrl+6, ctrl+/, ctrl+p all pass on WT real machine; `escape` closes panel normally |
| **PB1 keyproto L0 package** | ✅ | `5cd97d1` | chords/aliases/legacy three modules; `editor_view/keys.py` fully migrated into `keyproto/legacy.py` (3 import sites updated); test caught a real gap: `ctrl+\``/`ctrl+grave`/`ctrl+grave_accent` three names never mapped to NUL → fixed; 4+21 passed / pyright 0 |
| **PB2.0 probe decision** | ✅ | (with PB2 commit) | This Textual version has **no XTermParser byte-stream entry** (Windows reads records directly); and `WindowsDriver.start_application_mode` already enables kitty `>1u` but WT/conpty does not respond (trace confirmed no ctrl+1 event) → protocol route is a dead end, **PB2-full record reading decided** |
| **PB2 chord driver** | ✅ | `ce93090` | `keyproto/driver_windows.py`:`record_key_override` (pure function, VK+dwControlKeyState→KeyChord, CapsLock/NumLock/modifier/navigation VK exclusion) + `ChordEventMonitor` (stock loop + unique chord branch) + `YateWindowsDriver`;`YateApp.get_driver_class` selects chord driver on Windows (pilot/headless explicit HeadlessDriver request unaffected). **name-first delivery**: all go through the existing dispatch table, dispatch layer zero changes; 1235 passed / pyright full-repo 0 |
| **PB3 `key_protocol` config** | ✅ | `33f91e5` | `auto` (default, Windows→chord driver) / `legacy` (stock driver escape valve) / `win32-input`; yaterc validation +`YateApp.get_driver_class` selects by config (assign `self.config` before `super().__init__()`, because driver resolution happens inside App.__init__); 94 passed / pyright 0 |
| **PB4 docs** | ✅ | (this commit) | bilingual manual "Terminal Compatibility" rewritten (chord driver default behavior + legacy fallback semantics) + README bilingual ctrl+1 line updated. **Deviation from plan:`:keys`troubleshooting panel deferred** — PA1 entry logging (`YATE_TRACE=1`) already covers forensics needs, new screen is an independent feature, registered as a later nice-to-have |
| **PB5-r1 NUL naming second round (real-machine trace adjudication artifact)** | ✅ |`54ab508`| 21:08 trace:`ctrl+shift+2 character='\x00'`×21 = the chord driver's naming for the Ctrl+@ key (VK 0x32+ctrl+shift, grave sits at Shift+2 or manually simulated ctrl+@), **already arrived at yate** but treated as completion/missed;`ctrl+underscore`×2 = ctrl+_'s C0 byte (test key, unrelated to ctrl+\`); **ctrl+1 zero trace lines = not arrived at yate** (suspected host workbench consumed it). Fix: move `ctrl+2`/`ctrl+shift+2` from the completion branch into TOGGLE_KEYS (under chord driver ctrl+space is separately named, semantics unambiguous); keep `ctrl+@` legacy completion semantics; chord driver adds VK-level forensics logging (`chord: vk=… state=… -> name`); new pilot test locks ctrl+2/ctrl+shift+2 terminal toggle. 217 passed / pyright 0 |
| **PB5 real-machine matrix retest** | ⏳ | — | `verify_matrix.ps1` three-terminal retest (this run expects ctrl+1 fully pass on WT/conhost/VS Code, ctrl+`toggles terminal, ctrl+space completes); **Note: VS Code integrated terminal consumes ctrl+1/ctrl+\` at the workbench layer (yate cannot receive them, host behavior) — retest must be in standalone Windows Terminal / conhost, use ctrl+shift+2 instead under VS Code**; all green → close IKH1RA → release |
| **PB6 9001h frame decoding integration** | ✅ | `afaf000` + `7b08070` + `fe4d92c` | `keyproto/frames.py` streaming frame decode + driver integration `\x1b[?9001h/l` + TerminalView consumption-point logging (fills forensics blind spot). **Unattended real-machine acceptance (2026-09-26 23:58, SendInput injects real WT + YATE_TRACE assertions) 12/12 PASS**: x/down/ctrl+p/ctrl+shift+e/ctrl+1/ctrl+space/ctrl+\`/ctrl+q all arrive and single-trigger, app exits normally. Two real defects caught and fixed during the process: ① key-up frame (bKeyDown=0) was misjudged as press by `flags in (0,1)` → double-trigger per key, tightened to `flags == 1`; ② harness INPUT union padding error → SendInput rejected (GLE 87). **ctrl+space paradox IME conclusion empirically reproduced**: one run had IME in Chinese state, `x` synthesized into a Chinese char (trace `key=先`), down was taken as the candidate-selection key, ctrl+space intercepted by hotkey — harness added `ensure_english_layout` (WM_INPUTLANGCHANGEREQUEST → US) to eliminate. 1256 passed / pyright full-repo 0 |
