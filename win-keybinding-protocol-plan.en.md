# Plan B Detailed Implementation Plan: Windows Keyboard Input Channel Refactoring + Keyboard Protocol Layer

> **Implementation status**: 🟡 Partially implemented — 2026-10-05 full cross-check: `keyproto/` has landed 5 modules; `kitty.py`, `negotiate.py`, `--key-protocol`, `tools/probe_keys.py` have not landed.

> ⚠️ This plan is **only partially landed**; for the uncompleted parts see the main text. Before referencing any artifact, please confirm its existence first.

> This plan is a **refactoring + new feature**: it adds the `yate/keyproto/` sub-package, a self-built Windows input source, a configurable keyboard protocol layer, and a troubleshooting panel.

> **Execution order is not adjustable**: see §4 step-by-step checklist and §12 ordering-forbidden list.

> **⚠️ 2026-09-26 calibration after the layered refactoring** (calibration pass; the full-text anchors are based on this):

>

> The layered refactoring (`issues/refine-arch`; L0–L4 boundaries see `.trae/rules/architecture-boundaries.md`) has changed the key-event chain layout.

> The old anchors referenced in this plan's main text — `yate/interfaces.py` (**deleted**), `yate/app.py:985-999`, etc. — are all remapped per the table below;

> if line numbers in the text conflict with the latest code, the comments/symbol names take precedence (line numbers drift, structure does not).

>

> | Old anchor (obsolete) | Post-refactoring location | Description |
>
> |---|---|---|
>
> | `yate/interfaces.py:156` (`handle_raw_key` signature) | `yate/editor.py:634` (`Editor.handle_raw_key(raw)`) | The interfaces layer was abolished per R2; signature extensions are done on `Editor` |
>
> | `yate/app.py:985-999` (app.on_key string special cases) | `yate/editor.py:618-626` | **P2.4 was incidentally completed by the refactoring**: `ctrl+shift+e`/`ctrl+1`/`ctrl+p` became `event.key` branches in `Editor.handle_key` |
>
> | `yate/app.py:739-744` / `:1002-1007` | `yate/editor.py:554` (`Editor.handle_key`) / `yate/app.py:150-154` (`YateApp.on_key` only forwards) | Dispatch hub moved down from App to L3 Editor; **`event.key` is natively available** (most of P2.3 is now moot) |
>
> | `yate/app.py:918-951` (ctrl+w chord) | `yate/editor.py:603` (`try_window_prefix`) | Location changed, semantics unchanged |
>
> | `yate/app.py:957-964` (ctrl+@ dual semantics) | `yate/editor.py:574-577` | Same as above |
>
> | `yate/app.py:158` (driver_class injection point) | `yate/app.py:31` (`YateApp` class attribute, to be added) | Currently no driver_class override; to be added when P4a.3 lands |
>
> | `yate/editor_view/keys.py:16` (`_CTRL_PUNCT`) | `yate/keyproto/legacy.py:23` (**2026-09-28 cross-check**: `editor_view/keys.py` was deleted, the module as a whole was moved into `keyproto/legacy.py`) | Migrated package |
>
> | `yate/editor_view/keys.py:49-86` (mapping rules) | `yate/keyproto/legacy.py:87` (`textual_key_to_raw`; `event_to_raw` at `:52`) | Migrated package |
>
> | `yate/keymaps/vim.py:170,415-416` (key-swallowing points) | `yate/keymaps/vim.py:185` (insert tail) / `:427-431` (normal tail `# swallow unmapped normal keys`) | P2.5 target |
>
> | `yate/editor_term/emulator.py:139-148` / `:156-161` | `yate/editor_term/emulator.py:143-144` / `:157-162` | `ctrl+/` is still missing (`^`/`_`/`?` are present), P2.6 target |
>
> | `yate/config.py` (`_KNOWN_OPTIONS:48-51`) | `yate/config.py:50` | P5.5 landing point |
>
> | `yate/diagnostics.py` (sections) | module-level `sections` table | P7.2 landing point |
>
> | `yate/services/extensions.py:242-266` | `yate/services/extensions.py:277` (`bind_key`) | P7.4 landing point |
>
> | `editor_view/terminal.py:189-208` / `:33-45` | `yate/editor_view/terminal.py:211` (TOGGLE_KEYS handling) / `:49` (TOGGLE_KEYS definition) | Integrated terminal interaction |
>
> | `crash.py:85-102` | `yate/logs/` package's crash service (where it belongs after the tracing system refactoring) | P4b.5 integration point |
>

> **P2 status reassessment**: P2.4 ✅ (refactoring complete, now do regression guarding); P2.3 mostly ✅ (`Editor.handle_key` natively holds `event.key`, only the "pass name into keymap lookup" step remains). P2.1 / P2.2 / P2.5 / P2.6 / P2.7 / P2.8 not done.

> **P2 refinement and early-implementation document**: `wt-keybinding-fix-plan.md` (quick-fix subset: ctrl+/ mapping fix + guard + documentation), landed first as the first deliverable slice of P2.

>

> **Architecture compliance** (new constraint, must be followed during implementation): `yate/keyproto/` is positioned as an **L0 leaf package** (does not import the upper yate layers; `driver_windows.py` only depends on the third-party Textual); `keymaps/base.py` (L1), ~~`editor_view/keys.py` (L2)~~, **(2026-09-28 cross-check: this module was deleted, its content merged into

`yate/keyproto/legacy.py`, the dependency direction referred to here is now `keyproto → keymaps.base`, still compliant)**, `editor_term/emulator.py` (L0) → all downward dependencies into keyproto, compliant; do not add `Protocol` (R2) / `TYPE_CHECKING` (R6) / `Any`; `KeyChord` uses PEP 695 / 3.12 dataclass style; pyright strict zero diagnostics; **2026-09-28 cross-check**:

`tests/test_architecture.py` actually has **20 cases** (this text originally said 13; `python -m pytest tests/test_architecture.py --collect-only`

→ `tests/test_architecture.py: 20`); events synthesized by the driver enter the existing dispatch path and must not bypass the R10 single-dispatch convention of `EditorView.on_key`.

> **🧭 2026-09-28 implementation-status cross-check** (actual progress of this plan's P0–P9, based on the code and the execution-status table in `keybinding-fix-wt-plans/keybinding-fix-wt-steps-plan-g.md`):

>

> | Plan item | Current status (measured) |
>
> |---|---|
>
> | P1 `KeyChord` + aliases + old-table migration | ✅ landed as `keyproto/{chords,aliases,legacy}.py` (PB1 `5cd97d1`); **no `model.py`** (`KeyChord` is at `chords.py:52`) |
>
> | P3 win32 frame encode/decode | ✅ landed as `keyproto/frames.py` (PB6; `Win32InputFrame` / `Win32FrameStream` / `frame_to_key_name` / `frame_to_char`). **`win32_input.py` was not made into a standalone file** |
>
> | P3 kitty frame (`kitty.py`) | ❌ **not landed** (file does not exist); the driver only reuses Textual's `\x1b[>1u` push at `driver_windows.py:269` |
>
> | P4a/P4b driver | ✅ `keyproto/driver_windows.py` (`YateWindowsDriver` L242, `ChordEventMonitor` L102, `record_key_override` L77); `?9001h/l` at L276 / L290; **size polling and the "three-tier recovery + residual self-heal" do not appear in the code** |
>
> | P5 negotiation state machine (`negotiate.py`) | ❌ **not landed** (file does not exist); `key_protocol` actually only takes `auto` / `legacy` (`config.py:64,71,152`), no `win32` / `kitty` / `off` |
>
> | P5.5 `--key-protocol` / `--reset-terminal` CLI | ❌ **not landed** (`cli.py` has no these two args) |
>
> | P7.1 `:keys` panel / P7.2 `[keyboard]` diag | ❌ **not landed** (`commands.py` has no `keys` command; the `sections` table at `diagnostics.py:68-81` has no `keyboard`) — PB4 registered as "deferred" |
>
> | P0 `tools/probe_keys.py` / `tests/fixtures/win32_input_frames.py` | ❌ not committed (both paths measured as non-existent); probe artifacts remain at `keybinding-fix-wt-plans/win32im_probe.py`, `pb6_real_input_harness.py` |
>
> | P9.4 `.trae/issues/issues.md:171` | ⚠️ the `.trae/issues/` directory no longer exists (review documents as a whole moved to `.trae/reviews/`) |
>
> | Test file naming | actually **`tests/test_keyproto.py`** (single file, covering chord / aliases / frames / legacy), not the `test_keyproto_model.py` / `_frames` / `_negotiate` / `_driver` / `_source` / `_recovery` listed in §7 |
>
> | Status of "quick-fix subset" | `wt-keybinding-fix-plan.md` is the separately-landed quick-fix slice; main progress tracked in `keybinding-fix-wt-plans/` |

---

## 0. Goals / Non-Goals

**Goals**

1. On Windows, let every key combination that the terminal is willing to deliver to the pty reach yate completely: `Ctrl+1..9`, `Ctrl+/`, `Ctrl+;`, `Ctrl+Shift+letter`, `Ctrl+Enter`, `Ctrl+Backspace`, etc.

2. Merge the three parallel "key-name → bytes" tables into a **single authoritative model**, structurally eliminating R1/R2 type "spelling-drift-drops-key" bugs.

3. Make the input layer a **configurable feature**: `--key-protocol auto|win32|kitty|off`, `:keys` troubleshooting panel, `--diag [keyboard]`, `--reset-terminal` rescue.

4. Terminal state **must** be restorable (including exception paths), without polluting the user environment.

5. **Minimize the takeover surface**: first establish a "equivalent-to-today" `RECORD` recording source inside the driver as the baseline; only upgrade to `STREAM` when the **protocol benefit can be confirmed** (protocol frames actually appear in the byte stream); in environments with no benefit, do not take over the byte stream.

**Non-goals (not promised by this plan)**

- WT's own reserved keys (`ctrl+shift+p/w/a/k/1..9`) — cannot be overridden by the application layer.

- Support for subprocesses inside the integrated terminal panel (nvim, etc.) to negotiate protocols themselves.

- macOS `modifyOtherKeys` backend (P8 optional).

- yaterc `[keys]` custom binding system (separate project).

---

## 1. Overall Design and Data Flow

```

stdin(VT byte stream, Windows: ENABLE_VIRTUAL_TERMINAL_INPUT)

      │  os.read + WaitForMultipleObjects

      ▼

FrameSplitter.feed(data) ──► (frames: list[KeyChord], passthrough: str)

      │                              │

      │                              └─► XTermParser.feed → Key/Mouse/Resize/Paste/Focus

      ▼

KeyChord(name="ctrl+1", source="win32")

      │  events.Key(canonical_name, text)

      ▼

App.process_message → focused widget → keymap(lookup(raw, name)) → action

```

**Modules and public API** (expected shape after P1/P3 complete)

| Module | Key interfaces |
|---|---|
| `model.py` | `KeyChord(code, mods, event="press", source="legacy", text="")`, `.name` (canonical), `.legacy_bytes()`, `KeyChord.from_textual(name) / from_win32(...) / from_kitty(...)` |
| `aliases.py` | `normalize(name) -> str`, `CANONICAL_ALIASES`, `CANONICAL_NAMES` (for rendering/documentation) |
| `legacy.py` | `to_legacy_bytes(chord) -> str \| None` (replaces the shared kernel of `keys.textual_key_to_raw` and `emulator.key_to_terminal`) |
| `win32_input.py` | `decode_win32_frame(params) -> KeyChord \| None`, `WIN32_INPUT_ENABLE/DISABLE` |
| `kitty.py` | `decode_kitty_frame(params) -> KeyChord \| None`, `kitty_push(flags)`, `kitty_pop()`, `kitty_query()` |
| `stream.py` | `FrameSplitter.feed(data) -> tuple[list[KeyChord], str]` (stateful, injectable) |
| `negotiate.py` | `KeyProtocolNegotiator.negotiate() -> KeyProtocolState`, `state.backend/flags/last_frames` |
| `driver_windows.py` | `YateWindowsDriver(WindowsDriver)` (`reader_factory` injectable) |

---

## 2. Core Data Structures and Tables

### 2.1 `KeyChord` (canonical model)

```python

# yate/keyproto/model.py

KeyEventType = Literal["press", "repeat", "release"]



@dataclass(frozen=True)

class KeyChord:

    code: str                        # "a" | "1" | "/" | "enter" | "f5" | "grave_accent"

    mods: frozenset[str] = frozenset()      # {"ctrl","alt","shift","super"}

    event: KeyEventType = "press"

    source: str = "legacy"           # legacy | kitty | win32 | xterm

    text: str = ""                   # associated text (kitty flag 16 / win32 Uc)



    @property

    def name(self) -> str:  # canonical: sorted mods + code, fixed form, for display/binding

    @property

    def key_name(self) -> str:  # Textual-compatible name (for events.Key)

    def legacy_bytes(self) -> str | None:

```

**Canonicalization rules** (P1 single source of truth, written into docstring and tests):

1. `code` always uses the "atomic name": letters `a-z` lowercase, digits `0-9`, punctuation uses the symbol itself (`/ ; [ ] \ - = , . ' \` `), function keys`f1..f24`, special keys`enter/tab/escape/backspace/delete/insert/home/end/pageup/pagedown/space`, numpad`numpad_*`.

2. `mods` keeps only the set `{alt, ctrl, shift, super}`, sorted and concatenated.

3. **shift is kept only on keys that "do not produce a different character"** (`ctrl+shift+k` is kept; `shift+1` normalizes to text `!` rather than `shift+1`, aligned with Textual's "drop shift when text is present" behavior).

4. Aliases (`underscore`/`slash`/`left_square_bracket`/`right_square_bracket`/`reverse_solidus`/`circumflex_accent`/`grave_accent`) are uniformly collapsed to the symbol form; `ctrl+_`/`ctrl+/`/`ctrl+underscore`/`ctrl+slash` → **the same chord `ctrl+/`**.

### 2.2 win32-input-mode frame syntax and mapping table

Frame format (WT/ConPTY, received after enabling `CSI ? 9001 h`):

```

CSI Vk ; Sc ; Uc ; Kd ; Cs ; Rc _

```

`Vk`=virtual key code, `Sc`=scan code, `Uc`=Unicode character code point (0 if none), `Kd`=1 pressed/0 released, `Cs`=control key state (HIGH WORD of dwControlKeyState), `Rc`=repeat count.

```python

# Cs bits (only modifier keys matter; ENHANCED 0x0100 ignored)

CTRL_STATE = {0x0001: "alt", 0x0002: "alt", 0x0004: "ctrl", 0x0008: "ctrl", 0x0010: "shift"}



VK_CODES = {

    0x08: "backspace", 0x09: "tab", 0x0D: "enter", 0x1B: "escape", 0x20: "space",

    0x21: "pageup", 0x22: "pagedown", 0x23: "end", 0x24: "home",

    0x25: "left", 0x26: "up", 0x27: "right", 0x28: "down",

    0x2D: "insert", 0x2E: "delete",

    **{0x30 + d: str(d) for d in range(10)},          # 0..9

    **{0x41 + i: chr(0x61 + i) for i in range(26)},   # a..z

    0x70: "f1", 0x71: "f2", 0x72: "f3", 0x73: "f4", 0x74: "f5", 0x75: "f6",

    0x76: "f7", 0x77: "f8", 0x78: "f9", 0x79: "f10", 0x7A: "f11", 0x7B: "f12",

    0xBA: ";", 0xBB: "=", 0xBC: ",", 0xBD: "-", 0xBE: ".", 0xBF: "/",

    0xC0: "grave_accent", 0xDB: "[", 0xDC: "\\", 0xDD: "]", 0xDE: "'",

    0x60: "numpad_0", 0x61: "numpad_1", 0x62: "numpad_2", 0x63: "numpad_3",

    0x64: "numpad_4", 0x65: "numpad_5", 0x66: "numpad_6", 0x67: "numpad_7",

    0x68: "numpad_8", 0x69: "numpad_9", 0x6A: "numpad_multiply",

    0x6B: "numpad_add", 0x6D: "numpad_subtract", 0x6E: "numpad_decimal",

    0x6F: "numpad_divide",

}

```

**Synthesis rules (strictly in order)**:

1. `Kd == 0` → `release`: **discard** (unless key-release is supported in the future; `Rc` is not in this case).

2. `Rc > 1` → treat as repeat: **collapse into a single press** (avoid screen-flooding on long press; can be allowed via a yaterc switch).

3. `Uc` is printable, and `mods ⊆ {shift}`, and `Vk` is not a function key → directly `KeyChord(code=chr(Uc))` (text path).

4. Otherwise look up `VK_CODES[Vk]`; if not found → return `None` (**keep the original frame in the log**, do not guess).

5. `Cs` contains ctrl/alt while `Vk` is 0 → log and discard (aligned with Textual `win32.py:273-277` semantics, but we **log** instead of staying silent).

> ⚠️ The table content must be **corrected with real-device frame captures in P0**: the filling of `Uc`, the specific bits of `Cs`, the boundary of `Vk=0`, and the `Vk/Uc` combination of `Ctrl+1` are based on measurement; this table is a "hypothesis to be verified".

### 2.3 kitty frame syntax and sequences

```

decode: CSI <code>[:<shifted>[:<base>]] ; <mods>[:<event>] ; <text-as-codepoints> u

encode/control: push `CSI > <flags> u`   pop `CSI < u`    query `CSI ? u` → reply `CSI ? <flags> u`

flags: 1=disambiguation 2=event types 4=alternate key 8=report all keys 16=associated text

yate choice: `1|8|16 = 25` (consistent with Textual Linux); conservative mode `1`

```

- `mods-1` bit decomposition order `shift(1) alt(2) ctrl(4) super(8) hyper(16) meta(32)` (see `model.py` constants, avoid hand-writing in various places).

- When `text` is present, drop shift (consistent with Textual `_xterm_parser.py:391-395`, preventing `shift+1` from becoming `shift+1` instead of `!`).

### 2.4 Aliases and legacy bytes (single authoritative table, absorbing the original Plan A)

```python

# yate/keyproto/aliases.py

CANONICAL_ALIASES = {

    # multiple spellings of the same chord → canonical

    "ctrl+underscore": "ctrl+/", "ctrl+slash": "ctrl+/", "ctrl+_": "ctrl+/", "ctrl+/": "ctrl+/",

    "ctrl+left_square_bracket": "ctrl+[", "ctrl+[": "ctrl+[",

    "ctrl+reverse_solidus": "ctrl+\\", "ctrl+backslash": "ctrl+\\",

    "ctrl+right_square_bracket": "ctrl+]", "ctrl+]": "ctrl+]",

    "ctrl+circumflex_accent": "ctrl+^", "ctrl+^": "ctrl+^",

    "ctrl+`": "ctrl+grave_accent", "ctrl+grave": "ctrl+grave_accent",

    "ctrl+@": "ctrl+space",           # note: keep the widget-side dual semantics, see master plan §5

}

```

`keyproto.legacy` rules (replacing the original `editor_view/keys.py:49-86`, which was moved to `keyproto/legacy.py`):

- ctrl + `a-z` → `chr(ord-96)`; ctrl + `[ \ ] ^ _ ? /` → C0; ctrl + space → `\x00`;

- **ctrl + digit → `\x1b[<ord>;5u`** (consistent with `keymaps/base.py:110-113`, keeping the binding table self-consistent);

- ctrl + shift + letter → C0 (following the current state of `emulator.py:156-161`);

- alt + single char → `\x1b` + ch; alt + named key → `\x1b` + named sequence;

- beyond the expressiveness → `None` (**and log it**, this is the key to "observable key drops").

---

## 3. Key Design Decisions (including rejected approaches)

| # | Decision | Rationale | Rejected approach |
|---|---|---|---|
| D1 | **Split frames ourselves**; protocol frames are consumed first by `FrameSplitter`, the rest passed through to `XTermParser` | Textual's parser does not recognize win32 `_` frames, and will replay them as unknown sequences char-by-char after 100ms (`_xterm_parser.py:176-198,233-244`), producing stray keys | Directly `feed(all bytes)`, expecting Textual to parse |
| D2 | **canonical name + alias normalization**, do not assume names per platform | Measured the same key has different names under Linux (flags=25, full CSI-u) vs Windows (flags=1, Win32 recording); upstream renames also drift | Continue maintaining multiple "Textual name → bytes" mappings |
| D3 | **Protocol priority ordered by "residual risk": kitty first, win32-input-mode enabled under control** | kitty is a **stacked** protocol, and the spec requires the main/alt screen to each hold an independent keyboard stack → a missed pop only affects the alt screen, **the parent shell is naturally immune**; win32-input-mode is a **session-level private mode, no stack, no isolation**, a missed `l` pollutes the parent shell sharing the same pty session. win32 has more info (VK+Cs), but one risk tier higher | ① "win32 unconditionally first" (putting the highest-residual-risk protocol on the default path); ② enabling both at once (duplicate events / uncertain priority) |
| D4 | **Copy and adapt** the parent's `start/stop_application_mode`, with "upstream implementation assumption assertions" attached | The parent creates `win32.EventMonitor` directly in startup (`windows_driver.py:103-106`), cannot replace just one link; Textual has no upper-bound constraint, easy to drift | Monkeypatch the parent's EventMonitor (more fragile) |
| D5 | Size changes compensated with **`GetConsoleScreenBufferInfo` polling** | The byte-stream path cannot get `WINDOW_BUFFER_SIZE_EVENT`; polling merged with input waiting, no hotspot when idle | Rely on Textual's resize logic (no source) |
| D6 | **Three-tier recovery + rescue command** | Protocol residue pollutes the user shell, the most serious failure mode | Only recover on the normal path |
| D7 | **Only take over input**, output/rendering/mouse/paste all reuse Textual | Minimize and make reversible the refactoring surface | Self-built complete driver |
| D8 | **Source tiers** (`OFF`/`STREAM`/`RECORD`), judgment inside the driver, with runtime fallback | Taking over itself has a cost (size polling, upstream coupling, recovery risk); taking over with no protocol benefit is pure liability; and "whether there is benefit" **can only be confirmed after owning the byte stream** (chicken-and-egg) | ① choose driver class once before `App.__init__` via `WT_SESSION`+kitty detection; ② unconditionally take over; ③ issue protocol sequences under the RECORD source |
| D9 | **Reuse over copy**: the `RECORD` tier directly uses the upstream `win32.EventMonitor`; the subclass only does `super().start_application_mode()` + take over on demand | Replication surface = drift surface; the value of `RECORD` is "exactly identical to today", rewriting it ourselves creates differences | Copy the parent's entire `start/stop_application_mode` (first-version approach) |

**D3 expanded: Windows protocol priority (by residual risk, low to high)**

| Priority | Enable condition | backend | Residual risk and rationale |
|---|---|---|---|
| 1 | kitty query (`CSI ? u`) gets a reply (WT ≥ 1.25, kitty/WezTerm, etc.) | `kitty` (flags=25) | **Low**: alt-screen keyboard-stack isolation; even if pop is missed, switching back to the main screen grants immunity |
| 2 | `--key-protocol=win32` explicitly specified; **or** kitty unavailable AND DECRQM confirms `?9001` usable AND P4b.5/P4b.6 recovery infrastructure is in place AND P0.6 measured conclusion allows | `win32_input` | **Medium**: no stack, no isolation, must rely on "marker self-heal + Ctrl handler" as fallback |
| 3 | None of the above holds | `legacy` (`RECORD` tier) | **None** |

---

## 4. Strict Implementation Order (Phase 0–9, step-by-step checklist)

> **Rule**: each step is numbered `Px.y`; **the next Phase must not begin until the DoD of the previous Phase is fully checked off**. Parallel execution within a Phase is allowed; cross-Phase inversion is forbidden (see §12).

### Phase 0 — Probe and fact solidification (prerequisite, zero intrusion)

- [ ] **P0.1** Add `tools/probe_keys.py`: default mode loops `ReadConsoleInputW`, prints each `(VK, Sc, Uc(hex), Kd, Cs(hex), Rc)`, plus "what Textual would name it" (reuse `textual._ansi_sequences.ANSI_SEQUENCES_KEYS`).

- [ ] **P0.2** `probe_keys.py --vt` mode: set `ENABLE_VIRTUAL_TERMINAL_INPUT`, send `\x1b[?9001h`, `os.read` raw bytes and hexdump (verify "what is actually received after enabling").

- [ ] **P0.3** Capture four key groups (`Ctrl+P` / `Ctrl+1` / `Ctrl+/` / `Ctrl+Q`) across four environments: WT 1.24, WT 1.25 preview, conhost(cmd), WezTerm.

- [ ] **P0.4** Verify two probing assumptions: ① whether `CSI ? 9001 $p` (DECRQM) gets a reply `CSI ? 9001 ; 1 $y` from WT; ② whether `CSI ? u` (kitty flags query) gets a reply. The conclusion determines P5's probing strategy.

- [ ] **P0.5** Solidify the measured frames into `tests/fixtures/win32_input_frames.py` (`FRAMES: list[tuple[bytes, list[str]]]`), and write the environment/version in the file header.

- [ ] **P0.6** **Residue and recovery measurement** (determines the real severity of R-H1 and the D3 default priority): in WT send `\x1b[?9001h` then `taskkill /F` the process, observe whether the parent shell (pwsh/bash) starts receiving `CSI … _` garbage; control group: the consequence of kitty's `\x1b[>25u` missing-pop then exiting the alt screen.

- [ ] **P0.7** Verify whether `SetConsoleCtrlHandler` can complete a small `os.write` under Ctrl+C / window close (CTRL_CLOSE_EVENT) (window close only has about a 5s window).

- **DoD**: capture report + **residue/recovery measurement conclusion** (append to §13 of this file) + fixture committed.

- **Forbidden**: this phase must not modify yate's runtime behavior.

### Phase 1 — `KeyChord` model (pure functions, no IO)

- [ ] **P1.1** Create `yate/keyproto/{__init__,model,aliases,legacy}.py`; implement `KeyChord`, `normalize()`, `to_legacy_bytes()`.

- [ ] **P1.2** Move `editor_view/keys.py`'s tables into `aliases.py`/`legacy.py` (**keep old functions as thin wrappers**, unchanged signatures, internal forwarding) → allow P2 to change in small steps.

- [ ] **P1.3** Table-driven unit test: `ctrl+underscore`/`ctrl+slash`/`ctrl+/`/`ctrl+_` → `ctrl+/`; `ctrl+1` → canonical `ctrl+1` and legacy is `\x1b[49;5u`; `shift+1` → text `!`; `ctrl+shift+k` → `ctrl+shift+k`; unknown key → `None` (and log is assertable).

- **DoD**: new tests all green; `pyright` 0 errors; **zero change to runtime behavior** (old functions are still the sole caller).

### Phase 2 — Name-layer integration into dispatch (original Plan A landing; **independently releasable bugfix**)

> 2026-09-26 calibration: P2.4 was already completed by the layered refactoring (special cases migrated to `Editor.handle_key`), this Phase uses its post-calibration anchors;

> the quick-fix subset (the ctrl+/ part of P2.6 + guard tests) was refined by `wt-keybinding-fix-plan.md` into the first slice.

> The original P2.2/P2.3 dependency on interfaces.py no longer exists — name-layer integration changes to **only extend `Editor` (L3) and keymap (L1)**,

> `YateApp` (L4) stays pure forwarding (R1/R7 compliant).

- [ ] **P2.1** `yate/keymaps/base.py`: `Keymap` adds a canonical-name index (using `keyproto.aliases`' canonical + aliases); `lookup(key, name=None)`, `handle_key(ctx, key, name=None)`, `add_binding` sync registration.

- [ ] **P2.2** (originally interfaces.py:156 signature extension, file deleted) `yate/editor.py:634` extends signature `handle_raw_key(raw, name: str | None = None)`; call site `yate/editor.py:629-632` passes `event.key`.

- [x] **P2.3 (moot, only one step remains, closed by P2.2)**: `Editor.handle_key` (`yate/editor.py:554`) natively holds `event.key` after refactoring; `YateApp.on_key` (`yate/app.py:150-154`) needs no change.

- [x] **P2.4 (✅ completed by refactoring, `9fa5ac8`)** `ctrl+shift+e`/`ctrl+1`/`ctrl+p` are now `event.key` branches at `yate/editor.py:618-626` + formal bindings in `vsc.py`/`vim.py`; **remaining work is only regression guarding** (see `wt-keybinding-fix-plan.md` SP2): vim-mode key swallowing no longer affects these three keys (branch precedes keymap dispatch).

- [ ] **P2.5** `yate/keymaps/vim.py:427-431` (normal tail) and `:185` (insert tail): unmapped **non-printable** keys return `False` to bubble up; add vim regression cases (note R10: after bubbling, `Editor.handle_key`'s `return False` → `YateApp.on_key` does not `stop`, single bubble path, no second dispatch).

- [ ] **P2.6** `yate/editor_term/emulator.py:143-144` ctrl mapping adds `/` (`0x1F`), `key_to_terminal` merges with `keyproto.legacy` sharing the kernel (forwarded after P1.2 lands). (**2026-09-28 cross-check**: `legacy.py` now only exports

   `event_to_raw()` / `textual_key_to_raw()`, **no** `to_legacy_bytes()`.)

- [ ] **P2.7** Unit test: real-spelling-driven dispatch test (**not going through `pilot.press`'s name synthesis**, feed real bytes via XTermParser → Editor.handle_key); `ctrl+@`/`ctrl+grave` dual-semantics regression test (`yate/editor.py:574-577`).

- [ ] **P2.8** Manual (`yate/resources/manual.zh.md` keybinding section) and CHANGELOG update.

- **DoD**: `Ctrl+/` works in WT/conhost/WezTerm/kitty entirely; `Ctrl+P`/`Ctrl+1` work under vim; pytest+pyright all green.

- **Release point**: `v0.3.0-alpha` (pure bugfix, no protocol layer; lowest risk).

### Phase 3 — Protocol frame encode/decode (pure functions, not wired yet)

- [ ] **P3.1** `win32_input.py`: `decode_win32_frame()` + §2.2's `VK_CODES`/`CTRL_STATE`; unrecognized → `None` + log.

- [ ] **P3.2** `stream.py`: `FrameSplitter` (state machine: ground state / `ESC` / `CSI` / parameter buffer; terminator `_`→win32, `u`→kitty; parameters not matching syntax → **return the whole segment for passthrough**; buffer cap aligned with Textual's `_MAX_SEQUENCE_SEARCH_THRESHOLD=32`, to prevent byte swallowing).

- [ ] **P3.3** `kitty.py`: `decode_kitty_frame()` + `kitty_push/pop/query`.

- [ ] **P3.4** Unit test: use P0 fixture to assert canonical name per frame; splitter "frame/passthrough" split test (including half-frame across read boundary).

- **DoD**: pure-function tests all green; **no sequence has been sent yet** (terminal behavior still identical to P2).

### Phase 4a — `YateWindowsDriver` skeleton + RECORD recording source (first build the "equivalent-to-today" baseline)

- [ ] **P4a.1** `driver_windows.py`: `YateWindowsDriver(WindowsDriver)`, **inherit rather than copy wholesale** (`super().start_application_mode()` completes output/mode/upstream-input-source init, then take over per source decision); add `_UPSTREAM_ASSUMPTIONS` structural assertions (whether the parent still has `_event_thread`/`_writer_thread`/`_enable_mouse_support`), failure → **auto OFF (no takeover)** rather than crash.

- [ ] **P4a.2** `RECORD` tier: **directly reuse the upstream `win32.EventMonitor`, zero replication** (RECORD's semantics is "exactly identical to today"). ⚠️ When stopping the upstream thread **do not use `disable_input()`** — it would also turn off mouse support (`windows_driver.py:108-120`); only do `exit_event.set(); _event_thread.join(); exit_event.clear()`.

- [ ] **P4a.3** `yate/app.py:158` inject `driver_class`; when `--key-protocol off`, do not inject (use the native driver).

- [ ] **P4a.4** Contract test: `FakeRecordReader` feeds fixed INPUT_RECORD → assert the event sequence is **event-by-event equivalent** to the native driver (this snapshot also serves as an "upstream drift alarm").

- **DoD**: default behavior is **event-by-event identical** to today (no improvement in this phase); pytest all green.

- **Skip forbidden**: P4a is the reference baseline for all subsequent changes.

### Phase 4b — STREAM byte-stream source (the real takeover)

- [ ] **P4b.1** Input thread: `wait_for_handles([stdin], 100)` + `os.read(fd, 1024)`; `reader_factory` injectable (test uses `FakeReader`).

- [ ] **P4b.2** Byte stream → `FrameSplitter` → (this phase only passthrough) `XTermParser`; `process_message` unchanged.

- [ ] **P4b.3** Size change: **prefer reusing Textual's in-band resize** (just pass `\x1b[48;…t` through to `XTermParser`, premised on `CSI ? 2048` probing success), `GetConsoleScreenBufferInfo` polling only as fallback.

- [ ] **P4b.4** **Handover order**: first start the new source thread → then stop the upstream recording thread (eliminate R-H8's key-loss window).

- [ ] **P4b.5** Recovery infrastructure (corresponds to master plan §6.2 R-H1):

  - `restore_terminal_best_effort()` idempotent; closing sequence **writes directly to fd** (`os.write(1, b"\x1b[?9001l\x1b[<u")`), **not relying on WriterThread**;

  - hook into the **five orthogonal entry points** of §5.3 (`stop` / `finally` / `atexit` / excepthook / **`SetConsoleCtrlHandler`**);

  - after recovery, **read back and verify** `GetConsoleMode`, on failure write log + suggest `--reset-terminal`.

- [ ] **P4b.6** **Cross-process self-heal**: on successful negotiation write `~/.yate/data/terminal-state.json` (pid, sent sequences, original console mode value, timestamp); delete on normal exit; **on startup if residue is found → first send a conservative recovery sequence then continue** (covers SIGKILL/native crash).

- [ ] **P4b.7** Equivalence test: feed "legacy bytes of a protocol-less terminal" to the STREAM source, assert **same result** as the RECORD source (proves the splitter does not swallow bytes).

- **DoD**: STREAM's passthrough path is semantically equivalent to the RECORD baseline; `--key-protocol off` escape hatch usable; after the five exit paths (normal/uncaught/Ctrl+C/window close/force kill) the terminal is clean.

### Phase 5 — Source policy + negotiation state machine + runtime fallback

- [ ] **P5.1** `SourcePolicy.decide(...)` (see §3 D8): input = CLI/yaterc/env `key_protocol`, whether `GetConsoleMode(stdin)` succeeds, environment-capability table (`WT_SESSION`, `ConEmuANSI`, `TERM_PROGRAM`, `WEZTERM_*`, `KITTY_WINDOW_ID`, `VTE_VERSION`, `LC_TERMINAL`); output = `OFF | STREAM | RECORD`.

  - **Judgment location**: inside the driver's `start_application_mode`, **not** choosing driver class before `App.__init__`.

- [ ] **P5.2** Protocol negotiation (STREAM only): `KeyProtocolState(source, backend, flags, detected, last_frames)`; probing strategy per P0.4 conclusion, one of two:

  - DECRQM available: send `CSI ? 9001 $p`, wait for `CSI ? 9001 ; 1 $y` → confirm;

  - otherwise: **harmless-enable + observe** (`CSI ? 9001 h`, if a `_` frame appears within 300ms confirm, while keeping the legacy path).

- [ ] **P5.3** Strict enable/disable order implementation (§5 table); **the RECORD tier must not send any protocol sequence**.

- [ ] **P5.4** Runtime fallback: STREAM N consecutive frames fail to parse, or no frame and no valid byte within 300ms → `_switch_source(RECORD)` (stop thread → restore console mode → start recording thread), reason written to state and log. **When the user explicitly forces (`--key-protocol=win32/kitty`), do not auto-downgrade, only warn**.

- [ ] **P5.5** `cli.py` adds `--key-protocol {auto,win32,kitty,off}`, `--reset-terminal`; `config.py` (`_KNOWN_OPTIONS:48-51`, `YateConfig:77-110`, validation zone) adds `key_protocol`.

- [ ] **P5.6** Three unit-test groups: ① source-judgment table (incl. stdin not a console → `OFF`/`RECORD`); ② state transitions (confirm win32 / timeout downgrade / kitty reply / no reply / off / forced mode no downgrade); ③ fallback switch drops no keys, leaves no residue.

- [ ] **P5.7** Real-device verify four tiers: WT 1.25 (expect `STREAM+win32`), WT 1.24 (expect `STREAM+kitty(unconfirmed)` or `RECORD`), conhost (expect `RECORD`/`OFF`), `yate < file` (expect `OFF`, native driver).

- **DoD**: the four `--key-protocol off|win32|kitty|auto` behaviors are predictable and observable; `--reset-terminal` can recover the terminal from a "protocol residue" state.

### Phase 6 — Event synthesis closed loop (the real fix)

- [ ] **P6.1** `FrameSplitter` frame → `KeyChord` → `events.Key(chord.key_name, chord.text)` → `process_message`.

- [ ] **P6.2** Batch-level dedup: if a protocol frame is in the same `read`, the same-named legacy bytes in that batch no longer go through `XTermParser` (prevent double-trigger).

- [ ] **P6.3** `ctrl+@`/`ctrl+grave` dual semantics equivalence under the protocol path (win32's `Vk=0xC0 + ctrl` → `ctrl+grave_accent`; `Vk=0x20 + ctrl` → `ctrl+space`) regression.

- [ ] **P6.4** Integrated terminal panel: when panel focused, chord → `legacy.to_legacy_bytes` → PTY (`terminal.py:189-208`); `shift+pageup/pagedown` behavior unchanged.

- [ ] **P6.5** Real-device acceptance matrix (§7 table).

- **DoD**: WT `Ctrl+1`, `Ctrl+/`, `Ctrl+;`, `Ctrl+Shift+letter` all usable and semantically correct; no duplicate triggers; both vim/vsc keymaps pass.

- **Release point**: `v0.3.0-beta` (Windows real fix).

### Phase 7 — Observability and feature-ization

- [ ] **P7.1** `:keys` overlay: current backend/flags, latest N entries `(raw frame → canonical → matched binding)`; when `YATE_DEBUG_KEYS=1` also write `~/.yate/data/keys.log`.

- [ ] **P7.2** `diagnostics.py` (`sections:84-97`, `_section_terminal:193-207`) adds a `[keyboard]` section.

- [ ] **P7.3** `--reset-terminal` refinement (send `\x1b[?9001l\x1b[<u\x1b[?1049l\x1b[?25h`, no need to start App).

- [ ] **P7.4** Extension API docs: `api.bind_key` accepts canonical name (`services/extensions.py:242-266`).

- **DoD**: users can self-diagnose "what a certain key actually became".

### Phase 8 — Cross-platform alignment (can run parallel to P7, but must be after P6)

- [ ] **P8.1** Linux/macOS: do not change the driver, only integrate `KeyChord` normalization into dispatch (Textual's kitty push already present, `linux_driver.py:285-292`).

- [ ] **P8.2** Regression: Linux behavior zero change (incl. tmux scenario: should naturally downgrade when `extended-keys` missing).

- [ ] **P8.3** (optional) `xterm modifyOtherKeys` backend (macOS Terminal / iTerm2), does not block release.

### Phase 9 — Release cleanup

- [ ] **P9.1** Manual adds a "Windows Terminal keys and protocols" section (incl. WT reserved-key list, `--key-protocol`, `--reset-terminal`, "what to do when the terminal is messed up").

- [ ] **P9.2** `python -m tools.changelog` to generate a bilingual CHANGELOG.

- [ ] **P9.3** Version and migration notes: default `auto`, fallback path, known unsupported list.

- [ ] **P9.4** Update `.trae/issues/issues.md:171` and master-plan status.

---

## 5. Terminal Sequence Ordering Spec (strict)

### 5.1 Enable (`start_application_mode`, strictly in this order)

| # | Action | Note |
|---|---|---|
| 1 | Record `get_console_mode(stdin)` / `(stdout)` | For recovery comparison |
| 2 | stdout `|= ENABLE_VIRTUAL_TERMINAL_PROCESSING` | Consistent with Textual (`win32.py:176-178`) |
| 3 | stdin `= ENABLE_VIRTUAL_TERMINAL_INPUT` | STREAM required; under RECORD keep consistent with current Textual (`win32.py:179`) |
| 4 | Start WriterThread | All writes go through it afterward |
| 5 | `\x1b[?1049h` (alt screen) | **Must precede protocol push** |
| 6 | `\x1b[?25l`, `\x1b[?1004h`, mouse `1000/1003/1015/1006h`, `\x1b[?2004h` | Reuse parent |
| 7 | **Start input thread** | Must precede step 8, otherwise probe replies are lost |
| 8 | **Source decision** (`OFF`/`STREAM`/`RECORD`) → only under STREAM do protocol negotiation and enable (win32 → kitty → legacy downgrade) | §6 state machine; RECORD tier stops here, sends no protocol sequence |
| 9 | First render | Triggered by App's normal flow |

### 5.2 Disable (`stop_application_mode`, strict reverse order)

| # | Action | Note |
|---|---|---|
| 1 | `\x1b[?2004l` (disable paste) | Avoid subsequent bytes being treated as paste |
| 2 | Stop input thread and join | Ensure no frame is still being processed |
| 3 | Protocol close: win32 → `\x1b[?9001l`; kitty → `\x1b[<u` | **Must be before leaving alt screen** (kitty stack semantics); **write directly to fd (`os.write(1, …)`) and flush immediately, bypassing the possibly-stopped WriterThread** |
| 4 | Mouse `1000/1003/1015/1006l` | |
| 5 | `\x1b[?1004l` | |
| 6 | `\x1b[?1049l` + `\x1b[?25h` | |
| 7 | flush | |
| 8 | Restore stdin/stdout console mode (original value) | Corresponding to steps 1-3; after restore **read back and verify** `GetConsoleMode`, on failure warn and suggest `--reset-terminal` |
| 9 | atexit second-level fallback (idempotent) | See 5.3 |

### 5.3 Exception paths (must be orthogonal: do not depend on the same assumption)

| Scenario | Handling | Mechanism relied on |
|---|---|---|
| Python uncaught exception | `yate/crash.py:85-102`'s excepthook calls `restore_terminal_best_effort()` **before** writing the log | Python exception hook |
| `finally` (App.run exit) | Same as 5.2 (idempotent, repeated calls safe) | Control flow |
| Normal exit | 5.2 + `atexit` second-level fallback (idempotent) | `atexit` |
| Ctrl+C / Ctrl+Break / window close / logoff / shutdown | **`SetConsoleCtrlHandler`** callback writes the close sequence directly (returns FALSE, letting the default chain continue) | Windows console events |
| Process force-killed / native crash (SIGKILL equivalent) | Cannot clean up on the spot → **residue marker + self-heal on next startup** + `yate --reset-terminal` | Disk state + user action |
| Recovery half-failed | try/except per step, ensure subsequent steps continue; failure written to log | Defensive recovery |

---

## 6. Negotiation State Machine

The state is **two-dimensional**: `source ∈ {OFF, RECORD, STREAM}` × `backend ∈ {legacy, win32_input, kitty}`.

**Source decision (before all protocol actions)**

| Condition | source | Note |
|---|---|---|
| `--key-protocol off` / env `YATE_KEY_PROTOCOL=off` | `OFF` | Do not inject custom driver, use Textual native driver |
| `GetConsoleMode(stdin)` fails (input redirected/piped) | `OFF` | Cannot do byte stream, fall back to native |
| `auto` + `WT_SESSION` present | `STREAM` | Per D3 priority: try **kitty** first, then consider controlled win32 enable |
| User explicit `--key-protocol=win32` / `=kitty` | `STREAM` | Skip probing, use directly; only warn, no auto-downgrade |
| `auto` + no capability signal (old conhost / unknown terminal) | `RECORD` | Equivalent to today's behavior, no benefitless takeover |

**Negotiation and fallback (STREAM only)**

| source | Event | Action | Next state |
|---|---|---|---|
| STREAM/legacy | Startup | **Try kitty first (D3 priority 1)**: send `CSI ? u` + push `CSI > 25u` | Probing(kitty) |
| Probing(kitty) | Receive `CSI ? <flags> u` | Record flags | STREAM/kitty |
| Probing(kitty) | 150ms no reply | Keep push (harmless) but mark `detected=False`; **only try win32 if P0.6 measurement allows and recovery infra is in place** | STREAM/kitty(unconfirmed) or Probing(win32) |
| Probing(win32) | Send `CSI ? 9001 $p` receive `CSI ? 9001 ; 1 $y`, or receive first `_` frame | Mark confirmed | STREAM/win32_input |
| Probing(win32) | 300ms timeout and no frame | `CSI ? 9001 l` rollback | RECORD/legacy |
| STREAM/* | `--key-protocol=win32/kitty` explicit force | Skip probing, use directly | Corresponding backend |
| STREAM/* | Receive unparseable `_` frame | Count + log; N consecutive → `_switch_source(RECORD)` | RECORD/legacy |
| STREAM/* | Runtime 300ms no valid byte and no frame | `_switch_source(RECORD)` (except user forced mode, only warn) | RECORD/legacy |
| RECORD/* | User runs `:set key_protocol=win32` (if implemented) | Rebuild thread and upgrade to STREAM | STREAM/* |

> **Fallback safety**: `_switch_source` must "stop thread → restore console mode → start the other source thread", dropping no keys during (use a short-lived buffer); the protocol-close sequence must be sent after stopping the thread and before leaving the alt screen (§5.2).

Timeout values are centralized in `negotiate.py` (`PROBE_TIMEOUT = 0.15`, `WIN32_OBSERVE_TIMEOUT = 0.3`), for easy test injection.

---

## 7. Test Plan

| Layer | Content | Location |
|---|---|---|
| Unit | `KeyChord`/alias/legacy-byte table-driven; win32/kitty frame decode; `FrameSplitter` boundaries (half-frame, illegal params, double ESC) | `tests/test_keyproto_model.py`, `test_keyproto_frames.py` |
| Unit | Negotiation state machine (inject fake response and fake clock) | `tests/test_keyproto_negotiate.py` |
| Injected integration | `FakeRecordReader` (RECORD baseline) and `FakeReader` (STREAM) → `YateWindowsDriver` → assert Key event and binding hit | `tests/test_keyproto_driver.py` |
| Equivalence | ① RECORD source vs Textual native driver **event-by-event equivalent**; ② STREAM source fed legacy bytes vs RECORD source **same result**; ③ stdin not a console / no protocol → no takeover | Same as above |
| Source switch | `STREAM→RECORD→STREAM` round-trip: no key drop, no protocol residue, correct state and log; user forced mode no auto-downgrade | `tests/test_keyproto_source.py` |
| Recovery (orthogonal) | After the five exit paths (normal / uncaught / Ctrl+C / window close / force kill) the terminal is clean; **residue marker triggers self-heal on next startup** | `tests/test_keyproto_recovery.py` + manual |
| Contract/drift | Upstream INPUT_RECORD ↔ event-sequence snapshot; CI adds "latest textual" job, drift alarms immediately | Same as injected integration |
| Dedup | 5ms time-window dedup + `dup suppressed` counter (normally 0; anomaly path injectable for verification) | `tests/test_keyproto_driver.py` |
| pilot | **Only covers the name layer** (synthesize Textual names); comment explicitly states "cannot test the terminal byte layer" | `tests/test_app_textual.py` |
| Regression | `ctrl+@`/`ctrl+grave` dual semantics, vim bubbling, integrated terminal keys, `ctrl+w` chord | Existing test files |
| Manual matrix | WT 1.24 / WT 1.25 preview / conhost / PowerShell / cmd / WezTerm / (Linux) kitty + tmux | `§7.1` |
| Crash matrix | Normal exit / `raise` / `taskkill /F` / faulthandler native crash → check terminal state and `--reset-terminal` | Manual |

### 7.1 Manual acceptance matrix

| Environment | Expected backend | `Ctrl+1` | `Ctrl+/` | `Ctrl+;` | `Ctrl+Shift+K` |
|---|---|---|---|---|---|
| WT 1.25 preview | win32 | ✅ | ✅ | ✅ | ❌ (WT reserved) |
| WT 1.24 | kitty(unconfirmed) or legacy | ⚠️ depends on kitty taking effect | ✅ | ⚠️ | ❌ |
| conhost / cmd | legacy | ❌ (platform ceiling, `--diag` states clearly) | ✅ | ❌ | ✅ |
| WezTerm | kitty | ✅ | ✅ | ✅ | ✅ |
| Linux kitty / tmux | kitty / legacy | ✅ / depends on tmux | ✅ | ✅ | ✅ |

---

## 8. Compatibility and Upstream Drift

- `pyproject.toml:13` currently is `textual>=8.0` (no upper bound). This plan introduces a dependency on Textual's internal implementation (`WindowsDriver.start_application_mode` structure, `win32.enable_application_mode`, `XTermParser.feed`, `events.Key`), suggesting **tightening to `textual>=8.0,<9` alongside P4**, and writing "upstream implementation assumption" comments + runtime assertions at the top of `driver_windows.py`.

- Assertion failure / `ImportError` → auto-downgrade to native `WindowsDriver` + show a one-time hint in the message bar (does not block startup).

- If Textual itself supports win32-input-mode in the future, P4/P5 can be retired as a whole — leave a `# retire-when: textual supports win32-input-mode` marker in the code.

---

## 9. Effort Estimate and Milestones

| Phase | Person-days | Main uncertainty | Release point |
|---|---|---|---|
| P0 | 1 | Capture environment; residue/recovery measurement (P0.6/P0.7) | — |
| P1 | 1 | Alias boundaries (shift/text rules) | — |
| P2 | 1.5 | `ctrl+@` dual-semantics regression | **v0.3.0-alpha** |
| P3 | 1.5 | `_MAX_SEQUENCE_SEARCH_THRESHOLD` alignment, half-frame | — |
| P4a | 1.5 | Upstream assertion, contract snapshot | — |
| P4b | 2.5 | Recovery infra (Ctrl handler + residue self-heal), handover order, size | — |
| P5 | 2 | Source-judgment table, protocol priority (depends on P0.4/P0.6 conclusion), runtime fallback | — |
| P6 | 2 | ConPTY round-trip loss, double trigger | **v0.3.0-beta** |
| P7 | 1 | — | ✅ |
| P8 | 1 | tmux downgrade | ✅ |
| P9 | 0.5 | — | **v0.3.0** |
| **Total** | **≈16 person-days** | +3 vs first version: RECORD baseline (P4a), source policy/fallback (P5), recovery infra and measurement (P4b.5/6 + P0.6/7) | 2 intermediate release points |

---

## 10. Risk Register (protocol-layer perspective; severity definitions see master plan §6.2)

### 10.1 Risk-reduction means classification (landing points in this plan)

| Means | Manifestation in this plan |
|---|---|
| **Eliminate** | kitty first (alt-screen stack isolation); `RECORD`/`OFF` tiers send no protocol sequence; no benefit no takeover |
| **Isolate** | Source tiers + runtime fallback; switch event source only after confirmed; panel path only does legacy translation |
| **Self-heal (must be orthogonal)** | `stop` / `finally` / `atexit` / `SetConsoleCtrlHandler` / **residue-marker cross-process self-heal** / `--reset-terminal` |
| **Reuse** | `RECORD` tier directly uses upstream `EventMonitor`; output/mouse/paste all reuse Textual |
| **Observable** | `:keys`, `[keyboard]` diag, `dup suppressed` and "parse failure" counters |

### 10.2 Register

| ID | Risk | Trigger signal | Immediate action | Stronger means newly added this version |
|---|---|---|---|---|
| R-H1 | Terminal state not restored | User reports "keys in shell become `CSI … _`" | `yate --reset-terminal`; check §5.2/§5.3 | kitty first (eliminate); **residue marker + next-startup self-heal** (covers SIGKILL); **Ctrl handler** (covers window close) |
| R-H2 | Self-built driver drops events | Mouse/size/paste anomaly | `--key-protocol off` back to native for diagnosis | `RECORD` tier **reuses upstream (zero replication)**; STREAM tier accepted per capability parity checklist |
| R-H3 | Double trigger | One key, two actions | Check P6.2 batch judgment | **5ms time-window dedup + `dup suppressed` counter** (silent → observable) |
| R-H4 | Upstream drift | Assertion failure / import exception | Auto OFF + tighten version upper bound | **Contract snapshot + CI "latest textual" job** (discover early instead of waiting for user reports) |
| R-H5 | Frame format differs from assumption | P0 fixture inconsistent with §2.2 table | **Update table per measurement, do not reverse-edit the fixture** | P0.6/P0.7 bring "residue and recovery" into the fact list |
| R-H7 | Panel semantic drift | nvim/child-program keys anomaly in panel | Record and disable protocol forwarding | Panel only does legacy translation; emulator `?9001h` only records, not implemented |
| R-H8 | Handover key loss | Keys fail at startup instant | Check P4b.4 order | **Start new source first, then stop old source** |
| R-H9 | Environment misjudgment | SSH→Windows / WSL / VS Code terminal anomaly | `--key-protocol off` | Conservative default (no `WT_SESSION` → `RECORD`/`OFF`) |
| R-H10 | Forced mode but terminal unsupported | Extra keys unavailable (legacy still works) | No action needed | Consecutive parse-failure counter; forced mode only warns |

> Trigger signals and counters are uniformly exposed via `:keys` / `YATE_DEBUG_KEYS` / `--diag [keyboard]`, ensuring "downgrade" is always visible.

---

## 11. Ordering-Forbidden List (must obey)

1. **Forbidden** to enter P4 before P1/P2 complete: the protocol layer will decode frames into canonical names, but the name layer has no index → no one can recognize the keys obtained (equals wasted effort).

2. **Forbidden** to send `\x1b[?9001h` before P3 completes: you will receive unparseable frames, user keystrokes become garbage (the only operation that could be "worse than now").

3. **Forbidden** to treat `CTRL_STATE`/`VK_CODES` assumptions as facts: P0 capture is the sole authority; table-vs-measurement conflict resolved by measurement.

4. **Forbidden** to change the relative order of sequences in §5 (especially `kitty pop` must be before leaving the alt screen; input thread must precede the probe sequence).

5. **Forbidden** to delete the legacy path before P6: any phase must retain the "protocol unavailable → traditional bytes" downgrade path.

6. **Forbidden** to replace the input thread without a regression baseline (P4a.4's event-by-event equivalence test); **P4a must precede P4b**.

7. **Forbidden** to place "source decision" before `App.__init__` (one-shot, uncorrectable); it must be decided by the driver inside `start_application_mode`, and support `STREAM→RECORD` runtime fallback.

8. **Forbidden** to send any protocol sequence in the `RECORD` tier (incl. probe sequences): no benefit and introduces "residue" risk.

9. **Forbidden** to let "does the terminal support kitty" be the sole criterion: the criterion is "**can VK/modifier keys be delivered to us**", not the terminal's capability list.

10. **Forbidden** to put win32-input-mode at default priority 1: it is a **stackless, alt-screen-unisolated session-level mode**; the recovery infrastructure (P4b.5/P4b.6) must land first and P0.6 measurement must allow it before it can be (D3).

11. **Forbidden** to use `disable_input()` to stop the upstream input source — it would also turn off mouse support (`windows_driver.py:108-120`).

12. **Forbidden** to let multi-tier recovery depend on the same assumption: any newly added terminal-state change must be registered into at least **two different** mechanisms in §5.3.

13. **Forbidden** to let protocol residue degrade into "only restarting the terminal works": must simultaneously have the three paths "recover on the spot + self-heal on next startup + manual rescue".

---

## 12. Appendix: skeleton pseudocode

```python

# yate/keyproto/driver_windows.py

class YateWindowsDriver(WindowsDriver):

    # Upstream assumptions (textual 8.x): see _UPSTREAM_ASSUMPTIONS check.

    def __init__(self, app, *, reader_factory=None, **kw):

        super().__init__(app, **kw)

        self._reader_factory = reader_factory or _console_byte_reader

        self._splitter = FrameSplitter()

        self._protocol: KeyProtocolNegotiator | None = None



    def start_application_mode(self) -> None:      # order of 5.1

        ...

        self._input_thread.start()                 # 7

        self._source = SourcePolicy.decide(self._options)   # 8a: OFF / STREAM / RECORD

        if self._source is Source.STREAM:

            self._protocol = KeyProtocolNegotiator(self.write, self.flush)

            self._protocol.negotiate()                      # 8b



    def stop_application_mode(self) -> None:       # order of 5.2 (idempotent)

        ...



    def _input_loop(self) -> None:

        parser = XTermParser(debug=constants.DEBUG)

        while not self.exit_event.is_set():

            data = self._reader_factory(0.1)

            if not data:

                continue

            frames, passthrough = self._splitter.feed(data)

            for chord in frames:

                self.process_message(events.Key(chord.key_name, chord.text))

            if passthrough:

                for event in parser.feed(passthrough):

                    self.process_message(event)

            self._poll_size()          # D5: size polling merged with input waiting

```

```python

# yate/keyproto/stream.py (frame splitter essentials)

class FrameSplitter:

    _LIMIT = 32                       # aligned with Textual's search threshold

    def feed(self, data: str) -> tuple[list[KeyChord], str]:

        """Return (protocol frames, passthrough string to hand to XTermParser).



        Rule: only when started by ESC '[' and ended by '_' or 'u' with parameters matching syntax is it a protocol frame;

        illegal parameters or buffer overflow → return the whole segment for passthrough (rather swallow bytes, let it take the legacy path).

        """

```
