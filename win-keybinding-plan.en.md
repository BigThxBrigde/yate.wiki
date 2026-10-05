# yate Keyboard Input Refactoring · Master Plan (Root-cause Fix for Broken Windows Terminal Shortcuts)



> **Implementation status**: ✅ Implemented — 2026-10-05 full re-check: document self-description is consistent with code artifacts.

> Sister document: **`win-keybinding-protocol-plan.md`** (step-by-step implementation plan for Plan B, with strict ordering)

> Status: **Decision made — adopt Plan B (self-built Windows input channel + keyboard protocol negotiation)**

> Nature: This is not a patch, but an **input-layer refactoring + new feature (configurable keyboard protocol layer)**.



> **⚠️ 2026-09-26 post-layering-refactor calibration** (finalized 2026-09-19, re-checked after refactor):



> **🧭 2026-09-28 document-code cross-check addendum** (adds facts only, does not alter historical body text or conclusions):

>

> 1. **Path migration**: The `yate/editor_view/keys.py` referenced throughout **no longer exists** — its C0 codec was wholly migrated into

>    `yate/keyproto/legacy.py` (`event_to_raw` L52 / `textual_key_to_raw` L87, `_CTRL_PUNCT` L23),

>    see `keybinding-fix-wt-plans/keybinding-fix-wt-steps-plan-g.md` execution status table row PB1; `yate/interfaces.py` was also deleted (R2).

> 2. **Actual `keyproto/` module composition (6, not the 8 envisioned in §3)**: `chords.py` (`KeyChord` + VK/modifier-bit constants),

>    `aliases.py` (`chord_to_key_name`), `frames.py` (`Win32InputFrame` / `Win32FrameStream` /

>    `frame_to_key_name` / `frame_to_char` / `NAV_VK_NAMES`), `legacy.py`, `driver_windows.py`, `__init__.py`.

>    In the §3 table `model.py` → actually `chords.py`; `win32_input.py` + `stream.py` → actually `frames.py`;

>    **`kitty.py` and `negotiate.py` were not landed** (verified both files do not exist; the driver only enables win32-input-mode, see

>    `driver_windows.py:276` writes `\x1b[?9001h`, `:290` writes `\x1b[?9001l`).

> 3. **`Ctrl+/` has been fixed** (no longer "still broken" as stated in item 2 below): `legacy.py:28` now registers `"underscore": 0x1F`,

>    `keymaps/base.py:85` now registers `KEY_ALIASES["\x1f"] = "ctrl-/"` (SP1, commit `b03e40f`).

> 4. **`Ctrl+1` current state**: after the chord driver (`keyproto/driver_windows.py`) + PB6's `?9001h` frame decoding,

>    under WT `ctrl+1` **is reachable** (unattended real-machine acceptance 12/12 PASS, see `keybinding-fix-wt-steps-plan-g.md` row PB6;

>    user manual rewritten: `yate/resources/manual.en.md:374-385`). On the config side `key_protocol` now only accepts

>    `auto` / `legacy` (`config.py:64,71,152`), with **no** `win32`/`kitty`/`off` options, and no

>    `--key-protocol` / `--reset-terminal` CLI parameters.

> 5. **Unlanded observability items**: the `:keys` troubleshooting panel (no such command; not registered in `commands.py`) and

>    the `[keyboard]` section of `diagnostics.py` (verified `diagnostics.py:68-81` `sections` table has no such section).

> 6. **Line numbers will always drift**: old line numbers in the body text / §9 quick-reference table (`app.py:985-999`, `vim.py:170,415-416`,

>    `emulator.py:139-148`, etc.) are handled per this document's own rule "rely on comments/symbol names", and are not rewritten line-by-line here.

>

> 1. **P2.4 was completed incidentally by the refactor** (`9fa5ac8`): the app-layer `ctrl+shift+e`/`ctrl+1`/`ctrl+p` string special-cases were migrated to

>    `Editor.handle_key` (`yate/editor.py:618-626`, L3) as event.key branches, preceding keymap dispatch —

>    **vim key-swallowing no longer affects these three keys; `Ctrl+P` is restored under both vim and vsc key positions** (one of the three keys in Issue IKH1RA).

>    Remaining work is just regression guarding (`wt-keybinding-fix-plan.md` SP2).

> 2. **`Ctrl+/` still broken and root cause unchanged**: `\x1f` is named `ctrl+underscore` by Textual, `event_to_raw` has no such entry → key is dropped

>    (verified today: `XTermParser` outputs `ctrl+underscore` for `\x1f`; vim `_handle_insert` L185 / `_handle_normal` L431 double-swallow points).

>    Fix = `wt-keybinding-fix-plan.md` SP1 (`_CTRL_PUNCT` add `underscore` + `KEY_ALIASES` add display alias).

>    **(2026-09-28 check: fixed, see addendum note 3 above.)**

> 3. **`Ctrl+1` conclusion unchanged**: both conhost and Textual drop the modifier, physically unreachable; the only root-cause path remains Plan B of this plan (P3–P6).

>    **(2026-09-28 check: the legacy-path conclusion still holds; but after the chord driver + win32-input-mode frame decoding landed,

>    it is reachable under WT — see addendum note 4 above.)**

> 4. **Anchor conversion**: `yate/interfaces.py` was deleted (R2), all old references like `app.py:985-999` are invalid —

>    the full conversion table is in the "2026-09-26 calibration" section at the head of the sister document; the whole text relies on it.

> 5. **Preliminary slice**: `wt-keybinding-fix-plan.md` (= the quick-fix subset of Plan A's P2, independently publishable) was generated in this document's directory.

> 6. **§2 evidence table and §9 quick-reference table retain their 2026-09-19 original form as historical evidence** (referenced `app.py:985-999` etc. are the layout at that time),

>    implementation must uniformly use the post-refactor anchors from the calibration table.



---



## 0. Decision Summary



| Item | Conclusion |
|---|---|
| Adopted plan | **B**: yate takes over the Windows keyboard input channel itself, actively negotiates the keyboard protocol (win32-input-mode / kitty), and decodes protocol frames itself |
| Takeover granularity (revised after review) | **Three-tier source strategy**: `OFF`→Textual native driver; `STREAM`→take over the byte stream (protocol frames); `RECORD`→our driver internally falls back to Win32 record reads (equivalent to today's behavior). The decision is made **inside the driver** and is **runtime-revertible**, rather than picking a driver class once before App construction based on "is the terminal WT + does it support kitty" (rationale in §3.1) |
| Disposition of Plan A | No longer an "optional fix", downgraded to an **embedded prerequisite submodule of B** (Phase 1–2). It is a necessary condition for B to work, and is **independently publishable** as a bugfix |
| Disposition of Plan C | Explicitly **removed from this plan** (WT `settings.json` unbound/sendInput) — it is a "last mile" user-configuration helper, tracked in a separate plan |
| New code | New sub-package `yate/keyproto/` (**2026-09-28 check: actually 6 modules landed**, not the originally envisioned 8 — see addendum note below) + `YateWindowsDriver` + new CLI/yaterc options + `:keys` troubleshooting panel (**check: the `:keys` panel and `--key-protocol` / `--reset-terminal` CLI were not landed**) |
| Ordering iron rule | `P0 probe → P1 KeyChord → P2 name layer (publishable) → P3 frame codec → P4 Driver refactor → P5 negotiation → P6 closed loop (publishable) → P7 observability → P8 cross-platform alignment → P9 release`, **no skipping / parallel reordering** (rationale in §4 and sister document §12) |



---



## 1. Why Only B Works (Three Hard Constraints)



1. **Pure yate-side renaming cannot save all keys.** The terminal only reports keys "that have a legacy encoding"; `Ctrl+1`/`Ctrl+Shift+Letter` have no encoding at all on Windows; and Textual's Windows driver only takes `uChar` (a single char) and discards `wVirtualKeyCode`/`dwControlKeyState` (`textual/drivers/win32.py:271-278`), so the information is lost mid-channel. No amount of alias tables can conjure `Ctrl+1`.

2. **Textual only "blindly sends" the protocol without negotiating, and reads it wrong.** It writes `\x1b[>25u` (Linux) / `\x1b[>1u` (Windows), and on exit writes `\x1b[<u`, but **never queries** `CSI ? u`, nor **parses** the status reply (`_re_terminal_mode_response` only recognizes DECRPM 2026/2048, `textual/_xterm_parser.py:23-25,311-331`). More critically, the Windows-side input goes through `ReadConsoleInputW` (`win32.py:242-259`), which **cannot see the VT byte stream**, so the negotiation result is effectively meaningless to it.

3. **win32-input-mode is the only channel on Windows that can express "any physical key + modifier".** `CSI Vk;Sc;Uc;Kd;Cs;Rc _` carries the virtual-key code and modifier-state bits, which is exactly why nvim is usable on Windows (`:help 'keyprotocol'`'s `microsoft` backend). To use it, you must **own the input channel yourself**.



---



## 2. Current State and Root Cause (Evidence Preserved)



### 2.1 Input Chain



```

Terminal key ─①→ Textual driver ─②→ Textual key name ─③→ yate raw bytes ─④→ keymap binding

```



- ① Windows: `ReadConsoleInputW`, only takes `uChar`, records where `dwControlKeyState!=0 and VK==0` are discarded whole (`textual/drivers/win32.py:242-278`); `stdin` mode is overwritten to `ENABLE_VIRTUAL_TERMINAL_INPUT` (`:176-180`), but this setting is ineffective for record-style reads.

- ② Control-character naming is fixed in `textual/_ansi_sequences.py:23,39,58` (`0x00→ctrl+@`, `0x10→ctrl+p`, `0x1f→ctrl+underscore`); kitty CSI-u goes through `_xterm_parser.py:355-409`, where `/` is renamed via `solidus→slash` (`textual/keys.py:205-212`).

- ③ yate only recognizes a few spellings: `_CTRL_PUNCT = {"[","\\","]","/"}` at `editor_view/keys.py:16`; `keymaps/base.py:105-113` encodes `ctrl+number` into the kitty string `\x1b[49;5u`, but `textual_key_to_raw("ctrl+1")` returns `None` (dead entry).

- ④ In `app.on_key`, `ctrl+shift+e`/`ctrl+1`/`ctrl+p` are **exact string comparisons** (`yate/app.py:985-999`); unmapped keys in vim mode are swallowed by `_handle_normal` (`keymaps/vim.py:415-416`) and never bubble up.



### 2.2 Per-Key Localization



| Key | Binding location | Textual name on real arrival | Result |
|---|---|---|---|
| `Ctrl+Q` / `Ctrl+W` | `vsc.py:87/86` (raw `\x11`/`\x17`) | `ctrl+q` / `ctrl+w` → letter branch generates the same byte | ✅ |
| `Ctrl+/` | `vsc.py:99` (raw `\x1f`) | `ctrl+underscore` (legacy) or `ctrl+slash` (kitty) | ❌ inevitably broken (cross-platform) |
| `Ctrl+1` | `vsc.py:102` + `app.py:990` | Windows has no encoding → no event, or `U+0000` → `ctrl+@` → triggers completion treated as Ctrl+Space (`editor.py:189`) | ❌ |
| `Ctrl+P` | only `app.py:995` | must be exactly `ctrl+p` and bubble up to app; swallowed in vim mode | ⚠️ inevitably broken in vim |



### 2.3 Root Causes



- **R1** Key-name spelling drift (`ctrl+/`) → mismatch at the name layer drops the key.

- **R2** App-layer string special-cases and the keymap table run in parallel with no unified fallback.

- **R3** vim swallows keys, conflicting with the manual's promise (`manual.zh.md:428`).

- **R4** The Windows channel only retains `uChar`; keys without a legacy encoding are unreachable (**only solvable by Plan B**).

- **R5** WT reserved keys (`ctrl+shift+p/w/a/k/1..9`, per WT `defaults.json`) cannot be overridden by the app; but `ctrl+p`/`ctrl+1`/`ctrl+/` are **not in the reserved list**, so their problem is not WT stealing keys.



---



## 3. Target Architecture (After B Lands)



```

Terminal ──┬── legacy bytes ──────────────┐

       └── protocol frame (win32 `_` / kitty `u`) ─┐

                                          ▼

                        yate/keyproto/stream.py   ← frame splitting (injectable reader, for testability)

                                          │

                    ┌─────────────────────┴─────────────────────┐

                    ▼                                           ▼

      win32_input.py / kitty.py decode                XTermParser(Textual)

                    └──────────────► KeyChord ◄─────────────────┘

                                        │

                             Keymap.lookup(raw, canonical)

                                        │

                                     action

```



| New module | Responsibility |
|---|---|
| `yate/keyproto/model.py` | `KeyChord` (code/mods/event/source/text) + canonical name |
| `yate/keyproto/aliases.py` | spelling-alias normalization (absorbs the original `_CTRL_PUNCT`, becoming the single authoritative table) |
| `yate/keyproto/legacy.py` | `KeyChord → legacy bytes` (merges the three tables `editor_view/keys.py`, `keymaps/base.py`, `editor_term/emulator.py`) |
| `yate/keyproto/win32_input.py` | `CSI Vk;Sc;Uc;Kd;Cs;Rc _` codec + VK/Cs tables |
| `yate/keyproto/kitty.py` | CSI-u codec + flags request/close sequences + (P8) modifyOtherKeys |
| `yate/keyproto/negotiate.py` | capability probing, ordering, timeout, degradation, runtime state |
| `yate/keyproto/stream.py` | byte-stream frame splitter (protocol frame vs passthrough) |
| `yate/keyproto/driver_windows.py` | `YateWindowsDriver`: replace input thread + size polling + three-tier recovery |



> **2026-09-28 check**: the table above is the **target form**; actual landing see addendum note 2 at the head — `model.py`→`chords.py`,

> `win32_input.py`+`stream.py`→`frames.py` (`Win32FrameStream`), `kitty.py` and `negotiate.py` not landed;

> `aliases.py` now only exports `chord_to_key_name()` (no `CANONICAL_ALIASES` / `CANONICAL_NAMES`),

> `legacy.py` now only exports `event_to_raw()` / `textual_key_to_raw()` (no `to_legacy_bytes()`).



### 3.1 Input Source Strategy (Revised After Review)



The intuitive direction "use the built-in if the terminal is capable enough, only take over if not" is correct, but **the judgment condition and fallback target must change**:



| Tier | Trigger condition | Input source | Notes |
|---|---|---|---|
| `OFF` | `--key-protocol off` / `YATE_KEY_PROTOCOL=off` / stdin is not a console (`GetConsoleMode` fails, e.g. `yate < file`, wrapped in a pipe) | **Textual native `WindowsDriver`** | a true "use built-in" escape hatch, zero deviation |
| `STREAM` | `auto` default + protocol benefit expected: `WT_SESSION` present, or `--key-protocol=win32/kitty` explicitly specified | **we take over the byte stream**: `os.read` + `FrameSplitter` + protocol decode | the only path to get `Ctrl+1`/`Ctrl+/`/`Ctrl+Shift+X` |
| `RECORD` | under `auto` no protocol to expect (old conhost, unknown terminal, `TERM` doesn't support VT), or STREAM runtime parsing fails continuously | the **`ReadConsoleInputW` record source** inside our driver (**directly reuse upstream `win32.EventMonitor`, zero reimplementation**) | avoids the extra risk of "took over but zero benefit"; behavior identical to today per-event |
| `STREAM` internal priority | see Plan B §3 D3 | **kitty takes priority over win32-input-mode** (asymmetric risk, see §6.2 R-H1) | let the "self-healing protocol" carry the default path |



**Why we cannot do "WT + supports kitty → use Textual built-in"**:



1. Textual's Windows driver reads Win32 **records** (`textual/drivers/win32.py:242-259`), only taking `uChar` (`:271-278`). Protocol negotiation changes "what the terminal writes to the pty", not "what the driver reads".

2. `Ctrl+1` has no legacy encoding: even if conhost receives `CSI 49;5u` per kitty, all it can hand to the reader is `uChar` (`0` or `'1'`), **modifier info is irreversibly lost** → Textual either gets no event, or turns it into `ctrl+@` (triggers completion) or literal `1` (worse than "no response").

3. "Whether frames can arrive at the reader as bytes" **requires owning the byte stream first to judge** (chicken-and-egg). So the judgment must be placed after owning the channel, using a **self-correcting frame splitter** (frames if there are frames, passthrough if not) instead of preemptive judgment; placing the judgment before `App.__init__` is one-shot and uncorrectable.

4. Conversely, **non-Windows is already the form you envisioned**: Textual's `LinuxDriver` already reads the byte stream and parses CSI-u (`linux_driver.py:285-292` + `_xterm_parser.py:355-409`), so P8 only does name normalization, **not taking over the driver**.

5. Your envisioned "take over only when capability is insufficient" is fully preserved in this version, just with a changed criterion: not "does the terminal support kitty", but "**can the current input path hand VK/modifiers to us**", and **the minimal usable form of takeover is the RECORD source (equivalent to old behavior), upgrading to STREAM only when there is benefit**.



**Existing modules to modify**: `yate/app.py` (`driver_class` injection, `handle_raw_key(raw, name)`), `yate/keymaps/base.py` (name index), `yate/keymaps/vim.py` (bubbling), `yate/editor_view/{keys,editor}.py`, `yate/editor_term/emulator.py` (`key_to_terminal` forwarded to `legacy.py`), `yate/interfaces.py`, `yate/config.py`, `yate/cli.py`, `yate/diagnostics.py`, `yate/crash.py` (recovery hook).



---



## 4. Phase Overview (Strict Order, No Reordering)



| Phase | Content | Depends on | DoD (Definition of Done) | Independently publishable |
|---|---|---|---|---|
| **P0** | Probe and fact solidification (`tools/probe_keys.py`, real-machine frame capture, DECRQM/`CSI ? u` behavior validation) | — | capture report + `tests/fixtures/win32_input_frames.py` | No (tooling) |
| **P1** | `KeyChord` model + alias table + `legacy_bytes` (pure functions) | P0 | table-driven unit tests all green (including all real spellings) | No |
| **P2** | Name layer wired into dispatch (= original Plan A): keymap name index, app migration, vim bubbling, integrated-terminal alignment | P1 | `Ctrl+/` restored cross-platform, `Ctrl+P` restored in vim, pyright/pytest all green | ✅ **v0.3.0-alpha (bugfix release)** |
| **P3** | win32/kitty frame codec (pure functions, not wired) | P0 | table-driven unit tests green using P0 fixtures | No |
| **P4a** | `YateWindowsDriver` skeleton + **RECORD record source** (reuse upstream `win32.EventMonitor`, first establish a "equivalent to today" regression baseline) | P2 | **per-event equivalent** to the native driver | No |
| **P4b** | **STREAM byte-stream source** + size polling + three-tier recovery | P4a,P3 | passthrough path with no protocol equivalent to RECORD | No |
| **P5** | Source strategy (`OFF/STREAM/RECORD`) judgment + negotiation state machine + runtime fallback + `--key-protocol` | P4b | three sets of unit tests for judgment table / state transitions / fallback; WT real-machine confirms source | No |
| **P6** | Event synthesis wired into keymap (closed loop) | P5 | `Ctrl+1`/`Ctrl+/`/`Ctrl+Shift+Letter` usable on real WT machine; no duplicate triggering | ✅ **v0.3.0-beta (real Windows fix)** |
| **P7** | Observability and feature-ization (`:keys`, `[keyboard]` diag, `--reset-terminal`, extended API docs) | P6 | troubleshooting closed loop; docs updated | ✅ |
| **P8** | Cross-platform alignment (Linux goes through the same KeyChord; optional xterm modifyOtherKeys backend) | P6 | Linux regression zero change + name-normalization full coverage | ✅ |
| **P9** | Release cleanup (manual, CHANGELOG, migration and fallback guide) | P8 | release checklist passes | ✅ **v0.3.0** |



**Dependency iron rule**: `P1→P2` must precede `P3→P4`; `P3` must precede `P4`; **forbidden to send `\x1b[?9001h` before P3 completes** (you would receive unparseable frames, turning user keystrokes into garbage); see sister document §12 "Ordering Taboo List" for details.



---



## 5. Interaction With Existing Mechanisms (Must Change in Sync)



| Interaction point | Location | Handling |
|---|---|---|
| Integrated terminal panel keyboard | `editor_view/terminal.py:189-208` | `key_to_terminal` changed to forward to `keyproto.legacy` (when panel focused, protocol frame→chord→legacy bytes, semantics unchanged) |
| `ctrl+@` / `ctrl+grave` dual semantics | `terminal.py:33-45`, `editor.py:184-193`, `app.py:957-964` | **unchanged** (editor=completion, panel=switch terminal), P2 adds regression test to lock it |
| vim `ctrl+w` chord | `app.py:918-951`, `editor.py:224-230` | keep handled before keymap dispatch, unaffected by the protocol layer |
| `handle_raw_key` signature | `interfaces.py:156` | extended to `handle_raw_key(raw, name: Optional[str] = None)` |
| pilot/headless tests | `textual/app.py:3334-3350` | headless driver unaffected, existing test semantics unchanged |
| Linux path | `textual/drivers/linux_driver.py` | **do not change driver**, only reuse KeyChord normalization in P8 |



---



## 6. Risks and Fallback



### 6.1 Five Principles to Reduce Risk (More Effective Than "Add Another Safety Net")



1. **Elimination beats self-healing**: designs that make risk **not happen** take priority over "recover after it happens". Key fact: kitty protocol's push/pop is **force-stacked-and-isolated by the terminal per main/alt screen** (required by spec; Textual also follows "push on entering alt screen, pop before leaving", `windows_driver.py:95→99`, `:129→132`), so a crash leaking a pop **will not pollute the parent shell**; whereas win32-input-mode (`CSI ? 9001 h`) is a **session-level private mode with no stack**, the parent shell and yate share the same pty session, and a leaked `l` makes the shell receive `CSI ... _` garbage.

2. **Isolate lifecycle and scope**: dangerous state may only exist in the "shortest window + smallest environment". Example: `RECORD`/`OFF` tiers send not a single protocol sequence; only switch the event source after negotiation is confirmed.

3. **Recovery means must be orthogonal**: multiple safety nets cannot rely on the same assumption — `atexit` relies on normal shutdown, the exception hook relies on Python exceptions, `SetConsoleCtrlHandler` relies on console events, the residual marker relies on disk, `--reset-terminal` relies on user action. **Only covering different failure surfaces is meaningful.**

4. **Reuse beats copy**: reference upstream public APIs rather than reimplementing code; **reimplementation surface = drift surface**.

5. **Observable means manageable**: turn "degradation/dedup/parse failure" into counters and state (`:keys`, `--diag`), turning "unknown silent key drops" into "known reportable phenomena".



### 6.2 Risk Register (Strengthened After Review)



| ID | Risk | Probability | Impact | Mitigation (strengthened items bolded) |
|---|---|---|---|---|
| **R-H1** | Terminal protocol state not restored (parent shell receives `CSI ... _` garbage) | Medium | **High** | ①**Eliminate**: default **prefer kitty** (stacked + alt-screen isolated), win32-input-mode downgraded to **controlled enable** (Plan B §3 D3); ②Isolate: `RECORD`/`OFF` tiers send no protocol sequences; ③Orthogonal self-heal: normal `stop` → `finally` → `atexit`/`crash._excepthook` pre-recovery (`crash.py:85-102`) → **`SetConsoleCtrlHandler` (Ctrl+C / Ctrl+Break / close window)**; ④**Cross-process self-heal: write a "protocol residual marker" at startup, delete on normal exit; next startup finds the marker → first send `\x1b[?9001l\x1b[<u` then continue** (covers SIGKILL/power loss); ⑤`yate --reset-terminal`; ⑥Close sequence **written directly to fd (`os.write(1, …)`)**, bypassing a possibly-stopped WriterThread; ⑦After recovery **read back and verify** `GetConsoleMode`, warn on failure |
| R-H2 | Self-built driver breaks mouse/size/focus | Medium | High | **`RECORD` tier directly reuses upstream `win32.EventMonitor` (zero reimplementation)**; `STREAM` tier injects tests item-by-item per **capability parity checklist** (Key/Mouse*/Resize/Focus/Paste); size **prefers reusing Textual's in-band resize** (`CSI ? 2048` + `\x1b[48;…t`), polling only as fallback; no takeover if no benefit |
| R-H3 | Protocol frames and legacy bytes both arrive → duplicate triggering | Medium | Medium | batch judgment + **5ms time-window dedup** + **`dup suppressed` counter** (>0 treated as terminal anomaly, reportable via `:keys`/logs) |
| R-H4 | Textual upstream drift | Medium | High | ①**Maximize reuse of upstream public APIs** (only override where necessary); ②`_UPSTREAM_ASSUMPTIONS` structural assertions → on failure **auto OFF (no takeover)** rather than crash; ③**contract tests** (fixed INPUT_RECORD ↔ event-sequence snapshot, alerts on upstream upgrade); ④**CI adds "latest textual" job**; ⑤`pyproject.toml` tightens `textual>=8.0,<9` |
| R-H5 | Crash / native crash cannot clean up | Low | Medium | R-H1's ④⑤⑥ ("self-heal next startup" specifically for SIGKILL) + `signal.SIGBREAK` |
| R-H6 | Key-path performance | Low | Low | first `str.find("\x1b")` fast-forward, only enter state machine if ESC present; per-key budget < 50µs; `:keys` exposes the parse time of the most recent N times |
| **R-H7** (new) | Integrated terminal panel semantic drift (nvim inside the panel sends `\x1b[?9001h` to our PTY itself) | Medium | Medium | make clear the panel path only does "frame → chord → legacy bytes"; the emulator only records, does not implement, `?9001h`, and writes it into known limitations; add panel-link consistency tests |
| **R-H8** (new) | Key drop during handover between two input sources at startup | Low | Medium | **start the new source thread first, then stop the old thread**; batches already consumed within the handover window are directly transferred, no byte dropped |
| **R-H9** (new) | Environment misjudgment (SSH→Windows, WSL, VS Code integrated terminal) | Medium | Low | `SourcePolicy` defaults conservative (no `WT_SESSION` → `RECORD`/`OFF`); these environments anyway cannot get win32-input-mode, so they won't be worse |
| **R-H10** (new) | User forces `--key-protocol=win32` but terminal doesn't support it | Low | Low | terminal sends legacy bytes anyway when unsupported → keys normal (just no extra keys); only "can receive frames but parse fails" triggers degradation (continuous failure counter; forced mode only warns) |



**Fallback switch (three tiers)**: env var `YATE_KEY_PROTOCOL=off` → CLI `--key-protocol off` → yaterc `key_protocol = "off"`; ultimate fallback `TEXTUAL_DRIVER=textual.drivers.windows_driver:WindowsDriver` (revert to native driver).



---



## 7. Overall Acceptance



1. **After P2**: `Ctrl+/` works under any terminal; `Ctrl+P`/`Ctrl+1` work in vim mode (consistent with the manual).

2. **After P6**: Under Windows Terminal, `Ctrl+1`, `Ctrl+/`, `Ctrl+Shift+Letter`, `Ctrl+Enter`, etc. — **every combination the terminal is willing to deliver to the pty** — are all reachable; no more "misreported as `ctrl+@` triggering completion".

3. **Recovery special**: after the four scenarios normal exit / uncaught exception / force-kill / local native crash, the terminal has no protocol residue.

4. **Performance**: no visible degradation in end-to-end key latency; no polling hotspot when idle (size polling merged with input wait).

5. **Gate**: `.venv\Scripts\python.exe -m pyright` 0 errors; `$env:PYTHONDONTWRITEBYTECODE='1'; .venv\Scripts\python.exe -m pytest tests -q` all green.

6. **Not promised**: WT's own reserved keys (`ctrl+shift+p/w/a/k/1..9`) — that is the domain of Plan C (WT `settings.json`), not handled by this plan.



---



## 8. Explicitly Out of Scope



- Plan C: WT `settings.json` unbound / sendInput helper (future `terminal-keys-install-plan.md`).

- yaterc's `[keys]` custom binding system (can be an optional sub-item of P7, tracked separately).

- Integrated terminal emulator (`yate/editor_term`) support for win32-input-mode (the case where nvim running in the panel opens the protocol itself).

- macOS `modifyOtherKeys` backend (optional in P8, does not block release).



---



## 9. Key Evidence Quick Reference



> **2026-09-28 check**: this table is a 2026-09-19 historical-evidence snapshot (line numbers belong to the layout at that time). Among them

> `editor_view/keys.py` has migrated to `keyproto/legacy.py`, and app-layer anchors like `yate/app.py:985-999` have been invalidated by the layering

> refactor, see addendum note 1 / note 6 at the head; the yate-side status in the table (e.g. "yate only recognizes `ctrl+/`") has been rewritten by the SP1 fix.



| Fact | Location |
|---|---|
| Textual only pushes kitty, doesn't query or parse (Linux `\x1b[>25u`) | `textual/drivers/linux_driver.py:29-34,285-292,388-390` |
| Non-Windows drivers **already** read the byte stream and parse CSI-u (so no takeover needed there) | `linux_driver.py:285-292` + `_xterm_parser.py:355-429` |
| Windows only pushes and has no `DISABLE_KITTY_KEY` check | `textual/drivers/windows_driver.py:99,129` |
| Only 2026/2048 are true negotiation (DECRQM `$p` + DECRPM `$y`) | `linux_driver.py:315-324`, `_xterm_parser.py:23-25,311-331` |
| Windows input only takes `uChar`, discards VK/modifiers | `textual/drivers/win32.py:242-278` |
| Control-character naming table | `textual/_ansi_sequences.py:23,39,58` |
| `solidus→slash` rename | `textual/keys.py:205-212` |
| App checks bindings first then calls `on_key`; Textual has built-in ctrl+p binding | `textual/app.py:4341-4343`, `:441,874-889` |
| yate only recognizes `ctrl+/`, `ctrl+number` is a dead entry | `editor_view/keys.py:16,72-79`, `keymaps/base.py:105-113` |
| app-layer string special-cases | `yate/app.py:985-999` |
| vim swallows keys | `yate/keymaps/vim.py:170,415-416` |
| integrated terminal key table missing `/` | `yate/editor_term/emulator.py:139-148` |
| WT default binding list (`ctrl+p`/`ctrl+1`/`ctrl+/` unbound) | WT `defaults.json` |
| WT 1.25 preview onward supports kitty keyboard protocol | devblogs: Windows Terminal Preview 1.25 Release (2026-03-05) |
| nvim negotiates kitty/xterm/microsoft(win32-input-mode) via `'keyprotocol'` | Neovim `:help tui-input`, `:help 'keyprotocol'` |



> For step-by-step implementation details, interface signatures, table contents, sequence ordering, tests, and effort estimates, see **`win-keybinding-protocol-plan.md`**.
