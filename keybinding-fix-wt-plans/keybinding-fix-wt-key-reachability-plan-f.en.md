# Plan B v2 — Keybinding Reachability Refactor + Windows Input Channel (resequenced after real-device verification)

> **Implementation status**: ↩️ Superseded — 2026-10-05 full audit: root-cause hypothesis falsified by probe; superseded by `keybinding-fix-wt-steps-plan-g.md` in the same directory.

> ℹ️ This plan is **superseded** and kept only as historical record; defer to the current source specified above.

> **(2026-09-28 audit note: The root-cause hypothesis in §1 of this document (§1.2 global branch unreachable / §1.3 vim normal key-swallow)**

> **has been falsified by the `_probe_vim.py` probe; A1/A2 were not executed per this document; scheduling is**

> **superseded by [keybinding-fix-wt-steps-plan-g.md](keybinding-fit-wt-steps-plan-g.md) — see the "superseded" note and execution-status table at the head of that file. This document is retained as a historical derivation.)**

> **(Audit note 2: The "architecture guard 13 cases" (§A1 acceptance, §four self-check) were measured as 20 cases in practice.)**

> **(2026-10-01 final-state note: The Phase A and Phase B bodies were executed per [keybinding-fix-wt-steps-plan-g.md](keybinding-fix-wt-steps-plan-g.md) (PB1–PB6 ✅); only the PB5 real-device matrix manual retest remains; this document is frozen as "historical derivation superseded by steps-plan-g".)**

> Trigger: 2026-09-26 real-device verification result — **under vim keymap only ctrl+q recovered; ctrl+p / ctrl+/ still fail** (ctrl+1 failing is expected)

> Prerequisite docs: `../win-keybinding-plan.md` (Plan B decision), `../win-keybinding-protocol-plan.md` (old implementation schedule, resequenced here),

> `../wt-keybinding-fix-plan.md` (stop-gap slice, partially effective), `overview.md` (SP1–SP5 execution records)

---

## I. Real-Device Verification Results and New Root Cause

### 1.1 Measured Results (user feedback, vim keymap)

| Key | vsc (inferred/existing) | vim (measured this time) | SP1–SP3 expected | Conclusion |
|---|---|---|---|---|
| ctrl+q | ✅ (`\x11` raw binding) | ✅ **fixed** | ✅ | only one fixed as expected |
| ctrl+p | ✅ (`\x10` raw binding) | ❌ **still fails** | ✅ | stop-gap did not cover vim |
| ctrl+/ | ✅ | ❌ **still fails** | ✅ | same as above (await detailed evidence) |
| ctrl+1 | ❌ | ❌ | expected to fail | unchanged, only Plan B is a full fix |

### 1.2 New Root Cause: Global branch sits at the tail of bubbling, unreachable when editor is focused (primary cause)

Actual event flow (opposite to the refactor-time assumption):

```mermaid

flowchart TD

    K[keypress] --> FOCUSED[Textual: focused widget has priority]

    FOCUSED --> EV["EditorView.on_key<br/>(editor_view/editor.py:257-259)"]

    EV -->|"dispatch_key(event)<br/>consumed by vim/vsc keymap?"| STOP["event.stop() + prevent_default()<br/>—— unconditional, whether consumed or not"]

    STOP --> END1[flow ends]

    EV -. only when focus is not on EditorView .-> APP["YateApp.on_key (app.py:150-153)<br/>→ Editor.handle_key(event)"]

    APP --> BRANCH["event.key global branch<br/>ctrl+p / ctrl+1 / ctrl+shift+e<br/>(editor.py:618-626)"]

    BRANCH --> DEAD["= dead code when editor is focused"]

```

- [editor_view/editor.py:257-259](../../../yate/editor_view/editor.py): after `dispatch_key(event)` it unconditionally `event.stop()` (docstring claims to prevent double dispatch);

- Therefore the `ctrl+p` / `ctrl+1` / `ctrl+shift+e` branches of `Editor.handle_key` are **only reachable when focus is on a non-editor widget such as the explorer**;

- keymap layer: vim has no `\x10` binding and the normal/insert tail swallows keys (`vim.py:427-431` / `:185`) → under vim ctrl+p is doomed; vsc has `\x10` → alive. ctrl+q has an outlet under both keymaps → matches the user's measured result "only ctrl+q fixed";

- SP2's pilot guard did not catch it: `pilot.press("ctrl+p")` under vsc keymap goes through the keymap raw path rather than the global branch, so commenting out the global-branch guard still went green during the reverse drill (mistakenly judged as drill passing at the time) — a guard design flaw, see Phase A3.

### 1.3 Secondary Cause: vim normal mode swallows keys bypassing the bindings table (confirmed, direct death cause of ctrl+/)

[vim.py:425-430](../../../yate/keymaps/vim.py): `_handle_normal` tail `# swallow unmapped normal keys → return True`,

only checks `_extension_binding`, **never checks the bindings table** — `KeyBinding("\x1f", "toggle_keymap")` (`vim.py:113`)

will never be matched in normal mode (insert mode `vim.py:123` explicitly handles `\x1f`, so it passes).

Conclusion: after SP1 fixed `event_to_raw`, **vsc keymap's ctrl+/ should already be recovered** (vsc dispatch checks the table); under vim it dies in this section.

A2's fix is thus determined: before the normal-tail key-swallow, first check bindings by raw/key (see §A2 concretization).

### 1.4 Key Attribution (responsibility boundary of Phase A / B)

| Key | Death-cause layer | Can Phase A fully solve it | Basis |
|---|---|---|---|
| ctrl+p | dispatch layer (1.2) + vim no-binding swallow | **✅ yes** (all terminals) | WT delivers `\x10` (C0 encoding exists), A1 global-entry judgment does not depend on keymap |
| ctrl+/ | dispatch layer (1.2) + **vim normal swallow (1.3)** | **✅ yes** (all terminals, A1+A2) | vsc side SP1 already passes = driver does deliver `\x1f`; just fix vim-side swallow |
| ctrl+q / ctrl+w | none | ✅ already works | C0 encoding + outlets under both keymaps |
| ctrl+shift+e | **physical layer**: legacy terminal indistinguishable from `ctrl+e` (both `\x05`) | **❌ no** | distinction needs driver to read VK+modifiers (Phase B); if A-layer binds `ctrl+e` also to focus explorer it breaks vim semantics (scroll down) |
| ctrl+1 | **physical layer**: conhost has no C0 encoding + Textual win32 driver does not read `dwControlKeyState` | **❌ no** | modifier already lost before event reaches app, unrecoverable at app layer |
| alt+digit etc. | same as ctrl+1 | ❌ no | same as above |

### 1.5 Conclusion: Full solution = Phase A + Phase B, neither can be omitted serially

- **Phase A is the thorough fix of the dispatch architecture**: ctrl+p / ctrl+/ / all existing C0-encoded keys become available under both vim/vsc keymaps on all platforms — of the three keys reported in IKH1RA, two are fully fixed by it;

- **Phase B is the only solution at the physical layer**: keys like `ctrl+1`, `ctrl+e`/`ctrl+shift+e` distinction, `alt+digit` — where "modifier info is lost before reaching the app" — no app-layer approach can help; the Windows input channel must be rewritten (read `dwControlKeyState` / win32-input-mode / kitty CSI-u);

- The two are a **dependency, not an alternative**: B3's driver injection point depends on A1's event entry (the complete chord synthesized by the driver still must go through the new path "global-entry judgment → keymap");

- Execution order: A (can be released independently as v0.3.x) → B (v0.4.0). If you skip A and go straight to B, the vim swallow problem on the old dispatch chain remains, and the keys B synthesizes still die.

---

## II. Phase A — Global Chord Sinking (architecture fix, done first, independently releasable)

> Principle: each keypress is consumed at most once per layer; global chords are judged with priority at the **dispatch entry**, keymap only handles its own keys;

> does not touch the Textual driver, lowest risk. Expected to fix vim ctrl+p / ctrl+shift+e (likely also ctrl+/, subject to A2 evidence).

### A1 — Global chord check sinks into `EditorView.dispatch_key` entry

- **Input**: `yate/editor.py:554` (`Editor.handle_key`), `yate/editor_view/editor.py:250-259` (`on_key`/`dispatch_key`)

- **Changes**:

  1. `Editor` adds `handle_global_chord(key: str) -> bool`: migrate the existing three `event.key` branches `ctrl+shift+e` / `ctrl+1` / `ctrl+p` into it (L3 cross-collaborator operation, attribution compliant); `handle_key` keeps the bubble path calling it (non-editor-focus scenario unchanged).

  2. At the start of `EditorView.dispatch_key` (before keymap dispatch): `if self._editor_handle_global_chord(event.key): consumed=True` — via a construct-injected `Callable[[str], bool]` (R3: component does not import `yate.editor`, uses a concrete callback).

  3. `on_key` changed to **stop only on consumption**: `if self.dispatch_key(event): event.stop(); event.prevent_default()`; `dispatch_key` returns `bool`. Not consumed (keymap unmatched and not a global chord) → do not stop, bubble to `App.on_key` (`TOGGLE_KEYS` / `alt+shift+p` and other App-level responsibilities).

  4. **R10 double-dispatch guard**: keys already consumed by keymap must stop (guaranteed by A1.3); bubbling only happens when "no one consumed the key", and App-layer `handle_key` consumes the same event at most once internally — single path, no double execution.

- **Acceptance**: vim keymap + focus in editor: ctrl+p opens panel, ctrl+shift+e focuses file tree, ctrl+1 focuses editor (kitty terminal); vsc no regression; `tests/test_architecture.py` all 13 cases green.

- **Test**: rewrite `test_dispatch_guards.py` (see A3); full pytest + pyright.

### A2 — vim normal mode key-swallow fix (ctrl+/ death cause, already located, no further evidence needed)

- **Input**: [vim.py:425-430](../../../yate/keymaps/vim.py) (`_handle_normal` tail unconditional `return True`),

  `vim.py:113` (`KeyBinding("\x1f", "toggle_keymap")`), `vim.py:123` (insert mode explicitly handles `\x1f`)

- **Changes**: before the `_handle_normal` tail swallows keys, first check the bindings table (including `\x1f`) and extension bindings by key/raw:

  hit `toggle_keymap` → execute and `return True`; miss → keep swallowing (vim semantics unchanged).

  Review in sync whether `_handle_visual` / `_handle_visual_line` tails have the same problem, fix together.

- **Verification**: SP1's `event_to_raw("\x1f")` fix is already in (vsc side passes = driver definitely delivers `\x1f`),

  after this step completes the vim side, ctrl+/ passes under both keymaps; no extra real-device evidence needed, directly retest via real-device matrix.

- **Acceptance**: in vim normal mode press ctrl+/ to switch to vsc; vim unmapped keys (e.g. `<F9>` with no binding) behavior unchanged.

### A3 — Guard reconstruction (remedy for SP2 drill defect)

- **Input**: `tests/test_dispatch_guards.py`

- **Changes**:

  1. **Unit level**: directly construct `Editor` (headless, mimicking `tests/test_vim_keymap.py`'s fake editor mode) asserting `handle_global_chord("ctrl+p") is True` and `open_file_palette` is called — not dependent on event bubbling;

  2. **Integration level**: pilot guard explicitly sets **vim keymap** (switch via `handle_raw_key("\x1f")` after startup or specify at construction), place focus on `EditorView` then `press("ctrl+p")` asserting panel opens — only after A1 lands can this test go green, i.e. guard and fix take effect together;

  3. **Reverse drill redo**: comment out the ctrl+p line of `handle_global_chord` → both tests above must turn red → restore. **Drill result (red) must be recorded in the commit message**.

- **Acceptance**: `pytest tests/test_dispatch_guards.py -q` all green and drill reproduces red.

### A4 — Docs and wrap-up

- `keybinding-fix-wt-gates-matrix-plan-e.md` real-device matrix backfilled with Phase A post-retest results; `review.md` IKH1RA entry adds a "still failing under vim → Phase A" section; check-off status of this file; issue reply draft rewritten (explaining the two-layer root cause).

- **Releasable point**: `v0.3.1` (Phase A released as a standalone version, without driver changes).

---

## III. Phase B — Windows Input Channel Rewrite (Plan B main body, the only remaining reason is keys like ctrl+1)

> Resequenced from `win-keybinding-protocol-plan.md` (P0–P9), anchors calibrated per the layered refactor (see the 2026-09-26 calibration table at that file's head).

> Re-evaluate after Phase A lands: if all keys except ctrl+1 work under vim/vsc, Phase B's user value = `ctrl+1`/`alt+digit` etc.

> legacy-encoding-less keys + `:keys` troubleshooting panel; decide whether to start based on demand heat.

| Step | Content | Key anchor (post-refactor) | Acceptance |
|---|---|---|---|
| B1 | `yate/keyproto/` L0 subpackage: `KeyChord` (vk/modifier/char), `legacy.py` (C0 codec, absorbs the two tables of `editor_view/keys.py`), `aliases.py` (canonical name normalization) | new package, does not import yate upper layers | full unit coverage; pyright 0 |
| B2 | `YateWindowsDriver`: based on Textual `Win32Driver` subclass/copy retrofit, read `dwControlKeyState` to synthesize complete chord; probe whether terminal declares win32-input-mode (`CSI ... ; modifiers ; vk ; keydown-u`) | `textual/drivers/win32.py` as reference | under WT ctrl+1 event arrives and `event.key` naming is stable |
| B3 | Injection: `YateApp` class attribute `driver_class` (near `app.py:31`) + `App.get_driver` override; event enters existing dispatch (A1 entry), does not bypass R10 | `yate/app.py` | pilot full regression green |
| B4 | config `key_protocol = auto\|win32-input\|kitty\|legacy` (`yate/config.py:50` `_KNOWN_OPTIONS`) + manual + `:keys` panel (`yate/diagnostics.py`) | old plan P5/P7 | real-device matrix three items all ✅ including ctrl+1 |
| B5 | real-device matrix retest + release `v0.4.0` | — | — |

---

## IV. Architecture Compliance Self-Check (Phase A new code, item-by-item)

- [ ] Dependency direction: `EditorView` consumes global-chord judgment via `Callable[[str], bool]` callback (R3), does not import `yate.editor`; `Editor` does not reverse-import `editor_view` (L3→L2 existing construct-injection direction);

- [ ] State attribution: global-chord judgment is a "cross-collaborator operation" → `Editor` (L3), not in `EditorSession` (L1), not in component;

- [ ] No new `Protocol` / `TYPE_CHECKING` / `Any` (R2/R6); naming has no `*Host/*Ops/*Delegate`;

- [ ] R10 restatement revision: change to "**stop only on consumption**" semantics and sync `architecture-boundaries.md` (R10 original "unconsumed keys must not bubble" conflicts with this plan — unconsumed keys **must** bubble; what is forbidden is "consumed yet still bubbling causing double dispatch"; rule file updated together with A1 commit);

- [ ] pyright strict zero diagnostics; `tests/test_architecture.py` all 13 cases green.

## V. Risks and Rollback

- A1 touches the global keypress main path, large regression surface → A3 guard first (red) → A1 implementation (green) completed within a single commit; if problems, revert single commit;

- "Stop only on consumption" may let keys previously unconditionally swallowed by EditorView leak to the App layer producing new behavior (e.g. vim unmapped printable chars bubbling into App) → `dispatch_key` keeps swallowing printable chars (editor semantics), only **non-printable and unmapped** keys bubble; boundary written into A1 tests;

- If ctrl+/ evidence attributes to Phase B (driver-layer loss), Phase A acceptance standard is downgraded to "vsc/vim dual-keymap ctrl+p, ctrl+shift+e, ctrl+q all pass", ctrl+/ handed to B4 matrix.
