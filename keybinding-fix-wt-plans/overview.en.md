# Windows Terminal Keybinding Fix (IKH1RA) · Sub-plan Master



> **Implementation status**: 🟡 Partially implemented — 2026-10-05 full audit: SP1–SP5 automation implemented; three-terminal real-device manual matrix not executed (see `.trae/reviews/README.md` quick reference #10).

> ⚠️ This plan is **only partially implemented**; see the main text for uncompleted parts, and confirm the existence of deliverables before referencing them.

> Branch / worktree: `issues/keybinding-fix-wt` @ `<worktree>`

> Status: **SP1–SP5 automation partially implemented** (2026-09-26; only SP5 real-device matrix remains for the user to run manually)

>

> | SP | Status | commit |
> |---|---|---|
> | Plan baseline | ✅ | `a9174fc` docs(keybinding): restore and calibrate |
> | SP1 mapping fix | ✅ 255 targeted passed, pyright 0 | `b03e40f` fix(keymap): map ctrl+underscore to 0x1f |
> | SP2 diagnostic logging | ✅ pyright 0 | `ff3cfc0` feat(editor): log unmapped key events |
> | SP2 pilot guard | ⚠️ 150 passed; but reverse drill has a defect: after commenting out the ctrl+p global branch the guard still stays green (under vsc keybindings the pilot takes the keymap raw path, cannot test branch existence) — see PLAN_B_v2 §A3 for defect analysis and rebuild | `678c02c` |
> | SP3 documentation annotation | ✅ full 1228 passed, 7 skipped | `f26e65d` docs(manual): note terminal compatibility |
> | SP4 documentation backfill | ✅ review.md + P2 N8 + this batch status write-back + issue reply draft | `ebee085` docs(keybinding): backfill IKH1RA disposition |
> | SP5 gate | ✅ pyright full-repo 0 diagnostics · full 1228 passed, 7 skipped · architecture guard 13 passed · smoke 88/88 scenarios · 917/917 checks · exit 0 | — |
> | SP5 real-device matrix | ⚠️ **partially inconsistent** (2026-09-26 actual test: under vim only ctrl+q recovered, ctrl+p / ctrl+/ still fail) → see **[keybinding-fix-wt-key-reachability-plan-f.md](keybinding-fix-wt-key-reachability-plan-f.md)** for new root cause and re-sequencing plan | — |



> **🧭 2026-09-28 documentation-code cross-check review** (the table above is the 2026-09-26 snapshot value; this actual test):

> `python -m pytest tests/ --collect-only` → **1354 tests collected**, `python -m pytest tests/ -q` exit 0;

> `pytest tests/test_architecture.py` → **20 passed** (the "architecture guard 13 passed" in the table above was the value at that time);

> `python -m pyright yate/ tests/ tools/` → 0 errors / 0 warnings / 0 informations;

> `python -m tools.smoke_test run --fail-only` → **89/89 scenarios, 932/932 checks** (at that time 88/88, 917/917).

> Also: the `yate/editor_view/keys.py` exclusively owned by SP1 has been wholly moved together with PB1 into `yate/keyproto/legacy.py` (see the note in the table below).



> **🔄 2026-09-26 Phase B launch**: After Phase B is completed, the physical-layer keys can be fixed — ctrl+digit (no event row),

> ctrl+` ↔ ctrl+space NUL collision (`editor.py:587` current trade-off: editor focused → completion, terminal focused → close terminal),

> ctrl+e/ctrl+shift+e differentiation, alt+digit. Execution order PB1 (keyproto L0 package) → PB2.0 (XTermParser
> win32-input-mode frame probing, decide lightweight protocol or self-built driver) → PB2 (driver chord delivery) → PB3 (`key_protocol`
> config) → PB4 (docs) → PB5 (matrix re-test + release). See steps in [keybinding-fix-wt-steps-plan-g.md](keybinding-fix-wt-steps-plan-g.md).
> Phase A total 6 commits: `5a73fc7` `1d1f3d8` `34ab059` `beea5e0` `1db6175` `d56e43a`.

>

> **✅ 2026-09-26 Phase B main body completed** (PB1/PB2/PB3/PB4/PB5-r1/PB6):

> `5cd97d1` `ce93090` `33f91e5` `c9713df` `54ab508` `b246fa5` `afaf000` `7b08070` `fe4d92c`.

> From PB6, **win32-input-mode (`CSI ?9001h`) lossless frame decoding** (`keyproto/frames.py`) is enabled, real-device
> unattended acceptance (SendInput injects real WT + YATE_TRACE assertions) **12/12 PASS**: x/down/ctrl+p/
> ctrl+shift+e (distinguished from ctrl+e)/ctrl+1 (legacy cannot deliver)/ctrl+space (independently named)/ctrl+\`
> (terminal toggle) all arrived and single-triggered, ctrl+q exited normally. The ctrl+space paradox conclusion (IME interception + time-overlap
> attribution) was reproduced and confirmed on real device. Run details and caught defects (key-up frame misjudged as double-trigger, etc.) are in
> [keybinding-fix-wt-steps-plan-g.md](keybinding-fix-wt-steps-plan-g.md) execution status table PB6 row. **Remaining PB5 three-terminal matrix**:
> WT is already covered by harness; conhost / VS Code pending manual re-test.



## Execution Order and Test Gates (Hard Rule)



```
SP1 ──► SP2 ──► SP3 ──► SP4 ──► SP5

 映射    派发    文档    回填    总门禁

```



1. **Strict serial**: The next SP can only start after the previous SP's "acceptance criteria" all pass and are git committed.

2. **Each SP has its own tests**: After the "implementation steps" within an SP are complete, you must first run that SP's "tests" section commands; only when all are green may you commit;

   commit messages follow `type(scope): subject` (English, see `.trae/rules/git-commit-message.md`).

3. **One commit per SP**: Allows precise single-step rollback when problems occur (`git revert <sha>`); cross-SP mixed commits are forbidden.

4. **No drive-by changes**: Only modify files within that SP's "exclusively-owned files" list; if a necessary change outside the list is found → stop and record it as that SP's "leftover items", for the master plan to rule on uniformly.



## Environment



- The worktree has no independent `.venv`; uniformly use the main repo interpreter (PowerShell, cwd = worktree root):

  ```powershell
  .venv\Scripts\python.exe -m pytest tests\test_app_textual.py -q
  ```

- Type gate: `.venv\Scripts\python.exe -m pyright yate tests tools`

- Manual verification: When `.venv\Scripts\` does not exist in the worktree directory, use `.venv\Scripts\python.exe -m yate` (or first run `python -m venv .venv && pip install -e .[dev]` to set up a local environment).



## Sub-plan Index



| File | Content | Exclusively-owned files |
|---|---|---|
| [keybinding-fix-wt-ctrl-slash-mapping-plan-a.md](keybinding-fix-wt-ctrl-slash-mapping-plan-a.md) | `ctrl+/` (`\x1f`→`ctrl+underscore`) mapping fix + help display fix | `yate/keyproto/legacy.py` (**2026-09-28 cross-check: originally written `yate/editor_view/keys.py`, this module has been moved to keyproto together with PB1 and deleted**), `yate/keymaps/base.py`, two test files |
| [keybinding-fix-wt-dispatch-guards-diag-plan-b.md](keybinding-fix-wt-dispatch-guards-diag-plan-b.md) | `ctrl+p`/`ctrl+1`/`ctrl+shift+e` pilot regression guard + unmapped key diagnostic logging (D2) | `yate/editor.py`, `tests/test_app_textual.py` |
| [keybinding-fix-wt-manual-terminal-notes-plan-c.md](keybinding-fix-wt-manual-terminal-notes-plan-c.md) | terminal compatibility annotation for keys such as `ctrl+1` in manual (D1=A) | `yate/resources/manual.*.md`, README keybinding section |
| [keybinding-fix-wt-docs-backfill-plan-d.md](keybinding-fix-wt-docs-backfill-plan-d.md) | review.md backfill, P2 N8 close-out, Gitee issue reply draft | `.trae/issues/review.md`, `.trae/documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md`, docs in this directory |
| [keybinding-fix-wt-gates-matrix-plan-e.md](keybinding-fix-wt-gates-matrix-plan-e.md) | full gate (pyright/pytest/smoke) + real-device verification matrix + plan status wrap-up | `.trae/documents/**` (status write-back) |



> **Branch review (2026-09-27)**: Full diff review report for this branch (2 findings already closed `b21ff37`,
> gate actual test 1257 passed / coverage 90% / smoke 920 checks, key pipeline and log guard flowchart archived) see
> [../../reviews/2026-09-27-keybinding-branch-review.md](../../reviews/2026-09-27-keybinding-branch-review.md)
> (**2026-09-28 cross-check correction**: the original link `../../issues/review_keybinding_20260927.md` is no longer valid —
> the `.trae/issues/` directory was wholly moved to `.trae/reviews/`, and the file was renamed to `2026-09-27-keybinding-branch-review.md`).



## Prerequisite (Optional): SP0 Real-device Forensics



If you have doubts about the root-cause inference, first enable `YATE_TRACE=1` under real WT and press `ctrl+1` / `ctrl+/` / `ctrl+p`,

confirm the arrived `event.key` form is consistent with the table in `../wt-keybinding-fix-plan.md` §2.1, then start SP1.

Skip if there is no discrepancy.



## Verified Key Facts (Not Re-tested During Implementation)



> **2026-09-28 cross-check**: This section is a **pre-implementation** root-cause snapshot; the defects described in items 2 and 3 have **both been fixed** (see inline notes),
> the `ctrl+1` item has also been rewritten by PB2/PB6. Keep the original wording as historical evidence; do not interpret it by the current state.



- Textual 8.2.8 `XTermParser`: `b"\x1f"` → `Key("ctrl+underscore")`; `b"\x10"` → `ctrl+p`; `b"\x11"`/`b"\x17"` → `ctrl+q`/`ctrl+w`.

- `textual_key_to_raw("ctrl+underscore")` currently returns `None` (`_CTRL_PUNCT` has no such key) → the key is silently discarded.

  **(2026-09-28 cross-check: fixed — `yate/keyproto/legacy.py:28` has registered `"underscore": 0x1F`,
  this function now returns `"\x1f"`; note the module has been moved from `editor_view/keys.py` to `keyproto/legacy.py`.)**

- `key_name("\x1f")` currently returns the raw control character (`KEY_ALIASES` has no entry) → the help panel shows garbled text.

  **(2026-09-28 cross-check: fixed — `yate/keymaps/base.py:85` has registered `"\x1f": "ctrl-/"`, now returns `<ctrl-/>`.)**

- `ctrl+p` has been fixed (`Editor.handle_key` L624 branch; **2026-09-28 cross-check: now `editor.py:696`**);

  `ctrl+1` is physically unreachable (WT has no kitty protocol + Textual does not read modifier keys). **(2026-09-28 cross-check: the legacy path
  still holds; after the chord driver + win32-input-mode frame decoding (PB2/PB6), it is now reachable under WT; see `keybinding-fix-wt-steps-plan-g.md` PB6 row.)**

- `editor.py:73` already has `log = tracing.get_logger(__name__)`; D2 diagnostic logging adds zero new dependencies.

  **(2026-09-28 cross-check: now `editor.py:74`.)**
