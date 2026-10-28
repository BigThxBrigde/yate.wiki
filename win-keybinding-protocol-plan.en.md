# Plan B Detailed Implementation Plan: Windows Keyboard Input Channel Refactoring + Keyboard Protocol Layer

> **Implementation status**: 🟡 Partially implemented — 2026-10-05 full review: `keyproto/` has 5 modules landed; `kitty.py`, `negotiate.py`, `--key-protocol`, `tools/probe_keys.py` are not yet landed.

> **2026-10-23 update (issue IKPTMH)**: The Windows chord driver no longer pushes kitty (only `?9001h` is kept),

> `frames.py` adds kitty CSI-u frame normalization; `kitty.py` / the negotiation state machine are still not landed.

> ⚠️ This plan is **only partially landed**; see the main text for uncompleted parts. Before referencing any deliverables, please confirm they exist.

> This plan is **refactoring + new feature**: adds `yate/keyproto/` subpackage, a self-built Windows input source, a configurable keyboard protocol layer, and a troubleshooting panel.

> **Execution order is not adjustable**: see §4 step-by-step checklist and §12 ordering forbidden-list.

> **⚠️ Calibration after the 2026-09-26 layering refactor** (calibration pass; all anchors in this document are based on this):

>

> The layering refactor (`issues/refine-arch`; L0–L4 boundaries see `.trae/rules/architecture-boundaries.md`) has changed the keypress chain layout.

> The old anchors referenced in this plan's main text, such as `yate/interfaces.py` (**deleted**) and `yate/app.py:985-999`, are all remapped per the table below;

> If line numbers in the text conflict with the latest code, defer to comments/symbol names (line numbers drift, structure does not).

>

> | Old anchor (obsolete) | Post-refactor location | Description |
> |---|---|---|
> | `yate/interfaces.py:156` (`handle_raw_key` signature) | `yate/editor.py:634` (`Editor.handle_raw_key(raw)`) | The interfaces layer has been abolished per R2; signature extension is done on `Editor` instead |
> | `yate/app.py:985-999` (app.on_key string special-case) | `yate/editor.py:618-626` | **P2.4 has been completed incidentally by the refactor**: `ctrl+shift+e`/`ctrl+1`/`ctrl+p` became `event.key` branches in `Editor.handle_key` |
> | `yate/app.py:739-744` / `:1002-1007` | `yate/editor.py:554` (`Editor.handle_key`) / `yate/app.py:150-154` (`YateApp.on_key` only forwards) | The dispatch hub moved down from App to the L3 Editor, **event.key is natively available** (most of P2.3 is now moot) |
> | `yate/app.py:918-951` (ctrl+w chord) | `yate/editor.py:603` (`try_window_prefix`) | Location changed, semantics unchanged |
> | `yate/app.py:957-964` (ctrl+@ dual semantics) | `yate/editor.py:574-577` | Same as above |
> | `yate/app.py:158` (driver_class injection point) | `yate/app.py:31` (`YateApp` class attribute, to be added) | Currently no driver_class override; to be added when P4a.3 lands |
> | `yate/editor_view/keys.py:16` (`_CTRL_PUNCT`) | `yate/keyproto/legacy.py:23` (**2026-09-28 check**: `editor_view/keys.py` deleted, the module migrated entirely into `keyproto/legacy.py`) | Migrated to new package |
> | `yate/editor_view/keys.py:49-86` (mapping rules) | `yate/keyproto/legacy.py:87` (`textual_key_to_raw`; `event_to_raw` at `:52`) | Migrated to new package |
> | `yate/keymaps/vim.py:170,415-416` (key-swallowing points) | `yate/keymaps/vim.py:185` (insert tail) / `:427-431` (normal tail `# swallow unmapped normal keys`) | P2.5 target |
> | `yate/editor_term/emulator.py:139-148` / `:156-161` | `yate/editor_term/emulator.py:143-144` / `:157-162` | `ctrl+/` is still missing (`^`/`_`/`?` already present); P2.6 target |
> | `yate/config.py` (`_KNOWN_OPTIONS:48-51`) | `yate/config.py:50` | P5.5 landing point |
> | `yate/diagnostics.py` (sections) | module-level `sections` table | P7.2 landing point |
> | `yate/services/extensions.py:242-266` | `yate/services/extensions.py:277` (`bind_key`) | P7.4 landing point |
> | `editor_view/terminal.py:189-208` / `:33-45` | `yate/editor_view/terminal.py:211` (TOGGLE_KEYS handling) / `:49` (TOGGLE_KEYS definition) | Integrated terminal interaction |
> | `crash.py:85-102` | `yate/logs/` package's crash service (belongs here after the tracing system refactor) | P4b.5 integration point |
>

> **P2 status re-assessment**: P2.4 ✅ (refactor complete, now a regression guard); most of P2.3 ✅ (`Editor.handle_key` natively holds event.key, only the "name passed into keymap lookup" step remains). P2.1 / P2.2 / P2.5 / P2.6 / P2.7 / P2.8 not done.

> **P2 refinement and advance-implementation document**: `wt-keybinding-fix-plan.md` (quick mitigation subset: ctrl+/ mapping fix + guard + documentation), landed first as the first deliverable slice of P2.

>

> **Architecture compliance** (new constraint, must be followed during implementation): `yate/keyproto/` is positioned as an **L0 leaf package** (does not import the yate upper layers; `driver_windows.py` only depends on the third-party Textual); `keymaps/base.py` (L1), ~~`editor_view/keys.py` (L2)~~, **(2026-09-28 check: this module is deleted, its contents merged into `yate/keyproto/legacy.py`, so the dependency direction referred to here is now `keyproto → keymaps.base`, still compliant)**, `editor_term/emulator.py` (L0) → all dependencies on keyproto are downward, compliant; do not add `Protocol` (R2) / `TYPE_CHECKING` (R6) / `Any`; `KeyChord` uses the PEP 695/3.12 dataclass style; pyright strict zero diagnostics; **2026-09-28 check**:

 `yate/keyproto/legacy.py`, the dependency direction referred to here is now `keyproto → keymaps.base`, still compliant)**, `editor_term/emulator.py` (L0) → all dependencies on keyproto are downward, compliant; do not add `Protocol` (R2) / `TYPE_CHECKING` (R6) / `Any`; `KeyChord` uses the PEP 695/3.12 dataclass style; pyright strict zero diagnostics; **2026-09-28 check**:

 `tests/test_architecture.py` actually has **20 test cases** (this document originally said 13; `python -m pytest tests/test_architecture.py --collect-only`

→ `tests/test_architecture.py: 20`); events synthesized by the driver must enter the existing dispatch path and must not bypass the R10 single-dispatch convention of `EditorView.on_key`.

> **🧭 2026-09-28 implementation status check** (actual progress of P0–P9 in this plan, based on code and the execution status table in `keybinding-fix-wt-plans/keybinding-fix-wt-steps-plan-g.md`):

>

> | Plan item | Status (measured) |
> |---|---|
> | P1 `KeyChord` + aliases + old-table migration | ✅ landed as `keyproto/{chords,aliases,legacy}.py` (PB1 `5cd97d1`); **no `model.py`** (`KeyChord` is in `chords.py:52`) |
> | P3 win32 frame codec | ✅ landed as `keyproto/frames.py` (PB6; `Win32InputFrame` / `Win32FrameStream` / `frame_to_key_name` / `frame_to_char`). **`win32_input.py` is not a separate file** |
> | P3 kitty frame (`kitty.py`) | 🟡 **partially landed (2026-10-23)**: `frames.py` translates kitty CSI-u frames with ctrl/alt into `Win32InputFrame` (`_KITTY_FRAME_RE` / `_kitty_to_win32_frame`); the standalone `kitty.py` and `kitty_push/pop/query` are still not landed, and the driver has also **stopped pushing kitty** (issue IKPTMH) |
> | P4a/P4b driver | ✅ `keyproto/driver_windows.py` (`YateWindowsDriver` L242, `ChordEventMonitor` L102, `record_key_override` L77); `?9001h/l` see L276 / L290; **size polling and "three-tier recovery + residual self-healing" do not appear in the code** |
> | P5 negotiation state machine (`negotiate.py`) | ❌ **not landed** (file does not exist); `key_protocol` actually only takes `auto` / `legacy` (`config.py:64,71,152`), no `win32` / `kitty` / `off` |
> | P5.5 `--key-protocol` / `--reset-terminal` CLI | ❌ **not landed** (`cli.py` has no such two options) |
> | P7.1 `:keys` panel / P7.2 `[keyboard]` diag | ❌ **not landed** (`commands.py` has no `keys` command; the `sections` table in `diagnostics.py:68-81` has no `keyboard`) — PB4 registered as "deferred" |
> | P0 `tools/probe_keys.py` / `tests/fixtures/win32_input_frames.py` | ❌ not in the repo (both paths measured as non-existent); probe artifacts remain in `keybinding-fix-wt-plans/win32im_probe.py`, `pb6_real_input_harness.py` |
> | P9.4 `.trae/issues/issues.md:171` | ⚠️ the `.trae/issues/` directory no longer exists (review documents migrated entirely to `.trae/reviews/`) |
> | Test file naming | actually **`tests/test_keyproto.py`** (single file, covering chord / aliases / frames / legacy), not the `test_keyproto_model.py` / `_frames` / `_negotiate` / `_driver` / `_source` / `_recovery` listed in §7 |

---

## 0. Goals / Non-goals

**Goals**

1. On Windows, ensure that "any key combination the terminal is willing to deliver to the pty" fully reaches yate: `Ctrl+1..9`, `Ctrl+/`, `Ctrl+;`, `Ctrl+Shift+Letter`, `Ctrl+Enter`, `Ctrl+Backspace`, etc.

2. Merge the three parallel "key name → bytes" tables into a **single authoritative model**, structurally eliminating bugs like R1/R2 ("spelling drift causes dropped keys").

3. Make the input layer a **configurable feature**: `--key-protocol auto|win32|kitty|off`, `:keys` troubleshooting panel, `--diag [keyboard]`, `--reset-terminal` rescue.

4. Terminal state **must** be recoverable (including exception paths), without polluting the user environment.

5. **Minimize the takeover surface**: first establish a "today-equivalent" `RECORD` source inside the driver as a baseline; only upgrade to `STREAM` when **protocol benefit is confirmed** (protocol frames genuinely appear in the byte stream); environments with no benefit do not take over the byte stream.

**Non-goals (not promised by this plan)**

- WT's own reserved keys (`ctrl+shift+p/w/a/k/1..9`) — cannot be overridden by the application layer.

- Support for subprocesses (nvim, etc.) inside the integrated terminal panel to negotiate protocols on their own.

- macOS `modifyOtherKeys` backend (P8 optional).

- yaterc `[keys]` custom binding system (separate project).

---

## 1. Overall Design and Data Flow

```

stdin(VT 字节流, Windows: ENABLE_VIRTUAL_TERMINAL_INPUT)

      │  os.read + WaitForMultipleObjects

      ▼

FrameSplitter.feed(data) ──► (frames: list[KeyChord], passthrough: str)

      │                              │

      │                              └─► XTermParser.feed → Key/Mouse/Resize/Paste/Focus

      ▼

KeyChord(name="ctrl+1", source="win32")

      │  events.Key(canonical_name, text)

      ▼

App.process_message → 焦点 widget → keymap(lookup(raw, name)) → action

```

**Modules and public API** (expected form after P1/P3 completion)

| Module | Key interface |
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

    text: str = ""                   # 关联文本（kitty flag 16 / win32 Uc）



    @property

    def name(self) -> str:  # canonical：mods 排序 + code，固定写法，供显示/绑定

    @property

    def key_name(self) -> str:  # Textual 兼容名（供 events.Key 使用）

    def legacy_bytes(self) -> str | None:

```

**Canonicalization rules** (P1 single source of truth, written into docstring and tests):

1. `code` always uses "atomic names": letters `a-z` lowercase, digits `0-9`, punctuation uses the symbol itself (`/ ; [ ] \ - = , . ' \` `), function keys`f1..f24`, special keys`enter/tab/escape/backspace/delete/insert/home/end/pageup/pagedown/space`, numpad`numpad_*`.

2. `mods` only keeps the set `{alt, ctrl, shift, super}`, sorted then concatenated.

3. **shift is kept only on keys that "do not produce a different character"** (`ctrl+shift+k` is kept; `shift+1` normalizes to the text `!` rather than `shift+1`, aligning with Textual's "drop shift when text is present" behavior).

4. Aliases (`underscore`/`slash`/`left_square_bracket`/`right_square_bracket`/`reverse_solidus`/`circumflex_accent`/`grave_accent`) are uniformly reduced to symbol form; `ctrl+_`/`ctrl+/`/`ctrl+underscore`/`ctrl+slash` → **the same chord `ctrl+/`**.

### 2.2 win32-input-mode frame syntax and mapping table

Frame format (WT/ConPTY, received after enabling `CSI ? 9001 h`):

```

CSI Vk ; Sc ; Uc ; Kd ; Cs ; Rc _

```

`Vk`=virtual key code, `Sc`=scan code, `Uc`=Unicode character code point (0 if none), `Kd`=1 pressed / 0 released, `Cs`=control key state (HIGH WORD of dwControlKeyState), `Rc`=repeat count.

```python

# Cs 位（只关心修饰键；ENHANCED 0x0100 忽略）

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

1. `Kd == 0` → `release`: **discard** (unless key-release is supported later; `Rc` is not included here).

2. `Rc > 1` → treat as repeat: **collapse into a single press** (avoid screen flooding on long press; can be allowed via a yaterc switch).

3. `Uc` is printable, and `mods ⊆ {shift}`, and `Vk` is not a function key → directly `KeyChord(code=chr(Uc))` (text path).

4. Otherwise look up `VK_CODES[Vk]`; if not found → return `None` (**keep the original frame in the log**, don't guess).

5. `Cs` contains ctrl/alt but `Vk` is 0 → log and discard (aligns with the semantics of Textual `win32.py:273-277`, but we **log** instead of staying silent).

> ⚠️ The table contents must be **corrected with real-device frame captures in P0**: the filling of `Uc`, the concrete bits of `Cs`, the `Vk=0` boundary, and the `Vk/Uc` combination for `Ctrl+1` are subject to actual measurement; this table is a "hypothesis to be verified".

### 2.3 kitty frame syntax and sequences

```

解码：CSI <code>[:<shifted>[:<base>]] ; <mods>[:<event>] ; <text-as-codepoints> u

编码/控制：push `CSI > <flags> u`   pop `CSI < u`   查询 `CSI ? u` → 回复 `CSI ? <flags> u`

flags：1=消歧 2=事件类型 4=备用键 8=全部按键上报 16=关联文本

yate 选用：`1|8|16 = 25`（与 Textual Linux 一致）；保守模式 `1`

```

- `mods-1` bit decomposition order `shift(1) alt(2) ctrl(4) super(8) hyper(16) meta(32)` (see `model.py` constants, avoid hand-writing everywhere).

- Drop shift when `text` is present (consistent with Textual `_xterm_parser.py:391-395` behavior, preventing `shift+1` from becoming `shift+1` instead of `!`).

### 2.4 Aliases and legacy bytes (single authoritative table, absorbing the original Plan A)

```python

# yate/keyproto/aliases.py

CANONICAL_ALIASES = {

    # 同一个 chord 的多种拼写 → canonical

    "ctrl+underscore": "ctrl+/", "ctrl+slash": "ctrl+/", "ctrl+_": "ctrl+/", "ctrl+/": "ctrl+/",

    "ctrl+left_square_bracket": "ctrl+[", "ctrl+[": "ctrl+[",

    "ctrl+reverse_solidus": "ctrl+\\", "ctrl+backslash": "ctrl+\\",

    "ctrl+right_square_bracket": "ctrl+]", "ctrl+]": "ctrl+]",

    "ctrl+circumflex_accent": "ctrl+^", "ctrl+^": "ctrl+^",

    "ctrl+`": "ctrl+grave_accent", "ctrl+grave": "ctrl+grave_accent",

    "ctrl+@": "ctrl+space",           # 注意：保留 widget 侧的双语义，见主计划 §5

}

```

`keyproto.legacy` rules (replacing the original `editor_view/keys.py:49-86`, which has been migrated into `keyproto/legacy.py`):

- ctrl + `a-z` → `chr(ord-96)`; ctrl + `[ \ ] ^ _ ? /` → C0; ctrl + space → `\x00`;

- **ctrl + digit → `\x1b[<ord>;5u`** (consistent with `keymaps/base.py:110-113`, keeping the binding table self-consistent);

- ctrl + shift + letter → C0 (following the current state of `emulator.py:156-161`);

- alt + single char → `\x1b` + ch; alt + named key → `\x1b` + named sequence;

- Beyond expressive capability → `None` (**and log**, which is the key to "observable key dropping").

---

## 3. Key Design Decisions (including rejected approaches)

| # | Decision | Rationale | Rejected approach |
|---|---|---|---|
| D1 | **Split frames ourselves**: protocol frames are consumed first by `FrameSplitter`, the rest is passed through to `XTermParser` | Textual's parser doesn't recognize win32 `_` frames, and replays them as characters after 100ms as unknown sequences (`_xterm_parser.py:176-198,233-244`), producing stray keypresses | Directly `feed(all bytes)`, expecting Textual to parse |
| D2 | **canonical name + alias normalization**, not assuming names per platform | Measured: the same key has different names under Linux (flags=25, full CSI-u) vs Windows (flags=1, Win32 record); upstream renames also drift | Continue maintaining multiple "Textual name → bytes" mappings |
| D3 | **Protocol priority ordered by "residual risk": kitty first, win32-input-mode enabled in a controlled manner** | kitty is a **stack-based** protocol, and the spec requires the main/alternate screen to each hold an independent keyboard stack → a crash that misses a pop only affects the alternate screen, the **parent shell is naturally immune**; win32-input-mode is a **session-level private mode with no stack and no isolation**, so a missed `l` pollutes the parent shell sharing the same pty session. win32 carries more info (VK+Cs), but its risk is one level higher | ① "win32 unconditionally first" (putting the highest-residual-risk protocol on the default path); ② enabling both (duplicate events / uncertain priority) |
| D4 | **Copy and modify** the parent class's `start/stop_application_mode`, with "upstream implementation assumption assertions" attached | The parent class directly creates `win32.EventMonitor` in startup (`windows_driver.py:103-106`), so a single link cannot be replaced alone; Textual has no upper-bound constraint and is prone to drift | Monkey-patch the parent class's EventMonitor (more fragile) |
| D5 | Compensate size changes with **`GetConsoleScreenBufferInfo` polling** | The byte-stream path cannot get `WINDOW_BUFFER_SIZE_EVENT`; polling is merged with input wait, no hotspot when idle | Depend on Textual's resize logic (no source) |
| D6 | **Three-tier recovery + rescue command** | Protocol residue pollutes the user's shell and is the most severe failure mode | Only recover on the normal path |
| D7 | **Only take over input**; output/rendering/mouse/paste all reuse Textual | Minimize the refactor surface and keep it reversible | Build a complete driver from scratch |
| D8 | **Source tiers** (`OFF`/`STREAM`/`RECORD`), decided inside the driver, with runtime fallback | Taking over itself has a cost (size polling, upstream coupling, recovery risk); taking over without protocol benefit is pure liability; and "whether there is benefit" **can only be confirmed after having the byte stream** (chicken-and-egg) | ① choose driver class once based on `WT_SESSION`+kitty detection before `App.__init__`; ② take over unconditionally; ③ push protocol sequences from the RECORD source |
| D9 | **Reuse over copy**: the `RECORD` tier directly uses the upstream `win32.EventMonitor`; the subclass only does `super().start_application_mode()` + take over as needed | Replicated surface = drift surface; the value of `RECORD` is "exactly the same as today", rewriting it creates differences | Copy the entire parent class `start/stop_application_mode` (first-version plan) |

**D3 expanded: Windows protocol priority (from low to high residual risk)**

| Priority | Enable condition | backend | Residual risk and rationale |
|---|---|---|---|
| 1 | kitty query (`CSI ? u`) gets a reply (WT ≥ 1.25, kitty/WezTerm, etc.) | `kitty` (flags=25) | **Low**: alternate-screen keyboard stack isolation; even if a pop is missed, switching back to the main screen grants immunity |
| 2 | `--key-protocol=win32` explicitly specified; **or** kitty unavailable AND DECRQM confirms `?9001` usable AND P4b.5/P4b.6 recovery infrastructure is in place AND P0.6 measured conclusions allow | `win32_input` | **Medium**: no stack, no isolation, must rely on "marker self-healing + Ctrl handler" as a fallback |
| 3 | None of the above holds | `legacy` (`RECORD` tier) | **None** |

> **D3 calibration (2026-10-23, issue IKPTMH)**: The actual implementation of `YateWindowsDriver` follows

> the win32-input-mode at D3 priority 2, but the first version also pushed kitty (`CSI >1u`) simultaneously — exactly the D3

> rejected option ② "enabling both". After WezTerm responded to the kitty push and encoded per kitty, `alt+shift+p`

> (`CSI 112;4u`) fell into the frame-splitting path that did not yet contain kitty frames at the time, and was replayed as stray characters. Landing principle:

> **The Windows chord driver only enables win32-input-mode and does not push kitty**; `Win32FrameStream`

> still translates kitty CSI-u frames with ctrl/alt into the same frame model (catching the kitty residue from the previous session

> mode, i.e., the `u` terminator contract of P3.2). The `CSI ? u` query-style negotiation still belongs to P5 and is not implemented.

---

## 4. Strict Implementation Order (Phase 0–9, step-by-step checklist)

> **Rule**: Each step has a number `Px.y`; **do not enter the next Phase until all DoDs of the previous Phase are checked**. Parallel work within a Phase is allowed; cross-Phase inversion is forbidden (see §12).

### Phase 0 — Probes and fact solidification (prerequisite, zero intrusion)

- [ ] **P0.1** Add `tools/probe_keys.py`: default mode loops `ReadConsoleInputW`, printing each entry `(VK, Sc, Uc(hex), Kd, Cs(hex), Rc)`, plus "what Textual would name it" (reuse `textual._ansi_sequences.ANSI_SEQUENCES_KEYS`).

- [ ] **P0.2** `probe_keys.py --vt` mode: set `ENABLE_VIRTUAL_TERMINAL_INPUT`, send `\x1b[?9001h`, `os.read` raw bytes and hexdump (verify "what is actually received after enabling").

- [ ] **P0.3** Capture four key groups (`Ctrl+P` / `Ctrl+1` / `Ctrl+/` / `Ctrl+Q`) across four environments: WT 1.24, WT 1.25 preview, conhost(cmd), WezTerm.

- [ ] **P0.4** Verify two probing hypotheses: ① whether `CSI ? 9001 $p` (DECRQM) is replied by WT with `CSI ? 9001 ; 1 $y`; ② whether `CSI ? u` (kitty flags query) is replied. The conclusion determines P5's probing strategy.

- [ ] **P0.5** Solidify measured frames into `tests/fixtures/win32_input_frames.py` (`FRAMES: list[tuple[bytes, list[str]]]`), and write the environment/version in the file header.

- [ ] **P0.6** **Residue and recovery measurement** (determines the real level of R-H1 and the D3 default priority): in WT, send `\x1b[?9001h` then `taskkill /F` the process, observe whether the parent shell (pwsh/bash) starts receiving `CSI … _` garbage; control group: the consequence of kitty's `\x1b[>25u` missing a pop then exiting the alternate screen.

- [ ] **P0.7** Verify whether `SetConsoleCtrlHandler` can complete a small `os.write` under Ctrl+C / window close (CTRL_CLOSE_EVENT) (window close only has about a 5s window).

- **DoD**: Capture report + **residue/recovery measurement conclusion** (appended to §13 of this file) + fixture checked in.

- **Forbidden**: Do not modify yate's runtime behavior in this phase.

### Phase 1 — `KeyChord` model (pure function, no IO)

- [ ] **P1.1** Create `yate/keyproto/{__init__,model,aliases,legacy}.py`; implement `KeyChord`, `normalize()`, `to_legacy_bytes()`.

- [ ] **P1.2** Move the tables from `editor_view/keys.py` into `aliases.py`/`legacy.py` (**keep old functions as thin wrappers**, unchanged signatures, internal forwarding) → allow P2 to make incremental changes.

- [ ] **P1.3** Table-driven unit tests: `ctrl+underscore`/`ctrl+slash`/`ctrl+/`/`ctrl+_` → `ctrl+/`; `ctrl+1` → canonical `ctrl+1` and legacy `\x1b[49;5u`; `shift+1` → text `!`; `ctrl+shift+k` → `ctrl+shift+k`; unknown key → `None` (and the log is assertable).

- **DoD**: New tests all green; `pyright` 0 errors; **zero runtime behavior change** (old functions remain the only caller).

### Phase 2 — Name layer dispatch integration (original Plan A landing; **can be released independently as a bugfix**)

> 2026-09-26 calibration: P2.4 has been completed by the layering refactor (special cases migrated to `Editor.handle_key`); this Phase uses its calibrated anchors;

> The quick mitigation subset (the ctrl+/ part of P2.6 + guard tests) has been refined into an advance slice by `wt-keybinding-fix-plan.md`.

> The interfaces.py dependency in the original P2.2/P2.3 no longer exists — name layer integration is changed to **only extend `Editor` (L3) and keymap (L1)**,

> `YateApp` (L4) stays a pure forwarder (R1/R7 compliant).

- [ ] **P2.1** `yate/keymaps/base.py`: add canonical name index to `Keymap` (using `keyproto.aliases`' canonical + aliases); `lookup(key, name=None)`, `handle_key(ctx, key, name=None)`, `add_binding` registered synchronously.

- [ ] **P2.2** (originally interfaces.py:156 extended signature, file deleted) `yate/editor.py:634` extend signature `handle_raw_key(raw, name: str | None = None)`; call site `yate/editor.py:629-632` passes `event.key`.

- [x] **P2.3 (already moot, only one step remains, to be closed by P2.2)**: `Editor.handle_key` (`yate/editor.py:554`) natively holds `event.key` after refactor; `YateApp.on_key` (`yate/app.py:150-154`) needs no change.

- [x] **P2.4 (✅ completed by refactor, `9fa5ac8`)** `ctrl+shift+e`/`ctrl+1`/`ctrl+p` are already `event.key` branches in `yate/editor.py:618-626` + formal bindings in `vsc.py`/`vim.py`; **remaining work is only regression guarding** (see `wt-keybinding-fix-plan.md` SP2): vim-mode key swallowing no longer affects these three keys (branch precedes keymap dispatch).

- [ ] **P2.5** `yate/keymaps/vim.py:427-431` (normal tail) and `:185` (insert tail): unmapped **non-printable** keys return `False` to bubble up; add vim regression cases (note R10: after bubbling, `Editor.handle_key`'s `return False` → `YateApp.on_key` does not `stop`, single bubble path, no second dispatch).

- [ ] **P2.6** `yate/editor_term/emulator.py:143-144` add `/` (`0x1F`) to the ctrl mapping; merge `key_to_terminal` and `keyproto.legacy` into a shared kernel (forward after P1.2 lands). (**2026-09-28 check**: `legacy.py` currently only exports
   `event_to_raw()` / `textual_key_to_raw()`, **no** `to_legacy_bytes()`.)

- [ ] **P2.7** Unit tests: dispatch tests driven by real spelling (**not through `pilot.press` name synthesis**, feed real bytes via XTermParser → Editor.handle_key); `ctrl+@`/`ctrl+grave` dual-semantics regression test (`yate/editor.py:574-577`).

- [ ] **P2.8** Manual (`yate/resources/manual.zh.md` keybinding section) and CHANGELOG update.

- **DoD**: `Ctrl+/` works fully in WT/conhost/WezTerm/kitty; `Ctrl+P`/`Ctrl+1` work under vim; pytest+pyright all green.

- **Release point**: `v0.3.0-alpha` (pure bugfix, no protocol layer; lowest risk).

### Phase 3 — Protocol frame codec (pure function, not yet wired)

- [ ] **P3.1** `win32_input.py`: `decode_win32_frame()` + `VK_CODES`/`CTRL_STATE` from §2.2; unrecognized → `None` + log.

- [ ] **P3.2** `stream.py`: `FrameSplitter` (state machine: ground state / `ESC` / `CSI` / parameter buffer; terminators `_`→win32, `u`→kitty; parameters not matching grammar → **return the whole segment for passthrough**; buffer upper bound aligned with Textual's `_MAX_SEQUENCE_SEARCH_THRESHOLD=32` to prevent byte swallowing).

- [ ] **P3.3** `kitty.py`: `decode_kitty_frame()` + `kitty_push/pop/query`.

- [ ] **P3.4** Unit tests: assert canonical name per frame using the P0 fixture; `FrameSplitter` "frame/passthrough" splitting test (including half-frames across read boundaries).

- **DoD**: Pure-function tests all green; **no sequence has been sent yet** (terminal behavior is still exactly the same as P2).

### Phase 4a — `YateWindowsDriver` skeleton + RECORD source (first build the "today-equivalent" baseline)

- [ ] **P4a.1** `driver_windows.py`: `YateWindowsDriver(WindowsDriver)`, **inherit rather than copy the whole thing** (`super().start_application_mode()` completes output/mode/upstream-input-source initialization, then take over per source decision); add `_UPSTREAM_ASSUMPTIONS` structural assertions (whether the parent class still has `_event_thread`/`_writer_thread`/`_enable_mouse_support`); on failure → **automatically OFF (no takeover)** rather than crashing.

- [ ] **P4a.2** `RECORD` tier: **directly reuse the upstream `win32.EventMonitor`, zero reimplementation** (the semantics of RECORD is "exactly the same as today"). ⚠️ When stopping the upstream thread, **do not use `disable_input()`** — it would also turn off mouse support (`windows_driver.py:108-120`); only do `exit_event.set(); _event_thread.join(); exit_event.clear()`.

- [ ] **P4a.3** `yate/app.py:158` inject `driver_class`; do not inject when `--key-protocol off` (use the native driver).

- [ ] **P4a.4** Contract test: `FakeRecordReader` feeds fixed INPUT_RECORD → assert the event sequence is **event-by-event equivalent** to the native driver (this snapshot also serves as an "upstream drift alarm").

- **DoD**: Default behavior is **event-by-event identical** to today (no improvement in this phase); pytest all green.

- **Must not skip**: P4a is the baseline for comparison for all subsequent changes.

### Phase 4b — STREAM byte-stream source (the real takeover)

- [ ] **P4b.1** Input thread: `wait_for_handles([stdin], 100)` + `os.read(fd, 1024)`; `reader_factory` injectable (use `FakeReader` in tests).

- [ ] **P4b.2** Byte stream → `FrameSplitter` → (this phase only does passthrough) `XTermParser`; `process_message` unchanged.

- [ ] **P4b.3** Size changes: **prefer reusing Textual's in-band resize** (just passthrough `\x1b[48;…t` to `XTermParser`, provided `CSI ? 2048` probing succeeds); `GetConsoleScreenBufferInfo` polling is only a fallback.

- [ ] **P4b.4** **Handover order**: start the new source thread first → then stop the upstream record thread (eliminate the key-drop window of R-H8).

- [ ] **P4b.5** Recovery infrastructure (corresponds to main plan §6.2 R-H1):
  - `restore_terminal_best_effort()` is idempotent; the shutdown sequence is **written directly to fd** (`os.write(1, b"\x1b[?9001l\x1b[<u")`), **not relying on WriterThread**;
  - integrate the **five orthogonal entry points** of §5.3 (`stop` / `finally` / `atexit` / excepthook / **`SetConsoleCtrlHandler`**);
  - after recovery, **read back and verify** `GetConsoleMode`; on failure, write a log + hint `--reset-terminal`.

- [ ] **P4b.6** **Cross-process self-healing**: on successful negotiation, write `~/.yate/data/terminal-state.json` (pid, sent sequences, original console mode value, timestamp); delete on normal exit; **if residue is found at startup → send a conservative recovery sequence first before continuing** (covers SIGKILL/native crash).

- [ ] **P4b.7** Equivalence test: feed the STREAM source "legacy bytes of a non-protocol terminal" and assert the **same result** as the RECORD source (proving the frame splitter does not swallow bytes).

- **DoD**: The STREAM passthrough path is semantically equivalent to the RECORD baseline; the `--key-protocol off` escape hatch is usable; the terminal is clean after all five exit paths (normal/uncaught/Ctrl+C/window close/forced kill).

### Phase 5 — Source policy + negotiation state machine + runtime fallback

- [ ] **P5.1** `SourcePolicy.decide(...)` (see §3 D8): inputs = CLI/yaterc/env `key_protocol`, whether `GetConsoleMode(stdin)` succeeds, environment capability table (`WT_SESSION`, `ConEmuANSI`, `TERM_PROGRAM`, `WEZTERM_*`, `KITTY_WINDOW_ID`, `VTE_VERSION`, `LC_TERMINAL`); output = `OFF | STREAM | RECORD`.
  - **Decision location**: inside the driver's `start_application_mode`, **not** choosing the driver class before `App.__init__`.

- [ ] **P5.2** Protocol negotiation (STREAM only): `KeyProtocolState(source, backend, flags, detected, last_frames)`; the probing strategy is chosen per P0.4 conclusion, one of two:
  - DECRQM available: send `CSI ? 9001 $p`, wait for `CSI ? 9001 ; 1 $y` → confirmed;
  - Otherwise: **harmless enable + observe** (`CSI ? 9001 h`, confirm if an `_` frame appears within 300ms, while keeping the legacy path).

- [ ] **P5.3** Implement strict enable/disable order (§5 table); **the RECORD tier must not send any protocol sequence**.

- [ ] **P5.4** Runtime fallback: STREAM fails to parse N consecutive frames, or neither frame nor valid byte appears within 300ms → `_switch_source(RECORD)` (stop thread → restore console mode → start record thread), reason written to status and log. **When the user explicitly forces (`--key-protocol=win32/kitty`), do not auto-downgrade, only warn**.

- [ ] **P5.5** `cli.py` add `--key-protocol {auto,win32,kitty,off}`, `--reset-terminal`; `config.py` (`_KNOWN_OPTIONS:48-51`, `YateConfig:77-110`, validation area) add `key_protocol`.

- [ ] **P5.6** Three unit-test groups: ① source decision table (including stdin non-console → `OFF`/`RECORD`); ② state transitions (confirm win32 / timeout downgrade / kitty reply / no reply / off / forced mode no downgrade); ③ fallback switch drops no keys, leaves no residue.

- [ ] **P5.7** Real-device verification of four tiers: WT 1.25 (expect `STREAM+win32`), WT 1.24 (expect `STREAM+kitty(unconfirmed)` or `RECORD`), conhost (expect `RECORD`/`OFF`), `yate < file` (expect `OFF`, native driver).

- **DoD**: The four tiers `--key-protocol off|win32|kitty|auto` behave predictably and observably; `--reset-terminal` can recover the terminal from a "protocol residue" state.

### Phase 6 — Event synthesis closed loop (real fix)

- [ ] **P6.1** `FrameSplitter` frame → `KeyChord` → `events.Key(chord.key_name, chord.text)` → `process_message`.

- [ ] **P6.2** Batch-level deduplication: if a `read` contains protocol frames, the same batch no longer lets same-named legacy bytes go through `XTermParser` (prevent double-trigger).

- [ ] **P6.3** Equivalence of `ctrl+@`/`ctrl+grave` dual semantics under the protocol path (win32 `Vk=0xC0 + ctrl` → `ctrl+grave_accent`; `Vk=0x20 + ctrl` → `ctrl+space`) regression.

- [ ] **P6.4** Integrated terminal panel: when the panel is focused, chord → `legacy.to_legacy_bytes` → PTY (`terminal.py:189-208`); `shift+pageup/pagedown` behavior unchanged.

- [ ] **P6.5** Real-device acceptance matrix (§7 table).

- **DoD**: Under WT, `Ctrl+1`, `Ctrl+/`, `Ctrl+;`, `Ctrl+Shift+Letter` are all usable with correct semantics; no duplicate triggering; both vim/vsc keymaps pass.

- **Release point**: `v0.3.0-beta` (real Windows fix).

### Phase 7 — Observability and feature-ization

- [ ] **P7.1** `:keys` overlay: current backend/flags, the most recent N entries `(raw frame → canonical → matched binding)`; when `YATE_DEBUG_KEYS=1`, also write `~/.yate/data/keys.log`.

- [ ] **P7.2** `diagnostics.py` (`sections:84-97`, `_section_terminal:193-207`) add a `[keyboard]` section.

- [ ] **P7.3** Improve `--reset-terminal` (send `\x1b[?9001l\x1b[<u\x1b[?1049l\x1b[?25h`, without starting the App).

- [ ] **P7.4** Extend API docs: `api.bind_key` accepts canonical names (`services/extensions.py:242-266`).

- **DoD**: Users can locate on their own "what a given key actually turned into".

### Phase 8 — Cross-platform alignment (can be parallel to P7, but must be after P6)

- [ ] **P8.1** Linux/macOS: do not change the driver, only integrate `KeyChord` normalization into dispatch (Textual's kitty push already exists, `linux_driver.py:285-292`).

- [ ] **P8.2** Regression: Linux behavior zero change (including the tmux scenario: should naturally downgrade when `extended-keys` is missing).

- [ ] **P8.3** (optional) `xterm modifyOtherKeys` backend (macOS Terminal / iTerm2), does not block release.

### Phase 9 — Release cleanup

- [ ] **P9.1** Manual adds a "Windows Terminal keys and protocols" section (including WT reserved-key list, `--key-protocol`, `--reset-terminal`, "what to do when the terminal is messed up").

- [ ] **P9.2** `python -m tools.changelog` generates a bilingual CHANGELOG.

- [ ] **P9.3** Version and migration notes: default `auto`, fallback path, known unsupported list.

- [ ] **P9.4** Update `.trae/issues/issues.md:171` and the main plan status.

---

## 5. Terminal Sequence Ordering Specification (strict)

### 5.1 Enable (`start_application_mode`, strictly in this order)

| # | Action | Note |
|---|---|---|
| 1 | Record `get_console_mode(stdin)` / `(stdout)` | For recovery comparison |
| 2 | stdout `|= ENABLE_VIRTUAL_TERMINAL_PROCESSING` | Consistent with Textual (`win32.py:176-178`) |
| 3 | stdin `= ENABLE_VIRTUAL_TERMINAL_INPUT` | Required by STREAM; under RECORD, consistent with Textual's current state (`win32.py:179`) |
| 4 | Start WriterThread | All subsequent writes go through it |
| 5 | `\x1b[?1049h` (alternate screen) | **Must precede protocol push** |
| 6 | `\x1b[?25l`, `\x1b[?1004h`, mouse `1000/1003/1015/1006h`, `\x1b[?2004h` | Reuse parent class |
| 7 | **Start input thread** | Must precede step 8, otherwise probe replies will be lost |
| 8 | **Source decision** (`OFF`/`STREAM`/`RECORD`) → protocol negotiation and enabling only when STREAM (win32 → kitty → legacy downgrade) | §6 state machine; the RECORD tier stops here, sends no protocol sequence |
| 9 | First render | Triggered by the App's normal flow |

### 5.2 Disable (`stop_application_mode`, strict reverse order)

| # | Action | Note |
|---|---|---|
| 1 | `\x1b[?2004l` (disable paste) | Avoid subsequent bytes being treated as paste |
| 2 | Stop input thread and join | Ensure no frame is still being processed |
| 3 | Protocol close: win32 → `\x1b[?9001l`; kitty → `\x1b[<u` | **Must be before leaving the alternate screen** (kitty stack semantics); **write directly to fd (`os.write(1, …)`) and flush immediately, bypassing the possibly already-stopped WriterThread** |
| 4 | Mouse `1000/1003/1015/1006l` | |
| 5 | `\x1b[?1004l` | |
| 6 | `\x1b[?1049l` + `\x1b[?25h` | |
| 7 | flush | |
| 8 | Restore stdin/stdout console mode (original values) | Corresponds to steps 1-3; after restore, **read back and verify** `GetConsoleMode`, warn on failure and hint `--reset-terminal` |
| 9 | atexit second fallback (idempotent) | See 5.3 |

### 5.3 Exception paths (must be orthogonal: not dependent on the same assumption)

| Scenario | Handling | Mechanism relied upon |
|---|---|---|
| Python uncaught exception | The excepthook in `yate/crash.py:85-102` calls `restore_terminal_best_effort()` **before** writing the log | Python exception hook |
| `finally` (App.run exit) | Same as 5.2 (idempotent, safe to call repeatedly) | Control flow |
| Normal exit | 5.2 + `atexit` second fallback (idempotent) | `atexit` |
| Ctrl+C / Ctrl+Break / window close / logoff / shutdown | **`SetConsoleCtrlHandler`** writes the close sequence directly in the callback (returns FALSE to let the default chain continue) | Windows console event |
| Process force-killed / native crash (SIGKILL equivalent) | Cannot clean up on the spot → **residue marker + self-heal on next startup** + `yate --reset-terminal` | Disk state + user action |
| Recovery fails halfway | try/except per step, ensure subsequent steps continue; write log on failure | Defensive recovery |

---

## 6. Negotiation State Machine

The state is **two-dimensional**: `source ∈ {OFF, RECORD, STREAM}` × `backend ∈ {legacy, win32_input, kitty}`.

**Source decision (before all protocol actions)**

| Condition | source | Note |
|---|---|---|
| `--key-protocol off` / env `YATE_KEY_PROTOCOL=off` | `OFF` | Do not inject custom driver, use Textual native driver |
| `GetConsoleMode(stdin)` fails (input redirected/piped) | `OFF` | Cannot do byte stream, fall back to native |
| `auto` + `WT_SESSION` exists | `STREAM` | Per D3 priority: try **kitty** first, then consider controlled enabling of win32 |
| User explicitly `--key-protocol=win32` / `=kitty` | `STREAM` | Skip probing and use directly; only warn, do not auto-downgrade |
| `auto` + no capability signal (old conhost / unknown terminal) | `RECORD` | Equivalent to today's behavior, no benefitless takeover |

**Negotiation and fallback (STREAM only)**

| source | Event | Action | Next state |
|---|---|---|---|
| STREAM/legacy | Startup | **Try kitty first (D3 priority 1)**: send `CSI ? u` + push `CSI > 25u` | probing(kitty) |
| probing(kitty) | Receive `CSI ? <flags> u` | Record flags | STREAM/kitty |
| probing(kitty) | No reply within 150ms | Keep push (harmless) but mark `detected=False`; **try win32 only if P0.6 measurement allows and recovery infrastructure is in place** | STREAM/kitty(unconfirmed) or probing(win32) |
| probing(win32) | Send `CSI ? 9001 $p`, receive `CSI ? 9001 ; 1 $y`, or receive the first `_` frame | Mark confirmed | STREAM/win32_input |
| probing(win32) | 300ms timeout and no frame | Roll back with `CSI ? 9001 l` | RECORD/legacy |
| STREAM/* | `--key-protocol=win32/kitty` explicitly forced | Skip probing and use directly | Corresponding backend |
| STREAM/* | Receive unparseable `_` frame | Count + log; N consecutive times → `_switch_source(RECORD)` | RECORD/legacy |
| STREAM/* | Runtime 300ms with no valid byte and no frame | `_switch_source(RECORD)` (except user-forced mode, only warn) | RECORD/legacy |
| RECORD/* | User runs `:set key_protocol=win32` mid-session (if implemented) | Rebuild thread and upgrade to STREAM | STREAM/* |

> **Fallback safety**: `_switch_source` must "stop thread → restore console mode → start another source thread", dropping no keys during the process (use a short-lived buffer); the protocol close sequence must be sent after stopping the thread and before leaving the alternate screen (§5.2).

Timeout values are centralized in `negotiate.py` (`PROBE_TIMEOUT = 0.15`, `WIN32_OBSERVE_TIMEOUT = 0.3`) for easy test injection.

---

## 7. Test Plan

| Layer | Content | Location |
|---|---|---|
| Unit | `KeyChord`/alias/legacy byte table-driven; win32/kitty frame decode; `FrameSplitter` boundaries (half-frame, illegal params, double ESC) | `tests/test_keyproto_model.py`, `test_keyproto_frames.py` |
| Unit | Negotiation state machine (inject fake responses and fake clock) | `tests/test_keyproto_negotiate.py` |
| Injection integration | `FakeRecordReader` (RECORD baseline) and `FakeReader` (STREAM) → `YateWindowsDriver` → assert Key events and binding hits | `tests/test_keyproto_driver.py` |
| Equivalence | ① RECORD source vs Textual native driver **event-by-event equivalent**; ② STREAM source fed legacy bytes vs RECORD source **same result**; ③ stdin non-console / no protocol → no takeover | Same as above |
| Source switching | `STREAM→RECORD→STREAM` round-trip: no key drop, no protocol residue, correct state and log; user-forced mode does not auto-downgrade | `tests/test_keyproto_source.py` |
| Recovery (orthogonal) | Terminal clean after five exit paths (normal / uncaught / Ctrl+C / window close / forced kill); **residue marker triggers self-heal on next startup** | `tests/test_keyproto_recovery.py` + manual |
| Contract/drift | Upstream INPUT_RECORD ↔ event sequence snapshot; CI adds a "latest textual" job, alarms on drift | Same as injection integration |
| Dedup | 5ms time-window dedup + `dup suppressed` count (normally 0; injectable for verification on abnormal paths) | `tests/test_keyproto_driver.py` |
| pilot | **Only covers the name layer** (synthesized Textual names); comment makes clear "cannot test the terminal byte layer" | `tests/test_app_textual.py` |
| Regression | `ctrl+@`/`ctrl+grave` dual semantics, vim bubbling, integrated terminal keys, `ctrl+w` chord | Existing test files |
| Manual matrix | WT 1.24 / WT 1.25 preview / conhost / PowerShell / cmd / WezTerm / (Linux) kitty + tmux | `§7.1` |
| Crash matrix | Normal exit / `raise` / `taskkill /F` / faulthandler native crash → check terminal state and `--reset-terminal` | Manual |

### 7.1 Manual Acceptance Matrix

| Environment | Expected backend | `Ctrl+1` | `Ctrl+/` | `Ctrl+;` | `Ctrl+Shift+K` |
|---|---|---|---|---|---|
| WT 1.25 preview | win32 | ✅ | ✅ | ✅ | ❌ (WT reserved) |
| WT 1.24 | kitty(unconfirmed) or legacy | ⚠️ depends on kitty taking effect | ✅ | ⚠️ | ❌ |
| conhost / cmd | legacy | ❌ (platform ceiling, `--diag` explicitly hints) | ✅ | ❌ | ✅ |
| WezTerm | kitty | ✅ | ✅ | ✅ | ✅ |
| Linux kitty / tmux | kitty / legacy | ✅ / depends on tmux | ✅ | ✅ | ✅ |

---

## 8. Compatibility and Upstream Drift

- `pyproject.toml:13` is currently `textual>=8.0` (no upper bound). This plan introduces a dependency on Textual's internal implementation (`WindowsDriver.start_application_mode` structure, `win32.enable_application_mode`, `XTermParser.feed`, `events.Key`); it is recommended to **tighten it to `textual>=8.0,<9` in the same P4**, and write an "upstream implementation assumptions" comment + runtime assertion at the top of `driver_windows.py`.

- Assertion failure / `ImportError` → automatically downgrade to the native `WindowsDriver` + show a one-time hint in the message bar (does not block startup).

- If Textual itself supports win32-input-mode in the future, then P4/P5 can be retired entirely — leave a `# retire-when: textual supports win32-input-mode` marker in the code.

---

## 9. Effort Estimate and Milestones

| Phase | Person-days | Main uncertainty | Release point |
|---|---|---|---|
| P0 | 1 | Capture environment; residue/recovery measurement (P0.6/P0.7) | — |
| P1 | 1 | Alias boundaries (shift/text rules) | — |
| P2 | 1.5 | `ctrl+@` dual-semantics regression | **v0.3.0-alpha** |
| P3 | 1.5 | `_MAX_SEQUENCE_SEARCH_THRESHOLD` alignment, half-frame | — |
| P4a | 1.5 | Upstream assertions, contract snapshot | — |
| P4b | 2.5 | Recovery infrastructure (Ctrl handler + residue self-heal), handover order, size | — |
| P5 | 2 | Source decision table, protocol priority (depends on P0.4/P0.6 conclusions), runtime fallback | — |
| P6 | 2 | ConPTY round-trip loss, double-trigger | **v0.3.0-beta** |
| P7 | 1 | — | ✅ |
| P8 | 1 | tmux downgrade | ✅ |
| P9 | 0.5 | — | **v0.3.0** |
| **Total** | **≈16 person-days** | +3 vs first version: RECORD baseline (P4a), source policy/fallback (P5), recovery infrastructure and measurement (P4b.5/6 + P0.6/7) | 2 intermediate release points |

---

## 10. Risk Register (protocol-layer perspective; level definitions see main plan §6.2)

### 10.1 Risk Reduction Means Classification (landing points of this plan)

| Means | Manifestation in this plan |
|---|---|
| **Eliminate** | kitty first (alternate-screen stack isolation); `RECORD`/`OFF` tiers send no protocol sequence; no takeover without benefit |
| **Isolate** | Source tiers + runtime fallback; only switch event source after confirmation; panel path only does legacy translation |
| **Self-heal (must be orthogonal)** | `stop` / `finally` / `atexit` / `SetConsoleCtrlHandler` / **cross-process residue self-heal** / `--reset-terminal` |
| **Reuse** | `RECORD` tier directly uses the upstream `EventMonitor`; output/mouse/paste all reuse Textual |
| **Observable** | `:keys`, `[keyboard]` diag, `dup suppressed` and "parse failure" counts |

### 10.2 Register

| ID | Risk | Trigger signal | Immediate action | Stronger means added in this version |
|---|---|---|---|---|
| R-H1 | Terminal state not restored | User reports "keys in shell become `CSI … _`" | `yate --reset-terminal`; check §5.2/§5.3 | kitty first (eliminate); **residue marker + next-startup self-heal** (covers SIGKILL); **Ctrl handler** (covers window close) |
| R-H2 | Self-built driver drops events | Mouse/size/paste anomalies | `--key-protocol off` back to native for diagnosis | `RECORD` tier **reuses upstream (zero reimplementation)**; STREAM tier accepted per capability equivalence checklist |
| R-H3 | Double trigger | One keypress, two actions | Check P6.2 batch judgment | **5ms time-window dedup + `dup suppressed` count** (silent → observable) |
| R-H4 | Upstream drift | Assertion failure / import exception | Auto OFF + tighten version upper bound | **Contract snapshot + CI "latest textual" job** (detect early instead of waiting for user reports) |
| R-H5 | Frame format differs from assumption | P0 fixture inconsistent with §2.2 table | **Update the table based on measurement**, do not modify the fixture in reverse | P0.6/P0.7 also include "residue and recovery" in the fact list |
| R-H7 | Panel semantics drift | nvim/subprogram key anomalies in panel | Record and disable protocol forwarding | Panel only does legacy translation; emulator `?9001h` only recorded, not implemented |
| R-H8 | Handover key drop | Keys fail at startup moment | Check P4b.4 order | **Start new source first, then stop old source** |
| R-H9 | Environment misjudgment | SSH→Windows / WSL / VS Code terminal anomaly | `--key-protocol off` | Conservative default (no `WT_SESSION` → `RECORD`/`OFF`) |
| R-H10 | Forced mode but terminal unsupported | Extra keys unavailable (legacy still usable) | No action needed | Consecutive parse-failure count; forced mode only warns |

> Trigger signals and counts are uniformly exposed via `:keys` / `YATE_DEBUG_KEYS` / `--diag [keyboard]`, ensuring "downgrade" is always visible.

---

## 11. Ordering Forbidden List (must follow)

1. **Forbidden** to enter P4 before P1/P2 complete: the protocol layer would decode frames into canonical names, but the name layer has no index → the keys obtained are unrecognizable by anyone (equivalent to wasted work).

2. **Forbidden** to send `\x1b[?9001h` before P3 completes: you would receive unparseable frames, and user keystrokes become garbage (this is the only operation that could be "worse than now").

3. **Forbidden** to treat the `CTRL_STATE`/`VK_CODES` assumptions as facts: P0 packet capture is the only authority; when the table conflicts with measurement, defer to measurement.

4. **Forbidden** to change the relative order of sequences in §5 (especially `kitty pop` must be before leaving the alternate screen; the input thread must precede the probing sequence).

5. **Forbidden** to delete the legacy path before P6: at any stage the downgrade path "protocol unavailable → traditional bytes" must be retained.

6. **Forbidden** to replace the input thread without a regression baseline (the event-by-event equivalence test of P4a.4); **P4a must precede P4b**.

7. **Forbidden** to place the "source decision" before `App.__init__` (one-shot, uncorrectable); the decision must be made by the driver inside `start_application_mode`, and support `STREAM→RECORD` runtime fallback.

8. **Forbidden** to send any protocol sequence (including probing sequences) in the `RECORD` tier: it brings no benefit and introduces "residue" risk.

9. **Forbidden** to let "does the terminal support kitty" be the only criterion: the criterion is "**whether VK/modifier keys can be delivered to us**", not the terminal's capability list.

10. **Forbidden** to put win32-input-mode at default priority 1: it is a **stackless, no-alternate-screen-isolation** session-level mode; recovery infrastructure (P4b.5/P4b.6) must land first and P0.6 measurement must allow it (D3).

11. **Forbidden** to use `disable_input()` to stop the upstream input source — it would also turn off mouse support (`windows_driver.py:108-120`).

12. **Forbidden** to let multiple layers of recovery depend on the same assumption: any new terminal-state change must be registered in at least two **different** mechanisms of §5.3.

13. **Forbidden** to let protocol residue degenerate into "only option is to restart the terminal": there must be all three paths of "immediate recovery + next-startup self-heal + manual rescue".

---

## 12. Appendix: Skeleton Pseudocode

```python

# yate/keyproto/driver_windows.py

class YateWindowsDriver(WindowsDriver):

    # Upstream assumptions (textual 8.x): see _UPSTREAM_ASSUMPTIONS check.

    def __init__(self, app, *, reader_factory=None, **kw):

        super().__init__(app, **kw)

        self._reader_factory = reader_factory or _console_byte_reader

        self._splitter = FrameSplitter()

        self._protocol: KeyProtocolNegotiator | None = None



    def start_application_mode(self) -> None:      # 5.1 的顺序

        ...

        self._input_thread.start()                 # 7

        self._source = SourcePolicy.decide(self._options)   # 8a：OFF / STREAM / RECORD

        if self._source is Source.STREAM:

            self._protocol = KeyProtocolNegotiator(self.write, self.flush)

            self._protocol.negotiate()                      # 8b



    def stop_application_mode(self) -> None:       # 5.2 的顺序（幂等）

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

            self._poll_size()          # D5：尺寸轮询与输入等待合并

```

```python

# yate/keyproto/stream.py（分帧器要点）

class FrameSplitter:

    _LIMIT = 32                       # 与 Textual 的搜索阈值对齐

    def feed(self, data: str) -> tuple[list[KeyChord], str]:

        """返回 (协议帧, 需要交给 XTermParser 的透传字符串)。



        规则：仅当 ESC '[' 起、以 '_' 或 'u' 结束且参数符合语法时才算协议帧；

        参数非法或缓冲超限 → 整段交还透传（宁可让它走 legacy 路径，也不吞字节）。

        """

```
