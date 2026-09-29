# Plan B v2 — Key Reachability Refactor + Windows Input Channel (Reshuffled After Real-Machine Verification)

> Status: **planned (pending implementation)**; supersedes the follow-up route of
> `wt-keybinding-fix-plan.md` SP1–SP3
> **(2026-09-28 verification addendum: the root-cause hypotheses in this document's §1
> (§1.2 global branch unreachable / §1.3 vim normal key swallowing) were disproven by the
> `_probe_vim.py` probe; A1/A2 were not executed per this document; scheduling was
> superseded by [keybinding-fix-wt-steps-plan-g.md](keybinding-fix-wt-steps-plan-g.md) —
> see that file's header "supersedes" note and execution status table. This document is
> kept as historical reasoning.)**
> **(Verification addendum 2: the "13 architecture-guard cases" mentioned in this document
> (§A1 acceptance, §four self-check) measured as 20 cases.)**
> Trigger: 2026-09-26 real-machine verification results — **under the vim keymap only
> ctrl+q recovered; ctrl+p / ctrl+/ still broken** (ctrl+1 failing is expected)
> Prerequisite documents: `../win-keybinding-plan.md` (option B decision),
> `../win-keybinding-protocol-plan.md` (old implementation schedule, reshuffled here),
> `../wt-keybinding-fix-plan.md` (stopgap slices, partially valid), `overview.md`
> (SP1–SP5 execution records)

---

## 1. Real-Machine Verification Results and the New Root Cause

### 1.1 Measured results (user feedback, vim keymap)

| Key | vsc (inferred/existing) | vim (measured this time) | SP1–SP3 expectation | Conclusion |
|---|---|---|---|---|
| ctrl+q | ✅ (`\x11` raw binding) | ✅ **fixed** | ✅ | the only one fixed as expected |
| ctrl+p | ✅ (`\x10` raw binding) | ❌ **still broken** | ✅ | stopgap didn't cover vim |
| ctrl+/ | ✅ | ❌ **still broken** | ✅ | same (evidence-gathering pending) |
| ctrl+1 | ❌ | ❌ | expected to fail | unchanged; only option B fixes it |

### 1.2 New root cause: the global branch sits at the end of bubbling, unreachable when the editor has focus (primary cause)

The real event flow (**opposite** to the refactoring assumption):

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

- [editor_view/editor.py:257-259](../../../yate/editor_view/editor.py): after
  `dispatch_key(event)`, `event.stop()` is called **unconditionally** (the docstring
  claims it prevents double dispatch);
- therefore `Editor.handle_key`'s `ctrl+p` / `ctrl+1` / `ctrl+shift+e` branches are
  **reachable only when focus sits on a non-editor widget such as the explorer**;
- keymap layer: vim has no `\x10` binding and swallows keys at the tail of
  normal/insert (`vim.py:427-431` / `:185`) → ctrl+p is dead under vim for sure; vsc has
  `\x10` → alive. ctrl+q has an outlet under both keymaps → matches the user's measured
  "only ctrl+q fixed";
- SP2's pilot guard didn't catch it: `pilot.press("ctrl+p")` under the vsc keymap goes
  through the keymap raw path, not the global branch; during the reverse drill,
  commenting out the global-branch guard still stayed green (mistakenly judged as a
  passed drill at the time) — a guard design flaw, see Phase A3.

### 1.3 Secondary cause: vim normal-mode key swallowing bypasses the bindings table (confirmed; the direct cause of death for ctrl+/)

[vim.py:425-430](../../../yate/keymaps/vim.py): `_handle_normal`'s tail
`# swallow unmapped normal keys → return True`,
checks only `_extension_binding` and **never consults the bindings table** —
`KeyBinding("\x1f", "toggle_keymap")` (`vim.py:113`) is never matched in normal mode
(insert mode explicitly checks `\x1f` at `vim.py:123`, so it works there).
Corollary: after SP1 fixed `event_to_raw`, **ctrl+/ under vsc should already have
recovered** (vsc dispatch consults the table); under vim it dies in this section.
A2's fix follows from this: before the normal-tail key swallowing, consult bindings by
raw/key first (see §A2 for specifics).

### 1.4 Key ownership determination (the responsibility boundary of Phase A / B)

| Key | Layer where it dies | Can Phase A fully solve it | Basis |
|---|---|---|---|
| ctrl+p | dispatch layer (1.2) + vim has no binding and swallows keys | **✅ yes** (all terminals) | WT delivers `\x10` (exists in C0 encoding); A1's global-entry check doesn't depend on the keymap |
| ctrl+/ | dispatch layer (1.2) + **vim normal key swallowing (1.3)** | **✅ yes** (all terminals, A1+A2) | the vsc side already works after SP1 = the driver does deliver `\x1f`; fix the vim swallowing |
| ctrl+q / ctrl+w | none | ✅ already works | C0 encoding + both keymaps have outlets |
| ctrl+shift+e | **physical layer**: legacy terminals send the same `\x05` as `ctrl+e`, indistinguishable | **❌ no** | distinguishing requires the driver to read VK+modifiers (Phase B); if Phase A also bound `ctrl+e` to focus explorer it would break vim semantics (scroll down) |
| ctrl+1 | **physical layer**: conhost has no C0 encoding + Textual's win32 driver doesn't read `dwControlKeyState` | **❌ no** | modifiers are lost before the event reaches the app; the app layer has no way to recover them |
| alt+digit etc. | same as ctrl+1 | ❌ no | same as above |

### 1.5 Conclusion: a complete fix = Phase A + Phase B, serialized and non-omittable

- **Phase A is the thorough fix of the dispatch architecture**: ctrl+p / ctrl+/ / all
  existing C0-encoded keys work on all platforms under both vim/vsc — two of the three
  keys reported by IKH1RA are cured by it;
- **Phase B is the only solution at the physical layer**: `ctrl+1`, the
  `ctrl+e`/`ctrl+shift+e` distinction, `alt+digit` — keys whose "modifier info is lost
  before reaching the app" are beyond any app-layer solution; the Windows input channel
  must be rewritten (read `dwControlKeyState` / win32-input-mode / kitty CSI-u);
- the two are a **dependency, not a substitute**: B3's driver injection point depends on
  A1's event entry (the driver-synthesized full chord still has to traverse the new
  "global entry check → keymap" chain);
- execution order: A (independently releasable as v0.3.x) → B (v0.4.0). Skipping A and
  doing B directly leaves the vim key-swallowing problem on the old dispatch chain, and
  B's synthesized keys would die all the same.

---

## 2. Phase A — Global Chord Sink (architecture fix, first, independently releasable)

> Principle: each layer consumes a keypress at most once; global chords are checked first
> at the **dispatch entry**, keymaps only handle their own keys;
> Textual drivers untouched, lowest risk. Expected to fix ctrl+p / ctrl+shift+e under vim
> (most likely ctrl+/ too; subject to A2's evidence).

### A1 — Sink the global chord check to the `EditorView.dispatch_key` entry

- **Inputs**: `yate/editor.py:554` (`Editor.handle_key`),
  `yate/editor_view/editor.py:250-259` (`on_key`/`dispatch_key`)
- **Changes**:
  1. `Editor` gains `handle_global_chord(key: str) -> bool`: migrate the existing three
     event.key branches (`ctrl+shift+e` / `ctrl+1` / `ctrl+p`) into it (L3: operations
     spanning multiple collaborators, Editor is the compliant home); `handle_key` keeps
     calling it on the bubbling path (non-editor-focus scenarios unchanged).
  2. At the start of `EditorView.dispatch_key` (before keymap dispatch):
     `if self._editor_handle_global_chord(event.key): consumed=True` — via a
     constructor-injected `Callable[[str], bool]` (R3: components don't import
     `yate.editor`; use a concrete callback).
  3. `on_key` changes to **stop only when consumed**:
     `if self.dispatch_key(event): event.stop(); event.prevent_default()`;
     `dispatch_key` returns `bool`. Unconsumed (unmapped by the keymap and not a global
     chord) → don't stop, bubble up to `App.on_key` (`TOGGLE_KEYS` / `alt+shift+p` etc.,
     App-level responsibilities).
  4. **R10 double-dispatch verification**: keys already consumed by the keymap must stop
     (guaranteed by A1.3); bubbling happens only when "nobody consumed the key"; App
     layer `handle_key` consumes the same event at most once internally — a single path,
     no double execution.
- **Acceptance**: vim keymap + focus on the editor: ctrl+p opens the palette,
  ctrl+shift+e focuses the file tree, ctrl+1 focuses the editor (kitty terminal); no vsc
  regressions; all 13 `tests/test_architecture.py` cases green.
- **Tests**: `test_dispatch_guards.py` rewritten (see A3); full pytest + pyright.

### A2 — vim normal-mode key-swallowing fix (ctrl+/'s cause of death; located, no further evidence needed)

- **Inputs**: [vim.py:425-430](../../../yate/keymaps/vim.py) (`_handle_normal`'s tail
  unconditionally `return True`),
  `vim.py:113` (`KeyBinding("\x1f", "toggle_keymap")`), `vim.py:123` (insert mode
  explicitly checks `\x1f`)
- **Changes**: at `_handle_normal`'s tail, before swallowing, consult the bindings table
  (including `\x1f`) and extension bindings by key/raw:
  if `toggle_keymap` matches → execute and `return True`; if not → keep swallowing
  (vim semantics unchanged). Also review `_handle_visual` / `_handle_visual_line` tails
  for the same problem and fix them together.
- **Verification**: SP1's `event_to_raw("\x1f")` fix is already in (the vsc side works =
  the driver definitely delivers `\x1f`); after this step fixes the vim side, ctrl+/
  works under both keymaps; no additional real-machine evidence needed — re-run the
  real-machine matrix directly to confirm.
- **Acceptance**: in vim normal mode, ctrl+/ switches to vsc; vim's unmapped keys
  (e.g. `<F9>` with no binding) behave unchanged.

### A3 — Guard rebuild (remedying SP2's drill flaw)

- **Input**: `tests/test_dispatch_guards.py`
- **Changes**:
  1. **Unit level**: construct `Editor` directly (headless, mimicking
     `tests/test_vim_keymap.py`'s fake-editor pattern) and assert
     `handle_global_chord("ctrl+p") is True` and `open_file_palette` was called — no
     dependence on event bubbling;
  2. **Integration level**: the pilot guard explicitly sets the **vim keymap** (after
     startup `handle_raw_key("\x1f")` to switch, or specify at construction), focuses
     `EditorView`, then `press("ctrl+p")` asserting the palette opens — this test can
     only be green after A1 lands, i.e. guard and fix take effect in sync;
  3. **Reverse drill redone**: comment out `handle_global_chord`'s ctrl+p line → both
     tests above must turn red → restore. **The drill result (red) must be recorded in
     the commit message**.
- **Acceptance**: `pytest tests/test_dispatch_guards.py -q` all green and the drill
  reproduces red.

### A4 — Docs and wrap-up

- Backfill `keybinding-fix-wt-gates-matrix-plan-e.md`'s real-machine matrix with the
  post-Phase-A re-test results; add a "still broken under vim → Phase A" note to
  review.md's IKH1RA entry; tick this file's status; rewrite the issue reply draft
  (explaining the two-layer root cause).
- **Releasable point**: `v0.3.1` (Phase A as its own release, no driver changes).

---

## 3. Phase B — Windows Input Channel Rewrite (option B's main body; why only ctrl+1-class keys remain)

> Reshuffled from `win-keybinding-protocol-plan.md` (P0–P9); anchors calibrated to the
> layered refactoring (see that file's header 2026-09-26 calibration table).
> Re-evaluate after Phase A lands: if everything except ctrl+1 works under vim/vsc,
> Phase B's user value = `ctrl+1`/`alt+digit`-class keys with no legacy encoding +
> the `:keys` diagnostics panel; decide whether to start based on demand heat.

| Step | Content | Key anchors (post-refactor) | Acceptance |
|---|---|---|---|
| B1 | `yate/keyproto/` L0 subpackage: `KeyChord` (vk/modifiers/char), `legacy.py` (C0 codec, absorbing `editor_view/keys.py`'s two tables), `aliases.py` (canonical name normalization) | new package, doesn't import upper yate layers | full unit-test coverage; pyright 0 |
| B2 | `YateWindowsDriver`: subclass/copy-adapt of Textual's `Win32Driver`, reads `dwControlKeyState` to synthesize full chords; probes whether the terminal declares win32-input-mode (`CSI ... ; modifiers ; vk ; keydown-u`) | `textual/drivers/win32.py` as reference | under WT the ctrl+1 event arrives and `event.key` naming is stable |
| B3 | Injection: `YateApp` class attribute `driver_class` (near `app.py:31`) + `App.get_driver` override; events enter the existing dispatch (A1's entry), not bypassing R10 | `yate/app.py` | pilot full regression green |
| B4 | Config `key_protocol = auto\|win32-input\|kitty\|legacy` (`yate/config.py:50` `_KNOWN_OPTIONS`) + manual + `:keys` panel (`yate/diagnostics.py`) | old plan P5/P7 | real-machine matrix all three ✅ including ctrl+1 |
| B5 | Real-machine matrix re-test + release `v0.4.0` | — | — |

---

## 4. Architecture Compliance Self-Check (Phase A's new code checked item by item)

- [ ] Dependency direction: `EditorView` consumes the global chord check via a
  `Callable[[str], bool]` callback (R3), doesn't import `yate.editor`; `Editor` doesn't
  import `editor_view` in reverse (L3→L2's existing constructor-injection direction);
- [ ] State ownership: the global chord check is "an operation spanning multiple
  collaborators" → `Editor` (L3), not in `EditorSession` (L1), not in components;
- [ ] No new `Protocol` / `TYPE_CHECKING` / `Any` (R2/R6); no `*Host/*Ops/*Delegate` naming;
- [ ] R10 restated/revised: change to the "stop only when consumed" semantics and sync
  `architecture-boundaries.md` (R10's original text "unconsumed keys must not bubble"
  conflicts with this plan — unconsumed keys **must** bubble; what is forbidden is
  "bubbling after consumption, causing double dispatch"; the rules file is updated
  together with A1's commit);
- [ ] pyright strict zero diagnostics; all 13 `tests/test_architecture.py` cases green.

## 5. Risks and Rollback

- A1 touches the global keypress main path, large regression surface → A3 guard first
  (red) → A1 implementation (green) within a single commit; on trouble revert a single commit;
- "stop only when consumed" may let keys previously swallowed unconditionally by
  EditorView leak to the App layer, creating new behavior (e.g. unmapped printable chars
  bubbling up under vim) → `dispatch_key` keeps swallowing printable chars (editor
  semantics); only **unprintable and unmapped** keys bubble; the boundary goes into
  A1's tests;
- if evidence shows ctrl+/ belongs to Phase B (lost at the driver layer), Phase A's
  acceptance degrades to "ctrl+p, ctrl+shift+e, ctrl+q all working under both vsc/vim",
  with ctrl+/ handed over to B4's matrix.
