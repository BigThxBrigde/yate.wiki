# multi-cursor Master Plan (issue IKKJHH: multi-cursor mode)


> Branch `feat/multi-cursor` (worktree `yate-multi-cursor`, baseline master `5d0c9ea`).

> This document is the sole scheduling basis for the sub-plan index and execution waves; each sub-plan is self-contained, and executors only read

> their own sub-plan + this master plan.

>

> **This task abandons column mode and redesigns the multi-cursor mode.** The predecessor branch `feat/vim-column-mode`

> (11 unmerged commits, worktree restored at `D:\Programming\yate-vim-column-mode`)

> is read-only reference; line-number references always use master (this worktree) as the basis; when citing code from the abandoned branch,

> explicitly annotate the commit hash.

>

> **Scheduling basis declaration**: The five sub-plans `*-plan-a..e` in this directory are the sole scheduling basis;

> executors only read this master plan and these five sub-plans.



## I. Goals



1. **Multi-cursor state model (L0)**: `TextBuffer` supports an attached cursor-point set

   (`extra_cursors: list[Pos]`, empty = normal single cursor); multi-point insert/backspace takes effect cooperatively as **one

   undo step**; undo/redo snapshots fully restore the point set.

2. **vim keybindings**: In NORMAL, `ALT+C` adds a cursor at the same column on the next line below the last cursor point

   (repeatable); motions such as `h/j/k/l/w/b` retain their original single-cursor behavior; after entering

   INSERT via `i/a/I/A`, typing characters/backspace/enter edits cooperatively across **all points**; `ESC` clears all attached

   cursors (in INSERT, clear points first, then return to NORMAL).

3. **vsc keybindings**: `ALT+mouse-click` adds a cursor (clickable multiple times to stack); the `ALT+C` shortcut

   aligns with vim (adds a cursor); when attached cursors exist, typing characters/backspace/enter edits cooperatively across points;

   arrow keys retain their original single-cursor behavior; `ESC` clears attached cursors; a normal (no Alt, no Shift)

   left-click clears attached cursors.

4. **Status bar**: When multi-cursor is active, the chip shows `V-COLUMN` (reusing the abandoned branch `e3d076e`

   copy and display-timing semantics, equivalently rebuilt on master); the rest of the keymap labels is unchanged.

5. **Rendering** (L2): Attached cursor points draw cursor blocks in their respective rows (`S_CURSOR`); the main cursor's rendering

   and scroll-follow behavior (`reveal_cursor`) is unchanged.

6. **Abandon column mode**: This branch is based on master, with **no deletion actions** (master has no column-mode

   code); the inclusion/exclusion list is in §VI.



## II. Non-Goals



- **Multi-point selection** (each attached point's own anchor / multi-point drag selection): V1 points are bare cursors

  (`Pos`), without selection; the abandoned branch's block selection (block flag + anchor/cursor dual corners)

  is excluded wholesale.

- **Multi-point bracket auto-completion/skip**: `type_char`'s pairing logic is a single-point affordance;

  multi-point insertion does not go through `type_char` (it goes directly through multi-point primitives), so no pairing.

- **Multi-point enter auto-indent**: V1 multi-point enter only inserts `"\n"` (per-row indent rules are not computed per point,

  registered as a known limitation).

- **Multi-point tab tab-stop precise alignment**: In multi-point mode each point inserts a fixed indent unit

  (`" " * tab_width` when `use_spaces` is true, otherwise `"\t"`).

- **Multi-point operators / paste / x / u / o / O**: In NORMAL these commands first clear

  the attached cursors, then execute with original single-cursor semantics (see plan-b's "clearing rules").

- **Arrow keys / word-move moving all cursors**: Retain original behavior (only the main cursor moves), per the issue text.

- **VS Code's Ctrl+D (add selection to next match), Alt+Shift+arrow column selection**: Not implemented; the alt+shift gap in master's key-name pipeline is **not ported** (see §IV root cause 2).

- **ALT+C delivery verification on non-Windows terminals**: Legacy terminals (without yate driver's record path and frame path) rely on Textual's `ESC+c` ESCAPE_DELAY synthesis, a known limitation,

  not blocking (Windows is this task's target environment).



## III. Alternatives and Rejection Rationale



| Alternative | Description | Verdict |
|---|---|---|
| A. `TextBuffer` adds `extra_cursors: list[Pos]`, multi-point primitives also placed in `buffer.py`, undo snapshot extended | The convergence points for cursor/selection/undo all live in buffer; multi-point editing is naturally a generalization of single-cursor mutation; the `snapshot()/commit()` public-transaction interface (`yate/editor_core/buffer.py:209-215`) was designed precisely for "one logical operation editing multiple lines" (SearchEngine precedent, `buffer.py:203-207`) | **Adopted** |
| B. Independent `editor_core/cursors.py` session object wrapping TextBuffer | Introduces dual state sources (`buffer.cursor` vs session point set), same as the abandoned branch master §III's rejection of alternative B ("dual-source state inevitably drifts"); moreover multi-point insertion must reuse buffer's internal insert/delete/undo, and cross-module splitting only increases coupling surface | Rejected |
| C. Multi-cursor state in L3 flows | The key-handling chain forks at the L0 keymap (`vim _handle_insert` / base `handle_unbound`); L3 interception is too late; keymap (L0) cannot import L3 | Rejected (layering infeasible) |
| D. Attached points carry anchor (multi-point selection in one step) | `_Snapshot`, `set_cursor`, rendering, and mouse would all have to handle N×2 state, doubling V1 complexity; the issue's interaction design only requires "add cursor + multi-point input" | Rejected, registered as non-goal |
| E. Reuse block flag + `I/A` per-row insertion (abandoned branch route) | Exactly the route manually verified and rejected: block flag is strongly coupled with anchor/cursor dual-state (any `set_cursor(select=False)` clearing anchor kills the block, see §IV root causes 3/4); undo/register/typing branches all need block awareness; reviews W1/W2/W3 three rounds of rework still left S2 known limitation | Rejected (the direct motivation for this task) |
| F. Alternative key for `ALT+C` when occupied (issue contingency) | Investigation confirmed `\x1bc` is unoccupied in both vim/vsc binding tables (see §IV root cause 5), no alternative needed | No need to enable |



## IV. Investigation Key Facts and Root-Cause Analysis (file:line, master current state)



### 1. Key Event Pipeline (ALT+C / char / ESC / arrow keys full delivery chain)



**Path A — Windows Terminal + win32-input-mode frame path**:



```

Press Alt+C

→ YateWindowsDriver has written \x1b[?9001h (yate/keyproto/driver_windows.py:279)

→ WT encodes the whole key as frame CSI Vk;Sc;Uc;Kd;Cs;Rc_ (vk=0x43, state=ALT_BITS)

→ ChordEventMonitor.run reads record → character stream → Win32FrameStream.feed

  (driver_windows.py:216) → frame_to_key_name (keyproto/frames.py:159-181)

  → non-nav key with alt → chord_to_key_name (keyproto/aliases.py:32-54)

  → event name "alt+c" → deliver(Key("alt+c", character="c"))

→ App → EditorView.on_key (yate/editor_view/editor.py:214-223, single dispatch R10)

→ Editor.handle_key (yate/editor.py:550-654): no L3 intercept hit

  (alt+shift+p/s, ctrl+shift+e, ctrl+1, ctrl+p, TOGGLE_KEYS, nul_keys

   none contains alt+c; yate/editor.py:584-644)

→ event_to_raw("alt+c", "c") (editor.py:647) → textual_key_to_raw

  (keyproto/legacy.py:135-140 alt branch) → "\x1b" + "c" = "\x1bc"

→ handle_raw_key → keymaps.active.handle_key (editor.py:656-669)

```



**Path B — conhost/record path**: `record_key_override`

(`driver_windows.py:80-102`): vk=0x43 ∈ `_CHORD_VKS` (alphabet,

`driver_windows.py:66-77`) and has alt → synthesizes `Key("alt+c")`, rest as above.

Both paths **deliver deterministically** on Windows; raw key is `"\x1bc"`;

`parse_key("<alt-c>")` = `"\x1b" + "c"` (`keymaps/base.py:128-129`).



**Plain characters / ESC / arrow keys** (already working, no change):

- Typed characters: frame/record path character stream → Textual → `event_to_raw` first branch returns as-is

  (`legacy.py:84-90`) → vsc `handle_unbound` (`keymaps/base.py:334-347`)

  / vim `_handle_insert` (`keymaps/vim.py:283-286`) → `type_char`.

- ESC: raw `"\x1b"`; vim NORMAL `yate/keymaps/vim.py:423-425`, INSERT

  `:257-261`, visual `:296-301`; vsc binds `<esc>` → action `clear_selection`

  (`yate/keymaps/vsc.py:79`, `yate/actions.py:99`).

- Arrow keys: `_ARROW` (`vim.py:54-59`) / vsc `<up>` etc. bindings (`vsc.py:54-57`),

  raw `\x1b[A..D`, both paths work.



**Textually measured Textual 8.2.8 parse probe** (`textual._xterm_parser` direct feed, executed during this plan's

investigation, 2026-10-10):



| Input | Result |
|---|---|
| `\x1b[1;4A` (alt+shift+↑) | `Key('alt+shift+up')` |
| `\x1b[<8;10;5M` (SGR left button + Alt) | `MouseDown(button=1, meta=True)` |
| `\x1b[<0;10;5M` (no modifier) | `MouseDown(button=1, meta=False)` |
| `\x16` (Ctrl+V raw byte) | `Key('ctrl+v', '\x16')` |



### 2. Root Cause of Column-Mode Keyboard Path Failure (vs abandoned branch commits)



**Root cause 2.1 (vim entry unreachable): Windows Terminal default keybindings occupy Ctrl+V.**

WT's default config binds `ctrl+v` to the terminal's own paste action; keys intercepted by the terminal

are **not** encoded into win32-input-mode frames, nor do they produce records — yate in the primary target environment

(WT, driver doc `D:\Programming\yate.wiki\win-keybinding-protocol-plan.en.md`

is designed against WT's measured frames) can never receive vim column mode's entry key `Ctrl+V`

(abandoned branch `b222f22` binds `parse_key("<ctrl-v>")="\x16"`, unit tests all green but unreachable on real hardware).

On conhost `\x16` is reachable, but the user's manual verification environment is WT.

**This is the first root cause of "keyboard operations don't work under vim", and the direct basis for this design switching to ALT+C**

(issue text's "switch to another key if occupied" contingency is activated).



**Root cause 2.2 (vsc alt+shift+arrow has two breakpoints on master):**

- Breakpoint one: `event_to_raw` has no mapping — `_MOD_ARROWS`

  (`keyproto/legacy.py:38-43`) has no `("alt","shift")` row,

  `event_to_raw("alt+shift+up")` returns `None`, and the key is dropped as unmapped at

  `editor.py:648-653` (probe confirms Textual can parse the

  `alt+shift+up` event name; break is at name→raw).

- Breakpoint two: `parse_key` produces a wrong sequence — `<alt-shift-up>` goes through the shift branch

  (`keymaps/base.py:111-127`) adding ESC prefix to `\x1b[1;2A`, binding it as

  `"\x1b\x1b[1;2A"` (double-ESC wrong sequence, not equal to the real terminal's `\x1b[1;4A`).

  Abandoned branch `55e7823` once patched both spots (`_MOD_ARROWS` alt+shift row +

  `KEY_ALIASES` 4 entries + parse_key combination branch).

- **Verdict: not ported** — the new interaction design no longer needs alt+shift+arrow (vsc uses

  ALT+mouse + ALT+C), master stays as-is, the gap registered as a known limitation; porting an unverified-on-real-hardware

  pipeline instead introduces the "synthesis interception breaks existing single-char bindings" risk surface recorded in abandoned branch §IX.1.



**Root cause 2.3 (issue 1 "only works under VSC when holding ALT+mouse"): block flag is parasitic on

the anchor's lifetime.** Abandoned branch `fbf7ad0`/`aec6da9`'s column selection =

`anchor` + `block` flag; but `set_cursor(pos, select=False)` clears anchor

(master `yate/editor_core/buffer.py:286-289`), and after `drop_visual()` any vim-mode

motion/command goes through select=False → anchor=None → block vanishes immediately.

Under vsc the drag process itself is visible (user criterion "works"), under vim it disappears after one keypress.



**Root cause 2.4 (issue 3 "can't type after selecting"): typing path is strongly coupled with the block state machine.**

The abandoned branch's typed characters go through `type_char`'s `has_block_selection` branch

(`git show feat/vim-column-mode:yate/editor_core/buffer.py`, the type_char block branch calls `replace_block`), any lingering/lost block flag makes typing go down the wrong branch —

plan-a was forced to enumerate all anchor write-points for "block hygiene", and reviews W1/W2 still reworked on this

(master plan §IX.5). The new design replaces the block branch with an explicit point set + independent multi-point primitives

(`insert_at_points`/`delete_at_points`), leaving `type_char` entirely

untouched, and this class of coupling disappears wholesale.



### 3. Mouse Pipeline (injection point for ALT+click to add cursor)



`EditorView.on_mouse_down` (`yate/editor_view/editor.py:258-271`)

→ constructs injected `handle_mouse` (`:407-415` passes `partial(self._on_view_mouse, leaf_id)` from `Editor.make_view`) → `Editor._on_view_mouse`

(`yate/editor.py:671-676`) → `MouseFlows.handle_view_mouse`

(`yate/flows/mouse_flows.py:39-54`, passes support_mouse gate first) →

`_on_down` (`:65-78`): in vim mode `drop_visual()` first (`:69-70`),

then `set_cursor(pos, select=event.shift)`.



Injection point: **`MouseFlows._on_down`** add a meta branch (probe confirms Textual 8.2.8

maps SGR modifier bit 8 (Alt) to `event.meta`; same conclusion as abandoned branch master §IX.4)

— only for vsc (not VimKeymap) and when `event.meta`, call `add_cursor_at(pos)` and

**do not start a drag** (click semantics, not selection); a normal left-click (no shift) clears attached cursors.

The support_mouse dual gate (`mouse_flows.py:41-45` + `YateApp.on_event`) automatically

covers the new path, no new dispatch point added (R10/IKJRFK).



### 4. Multi-Cursor State Model and Undo Snapshot



- Single cursor + single anchor: `cursor` (`buffer.py:75`), `anchor: Pos | None`

  (`:76`); `set_cursor` (`:276-291`) is the sole convergence point for selection/clearing.

- undo: `_Snapshot(lines, cursor, anchor)` (`:44-48`),

  `_snapshot`/`_restore`/`_commit` (`:164-201`), public-transaction interface

  `snapshot()/commit()` (`:209-215`, bulk-edit precedent SearchEngine).

- `insert_text` (`:311-323`) has its own snapshot/commit and cannot be called per-point;

  `_apply_text` (`:325-339`) and `_delete_range` (`:301-309`) are low-level primitives without

  undo bookkeeping — multi-point coordination uses them as building blocks, with **one** `_commit`.

- `type_char` (`:356-423`) untouched; multi-point insertion goes through new primitives, no pairing semantics.

- `buffer.py` is 820 lines, already in the size-exemption list

  (`tests/test_architecture.py:231-236` `SIZE_EXEMPT_FILES`; rule

  `architecture-boundaries.md` §III.7); after changes plan-e backfills the line count.

- Inactive pane `ViewState` (`yate/session.py:237-243`) has only cursor/anchor

  two fields — the attached point set is **buffer (document) state**, not pane state; when splitting the same document

  each pane renders the same point set, so `ViewState` needs no extension.



### 5. ALT+C Availability Check (conclusion: idle, adopt directly)



- vim binding table (`keymaps/vim.py:118-189`): no `"\x1bc"`; `_handle_normal`'s

  hard-coded branches (`:419-640`) have no alt+c handling, unbound keys are swallowed (`:636-640`).

- vsc binding table (`keymaps/vsc.py:38-118`): no `"\x1bc"` (already has

  `<alt-backspace>`, `<alt-d>`, `\x1b[1;3A/B` three alt keys, no conflict).

- L3 `Editor.handle_key` has no alt+c intercept (see §IV.1 path A).

- Risk: on legacy terminals, pressing ESC and 'c' rapidly will be synthesized by Textual into alt+c

  (`ESCAPE_DELAY` re-emit, `textual/_xterm_parser.py:176-198`); under Windows

  yate driver's record path intercepts `ALT+C` records directly (`record_key_override`),

  bypassing that synthesis; risk is limited to non-Windows environments (non-goal).



### 6. vim State Machine and vsc Keybinding Access Points



- `handle_key` routes by mode (`vim.py:194-222`): INSERT →

  `_handle_insert` (`:255-287`), VISUAL/VISUAL_LINE → `_handle_visual`,

  rest → `_handle_normal` (`:419-640`). Multi-cursor adds no new VimMode enum value —

  the active state is simply `buf.extra_cursors` being non-empty (avoiding `mode_chip` mapping table,

  `drop_visual`, and the cascading changes to all mode checks; chip copy is decided by buffer state,

  see plan-d).

- vsc is a modeless `Keymap`, `handle_key` base class looks up the binding table directly (`base.py:327-332`),

  unbound typed characters go through `handle_unbound` (`base.py:334-347`) — adding the multi-point branch in

  this single function covers all vsc typed characters (vim's INSERT has its own branch,

  plan-b wires it separately).



### 7. Status Bar



`mode_chip(prompt, keymaps)` (`yate/editor_view/statusbar.py:32-52`):

prompt priority → vim mode mapping → fallback `"VSC"`. The multi-cursor chip needs to read buffer,

signature extended to `mode_chip(prompt, keymaps, buf)`; two call sites:

`StatusBar.refresh_status` (`:99`, has `self.session`) and

`Editor.mode_label` (`yate/editor.py:785-791`, the smoke script asserts via it).

`V-COLUMN` display priority: after prompt, before vim mapping — when multi-cursor is active, `V-COLUMN` shows regardless of

keymap/mode (reusing abandoned branch `e3d076e`'s copy convention,

color from `t.mode_visual_bg`).



## V. Sub-Plan Index and Execution Waves



| Wave | Sub-plan | Exclusive files (product / test) | Dependency |
|---|---|---|---|
| wave-1 | `multi-cursor-buffer-model-plan-a.md` | `yate/editor_core/buffer.py`; `tests/test_editor_core.py` | none |
| wave-2 | `multi-cursor-keymaps-plan-b.md` | `yate/keymaps/base.py`, `yate/keymaps/vim.py`, `yate/keymaps/vsc.py`; `tests/test_vim_keymap.py`, `tests/test_vsc_keymap.py`, `tests/test_key_notation.py` | a |
| wave-2 | `multi-cursor-actions-mouse-plan-c.md` | `yate/actions.py`, `yate/flows/mouse_flows.py`; `tests/test_action_table.py`, `tests/test_app_mouse.py` | a |
| wave-2 | `multi-cursor-render-chip-plan-d.md` | `yate/editor_view/editor.py`, `yate/editor_view/statusbar.py`, `yate/editor.py`; `tests/test_app_render.py`, `tests/test_mode_chip.py` (new) | a |
| wave-3 | `multi-cursor-smoke-docs-plan-e.md` | `tools/smoke_test/scenarios/` (new scenarios), `yate/docs/manual.en.md`, `yate/docs/manual.zh.md`, `.trae/rules/architecture-boundaries.md` (line-count backfill) | a, b, c, d |



**Wave discipline**: Files within the same wave do not overlap and can be dispatched in parallel (wave-2 in 2~3 batches per subagent-workflow: `{b,c}` + `{d}`); waves are serial — only when all acceptance commands of the previous wave exit with code 0 does the next wave begin; each wave ends with one run of that wave's relevant tests + targeted pyright regression.



```mermaid

flowchart TD

    A["plan-a<br/>buffer multi-cursor model + multi-point primitives<br/>(L0 editor_core)"] --> B["plan-b<br/>vim/vsc keybinding wiring<br/>(L0 keymaps)"]

    A --> C["plan-c<br/>multi-point actions + ALT+click<br/>(L3 actions + mouse_flows)"]

    A --> D["plan-d<br/>multi-point rendering + V-COLUMN chip<br/>(L2 editor_view + editor.py)"]

    B --> E["plan-e<br/>smoke + manual + line-count backfill<br/>(tools + docs)"]

    C --> E

    D --> E

```



### Data Flow (post-implementation multi-cursor state flow)



```mermaid

flowchart LR

    subgraph 输入源

        K1["vim ALT+C<br/>(keymaps/vim)"]

        K2["vsc ALT+C binding<br/>(actions add_cursor_below)"]

        M["vsc ALT+mouse click<br/>(mouse_flows meta branch)"]

        T["typed chars / backspace / enter<br/>(vim _handle_insert, base handle_unbound)"]

    end

    subgraph L0 模型

        BUF["TextBuffer<br/>extra_cursors: list[Pos]<br/>insert_at_points / delete_at_points<br/>one _commit = one undo step"]

    end

    subgraph 消费者

        R["EditorView.render_line<br/>draw S_CURSOR per point"]

        SB["statusbar.mode_chip<br/>V-COLUMN"]

        U["undo/redo<br/>_Snapshot.extra_cursors"]

    end

    K1 --> BUF

    K2 --> BUF

    M --> BUF

    T --> BUF

    BUF --> R

    BUF --> SB

    BUF --> U

```



### Multi-Cursor Mode State Machine (vim side)



```mermaid

stateDiagram-v2

    [*] --> NORMAL

    NORMAL --> NORMAL : motion (original behavior, only main cursor moves)

    NORMAL --> MULTI : ALT+C (add point at same column on next line below last point)

    MULTI --> MULTI : ALT+C (keep adding points) / A a I i (enter INSERT, multi-point edit)

    MULTI --> NORMAL : ESC (clear attached points) / d y c x p u commands (clear first then execute)

    MULTI --> INSERT : i a I A

    INSERT --> MULTI : typed chars/backspace/enter (multi-point coordination)

    INSERT --> NORMAL : ESC (clear attached points + return to NORMAL)

```



## VI. What "Abandon Column Mode" Means Specifically in This Branch



The baseline is master (`5d0c9ea`); master has no column-mode code, so **no deletion action**.

Treatment list for reference implementation against the abandoned branch (`feat/vim-column-mode`):



**Adopt (equivalent rebuild)**

1. `V-COLUMN` chip: the copy (all-caps convention, master §IX.6) and the "display when column-like state is active" timing semantics (source `e3d076e`; this task changes the trigger to multi-cursor activation, reimplemented in

   plan-d, code not ported).

2. Mouse Alt channel uses `event.meta` (Textual 8.2.8 SGR bit 8), **not**

   `event.alt` (attribute does not exist; source: abandoned branch §IX.4 measured).

3. The smoke scenario asserting the chip via `Editor.mode_label()` (`e3d076e`'s

   `tools/smoke_test/scenarios/vim_advanced.py` pattern).



**Explicitly excluded (executors must not dig up these behaviors)**

1. The entire block-selection model: `block` flag, `begin_block_selection`,

   `block_region`, `selected_block_text`, `yank_block`, `delete_block`,

   `insert_block`, `replace_block` (source `fbf7ad0`) — strongly coupled with anchor/cursor

   dual-state, the common root of three manually verified problems.

2. `VimMode.VISUAL_BLOCK` and the Ctrl+V entry (source `b222f22`) — entry key is

   unreachable on WT (§IV.2 root cause 2.1).

3. `select_block_left/right/up/down` actions and vsc `<alt-shift-*>` bindings

   (source `2dc3015`) and the alt+shift pipeline fix (`55e7823`) — not needed by the new design,

   master pipeline gap registered as known limitation.

4. Mouse Alt+**drag** column selection (source `aec6da9`) — the new interaction is ALT+**click** to add

   a cursor; clicking does not start a drag.

5. Block-aware clipboard (block branches of cut/copy/paste, source `2dc3015`).

6. `_Snapshot`/`set_cursor` block-preservation branches — the undo snapshot extension only adds the

   `extra_cursors` field; `set_cursor` semantics unchanged.



## VII. Architecture Boundary Check (whole task)



- **R4**: `keymaps/*` multi-point branches only read/write `TextBuffer` (L0→L0), no

  `editor_view` imports introduced.

- **R10 (single dispatch)**: All new key paths reuse the existing `EditorView.on_key →

  Editor.handle_key → keymap.handle_key` single dispatch; mouse reuses

  `_forward_mouse` single forward, support_mouse gate automatically covers meta clicks.

- **R2/R6/R8**: No new Protocol, TYPE_CHECKING, EventBus; cursor points pass

  `Pos` (built-in tuple), no new callback aliases (`test_callable_aliases_use_type_statements`

  surface untouched).

- **R11**: `mouse_flows.py`'s `editor_view` import is a frozen surface

  (`UI_FROZEN_FILES`), no new registration.

- **R12**: New logs use module-level `log = tracing.get_logger(__name__)`, lazy

  `%` placeholders (buffer.py already has this; new calls follow the same rule).

- **Naming guard**: No new `*Host/*Ops/*Controller`; `mode_chip` stays a pure function.

- **Size exemption**: `editor_core/buffer.py`, `keymaps/vim.py` backfill rule-text line counts per

  §III.7 after modification (plan-e completes uniformly; the `SIZE_EXEMPT_FILES` set itself unchanged).

- **`tests/test_architecture.py` needs no new guard cases** (above clauses have no new touched

  surface); each sub-plan's acceptance includes `pytest tests/test_architecture.py -q` regression,

  confirming 28 cases stay green.



## VIII. Global Risks and Rollback



| Risk | Mitigation |
|---|---|
| Multi-point insertion row drift (when a multi-point contains `\n`, earlier points' insertion invalidates later points' row) | plan-a primitives process in **descending** (row, col) order (same row, larger column first), and dedupe adjacent same-position points; test case pins three rows three points + newline-containing insertion |
| `extra_cursors` out of bounds (after undo/redo/external rewrite, points land on shortened lines) | `_restore` and `set_cursor` clamp by the same rule; `insert_at_points`/`delete_at_points` clamp at entry; plan-a cases cover out-of-bounds points silently clamping |
| Main cursor selection overlapping with multi-cursor (selection present while adding points) | Before entering multi-cursor (add_cursor_below / add_cursor_at / meta click) clear main selection (anchor=None); test case pins it |
| ALT+C ambiguity with ESC+'c' rapid press on legacy terminals | Windows's two driver paths bypass Textual's ESC+ synthesis (record path chord intercept, WT frame path structured); registered as non-Windows known limitation |
| Multi-point rendering interacting with end-of-line block cursor (`cursor_col == len(line)`) | plan-d reuses the main cursor's `cells.append(" ")` end-of-line block logic per point; `render_line` snapshot cases cover end-of-line points |
| `mode_chip` signature-change call-site omission | Only 2 call sites in the whole repo (`statusbar.py:99`, `editor.py:791`), plan-d changes each and adds new `tests/test_mode_chip.py` |
| Line-count growth triggering size review | `buffer.py`/`vim.py` already exempt, plan-e backfills rule-text line counts |
| Rollback | Each sub-plan commits independently (`feat(editor-core): ...` etc.); single-wave rollback `git revert <that wave's commit>`, no cross-file between waves, no mutual entanglement |



## IX. Master Gate (wave-3 closeout, executed by main agent)



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m tools.smoke_test run --no-color

```



After exit code 0, backfill docs per `task-orchestration.md` and commit. Manual verification (no

automated substitute, run `python -m yate` inside Windows Terminal):



1. **vim keybindings**: In NORMAL press `ALT+C` two or three times → multiple cursors appear, chip shows

   `V-COLUMN`; press `i` and type → all points insert synchronously; `ESC` → return to NORMAL and

   attached points vanish, chip restored; `j/k/h/l/w/b` always only move the main cursor.

2. **vsc keybindings**: `ALT+click` multiple places → cursors appear at each; type directly → multi-point sync;

   Backspace → multi-point sync delete; arrow keys only move main cursor; `ESC` clears; normal left

   click clears and moves cursor; `Ctrl+Z` undoes the whole multi-point edit in one step.

3. **Regression**: Single-cursor typing/backspace/newline/undo identical to before the change; vim modes, vsc

   shortcuts no regression (smoke 107-scenario baseline + plan-e's 2 new multi-cursor scenarios).



## X. Execution Log (2026-10-10, closeout backfill)



### Wave Execution and Commits



| Wave | Sub-plan | Commit | Result |
|---|---|---|---|
| Plan | Master plan + 5 sub-plans | `85b5079` `docs(plan)` | — |
| wave-1 | plan-a (buffer multi-cursor model) | `5607a13` `feat(editor-core)` | 16 new cases all green |
| wave-2 | plan-b (vim/vsc keybinding wiring) | `30bd333` `feat(keymaps)` | 15 new cases all green |
| wave-2 | plan-c (multi-point actions + ALT+click) | `a0a9a98` `feat(actions)` | 10 new cases all green |
| wave-2 | plan-d (multi-point rendering + V-COLUMN chip) | `4ebbe8f` `feat(editor-view)` | 9 new cases all green |
| wave-3 | plan-e (smoke + bilingual manual + line-count backfill) | `7ca2c87` `docs(manual)` | 2 scenarios 37 checks; full smoke 109/109 |
| Iteration | Review W-1/W-2 fixes | `e1e8a72` `fix(editor-core)` | Restored mistakenly deleted S40 test tail + added 2 boundary cases |



### Decisions and Deviations During Execution (all measured and evidenced)



1. **plan-b**: 2 assertion typos in the plan corrected per measured semantics (`insert_at_points` inserts before the point);

   `_handle_insert` arrow keys per plan's parentheses do **not** clear (self-consistent with NORMAL motion),

   `\t`/`\x1b[3~`/ctrl-w/ctrl-u clear.

2. **plan-c**: `clear_selection` action renamed `_clear_selection` and clears attached points first;

   `_on_down` order executes per plan code block (`buffer_pos_from_mouse` checks None early).

3. **plan-d**: Test helper switched to Textual 8.x's `Strip` direct iteration (`Strip.segments`

   attribute does not exist); `mode_chip` all 9 `mode_chip(` occurrences in the repo checked one by one, both production call sites adapted.

4. **plan-e**: Manual's actual path is `yate/resources/manual.*.md` (plan mistakenly wrote

   `yate/docs/`, executed per repo reality); smoke mouse synthesis uses `pilot.click(..., meta=True)`

   (same caliber as plan-c cases); line-count backfill measured via `splitlines()` caliber

   (`vim.py` 1178, `buffer.py` 994).

5. **Review fix (`e1e8a72`)**: W-1 plan-d accidentally deleted the last three lines of

   `test_doc_search_enter_flushes_pending_query_immediately` when inserting a render case, restored per

   master original; W-2 added two boundary cases "column 0 merges with previous line" and "no-op at end-of-line on document's last line". 5 S-level suggestions registered as minor, non-blocking (see review record).



### Closeout Gate Measurements (main agent executed, 2026-10-10)



| Command | Result | Exit code |
|---|---|---|
| `pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations | 0 |
| `pytest tests/ -q` | All green (review re-verified ~2107 passed) | 0 |
| `pytest tests/test_architecture.py -q` | 28 passed | 0 |
| `pytest tests/ --cov=yate --cov-branch --cov-fail-under=75` | TOTAL **91.50%** | 0 |
| `python -m tools.smoke_test run --no-color` | **109/109 scenarios, 1323/1323 checks** | 0 |



Review (code-review-expert playbook) conclusion: no blocker; 2 major (W-1/W-2) all

fixed and re-reviewed, 5 minor registered as S-level non-blocking. Review record:

[`.trae/reviews/2026-10-10-multi-cursor.md`](../../reviews/2026-10-10-multi-cursor.md).

Manual verification items (Windows Terminal interactive smoke, master §IX list) pending user execution.
