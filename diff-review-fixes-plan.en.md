# diff-review-fixes-plan (diff-tool second-round review issue registry + fixes)



> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: document self-report is consistent with the code artifacts.

Prior code-review-expert first-round fixes W1/S1/S4 and backlog S2/S3/S5 are outside the scope of this task).

This file also serves as the issue registry: the table below is the registration and fix status of all issues in this round, with measured results backfilled at closing.



## I. Goals and Non-Goals



**Goals**



1. Register the 4 second-round review issues (registry table in §II of this document).

2. Fix all 4:

   - R1 (WARNING) vim `a` crosses line boundary at end of line;

   - R2 (WARNING) every keystroke in edit mode triggers a full re-diff with no debounce;

   - R3 (SUGGESTION) `DiffPane.role` is a dead parameter with a wrong 3way assignment;

   - R4 (SUGGESTION) `check_sizes` is a speculative helper with zero production calls.

3. Pass all gates (pyright zero diagnostics / pytest all green / architecture 22 cases / coverage ≥75).



**Non-Goals**



- Backlog S2 (key table constantization), S3 (vim e/q pass-through), S5 (`:diff` space path) — already registered as leftover todos in diff-tool-plan.md; S5 is explicitly a separate task and is untouched here.

- No changes to L0 `yate/editor_core/diff.py` (all 4 issues in this round are at the L2/test layer).

- No new features, no keybinding design changes.



## II. Issue Registry (status column backfilled at closing)



| # | Level | Location | Problem | Status |
|---|---|---|---|---|
| R1 | WARNING | yate/editor_view/diffview.py:154-156 | `append_at` uses `move_right()`, which crosses the line at the line end (buffer.py:503-506), inconsistent with the main vim keymap semantics (keymaps/vim.py:517-519 `set_cursor` clamping) | Fixed (commit 8770b9f, guard case test_vim_append_at_eol_stays_on_line) |
| R2 | WARNING | yate/editor_view/diffview.py:609-612 → 658-675 | In edit mode every keystroke `PaneChanged` → `_recompute()` fully reruns difflib (worst case O(n·m)) + rebuilds `_states_*` fully; under the `MAX_DIFF_LINES=20000` cap, continuous typing can stall the UI loop | Fixed (commit 8770b9f, 0.15s debounce + latch semantics fix, guard case test_debounced_recompute_applies_burst) |
| R3 | SUGGESTION | yate/editor_view/diffview.py:251, 595 | `DiffPane.role` is stored but has zero production/test references (dead parameter), and the compose 3way branch `(_2WAY_ROLES + _3WAY_ROLES)[i]` yields "left"/"right"/"base" instead of "base"/"local"/"remote" | Fixed (commit 8770b9f, removed parameter/attribute/argument) |
| R4 | SUGGESTION | yate/editor_view/diffview.py:73-90 | `check_sizes` is only referenced by tests/test_diffview.py; the production path overlays.py compares `MAX_DIFF_LINES` directly (to report the file name); violates "do not add abstractions for hypothetical needs" | Fixed (commit 8770b9f, removed function and unit test; oversized rejection now locked at the real entry point by integration case test_command_diff_oversized_file_reports_and_stays) |
| R5 | SUGGESTION | yate/editor_view/diffview.py:169 | Deviation discovered: the vim keymap `"$"` entry never matches — Textual normalizes `$` to `dollar_sign` (probe `_character_to_key` confirmed: `'$'→'dollar_sign'`, `'0'→'0'`); R1 guard case first hit `$` and the cursor not moving exposed it | Fixed (commit 8770b9f, key name changed to `dollar_sign`, locked by the R1 case) |



Related finding (verified this round, handled alongside R4): the `>MAX_DIFF_LINES` rejection branch of `open_diff` has no coverage in test_diff_integration.py (grep evidence: 0 hits). After R4 removes the `check_sizes` unit test, that path would be completely untested — must add 1 integration case.



## III. Alternative Options and Rejection Rationale



**R1 (append_at)**



- Chosen: `set_cursor((row, col + 1))` relies on its in-line clamping — structurally identical to the main vim keymap, a one-line fix; semantics locked by the comment at keymaps/vim.py:517 and the contract at buffer.py:319-327.

- Rejected: modify `TextBuffer.move_right()` to add a no-cross-line parameter — touches the L0 public API and affects all callers in the main editor; fixing an L2 semantics issue should not touch the L0 contract.

- Rejected: hand-write `if col < len(line): move_right()` inside `append_at` — works but bypasses the clamping contract, one more line than `set_cursor` and no longer structurally identical to the main keymap implementation.



**R2 (debounce)**



- Chosen: `asyncio.get_running_loop().call_later(0.15, _recompute)` single-handle collapse — architecture rule §IV explicitly states "use asyncio.get_running_loop().call_later for debounce timers"; the `_recompute` entry uniformly cancels the handle, while copy/undo direct-call paths keep synchronous recompute unchanged.

- Rejected: `self.set_timer(...)` (Textual Timer) — functionally equivalent but inconsistent with the call_later form mandated by the architecture rules, and Timer lifecycle is managed by the widget tree, making cancellation semantics less clear than a bare handle.

- Rejected: disable editing / downgrade prompt for large files — changes the feature surface, beyond the fix scope.

- Rejected: debounce only on content change, recompute immediately on mode switch — mode switch needs no recompute anyway (states do not depend on editing), splitting into two paths only adds branches.



**R3 (role)**



- Chosen: remove the `role` parameter and its argument (YAGNI, zero references in the whole repo).

- Rejected: fix it to take `roles[i]` by mode — restoring the "correct" assignment for a dead parameter means writing code for a non-existent consumer; if a semantic role is needed in the future, derive it then from `self._labels`/pane order.



**R4 (check_sizes)**



- Chosen: remove the function + unit test, and add 1 `open_diff` oversized-file rejection integration case to cover the real path.

- Rejected: keep it and annotate "no production caller" — leaving dead code waiting for a future caller is worse than adding it back when needed (cost to add back later ≈ cost to keep it now).



## IV. Step-by-Step Implementation Plan



### Step 0 Registration and Plan (this document + cross-reference)



- Input: second-round review report (session log).

- Files changed: this document newly created; `.trae/documents/diff-tool-plan.md` leftover-todo section appends one cross-reference line ("second-round review 4 items → diff-review-fixes-plan.md").

- Output: registration complete, commit `docs(plans): register diff second-review findings`.

- Acceptance: document readable, tables complete (manual check).



### Step 1 wave-a: diffview.py four fixes + tests (single-wave serial)



Files changed:



1. `yate/editor_view/diffview.py`

   - R1: `append_at` changed to `set_cursor` clamping form (with comment noting structural identity with the main keymap);

   - R2: module constant `RECOMPUTE_DEBOUNCE_SECONDS: float = 0.15`; `import asyncio`;

     `__init__` adds `self._recompute_handle: asyncio.TimerHandle | None = None`;

     `_pane_changed` changed to cancel old handle + schedule `_recompute` via `call_later`;

     `_recompute` entry cancels and clears the handle (copy/undo direct calls automatically swallow the pending debounce);

     add `DiffScreen.on_unmount` to cancel residual handle (docstring notes leak prevention on screen pop);

   - R3: `DiffPane.__init__` removes `role` parameter and `self.role`; `compose()` removes the `role=` argument;

   - R4: remove `check_sizes`; rewrite the `MAX_DIFF_LINES` comment block (drop `check_sizes` reference, keep the `open_diff` direct-check semantics note).

2. `tests/test_diffview.py`

   - Remove `check_sizes` import and `test_oversized_file_rejected_constant`;

   - Change `await pilot.pause()` to `await asyncio.sleep(0.2)` in `test_edit_mode_types_into_focused_buffer` (to span the 0.15s debounce window);

   - Add `test_vim_append_at_eol_stays_on_line`: vim keymap `$` to end of line → `a` →

     type, assert the character lands on the current line and the cursor row is unchanged (R1 guard);

   - Add `test_debounced_recompute_applies_burst`: after two consecutive keystrokes in edit mode

     `await asyncio.sleep(0.3)`, assert both keys are persisted and regions are consistent (R2 behavior guard).

3. `tests/test_diff_integration.py`

   - Add oversized-file rejection case: write `MAX_DIFF_LINES + 1` lines to tmp, go through the `open_diff` entry,

     assert the message prompts "too large" and no screen is pushed (R4 companion coverage).



Acceptance commands (inside worktree, sandbox `.venv`):



```text

python -m pyright yate/ tests/ tools/          # 0 errors, 0 warnings

python -m pytest tests/test_diffview.py tests/test_diff_integration.py tests/test_editor_core_diff.py -q

python -m pytest tests/test_architecture.py -q  # 22 passed

```



### Step 2 Closing



- Main agent runs all gates in person: `python -m pyright yate/ tests/ tools/` (0 diagnostics);

  `python -m pytest tests/ -q` (all green, expected baseline 1613 passed with -1 deleted +3 added);

  coverage `--cov-fail-under=75`.

- Backfill this document: registry status column, execution log (real numbers/exit codes/deviations).

- Commit per `git-commit-message.md`: `fix(diffview): ...` (Step 1 artifacts) and

  `docs(plans): ...` (backfill) as separate commits; commit only, do not push.



## V. Risk List and Rollback Paths



| Risk | Mitigation | Rollback |
|---|---|---|
| Debounce change breaks existing timing cases (pilot.pause no longer waits long enough) | Only 1 case involves recompute timing (test_edit_mode_types…), changed to sleep(0.2); other cases go through copy/undo synchronous path and are unaffected | Restore `_pane_changed` direct call to `_recompute`, single revert |
| Residual `call_later` handle runs `_recompute` on an unmounted widget after screen pop | `on_unmount` cancels + `_recompute` entry is idempotent (read-only buffer recompute has no side effects; query_one on an unmounted screen would throw — prevented by cancellation) | Same as above |
| Oversized path regresses unguarded after removing `check_sizes` | Companion integration case added (§IV Step 1.3) | revert |
| Removing `role` affects unknown construction sites | grep evidence: only one construction in compose + zero `.role` reads; pyright whole-repo zero diagnostics as backstop | revert |



Overall rollback path: each step is independently committed, `git revert` the corresponding single commit; no data/format migration.



## VI. Debounce Interaction Diagram (key-event flow after R2 change)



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



## VII. Execution Log (backfilled at closing)



### Execution Overview



- Continuation task: reuse worktree `<worktree>` (feat/diff-tool branch),

  sandbox self-proof `.venv/Scripts/python.exe -c "import yate; print(yate.__file__)"` →

  points to this worktree ✓.

- Step 0 registration: commit `c06e789` `docs(plans): register diff second-review findings`

  (this document newly created + diff-tool-plan.md leftover-todo cross-reference).

- Step 1 wave-a: all changes implemented in person (precise small changes to a single module, no subagents spawned), commit

  `8770b9f` `fix(diffview): apply second-review fixes to diff screen`

  (3 files, +126/−46).



### Measured Acceptance (all run by main agent in person)



- `python -m pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations** (same result on rerun after latch fix).

- Targeted: `pytest tests/test_diffview.py tests/test_diff_integration.py

  tests/test_editor_core_diff.py tests/test_architecture.py -q` → 60 passed (architecture 22 included).

- Full: `pytest tests/ -q --cov=yate --cov-fail-under=75` → exit code 0,

  1621 collected (baseline 1619 +3 added −1 deleted; 1614 passed, 7 skipped),

  total coverage **90.73%** (threshold 75%); diffview.py **86%** (78% before fix, +8pp),

  overlays.py 86%.



### Deviation Log (relative to §IV Step 1 of this plan, all with measured evidence)



1. **R5 (newly added, out-of-scope one-line fix)**: R1 guard case failed on first run (`'rX1' != 'r1X'`) exposed a

   dead `"$"` key name; probe `textual.keys._character_to_key('$')` → `'dollar_sign'`

   confirmed, then the key name was fixed. Same file, same keymap, directly bound to the R1 case, fixed in this round and registered in the registry.

2. **R2 latch reset position fix**: in targeted retest `test_unsaved_close_requires_second_escape`

   failed (full run passed by luck due to timing jitter on first run) — the debounced `_recompute`

   scheduled on escape-exit-edit fired exactly between two escapes, unconditionally resetting `_confirm_close` and swallowing the close guard. Fixed by binding the latch reset to the content-change actions (`_pane_changed` / `_apply_copy` /

   `action_undo_pane`), with `_recompute` becoming a pure render refresh (docstring updated accordingly). After this fix, both targeted and full reruns are green.

3. The plan's expected "1613 passed baseline with -1 deleted +3 added" differs from the measured 1621 collected in accounting: the plan estimated by passed count (1612+3=1615?), but the actual baseline collected 1619 (1612 passed + 7

   skipped), 1621 = 1619 +3 −1, which converts to 1614 passed — consistent with the plan's intent, only an accounting typo.



### Leftover Todos (newly added this round)



- No newly added unfixed items. Backlog S2/S3/S5 and the W2 remainder stay as originally registered (diff-tool-plan.md leftover todos);

  the "vim insert submode and other untested lines" portion of the W2 remainder has been partially narrowed (R1/R5/R2 cases cover append,

  `$`, debounce paths), diffview.py 78% → 86%.
