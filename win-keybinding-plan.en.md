# yate Keyboard Input Overhaul · Master Plan (Radical Fix for Windows Terminal Keybinding Failures)

> Naming prefix: `win_keybinding_*`
> Sibling document: **`win-keybinding-protocol-plan.md`** (step-by-step implementation plan for Plan B, with a strict ordering)
> Status: **Decision made — adopt Plan B (self-owned Windows input channel + keyboard protocol negotiation)**
> Nature: This is not a patch but an **input-layer overhaul + new feature (configurable keyboard protocol layer)**.

> **⚠️ 2026-09-26 recalibration after the layered refactor** (finalized 2026-09-19, re-checked after the refactor):

> **🧭 2026-09-28 document-vs-code verification notes** (facts only; historical body text and conclusions unchanged):
>
> 1. **Path migration**: `yate/editor_view/keys.py`, referenced throughout, **no longer exists** — its C0 encoding moved wholesale into
>    `yate/keyproto/legacy.py` (`event_to_raw` L52 / `textual_key_to_raw` L87, `_CTRL_PUNCT` L23);
>    see row PB1 of the execution status table in `keybinding-fix-wt/keybinding-fix-wt-steps-plan-g.md`; `yate/interfaces.py` was also deleted (R2).
> 2. **Actual module composition of `keyproto/` (6 modules, not the 8 envisioned in §3)**: `chords.py` (`KeyChord` + VK/modifier-bit constants),
>    `aliases.py` (`chord_to_key_name`), `frames.py` (`Win32InputFrame` / `Win32FrameStream` /
>    `frame_to_key_name` / `frame_to_char` / `NAV_VK_NAMES`), `legacy.py`, `driver_windows.py`, `__init__.py`.
>    In the §3 table, `model.py` is actually `chords.py`; `win32_input.py` + `stream.py` are actually `frames.py`;
>    **`kitty.py` and `negotiate.py` were never implemented** (verified: both files do not exist; the driver only enables win32-input-mode, see
>    `driver_windows.py:276` writing `\x1b[?9001h` and `:290` writing `\x1b[?9001l`).
> 3. **`Ctrl+/` is fixed** (no longer "still broken" as described in item 2 below): `legacy.py:28` now registers `"underscore": 0x1F`,
>    and `keymaps/base.py:85` registers `KEY_ALIASES["\x1f"] = "ctrl-/"` (SP1, commit `b03e40f`).
> 4. **`Ctrl+1` current status**: with the chord driver (`keyproto/driver_windows.py`) + PB6's `?9001h` frame decoding,
>    `ctrl+1` **is now reachable** under WT (unattended acceptance on real hardware 12/12 PASS, see row PB6 of `keybinding-fix-wt-steps-plan-g.md`;
>    the user manual has been rewritten: `yate/resources/manual.en.md:374-385`). On the config side, `key_protocol` now only accepts
>    `auto` / `legacy` (`config.py:64,71,152`) — **no** `win32`/`kitty`/`off` three tiers, and no
>    `--key-protocol` / `--reset-terminal` CLI arguments.
> 5. **Observability items not implemented**: the `:keys` troubleshooting panel (no such command; not registered in `commands.py`) and
>    the `[keyboard]` section in `diagnostics.py` (verified: the `sections` table at `diagnostics.py:68-81` has no such section).
> 6. **Line numbers always drift**: old line numbers in the body text / §9 quick-reference table (`app.py:985-999`, `vim.py:170,415-416`,
>    `emulator.py:139-148`, etc.) are handled per this document's own statement "defer to comments/symbol names"; they are not rewritten item by item this time.
>
> 1. **P2.4 was incidentally completed by the refactor** (`9fa5ac8`): the app-layer `ctrl+shift+e`/`ctrl+1`/`ctrl+p` string special cases were migrated into
>    the event.key branches of `Editor.handle_key` (`yate/editor.py:618-626`, L3), dispatched before the keymap —
>    **vim key-swallowing no longer affects these three keys; `Ctrl+P` is restored under both vim/vsc keymaps** (one of the three keys of Issue IKH1RA).
>    Remaining work is only regression guarding (`wt-keybinding-fix-plan.md` SP2).
> 2. **`Ctrl+/` was still broken with an unchanged root cause**: `\x1f` was named `ctrl+underscore` by Textual, and `event_to_raw` had no entry for it → the key was dropped
>    (measured same day: `XTermParser` emits `ctrl+underscore` for `\x1f`; vim double-swallow points at `_handle_insert` L185 / `_handle_normal` L431).
>    Fix = `wt-keybinding-fix-plan.md` SP1 (`_CTRL_PUNCT` gains `underscore` + `KEY_ALIASES` gains a display alias).
>    **(2026-09-28 verification: fixed, see verification note 3 above.)**
> 3. **`Ctrl+1` conclusion unchanged**: both conhost/Textual drop the modifiers, physically unreachable; the only radical fix remains Plan B of this plan (P3–P6).
>    **(2026-09-28 verification: the legacy-path conclusion still holds; but after the chord driver + win32-input-mode frame decoding landed,
>    it became reachable under WT, see verification note 4 above.)**
> 4. **Anchor conversion**: `yate/interfaces.py` was deleted (R2), so old references like `app.py:985-999` are all invalid —
>    the full conversion table is in the "2026-09-26 recalibration" section at the head of the sibling document; defer to it throughout.
> 5. **Early slice**: `wt-keybinding-fix-plan.md` (= the P2 quick-stopgap subset of Plan A, independently shippable) was generated in the same directory as this document.
> 6. **§2 evidence table and §9 quick-reference table are preserved in their 2026-09-19 original form as historical evidence** (references like `app.py:985-999` reflect the layout at that time);
>    during implementation always use the post-refactor anchors from the recalibration table.

---

## 0. Decision Summary

| Item | Conclusion |
|---|---|
| Adopted plan | **B**: yate takes over the Windows keyboard input channel itself, proactively negotiates the keyboard protocol (win32-input-mode / kitty), and decodes protocol frames itself |
| Takeover granularity (revised after review) | **Three-tier source strategy**: `OFF`→Textual native driver; `STREAM`→take over the byte stream (protocol frames); `RECORD`→our driver internally falls back to Win32 record reading (equivalent to today's behavior). The decision is made **inside the driver** and is **fallback-able at runtime**, rather than selecting the driver class once before App construction based on "is the terminal WT + does it support kitty" (rationale in §3.1) |
| Disposition of Plan A | No longer an "optional fix"; demoted to a **prerequisite embedded sub-module of B** (Phase 1–2). It is a necessary condition for B to work, and **can be shipped independently** as a bugfix |
| Disposition of Plan C | Explicitly **removed from this plan** (WT `settings.json` unbound/sendInput) — it is a "last mile" user-configuration helper; a separate plan |
| New code | New sub-package `yate/keyproto/` (**2026-09-28 verification: actually 6 modules landed**, not the originally envisioned 8 — see verification notes below) + `YateWindowsDriver` + new CLI/yaterc options + `:keys` troubleshooting panel (**verification: the `:keys` panel and the `--key-protocol` / `--reset-terminal` CLI are not implemented**) |
| Ordering iron rule | `P0 probes → P1 KeyChord → P2 name layer (shippable) → P3 frame codec → P4 driver refactor → P5 negotiation → P6 closed loop (shippable) → P7 observability → P8 cross-platform alignment → P9 release`; **no skipping / no reordering / no parallelizing** (rationale in §4 and the sibling document §12) |

---

## 1. Why B Is the Only Option (Three Hard Constraints)

1. **Renaming on the yate side alone cannot save every key.** The terminal only reports keys that "have a legacy encoding"; `Ctrl+1`/`Ctrl+Shift+letter` have no encoding on Windows at all; Textual's Windows driver additionally takes only the single `uChar` character and discards `wVirtualKeyCode`/`dwControlKeyState` (`textual/drivers/win32.py:271-278`) — the information is lost midway through the channel. No amount of alias tables can conjure `Ctrl+1`.
2. **Textual only "blindly sends" the protocol, never negotiates, and reads the wrong way.** It writes `\x1b[>25u` (Linux)/`\x1b[>1u` (Windows) and `\x1b[<u` on exit, but **never queries** `CSI ? u` and **never parses** status replies (`_re_terminal_mode_response` only recognizes DECRPM 2026/2048, `textual/_xterm_parser.py:23-25,311-331`). More critically, Windows-side input goes through `ReadConsoleInputW` (`win32.py:242-259`), which **cannot see the VT byte stream**, so negotiation results are effectively useless to it.
3. **win32-input-mode is the only channel on Windows that can express "any physical key + modifiers".** `CSI Vk;Sc;Uc;Kd;Cs;Rc _` carries the virtual key code and modifier state bits natively — this is exactly why nvim works on Windows (the `microsoft` backend of `:help 'keyprotocol'`). To use it, you must **own the input channel yourself**.

---

## 2. Current State and Root Causes (Evidence Preserved)

### 2.1 Input Chain

```
Terminal keypress ─①→ Textual driver ─②→ Textual key name ─③→ yate raw bytes ─④→ keymap binding
```

- ① Windows: `ReadConsoleInputW`, takes only `uChar`; records with `dwControlKeyState!=0 and VK==0` are discarded whole (`textual/drivers/win32.py:242-278`); `stdin` mode is overridden to `ENABLE_VIRTUAL_TERMINAL_INPUT` (`:176-180`), but that setting has no effect on record-based reading.
- ② Control-character naming is hard-coded in `textual/_ansi_sequences.py:23,39,58` (`0x00→ctrl+@`, `0x10→ctrl+p`, `0x1f→ctrl+underscore`); kitty CSI-u goes through `_xterm_parser.py:355-409`, where `/` is renamed by `solidus→slash` (`textual/keys.py:205-212`).
- ③ yate recognizes only a few spellings: `_CTRL_PUNCT = {"[","\\","]","/"}` at `editor_view/keys.py:16`; `keymaps/base.py:105-113` encodes `ctrl+digits` into kitty strings `\x1b[49;5u`, but `textual_key_to_raw("ctrl+1")` returns `None` (dead entries).
- ④ In `app.on_key`, `ctrl+shift+e`/`ctrl+1`/`ctrl+p` are **exact string comparisons** (`yate/app.py:985-999`); in vim mode unmapped keys are swallowed by `_handle_normal` (`keymaps/vim.py:415-416`) and never bubble up.

### 2.2 Per-Key Diagnosis

| Key | Binding location | Textual name when actually delivered | Result |
|---|---|---|---|
| `Ctrl+Q` / `Ctrl+W` | `vsc.py:87/86` (raw `\x11`/`\x17`) | `ctrl+q` / `ctrl+w` → letter branch generates the same byte | ✅ |
| `Ctrl+/` | `vsc.py:99` (raw `\x1f`) | `ctrl+underscore` (legacy) or `ctrl+slash` (kitty) | ❌ necessarily broken (cross-platform) |
| `Ctrl+1` | `vsc.py:102` + `app.py:990` | No encoding on Windows → no event, or `U+0000` → `ctrl+@` → treated as Ctrl+Space triggering completion (`editor.py:189`) | ❌ |
| `Ctrl+P` | `app.py:995` only | Must be exactly `ctrl+p` and bubble up to app; swallowed in vim mode | ⚠️ necessarily broken in vim |

### 2.3 Root Causes

- **R1** Key-name spelling drift (`ctrl+/`) → name-layer mismatch drops the key.
- **R2** App-layer string special cases and the keymap table run on dual tracks with no unified fallback.
- **R3** vim swallows keys, conflicting with the manual's promise (`manual.zh.md:428`).
- **R4** The Windows channel keeps only `uChar`; keys without a legacy encoding are unreachable (**only Plan B can fix this**).
- **R5** WT reserved keys (`ctrl+shift+p/w/a/k/1..9`, per WT `defaults.json`) cannot be overridden by apps; but `ctrl+p`/`ctrl+1`/`ctrl+/` are **not in the reserved list** — their problem is not WT stealing keys.

---

## 3. Target Architecture (After B Lands)

```
Terminal ──┬── legacy bytes ──────────────┐
       └── protocol frame (win32 `_` / kitty `u`) ─┐
                                          ▼
                        yate/keyproto/stream.py   ← framing (reader injectable for testability)
                                          │
                    ┌─────────────────────┴─────────────────────┐
                    ▼                                           ▼
      win32_input.py / kitty.py decoding                    XTermParser(Textual)
                    └──────────────► KeyChord ◄─────────────────┘
                                        │
                             Keymap.lookup(raw, canonical)
                                        │
                                     action
```

| New module | Responsibility |
|---|---|
| `yate/keyproto/model.py` | `KeyChord` (code/mods/event/source/text) + canonical name |
| `yate/keyproto/aliases.py` | Spelling alias normalization (absorbs the original `_CTRL_PUNCT`, becomes the single authority table) |
| `yate/keyproto/legacy.py` | `KeyChord → legacy bytes` (merges the three tables of `editor_view/keys.py`, `keymaps/base.py`, `editor_term/emulator.py`) |
| `yate/keyproto/win32_input.py` | `CSI Vk;Sc;Uc;Kd;Cs;Rc _` codec + VK/Cs tables |
| `yate/keyproto/kitty.py` | CSI-u codec + flags enable/disable sequences + (P8) modifyOtherKeys |
| `yate/keyproto/negotiate.py` | Capability probing, ordering, timeouts, degradation, runtime state |
| `yate/keyproto/stream.py` | Byte-stream framer (protocol frames vs pass-through) |
| `yate/keyproto/driver_windows.py` | `YateWindowsDriver`: replaces input thread + size polling + three-tier recovery |

> **2026-09-28 verification**: the table above is the **target shape**; what actually landed is in verification note 2 at the top — `model.py`→`chords.py`,
> `win32_input.py`+`stream.py`→`frames.py` (`Win32FrameStream`), `kitty.py` and `negotiate.py` not implemented;
> `aliases.py` currently exports only `chord_to_key_name()` (no `CANONICAL_ALIASES` / `CANONICAL_NAMES`),
> `legacy.py` currently exports only `event_to_raw()` / `textual_key_to_raw()` (no `to_legacy_bytes()`).

### 3.1 Input Source Strategy (Revised After Review)

The intuition "use built-in when the terminal's capabilities suffice, take over only when they don't" is the right direction, but **the decision condition and the fallback target must be changed**:

| Tier | Trigger condition | Input source | Notes |
|---|---|---|---|
| `OFF` | `--key-protocol off` / `YATE_KEY_PROTOCOL=off` / stdin is not a console (`GetConsoleMode` fails, e.g. `yate < file`, wrapped in a pipe) | **Textual native `WindowsDriver`** | The true "use built-in" escape hatch; zero deviation |
| `STREAM` | `auto` default + protocol benefit expected: `WT_SESSION` present, or `--key-protocol=win32/kitty` explicitly specified | **We take over the byte stream**: `os.read` + `FrameSplitter` + protocol decoding | The only path that can obtain `Ctrl+1`/`Ctrl+/`/`Ctrl+Shift+X` |
| `RECORD` | Under `auto`, no protocol to be expected (old conhost, unknown terminal, `TERM` without VT), or STREAM fails to parse consecutively at runtime | A **`ReadConsoleInputW` record source** inside our driver (**directly reuses upstream `win32.EventMonitor`, zero replication**) | Avoids the extra risk of "took over but got nothing"; behavior identical to today's event by event |
| `STREAM` internal sub-priority | See Plan B document §3 D3 | **kitty takes precedence over win32-input-mode** (asymmetric risk, see §6.2 R-H1) | Let the "self-healing-capable protocol" carry the default path |

**Why "WT + supports kitty → use Textual built-in" cannot work**:

1. Textual's Windows driver reads Win32 **records** (`textual/drivers/win32.py:242-259`), taking only `uChar` (`:271-278`). Protocol negotiation changes "what the terminal writes to the pty", not "what the driver reads".
2. `Ctrl+1` has no legacy encoding: even if conhost receives `CSI 49;5u` per kitty, all it can hand the reader is `uChar` (`0` or `'1'`) — **modifier information is irreversibly lost** → Textual either produces no event or turns it into `ctrl+@` (triggering completion) or a literal `1` (worse than "no reaction").
3. Whether "frames can arrive as bytes at the reader" **can only be judged after you own the byte stream** (chicken-and-egg). So the decision must happen after owning the channel, using a **self-correcting framer** (frames when framed, pass-through otherwise) instead of prediction; deciding before `App.__init__` means one-shot and uncorrectable.
4. Conversely, **non-Windows already is the shape you envisioned**: Textual's `LinuxDriver` already reads the byte stream and parses CSI-u (`linux_driver.py:285-292` + `_xterm_parser.py:355-409`), so P8 only does name normalization, **no driver takeover**.
5. Your envisioned "take over only when capabilities are insufficient" is fully preserved in this version, with a different criterion: not "does the terminal support kitty" but "**can the current input path hand us VK/modifiers**", and **the minimal usable takeover form is the RECORD source (equivalent to old behavior); upgrade to STREAM only when there is benefit**.

**Existing modules to modify**: `yate/app.py` (`driver_class` injection, `handle_raw_key(raw, name)`), `yate/keymaps/base.py` (name index), `yate/keymaps/vim.py` (bubbling), `yate/editor_view/{keys,editor}.py`, `yate/editor_term/emulator.py` (`key_to_terminal` forwarded to `legacy.py`), `yate/interfaces.py`, `yate/config.py`, `yate/cli.py`, `yate/diagnostics.py`, `yate/crash.py` (recovery hooks).

---

## 4. Phase Overview (Strict Order, No Reordering)

| Phase | Content | Depends on | DoD (definition of done) | Independently shippable |
|---|---|---|---|---|
| **P0** | Probes and fact fixation (`tools/probe_keys.py`, real-hardware frame capture, DECRQM/`CSI ? u` behavior verification) | — | Capture report + `tests/fixtures/win32_input_frames.py` | No (tooling) |
| **P1** | `KeyChord` model + alias table + `legacy_bytes` (pure functions) | P0 | Table-driven unit tests all green (including all real spellings) | No |
| **P2** | Name layer wired into dispatch (= original Plan A): keymap name index, app migration, vim bubbling, integrated terminal alignment | P1 | `Ctrl+/` restored on all platforms, `Ctrl+P` restored under vim, pyright/pytest all green | ✅ **v0.3.0-alpha (bugfix release)** |
| **P3** | win32/kitty frame codecs (pure functions, not wired) | P0 | Table-driven unit tests against P0 fixtures all green | No |
| **P4a** | `YateWindowsDriver` skeleton + **RECORD record source** (reuse upstream `win32.EventMonitor`, first establish a "equivalent to today" regression baseline) | P2 | **Event-by-event equivalence** with the native driver | No |
| **P4b** | **STREAM byte-stream source** + size polling + three-tier recovery | P4a,P3 | Pass-through path without protocol equivalent to RECORD | No |
| **P5** | Source strategy (`OFF/STREAM/RECORD`) decision + negotiation state machine + runtime fallback + `--key-protocol` | P4b | Three unit-test groups (decision table / state transitions / fallback); source confirmed on real WT hardware | No |
| **P6** | Event synthesis wired into keymap (closed loop) | P5 | `Ctrl+1`/`Ctrl+/`/`Ctrl+Shift+letter` usable on real WT hardware; no duplicate triggers | ✅ **v0.3.0-beta (real Windows fix)** |
| **P7** | Observability and featureization (`:keys`, `[keyboard]` diag, `--reset-terminal`, extended API docs) | P6 | Troubleshooting closed loop; docs updated | ✅ |
| **P8** | Cross-platform alignment (Linux through the same KeyChord; optional xterm modifyOtherKeys backend) | P6 | Linux regression zero change + name normalization fully covered | ✅ |
| **P9** | Release wrap-up (manual, CHANGELOG, migration & rollback guide) | P8 | Release checklist passed | ✅ **v0.3.0** |

**Dependency iron rule**: `P1→P2` must precede `P3→P4`; `P3` must precede `P4`; **sending `\x1b[?9001h` before P3 is complete is forbidden** (you will receive unparseable frames, turning user keystrokes into garbage); see the sibling document §12 "Ordering Taboo List" for details.

---

## 5. Interactions with Existing Mechanisms (Must Be Changed in Sync)

| Interaction point | Location | Handling |
|---|---|---|
| Integrated terminal panel keyboard | `editor_view/terminal.py:189-208` | `key_to_terminal` becomes a forwarder to `keyproto.legacy` (when the panel is focused, protocol frame→chord→legacy bytes; semantics unchanged) |
| `ctrl+@` / `ctrl+grave` dual semantics | `terminal.py:33-45`, `editor.py:184-193`, `app.py:957-964` | **Keep unchanged** (editor=completion, panel=terminal toggle); P2 adds a regression test to lock it |
| vim `ctrl+w` chord | `app.py:918-951`, `editor.py:224-230` | Handled before keymap dispatch, unaffected by the protocol layer |
| `handle_raw_key` signature | `interfaces.py:156` | Extended to `handle_raw_key(raw, name: Optional[str] = None)` |
| pilot/headless tests | `textual/app.py:3334-3350` | Headless driver unaffected; existing test semantics unchanged |
| Linux path | `textual/drivers/linux_driver.py` | **No driver change**; only P8 reuses KeyChord normalization |

---

## 6. Risks and Fallbacks

### 6.1 Five Principles for Reducing Risk (More Effective than "Adding Another Layer of Insurance")

1. **Elimination beats self-healing**: designs that make a risk **not occur** take priority over "recover after it occurs". Key fact: the kitty protocol's push/pop is **forcefully isolated by the terminal into separate stacks for the main/alternate screens** (per spec; Textual also observes "push on entering the alternate screen, pop before leaving", `windows_driver.py:95→99`, `:129→132`), so a crash-leaked pop **does not pollute the parent shell**; whereas win32-input-mode (`CSI ? 9001 h`) is a **session-private mode with no stack** — parent shell and yate share the same pty session, so a leaked `l` leaves the shell receiving `CSI ... _` garbage.
2. **Isolate lifecycle and scope**: dangerous state may exist only in the "shortest window + smallest environment". Example: the `RECORD`/`OFF` tiers send zero protocol sequences; the event source is switched only after negotiation is confirmed.
3. **Recovery mechanisms must be orthogonal**: multiple layers of insurance must not rest on the same assumption — `atexit` depends on normal shutdown, the exception hook depends on Python exceptions, `SetConsoleCtrlHandler` depends on console events, the residue marker depends on disk, `--reset-terminal` depends on user action. **Coverage of different failure surfaces is what matters**.
4. **Reuse beats replication**: if an upstream public API can be referenced, do not replicate code — **replicated surface = drift surface**.
5. **Observable is manageable**: turn "degradation/dedup/parse failure" into counters and state (`:keys`, `--diag`), and turn "unknown silent key loss" into "a known, reportable phenomenon".

### 6.2 Risk Register (Strengthened After Review)

| ID | Risk | Probability | Impact | Mitigation (strengthened items in bold) |
|---|---|---|---|---|
| **R-H1** | Terminal protocol state not restored (parent shell receives `CSI ... _` garbage) | Medium | **High** | ①**Eliminate**: default **kitty first** (stacked + alternate-screen isolation); win32-input-mode demoted to **controlled enablement** (Plan B document §3 D3); ②Isolate: `RECORD`/`OFF` tiers send no protocol sequences; ③Orthogonal self-healing: normal `stop` → `finally` → `atexit`/`crash._excepthook` pre-restore (`crash.py:85-102`) → **`SetConsoleCtrlHandler` (Ctrl+C / Ctrl+Break / window close)**; ④**Cross-process self-heal: on startup write a "protocol residue marker", delete on normal exit; on next startup, if the marker is found → send `\x1b[?9001l\x1b[<u` first, then continue** (covers SIGKILL/power loss); ⑤`yate --reset-terminal`; ⑥disable sequences **written directly to fd (`os.write(1, …)`)**, bypassing a possibly-dead WriterThread; ⑦after recovery, **read back and verify** `GetConsoleMode`, warn on failure |
| R-H2 | Custom driver breaks mouse/size/focus | Medium | High | **The `RECORD` tier directly reuses upstream `win32.EventMonitor` (zero replication)**; the `STREAM` tier is injected item by item per an **capability-parity checklist** (Key/Mouse*/Resize/Focus/Paste); size **prefers reusing Textual's in-band resize** (`CSI ? 2048` + `\x1b[48;…t`), polling only as fallback; no takeover without benefit |
| R-H3 | Protocol frames and legacy bytes both delivered → duplicate triggers | Medium | Medium | Batch adjudication + **5ms time-window dedup** + **`dup suppressed` counter** (>0 means terminal anomaly; written to `:keys`/logs, reportable) |
| R-H4 | Textual upstream drift | Medium | High | ①**Maximize reuse of upstream public APIs** (override only where necessary); ②`_UPSTREAM_ASSUMPTIONS` structural assertions → on failure **automatically OFF (no takeover)** instead of crashing; ③**contract tests** (fixed INPUT_RECORD ↔ event sequence snapshots; upstream upgrade triggers an alarm); ④**CI adds a "latest textual" job**; ⑤`pyproject.toml` tightens `textual>=8.0,<9` |
| R-H5 | Crash / native crash prevents cleanup | Low | Medium | R-H1's ④⑤⑥ ("next-startup self-heal" specifically handles SIGKILL) + `signal.SIGBREAK` |
| R-H6 | Keystroke-path performance | Low | Low | First fast-forward with `str.find("\x1b")`; only input containing ESC enters the state machine; per-key budget < 50µs; `:keys` exposes the last N parse latencies |
| **R-H7** (new) | Integrated terminal panel semantics drift (nvim inside the panel itself sends `\x1b[?9001h` to our PTY) | Medium | Medium | The panel path explicitly does only "frame → chord → legacy bytes"; the simulator only records `?9001h` without implementing it, written into known limitations; add a panel-chain consistency test |
| **R-H8** (new) | Key loss during the startup handover between two input sources | Low | Medium | **Start the new source thread first, then stop the old thread**; batches already consumed during the handover window are handed over directly, no bytes lost |
| **R-H9** (new) | Environment misjudgment (SSH→Windows, WSL, VS Code integrated terminal) | Medium | Low | `SourcePolicy` defaults to conservative (no `WT_SESSION` → `RECORD`/`OFF`); these environments cannot get win32-input-mode anyway, so nothing gets worse |
| **R-H10** (new) | User forces `--key-protocol=win32` but the terminal doesn't support it | Low | Low | If the terminal doesn't support it, legacy bytes are still sent → keys work normally (just without the extra keys); only "frames received but parse fails" degrades (consecutive-failure counter; forced mode only warns) |

**Fallback switches (three layers)**: env var `YATE_KEY_PROTOCOL=off` → CLI `--key-protocol off` → yaterc `key_protocol = "off"`; ultimate fallback `TEXTUAL_DRIVER=textual.drivers.windows_driver:WindowsDriver` (back to the native driver).

---

## 7. Overall Acceptance

1. **After P2**: `Ctrl+/` works in any terminal; `Ctrl+P`/`Ctrl+1` work in vim mode (consistent with the manual).
2. **After P6**: under Windows Terminal, `Ctrl+1`, `Ctrl+/`, `Ctrl+Shift+letter`, `Ctrl+Enter`, etc. — **every combination the terminal is willing to deliver to the pty** — are all reachable; no more "misreported as `ctrl+@` triggering completion".
3. **Recovery-specific**: after the four scenarios of normal exit / uncaught exception / force kill / local native crash, the terminal has no protocol residue.
4. **Performance**: no visible regression in end-to-end keystroke latency; no polling hotspots while idle (size polling merged with input waiting).
5. **Gates**: `.venv\Scripts\python.exe -m pyright` 0 errors; `$env:PYTHONDONTWRITEBYTECODE='1'; .venv\Scripts\python.exe -m pytest tests -q` all green.
6. **Not promised**: WT's own reserved keys (`ctrl+shift+p/w/a/k/1..9`) — that is Plan C's domain (WT `settings.json`), out of scope for this plan.

---

## 8. Explicitly Out of Scope

- Plan C: the unbound / sendInput helper for WT `settings.json` (future `terminal-keys-install-plan.md`).
- The yaterc `[keys]` custom binding system (possible optional sub-item of P7, to be spun off separately).
- Integrated terminal emulator (`yate/editor_term`) support for win32-input-mode (the case where nvim inside the panel enables the protocol itself).
- macOS `modifyOtherKeys` backend (optional for P8; does not block release).

---

## 9. Key Evidence Quick Reference

> **2026-09-28 verification**: this table is a historical evidence snapshot from 2026-09-19 (line numbers reflect the layout at that time). Among them,
> `editor_view/keys.py` has moved to `keyproto/legacy.py`, and app-layer anchors like `yate/app.py:985-999` became invalid with the layered
> refactor — see verification notes 1 / 6 at the top; the yate-side current-state rows in the table (e.g., "yate only recognizes `ctrl+/`") have been rewritten by the SP1 fix.

| Fact | Location |
|---|---|
| Textual only pushes kitty, never queries or parses (Linux `\x1b[>25u`) | `textual/drivers/linux_driver.py:29-34,285-292,388-390` |
| The non-Windows driver **already** reads the byte stream and parses CSI-u (so no takeover is needed there) | `linux_driver.py:285-292` + `_xterm_parser.py:355-429` |
| Windows only pushes, with no `DISABLE_KITTY_KEY` check | `textual/drivers/windows_driver.py:99,129` |
| Only 2026/2048 are real negotiation (DECRQM `$p` + DECRPM `$y`) | `linux_driver.py:315-324`, `_xterm_parser.py:23-25,311-331` |
| Windows input takes only `uChar`, discards VK/modifiers | `textual/drivers/win32.py:242-278` |
| Control-character naming table | `textual/_ansi_sequences.py:23,39,58` |
| `solidus→slash` renaming | `textual/keys.py:205-212` |
| App checks bindings before calling `on_key`; Textual has a built-in ctrl+p binding | `textual/app.py:4341-4343`, `:441,874-889` |
| yate only recognizes `ctrl+/`; `ctrl+digits` are dead entries | `editor_view/keys.py:16,72-79`, `keymaps/base.py:105-113` |
| App-layer string special cases | `yate/app.py:985-999` |
| vim key swallowing | `yate/keymaps/vim.py:170,415-416` |
| Integrated terminal key table lacks `/` | `yate/editor_term/emulator.py:139-148` |
| WT default binding list (`ctrl+p`/`ctrl+1`/`ctrl+/` unbound) | WT `defaults.json` |
| WT supports the kitty keyboard protocol since 1.25 preview | devblogs: Windows Terminal Preview 1.25 Release (2026-03-05) |
| nvim negotiates kitty/xterm/microsoft(win32-input-mode) via `'keyprotocol'` | Neovim `:help tui-input`, `:help 'keyprotocol'` |

> For step-by-step implementation details, interface signatures, table contents, sequence ordering, tests, and effort estimates, see **`win-keybinding-protocol-plan.md`**.
