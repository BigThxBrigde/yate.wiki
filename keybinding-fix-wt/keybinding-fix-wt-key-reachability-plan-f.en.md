# Plan B v2 — Key Accessibility Refactoring + Windows Input Channel (Reordered After Real-Device Verification)

> Status: **Plan (pending implementation)**; supersedes the follow-up route of SP1–SP3 in `wt-keybinding-fix-plan.md`

> **(2026-09-28 verification note: The root-cause assumptions in §1 of this document (§1.2 global branch unreachable / §1.3 vim normal swallowing keys)**

> **have been disproven by the `_probe_vim.py` probe; A1/A2 were not executed per this document; the schedule has been replaced by**

> [keybinding-fix-wt-steps-plan-g.md](keybinding-fix-wt-steps-plan-g.md) — see the "supersedes" note and execution-status table at the head of that file. This document is retained as a historical derivation.)**

> **(Verification note 2: The "architecture guardian 13 cases" mentioned in the text (§A1 acceptance, §4 self-check) were actually measured as 20 cases.)**

> **(2026-10-01 final-state note: The bodies of Phase A and Phase B have been executed per [keybinding-fix-wt-steps-plan-g.md](keybinding-fix-wt-steps-plan-g.md) (PB1–PB6 ✅), with only the PB5 real-device matrix manual re-test remaining; this document is frozen as "historical derivation superseded by steps-plan-g".)**

> Trigger: 2026-09-26 real-device verification result — **under vim keymap only ctrl+q recovered, ctrl+p / ctrl+/ still fail** (ctrl+1 failing was expected)

> Prerequisite documents: `../win-keybinding-plan.md` (Plan B decision), `../win-keybinding-protocol-plan.md` (old implementation schedule, reordered here),

> `../wt-keybinding-fix-plan.md` (stopgap slice, partially effective), `overview.md` (SP1–SP5 execution records)



---



## I. Real-Device Verification Results and New Root Cause



### 1.1 Measured Results (User Feedback, vim keymap)



| Key | vsc (inferred/existing) | vim (this measurement) | SP1–SP3 Expected | Conclusion |
|---|---|---|---|---|
| ctrl+q | ✅ (`\x11` raw binding) | ✅ **fixed** | ✅ | Only key fixed as expected |
| ctrl+p | ✅ (`\x10` raw binding) | ❌ **still fails** | ✅ | Stopgap did not cover vim |
| ctrl+/ | ✅ | ❌ **still fails** | ✅ | Same as above (pending detailed evidence) |
| ctrl+1 | ❌ | ❌ | Expected failure | Unchanged, only Plan B fixes it root-and-branch |

### 1.2 New Root Cause: Global Branch at End of Bubble, Unreachable When Editor Focused (Primary Cause)



Actual event flow (opposite to the assumption made during refactoring):



```mermaid

flowchart TD

    K[按键] --> FOCUSED[Textual: 焦点 widget 优先]

    FOCUSED --> EV["EditorView.on_key<br/>(editor_view/editor.py:257-259)"]

    EV -->|"dispatch_key(event)<br/>vim/vsc keymap 消费?"| STOP["event.stop() + prevent_default()<br/>—— 无条件, 无论是否消费"]

    STOP --> END1[流程结束]

    EV -. 仅当焦点不在 EditorView .-> APP["YateApp.on_key (app.py:150-153)<br/>→ Editor.handle_key(event)"]

    APP --> BRANCH["event.key 全局分支<br/>ctrl+p / ctrl+1 / ctrl+shift+e<br/>(editor.py:618-626)"]

    BRANCH --> DEAD["编辑器聚焦时 = 死代码"]

```



- [editor_view/editor.py:257-259](../../../yate/editor_view/editor.py): after `dispatch_key(event)`, **unconditionally** `event.stop()` (docstring states it prevents re-dispatch);

- Therefore the `ctrl+p` / `ctrl+1` / `ctrl+shift+e` branches of `Editor.handle_key` are **only reachable when focus is on a non-editor widget such as the explorer**;

- Keymap layer: vim has no `\x10` binding and swallows keys at the normal/insert tail (`vim.py:427-431` / `:185`) → ctrl+p always dies under vim; vsc has `\x10` → alive. ctrl+q has an exit under both keymaps → matches the user's measurement "only ctrl+q fixed";

- SP2's pilot guard did not catch it: `pilot.press("ctrl+p")` under vsc keymap goes through the keymap raw path rather than the global branch; when the reverse drill commented out the global-branch guard it still went green (misjudged at the time as the drill passing) — a guard design flaw, see Phase A3.

### 1.3 Secondary Cause: vim normal Mode Swallows Keys Bypassing the bindings Table (Confirmed, Direct Cause of Death for ctrl+/)



[vim.py:425-430](../../../yate/keymaps/vim.py): `_handle_normal` tail `# swallow unmapped normal keys → return True`,

only checks `_extension_binding`, **never the bindings table** — `KeyBinding("\x1f", "toggle_keymap")` (`vim.py:113`)

will never be matched in normal mode (insert mode `vim.py:123` explicitly handles `\x1f` so it passes).

Inference: After SP1 fixed `event_to_raw`, **vsc keymap's ctrl+/ should already have recovered** (vsc dispatch checks the table); under vim it dies in this section.

A2's fix is thus determined: before the normal tail swallows keys, first look up bindings by raw/key (see §A2 concretization).

### 1.4 Per-Key Attribution (Responsibility Boundary of Phase A / B)



| Key | Layer of Death | Can Phase A Fully Solve | Basis |
|---|---|---|---|
| ctrl+p | Dispatch layer (1.2) + vim no-binding swallow | **✅ Yes** (all terminals) | WT delivers `\x10` (C0 encoding exists), A1 global-entry judgment does not depend on keymap |
| ctrl+/ | Dispatch layer (1.2) + **vim normal swallow (1.3)** | **✅ Yes** (all terminals, A1+A2) | vsc side already passes via SP1 = driver does deliver `\x1f`; just fix vim-side swallow |
| ctrl+q / ctrl+w | None | ✅ already passing | C0 encoding + exit under both keymaps |
| ctrl+shift+e | **Physical layer**: legacy terminal and `ctrl+e` are both `\x05`, indistinguishable | **❌ No** | Distinguishing requires driver to read VK+modifiers (Phase B); if A-layer also binds `ctrl+e` to focus explorer it breaks vim semantics (scroll down) |
| ctrl+1 | **Physical layer**: conhost has no C0 encoding + Textual win32 driver does not read `dwControlKeyState` | **❌ No** | Modifier key already lost before event reaches app, app layer cannot recover it |
| alt+digit etc. | same as ctrl+1 | ❌ No | same as above |

### 1.5 Conclusion: Thorough Fix = Phase A + Phase B, Serial, Neither Omissible



- **Phase A is the thorough fix of the dispatch architecture**: ctrl+p / ctrl+/ / all existing C0-encoded keys available across vim/vsc dual keymaps on all platforms — of the three keys reported by IKH1RA, two are root-fixed by it;

- **Phase B is the only solution at the physical layer**: keys like `ctrl+1`, `ctrl+e`/`ctrl+shift+e` distinction, `alt+digit` — where "modifier-key info is lost before reaching the app" — no app-layer approach can help; the Windows input channel must be rewritten (read `dwControlKeyState` / win32-input-mode / kitty CSI-u);

- The two are a **dependency relationship, not a substitution**: B3's driver injection point depends on A1's event entry (the complete chord synthesized by the driver must still go through the new link "global-entry judgment → keymap");

- Execution order: A (independently releasable as v0.3.x) → B (v0.4.0). Skipping A to do B directly leaves the vim swallow issue on the old dispatch chain intact, and the keys B synthesizes will still die.



---



## II. Phase A — Global Chord Sinking (Architecture Fix, First, Independently Releasable)



> Principle: each keypress is consumed at most once per layer; global chord is judged with priority at the **dispatch entry**, keymap only handles its own keys;

> does not touch the Textual driver, lowest risk. Expected to fix ctrl+p / ctrl+shift+e under vim (likely including ctrl+/, subject to A2 evidence).

### A1 — Global Chord Check Sunk to `EditorView.dispatch_key` Entry



- **Input**: `yate/editor.py:554` (`Editor.handle_key`), `yate/editor_view/editor.py:250-259` (`on_key`/`dispatch_key`)

- **Changes**:

  1. `Editor` adds `handle_global_chord(key: str) -> bool`: migrate the existing three `event.key` branches `ctrl+shift+e` / `ctrl+1` / `ctrl+p` into it (L3 cross-collaborator operation, attribution compliant); `handle_key` keeps calling it via the bubble path (non-editor-focus scenarios unchanged).

  2. At the start of `EditorView.dispatch_key` (before keymap dispatch): `if self._editor_handle_global_chord(event.key): consumed=True` — via a construct-injected `Callable[[str], bool]` (R3: component does not import `yate.editor`, uses a concrete callback).

  3. `on_key` changed to **stop only when consumed**: `if self.dispatch_key(event): event.stop(); event.prevent_default()`; `dispatch_key` returns `bool`. Not consumed (keymap unmapped and not a global chord) → do not stop, bubble to `App.on_key` (`TOGGLE_KEYS` / `alt+shift+p` and other App-level responsibilities).

  4. **R10 second-dispatch check**: keys already consumed by keymap must stop (guaranteed by A1.3); bubbling only happens when "no one consumed the key", App-layer `handle_key` consumes the same event at most once internally — single path, no double execution.

- **Acceptance**: vim keymap + focus in editor: ctrl+p opens palette, ctrl+shift+e focuses file tree, ctrl+1 focuses editor (kitty terminal); vsc fully non-regressing; `tests/test_architecture.py` 13 cases all green.

- **Tests**: `test_dispatch_guards.py` rewritten (see A3); full pytest + pyright.

### A2 — vim normal Mode Key-Swallow Fix (ctrl+/ cause of death, located, no further evidence needed)



- **Input**: [vim.py:425-430](../../../yate/keymaps/vim.py) (`_handle_normal` tail unconditionally `return True`),

  `vim.py:113` (`KeyBinding("\x1f", "toggle_keymap")`), `vim.py:123` (insert mode explicitly handles `\x1f`)

- **Changes**: before `_handle_normal` tail swallows keys, first look up bindings table (including `\x1f`) and extension bindings by key/raw:

  Hit `toggle_keymap` → execute and `return True`; miss → keep swallowing (vim semantics unchanged).

  Also review whether `_handle_visual` / `_handle_visual_line` tails have the same problem, fix together.

- **Verification**: SP1's `event_to_raw("\x1f")` fix is already in place (vsc side passing = driver delivers `\x1f` without doubt),

  after this step completes the vim side, ctrl+/ passes on both keymaps; no extra real-device evidence needed, directly re-test via real-device matrix for confirmation.

- **Acceptance**: vim normal mode pressing ctrl+/ switches to vsc; unbound vim keys (e.g. `<F9>` when unbound) behavior unchanged.

### A3 — Guard Reconstruction (Remedying SP2 Drill Flaw)



- **Input**: `tests/test_dispatch_guards.py`

- **Changes**:

  1. **Unit level**: directly construct `Editor` (headless, mimicking `tests/test_vim_keymap.py`'s fake editor mode) asserting `handle_global_chord("ctrl+p") is True` and `open_file_palette` is called — not dependent on event bubbling;

  2. **Integration level**: pilot guard explicitly sets **vim keymap** (switch via `handle_raw_key("\x1f")` after startup or specify at construction), place focus on `EditorView` then `press("ctrl+p")` asserting palette opens — only after A1 lands can this test go green, i.e. guard and fix take effect synchronously;

  3. **Reverse drill redo**: comment out the ctrl+p line of `handle_global_chord` → both tests above must turn red → revert. **Drill result (red) must be recorded in the commit message**.

- **Acceptance**: `pytest tests/test_dispatch_guards.py -q` all green and drill reproducibly red.

### A4 — Documentation and Wrap-up



- `keybinding-fix-wt-gates-matrix-plan-e.md` real-device matrix backfilled per Phase A post re-test results; `review.md` IKH1RA entry supplemented with "still failing under vim → Phase A" section; this file's checkbox status; issue reply draft rewritten (explaining the two-layer root cause).

- **Release point**: `v0.3.1` (Phase A as a standalone version, no driver changes).



---



## III. Phase B — Windows Input Channel Rewrite (Plan B Body, the Only Reason Remaining for ctrl+1-class Keys)



> Reordered from `win-keybinding-protocol-plan.md` (P0–P9), anchors recalibrated per layered refactoring (see the 2026-09-26 calibration table at the head of that file).

> Re-evaluate after Phase A lands: if everything except ctrl+1 is available under vim/vsc, Phase B's user value = `ctrl+1`/`alt+digit` etc.

> legacy-encoding-less keys + `:keys` troubleshooting panel; decide whether to launch based on demand heat.

| Step | Content | Key Anchor (post-refactoring) | Acceptance |
|---|---|---|---|
| B1 | `yate/keyproto/` L0 subpackage: `KeyChord` (vk/modifier/char), `legacy.py` (C0 codec, absorbing the two tables of `editor_view/keys.py`), `aliases.py` (canonical name normalization) | New package, does not import yate upper layers | Full unit test coverage; pyright 0 |
| B2 | `YateWindowsDriver`: based on Textual `Win32Driver` subclass/copy retrofit, reads `dwControlKeyState` to synthesize complete chord; probe whether terminal declares win32-input-mode (`CSI ... ; modifiers ; vk ; keydown-u`) | `textual/drivers/win32.py` as reference | Under WT ctrl+1 event arrives and `event.key` naming is stable |
| B3 | Injection: `YateApp` class attribute `driver_class` (`app.py:31` nearby) + `App.get_driver` override; event enters existing dispatch (A1 entry), does not bypass R10 | `yate/app.py` | pilot full regression green |
| B4 | Configure `key_protocol = auto\|win32-input\|kitty\|legacy` (`yate/config.py:50` `_KNOWN_OPTIONS`) + manual + `:keys` panel (`yate/diagnostics.py`) | Old plan P5/P7 | Real-device matrix all three ✅ including ctrl+1 |
| B5 | Real-device matrix re-test + release `v0.4.0` | — | — |



---



## IV. Architecture Compliance Self-Check (Phase A New Code, Item by Item)



- [ ] Dependency direction: `EditorView` consumes global-chord judgment via `Callable[[str], bool]` callback (R3), does not import `yate.editor`; `Editor` does not import `editor_view` in reverse (L3→L2 existing construct-injection direction);

- [ ] State attribution: global-chord judgment is a "cross-collaborator operation" → `Editor` (L3), not in `EditorSession` (L1), not in component;

- [ ] No new `Protocol` / `TYPE_CHECKING` / `Any` (R2/R6); naming has no `*Host/*Ops/*Delegate`;

- [ ] R10 restatement revision: change to "**stop only when consumed**" semantics and sync `architecture-boundaries.md` (R10 original "unconsumed keys must not bubble" conflicts with this plan — unconsumed keys **must** bubble; what is forbidden is "consumed yet still bubbling causing second dispatch"; the rule file is updated together with the A1 commit);

- [ ] pyright strict zero diagnostics; `tests/test_architecture.py` 13 cases all green.



## V. Risks and Rollback



- A1 touches the global keypress main path, large regression surface → A3 guard first (red) → A1 implementation (green) completed within a single commit; on problem revert single commit;

- "Stop only when consumed" may let keys previously unconditionally swallowed by EditorView leak to the App layer producing new behavior (e.g. under vim unbound printable chars bubble into App) → `dispatch_key` keeps swallowing printable chars (editor semantics), only **non-printable and unmapped** keys bubble; boundary written into A1 tests;

- If ctrl+/ evidence attribution belongs to Phase B (lost at driver layer), Phase A acceptance criteria is downgraded to "vsc/vim dual keymap ctrl+p, ctrl+shift+e, ctrl+q all pass", ctrl+/ handed to B4 matrix.
