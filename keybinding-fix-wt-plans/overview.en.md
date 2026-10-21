# Windows Terminal Keybinding Fix (IKH1RA) · Sub-Plan Overview

> **Implementation status**: 🟡 Partially implemented —— 2026-10-05 full audit: SP1–SP5 automation implemented; three-terminal real-device manual matrix not executed (`.trae/reviews/README.md` quick note #10).

> ⚠️ This plan is **only partially landed**; see the body for unfinished parts, and confirm the referenced artifacts exist before using them.

> Branch / worktree: `issues/keybinding-fix-wt` @ `<worktree>`

> Status: **SP1–SP5 automation partially implemented** (2026-09-26; only the SP5 real-device matrix remains for the user to run manually)

>

> | SP | Status | commit |
>
> |---|---|---|
>
> | Plan baseline | ✅ | `a9174fc` docs(keybinding): restore and calibrate |
>
> | SP1 mapping fix | ✅ 255 targeted passed, pyright 0 | `b03e40f` fix(keymap): map ctrl+underscore to 0x1f |
>
> | SP2 diagnostic logging | ✅ pyright 0 | `ff3cfc0` feat(editor): log unmapped key events |
>
> | SP2 pilot guard | ⚠️ 150 passed; but reverse drill has a flaw: after commenting out the ctrl+p global branch the guard still goes green (under vsc keybindings the pilot takes the keymap raw path, so branch existence is not tested) — flaw analysis and rebuild see PLAN_B_v2 §A3 | `678c02c` |
>
> | SP3 doc annotation | ✅ full 1228 passed, 7 skipped | `f26e65d` docs(manual): note terminal compatibility |
>
> | SP4 doc backfill | ✅ review.md + P2 N8 + this batch status write-back + issue reply draft | `ebee085` docs(keybinding): backfill IKH1RA disposition |
>
> | SP5 gate | ✅ pyright full-repo 0 diagnostics · full 1228 passed, 7 skipped · architecture guard 13 passed · smoke 88/88 scenarios · 917/917 checks · exit 0 | — |
>
> | SP5 real-device matrix | ⚠️ **partially inconsistent** (2026-09-26 measured: under vim only ctrl+q recovered, ctrl+p / ctrl+/ still failed) → new root cause and reordering plan see **[keybinding-fix-wt-key-reachability-plan-f.md](keybinding-fix-wt-key-reachability-plan-f.md)** | — |
>
> **🧭 2026-09-28 docs-vs-code audit recheck** (the table above is the 2026-09-26 snapshot, this is the actual measurement):
>
> `python -m pytest tests/ --collect-only` → **1354 tests collected**, `python -m pytest tests/ -q` exit 0;
>
> `pytest tests/test_architecture.py` → **20 passed** (the table's "architecture guard 13 passed" was the value at that time);
>
> `python -m pyright yate/ tests/ tools/` → 0 errors / 0 warnings / 0 informations;
>
> `python -m tools.smoke_test run --fail-only` → **89/89 scenarios, 932/932 checks** (then 88/88, 917/917).
>
> Also: the SP1-exclusive `yate/editor_view/keys.py` has been migrated wholesale into `yate/keyproto/legacy.py` along with PB1 (see note in the table below).
>
> **🔄 2026-09-26 Phase B kickoff**: after Phase B is complete, the physical-layer keys can be fixed — ctrl+digit (no event row),
>
> ctrl+`↔ctrl+space NUL collision (`editor.py:587` current tradeoff: editor focused→completion, terminal focused→close terminal),
>
> ctrl+e/ctrl+shift+e distinction, alt+digit. Execution order PB1 (keyproto L0 package) → PB2.0 (XTermParser
>
> win32-input-mode frame probing, decide lightweight protocol or self-built driver) → PB2 (driver chord delivery) → PB3 (`key_protocol`
>
> config) → PB4 (docs) → PB5 (matrix re-test + release). Steps see [keybinding-fix-wt-steps-plan-g.md](keybinding-fix-wt-steps-plan-g.md).
>
> Phase A total 6 commits: `5a73fc7``1d1f3d8``34ab059``beea5e0``1db6175``d56e43a`.
>
> **✅ 2026-09-26 Phase B main body complete** (PB1/PB2/PB3/PB4/PB5-r1/PB6):
>
> `5cd97d1` `ce93090` `33f91e5` `c9713df` `54ab508` `b246fa5` `afaf000` `7b08070` `fe4d92c`.
>
> PB6 begins enabling **win32-input-mode (`CSI ?9001h`) lossless frame decoding** (`keyproto/frames.py`), real-device
>
> unattended acceptance (SendInput injecting real WT + YATE_TRACE assertions) **12/12 PASS**: x/down/ctrl+p/
>
> ctrl+shift+e (distinct from ctrl+e)/ctrl+1 (legacy cannot deliver)/ctrl+space (independently named)/ctrl+\`
>
> (terminal toggle) all arrived and single-triggered, ctrl+q exits normally. ctrl+space paradox conclusion (IME interception + time-overlap
> attribution) reproduced in real device as hard evidence. Runtime details and caught defects (key-up frame misjudged as double-trigger, etc.) see
> [keybinding-fix-wt-steps-plan-g.md](keybinding-fix-wt-steps-plan-g.md) execution status table PB6 row. **Remaining PB5 three-terminal matrix**:
>
> WT already covered by harness, conhost / VS Code pending manual re-test.

## Execution Order and Test Gate (Iron Rule)

```

SP1 ──► SP2 ──► SP3 ──► SP4 ──► SP5

 mapping  dispatch  docs   backfill  total gate

```

1. **Strictly serial**: the next SP can only start after the previous SP's "acceptance criteria" all pass and are git committed.

2. **Each SP ships its own tests**: after the SP's "implementation steps" are done, you must first run that SP's "test" section commands; only when all green may you commit;

   commit message follows `type(scope): subject` (English, see `.trae/rules/git-commit-message.md`).

3. **One commit per SP**: so a problem can be precisely rolled back one step (`git revert <sha>`); mixed commits across SPs are forbidden.

4. **No drive-by changes**: only modify files within that SP's "exclusive files" list; if you find a necessary change outside the list → stop and record it in that SP's "leftover items", to be uniformly adjudicated by the overview.

## Environment

- The worktree has no independent `.venv`; uniformly use the main repo interpreter (PowerShell, cwd = worktree root):

  ```powershell

  .venv\Scripts\python.exe -m pytest tests\test_app_textual.py -q

  ```

- Type gate: `.venv\Scripts\python.exe -m pyright yate tests tools`

- Manual verification: when `.venv\Scripts\` does not exist in the worktree, use `.venv\Scripts\python.exe -m yate` (or first `python -m venv .venv && pip install -e .[dev]` to build a local environment).

## Sub-Plan Index

| File | Content | Exclusive files |
|---|---|---|
| [keybinding-fix-wt-ctrl-slash-mapping-plan-a.md](keybinding-fix-wt-ctrl-slash-mapping-plan-a.md) | `ctrl+/` (`\x1f`→`ctrl+underscore`) mapping fix + help display fix | `yate/keyproto/legacy.py` (**2026-09-28 audit: originally wrote `yate/editor_view/keys.py`, that module has been migrated into keyproto and deleted along with PB1**), `yate/keymaps/base.py`, two test files |
| [keybinding-fix-wt-dispatch-guards-diag-plan-b.md](keybinding-fix-wt-dispatch-guards-diag-plan-b.md) | `ctrl+p`/`ctrl+1`/`ctrl+shift+e` pilot regression guard + unmapped-key diagnostic logging (D2) | `yate/editor.py`, `tests/test_app_textual.py` |
| [keybinding-fix-wt-manual-terminal-notes-plan-c.md](keybinding-fix-wt-manual-terminal-notes-plan-c.md) | terminal-compatibility annotation for keys like `ctrl+1` in manual (D1=A) | `yate/resources/manual.*.md`, README keybinding section |
| [keybinding-fix-wt-docs-backfill-plan-d.md](keybinding-fix-wt-docs-backfill-plan-d.md) | review.md backfill, P2 N8 closeout, Gitee issue reply draft | `.trae/issues/review.md`, `.trae/documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md`, docs in this directory |
| [keybinding-fix-wt-gates-matrix-plan-e.md](keybinding-fix-wt-gates-matrix-plan-e.md) | full gate (pyright/pytest/smoke) + real-device validation matrix + plan status wrap-up | `.trae/documents/**` (status write-back) |

> **Branch review (2026-09-27)**: full-diff review report for this branch (2 findings closed `b21ff37`,
>
> gate measured 1257 passed / coverage 90% / smoke 920 checks, key-pipeline and log-guard flowchart archived) see
>
> [../../reviews/2026-09-27-keybinding-branch-review.md](../../reviews/2026-09-27-keybinding-branch-review.md)
>
> (**2026-09-28 audit correction**: the original link `../../issues/review_keybinding_20260927.md` is stale —
>
> the `.trae/issues/` directory was moved wholesale into `.trae/reviews/`, and the file was renamed `2026-09-27-keybinding-branch-review.md`).

## Prerequisite (optional): SP0 Real-Device Forensics

If you doubt the root-cause inference, first enable `YATE_TRACE=1` under real WT and press `ctrl+1` / `ctrl+/` / `ctrl+p`,

confirm the arriving `event.key` form matches the table in `../wt-keybinding-fix-plan.md` §2.1, then start SP1.

If consistent, skip.

## Verified Key Facts (no re-test during implementation)

> **2026-09-28 audit**: this section is a **pre-implementation** root-cause snapshot; items 2 and 3 describing defects **have both been fixed** (see inline notes),
>
> and the `ctrl+1` item has also been rewritten by PB2/PB6. Original phrasing is preserved as historical forensics; do not interpret it as current state.

- Textual 8.2.8 `XTermParser`: `b"\x1f"` → `Key("ctrl+underscore")`; `b"\x10"` → `ctrl+p`; `b"\x11"`/`b"\x17"` → `ctrl+q`/`ctrl+w`.

- `textual_key_to_raw("ctrl+underscore")` currently returns `None` (`_CTRL_PUNCT` has no such key) → key silently dropped.

  **(2026-09-28 audit: fixed — `yate/keyproto/legacy.py:28` has registered `"underscore": 0x1F`,

  the function now returns `"\x1f"`; note the module has migrated from `editor_view/keys.py` to `keyproto/legacy.py`.)**

- `key_name("\x1f")` currently returns the raw control character (`KEY_ALIASES` has no entry) → help panel shows garbled text.

  **(2026-09-28 audit: fixed — `yate/keymaps/base.py:85` has registered `"\x1f": "ctrl-/"`, now returns `<ctrl-/>`.)**

- `ctrl+p` fixed (`Editor.handle_key` L624 branch; **2026-09-28 audit: now `editor.py:696`**);

  `ctrl+1` physically unreachable (WT has no kitty protocol + Textual does not read modifier keys). **(2026-09-28 audit: legacy path

  still holds; after the chord driver + win32-input-mode frame decoding (PB2/PB6) it is reachable under WT, see `keybinding-fix-wt-steps-plan-g.md` PB6 row.)**

- `editor.py:73` already has `log = tracing.get_logger(__name__)`, so D2 diagnostic logging adds zero new dependencies.

  **(2026-09-28 audit: now `editor.py:74`.)**
