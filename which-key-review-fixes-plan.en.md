# which-key review fixes plan

Source: TRAE-code-review review of the feat/which-key branch (2026-10-18); user approved fixing all 5 items.

Execution location: worktree `D:\Programming\yate-which-key` (feat/which-key branch).

## I. Goals and Non-Goals

**Goals**: Fix the 5 issues from the review report — the ctrl+w panel gap when explorer is focused (major),

the inaccurate `pending_prefix` docstring, sinking the reserved set ownership, equating the RESERVED_KEYS test,

and pinning WINDOW_CHORDS in sync with the hint string.

**Non-Goals**: Do not change which-key's functional shape or panel rendering; do not touch the R9/R11/R14 registry surface;

do not adjust the `:check-keys` report format; do not split any over-threshold files.

## II. Alternatives Considered and Rejection Rationale

### Issue 1 (explorer ctrl+w refresh gap)

- **Selected**: The state owner `WindowFlows` adds a callback field `on_chord_change`, notified uniformly at

  the two flip points of `_window_pending`; the manual `whichkey.refresh()` in `Editor.handle_key` is removed (single-point notification, dual-path coverage).

- Rejected A (explorer injects a composite lambda `window_prefix` with a trailing refresh):

  burying the refresh semantics inside the wiring expression makes the explorer side hard to read, and the cancel path (returns False)

  still has no notification point, so the panel-hang bug on editor-focus arming and explorer-key cancel cannot be fixed.

- Rejected B (reordering `_build_pane_stack` construction so `on_chord_change` is a WindowFlows constructor argument):

  although WhichKeyFlows' `window_pending` probe lambda is lazily evaluated, reordering the assembly touches the wave-e-locked

  assembly comments and ordering semantics — risk outweighs benefit; the `explorer_tree.window_prefix = ...` two lines above

  in the same function already established the post-hoc binding precedent.

### Issue 3 (reserved set ownership)

- **Selected**: The `Keymap` base class adds a class attribute `reserved_keys: frozenset[str] = frozenset()`,

  `VimKeymap` overrides it to `RESERVED_KEYS`; `conflicts_report` reads

  `self.keymaps.active.reserved_keys`, removing the `name == "vim"` check and the `RESERVED_KEYS` import. The keymap self-describes; L3 does not know concrete keymap names.

- Rejected (`getattr(keymap, "RESERVED_KEYS", ...)` duck typing): an implicit convention,

  requires `# type: ignore` or cast under pyright strict, violating §III.3.

### Issue 5 (hint string sync)

- **Selected**: Extract the hint string as a `window_flows` module constant `WINDOW_CHORD_HINT` (original string verbatim),

  and add a drift-guard test in `tests/test_whichkey_flows.py`: assert that every descriptive word in `WINDOW_CHORDS` appears in the constant.

- Rejected (assembling the hint string from WINDOW_CHORDS): would require window_flows to import whichkey_flows in reverse

  (which carries editor_view coupling) — wrong direction; and could not reproduce the hand-formatted grouped-spacing shape.

## III. Step-by-Step Implementation

### Step 1 — WindowFlows chord-state notification callback (fixes Issue 1)

- Input: `yate/flows/window_flows.py`

- Changes:

  1. `__init__` adds the field declaration `self.on_chord_change: Callable[[], None] | None = None`;

  2. Add a private method `_set_window_pending(value: bool) -> None`: writes state +

     calls `on_chord_change` when non-None;

  3. The two flip points in `try_window_prefix` (consume `= False`, arm `= True`) now go through this method;

  4. Extract the hint string as module constant `WINDOW_CHORD_HINT` (verbatim literal, with a drift-guard comment),

     `try_window_prefix` uses the constant instead.

- Output: every chord-state flip necessarily notifies observers, including the explorer path.

- Acceptance: `python -m pytest tests/test_window_flows.py tests/test_whichkey_flows.py -q` all green.

### Step 2 — Editor wiring switched to single-point notification (closes Issue 1)

- Input: `yate/editor.py`

- Changes:

  1. In `_build_pane_stack`, after constructing `WhichKeyFlows`, add

     `ed.window_flows.on_chord_change = ed.whichkey.refresh`

     (following the `explorer_tree.window_prefix` precedent);

  2. In `handle_key`'s `try_window_prefix` branch, remove the manual `self.whichkey.refresh()`

     (callback already covers it), keep `return True`;

  3. Add an `on_chord_change` description to the assembly-order comment.

- Output: refresh is single-pointed; the explorer-focus arm/consume/cancel chord panel all follow along.

- Acceptance: `python -m pyright yate/` zero diagnostics.

### Step 3 — Sink reserved set into keymap (fixes Issue 3)

- Input: `yate/keymaps/base.py`, `yate/keymaps/vim.py`, `yate/flows/whichkey_flows.py`

- Changes:

  1. `Keymap` adds class attribute `reserved_keys: frozenset[str] = frozenset()` (with comment:

     the set of raw keys swallowed by the hardcoded branch; empty for table-driven keymaps);

  2. `VimKeymap` overrides `reserved_keys = RESERVED_KEYS`;

  3. `WhichKeyFlows.conflicts_report` removes the `name == "vim"` branch and

     the `RESERVED_KEYS` import, instead passes `self.keymaps.active.reserved_keys`, docstring synced.

- Output: the `conflicts.py` injection design is unchanged; L1 self-describes.

- Acceptance: `python -m pytest tests/test_keymaps_conflicts.py tests/test_whichkey_flows.py -q` all green.

### Step 4 — vim docstring and RESERVED_KEYS test equivalence (fixes Issues 2, 4)

- Input: `yate/keymaps/vim.py`, `tests/test_vim_keymap.py`

- Changes:

  1. `pending_prefix` docstring corrected to describe accurately: order is count, operator, prefix

     (example `2df`); `"` is shown only while awaiting the register letter, and folds away with op arming once the letter lands;

  2. `test_reserved_keys_match_hardcoded_consumers` changed to a literal full-set equivalence assertion

     (enumerate all 9 keys as literals), keeping the `"0"` / F1 exclusion assertions and semantic comments.

- Output: docs and implementation agree; set additions/removals are forced into sync at the test surface.

- Acceptance: `python -m pytest tests/test_vim_keymap.py -q` all green.

### Step 5 — Hint-string drift-guard test (fixes Issue 5)

- Input: `tests/test_whichkey_flows.py`

- Changes: add `test_window_chord_hint_covers_whichkey_rows`: take the set of descriptive words from `WINDOW_CHORDS`,

  and assert each word appears in `window_flows.WINDOW_CHORD_HINT`.

- Output: a test fails if either copy of the text drifts.

- Acceptance: `python -m pytest tests/test_whichkey_flows.py -q` all green.

### Step 6 — Full gate

- Acceptance commands (run from worktree root, interpreter uses the main worktree's venv):

  `D:\Programming\yate\.venv\Scripts\python.exe -m pyright yate/ tests/ tools/`

  `D:\Programming\yate\.venv\Scripts\python.exe -m pytest tests/ -q`

- Backfill the plan doc with measured results and deviation notes.

## IV. Changed-Files List

| File | Step |
|---|---|
| `yate/flows/window_flows.py` | 1 |
| `yate/editor.py` | 2 |
| `yate/keymaps/base.py` | 3 |
| `yate/keymaps/vim.py` | 3, 4 |
| `yate/flows/whichkey_flows.py` | 3 |
| `tests/test_vim_keymap.py` | 4 |
| `tests/test_whichkey_flows.py` | 5 |
| `.trae/documents/which-key-review-fixes-plan.md` | backfill |

## V. Risks and Rollback

- **Risk 1**: the `on_chord_change` callback triggers refresh synchronously inside `try_window_prefix`,

  and refresh internally calls the `_window_pending()` probe again — no reentrant write, no cycle (read-only probe).

- **Risk 2**: after removing the manual refresh in `Editor.handle_key`, if the callback is unwired (theoretically impossible:

  `_build_pane_stack` assigns unconditionally), the panel degrades to not following along — covered by the Step 6 full suite and

  the existing test_whichkey_flows decision-order cases.

- **Risk 3**: the new `Keymap` class attribute is inherited by extension-system subclasses — the empty-set default semantics are unchanged,

  the `find_key_conflicts` injection surface is unaffected.

- **Rollback**: lands as a single commit; `git revert` reverts it wholesale; no data/config migration.

## VI. Flowchart (notification path after Issue 1 fix)

```mermaid

flowchart LR

    subgraph 触发路径

        A["EditorView 聚焦按键"] --> C["Editor.handle_key"]

        B["ExplorerTree 聚焦按键<br/>on_key 直调 window_prefix"] --> D

        C -->|ctrl+w / 第二键| D["WindowFlows.try_window_prefix"]

    end

    D -->|翻转 _window_pending| E["_set_window_pending<br/>on_chord_change()"]

    E --> F["WhichKeyFlows.refresh"]

    F --> G["面板显示 / 清隐"]

    D -->|返回 True/False| H["调用方按 R10 处理"]

    style E fill:#c8e6c9,color:#1a5e20

    style F fill:#bbdefb,color:#0d47a1

```

## VII. Execution Results and Deviation Notes (backfilled 2026-10-18)

**Measured gate** (worktree `D:\Programming\yate-which-key`, interpreter `.venv\Scripts\python.exe`):

- `python -m pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**;

- `python -m pytest tests/ -q` → **exit 0, all green** (including the existing chord-path case

  `test_app_panes.py::test_vim_window_prefix_cancelled_by_other_keys`);

- `python -m pytest tests/test_architecture.py -q` → **35 passed** (guard surface regressed nowhere);

- Affected subset verified first: `test_whichkey_flows.py + test_vim_keymap.py +

  test_keymaps_conflicts.py` total 174 passed.

**Deviation notes**:

1. The plan's Step 1/Step 6 acceptance commands wrote `tests/test_window_flows.py` — that file does not exist

   (ctrl+w chord behavior tests actually live in `tests/test_app_panes.py`); executed under the real file name,

   covered by the full suite, acceptance semantics unchanged;

2. Two small additions beyond the plan's literal text (same Step 3/4 output semantics):

   `tests/test_vim_keymap.py` gained `test_vim_keymap_carries_reserved_keys_hook`

   (pins VimKeymap.reserved_keys is RESERVED_KEYS, VscKeymap is empty set);

   `tests/test_whichkey_flows.py` gained

   `test_reserved_keys_come_from_the_active_keymap` (pins the flow reads only the active keymap's

   hook, no longer compares keymap names);

3. When Step 3 landed, the `VimKeymap` class docstring was expanded from one sentence to multiple lines (merging the original "Pending chord

   state" section with the new reserved_keys explanation section); all other file changes match the plan.

**Conclusion**: All 5 review issues fixed, gate all green, no open items.
