# Plan v3 — Step-by-Step Execution Plan (Probe-Verified Revision)

> Status: **Phase A in execution / Phase B pending**
> **(Verified and corrected 2026-09-28: this status is outdated — Phase A (PA1–PA4 + PA2b) and the main body of Phase B (PB1–PB4,
> PB5-r1, PB6) are all ✅ in the execution status table; only **the PB5 real-terminal matrix** (manual retest on three terminals) remains ⏳; see the execution status table at the end.)**
> Supersedes: the root-cause hypotheses in `keybinding-fix-wt-key-reachability-plan-f.md` §A1/A2 (falsified by the `_probe_vim.py` probe); Phase B is kept and simplified
> Probe conclusions (2026-09-26, current branch code):
> - vim + editor focused + `ctrl+p` → palette **opens** (the branch precedes the keymap, `editor.py:624`, wiring `handle_key=self.handle_key` editor.py:227)
> - vim any mode + `\x1f` → **toggle succeeds** (`vim.py:123` is the handle_key entry, a mode-independent check)
> - `ctrl+e`(\x05) → digested by vim (scroll semantics), as expected
> ** ⇒ The most likely explanation for the real-terminal failure: what was tested was old installed code; next most likely: the WT win32 driver names the `event.key` of `\x1f`/`\x10` differently from pilot synthesis.**
> ** ⇒ PA1's entry logs + a real-terminal retest with `YATE_TRACE=1` will adjudicate in one shot.**

---

## Phase A — Dispatch-Layer Hardening + Evidence Chain (4 steps, commit after each is verified)

### PA1 — Entry-Level Key Forensic Log

- **Change**: at the start of `Editor.handle_key` in `yate/editor.py` (before L566 `has_modal_screen`):
  ```python
  log.debug(
      "key event: key=%s character=%r focused=%s",
      event.key, event.character,
      type(self.app.focused).__name__ if self.app.focused else None,
  )
  ```
  tracing is off by default, zero cost; with `YATE_TRACE=1`, a single real-terminal run yields all actual `event.key` names.
- **Verify**: pyright 0; full pilot suite with no regression.
- **Commit**: `feat(editor): log key events at entry for terminal diagnostics`

### PA2 — event.key Alias Hardening (defending against driver naming differences)

- **Change**: in `yate/editor_view/keys.py`, add `"slash": 0x1F` to `_CTRL_PUNCT` (some Textual paths name `/` as `ctrl+slash` rather than `ctrl+slash`→ `/` is already covered; this defends against a third win32-driver shape); verify `\x10` has no alias risk (C0 0x10 has the unique name `ctrl+p` across the whole chain).
- **Test**: in `test_app_textual.py` `test_ctrl_and_alt`, append `textual_key_to_raw("ctrl+slash") == "\x1f"`.
- **Verify**: targeted 4-file pytest + pyright.
- **Commit**: `fix(keymap): accept ctrl+slash alias for the 0x1f toggle byte`

### PA3 — vim-Mode Regression Guard (pinning probe-proven behavior)

- **Change**: rewrite `tests/test_dispatch_guards.py`:
  1. keep the vsc guards;
  2. add vim cases: `handle_raw_key("\x1f")` toggles to vim → editor focused → `press("ctrl+p")` opens the palette; `press("ctrl+/")` and `handle_raw_key("\x1f")` toggle back to vsc via both paths; with explorer focused, `press("ctrl+1")` returns to the editor;
  3. unit level: `VimKeymap.handle_key(ctx, "\x11")` consumes and returns True (do not actually quit, to avoid pilot closing the app);
  4. **reverse drill**: comment out the `editor.py` ctrl+p branch → the vim guard must turn red → restore; write the drill result into the commit message.
- **Verify**: that file's pytest + full suite + pyright.
- **Commit**: `test(editor): pin vim-mode reachability for global chords`

### PA4 — Doc Backfill + Real-Terminal Retest Guide

- **Changes**:
  - tick the PA statuses and measured numbers in this file;
  - update the `overview.md` status table (v2 hypotheses falsified → v3);
  - add the **`YATE_TRACE=1` environment-variable step** to the retest guide in `keybinding-fix-wt-gates-matrix-plan-e.md`: set it before the real-terminal retest, and after the run paste the `key event:` lines from the trace back (adjudicating "driver naming difference vs old code");
  - point the status line of `wt-keybinding-fix-plan.md` to this file.
- **Commit**: `docs(keybinding): record probe findings and v3 plan`

### Phase A Acceptance Criteria

- Both vsc/vim keymaps: ctrl+p / ctrl+/ locked green by guards at the **pilot level**;
- the real-terminal retest (PA4 guide) yields one of two conclusions: ① all pass → IKH1RA closed except ctrl+1 (the earlier failure was a mis-test of old code); ② still failing → the trace gives the real event.key name, add the mapping by name (extending the PA2 pattern), and only if that still fails move to Phase B's driver layer.

### Real-Terminal Retest Guide (adjudicating experiment; follow this)

```powershell
# 在被测终端（WT），worktree 目录下：
$env:YATE_TRACE='1'
d:\Programming\yate\.venv\Scripts\python.exe -m yate <测试目录>
# 复测 vim/vsc 双键位：ctrl+p、ctrl+/、ctrl+1；退出后查看 trace
# （tracing 落盘 ~/.yate/data/logs/yate-*.log，见 yate/logs.py）：
Get-Content ~\.yate\data\logs\yate-*.log | Select-String "key event:"
```

Interpretation:
- If the trace shows `key=ctrl+p` and the palette opens → the application layer fully works; **what was previously tested on real hardware was old code** (the installed version) — reinstall or use the worktree entry point; IKH1RA leaves ctrl+1 → Phase B;
- If the trace shows `key=ctrl+underscore` / other names followed by `unmapped key event` → paste the names back and add mappings per the PA2 pattern;
- If there are no `key event:` lines at all → the events never reach `Editor.handle_key`; the driver-layer problem is confirmed → Phase B PB2.0 probing takes priority.

---

## Phase B — Windows Input Channel (the only solution for physically lost / colliding keys)

> **Applicable key list (real-terminal trace evidence, 2026-09-26):**
> 1. **ctrl+1 and other ctrl+digits**: no event lines in the trace — conhost does not encode C0, and the win32 driver reads only `uChar`, not `dwControlKeyState`;
> 2. **ctrl+` vs ctrl+space**: both collapse to NUL (`ctrl+@`) in WT — the current trade-off (`editor.py:587` exclusion +
>    the `terminal.py:49` full-name set): editor focused → completion; terminal focused → close the terminal. Under win32-input-mode
>    VK_OEM_3 ≠ VK_SPACE are distinguishable, and only then can both get their due;
> 3. **ctrl+e / ctrl+shift+e distinction**: both are `\x05` in legacy terminals.
> alt+digit is the same kind (Textual maps them to `¡` and similar characters).

> Simplifying insight: Textual's `XTermParser` may **natively support** win32-input-mode frames (the `\x1b[vk;mods;...u` shape is in the kitty CSI-u family).
> If supported, PB2 downgrades from "build own driver" to "enable the protocol at startup + key-name mapping", halving the work. PB2.0 probing decides.

### PB1 — the `yate/keyproto/` L0 Subpackage

- **Modules**: `chords.py` (a `KeyChord` frozen dataclass: `vk: int`, `ctrl/alt/shift: bool`, `char: str`),
  `aliases.py` (chord → Textual key-name normalization: `ctrl+1`, `ctrl+shift+e`…), `legacy.py` (absorbs the C0 table logic of `editor_view/keys.py`, with keys.py becoming a forwarder).
- **Constraints**: L0, no importing yate upper layers (R4); PEP 695/3.12 style; pyright strict 0.
- **Verify**: new `tests/test_keyproto.py` with full coverage + 13 architecture-guard cases + pyright.
- **Commit**: `feat(keyproto): add key chord model and legacy codec package`

### PB2 — Driver-Layer Chord Delivery (probe first, then implement)

- **PB2.0 probe**: feed a win32-input-mode frame to `XTermParser` from a script (the `\x1b[49;5;1u` shape, emitted by conpty after WT enables it) → if a key name with modifiers parses out, take **PB2-light**: `EditorSession`/the startup sequence sends `\x1b[>1u` under WT to enable the protocol + `event_to_raw`/chord-name mapping completion; if not, take **PB2-full**: a `YateWindowsDriver(textual.drivers.win32.Win32Driver)` subclass that reads `dwControlKeyState` from `KEY_EVENT_RECORD` (`LEFT_CTRL_PRESSED|LEFT_ALT_PRESSED|SHIFT_PRESSED`) and synthesizes a chord by VK → `aliases.name(chord)`.
- **Change (PB2-full case)**: new file `yate/keyproto/driver_windows.py`; inject the `YateApp` class attribute `DRIVER_CLASS` (`app.py`, via Textual's `App.driver_class` mechanism; condition: Windows and not explicitly configured).
- **Verify**: unit tests (fabricated INPUT_RECORD sequences) + full pilot regression + architecture guard.
- **Commit**: `feat(keyproto): deliver full chords on windows (vk + modifiers)`

### PB3 — Configuration and Degradation

- **Change**: add `key_protocol = auto|win32-input|legacy` to `_KNOWN_OPTIONS` in `yate/config.py` (default auto: WT → win32-input, others legacy); if `auto` probing fails, automatically degrade to legacy and `log.info` once.
- **Verify**: config unit tests + pilot smoke.
- **Commit**: `feat(config): add key_protocol option with auto detection`

### PB4 — Docs + `:keys` Troubleshooting Panel

- **Change**: rewrite the bilingual manual's "terminal compatibility" section (ctrl+1 usable in WT under auto mode); the `:keys` panel in `yate/diagnostics.py` shows the last 20 keys (reusing the PA1 log pipeline); README status table.
- **Commit**: `docs(manual): document key_protocol and ctrl+digit availability`

### PB5 — Real-Terminal Matrix Retest + Release

- Run `verify_matrix.ps1` on the three terminals WT / conhost / VS Code (upgraded version: includes all expectations for ctrl+1);
- all green → close IKH1RA (citing the PA1 evidence chain) → release `v0.4.0`.

### PB6 — win32-input-mode (`CSI ?9001h`) Frame Decoding Integration (a probe-verified product)

**Motivation** (2026-09-26 probe + 22:11 trace evidence): the chord driver only reads the conpty-synthesized legacy
records; for keys with legacy encodings (ctrl+shift+e→`\x05`, ctrl+1→`1`), WT drops
VK+modifiers in the record; whereas after enabling `?9001h`, WT sends lossless frames for **all** keys (probe measured
`ctrl+shift+e → [69;18;5;1;56;1_`, `ctrl+1 → [49;2;0;1;40;1_`, `ctrl+space → [32;57;32;1;40;1_`),
and conpty passes the frames **as text** into the record's UnicodeChar stream.

**Steps**:

1. `keyproto/frames.py` (new, L0 pure logic): a `Win32InputFrame` model (vk/scan/char/flags/
   state/count, fields decimal) + `Win32FrameStream` (streaming decode with cross-batch buffering: extract complete frames
   `\x1b\[[0-9;]+_`, hold back a trailing suspected frame prefix, return the remaining text as-is) +
   `frame_to_key_name` (chord name / navigation key name; return None for modifiers and key-up) +
   `frame_to_char` (return printable/control characters to the legacy parser) + `NAV_VK_NAMES`
   (arrow keys / paging / insert/delete/F1-F24 → Textual canonical names);
2. `chords.py`: promote `_CTRL_BITS/_ALT_BITS/_SHIFT_BIT/_MODIFIER_VKS` to public constants
   (shared by frames and the driver, eliminating a double source of truth);
3. `driver_windows.py`: `start_application_mode` writes `\x1b[?9001h`, `stop_application_mode`
   adds `\x1b[?9001l`; in `ChordEventMonitor.run`, in-batch characters first pass through `Win32FrameStream`, frames synthesize
   `Key` events (keeping the `chord:` VK-level log format), and residual text feeds the legacy parser; the discard condition for records with zero VK + modifiers
   tightens to "and the character is empty" (preventing frame text from being mistakenly dropped while carrying modifier bits);
   unsupported terminals (conhost/VS Code) ignore 9001h → everything goes through the original path, zero regression;
4. forensic logs at the `TerminalView.on_key` consumption points (TOGGLE_KEYS/ctrl+1/PTY forwarding all visible) —
   fixing the forensic blind spot where "ctrl+space was not delivered yet a palette toggle was observed" could not be self-certified;
5. tests: use real probe frames as fixtures; `pb6_real_input_harness.py` for unattended real-terminal verification
   (SendInput injecting into a real WT window + trace assertions).

**ctrl+space paradox conclusion** (recorded here permanently, to prevent recurrence): yate has no ctrl+space→terminal path at all
(`TOGGLE_KEYS` does not contain `ctrl+space`; the editor branch unconditionally completes on ctrl+space). Under legacy,
ctrl+space/ctrl+` are both NUL (`ctrl+@` ∈ TOGGLE_KEYS), so **when the terminal is focused** only ctrl+space arriving as NUL closes the terminal — this is the collision trade-off already recorded in the docstring; the 22:11 trace has zero ctrl+space records (no driver-level `chord:` lines) = not delivered (intercepted by the IME hotkey); the observed toggle came from temporal-overlap attribution with the ctrl+shift+2 presses in the same window (two terminal toggles at 22:14:20/35).

---

## Execution Status

| Step | Status | commit | Measured |
|---|---|---|---|
| v3 plan generated | ✅ | (with the PA4 commit) | probe falsified the v2 §A1/A2 root-cause hypotheses |
| PA1 entry log | ✅ | `5a73fc7` | 150 passed / pyright 0 |
| PA2 alias hardening | ✅ | `1d1f3d8` | 188 passed / pyright 0 |
| PA3 vim guard | ✅ | `34ab059` | 2 passed; **reverse drill succeeded**: commenting out the ctrl+p branch → vim guard red (assert 1==2) / vsc guard still green (masked by the keymap's `\x10` binding — SP2 blind spot confirmed and recorded) |
| PA4 doc backfill | ✅ | `beea5e0` | — |
| **PA2b C0 fallback (a real-terminal trace adjudication product)** | ✅ | `1db6175` | trace hard evidence: the WT win32 driver names ctrl+] as `ctrl+right_square_bracket` (the character still carries `\x1d`), ctrl+6 → `ctrl+circumflex_accent` (`\x1e`) → `event_to_raw` adds a fallback: if the ctrl-chord table lookup misses and `event.character` is a C0 (<0x20), adopt it directly; one stroke covers all unknown punctuation namings; the ctrl+p trace shows `key=ctrl+p` (canonical name, no unmapped); 191 passed / pyright 0 |
| **Phase A real-terminal acceptance** | ✅ | — | 2026-09-26 19:06 retest trace: `ctrl+right_square_bracket`×4 / `ctrl+underscore`×8 / `ctrl+p` all with **no unmapped lines** (compared against the pre-fix 18:59 segment) → ctrl+], ctrl+6, ctrl+/, ctrl+p all pass on real WT; `escape` closes the palette normally |
| **PB1 keyproto L0 package** | ✅ | `5cd97d1` | the three modules chords/aliases/legacy; `editor_view/keys.py` moved wholesale into `keyproto/legacy.py` (3 importers updated in sync); tests caught a real gap: the three namings `ctrl+\``/`ctrl+grave`/`ctrl+grave_accent` had never been mapped to NUL → completed; 4+21 passed / pyright 0 |
| **PB2.0 probe verdict** | ✅ | (with the PB2 commit) | this Textual version has **no XTermParser byte-stream entry point** (Windows reads records directly); and `WindowsDriver.start_application_mode` already enables kitty `>1u` but WT/conpty does not respond (trace evidence: no ctrl+1 events) → the protocol route is a dead end; **PB2-full record reading decided** |
| **PB2 chord driver** | ✅ | `ce93090` | `keyproto/driver_windows.py`: `record_key_override` (pure function, VK+dwControlKeyState→KeyChord, excluding CapsLock/NumLock/modifier keys/navigation VKs) + `ChordEventMonitor` (stock loop + a single chord branch) + `YateWindowsDriver`; `YateApp.get_driver_class` selects the chord driver on Windows (pilot/headless explicitly requesting HeadlessDriver is unaffected). **name-first delivery**: everything goes through the existing dispatch tables, zero changes to the dispatch layer; 1235 passed / pyright whole-repo 0 |
| **PB3 `key_protocol` config** | ✅ | `33f91e5` | `auto` (default, Windows→chord driver) / `legacy` (stock-driver escape hatch) / `win32-input`; yaterc validation + `YateApp.get_driver_class` selects per config (`self.config` is assigned before `super().__init__()`, because driver resolution happens inside App.__init__); 94 passed / pyright 0 |
| **PB4 docs** | ✅ | (this commit) | bilingual manual "terminal compatibility" rewrite (chord-driver default behavior + legacy fallback semantics) + bilingual README ctrl+1 line update. **Deviation from plan: the `:keys` troubleshooting panel is deferred** — the PA1 entry log (`YATE_TRACE=1`) already covers the forensic need; a new screen is an independent feature, registered as a future nice-to-have |
| **PB5-r1 NUL naming round two (a real-terminal trace adjudication product)** | ✅ | `54ab508` | 21:08 trace: `ctrl+shift+2 character='\x00'`×21 = the chord driver's naming for the Ctrl+@ key (VK 0x32+ctrl+shift; grave sits at the Shift+2 position or ctrl+@ was simulated manually), **it reached yate** but was treated as completion / missed; `ctrl+underscore`×2 = the C0 byte of ctrl+_ (an experimental key, unrelated to ctrl+\`); **ctrl+1 zero trace lines = did not reach yate** (suspected consumption by the host workbench). Fix: `ctrl+2`/`ctrl+shift+2` moved from the completion branch into TOGGLE_KEYS (under the chord driver ctrl+space is named separately, unambiguous semantics); `ctrl+@` keeps the legacy completion semantics; the chord driver gains VK-level forensic logs (`chord: vk=… state=… -> name`); a new pilot test locks ctrl+2/ctrl+shift+2 toggling the terminal. 217 passed / pyright 0 |
| **PB5 real-terminal matrix retest** | ⏳ | — | `verify_matrix.ps1` retest on three terminals (this round's expectations: ctrl+1 passes on WT/conhost/VS Code, ctrl+` toggles the terminal, ctrl+space completes); **note: the VS Code integrated terminal consumes ctrl+1/ctrl+\` at the workbench layer (yate never receives them; host behavior) — the retest must be done in a standalone Windows Terminal / conhost; under VS Code use ctrl+shift+2 instead**; all green → close IKH1RA → release |
| **PB6 9001h frame decoding integration** | ✅ | `afaf000` + `7b08070` + `fe4d92c` | `keyproto/frames.py` streaming frame decode + driver integration of `\x1b[?9001h/l` + TerminalView consumption-point logs (closing the forensic blind spot). **Unattended real-terminal acceptance (2026-09-26 23:58, SendInput injecting a real WT + YATE_TRACE assertions) 12/12 PASS**: x/down/ctrl+p/ctrl+shift+e/ctrl+1/ctrl+space/ctrl+\`/ctrl+q all arrived and single-triggered, app exits normally. Two real defects caught and fixed along the way: ① key-up frames (bKeyDown=0) were misjudged as pressed by `flags in (0,1)` → double-trigger per key, tightened to `flags == 1`; ② the harness INPUT union padding was wrong → SendInput rejected (GLE 87). **ctrl+space paradox IME conclusion hard-confirmed by reproduction**: in one run the IME was in Chinese state, `x` was composed into a Chinese character (trace `key=先`), down was taken as a candidate-selection key, and ctrl+space was intercepted by the hotkey — eliminated after the harness added `ensure_english_layout` (WM_INPUTLANGCHANGEREQUEST → US). 1256 passed / pyright whole-repo 0 |
