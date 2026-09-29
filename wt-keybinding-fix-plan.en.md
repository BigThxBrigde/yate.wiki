# Windows Terminal Keybinding Failure Fix Plan (IKH1RA)

> Status: **Stop-gap slices executed (SP1–SP3); the real-terminal retest dispute → probe verification (v3) and the step-by-step execution plan are in [`keybinding-fix-wt/keybinding-fix-wt-steps-plan-g.md`](keybinding-fix-wt/keybinding-fix-wt-steps-plan-g.md)**
> Branch: `issues/keybinding-fix-wt` (worktree `d:/Programming/yate-keybinding-fix-wt`,
> baseline `issues/refine-arch` f2a0e45; the original branch pointer 673b077 is an ancestor of that baseline, so the reset lost no history)
> Issue: [Gitee IKH1RA — Some KeyBindings Fail Under Windows Terminal](https://gitee.com/jermaine/yate/issues/IKH1RA)
> Related: `.trae/documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md` N8 (ctrl+digit kitty CSI-u, deferred with the note "to be fully fixed after the KeyBinding WT refactor" — this plan is exactly its landing);
> the root cure (for keys such as `Ctrl+1` with no legacy encoding) goes through Plan B of `win-keybinding-plan.md` (P3–P6); this plan does not duplicate its content
> Plan review: 2026-09-26 — merged and calibrated with the two restored `win_keybinding_*` plans (same directory), anchored to the post-refactor (L0–L4) state

---

## 1. Problem Definition

### 1.1 Symptom (Issue Text)

Under Windows Terminal, `ctrl+p`, `ctrl+1`, `ctrl+/`, etc. fail; `ctrl+q` and `ctrl+w` work.

### 1.2 User-Supplied Clues

- **Under the vsc keymap it (historically) worked; under vim (the default keymap) it fails**;
- **It only surfaces in real terminal environments** — in pilot/headless tests Textual synthesizes spec-conformant `Key` events and the key names are always correct, so all tests stay green and the terminal-side byte-shape differences cannot be exposed.

---

## 2. Root-Cause Analysis (all measured evidence)

### 2.1 Terminal Side: Textual 8.2.8 Windows Input Pipeline

1. The `EventMonitor` in `textual/drivers/win32.py` (L267-277) reads input records with `ReadConsoleInputW`,
   **taking only `uChar.UnicodeChar` and completely ignoring the `dwControlKeyState` / `wVirtualKeyCode` modifier state**;
   the repo has no `?9001` (win32-input-mode) support anywhere. Modifier information can only rely on the C0 bytes that conhost pre-escapes into `UnicodeChar`.
2. Windows Terminal **does not support the kitty keyboard protocol (does not send CSI-u)**; conhost pre-escapes Ctrl+letter
   as C0 (`UnicodeChar = \x00..\x1f`), **Ctrl+digits have no C0 encoding**, and the modifier is lost.
3. Measured `XTermParser` output (this repo's venv, textual 8.2.8):

| Actual input bytes | Textual `event.key` | Conclusion |
|---|---|---|
| `\x10` (ctrl+p) | `ctrl+p` | Normal |
| `\x11` (ctrl+q) | `ctrl+q` | Normal |
| `\x17` (ctrl+w) | `ctrl+w` | Normal |
| `\x1f` (ctrl+/ and ctrl+_) | **`ctrl+underscore`** | Not `ctrl+slash` |
| Ctrl+1 (WT drops the modifier) | `1` (or NUL→`ctrl+@`) | **ctrl modifier lost** |
| `\x1b[49;5u` (kitty CSI-u) | `ctrl+1` | Reachable only in kitty terminals |
| `\x1b1` (alt+1, ESC prefix) | `inverted_exclamation_mark` (character `¡`) | alt+digit unusable as an alternative key |
| `\x05` (ctrl+e / ctrl+shift+e) | `ctrl+e` | Indistinguishable in legacy terminals |

### 2.2 yate Side: Key Dispatch Chain and Failure Points

Dispatch chain: `EditorView.on_key` → `Editor.handle_key` (`yate/editor.py` L554; **verified 2026-09-28: now L604**) →
event.key fast branch → `event_to_raw` (`yate/editor_view/keys.py` L30; **verified 2026-09-28: that module has been deleted,
it is now `yate/keyproto/legacy.py:52`**) → `handle_raw_key` (**verified: now `editor.py:710`**) → keymap raw dispatch.

| Key | Post-refactor state | Root cause |
|---|---|---|
| `ctrl+q` | ✅ Normal | `\x11` named correctly, both vsc/vim have raw bindings |
| `ctrl+w` | ✅ Normal | `\x17` named correctly; vim goes through `try_window_prefix`, vsc binds close_tab |
| `ctrl+p` | ✅ **Fixed** (a by-product of the refactor) | Since `9fa5ac8`, `Editor.handle_key` has an `event.key == "ctrl+p"` branch (L624; **verified 2026-09-28: now `editor.py:696`**), which runs before keymap dispatch and is keymap-independent |
| `ctrl+/` | ❌ **Still broken** (both vim/vsc keymaps; WT and Linux xterm and all legacy terminals) | WT sends `\x1f` → Textual names it `ctrl+underscore` → `textual_key_to_raw("ctrl+underscore")` returns `None` → the key is dropped. The existing mapping table only registers `ctrl+/` (`_CTRL_PUNCT["/"]`), and a real terminal never produces that name (the name asserted at `tests/test_app_textual.py:74` is exactly the one terminals do not send). **(Verified 2026-09-28: this row is outdated — SP1 `b03e40f` added `keyproto/legacy.py:28` `"underscore": 0x1F` and `keymaps/base.py:85` `KEY_ALIASES["\x1f"]="ctrl-/"`; `ctrl+/` is fixed)** |
| `ctrl+1` | ❌ **Still broken** (WT) | The modifier is lost in both conhost/Textual, physically unreachable; vsc `<ctrl-1>` is encoded by `parse_key` as kitty CSI-u `\x1b[49;5u`, usable only in kitty terminals. **(Verified 2026-09-28: the legacy path conclusion still holds; but after the chord driver + win32-input-mode frame decoding (PB2/PB6) landed, `ctrl+1` is reachable under WT, 12/12 PASS on real hardware, see `keybinding-fix-wt/keybinding-fix-wt-steps-plan-g.md` PB6 row and `manual.en.md:374-385`)** |
| help panel display (incidental) | ❌ Garbled | `key_name("\x1f")` returns the raw control character (no KEY_ALIASES entry); the vsc/vim ctrl+/ bindings show as garbage in the help panel |

### 2.3 Explaining the "vsc keymap works" clue (historical behavior)

At the time the issue was filed (2026-09-19, the `8cd80b2` era), the `event.key == "ctrl+p"` branch did not exist yet (introduced only in `9fa5ac8`):
`\x10` went through raw dispatch — the vsc keymap has a `<ctrl-p>` raw binding (quick_open), while the vim keymap has none and
the unbound path in `_handle_insert`/normal swallows the key (`vim.py` L185 `return True`) → **vsc works, vim fails**, matching the clue.
After the refactor, that branch precedes keymap dispatch, and ctrl+p is restored under both keymaps.

### 2.4 Conclusion: Are There Still Problems After the Refactor

- `ctrl+p`: **fixed** (a by-product of the architecture refactor promoting ctrl+p to an L3 event.key branch); only a regression guard needs to be added;
- `ctrl+/`: **still broken**, purely a yate-side mapping defect, fixable; **(verified 2026-09-28: fixed by SP1, see the §2.2 table note)**
- `ctrl+1`: **still broken**, doubly limited by Textual (does not read modifier state) and WT (no kitty protocol); it cannot be truly fixed on the yate side and can only be documented.
  **(Verified 2026-09-28: the legacy path conclusion is unchanged; after PB2/PB6 of Plan B landed, it is reachable under WT.)**

---

## 3. Key Flow and Fix Points (Mermaid)

```mermaid
sequenceDiagram
    participant U as 用户按键
    participant WT as Windows Terminal
    participant CH as conhost (ConPTY)
    participant TX as Textual 8.2.8<br/>(win32.py + XTermParser)
    participant EV as EditorView.on_key
    participant ED as Editor.handle_key
    participant KM as keymap raw 派发

    U->>WT: ctrl+p / ctrl+1 / ctrl+/ / ctrl+q / ctrl+w
    WT->>CH: VT 字节流（无 kitty CSI-u）
    Note over CH: Ctrl+字母→C0 字节<br/>Ctrl+数字→修饰丢失，只剩 "1"
    CH->>TX: INPUT_RECORD（仅 UnicodeChar 被读取）
    Note over TX: 失效点①：ctrl+1 到达时已是普通字符 "1"
    TX->>EV: Key(key="ctrl+p"/"ctrl+underscore"/"1"/"ctrl+q"/"ctrl+w")
    EV->>ED: dispatch_key(event)
    ED->>ED: event.key 快速分支
    Note over ED: 修复点②：ctrl+p 在此拦截 ✅（9fa5ac8 已修）
    ED->>ED: raw = event_to_raw(event.key)
    Note over ED: 失效点③：event_to_raw("ctrl+underscore") → None，ctrl+/ 被丢弃<br/>SP1 修复：_CTRL_PUNCT["underscore"]=0x1F
    ED->>KM: handle_raw_key(raw)
    Note over KM: ctrl+q→\x11 quit ✅<br/>ctrl+w→窗口弦/close_tab ✅<br/>vsc <ctrl-1>=kitty CSI-u，WT 永不匹配（SP3 文档化）
```

```mermaid
flowchart LR
    A[SP1 ctrl+/ 修复<br/>keys.py + base.py] --> B[SP2 ctrl+p 回归守卫]
    B --> C[D1 已决 2026-09-26<br/>ctrl+1 文档化 kitty-only<br/>根治走方案 B P3-P6]
    C --> D[SP3 文档标注]
    D --> F[SP4 文档回填<br/>review.md + P2 N8 关账]
    F --> G[SP5 门禁 + 手动验证矩阵]
```

---

## 4. Decision Points (review-closed on 2026-09-26)

| # | Decision | Options and reasoning | Conclusion |
|---|---|---|---|
| D1 | Handling of `ctrl+1` | A. Keep the existing kitty CSI-u binding + annotate "available only on kitty/CSI-u terminals" in manual/help; B. patch Textual upstream to read `dwControlKeyState` (**rejected**: the restored `win-keybinding-plan.md` already decided to build its own input channel, not waiting for upstream); C. switch to an alternative key — **measured: no clean alternative** (alt+digit is mapped by Textual to `¡`, and ctrl+shift+digit likewise loses the modifier) | **A** (immediate stop-gap); the root cure goes to Plan B P3–P6 (win32-input-mode frames carry VK/modifiers, making `Ctrl+1` truly reachable) |
| D2 | "Unmapped key" diagnostic log | In the `raw is None` branch of `Editor.handle_key` (`yate/editor.py:630`; **verified 2026-09-28: now `editor.py:706`,
the log text is `log.debug("unmapped key event: %s (character=%r)", ...)`**) add `log.debug("unmapped key: %s", event.key)` (tracing off by default, zero runtime cost); the `:keys` panel of Plan B P7 is its visual extension | **Adopted** (observability, a change within 5 lines) |

---

## 5. Implementation Steps (not executed; plan only)

> **➡️ The executable version has been split into the subfolder [`keybinding-fix-wt/`](keybinding-fix-wt/overview.md)**:
> `README.md` (master outline: serial iron rule + per-SP test gates + commit conventions) + SP1–SP5, each with precise file/line anchors,
> test commands and acceptance criteria. This section is kept as an overview; implementation follows the sub-plan.

### SP0 — Reconnaissance and Supplementary Evidence (optional, ~20min)

- **Input**: the fact tables in §2 of this plan.
- **Changes**: no product code; if D2 is adopted, this step lands together inside SP1 instead.
- **Actions**: enable `YATE_TRACE` in a real WT, press `ctrl+1` / `ctrl+/` / `ctrl+p`, confirm the actual shape of the arriving `event.key`, and backfill the "WT measured" column of the §2.1 table.
- **Output**: diagnostic records appended to this document's appendix.
- **Acceptance**: the measured key names of the three keys match the §2.1 inference; if there are discrepancies, revise SP1/SP3 per the measurements.

### SP1 — `ctrl+/` Cross-Platform Fix + Help Display Fix (~30min)

- **Input**: failure point ③ in §2.2.
- **Changes** (2 product files, 1 line each + tests):
  - `yate/editor_view/keys.py`: **(verified 2026-09-28: this file has been moved wholesale into `yate/keyproto/legacy.py` with PB1;
    the actual landing spot is `legacy.py:28`)** add `"underscore": 0x1F` to `_CTRL_PUNCT` — Textual's canonical name for the `\x1f` byte;
  - `yate/keymaps/base.py`: add `"\x1f": "ctrl-/"` to `KEY_ALIASES` — `key_name()` fixes the help panel garbage.
- **Output**: `event_to_raw("ctrl+underscore") == "\x1f"`; `key_name("\x1f") == "<ctrl-/>"`.
- **Test locations**: `tests/test_app_textual.py` (the `textual_key_to_raw` assertion group, around L62-81) adds
  `textual_key_to_raw("ctrl+underscore") == "\x1f"`; `tests/test_key_notation.py` adds
  `key_name("\x1f") == "<ctrl-/>"`.
- **Acceptance**: all new assertions green; pilot cannot send C0 directly via `pilot.press`, so unit assertions plus the keymap-switching scenario of the smoke harness are authoritative; under vim/vsc, ctrl+/ triggers `toggle_keymap` (raw bindings already exist, `vim.py:113`, `vsc.py:102`).
- **Architecture**: no new import direction (`keys.py → keymaps.base` is an existing dependency); an L2-internal mapping table + L1 alias table, no layering change.

### SP2 — `ctrl+p` Regression Guard (~20min)

- **Input**: the "fixed" conclusion in §2.4 — preventing future refactors from regressing it (this time it was precisely the refactor that fixed it in passing).
- **Changes**: tests only.
- **Test locations**: `tests/test_app_textual.py`: construct `Key(key="ctrl+p")` and call `Editor.handle_key` directly (monkeypatch `open_file_palette`), asserting it is called and returns `True`; cover `ctrl+1` (kitty shape, assert `focus_editor`) and `ctrl+shift+e` the same way.
- **Output**: 3 guard tests.
- **Acceptance**: `pytest tests/test_app_textual.py -q` all green; deliberately commenting out the `editor.py` L624 branch turns the guard red (revert after one manual drill).

### SP3 — `ctrl+1` Documentation Landing (D1=A, ~30min)

- **Input**: the D1 decision.
- **Changes** (docs/resources only):
  - `yate/resources/manual.en.md` / `manual.zh.md`: in the key table, annotate terminal compatibility for `ctrl+1` (focus editor), `ctrl+p`, etc. — for `ctrl+1` note "CSI-u/kitty terminals only; not delivered by Windows Terminal/conhost";
  - README key quick reference (if the key is listed) synced;
  - the help panel needs no code change: `key_name("\x1b[49;5u")` displays `<ctrl-1>` via the CSI-u regex, already fine.
- **Output**: consistent compatibility annotations in the English and Chinese manuals.
- **Acceptance**: doc review passes; if `tools/changelog` has a validation scenario for manual, run the corresponding smoke scenario.

### SP4 — Doc Backfill + N8 Closure (~30min)

- **Input**: the implementation results of SP1-SP3.
- **Changes**:
  - `.trae/issues/review.md`: **(verified 2026-09-28: the `.trae/issues/` directory no longer exists; the review documents moved wholesale to
    `.trae/reviews/` — current path `.trae/reviews/review.md`)** add a "Windows Terminal keybinding failure (IKH1RA)" entry in the historical issues section, noting that `ctrl+p` was fixed along with the refactor, `ctrl+/` fixed by this plan, and `ctrl+1` documented as terminal-limited;
  - `.trae/documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md`: change the N8 status from ⏸ to ✅ (ctrl+/ fix landed + ctrl+1 kitty-only explanation), removing the "to be fully fixed after the KeyBinding WT refactor" note;
  - this document's status becomes "implemented", with measured numbers (pyright/pytest/smoke) and deviation calibration attached.
- **Output**: the three documents consistent with the code state.
- **Acceptance**: cross-reference check — review.md, P2, this plan, and the Gitee issue reply draft all agree.

### SP5 — Gates and Manual Verification Matrix (~40min)

- **Gates** (all must pass):
  1. `python -m pyright yate/ tests/ tools/` → 0 diagnostics;
  2. `python -m pytest tests/ -q` → all green;
  3. smoke harness passes all scenarios.
- **Manual matrix** (real terminals, two keymaps vim/vsc × 5 keys):

| Key | WT | conhost | VS Code terminal |
|---|---|---|---|
| ctrl+p (file palette) | ☐ | ☐ | ☐ |
| ctrl+/ (keymap toggle) | ☐ | ☐ | ☐ |
| ctrl+q / ctrl+w (regression) | ☐ | ☐ | ☐ |
| ctrl+1 (expected: fails in WT, documented) | ☐ | ☐ | ☐ |

- **Output**: matrix check results backfilled into this document.
- **Acceptance**: everything usable except ctrl+1 (the documented terminal limitation).

---

## 6. Module Design Self-Check (Four Dimensions)

- **Robustness**: both `_CTRL_PUNCT`/`KEY_ALIASES` are pure table extensions with no new failure paths; the D2 diagnostic log uses the existing `tracing` (off by default, zero overhead); key consumption semantics untouched (R10: unconsumed keys continue to fall through; `ctrl+underscore` changes from "silently dropped" to "consumed after mapping", with no secondary dispatch).
- **Maintainability**: the fix point is the root-cause point (a missing mapping-table entry), no workaround logic; tests live in the same file and style as the existing assertion group; unified wording across the four documents.
- **Performance**: one more table entry, no hot-path change.
- **Extensibility**: the long-term shape of unifying canonical names and aliases is carried by Plan B's `yate/keyproto/aliases.py` (P1); this plan's two tables (`_CTRL_PUNCT`/`KEY_ALIASES`) will then be migrated per P1.2 with thin wrappers kept; D2's unmapped-key log is the data forerunner of Plan B P7's `:keys` troubleshooting panel; kitty CSI-u shapes are parsed by Textual into canonical key names, and yate only faces `event.key` names, naturally supporting protocol differences.

## 7. Architecture Compliance Check

- Changed files: `yate/editor_view/keys.py` (L2), **(verified 2026-09-28: now `yate/keyproto/legacy.py`, an L0 leaf package)**, `yate/keymaps/base.py` (L1), `yate/resources/manual.*.md` (resources), tests, `.trae` docs — **no new import direction** (`legacy.py → keymaps.base` is an existing dependency);
- No new `Protocol` / `TYPE_CHECKING` / `Any` / `# type: ignore`; does not involve widget ids (R9), key secondary dispatch (R10), or form loading (R7);
- pyright strict zero diagnostics is the merge gate (SP5 gate 1).

## 8. Risks and Rollback

| Risk | Level | Mitigation |
|---|---|---|
| `ctrl+_` and `ctrl+/` are both `\x1f` in legacy terminals; after the mapping fix ctrl+_ also triggers the keymap toggle | Low | The two were indistinguishable anyway; ctrl+_ is also rarely used in vim semantics; the help panel annotates `<ctrl-/>` |
| The WT measured shape differs from the inference (SP0 discrepancy) | Low | SP0 gathers evidence first, and later steps are revised per the measurements |
| The existing `textual_key_to_raw("ctrl+/")` assertion (test_app_textual.py:74) coexists with the new `ctrl+underscore` | None | Both names map to `\x1f`; keep both (fallback for naming differences across Textual versions) |

## 9. Explicitly Out of Scope for This Plan

- The root cure for `Ctrl+1` and other keys without legacy encodings: `win-keybinding-plan.md` Plan B (own Windows input channel + win32-input-mode/kitty negotiation, P3–P6);
- Wholesale integration of the `yate/keyproto/` subpackage and the name layer (canonical index): remaining items of Plan B P1/P2 (P2.1/P2.2/P2.5/P2.6/P2.7);
- The existing indistinguishability of `ctrl+e` / `ctrl+shift+e` in legacy terminals (both are synonymous under the vsc keymap, no user-visible defect);
- In vim normal mode, `ctrl+1` arriving as the character `1` enters a count prefix — consistent with real vim behavior, a correct degradation of the terminal limitation.
