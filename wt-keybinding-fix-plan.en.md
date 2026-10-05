# Windows Terminal Keybinding Failure Remediation Plan (IKH1RA)



> **Implementation Status**: 🟡 Partially implemented —— 2026-10-05 full review: SP1–SP3 executed; the follow-up roadmap is carried by `keybinding-fix-wt-plans/keybinding-fix-wt-steps-plan-g.md`.

> ⚠️ This plan is **only partially landed**; for the uncompleted parts see the main body. Please confirm the existence of any referenced artifact before using it.

> Branch: `issues/keybinding-fix-wt` (worktree `<worktree>`,

> baseline `issues/refine-arch` f2a0e45; the original branch pointer 673b077 is an ancestor of this baseline, so resetting loses no history)

> Issue: [Gitee IKH1RA — Some KeyBindings Fail Under Windows Terminal](https://gitee.com/jermaine/yate/issues/IKH1RA)

> Related: `.trae/documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md` N8 (ctrl+digit kitty CSI-u, deferred note "to be fully fixed after KeyBinding is refactored under WT" —— this plan is its landing);

> The root fix (keys without legacy encoding such as `Ctrl+1`) follows approach B in `win-keybinding-plan.md` (P3–P6); this plan does not duplicate its content

> Plan review: 2026-09-26 —— merged and calibrated with the two recovered `win_keybinding_*` plans (same directory), anchored to the current state after the refactor (L0–L4)



---



## I. Problem Definition



### 1.1 Symptoms (verbatim from the Issue)



Windows Terminal: `ctrl+p`, `ctrl+1`, `ctrl+/` etc. fail; `ctrl+q`, `ctrl+w` work normally.



### 1.2 Additional User Clues



- **Under the vsc keymap it worked historically; under vim (default keymap) it fails**;

- **It only surfaces in a real terminal environment** —— in pilot/headless tests, Textual synthesizes canonical `Key` events whose key names are always correct, so all tests pass green and cannot expose the byte-level differences on the terminal side.



---



## II. Root Cause Analysis (all evidence from measurements)



### 2.1 Terminal side: Textual 8.2.8 Windows input pipeline



1. `EventMonitor` in `textual/drivers/win32.py` (L267-277) reads input records via `ReadConsoleInputW`,

   **only taking `uChar.UnicodeChar`, completely ignoring the `dwControlKeyState` / `wVirtualKeyCode` modifier state**;

   the whole repo has no `?9001` (win32-input-mode) support. Modifier information can only rely on the C0 bytes that conhost pre-escapes into `UnicodeChar`.

2. Windows Terminal **does not support the kitty keyboard protocol (does not send CSI-u)**; conhost pre-escapes Ctrl+letter

   into C0 (`UnicodeChar = \x00..\x1f`), **Ctrl+digit has no C0 encoding**, so the modifier is lost.

3. `XTermParser` measured output (this repo's venv, textual 8.2.8):



| Actual input bytes | Textual `event.key` | Conclusion |
|---|---|---|
| `\x10` (ctrl+p) | `ctrl+p` | normal |
| `\x11` (ctrl+q) | `ctrl+q` | normal |
| `\x17` (ctrl+w) | `ctrl+w` | normal |
| `\x1f` (ctrl+/ and ctrl+_) | **`ctrl+underscore`** | not `ctrl+slash` |
| Ctrl+1 (WT drops modifier) | `1` (or NUL→`ctrl+@`) | **ctrl modifier lost** |
| `\x1b[49;5u` (kitty CSI-u) | `ctrl+1` | only reachable on kitty terminals |
| `\x1b1` (alt+1, ESC prefix) | `inverted_exclamation_mark` (character `¡`) | alt+digit cannot be used as a substitute key |
| `\x05` (ctrl+e / ctrl+shift+e) | `ctrl+e` | the two are indistinguishable on legacy terminals |



### 2.2 yate side: key dispatch chain and failure points



Dispatch chain: `EditorView.on_key` → `Editor.handle_key` (`yate/editor.py` L554; **2026-09-28 check: now L604**) →

event.key fast branch → `event_to_raw` (`yate/editor_view/keys.py` L30; **2026-09-28 check: this module has been deleted,

now `yate/keyproto/legacy.py:52`**) → `handle_raw_key` (**check: now `editor.py:710`**) → keymap raw dispatch.



| Key | Status after refactor | Root cause |
|---|---|---|
| `ctrl+q` | ✅ normal | `\x11` named correctly; vsc/vim both have raw bindings |
| `ctrl+w` | ✅ normal | `\x17` named correctly; vim goes through `try_window_prefix`, vsc binds close_tab |
| `ctrl+p` | ✅ **fixed** (refactor side effect) | from `9fa5ac8`, added `event.key == "ctrl+p"` branch in `Editor.handle_key` (L624; **2026-09-28 check: now `editor.py:696`**), before keymap dispatch, independent of keymap |
| `ctrl+/` | ❌ **still fails** (vim/vsc dual keymaps, WT and Linux xterm etc. all legacy terminals) | WT sends `\x1f` → Textual names it `ctrl+underscore` → `textual_key_to_raw("ctrl+underscore")` returns `None` → key discarded. The existing mapping table only registered `ctrl+/` (`_CTRL_PUNCT["/"]`), while real terminals never produce this name (the name asserted in `tests/test_app_textual.py:74` is exactly the one the terminal never sends). **(2026-09-28 check: this row is stale —— SP1 `b03e40f` already added `keyproto/legacy.py:28` `"underscore": 0x1F` and `keymaps/base.py:85` `KEY_ALIASES["\x1f"]="ctrl-/"`, `ctrl+/` is fixed)** |
| `ctrl+1` | ❌ **still fails** (WT) | modifier is lost on both conhost/Textual, physically unreachable; vsc `<ctrl-1>` is encoded by `parse_key` as kitty CSI-u `\x1b[49;5u`, only usable on kitty terminals. **(2026-09-28 check: the legacy path still holds; but after the chord driver + win32-input-mode frame decoding (PB2/PB6) landed, `ctrl+1` is reachable under WT, real device 12/12 PASS, see `keybinding-fix-wt-plans/keybinding-fix-wt-steps-plan-g.md` PB6 row and `manual.en.md:374-385`)** |
| help panel display (incidental) | ❌ garbled | `key_name("\x1f")` returns the raw control character (no KEY_ALIASES entry), vsc/vim's ctrl+/ binding shows as garbage in the help panel |



### 2.3 Explanation of the "vsc keymap works" clue (historical behavior)



At the time the issue was filed (2026-09-19, the `8cd80b2` era) the `event.key == "ctrl+p"` branch did not yet exist (it was only introduced by `9fa5ac8`):

`\x10` went through raw dispatch —— the vsc keymap had a `<ctrl-p>` raw binding (quick_open), while the vim keymap had no binding and

the unbinding path in `_handle_insert`/normal swallowed the key (`vim.py` L185 `return True`) → **vsc usable, vim failed**, consistent with the clue.

After the refactor this branch runs before keymap dispatch, so ctrl+p is restored under both keymaps.



### 2.4 Conclusion: are there still problems after the refactor



- `ctrl+p`: **fixed** (the arch refactor promoted ctrl+p to a side effect of the L3 event.key branch), only needs a regression guard added;

- `ctrl+/`: **still fails**, a pure yate-side mapping defect, fixable; **(2026-09-28 check: already fixed by SP1, see §2.2 table note)**

- `ctrl+1`: **still fails**, limited by both Textual (does not read modifier state) and WT (no kitty protocol); yate side cannot truly fix it, only document it.

  **(2026-09-28 check: the legacy-path conclusion is unchanged; after approach B's PB2/PB6 landed it is reachable under WT.)**



---



## III. Key Flow and Fix Points (Mermaid)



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



## IV. Decision Points (review closed on 2026-09-26)



| ID | Decision | Options and rationale | Conclusion |
|---|---|---|---|
| D1 | Handling of `ctrl+1` | A. Keep the existing kitty CSI-u binding + annotate in manual/help "only available on kitty/CSI-u terminals"; B. patch Textual upstream to read `dwControlKeyState` (**rejected**: the recovered `win-keybinding-plan.md` already decided to build its own input channel rather than wait for upstream); C. switch to a substitute key —— **measured: no clean substitute** (alt+digit is mapped by Textual to `¡`, ctrl+shift+digit also loses the modifier) | **A** (immediate mitigation); root fix handed to approach B P3–P6 (win32-input-mode frame carries VK/modifier keys, making `Ctrl+1` truly reachable) |
| D2 | "Unmapped key" diagnostic log | In the `raw is None` branch of `Editor.handle_key` (`yate/editor.py:630`; **2026-09-28 check: now `editor.py:706`,

log text is `log.debug("unmapped key event: %s (character=%r)", ...)`**) add `log.debug("unmapped key: %s", event.key)` (tracing is off by default, zero runtime cost); approach B P7's `:keys` panel is its visual extension | **Adopted** (observability, change within 5 lines) |



---



## V. Implementation Steps (not executed, plan only)



> **➡️ The executable version has been split into the subfolder [`keybinding-fix-wt-plans/`](keybinding-fix-wt-plans/overview.md)**:

> `README.md` (overview: serial discipline + per-SP test gates + commit conventions) + SP1–SP5 each with precise file/line anchors,

> test commands, and acceptance criteria. This section is retained as an overview; implementation follows the sub-plans.



### SP0 — Reconnaissance and supplementary evidence (optional, ~20min)



- **Input**: the fact table in §2 of this plan.

- **Change**: no product code; if D2 is adopted, this step is folded into SP1.

- **Action**: under real WT, enable `YATE_TRACE`, press `ctrl+1` / `ctrl+/` / `ctrl+p`, confirm the actually-arriving `event.key` shape, and backfill the "WT measured" column of the §2.1 table.

- **Output**: diagnostic record appended to this document's appendix.

- **Acceptance**: the measured key names for the three keys match the §2.1 inference; if there are discrepancies, revise SP1/SP3 based on measurement.



### SP1 — `ctrl+/` cross-platform fix + help display fix (~30min)



- **Input**: failure point ③ in §2.2.

- **Change** (2 product files, 1 line each + tests):

  - `yate/editor_view/keys.py`: **(2026-09-28 check: this file has been moved wholesale into `yate/keyproto/legacy.py` along with PB1,

    so the actual landing point of this item is `legacy.py:28`)** `_CTRL_PUNCT` add `"underscore": 0x1F` —— Textual's canonical name for the `\x1f` byte;

  - `yate/keymaps/base.py`: `KEY_ALIASES` add `"\x1f": "ctrl-/"` —— `key_name()` fixes the garbled help panel.

- **Output**: `event_to_raw("ctrl+underscore") == "\x1f"`; `key_name("\x1f") == "<ctrl-/>"`.

- **Test landing**: `tests/test_app_textual.py` (the `textual_key_to_raw` assertion group, around L62-81) add

  `textual_key_to_raw("ctrl+underscore") == "\x1f"`; `tests/test_key_notation.py` add

  `key_name("\x1f") == "<ctrl-/>"`.

- **Acceptance**: new assertions all green; pilot cannot directly send C0 via `pilot.press`, so unit assertions + the smoke-harness keymap-switching scenario are the standard; under vim/vsc ctrl+/ both trigger `toggle_keymap` (raw bindings already exist, `vim.py:113`, `vsc.py:102`).

- **Architecture**: no new import direction added (`keys.py → keymaps.base` is an existing dependency); L2 internal mapping table + L1 alias table, no layering change.



### SP2 — `ctrl+p` regression guard (~20min)



- **Input**: the "fixed" conclusion in §2.4 —— prevent future refactor regressions (this time it was fixed incidentally by the refactor).

- **Change**: tests only.

- **Test landing**: `tests/test_app_textual.py`: construct `Key(key="ctrl+p")` and call `Editor.handle_key` directly (monkeypatch `open_file_palette`), assert it is called and returns `True`; cover `ctrl+1` (kitty form, assert `focus_editor`) and `ctrl+shift+e` the same way.

- **Output**: 3 guard tests.

- **Acceptance**: `pytest tests/test_app_textual.py -q` all green; when the `editor.py` L624 branch is deliberately commented out the guard goes red (manual drill once, then restore).



### SP3 — `ctrl+1` documentation landing (D1=A, ~30min)



- **Input**: D1 decision.

- **Change** (docs/resources only):

  - `yate/resources/manual.en.md` / `manual.zh.md`: in the keymap table annotate terminal compatibility for `ctrl+1` (focus editor), `ctrl+p` etc. —— for `ctrl+1` note "CSI-u/kitty terminals only; not delivered by Windows Terminal/conhost";

  - README keymap quick reference (if it lists this key) synced;

  - help panel needs no code change: `key_name("\x1b[49;5u")` is displayed as `<ctrl-1>` via the CSI-u regex, already normal.

- **Output**: consistent compatibility annotations in the Chinese and English manuals.

- **Acceptance**: doc review passes; if `tools/changelog` has a validation scenario for manual, run the corresponding smoke scenario.



### SP4 — Doc backfill + N8 closure (~30min)



- **Input**: implementation results of SP1–SP3.

- **Change**:

  - `.trae/issues/review.md`: **(2026-09-28 check: the `.trae/issues/` directory no longer exists, the review docs were moved wholesale to

    `.trae/reviews/` —— now path `.trae/reviews/review.md`)** add an entry "Windows Terminal keybinding failure (IKH1RA)" to the historical issues section, noting `ctrl+p` was fixed with the refactor, `ctrl+/` was fixed by this plan, and `ctrl+1` is documented due to terminal limits;

  - `.trae/documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md`: change N8 status from ⏸ to ✅ (ctrl+/ fix landed + ctrl+1 kitty-only note), remove the "to be fully fixed after KeyBinding is refactored under WT" remark;

  - change this document's status to "implemented", with measured numbers (pyright/pytest/smoke) and deviation calibration attached.

- **Output**: three docs consistent with code state.

- **Acceptance**: cross-reference check —— review.md, P2, this plan, and the Gitee issue reply draft are all consistent.



### SP5 — Gates and manual verification matrix (~40min)



- **Gates** (all must pass):

  1. `python -m pyright yate/ tests/ tools/` → 0 diagnostics;

  2. `python -m pytest tests/ -q` → all green;

  3. smoke harness all scenarios pass.

- **Manual matrix** (real terminal, vim/vsc keymaps × 5 keys):



| Key | WT | conhost | VS Code terminal |
|---|---|---|---|
| ctrl+p (file panel) | ☐ | ☐ | ☐ |
| ctrl+/ (keymap switch) | ☐ | ☐ | ☐ |
| ctrl+q / ctrl+w (regression) | ☐ | ☐ | ☐ |
| ctrl+1 (expected: fails on WT, documented) | ☐ | ☐ | ☐ |



- **Output**: matrix check results backfilled into this document.

- **Acceptance**: all usable except ctrl+1 (documented terminal limit).



---



## VI. Module Design Self-Check (four dimensions)



- **Robustness**: `_CTRL_PUNCT`/`KEY_ALIASES` are both pure lookup-table extensions, no new failure paths; D2 diagnostic log goes through existing `tracing` (off by default, zero overhead); does not touch key consumption semantics (R10: unconsumed keys continue to fall through; `ctrl+underscore` changes from "silently discarded" to "consumed after mapping", no secondary dispatch).

- **Maintainability**: the fix point is the root-cause point (missing mapping-table entry), no workaround logic; tests share the file and style of existing assertion groups; four docs share a unified stance.

- **Performance**: lookup entries +1, no hot-path change.

- **Extensibility**: the long-term normalization of canonical names and aliases is owned by approach B's `yate/keyproto/aliases.py` (P1); the two tables in this plan (`_CTRL_PUNCT`/`KEY_ALIASES`) will be migrated per P1.2 at that time and keep a thin wrapper; D2's unmapped-key log is the data precursor of approach B P7's `:keys` troubleshooting panel; the kitty CSI-u form is parsed by Textual into a canonical key name, and yate only faces the `event.key` name, naturally supporting protocol differences.



## VII. Architecture Compliance Check



- Changed files: `yate/editor_view/keys.py` (L2), **(2026-09-28 check: now `yate/keyproto/legacy.py`, L0 leaf package)**, `yate/keymaps/base.py` (L1), `yate/resources/manual.*.md` (resources), tests, `.trae` docs —— **no new import direction added** (`legacy.py → keymaps.base` is an existing dependency);

- No new `Protocol` / `TYPE_CHECKING` / `Any` / `# type: ignore`; does not involve widget id (R9), key secondary dispatch (R10), form loading (R7);

- pyright strict zero diagnostics is the merge gate (SP5 gate 1).



## VIII. Risks and Rollback



| Risk | Level | Mitigation |
|---|---|---|
| After the mapping fix, `ctrl+_` and `ctrl+/` are both `\x1f` on legacy terminals, so ctrl+_ also triggers the keymap switch | Low | The two are inherently indistinguishable; ctrl+_ is rarely used in vim semantics; help panel labels `<ctrl-/>` |
| WT measured shape differs from inference (SP0 discrepancy) | Low | SP0 collects evidence first, revise subsequent steps based on measurement |
| Existing `textual_key_to_raw("ctrl+/")` assertion (test_app_textual.py:74) coexists with the new `ctrl+underscore` | None | Both names map to `\x1f`, keep both (covers Textual cross-version naming differences) |



## IX. Out of Scope (explicitly excluded)



- Root fix for keys without legacy encoding such as `Ctrl+1`: approach B in `win-keybinding-plan.md` (self-built Windows input channel + win32-input-mode/kitty negotiation, P3–P6);

- Overall integration of the `yate/keyproto/` subpackage and name layer (canonical index): remaining items of approach B P1/P2 (P2.1/P2.2/P2.5/P2.6/P2.7);

- Existing behavior where `ctrl+e` / `ctrl+shift+e` are indistinguishable on legacy terminals (vsc keymap treats the two as synonymous, no user-visible defect);

- In vim normal mode `ctrl+1` arrives as character `1` entering the count prefix —— consistent with real vim behavior, a correct degradation under terminal limits.
