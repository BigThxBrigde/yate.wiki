# yate Keyboard Input Refactoring · Master Plan (Root-cause Fix for Windows Terminal Shortcut Failures)

> **Implementation status**: ✅ Implemented — 2026-10-05 full reconciliation: documentation self-statement is consistent with code artifacts.

> Sister document: **`win-keybinding-protocol-plan.md`** (step-by-step implementation plan for Option B, with strict ordering)

> Status: **Decision made — Adopt Option B (self-built Windows input channel + keyboard protocol negotiation)**

> Nature: This is not a patch, but an **input-layer refactor + new feature (configurable keyboard protocol layer)**.

> **⚠️ 2026-09-26 recalibration after layered refactor** (finalized 2026-09-19, reviewed after refactor):

> **🧭 2026-09-28 documentation-code reconciliation note** (adds facts only, does not alter historical body text or conclusions):

>

> 1. **Path migration**: `yate/editor_view/keys.py` referenced throughout **no longer exists** — its C0 encode/decode was moved wholesale into

>    `yate/keyproto/legacy.py` (`event_to_raw` L52 / `textual_key_to_raw` L87, `_CTRL_PUNCT` L23),

>    see `keybinding-fix-wt-plans/keybinding-fix-wt-steps-plan-g.md` execution status table PB1 row; `yate/interfaces.py` has also been deleted (R2).

> 1. **Actual module composition of `keyproto/` (6, not the 8 envisioned in §3)**: `chords.py` (`KeyChord` + VK/modifier-bit constants),

>    `aliases.py` (`chord_to_key_name`), `frames.py` (`Win32InputFrame` / `Win32FrameStream` /

>    `frame_to_key_name` / `frame_to_char` / `NAV_VK_NAMES`), `legacy.py`, `driver_windows.py`, `__init__.py`.

>    In the §3 table `model.py` → actually `chords.py`; `win32_input.py` + `stream.py` → actually `frames.py`;

>    **`kitty.py` and `negotiate.py` were not landed** (verified both files do not exist; the driver only enables win32-input-mode, see

>    `driver_windows.py:276` writes `\x1b[?9001h`, `:290` writes `\x1b[?9001l`).

> 1. **`Ctrl+/` has been fixed** (no longer "still broken" as described in item 2 below): `legacy.py:28` now registers `"underscore": 0x1F`,

>    `keymaps/base.py:85` now registers `KEY_ALIASES["\x1f"] = "ctrl-/"` (SP1, commit `b03e40f`).

> 1. **`Ctrl+1` current status**: after the chord driver (`keyproto/driver_windows.py`) + PB6 `?9001h` frame decoding,

>    under WT `ctrl+1` **is now reachable** (unattended real-device acceptance 12/12 PASS, see `keybinding-fix-wt-steps-plan-g.md` PB6 row;

>    user manual has been rewritten: `yate/resources/manual.en.md:374-385`). On the config side `key_protocol` now only accepts

>    `auto` / `legacy` (`config.py:64,71,152`), **no** `win32`/`kitty`/`off` tiers, and no

>    `--key-protocol` / `--reset-terminal` CLI parameters.

> 1. **Unlanded observability items**: `:keys` troubleshooting panel (no such command, not registered in `commands.py`) and

>    the `[keyboard]` section in `diagnostics.py` (verified `diagnostics.py:68-81` `sections` table has no such section).

> 1. **Line numbers will always drift**: old line numbers in the body/§9 quick-reference table (`app.py:985-999`, `vim.py:170,415-416`,

>    `emulator.py:139-148`, etc.) are handled per this document's self-statement "rely on comments/symbol names", not rewritten item-by-item here.

>

> 1. **P2.4 was completed incidentally by the refactor** (`9fa5ac8`): app-layer `ctrl+shift+e`/`ctrl+1`/`ctrl+p` string special cases were migrated to

>    `Editor.handle_key` (`yate/editor.py:618-626`, L3) event.key branches, dispatched before the keymap —

>    **vim key-swallowing no longer affects these three keys; `Ctrl+P` has been restored under both vim/vsc key layouts** (one of the three keys in Issue IKH1RA).

>    Remaining work is only regression guarding (`wt-keybinding-fix-plan.md` SP2).

> 1. **`Ctrl+/` still broken and root cause unchanged**: `\x1f` is named `ctrl+underscore` by Textual, `event_to_raw` has no such entry → key is dropped

>    (verified today: `XTermParser` outputs `ctrl+underscore` for `\x1f`; vim `_handle_insert` L185 / `_handle_normal` L431 double key-swallow points).

>    Fix = `wt-keybinding-fix-plan.md` SP1 (`_CTRL_PUNCT` adds `underscore` + `KEY_ALIASES` adds display alias).

>    **(2026-09-28 reconciliation: fixed, see reconciliation note 3 above.)**

> 1. **`Ctrl+1` conclusion unchanged**: conhost/Textual both drop modifiers, physically unreachable; the only root-cause path remains Option B of this plan (P3–P6).

>    **(2026-09-28 reconciliation: the legacy-path conclusion still holds; but after the chord driver + win32-input-mode frame decoding landed,

>    it is reachable under WT — see reconciliation note 4 above.)**

> 1.  **Anchor conversion**: `yate/interfaces.py` has been deleted (R2), old references like `app.py:985-999` are all invalidated —

>    the full conversion table is in the "2026-09-26 Calibration" section at the top of the sister document, which takes precedence throughout.

> 1.  **Advance slice**: `wt-keybinding-fix-plan.md` (= the P2 quick-fix subset of Option A, independently publishable) has been generated in this document's directory.

> 1.  **§2 evidence table and §9 quick-reference table retain their 2026-09-19 original form as historical forensics** (references like `app.py:985-999` reflect the layout at that time),

>    always use the post-refactor anchors from the calibration table during implementation.

---

## 0. Decision Summary

| Item | Conclusion |
|---|---|
| Adopted option | **B**: yate takes over the Windows keyboard input channel itself, actively negotiates the keyboard protocol (win32-input-mode / kitty), and decodes protocol frames itself |
| Takeover granularity (revised after review) | **Three-tier source strategy**: `OFF`→Textual native driver; `STREAM`→take over byte stream (protocol frames); `RECORD`→our driver internally falls back to Win32 record reading (equivalent to today's behavior). The decision is made **inside the driver** and is **runtime-revertible**, rather than selecting the driver class once before App construction based on "is the terminal WT + does it support kitty" (rationale in §3.1) |
| Disposition of Option A | No longer an "optional fix", downgraded to a **pre-embedded submodule of B** (Phase 1–2). It is a necessary condition for B to take effect, and is **independently publishable** as a bugfix |
| Disposition of Option C | Explicitly **removed from this plan** (WT `settings.json` unbound/sendInput) — it is a "last-mile" user-config assistant, to be planned separately |
| New code | New subpackage `yate/keyproto/` (**2026-09-28 reconciliation: actually 6 modules landed**, not the originally envisioned 8 — see reconciliation note below) + `YateWindowsDriver` + new CLI/yaterc options + `:keys` troubleshooting panel (**reconciliation: the `:keys` panel and `--key-protocol` / `--reset-terminal` CLI were neither landed**) |
| Sequencing iron rule | `P0 probe → P1 KeyChord → P2 name layer (publishable) → P3 frame codec → P4 Driver refactor → P5 negotiation → P6 closed loop (publishable) → P7 observability → P8 cross-platform alignment → P9 release`, **no skipping/parallel reordering** (rationale in §4 and sister document §12) |

---

## 1. Why Only B Works (Three Hard Constraints)

1. **Renaming purely on the yate side cannot save all keys.** The terminal only reports keys "with a legacy encoding"; `Ctrl+1`/`Ctrl+Shift+letter` simply have no encoding on Windows; and Textual's Windows driver only takes a single `uChar` character, discarding `wVirtualKeyCode`/`dwControlKeyState` (`textual/drivers/win32.py:271-278`), so the information is lost mid-channel. No amount of alias tables can conjure `Ctrl+1`.

2. **Textual only "blindly sends" the protocol without negotiating, and reads it incorrectly.** It writes `\x1b[>25u` (Linux) / `\x1b[>1u` (Windows), and writes `\x1b[<u` on exit, but **never queries** `CSI ? u`, nor **parses** the status reply (`_re_terminal_mode_response` only recognizes DECRPM 2026/2048, `textual/_xterm_parser.py:23-25,311-331`). More critically, the Windows-side input goes through `ReadConsoleInputW` (`win32.py:242-259`), which **cannot see the VT byte stream**, so the negotiation result is effectively useless to it.

3. **win32-input-mode is the only channel on Windows that can express "any physical key + modifier key".** `CSI Vk;Sc;Uc;Kd;Cs;Rc _` carries the virtual key code and modifier state bits, which is exactly why nvim is usable on Windows (the `microsoft` backend of `:help 'keyprotocol'`). To use it, you must **own the input channel yourself**.

---

## 2. Current State and Root Cause (Evidence Preserved)

### 2.1 Input Chain

```

Terminal key ─①→ Textual driver ─②→ Textual key name ─③→ yate raw bytes ─④→ keymap binding

```

- ① Windows: `ReadConsoleInputW`, only takes `uChar`; records where `dwControlKeyState!=0 and VK==0` are discarded wholesale (`textual/drivers/win32.py:242-278`); `stdin` mode is overwritten to `ENABLE_VIRTUAL_TERMINAL_INPUT` (`:176-180`), but this setting is ineffective for record-based reading.

- ② Control-character naming is fixed in `textual/_ansi_sequences.py:23,39,58` (`0x00→ctrl+@`, `0x10→ctrl+p`, `0x1f→ctrl+underscore`); kitty CSI-u goes through `_xterm_parser.py:355-409`, where `/` gets renamed `solidus→slash` (`textual/keys.py:205-212`).

- ③ yate only recognizes a few spellings: `_CTRL_PUNCT = {"[","\\","]","/"}` at `editor_view/keys.py:16`; `keymaps/base.py:105-113` encodes `ctrl+number` into the kitty string `\x1b[49;5u`, but `textual_key_to_raw("ctrl+1")` returns `None` (dead entry).

- ④ In `app.on_key`, `ctrl+shift+e`/`ctrl+1`/`ctrl+p` are **exact string comparisons** (`yate/app.py:985-999`); in vim mode, unmapped keys are swallowed by `_handle_normal` (`keymaps/vim.py:415-416`), never bubbling up.

### 2.2 Key-by-Key Localization

| Key | Binding location | Actual Textual name on arrival | Result |
|---|---|---|---|
| `Ctrl+Q` / `Ctrl+W` | `vsc.py:87/86` (raw `\x11`/`\x17`) | `ctrl+q` / `ctrl+w` → letter branch generates same byte | ✅ |
| `Ctrl+/` | `vsc.py:99` (raw `\x1f`) | `ctrl+underscore` (legacy) or `ctrl+slash` (kitty) | ❌ inevitably broken (cross-platform) |
| `Ctrl+1` | `vsc.py:102` + `app.py:990` | Windows has no encoding → no event, or `U+0000` → `ctrl+@` → triggers completion as Ctrl+Space (`editor.py:189`) | ❌ |
| `Ctrl+P` | only `app.py:995` | must be exactly `ctrl+p` and bubble up to app; swallowed in vim mode | ⚠️ inevitably broken in vim |

### 2.3 Root Cause

- **R1** Key-name spelling drift (`ctrl+/`) → key lost on name-layer mismatch.

- **R2** App-layer string special cases and the keymap table run on two tracks, with no unified fallback.

- **R3** vim swallows keys, conflicting with the manual's promise (`manual.zh.md:428`).

- **R4** The Windows channel only keeps `uChar`; keys without a legacy encoding are unreachable (**only solvable by Option B**).

- **R5** WT reserved keys (`ctrl+shift+p/w/a/k/1..9`, per WT `defaults.json`) cannot be overridden by the app; but `ctrl+p`/`ctrl+1`/`ctrl+/` **are not in the reserved list**, so their problem is not WT stealing keys.

---

## 3. Target Architecture (After B Lands)

```

Terminal ──┬── legacy bytes ──────────────┐

       └── protocol frames (win32 `_` / kitty `u`) ─┐

                                          ▼

                        yate/keyproto/stream.py   ← framing (injectable reader, for easy testing)

                                          │

                    ┌─────────────────────┴─────────────────────┐

                    ▼                                           ▼

      win32_input.py / kitty.py decode              XTermParser(Textual)

                    └──────────────► KeyChord ◄─────────────────┘

                                        │

                             Keymap.lookup(raw, canonical)

                                        │

                                     action

```

| New module | Responsibility |
|---|---|
| `yate/keyproto/model.py` | `KeyChord` (code/mods/event/source/text) + canonical name |
| `yate/keyproto/aliases.py` | spelling alias normalization (absorbs original `_CTRL_PUNCT`, becomes the single authoritative table) |
| `yate/keyproto/legacy.py` | `KeyChord → legacy bytes` (merges the three tables `editor_view/keys.py`, `keymaps/base.py`, `editor_term/emulator.py`) |
| `yate/keyproto/win32_input.py` | `CSI Vk;Sc;Uc;Kd;Cs;Rc _` codec + VK/Cs tables |
| `yate/keyproto/kitty.py` | CSI-u codec + flags request/close sequences + (P8) modifyOtherKeys |
| `yate/keyproto/negotiate.py` | capability probing, ordering, timeout, degradation, runtime state |
| `yate/keyproto/stream.py` | byte-stream framer (protocol frames vs pass-through) |
| `yate/keyproto/driver_windows.py` | `YateWindowsDriver`: replaces input thread + size polling + three-tier recovery |

> **2026-09-28 reconciliation**: the table above is the **target form**; the actual landing is in the reconciliation note 2 at the top — `model.py`→`chords.py`,

> `win32_input.py`+`stream.py`→`frames.py` (`Win32FrameStream`), `kitty.py` and `negotiate.py` were not landed;

> `aliases.py` now only exports `chord_to_key_name()` (no `CANONICAL_ALIASES` / `CANONICAL_NAMES`),

> `legacy.py` now only exports `event_to_raw()` / `textual_key_to_raw()` (no `to_legacy_bytes()`).

### 3.1 Input Source Strategy (Revised After Review)

The intuitive direction "use the built-in if the terminal is capable enough, otherwise take over" is correct, but **the judgment condition and the fallback target must be modified**:

| Tier | Trigger condition | Input source | Notes |
|---|---|---|---|
| `OFF` | `--key-protocol off` / `YATE_KEY_PROTOCOL=off` / stdin is not a console (`GetConsoleMode` fails, e.g. `yate < file`, wrapped in a pipe) | **Textual native `WindowsDriver`** | a true "use built-in" escape hatch, zero deviation |
| `STREAM` | `auto` default + expected protocol benefit: `WT_SESSION` exists, or `--key-protocol=win32/kitty` explicitly specified | **we take over the byte stream**: `os.read` + `FrameSplitter` + protocol decode | the only path to get `Ctrl+1`/`Ctrl+/`/`Ctrl+Shift+X` |
| `RECORD` | under `auto` no protocol is expected (old conhost, unknown terminal, `TERM` doesn't support VT), or STREAM fails to parse continuously at runtime | the **`ReadConsoleInputW` record source** inside our driver (**directly reuse upstream `win32.EventMonitor`, zero reimplementation**) | avoids the extra risk of "took over but zero benefit"; behavior is event-by-event identical to today |
| `STREAM` internal priority | see Option B plan §3 D3 | **kitty takes priority over win32-input-mode** (asymmetric risk, see §6.2 R-H1) | let the "self-healing protocol" carry the default path |

**Why we cannot "WT + supports kitty → use Textual built-in"**:

1. Textual's Windows driver reads Win32 **records** (`textual/drivers/win32.py:242-259`), only taking `uChar` (`:271-278`). Protocol negotiation changes "what the terminal writes to the pty", not "what the driver reads".

2. `Ctrl+1` has no legacy encoding: even if conhost receives `CSI 49;5u` per kitty, what it can hand to the reader is only `uChar` (`0` or `'1'`), **modifier-key info is irreversibly lost** → Textual either has no event, or turns it into `ctrl+@` (triggers completion) or the literal `1` (worse than "no reaction").

3. Whether "frames can reach the reader as bytes" **must first require owning the byte stream to judge** (chicken-and-egg). So the judgment must be placed after owning the channel, using a **self-correcting framer** (frames go through frames, otherwise pass-through) instead of pre-judging; placing the judgment before `App.__init__` is one-shot and uncorrectable.

4. Conversely, **non-Windows is already the form you envisioned**: Textual's `LinuxDriver` already reads the byte stream and parses CSI-u (`linux_driver.py:285-292` + `_xterm_parser.py:355-409`), so P8 only does name normalization, **not taking over the driver**.

5. The "take over only when capable enough" you envisioned is fully preserved in this version, just with a changed criterion: not "does the terminal support kitty", but "**can the current input path hand VK/modifier keys to us**", and **the minimal usable form of takeover is the RECORD source (equivalent to old behavior); only upgrade to STREAM when there is benefit**.

**Existing modules to modify**: `yate/app.py` (`driver_class` injection, `handle_raw_key(raw, name)`), `yate/keymaps/base.py` (name index), `yate/keymaps/vim.py` (bubbling), `yate/editor_view/{keys,editor}.py`, `yate/editor_term/emulator.py` (`key_to_terminal` forward to `legacy.py`), `yate/interfaces.py`, `yate/config.py`, `yate/cli.py`, `yate/diagnostics.py`, `yate/crash.py` (recovery hook).

---

## 4. Phase Overview (Strict Ordering, No Reordering)

| Phase | Content | Depends on | DoD (Definition of Done) | Independently publishable |
|---|---|---|---|---|
| **P0** | Probe and fact solidification (`tools/probe_keys.py`, real-device frame capture, DECRQM/`CSI ? u` behavior verification) | — | packet-capture report + `tests/fixtures/win32_input_frames.py` | No (tool) |
| **P1** | `KeyChord` model + alias table + `legacy_bytes` (pure functions) | P0 | table-driven unit tests all green (incl. all real spellings) | No |
| **P2** | Name-layer access to dispatch (= original Option A): keymap name index, app migration, vim bubbling, integrated terminal alignment | P1 | `Ctrl+/` restored on all platforms, `Ctrl+P` restored under vim, pyright/pytest all green | ✅ **v0.3.0-alpha (bugfix release)** |
| **P3** | win32/kitty frame codec (pure functions, not wired up) | P0 | table-driven unit tests using P0 fixtures all green | No |
| **P4a** | `YateWindowsDriver` skeleton + **RECORD record source** (reuse upstream `win32.EventMonitor`, first establish a "equivalent to today" regression baseline) | P2 | **event-by-event equivalent** to native driver | No |
| **P4b** | **STREAM byte-stream source** + size polling + three-tier recovery | P4a,P3 | pass-through path with no protocol equivalent to RECORD | No |
| **P5** | Source strategy (`OFF/STREAM/RECORD`) judgment + negotiation state machine + runtime fallback + `--key-protocol` | P4b | three test groups for judgment table/state transitions/fallback; WT real-device confirm source | No |
| **P6** | Event synthesis wired into keymap (closed loop) | P5 | `Ctrl+1`/`Ctrl+/`/`Ctrl+Shift+letter` usable on real WT device; no duplicate triggering | ✅ **v0.3.0-beta (real Windows fix)** |
| **P7** | Observability and feature-ization (`:keys`, `[keyboard]` diag, `--reset-terminal`, extended API docs) | P6 | troubleshooting closed loop; docs updated | ✅ |
| **P8** | Cross-platform alignment (Linux uses same KeyChord; optional xterm modifyOtherKeys backend) | P6 | Linux regression zero change + name normalization full coverage | ✅ |
| **P9** | Release cleanup (manual, CHANGELOG, migration and fallback guide) | P8 | release checklist passes | ✅ **v0.3.0** |

**Dependency iron rule**: `P1→P2` must precede `P3→P4`; `P3` must precede `P4`; **forbidden to send `\x1b[?9001h` before P3 completes** (you would receive unparseable frames, turning user keystrokes into garbage); see sister document §12 "Ordering Taboo List" for details.

---

## 5. Interaction with Existing Mechanisms (Must Be Changed Synchronously)

| Interaction point | Location | Handling |
|---|---|---|
| Integrated terminal panel keyboard | `editor_view/terminal.py:189-208` | `key_to_terminal` changed to forward to `keyproto.legacy` (panel focused: protocol frame→chord→legacy bytes, semantics unchanged) |
| `ctrl+@` / `ctrl+grave` dual semantics | `terminal.py:33-45`, `editor.py:184-193`, `app.py:957-964` | **unchanged** (editor=completion, panel=switch terminal), P2 adds regression test to lock it |
| vim `ctrl+w` chord | `app.py:918-951`, `editor.py:224-230` | kept processed before keymap dispatch, unaffected by protocol layer |
| `handle_raw_key` signature | `interfaces.py:156` | extend to `handle_raw_key(raw, name: Optional[str] = None)` |
| pilot/headless testing | `textual/app.py:3334-3350` | headless driver unaffected, existing test semantics unchanged |
| Linux path | `textual/drivers/linux_driver.py` | **do not change driver**, only reuse KeyChord normalization in P8 |

---

## 6. Risks and Fallback

### 6.1 Five Principles for Risk Reduction (More Effective Than "Add Another Layer of Insurance")

1. **Elimination beats self-healing**: designs that make risk **not happen** take priority over "recover after it happens". Key fact: kitty protocol's push/pop is **force-stacked and isolated per primary/alternate screen** by the terminal (per spec; Textual also follows "push on entering alt screen, pop before leaving", `windows_driver.py:95→99`, `:129→132`), so a crash leaking a pop **will not pollute the parent shell**; whereas win32-input-mode (`CSI ? 9001 h`) is a **session-level private mode with no stack**, the parent shell and yate share the same pty session, and a leaked `l` makes the shell receive `CSI ... _` garbage.

2. **Isolate lifecycle and scope**: dangerous state is only allowed to exist in "shortest window + smallest environment". Example: `RECORD`/`OFF` tiers send no protocol sequence at all; only switch the event source after negotiation is confirmed.

3. **Recovery means must be orthogonal**: multiple layers of insurance cannot depend on the same assumption — `atexit` depends on normal shutdown, the exception hook depends on Python exceptions, `SetConsoleCtrlHandler` depends on console events, the residual marker depends on disk, `--reset-terminal` depends on user action. **Covering different failure surfaces is what makes sense.**

4. **Reuse beats copy**: reference upstream public APIs rather than reimplementing code — **reimplementation surface = drift surface**.

5. **Observable means manageable**: turn "degradation/deduplication/parse failure" into counters and states (`:keys`, `--diag`), turn "unknown silent key drops" into "known reportable phenomena".

### 6.2 Risk Register (Strengthened After Review)

| ID | Risk | Probability | Impact | Mitigation (strengthened items bolded) |
|---|---|---|---|---|
| **R-H1** | Terminal protocol state not restored (parent shell receives `CSI ... _` garbage) | Medium | **High** | ①**Eliminate**: default **prefer kitty** (stack-based + alt-screen isolation), win32-input-mode downgraded to **controlled enable** (Option B plan §3 D3); ②Isolate: `RECORD`/`OFF` tiers send no protocol sequence; ③Orthogonal self-heal: normal `stop` → `finally` → `atexit`/`crash._excepthook` pre-recovery (`crash.py:85-102`) → **`SetConsoleCtrlHandler` (Ctrl+C / Ctrl+Break / close window)**; ④**Cross-process self-heal: write "protocol residual marker" at startup, delete on normal exit; next startup if marker found → first send `\x1b[?9001l\x1b[<u` then continue** (covers SIGKILL/power loss); ⑤`yate --reset-terminal`; ⑥Close sequence **written directly to fd (`os.write(1, …)`)**, bypassing the possibly-stopped WriterThread; ⑦After recovery **read-back verify** `GetConsoleMode`, warn on failure |
| R-H2 | Self-built driver breaks mouse/size/focus | Medium | High | **`RECORD` tier directly reuses upstream `win32.EventMonitor` (zero reimplementation)**; `STREAM` tier injects tests item-by-item per **capability parity checklist** (Key/Mouse*/Resize/Focus/Paste); size **prefer reusing Textual's in-band resize** (`CSI ? 2048` + `\x1b[48;…t`), polling only as fallback; don't take over if no benefit |
| R-H3 | Protocol frame and legacy bytes both delivered → duplicate triggering | Medium | Medium | batch judgment + **5ms time-window deduplication** + **`dup suppressed` counter** (>0 treated as terminal anomaly, written to `:keys`/log for reporting) |
| R-H4 | Textual upstream drift | Medium | High | ①**Maximize reuse of upstream public APIs** (only override where necessary); ②`_UPSTREAM_ASSUMPTIONS` structural assertions → on failure **auto OFF (don't take over)** rather than crash; ③**Contract tests** (fixed INPUT_RECORD ↔ event-sequence snapshot, alarms on upstream upgrade); ④**CI adds "latest textual" job**; ⑤`pyproject.toml` tighten `textual>=8.0,<9` |
| R-H5 | Crash / native crash cannot clean up | Low | Medium | R-H1's ④⑤⑥ ("self-heal on next startup" specifically for SIGKILL) + `signal.SIGBREAK` |
| R-H6 | Key path performance | Low | Low | first `str.find("\x1b")` fast-forward, only enter state machine if ESC present; per-key budget < 50µs; `:keys` exposes recent N parse durations |
| **R-H7** (new) | Integrated terminal panel semantic drift (nvim inside the panel itself sends `\x1b[?9001h` to our PTY) | Medium | Medium | clarify panel path only does "frame → chord → legacy bytes"; emulator only records `?9001h` without implementing it, written into known limitations; add panel-link consistency tests |
| **R-H8** (new) | Key drop during handover between two input sources at startup | Low | Medium | **start new source thread first, then stop old thread**; batches already consumed within the handover window are directly transferred, no byte loss |
| **R-H9** (new) | Environment misjudgment (SSH→Windows, WSL, VS Code integrated terminal) | Medium | Low | `SourcePolicy` defaults conservative (no `WT_SESSION` → `RECORD`/`OFF`); these environments also can't get win32-input-mode anyway, won't be worse |
| **R-H10** (new) | User forces `--key-protocol=win32` but terminal doesn't support it | Low | Low | if terminal doesn't support it, still sends legacy bytes → keys normal (just can't get extra keys); only downgrade when "can receive frames but parse fails" (consecutive failure count; forced mode only warns) |

**Fallback switches (three tiers)**: env var `YATE_KEY_PROTOCOL=off` → CLI `--key-protocol off` → yaterc `key_protocol = "off"`; ultimate fallback `TEXTUAL_DRIVER=textual.drivers.windows_driver:WindowsDriver` (use native driver again).

---

## 7. Overall Acceptance

1. **After P2**: `Ctrl+/` works under any terminal; `Ctrl+P`/`Ctrl+1` work in vim mode (consistent with manual).

2. **After P6**: under Windows Terminal, `Ctrl+1`, `Ctrl+/`, `Ctrl+Shift+letter`, `Ctrl+Enter`, etc. — **any combination the terminal is willing to deliver to the pty** — are all reachable; no more "misreported as `ctrl+@` triggering completion".

3. **Recovery special**: after the four scenarios normal exit / uncaught exception / force-kill / local native crash, the terminal has no protocol residue.

4. **Performance**: no visible degradation in end-to-end keypress latency; no polling hotspot when idle (size polling merged with input waiting).

5. **Gate**: `.venv\Scripts\python.exe -m pyright` 0 errors; `$env:PYTHONDONTWRITEBYTECODE='1'; .venv\Scripts\python.exe -m pytest tests -q` all green.

6. **Not promised**: WT's own reserved keys (`ctrl+shift+p/w/a/k/1..9`) — that is Option C's domain (WT `settings.json`), not handled by this plan.

---

## 8. Explicitly Out of Scope of This Plan

- Option C: WT `settings.json` unbound / sendInput assistant (future `terminal-keys-install-plan.md`).

- yaterc's `[keys]` custom binding system (can be an optional sub-item of P7, planned separately).

- Integrated terminal emulator (`yate/editor_term`) support for win32-input-mode (the case where nvim inside the panel opens the protocol itself).

- macOS `modifyOtherKeys` backend (optional in P8, does not block release).

---

## 9. Key Evidence Quick Reference

> **2026-09-28 reconciliation**: this table is a historical forensics snapshot from 2026-09-19 (line numbers reflect the layout at that time). Among them

> `editor_view/keys.py` has been moved to `keyproto/legacy.py`, and app-layer anchors like `yate/app.py:985-999` have been invalidated by the layered

> refactor, see reconciliation note 1 / note 6 at the top; the yate-side current state in the table (e.g. "yate only recognizes `ctrl+/`") has been fixed/rewritten by SP1.

| Fact | Location |
|---|---|
| Textual only pushes kitty, doesn't query or parse (Linux `\x1b[>25u`) | `textual/drivers/linux_driver.py:29-34,285-292,388-390` |
| Non-Windows drivers **already** read byte stream and parse CSI-u (so no takeover needed there) | `linux_driver.py:285-292` + `_xterm_parser.py:355-429` |
| Windows only pushes and has no `DISABLE_KITTY_KEY` check | `textual/drivers/windows_driver.py:99,129` |
| Only 2026/2048 is true negotiation (DECRQM `$p` + DECRPM `$y`) | `linux_driver.py:315-324`, `_xterm_parser.py:23-25,311-331` |
| Windows input only takes `uChar`, discards VK/modifier keys | `textual/drivers/win32.py:242-278` |
| Control-character naming table | `textual/_ansi_sequences.py:23,39,58` |
| `solidus→slash` rename | `textual/keys.py:205-212` |
| App checks bindings first then calls `on_key`; Textual has built-in ctrl+p binding | `textual/app.py:4341-4343`, `:441,874-889` |
| yate only recognizes `ctrl+/`, `ctrl+number` is a dead entry | `editor_view/keys.py:16,72-79`, `keymaps/base.py:105-113` |
| app-layer string special cases | `yate/app.py:985-999` |
| vim swallows keys | `yate/keymaps/vim.py:170,415-416` |
| integrated terminal key table missing `/` | `yate/editor_term/emulator.py:139-148` |
| WT default binding list (`ctrl+p`/`ctrl+1`/`ctrl+/` unbound) | WT `defaults.json` |
| WT 1.25 preview onward supports kitty keyboard protocol | devblogs: Windows Terminal Preview 1.25 Release (2026-03-05) |
| nvim negotiates kitty/xterm/microsoft(win32-input-mode) via `'keyprotocol'` | Neovim `:help tui-input`, `:help 'keyprotocol'` |

> For step-by-step implementation details, interface signatures, table contents, sequence ordering, tests and effort estimates, see **`win-keybinding-protocol-plan.md`**.
