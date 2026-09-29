# Windows Terminal Keybinding Fix (IKH1RA) · Subplan Overview

> Parent document: `../wt-keybinding-fix-plan.md` (root causes and decisions); for the
> permanent-fix route see `../win-keybinding-plan.md`
> Branch / worktree: `issues/keybinding-fix-wt` @ `d:/Programming/yate-keybinding-fix-wt`
> Status: **SP1–SP5 automated portions implemented** (2026-09-26; only SP5's real-machine
> matrix remains for the user to execute manually)
>
> | SP | Status | commit |
> |---|---|---|
> | Plan baseline | ✅ | `a9174fc` docs(keybinding): restore and calibrate |
> | SP1 mapping fix | ✅ 255 targeted passed, pyright 0 | `b03e40f` fix(keymap): map ctrl+underscore to 0x1f |
> | SP2 diagnostic logging | ✅ pyright 0 | `ff3cfc0` feat(editor): log unmapped key events |
> | SP2 pilot guard | ⚠️ 150 passed; but the reverse drill is flawed: after commenting out the ctrl+p global branch, the guard still stays green (under vsc keymap the pilot goes through the keymap raw path and cannot detect branch existence) — flaw analysis and rebuild in PLAN_B_v2 §A3 | `678c02c` |
> | SP3 documentation notes | ✅ full run 1228 passed, 7 skipped | `f26e65d` docs(manual): note terminal compatibility |
> | SP4 docs backfill | ✅ review.md + P2 N8 + this batch's status write-back + issue reply draft | `ebee085` docs(keybinding): backfill IKH1RA disposition |
> | SP5 gates | ✅ pyright whole repo 0 diagnostics · full run 1228 passed, 7 skipped · architecture guard 13 passed · smoke 88/88 scenarios · 917/917 checks · exit 0 | — |
> | SP5 real-machine matrix | ⚠️ **Partially non-conforming** (measured 2026-09-26: under vim only ctrl+q recovers; ctrl+p / ctrl+/ still fail) → new root cause and resequenced plan in **[keybinding-fix-wt-key-reachability-plan-f.md](keybinding-fix-wt-key-reachability-plan-f.md)** | — |

> **🧭 2026-09-28 docs-code cross-check re-verification** (the table above reflects the
> 2026-09-26 point in time; the following was measured now):
> `python -m pytest tests/ --collect-only` → **1354 tests collected**,
> `python -m pytest tests/ -q` exit 0;
> `pytest tests/test_architecture.py` → **20 passed** (the table's "architecture guard
> 13 passed" was the value at that time);
> `python -m pyright yate/ tests/ tools/` → 0 errors / 0 warnings / 0 informations;
> `python -m tools.smoke_test run --fail-only` → **89/89 scenarios, 932/932 checks**
> (88/88 and 917/917 at that time).
> Also: `yate/editor_view/keys.py`, which SP1 exclusively owned, has been wholly moved
> into `yate/keyproto/legacy.py` as part of PB1 (see table note below).

> **🔄 2026-09-26 Phase B kickoff**: once Phase B completes, the physical-layer keys can
> be fixed — ctrl+digits (no event line), the ctrl+`↔ctrl+space NUL collision
> (`editor.py:587` current tradeoff: editor focused → completion, terminal focused →
> close terminal), ctrl+e / ctrl+shift+e disambiguation, alt+digit. Execution order
> PB1 (keyproto L0 package) → PB2.0 (XTermParser win32-input-mode frame probing, decide
> lightweight protocol vs. self-built driver) → PB2 (driver chord delivery) → PB3
> (`key_protocol` config) → PB4 (docs) → PB5 (matrix retest + release). Steps in
> [keybinding-fix-wt-steps-plan-g.md](keybinding-fix-wt-steps-plan-g.md).
> Phase A totals 6 commits: `5a73fc7` `1d1f3d8` `34ab059` `beea5e0` `1db6175` `d56e43a`.
>
> **✅ 2026-09-26 Phase B main body complete** (PB1/PB2/PB3/PB4/PB5-r1/PB6):
> `5cd97d1` `ce93090` `33f91e5` `c9713df` `54ab508` `b246fa5` `afaf000` `7b08070` `fe4d92c`.
> From PB6 onward, **win32-input-mode (`CSI ?9001h`) lossless frame decoding** is
> enabled (`keyproto/frames.py`); unattended real-machine acceptance (SendInput
> injecting into real WT + YATE_TRACE assertions) **12/12 PASS**: x/down/ctrl+p/
> ctrl+shift+e (distinguished from ctrl+e)/ctrl+1 (legacy could not deliver)/ctrl+space
> (independent name)/ctrl+\` (terminal toggle) all arrive and single-trigger;
> ctrl+q exits normally. The ctrl+space paradox conclusion (IME interception +
> temporal overlap attribution) was reproduced on real hardware with hard evidence.
> Run details and captured defects (key-up frame misjudged as double-trigger etc.) in
> [keybinding-fix-wt-steps-plan-g.md](keybinding-fix-wt-steps-plan-g.md) execution
> status table, PB6 row. **Remaining: PB5 three-terminal matrix**: WT is covered by
> the harness; conhost / VS Code await manual retesting.

## Execution Order and Test Gates (Iron Rules)

```
SP1 ──► SP2 ──► SP3 ──► SP4 ──► SP5
 mapping  dispatch  docs    backfill  final gates
```

1. **Strictly serial**: the next SP may only begin after the previous SP's
   "acceptance criteria" have all passed and been git committed.
2. **Each SP carries its own tests**: after an SP's "implementation steps" complete,
   the SP's "tests" section commands must be run first; only all green allows commit;
   commit messages follow `type(scope): subject` (English, see
   `.trae/rules/git-commit-message.md`).
3. **One commit per SP**: when problems arise, a single step can be precisely rolled
   back (`git revert <sha>`); mixing commits across SPs is forbidden.
4. **No drive-by changes**: only modify files within that SP's "exclusive files" list;
   any necessary change outside the list → stop and record it in that SP's "leftover
   items" for unified adjudication by the overview.

## Environment

- The worktree has no standalone `.venv`; uniformly use the main repository
  interpreter (PowerShell, cwd = worktree root):
  ```powershell
  d:\Programming\yate\.venv\Scripts\python.exe -m pytest tests\test_app_textual.py -q
  ```
- Type gate: `d:\Programming\yate\.venv\Scripts\python.exe -m pyright yate tests tools`
- Manual verification: when `.venv\Scripts\` does not exist in the worktree directory,
  use `d:\Programming\yate\.venv\Scripts\python.exe -m yate` (or first
  `python -m venv .venv && pip install -e .[dev]` to create a local environment).

## Subplan Index

| File | Content | Exclusive files |
|---|---|---|
| [keybinding-fix-wt-ctrl-slash-mapping-plan-a.md](keybinding-fix-wt-ctrl-slash-mapping-plan-a.md) | `ctrl+/` (`\x1f`→`ctrl+underscore`) mapping fix + help display fix | `yate/keyproto/legacy.py` (**2026-09-28 check: originally written as `yate/editor_view/keys.py`; that module was moved into keyproto as part of PB1 and deleted**), `yate/keymaps/base.py`, two test files |
| [keybinding-fix-wt-dispatch-guards-diag-plan-b.md](keybinding-fix-wt-dispatch-guards-diag-plan-b.md) | `ctrl+p`/`ctrl+1`/`ctrl+shift+e` pilot regression guards + unmapped key diagnostic logging (D2) | `yate/editor.py`, `tests/test_app_textual.py` |
| [keybinding-fix-wt-manual-terminal-notes-plan-c.md](keybinding-fix-wt-manual-terminal-notes-plan-c.md) | Terminal compatibility notes in the manual for `ctrl+1` etc. (D1=A) | `yate/resources/manual.*.md`, README keybinding sections |
| [keybinding-fix-wt-docs-backfill-plan-d.md](keybinding-fix-wt-docs-backfill-plan-d.md) | review.md backfill, P2 N8 closure, Gitee issue reply draft | `.trae/issues/review.md`, `.trae/documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md`, documents in this directory |
| [keybinding-fix-wt-gates-matrix-plan-e.md](keybinding-fix-wt-gates-matrix-plan-e.md) | Full gates (pyright/pytest/smoke) + real-machine verification matrix + plan status wrap-up | `.trae/documents/**` (status write-back) |

> **Branch review (2026-09-27)**: the full-branch diff review report (2 findings closed
> via `b21ff37`; measured gates 1257 passed / coverage 90% / smoke 920 checks; key
> pipeline and logging guard flowcharts archived) in
> [../../reviews/2026-09-27-keybinding-branch-review.md](../../reviews/2026-09-27-keybinding-branch-review.md)
> (**2026-09-28 check correction**: the original link
> `../../issues/review_keybinding_20260927.md` is dead —
> the `.trae/issues/` directory was relocated wholesale to `.trae/reviews/`, and the
> file was renamed to `2026-09-27-keybinding-branch-review.md`).

## Prerequisite (optional): SP0 real-machine forensics

If the root-cause inference is in doubt, first enable `YATE_TRACE=1` on real WT and
press `ctrl+1` / `ctrl+/` / `ctrl+p`, confirming that the arriving `event.key` shapes
match the table in `../wt-keybinding-fix-plan.md` §2.1, then start SP1.
If nothing diverges, skip it.

## Verified Key Facts (no re-testing at implementation time)

> **2026-09-28 check**: this section is the **pre-implementation** root-cause snapshot;
> the two defects described in items 2 and 3 **have both been fixed** (see inline
> notes), and the `ctrl+1` item has also been superseded by PB2/PB6. The original
> wording is preserved as historical forensics; do not read it as current state.

- Textual 8.2.8 `XTermParser`: `b"\x1f"` → `Key("ctrl+underscore")`; `b"\x10"` →
  `ctrl+p`; `b"\x11"`/`b"\x17"` → `ctrl+q`/`ctrl+w`.
- `textual_key_to_raw("ctrl+underscore")` currently returns `None` (`_CTRL_PUNCT`
  lacks this key) → the key is silently dropped.
  **(2026-09-28 check: fixed — `yate/keyproto/legacy.py:28` has registered
  `"underscore": 0x1F`; the function now returns `"\x1f"`; note the module moved from
  `editor_view/keys.py` into `keyproto/legacy.py`.)**
- `key_name("\x1f")` currently returns the raw control character (`KEY_ALIASES` has
  no entry) → garbled help panel.
  **(2026-09-28 check: fixed — `yate/keymaps/base.py:85` has registered `"\x1f": "ctrl-/"`,
  now returning `<ctrl-/>`.)**
- `ctrl+p` is fixed (`Editor.handle_key` L624 branch; **2026-09-28 check: now
  `editor.py:696`**); `ctrl+1` is physically unreachable (WT has no kitty protocol +
  Textual does not read modifier keys). **(2026-09-28 check: still true on the legacy
  path; after the chord driver + win32-input-mode frame decoding (PB2/PB6) it is
  reachable under WT — see the PB6 row of `keybinding-fix-wt-steps-plan-g.md`.)**
- `editor.py:73` already has `log = tracing.get_logger(__name__)`; D2 diagnostic
  logging requires zero new dependencies.
  **(2026-09-28 check: now `editor.py:74`.)**
