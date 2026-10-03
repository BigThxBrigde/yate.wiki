# diff-review-fixes-plan (diff-tool second-round review issue registry + fixes)


来源：feat/diff-tool 分支二轮评审（python-code-review 六维框架，本轮产出 4 条，
此前 code-review-expert 一轮已修项 W1/S1/S4 与 backlog S2/S3/S5 不在本任务范围）。

本文件同时充当 issue 登记册：下表即本轮全部 issue 的登记与修复状态，收尾时回填实测结果。


## I. Goals and Non-Goals


**Goals**


1. Register the 4 second-round review issues (registry in §II of this file).

2. Fix all 4:

   - R1 (WARNING) vim `a` cross-line at end of line;

   - R2 (WARNING) every keystroke in edit mode triggers full re-diff without debounce;

   - R3 (SUGGESTION) `DiffPane.role` dead parameter and wrong 3way assignment;

   - R4 (SUGGESTION) `check_sizes` speculative helper with zero production calls.

3. Pass all gates (pyright zero diagnostics / pytest all green / architecture 22 cases / coverage ≥75).


**Non-Goals**


- backlog S2 (key table constantization), S3 (vim e/q pass-through), S5 (`:diff` space path) — already registered as leftovers in diff-tool-plan.md; S5 is explicitly an independent task and is not touched in this task.

- Do not modify L0 `yate/editor_core/diff.py` (all 4 items this round are in the L2/test layer).

- No new features, no keymap design changes.


## II. Issue Registry (fill in status column at wrap-up)


| # | 级别 | 位置 | 问题 | 状态 |
|---|---|---|---|---|
| R1 | WARNING | yate/editor_view/diffview.py:154-156 | `append_at` uses `move_right()`, crossing lines at EOL (buffer.py:503-506), inconsistent with the main vim keymap (keymaps/vim.py:517-519 `set_cursor` clamp) semantics | Fixed (commit 8770b9f, guard case test_vim_append_at_eol_stays_on_line) |
| R2 | WARNING | yate/editor_view/diffview.py:609-612 → 658-675 | In edit mode every keystroke `PaneChanged` → `_recompute()` reruns difflib in full (worst case O(n·m)) + `_states_*` full rebuild; under `MAX_DIFF_LINES=20000` limit, continuous typing can stall the UI loop | Fixed (commit 8770b9f, 0.15s debounce + latch semantics fix, guard case test_debounced_recompute_applies_burst) |
| R3 | SUGGESTION | yate/editor_view/diffview.py:251, 595 | `DiffPane.role` stored but zero production/test references (dead parameter), and the compose 3way branch `(_2WAY_ROLES + _3WAY_ROLES)[i]` gets "left"/"right"/"base" instead of "base"/"local"/"remote" | Fixed (commit 8770b9f, removed param/attribute/arg) |
| R4 | SUGGESTION | yate/editor_view/diffview.py:73-90 | `check_sizes` only referenced by tests/test_diffview.py; the production path overlays.py compares `MAX_DIFF_LINES` directly (to report the filename); violates "do not add abstraction for hypothetical needs" | Fixed (commit 8770b9f, removed function and unit test; oversized rejection now locked by integration case test_command_diff_oversized_file_reports_and_stays via the real entry point) |
| R5 | SUGGESTION | yate/editor_view/diffview.py:169 | Deviation found: vim key table `"$"` entry never matches — Textual normalizes `$` to `dollar_sign` (probe `_character_to_key` confirms: `'$'→'dollar_sign'`, `'0'→'0'`); R1 guard case first pressed `$` and cursor didn't move, exposing this | Fixed (commit 8770b9f, key name changed to `dollar_sign`, locked with R1 case) |


Companion finding (verified this round, handled alongside R4): `open_diff`'s `>MAX_DIFF_LINES` rejection branch has no coverage in test_diff_integration.py (grep evidence: 0 hits); after R4 removes the `check_sizes` unit test, this path would be entirely untested — must add 1 integration case.


## III. Alternatives and Rejected Rationale


**R1 (append_at)**


- Chosen: `set_cursor((row, col + 1))` relies on its in-line clamping — structurally identical to the main vim keymap, one-line fix; semantics locked by keymaps/vim.py:517 comment and buffer.py:319-327 contract.

- Rejected: modify `TextBuffer.move_right()` to add a no-cross-line parameter — touches L0 public API, affecting all callers of the main editor; fixing an L2 semantic issue shouldn't touch the L0 contract.

- Rejected: hand-write `if col < len(line): move_right()` inside `append_at` — works but bypasses the clamp contract, one more line than `set_cursor` and no longer structurally identical to the main keymap.


**R2 (debounce)**


- Chosen: `asyncio.get_running_loop().call_later(0.15, _recompute)` with a single handle collapse — architecture rule §IV explicitly states "use asyncio.get_running_loop().call_later for debounce timers"; `_recompute` entry uniformly cancels the handle; copy/undo and other direct-call paths keep synchronous recompute unchanged.

- Rejected: `self.set_timer(...)` (Textual Timer) — functionally equivalent but inconsistent with the call_later form mandated by the architecture rule, and Timer lifecycle is managed by the widget tree, making cancellation semantics less straightforward than a bare handle.

- Rejected: disable editing / downgrade prompt for large files — changes the feature surface, out of fix scope.

- Rejected: debounce only on content change, immediate recompute on mode switch — mode switch doesn't need recompute anyway (states don't depend on editing); splitting into two paths adds unnecessary branches.


**R3 (role)**


- Chosen: remove `role` parameter and argument passing (YAGNI, zero references repo-wide).

- Rejected: correct to take `roles[i]` by mode — restoring a "correct" assignment for a dead parameter writes code for a non-existent consumer; if a semantic role is needed in the future, derive it from `self._labels`/pane order then.


**R4 (check_sizes)**


- Chosen: remove function + unit test, add 1 `open_diff` oversized-file rejection integration case to cover the real path.

- Rejected: keep and annotate "no production caller" — leaving dead code for a future caller is worse than adding it back then (cost to add back then ≈ cost to keep now).


## IV. Step-by-Step Implementation Plan


### Step 0 Registration and Plan (this file + cross-reference)


- Input: second-round review report (session log).

- Files changed: this file is new; `.trae/documents/diff-tool-plan.md` leftovers section adds one cross-reference line ("second-round review 4 items → diff-review-fixes-plan.md").

- Output: registration complete, commit `docs(plans): register diff second-review findings`.

- Acceptance: document readable, table complete (manual check).


### Step 1 wave-a: diffview.py four fixes + tests (single-wave serial)


Files changed:


1. `yate/editor_view/diffview.py`

   - R1: `append_at` changed to `set_cursor` clamping form (with comment explaining structural identity with main keymap);

   - R2: module constant `RECOMPUTE_DEBOUNCE_SECONDS: float = 0.15`; `import asyncio`;

     `__init__` adds `self._recompute_handle: asyncio.TimerHandle | None = None`;

     `_pane_changed` changed to cancel old handle + `call_later` schedule `_recompute`;

     `_recompute` entry cancels and clears handle (copy/undo direct calls auto-swallow pending debounce);

     add `DiffScreen.on_unmount` to cancel residual handle (docstring notes no leak on screen pop);

   - R3: `DiffPane.__init__` removes `role` parameter and `self.role`; `compose()` removes `role=` argument;

   - R4: remove `check_sizes`; rewrite `MAX_DIFF_LINES` comment block (drop `check_sizes` reference, keep open_diff direct-check semantics note).

2. `tests/test_diffview.py`

   - remove `check_sizes` import and `test_oversized_file_rejected_constant`;

   - change `await pilot.pause()` in `test_edit_mode_types_into_focused_buffer` to `await asyncio.sleep(0.2)` (cross the 0.15s debounce window);

   - add `test_vim_append_at_eol_stays_on_line`: vim key table `$` to EOL → `a` → type, assert character lands on current line and cursor row unchanged (R1 guard);

   - add `test_debounced_recompute_applies_burst`: in edit mode press two keys in a row then `await asyncio.sleep(0.3)`, assert both keys landed and regions consistent (R2 behavior guard).

3. `tests/test_diff_integration.py`

   - add oversized-file rejection case: write `MAX_DIFF_LINES + 1` lines to tmp, go through `open_diff` entry, assert message prompt "too large" and no screen pushed (R4 companion coverage).


Acceptance commands (inside worktree, sandbox `.venv`):


```text

python -m pyright yate/ tests/ tools/          # 0 errors, 0 warnings

python -m pytest tests/test_diffview.py tests/test_diff_integration.py tests/test_editor_core_diff.py -q

python -m pytest tests/test_architecture.py -q  # 22 passed

```


### Step 2 Wrap-up


- Main agent runs full gates personally: `python -m pyright yate/ tests/ tools/` (0 diagnostics);

  `python -m pytest tests/ -q` (all green, expected 1613 passed baseline with -1 delete +3 add);

  coverage `--cov-fail-under=75`.

- Fill in this file: registry status column, execution log (real numbers/exit codes/deviations).

- Commit per `git-commit-message.md`: `fix(diffview): ...` (Step 1 artifact) and `docs(plans): ...` (fill-in) as separate commits; commit only, no push.


## V. Risk List and Rollback Paths


| Risk | Mitigation | Rollback |
|---|---|---|
| debounce change breaks existing timing cases (pilot.pause no longer waits long enough) | Only 1 case involves recompute timing (test_edit_mode_types…), changed to sleep(0.2); other cases use copy/undo synchronous path unaffected | restore `_pane_changed` direct `_recompute` call, single revert |
| residual `call_later` handle runs `_recompute` on a unmounted widget after screen pop | `on_unmount` cancel + `_recompute` entry idempotent (read-only buffers recompute no side effects, query_one on unmounted screen throws — covered by cancel) | same as above |
| deleting `check_sizes` leaves oversized path with no guard | companion integration case added (§IV Step 1.3) | revert |
| deleting `role` affects unknown construction points | grep evidence shows only one compose construction + zero `.role` reads; pyright repo-wide zero diagnostics as backstop | revert |


Rollback overall path: each step independently committed, `git revert` the corresponding single commit suffices; no data/format migration.


## VI. Debounce Interaction Diagram (key event flow after R2 change)


```mermaid
flowchart LR
    A["编辑键命中<br/>(pane.on_key stop)"] --> B["post PaneChanged"]
    B --> C{"已有待发句柄?"}
    C -->|是| D[cancel 旧句柄]
    C -->|否| E
    D --> E["call_later 0.15s<br/>调度 _recompute"]
    F["复制/撤销/on_mount<br/>直接调用 _recompute"] --> G["入口取消待发句柄<br/>→ 同步重算"]
    E --> H["0.15s 后全量重算<br/>+ 派发 states + header"]
    G --> H
    H --> I["on_unmount<br/>cancel 残留句柄"]
```


## VII. Execution Log (fill in at wrap-up)


### Execution Overview


- Continuation task: reuse worktree `D:\Programming\yate-diff-tool` (feat/diff-tool branch), sandbox self-proves `.venv/Scripts/python.exe -c "import yate; print(yate.__file__)"` → points to that worktree ✓.

- Step 0 registration: commit `c06e789` `docs(plans): register diff second-review findings` (this file new + diff-tool-plan.md leftover cross-reference).

- Step 1 wave-a: all changes implemented personally (single-module precise small fixes, no sub-agent dispatched), commit `8770b9f` `fix(diffview): apply second-review fixes to diff screen` (3 files, +126/−46).


### Acceptance Measurements (all run personally by main agent)


- `python -m pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations** (same result after rerun post latch fix).

- Targeted: `pytest tests/test_diffview.py tests/test_diff_integration.py tests/test_editor_core_diff.py tests/test_architecture.py -q` → 60 passed (architecture 22 included).

- Full: `pytest tests/ -q --cov=yate --cov-fail-under=75` → exit code 0, 1621 collected (baseline 1619 +3 new −1 deleted; 1614 passed, 7 skipped), total coverage **90.73%** (threshold 75%); diffview.py **86%** (78% before fix, +8pp), overlays.py 86%.


### Deviation Log (relative to §IV Step 1 of this plan, all with measured basis)


1. **R5 (new, one-line fix out of scope)**: R1 guard case first run failed (`'rX1' != 'r1X'`) exposing the dead-key `"$"`; probe `textual.keys._character_to_key('$')` → `'dollar_sign'` confirmed, then key name corrected. Same file same key table, directly bound to R1 case, fixed this round and registered in the registry.

2. **R2 latch reset position fix**: in targeted retest `test_unsaved_close_requires_second_escape` failed (full run first passed by luck due to timing jitter) — escape exiting edit scheduled a debounced `_recompute` that fired exactly between the two escapes, unconditionally resetting `_confirm_close` and swallowing the close guard. Fixed by binding latch reset to content-change actions (`_pane_changed` / `_apply_copy` / `action_undo_pane`), `_recompute` became pure render refresh (docstring synced). After this fix both targeted and full reruns are green.

3. Plan expected "1613 passed baseline with -1 delete +3 add" vs measured 1621 collected discrepancy: plan estimated by passed count (1612+3=1615?), actual baseline collected 1619 (1612 passed + 7 skipped), 1621 = 1619 +3 −1, converting to passed 1614 — consistent with plan intent, merely a wording slip.


### Leftover TODOs (new this round)


- No new unfixed items. backlog S2/S3/S5 and W2 remainder kept as originally registered (diff-tool-plan.md leftovers); W2 remainder's "vim insert submode etc. untested lines" partially narrowed (R1/R5/R2 cases covered append, `$`, debounce paths), diffview.py 78% → 86%.
