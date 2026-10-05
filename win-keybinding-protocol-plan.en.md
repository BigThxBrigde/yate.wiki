# Plan B Detailed Implementation Plan: Windows Keyboard Input Channel Refactoring + Keyboard Protocol Layer


> **Implementation status**: 🟡 Partially implemented — Full verification on 2026-10-05: `keyproto/` has 5 modules landed; `kitty.py`, `negotiate.py`, `--key-protocol`, `tools/probe_keys.py` are not yet landed.

> ⚠️ This plan is **only partially landed**; for uncompleted parts see the main body. Before referencing any artifact, please confirm it exists.

> This plan is a **refactoring + new feature**: it adds the `yate/keyproto/` subpackage, a self-built Windows input source, a configurable keyboard protocol layer, and a troubleshooting panel.

> **Execution order is fixed**: see the step-by-step checklist in §4 and the order-taboo list in §12.


> **⚠️ 2026-09-26 calibration after the layering refactor** (calibration pass; the anchors throughout this document are based on this):

>

> The layering refactor (`issues/refine-arch`; L0–L4 boundaries are in `.trae/rules/architecture-boundaries.md`) has changed the layout of the key-event chain.

> All old anchors referenced in this plan's main body — `yate/interfaces.py` (**deleted**), `yate/app.py:985-999`, etc. — must be converted per the table below;

> if line numbers in the text conflict with the latest code, the comments/symbol names take precedence (line numbers drift, structure does not).

>

> | Old anchor (invalid) | Post-refactor location | Notes |
> |---|---|---|
> | `yate/interfaces.py:156` (`handle_raw_key` signature) | `yate/editor.py:634` (`Editor.handle_raw_key(raw)`) | The interfaces layer was abolished per R2; signature extensions are done on `Editor` |
> | `yate/app.py:985-999` (app.on_key string special cases) | `yate/editor.py:618-626` | **P2.4 was completed incidentally by the refactor**: `ctrl+shift+e`/`ctrl+1`/`ctrl+p` became event.key branches of `Editor.handle_key` |
> | `yate/app.py:739-744` / `:1002-1007` | `yate/editor.py:554` (`Editor.handle_key`) / `yate/app.py:150-154` (`YateApp.on_key` only forwards) | The dispatch hub moved down from App to L3 Editor; **event.key is natively available** (most of P2.3 is now moot) |
> | `yate/app.py:918-951` (ctrl+w chord) | `yate/editor.py:603` (`try_window_prefix`) | Location changed, semantics unchanged |
> | `yate/app.py:957-964` (ctrl+@ dual semantics) | `yate/editor.py:574-577` | Same as above |
> | `yate/app.py:158` (driver_class injection point) | `yate/app.py:31` (`YateApp` class attribute, to be added) | Currently no driver_class override; to be added when P4a.3 lands |
> | `yate/editor_view/keys.py:16` (`_CTRL_PUNCT`) | `yate/keyproto/legacy.py:23` (**verified 2026-09-28**: `editor_view/keys.py` deleted, module moved entirely into `keyproto/legacy.py`) | Migrated package |
> | `yate/editor_view/keys.py:49-86` (mapping rules) | `yate/keyproto/legacy.py:87` (`textual_key_to_raw`; `event_to_raw` at `:52`) | Migrated package |
> | `yate/keymaps/vim.py:170,415-416` (key-swallowing points) | `yate/keymaps/vim.py:185` (insert tail) / `:427-431` (normal tail `# swallow unmapped normal keys`) | P2.5 target |
> | `yate/editor_term/emulator.py:139-148` / `:156-161` | `yate/editor_term/emulator.py:143-144` / `:157-162` | `ctrl+/` still missing (`^`/`_`/`?` present), P2.6 target |
> | `yate/config.py` (`_KNOWN_OPTIONS:48-51`) | `yate/config.py:50` | P5.5 landing point |
> | `yate/diagnostics.py` (sections) | module-level `sections` table | P7.2 landing point |
> | `yate/services/extensions.py:242-266` | `yate/services/extensions.py:277` (`bind_key`) | P7.4 landing point |
> | `editor_view/terminal.py:189-208` / `:33-45` | `yate/editor_view/terminal.py:211` (TOGGLE_KEYS handling) / `:49` (TOGGLE_KEYS definition) | Integrated terminal interaction |
> | `crash.py:85-102` | `yate/logs/` package's crash service (belongs here after the tracing-system refactor) | P4b.5 integration point |
>

> **P2 status re-assessment**: P2.4 ✅ (completed by refactor; now do regression guarding); P2.3 mostly ✅ (`Editor.handle_key` natively holds event.key; only the step "passing the name into the keymap lookup" remains). P2.1 / P2.2 / P2.5 / P2.6 / P2.7 / P2.8 not done.
> **P2 refinement and ahead-of-time implementation doc**: `wt-keybinding-fix-plan.md` (a quick-fix subset: ctrl+/ mapping fix + guard + documentation), landed ahead of time as the first deliverable slice of P2.

>
> **Architecture compliance** (newly added constraints, must be followed during implementation): `yate/keyproto/` is positioned as an **L0 leaf package** (does not import the upper yate layers; `driver_windows.py` depends only on the third-party Textual); `keymaps/base.py` (L1), ~~`editor_view/keys.py` (L2)~~, **(verified 2026-09-28: this module is deleted, content merged into

`yate/keyproto/legacy.py`; the dependency direction referred to here is now `keyproto → keymaps.base`, still compliant)**, `editor_term/emulator.py` (L0) → keyproto are all downward dependencies, compliant; do not add `Protocol` (R2) / `TYPE_CHECKING` (R6) / `Any`; `KeyChord` uses the PEP 695 / 3.12 dataclass style; pyright strict with zero diagnostics; **verified 2026-09-28**:

`tests/test_architecture.py` actually has **20 cases** (this document originally said 13; `python -m pytest tests/test_architecture.py --collect-only`

→ `tests/test_architecture.py: 20`); events synthesized by the driver enter the existing dispatch path and must not bypass the R10 single-dispatch convention of `EditorView.on_key`.


> **🧭 2026-09-28 implementation-status verification** (actual progress of P0–P9 in this plan, based on code and the execution-status table in `keybinding-fix-wt-plans/keybinding-fix-wt-steps-plan-g.md`):

>

> | Plan item | Current state (measured) |
> |---|---|
> | P1 `KeyChord` + aliases + old-table migration | ✅ Landed as `keyproto/{chords,aliases,legacy}.py` (PB1 `5cd97d1`); **no `model.py`** (`KeyChord` is at `chords.py:52`) |
> | P3 win32 frame codec | ✅ Landed as `keyproto/frames.py` (PB6; `Win32InputFrame` / `Win32FrameStream` / `frame_to_key_name` / `frame_to_char`). **`win32_input.py` was not made a separate file** |
> | P3 kitty frame (`kitty.py`) | ❌ **Not landed** (file does not exist); the driver only reuses Textual's `\x1b[>1u` push at `driver_windows.py:269` |
> | P4a/P4b driver | ✅ `keyproto/driver_windows.py` (`YateWindowsDriver` L242, `ChordEventMonitor` L102, `record_key_override` L77); `?9001h/l` at L276 / L290; **size polling and the "three-tier recovery + residue self-heal" do not appear in the code** |
> | P5 negotiation state machine (`negotiate.py`) | ❌ **Not landed** (file does not exist); `key_protocol` actually takes only `auto` / `legacy` (`config.py:64,71,152`), no `win32` / `kitty` / `off` |
> | P5.5 `--key-protocol` / `--reset-terminal` CLI | ❌ **Not landed** (`cli.py` has no these two arguments) |
> | P7.1 `:keys` panel / P7.2 `[keyboard]` diag | ❌ **Not landed** (`commands.py` has no `keys` command; the `sections` table at `diagnostics.py:68-81` has no `keyboard`) — PB4 registered as "deferred" |
> | P0 `tools/probe_keys.py` / `tests/fixtures/win32_input_frames.py` | ❌ Not committed (both paths measured as non-existent); probe artifacts remain at `keybinding-fix-wt-plans/win32im_probe.py`, `pb6_real_input_harness.py` |
> | P9.4 `.trae/issues/issues.md:171` | ⚠️ The `.trae/issues/` directory no longer exists (review docs moved entirely to `.trae/reviews/`) |
> | Test file naming | Actually **`tests/test_keyproto.py`** (single file, covering chord / aliases / frames / legacy), not the `test_keyproto_model.py` / `_frames` / `_negotiate` / `_driver` / `_source` / `_recovery` listed in §7 |



---


## 0. Goals / Non-goals


**Goals**

1. On Windows, let every key combination that "the terminal is willing to deliver to the pty" reach yate completely: `Ctrl+1..9`, `Ctrl+/`, `Ctrl+;`, `Ctrl+Shift+letter`, `Ctrl+Enter`, `Ctrl+Backspace`, etc.

2. Merge the three parallel "key name → bytes" tables into a **single authoritative model**, structurally eliminating bugs like R1/R2 ("typo drift silently drops keys").

3. Make the input layer a **configurable feature**: `--key-protocol auto|win32|kitty|off`, a `:keys` troubleshooting panel, `--diag [keyboard]`, and a `--reset-terminal` rescue.

4. Terminal state **must** be recoverable (including exceptional paths), and must not pollute the user's environment.

5. **Minimal takeover surface**: first establish a "equivalent-to-today" `RECORD` recording source inside the driver as a baseline; only upgrade to `STREAM` when the **protocol benefit can be confirmed** (protocol frames actually appear in the byte stream). In environments with no benefit, do not take over the byte stream.


**Non-goals (not promised by this plan)**

- WT's own reserved keys (`ctrl+shift+p/w/a/k/1..9`) — the application layer cannot override them.

- Support for subprocesses inside the integrated terminal panel (nvim etc.) negotiating their own protocols.

- macOS `modifyOtherKeys` backend (P8 optional).

- A yaterc `[keys]` custom-binding system (separate project).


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


**Modules and public API** (expected shape after P1/P3 completion)


| Module | Key interfaces |
|---|---|
| `model.py` | `KeyChord(code, mods, event="press", source="legacy", text="")`, `.name` (canonical), `.legacy_bytes()`, `KeyChord.from_textual(name) / from_win32(...) / from_kitty(...)` |
| `aliases.py` | `normalize(name) -> str`, `CANONICAL_ALIASES`, `CANONICAL_NAMES` (for rendering/docs) |
| `legacy.py` | `to_legacy_bytes(chord) -> str \| None` (replaces the shared core of `keys.textual_key_to_raw` and `emulator.key_to_terminal`) |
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

1. `code` always uses the "atomic name": letters `a-z` lowercase, digits `0-9`, punctuation uses the symbol itself (`/ ; [ ] \ - = , . ' \` `), function keys `f1..f24`, special keys `enter/tab/escape/backspace/delete/insert/home/end/pageup/pagedown/space`, numpad `numpad_*`.

2. `mods` keeps only the set `{alt, ctrl, shift, super}`, sorted and concatenated.

3. **shift is kept only on keys that "do not produce a different character"** (`ctrl+shift+k` kept; `shift+1` normalizes to text `!` rather than `shift+1`, aligned with Textual's behavior of "dropping shift when text is present").

4. Aliases (`underscore`/`slash`/`left_square_bracket`/`right_square_bracket`/`reverse_solidus`/`circumflex_accent`/`grave_accent`) are all unified to the symbol form; `ctrl+_`/`ctrl+/`/`ctrl+underscore`/`ctrl+slash` → **the same chord `ctrl+/`**.


### 2.2 win32-input-mode frame syntax and mapping table


Frame format (WT/ConPTY, received after enabling `CSI ? 9001 h`):

```

CSI Vk ; Sc ; Uc ; Kd ; Cs ; Rc _

```

`Vk`=virtual key code, `Sc`=scan code, `Uc`=Unicode character code point (0 if none), `Kd`=1 down/0 up, `Cs`=control key state (HIGH WORD of dwControlKeyState), `Rc`=repeat count.


```python

# Cs bits (only modifier keys matter; ignore ENHANCED 0x0100)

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


**Synthesis rules (judged strictly in order)**:

1. `Kd == 0` → `release`: **discard** (unless key-release is supported later; `Rc` is not in this list).

2. `Rc > 1` → treated as repeat: **collapse into a single press** (avoid spam on long-press; can be allowed via a yaterc switch).

3. `Uc` is printable, `mods ⊆ {shift}`, and `Vk` is not a function key → directly `KeyChord(code=chr(Uc))` (text path).

4. Otherwise look up `VK_CODES[Vk]`; if not found → return `None` (**keep the raw frame in the log**, do not guess).

5. `Cs` contains ctrl/alt but `Vk` is 0 → log and discard (aligned with Textual `win32.py:273-277` semantics, but we **record** rather than stay silent).


> ⚠️ Table contents must be **corrected with real-device frame capture in P0**: the filling of `Uc`, the specific bits of `Cs`, the boundary of `Vk=0`, and the `Vk/Uc` combination of `Ctrl+1` are subject to measurement. This table is a "to-be-verified hypothesis".


### 2.3 kitty frame syntax and sequences


```

Decode: CSI <code>[:<shifted>[:<base>]] ; <mods>[:<event>] ; <text-as-codepoints> u

Encode/control: push `CSI > <flags> u`   pop `CSI < u`    query `CSI ? u` → reply `CSI ? <flags> u`

flags: 1=disambiguate 2=event types 4=alternate key 8=report all keys 16=associated text

yate choice: `1|8|16 = 25` (consistent with Textual Linux); conservative mode `1`

```

- `mods-1` bit decomposition order `shift(1) alt(2) ctrl(4) super(8) hyper(16) meta(32)` (see `model.py` constants, to avoid hand-writing everywhere).

- When `text` is present, drop shift (consistent with Textual `_xterm_parser.py:391-395`, to prevent `shift+1` from becoming `shift+1` instead of `!`).


### 2.4 Aliases and legacy bytes (single authoritative table, absorbing former Plan A)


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

The rules of `keyproto.legacy` (replacing the original `editor_view/keys.py:49-86`, which module has been migrated to `keyproto/legacy.py`):

- ctrl + `a-z` → `chr(ord-96)`; ctrl + `[ \ ] ^ _ ? /` → C0; ctrl + space → `\x00`;

- **ctrl + digit → `\x1b[<ord>;5u`** (consistent with `keymaps/base.py:110-113`, keeping the binding table self-consistent);

- ctrl + shift + letter → C0 (keep the current state of `emulator.py:156-161`);

- alt + single char → `\x1b` + ch; alt + named key → `\x1b` + named sequence;

- beyond expressiveness → `None` (**and log**, which is the key to making "key loss observable").


---


## 3. Key Design Decisions (including rejected approaches)


| # | Decision | Rationale | Rejected approach |
|---|---|---|---|
| D1 | **Do our own frame splitting**: protocol frames are consumed first by `FrameSplitter`, the rest is passed through to `XTermParser` | Textual's parser does not recognize win32 `_` frames, and will replay them as unknown sequences character-by-character after 100ms (`_xterm_parser.py:176-198,233-244`), producing stray keys | Directly `feed(all bytes)`, expecting Textual to parse |
| D2 | **canonical name + alias normalization**, not assuming platform-specific names | Measured: the same key has different names under Linux (flags=25, full CSI-u) and Windows (flags=1, Win32 recording); upstream renames also drift | Keep maintaining multiple "Textual name → bytes" mappings |
| D3 | **Protocol priority ordered by "residue risk": kitty first, win32-input-mode enabled under control** | kitty is a **stack-based** protocol, and the spec requires the main/alt screen each to hold an independent keyboard stack → a missed pop only affects the alt screen, **the parent shell is naturally immune**; win32-input-mode is a **session-level private mode, no stack, no isolation**, a missed `l` pollutes the parent shell sharing the same pty session. win32 carries more info (VK+Cs), but its risk is one level higher | ① "win32 unconditional priority" (putting the highest-residue-risk protocol on the default path); ② enabling both at once (double events / uncertain priority) |
| D4 | **Copy and adapt** the parent's `start/stop_application_mode`, with "upstream implementation assumption assertions" attached | The parent creates `win32.EventMonitor` directly inside startup (`windows_driver.py:103-106`), so a single ring cannot be replaced; Textual has no upper-bound constraint and easily drifts | Monkeypatch the parent's EventMonitor (more fragile) |
| D5 | Size changes compensated by **polling `GetConsoleScreenBufferInfo`** | The byte-stream path cannot get `WINDOW_BUFFER_SIZE_EVENT`; polling merges with the input wait, no hotspot when idle | Rely on Textual's resize logic (no source) |
| D6 | **Three-tier recovery + rescue command** | Protocol residue pollutes the user's shell, the most severe failure mode | Recover only on the normal path |
| D7 | **Only take over input**, output/rendering/mouse/paste all reuse Textual | Minimize the refactoring surface and keep it reversible | Build a complete self-made driver |
| D8 | **Source tiering** (`OFF`/`STREAM`/`RECORD`), judgment inside the driver, with runtime fallback | Taking over itself has a cost (size polling, upstream coupling, recovery risk); taking over without protocol benefit is pure liability; and "whether there is benefit" **can only be confirmed after owning the byte stream** (chicken-and-egg) | ① Choose driver class once before `App.__init__` based on `WT_SESSION`+kitty detection; ② take over unconditionally; ③ send protocol sequences under the RECORD source |
| D9 | **Reuse over copy**: the `RECORD` tier directly uses the upstream `win32.EventMonitor`; the subclass only does `super().start_application_mode()` + take over as needed | Replication surface = drift surface; the value of `RECORD` is "exactly the same as today", rewriting it yourself creates differences | Copy the parent's `start/stop_application_mode` wholesale (first-version approach) |


**D3 expanded: Windows protocol priority (by residue risk, low to high)**


| Priority | Enable condition | backend | Residue risk and rationale |
|---|---|---|---|
| 1 | kitty query (`CSI ? u`) gets a reply (WT ≥ 1.25, kitty/WezTerm, etc.) | `kitty` (flags=25) | **Low**: alt-screen keyboard stack isolation; even if pop is missed, switching back to the main screen grants immunity |
| 2 | `--key-protocol=win32` explicitly specified; **or** kitty unavailable AND DECRQM confirms `?9001` usable AND P4b.5/P4b.6 recovery infrastructure in place AND P0.6 measured conclusion allows | `win32_input` | **Medium**: no stack, no isolation, must rely on "marker self-heal + Ctrl handler" as the last line of defense |
| 3 | None of the above holds | `legacy` (`RECORD` tier) | **None** |


---


## 4. Strict Implementation Order (Phase 0–9, step-by-step checklist)


> **Rule**: each step is numbered `Px.y`; **do not enter the next Phase until all DoDs of the previous Phase are checked**. Parallelism within a Phase is allowed; cross-Phase inversion is forbidden (see §12).


### Phase 0 — Probe and fact solidification (preliminary, zero intrusion)

- [ ] **P0.1** Add `tools/probe_keys.py`: default mode loops `ReadConsoleInputW`, printing each `(VK, Sc, Uc(hex), Kd, Cs(hex), Rc)`, with "what Textual would name it" attached (reuse `textual._ansi_sequences.ANSI_SEQUENCES_KEYS`).

- [ ] **P0.2** `probe_keys.py --vt` mode: set `ENABLE_VIRTUAL_TERMINAL_INPUT`, send `\x1b[?9001h`, `os.read` raw bytes and hexdump (verify "what is actually received after enabling").

- [ ] **P0.3** Capture four key groups (`Ctrl+P` / `Ctrl+1` / `Ctrl+/` / `Ctrl+Q`) across four environments: WT 1.24, WT 1.25 preview, conhost(cmd), WezTerm.

- [ ] **P0.4** Verify two probing hypotheses: ① whether `CSI ? 9001 $p` (DECRQM) gets a WT reply `CSI ? 9001 ; 1 $y`; ② whether `CSI ? u` (kitty flags query) gets a reply. Conclusions decide P5's probing strategy.

- [ ] **P0.5** Solidify the measured frames into `tests/fixtures/win32_input_frames.py` (`FRAMES: list[tuple[bytes, list[str]]]`), writing the environment/version in the file header.

- [ ] **P0.6** **Residue and recovery measurement** (decides the true level of R-H1 and the D3 default priority): in WT send `\x1b[?9001h` then `taskkill /F` the process, observe whether the parent shell (pwsh/bash) starts receiving `CSI … _` garbage; control group: the consequence of exiting the alt screen after a missed pop of kitty's `\x1b[>25u`.

- [ ] **P0.7** Verify whether `SetConsoleCtrlHandler` can complete a small `os.write` under Ctrl+C / window close (CTRL_CLOSE_EVENT) (window close has only about a 5s window).

- **DoD**: capture report + **residue/recovery measurement conclusion** (appended to §13 of this file) + fixture committed.

- **Forbidden**: this phase must not modify yate's runtime behavior.


### Phase 1 — `KeyChord` model (pure functions, no IO)

- [ ] **P1.1** Create `yate/keyproto/{__init__,model,aliases,legacy}.py`; implement `KeyChord`, `normalize()`, `to_legacy_bytes()`.

- [ ] **P1.2** Move the tables from `editor_view/keys.py` into `aliases.py`/`legacy.py` (**keep the old functions as thin wrappers**, same signature, internal forwarding) → so P2 can change in small steps.

- [ ] **P1.3** Table-driven unit tests: `ctrl+underscore`/`ctrl+slash`/`ctrl+/`/`ctrl+_` → `ctrl+/`; `ctrl+1` → canonical `ctrl+1` and legacy `\x1b[49;5u`; `shift+1` → text `!`; `ctrl+shift+k` → `ctrl+shift+k`; unknown key → `None` (and log assertable).

- **DoD**: all new tests green; `pyright` 0 errors; **zero runtime behavior change** (old functions remain the only callers).


### Phase 2 — Name-layer access to dispatch (former Plan A landing; **can be released independently as a bugfix**)


> 2026-09-26 calibration: P2.4 was completed by the layering refactor (special cases migrated to `Editor.handle_key`); this Phase uses its post-calibration anchors;

> the quick-fix subset (the ctrl+/ part of P2.6 + guard tests) has been refined into an ahead-of-time slice by `wt-keybinding-fix-plan.md`.

> The `interfaces.py` dependency in the original P2.2/P2.3 no longer exists — the name-layer access changes to **only extend `Editor` (L3) and keymap (L1)**,

> `YateApp` (L4) stays a pure forwarder (R1/R7 compliant).


- [ ] **P2.1** `yate/keymaps/base.py`: add a canonical-name index to `Keymap` (using `keyproto.aliases`' canonical + aliases); `lookup(key, name=None)`, `handle_key(ctx, key, name=None)`, `add_binding` register synchronously.

- [ ] **P2.2** (originally interfaces.py:156 extend signature, file deleted) `yate/editor.py:634` extend signature `handle_raw_key(raw, name: str | None = None)`; call site `yate/editor.py:629-632` passes `event.key`.

- [x] **P2.3 (moot, only one step remains, closed by P2.2)**: `Editor.handle_key` (`yate/editor.py:554`) natively holds `event.key` after refactor; `YateApp.on_key` (`yate/app.py:150-154`) needs no change.

- [x] **P2.4 (✅ completed by refactor, `9fa5ac8`)** `ctrl+shift+e`/`ctrl+1`/`ctrl+p` are already event.key branches at `yate/editor.py:618-626` + formal bindings in `vsc.py`/`vim.py`; **remaining work is only regression guarding** (see `wt-keybinding-fix-plan.md` SP2): vim-mode key swallowing no longer affects these three keys (branch precedes keymap dispatch).

- [ ] **P2.5** `yate/keymaps/vim.py:427-431` (normal tail) and `:185` (insert tail): unmapped **non-printable** keys return `False` to bubble up; add vim regression cases (note R10: after bubbling, `Editor.handle_key`'s `return False` → `YateApp.on_key` does not `stop`, single bubbling path, no second dispatch).

- [ ] **P2.6** `yate/editor_term/emulator.py:143-144` add `/` to the ctrl mapping (`0x1F`), merge `key_to_terminal` and `keyproto.legacy` into a shared core (forwarded after P1.2 lands). (**Verified 2026-09-28**: `legacy.py` now only exports

   `event_to_raw()` / `textual_key_to_raw()`, **no** `to_legacy_bytes()`.)

- [ ] **P2.7** Unit tests: real-spelling-driven dispatch tests (**not going through `pilot.press`'s name synthesis**, feed real bytes via XTermParser → Editor.handle_key); `ctrl+@`/`ctrl+grave` dual-semantics regression tests (`yate/editor.py:574-577`).

- [ ] **P2.8** Manual (`yate/resources/manual.zh.md` keybinding section) and CHANGELOG updates.

- **DoD**: `Ctrl+/` works in WT/conhost/WezTerm/kitty; `Ctrl+P`/`Ctrl+1` work under vim; pytest+pyright all green.

- **Release point**: `v0.3.0-alpha` (pure bugfix, no protocol layer; lowest risk).


### Phase 3 — Protocol frame codec (pure functions, not wired yet)

- [ ] **P3.1** `win32_input.py`: `decode_win32_frame()` + the `VK_CODES`/`CTRL_STATE` from §2.2; unrecognized → `None` + log.

- [ ] **P3.2** `stream.py`: `FrameSplitter` (state machine: ground state / `ESC` / `CSI` / param buffer; terminator `_`→win32, `u`→kitty; non-conforming params → **hand the whole segment back for passthrough**; buffer cap aligned with Textual's `_MAX_SEQUENCE_SEARCH_THRESHOLD=32` to prevent byte swallowing).

- [ ] **P3.3** `kitty.py`: `decode_kitty_frame()` + `kitty_push/pop/query`.

- [ ] **P3.4** Unit tests: assert canonical name frame-by-frame using the P0 fixture; splitter "frame/passthrough" segmentation tests (including half frames across read boundaries).

- **DoD**: pure-function tests all green; **no sequence has been sent yet** (terminal behavior still identical to P2 at this point).


### Phase 4a — `YateWindowsDriver` skeleton + RECORD recording source (first build the "equivalent-to-today" baseline)

- [ ] **P4a.1** `driver_windows.py`: `YateWindowsDriver(WindowsDriver)`, **inherit rather than copy wholesale** (`super().start_application_mode()` completes output/mode/upstream input-source init, then take over based on source decision); add `_UPSTREAM_ASSUMPTIONS` structural assertions (whether the parent still has `_event_thread`/`_writer_thread`/`_enable_mouse_support`), failure → **auto OFF (no takeover)** rather than crash.

- [ ] **P4a.2** `RECORD` tier: **directly reuse the upstream `win32.EventMonitor`, zero replication** (RECORD's semantics is "exactly the same as today"). ⚠️ When stopping the upstream thread, **do not use `disable_input()`** — it would also turn off mouse support (`windows_driver.py:108-120`); only do `exit_event.set(); _event_thread.join(); exit_event.clear()`.

- [ ] **P4a.3** `yate/app.py:158` inject `driver_class`; when `--key-protocol off`, do not inject (use the native driver).

- [ ] **P4a.4** Contract test: `FakeRecordReader` feeds fixed INPUT_RECORD → assert event sequence is **event-for-event equivalent** to the native driver (this snapshot also serves as an "upstream drift alarm").

- **DoD**: default behavior is **event-for-event identical** to today (no improvement in this phase); pytest all green.

- **Do not skip**: P4a is the reference baseline for all subsequent changes.


### Phase 4b — STREAM byte-stream source (the real takeover)

- [ ] **P4b.1** Input thread: `wait_for_handles([stdin], 100)` + `os.read(fd, 1024)`; `reader_factory` injectable (use `FakeReader` in tests).

- [ ] **P4b.2** Byte stream → `FrameSplitter` → (this Phase only does passthrough) `XTermParser`; `process_message` unchanged.

- [ ] **P4b.3** Size changes: **prefer reusing Textual's in-band resize** (just pass `\x1b[48;…t` through to `XTermParser`, provided `CSI ? 2048` probing succeeds); `GetConsoleScreenBufferInfo` polling is only a fallback.

- [ ] **P4b.4** **Handover order**: start the new source thread first → then stop the upstream recording thread (eliminates R-H8's key-loss window).

- [ ] **P4b.5** Recovery infrastructure (corresponds to master plan §6.2 R-H1):

  - `restore_terminal_best_effort()` idempotent; the close sequence is **written directly to fd** (`os.write(1, b"\x1b[?9001l\x1b[<u")`), **not relying on WriterThread**;

  - integrate the **five orthogonal entry points** from §5.3 (`stop` / `finally` / `atexit` / excepthook / **`SetConsoleCtrlHandler`**);

  - after recovery, **read back and verify** `GetConsoleMode`, on failure write log + prompt `--reset-terminal`.

- [ ] **P4b.6** **Cross-process self-heal**: on successful negotiation write `~/.yate/data/terminal-state.json` (pid, sequences sent, original console mode value, timestamp); delete on normal exit; **on startup, if residue is found → send a conservative recovery sequence first, then continue** (covers SIGKILL/native crash).

- [ ] **P4b.7** Equivalence test: feed the STREAM source "legacy bytes from a non-protocol terminal" and assert the **same result** as the RECORD source (proving the splitter does not swallow bytes).

- **DoD**: STREAM's passthrough path is semantically equivalent to the RECORD baseline; the `--key-protocol off` escape hatch works; terminal is clean after all five exit paths (normal/uncaught/Ctrl+C/window close/force kill).


### Phase 5 — Source policy + negotiation state machine + runtime fallback

- [ ] **P5.1** `SourcePolicy.decide(...)` (see §3 D8): inputs = CLI/yaterc/env's `key_protocol`, whether `GetConsoleMode(stdin)` succeeds, environment capability table (`WT_SESSION`, `ConEmuANSI`, `TERM_PROGRAM`, `WEZTERM_*`, `KITTY_WINDOW_ID`, `VTE_VERSION`, `LC_TERMINAL`); output = `OFF | STREAM | RECORD`.

  - **Decision location**: inside the driver's `start_application_mode`, **not** choosing the driver class before `App.__init__`.

- [ ] **P5.2** Protocol negotiation (STREAM only): `KeyProtocolState(source, backend, flags, detected, last_frames)`; probing strategy is one of two per P0.4's conclusion:

  - DECRQM available: send `CSI ? 9001 $p`, wait for `CSI ? 9001 ; 1 $y` → confirmed;

  - otherwise: **harmless enable + observe** (`CSI ? 9001 h`, if a `_` frame appears within 300ms, confirm; while keeping the legacy path).

- [ ] **P5.3** Implement strict enable/disable order (§5 table); **the RECORD tier must not send any protocol sequence**.

- [ ] **P5.4** Runtime fallback: STREAM fails to parse N consecutive frames, or neither frames nor valid bytes appear within 300ms → `_switch_source(RECORD)` (stop thread → restore console mode → start recording thread), reason written to state and log. **When the user explicitly forces (`--key-protocol=win32/kitty`), do not auto-downgrade, only warn**.

- [ ] **P5.5** `cli.py` add `--key-protocol {auto,win32,kitty,off}`, `--reset-terminal`; `config.py` (`_KNOWN_OPTIONS:48-51`, `YateConfig:77-110`, validation area) add `key_protocol`.

- [ ] **P5.6** Unit tests in three groups: ① source-decision table (incl. stdin non-console → `OFF`/`RECORD`); ② state transitions (confirm win32 / timeout downgrade / kitty reply / no reply / off / forced-mode no-downgrade); ③ fallback switch loses no keys, leaves no residue.

- [ ] **P5.7** Real-device verification in four tiers: WT 1.25 (expect `STREAM+win32`), WT 1.24 (expect `STREAM+kitty(unconfirmed)` or `RECORD`), conhost (expect `RECORD`/`OFF`), `yate < file` (expect `OFF`, use native driver).

- **DoD**: the four tiers `--key-protocol off|win32|kitty|auto` behave predictably and observably; `--reset-terminal` can recover the terminal from a "protocol residue" state.


### Phase 6 — Event synthesis closed loop (the real fix)

- [ ] **P6.1** `FrameSplitter`'s frame → `KeyChord` → `events.Key(chord.key_name, chord.text)` → `process_message`.

- [ ] **P6.2** Batch-level deduplication: if a protocol frame is in the same `read`, that batch no longer lets the same-name legacy bytes go through `XTermParser` (prevents double triggering).

- [ ] **P6.3** `ctrl+@`/`ctrl+grave` dual-semantics equivalence under the protocol path (win32's `Vk=0xC0 + ctrl` → `ctrl+grave_accent`; `Vk=0x20 + ctrl` → `ctrl+space`) regression.

- [ ] **P6.4** Integrated terminal panel: when panel focused, chord → `legacy.to_legacy_bytes` → PTY (`terminal.py:189-208`); `shift+pageup/pagedown` behavior unchanged.

- [ ] **P6.5** Real-device acceptance matrix (§7 table).

- **DoD**: under WT `Ctrl+1`, `Ctrl+/`, `Ctrl+;`, `Ctrl+Shift+letter` all work with correct semantics; no duplicate triggering; both vim/vsc keymaps pass.

- **Release point**: `v0.3.0-beta` (real Windows fix).


### Phase 7 — Observability and feature-ization

- [ ] **P7.1** `:keys` overlay: current backend/flags, the last N entries `(raw frame → canonical → binding hit)`; when `YATE_DEBUG_KEYS=1`, also write `~/.yate/data/keys.log`.

- [ ] **P7.2** `diagnostics.py` (`sections:84-97`, `_section_terminal:193-207`) add a `[keyboard]` section.

- [ ] **P7.3** Improve `--reset-terminal` (send `\x1b[?9001l\x1b[<u\x1b[?1049l\x1b[?25h`, no need to start App).

- [ ] **P7.4** Extension API docs: `api.bind_key` accepts canonical names (`services/extensions.py:242-266`).

- **DoD**: the user can self-diagnose "what exactly a certain key turned into".


### Phase 8 — Cross-platform alignment (can run parallel to P7, but must be after P6)

- [ ] **P8.1** Linux/macOS: do not change the driver, only wire `KeyChord` normalization into dispatch (Textual's kitty push is already there, `linux_driver.py:285-292`).

- [ ] **P8.2** Regression: Linux behavior zero change (incl. tmux scenario: should degrade gracefully when `extended-keys` is missing).

- [ ] **P8.3** (optional) `xterm modifyOtherKeys` backend (macOS Terminal / iTerm2), does not block release.


### Phase 9 — Release cleanup

- [ ] **P9.1** Manual adds a "Windows Terminal Keys and Protocol" section (incl. WT reserved-key list, `--key-protocol`, `--reset-terminal`, "what to do if the terminal is messed up").

- [ ] **P9.2** `python -m tools.changelog` generates a bilingual CHANGELOG.

- [ ] **P9.3** Version and migration notes: default `auto`, fallback path, known unsupported list.

- [ ] **P9.4** Update `.trae/issues/issues.md:171` and the master-plan status.


---


## 5. Terminal Sequence Order Specification (strict)


### 5.1 Enable (`start_application_mode`, strictly in this order)

| # | Action | Note |
|---|---|---|
| 1 | Record `get_console_mode(stdin)` / `(stdout)` | For recovery comparison |
| 2 | stdout `|= ENABLE_VIRTUAL_TERMINAL_PROCESSING` | Consistent with Textual (`win32.py:176-178`) |
| 3 | stdin `= ENABLE_VIRTUAL_TERMINAL_INPUT` | Required for STREAM; under RECORD keep consistent with current Textual (`win32.py:179`) |
| 4 | Start WriterThread | All writes go through it afterward |
| 5 | `\x1b[?1049h` (alt screen) | **Must precede protocol push** |
| 6 | `\x1b[?25l`, `\x1b[?1004h`, mouse `1000/1003/1015/1006h`, `\x1b[?2004h` | Inherit from parent |
| 7 | **Start input thread** | Must precede step 8, otherwise probe replies would be lost |
| 8 | **Source decision** (`OFF`/`STREAM`/`RECORD`) → only do protocol negotiation and enable on STREAM (win32 → kitty → legacy downgrade) | §6 state machine; RECORD tier stops here, sends no protocol sequence |
| 9 | First render | Triggered by App's normal flow |


### 5.2 Disable (`stop_application_mode`, strict reverse order)

| # | Action | Note |
|---|---|---|
| 1 | `\x1b[?2004l` (disable paste) | Avoid subsequent bytes being treated as paste |
| 2 | Stop input thread and join | Ensure no frame is still in processing |
| 3 | Protocol close: win32 → `\x1b[?9001l`; kitty → `\x1b[<u` | **Must be before leaving the alt screen** (kitty stack semantics); **write directly to fd (`os.write(1, …)`) and flush immediately, bypassing the possibly-stopped WriterThread** |
| 4 | Mouse `1000/1003/1015/1006l` | |
| 5 | `\x1b[?1004l` | |
| 6 | `\x1b[?1049l` + `\x1b[?25h` | |
| 7 | flush | |
| 8 | Restore stdin/stdout console mode (original value) | Corresponds to steps 1-3; after restore **read back and verify** `GetConsoleMode`, on failure warn and prompt `--reset-terminal` |
| 9 | atexit second-level fallback (idempotent) | See 5.3 |


### 5.3 Exception paths (must be orthogonal: not relying on the same assumption)

| Scenario | Handling | Mechanism relied on |
|---|---|---|
| Python uncaught exception | `yate/crash.py:85-102`'s excepthook calls `restore_terminal_best_effort()` **before** writing the log | Python exception hook |
| `finally` (App.run exit) | Same as 5.2 (idempotent, safe to call repeatedly) | Control flow |
| Normal exit | 5.2 + `atexit` second-level fallback (idempotent) | `atexit` |
| Ctrl+C / Ctrl+Break / window close / logoff / shutdown | **`SetConsoleCtrlHandler`** callback writes the close sequence directly (returns FALSE, letting the default chain continue) | Windows console events |
| Process force-killed / native crash (SIGKILL equivalent) | Cannot clean up on the spot → **residue marker + next-startup self-heal** + `yate --reset-terminal` | Disk state + user action |
| Recovery interrupted midway fails | Per-step try/except, ensure subsequent steps continue; on failure write log | Defensive recovery |


---


## 6. Negotiation State Machine


The state is **two-dimensional**: `source ∈ {OFF, RECORD, STREAM}` × `backend ∈ {legacy, win32_input, kitty}`.


**Source decision (precedes all protocol actions)**


| Condition | source | Note |
|---|---|---|
| `--key-protocol off` / env `YATE_KEY_PROTOCOL=off` | `OFF` | Do not inject custom driver, use Textual native driver |
| `GetConsoleMode(stdin)` fails (input redirected/piped) | `OFF` | Cannot do byte stream, fall back to native |
| `auto` + `WT_SESSION` present | `STREAM` | Per D3 priority: try **kitty** first, then consider controlled win32 enable |
| User explicit `--key-protocol=win32` / `=kitty` | `STREAM` | Skip probing and use directly; only warn, no auto-downgrade |
| `auto` + no capability signal (old conhost / unknown terminal) | `RECORD` | Equivalent to today's behavior, no benefitless takeover |


**Negotiation and fallback (STREAM only)**


| source | Event | Action | Next state |
|---|---|---|---|
| STREAM/legacy | Startup | **Try kitty first (D3 priority 1)**: send `CSI ? u` + push `CSI > 25u` | probing(kitty) |
| probing(kitty) | Receive `CSI ? <flags> u` | Record flags | STREAM/kitty |
| probing(kitty) | No reply in 150ms | Keep push (harmless) but mark `detected=False`; **only try win32 if P0.6 measured allows and recovery infra is in place** | STREAM/kitty(unconfirmed) or probing(win32) |
| probing(win32) | Send `CSI ? 9001 $p` receive `CSI ? 9001 ; 1 $y`, or receive first `_` frame | Mark confirmed | STREAM/win32_input |
| probing(win32) | 300ms timeout and no frame | `CSI ? 9001 l` rollback | RECORD/legacy |
| STREAM/* | `--key-protocol=win32/kitty` explicit force | Skip probing and use directly | Corresponding backend |
| STREAM/* | Receive unparseable `_` frame | Count + log; N consecutive times → `_switch_source(RECORD)` | RECORD/legacy |
| STREAM/* | Runtime 300ms no valid bytes and no frame | `_switch_source(RECORD)` (except user forced mode, only warn) | RECORD/legacy |
| RECORD/* | User `:set key_protocol=win32` at runtime (if implemented) | Rebuild thread and upgrade to STREAM | STREAM/* |


> **Fallback safety**: `_switch_source` must "stop thread → restore console mode → start the other source thread", losing no keys during this (use a short-lived buffer); the protocol close sequence must be sent after stopping the thread and before leaving the alt screen (§5.2).


Timeout values are centralized in `negotiate.py` (`PROBE_TIMEOUT = 0.15`, `WIN32_OBSERVE_TIMEOUT = 0.3`), convenient for test injection.


---


## 7. Test Plan


| Layer | Content | Location |
|---|---|---|
| Unit | `KeyChord`/alias/legacy-byte table-driven; win32/kitty frame decode; `FrameSplitter` boundaries (half frame, illegal params, double ESC) | `tests/test_keyproto_model.py`, `test_keyproto_frames.py` |
| Unit | Negotiation state machine (inject fake response and fake clock) | `tests/test_keyproto_negotiate.py` |
| Injected integration | `FakeRecordReader` (RECORD baseline) and `FakeReader` (STREAM) → `YateWindowsDriver` → assert Key events and binding hits | `tests/test_keyproto_driver.py` |
| Equivalence | ① RECORD source vs Textual native driver **event-for-event equivalent**; ② STREAM source fed legacy bytes vs RECORD source **same result**; ③ stdin non-console / no protocol → no takeover | Same as above |
| Source switch | `STREAM→RECORD→STREAM` round-trip: no key loss, no protocol residue, correct state and log; user forced mode no auto-downgrade | `tests/test_keyproto_source.py` |
| Recovery (orthogonal) | Five exit paths (normal / uncaught / Ctrl+C / window close / force kill) leave terminal clean; **residue marker triggers self-heal on next startup** | `tests/test_keyproto_recovery.py` + manual |
| Contract/drift | Upstream INPUT_RECORD ↔ event-sequence snapshot; CI adds "latest textual" job, alarms on drift | Same as injected integration |
| Deduplication | 5ms time-window deduplication + `dup suppressed` count (0 normally; injectable verification on exception paths) | `tests/test_keyproto_driver.py` |
| pilot | **Only cover the name layer** (synthesize Textual names); comment explicitly that "terminal byte layer cannot be tested" | `tests/test_app_textual.py` |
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


- `pyproject.toml:13` is currently `textual>=8.0` (no upper bound). This plan introduces dependencies on Textual internals (`WindowsDriver.start_application_mode` structure, `win32.enable_application_mode`, `XTermParser.feed`, `events.Key`), so it is recommended to **tighten to `textual>=8.0,<9` alongside P4**, and write "upstream implementation assumption" comments + runtime assertions at the top of `driver_windows.py`.

- Assertion failure / `ImportError` → auto-downgrade to native `WindowsDriver` + prompt once in the message bar (does not block startup).

- If Textual itself supports win32-input-mode in the future, then P4/P5 can be retired wholesale — leave a `# retire-when: textual supports win32-input-mode` marker in the code.


---


## 9. Effort Estimate and Milestones


| Phase | Person-days | Main uncertainty | Release point |
|---|---|---|---|
| P0 | 1 | Capture environment; residue/recovery measurement (P0.6/P0.7) | — |
| P1 | 1 | Alias boundaries (shift/text rules) | — |
| P2 | 1.5 | `ctrl+@` dual-semantics regression | **v0.3.0-alpha** |
| P3 | 1.5 | `_MAX_SEQUENCE_SEARCH_THRESHOLD` alignment, half frames | — |
| P4a | 1.5 | Upstream assertions, contract snapshot | — |
| P4b | 2.5 | Recovery infra (Ctrl handler + residue self-heal), handover order, size | — |
| P5 | 2 | Source-decision table, protocol priority (depends on P0.4/P0.6 conclusions), runtime fallback | — |
| P6 | 2 | ConPTY round-trip loss, double triggering | **v0.3.0-beta** |
| P7 | 1 | — | ✅ |
| P8 | 1 | tmux downgrade | ✅ |
| P9 | 0.5 | — | **v0.3.0** |
| **Total** | **≈16 person-days** | +3 vs first version: RECORD baseline (P4a), source policy/fallback (P5), recovery infra and measurement (P4b.5/6 + P0.6/7) | 2 intermediate release points |


---


## 10. Risk Register (protocol-layer perspective; level definitions in master plan §6.2)


### 10.1 Risk-reduction means classification (this plan's landing points)


| Means | Manifestation in this plan |
|---|---|
| **Eliminate** | kitty first (alt-screen stack isolation); `RECORD`/`OFF` tiers send no protocol sequence; no benefit, no takeover |
| **Isolate** | Source tiering + runtime fallback; switch event source only after confirmation; panel path only does legacy translation |
| **Self-heal (must be orthogonal)** | `stop` / `finally` / `atexit` / `SetConsoleCtrlHandler` / **residue marker cross-process self-heal** / `--reset-terminal` |
| **Reuse** | `RECORD` tier directly uses upstream `EventMonitor`; output/mouse/paste all reuse Textual |
| **Observable** | `:keys`, `[keyboard]` diag, `dup suppressed` and "parse failed" counts |


### 10.2 Register


| ID | Risk | Trigger signal | Immediate action | Stronger means added in this version |
|---|---|---|---|---|
| R-H1 | Terminal state not restored | User reports "keys in shell become `CSI … _`" | `yate --reset-terminal`; check §5.2/§5.3 | kitty first (eliminate); **residue marker + next-startup self-heal** (covers SIGKILL); **Ctrl handler** (covers window close) |
| R-H2 | Self-built driver loses events | Mouse/size/paste abnormal | `--key-protocol off` back to native for diagnosis | `RECORD` tier **reuses upstream (zero replication)**; STREAM tier accepted against a capability-equivalent checklist |
| R-H3 | Double triggering | One key, two actions | Check P6.2 batch judgment | **5ms time-window deduplication + `dup suppressed` count** (silent → observable) |
| R-H4 | Upstream drift | Assertion failure / import exception | Auto OFF + tighten version upper bound | **Contract snapshot + CI "latest textual" job** (discover early rather than wait for user report) |
| R-H5 | Frame format differs from hypothesis | P0 fixture inconsistent with §2.2 table | **Update table per measurement**, do not reverse-edit the fixture | P0.6/P0.7 bring "residue and recovery" into the fact list |
| R-H7 | Panel semantics drift | nvim/subprogram keys abnormal in panel | Record and disable protocol forwarding | Panel only does legacy translation; simulator `?9001h` only records, not implements |
| R-H8 | Handover key loss | Keys fail at startup instant | Check P4b.4 order | **Start new source first, then stop old source** |
| R-H9 | Environment misjudgment | SSH→Windows / WSL / VS Code terminal abnormal | `--key-protocol off` | Conservative by default (no `WT_SESSION` → `RECORD`/`OFF`) |
| R-H10 | Forced mode but terminal unsupported | Extra keys unavailable (legacy still usable) | No action needed | Consecutive parse-failure count; forced mode only warns |


> Trigger signals and counts are uniformly exposed via `:keys` / `YATE_DEBUG_KEYS` / `--diag [keyboard]`, ensuring "downgrade" is always visible.


---


## 11. Order Taboo List (must obey)


1. **Forbidden** to enter P4 before P1/P2 complete: the protocol layer resolves frames into canonical names, but the name layer has no index → no one can recognize the keys obtained (equivalent to wasted work).

2. **Forbidden** to send `\x1b[?9001h` before P3 completes: you would receive unparseable frames, and the user's keystrokes become garbage (this is the only operation that can be "worse than now").

3. **Forbidden** to treat the `CTRL_STATE`/`VK_CODES` hypotheses as facts: P0 frame capture is the only authority; where table and measurement conflict, measurement wins.

4. **Forbidden** to change the relative order of sequences in §5 (especially `kitty pop` must be before leaving the alt screen; the input thread must precede the probe sequence).

5. **Forbidden** to delete the legacy path before P6: any phase must keep the "protocol unavailable → traditional bytes" downgrade path.

6. **Forbidden** to replace the input thread without a regression baseline (P4a.4's event-for-event equivalence test); **P4a must precede P4b**.

7. **Forbidden** to put "source decision" before `App.__init__` (one-shot, uncorrectable); the driver must decide inside `start_application_mode`, and support `STREAM→RECORD` runtime fallback.

8. **Forbidden** to send any protocol sequence (incl. probe sequences) in the `RECORD` tier: no benefit, yet introduces "residue" risk.

9. **Forbidden** to let "does the terminal support kitty" be the sole criterion: the criterion is "**can VK/modifier keys be delivered to us**", not the terminal's capability list.

10. **Forbidden** to put win32-input-mode at default priority 1: it is a **stack-less, alt-screen-isolation-less** session-level mode; it may only be enabled after the recovery infrastructure (P4b.5/P4b.6) lands and P0.6 measurement allows it (D3).

11. **Forbidden** to use `disable_input()` to stop the upstream input source — it would also turn off mouse support (`windows_driver.py:108-120`).

12. **Forbidden** to let multi-level recovery depend on the same assumption: any new terminal-state change must be registered into at least **two different** mechanisms in §5.3.

13. **Forbidden** to let protocol residue degrade into "only option is restarting the terminal": there must be three paths simultaneously — "recover on the spot + self-heal on next startup + manual rescue".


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

            self._poll_size()          # D5: size polling merged with input wait

```


```python

# yate/keyproto/stream.py (frame splitter key points)

class FrameSplitter:

    _LIMIT = 32                       # aligned with Textual's search threshold

    def feed(self, data: str) -> tuple[list[KeyChord], str]:

        """Returns (protocol frames, passthrough string to hand to XTermParser).



        Rule: only a sequence starting with ESC '[' and ending with '_' or 'u' with

        conforming params counts as a protocol frame; non-conforming params or buffer

        overflow → hand the whole segment back for passthrough (rather swallow bytes,

        let it take the legacy path).

        """

```
