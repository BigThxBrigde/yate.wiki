# which-key UI redesign overview

issue IKLY1Y which-key panel round 2: UI redesign + root-cause fix for "VIM always shown" +
yaterc toggle. Prerequisite sub-plans are archived in
[`../which-key-plans/overview.md`](../which-key-plans/overview.md) (wave-1~4 landed,
including the hardcoded-hints batch); this directory continues the work using the
`plan_<a|b|c>` naming convention.

Execution location: worktree `D:\Programming\yate-which-key` (`feat/which-key` branch).

This document does not repeat factual details; it provides only the scheduling view and
cross-sub-plan constraints.

## Step 0 — Prerequisites (independent of this task, not part of any sub-plan's deliverables)

Two wrap-up steps to complete before entering wave-1; they do not fall within this task's
commit boundary:

1. **Sandbox fix**: the worktree's `.venv` resolves to the main repo
   `D:\Programming\yate`; it must be reinstalled inside the worktree:
   `.venv\Scripts\python.exe -m pip install -e ".[dev]"`, and self-verify that it points
   to `D:\Programming\yate-which-key\yate\__init__.py` with
   `python -c "import yate; print(yate.__file__)"`.

2. **Pre-isolation task artifacts**: within the worktree, the hardcoded-hints batch
   (modifying `yate/keymaps/{base,vim}.py`, `yate/flows/whichkey_flows.py`,
   `tests/test_vim_keymap.py`, `tests/test_whichkey_flows.py`,
   `yate/docs/which-key.{en,zh}.md`, and the untracked plan doc
   `which-key-hardcoded-hints-plan.md`) is a settled artifact per the "all gate tests green"
   record in §7 of `which-key-hardcoded-hints-plan.md`. This task overlaps with it on
   `yate/docs/which-key.{en,zh}.md` and `tests/test_whichkey_flows.py`, so Step 0 commits
   that batch separately
   (`feat(keymaps): list hardcoded chord continuations in the which-key panel`).

Criterion for entering wave-1: the acceptance command for each of the two steps above
exits with code 0. If either is unmet, do not start wave-1.

## Goals

1. **Panel UI changed to a right-side floating rounded-border panel** (the user selected
   the third lazyvim which-key style): absolutely positioned inside `#editor-col`, aligned
   to the right edge (with a 1-column margin), vertically centered (not covering the
   tabbar/breadcrumbs), rounded border, with the current chord / keymap name breadcrumb
   title embedded at the top (`border_title`), a vertical entry list, and pinned grouping
   rows with a `▸ <category>` appearance; the popover picks up the theme colors through a
   dual path (CSS theme variables + R13 `theme.active()`).

2. **Root-cause fix for "always showing VIM, with no other info"**: the panel moves out of
   `#bottom` (fixed 2 rows, squeezing against the statusbar/prompt in a three-way split)
   into `#editor-col`, structurally eliminating the squeeze; sub-plan plan-b includes an
   independent verification case.

3. **F9 toggle retained**: the `toggle_whichkey` action keeps its two-keymap binding; the
   behavioral semantics are unchanged (first toggle pins the whole sheet, second toggle
   releases); the `pinned` state is held by `WhichKeyFlows`.

4. **yaterc gains a new `which_key` toggle** (boolean scalar, default `True`): when
   disabled, `WhichKeyFlows.refresh` directly calls `panel.clear()`, and the F9 toggle is
   silently a no-op (the `pinned` state is retained and takes effect again after
   re-enabling); `:set which_key=off/on` takes effect immediately (same shape as
   `support_mouse`: `config.which_key` is re-read on every `refresh`, and `:set` needs no
   extra dispatch).

## Non-goals

- Do not touch the data API: the signatures and semantics of
  `WhichKeyFlows.show_entries` / `clear` / `refresh` / `toggle` / `conflicts_report`
  are unchanged; the panel `show_entries` / `clear` are unchanged.

- Do not change the pinned trigger (the F9 action binding and the `toggle()`
  implementation both stay in place).

- Do not add hardcoded vim keymap vocabulary (motions/operators, etc.) as an independent
  category into the full sheet (pinned sheet) — the hardcoded-hints batch has already
  wired `chord_hints()` into the candidate grid; writing the same data into
  `_sheet_entries` would mean copying the keymap's internal knowledge into L3, violating
  the ownership principle of R14/§1. Keep the status quo: the pinned full sheet lists only
  the bound-table rows.

- Do not build a scrollable panel (keep `MAX_ROWS` truncation + overflow hint).

- Do not add window resize/position persistence; the panel position is fully derived by
  `_place()` (`on_resize` + `call_after_refresh` re-anchor).

- Do not change the `:check-keys` report format (irrelevant to this task).

## Sub-plan index

| Sub-plan | Wave | Layer | Exclusive files (source) | Topic |
|---|---|---|---|---|
| [which-key-ui-redesign-plan-a.md](which-key-ui-redesign-plan-a.md) | wave-1 | L0 | `yate/config.py`, `yate/yaterc_options.py`, `yate/commands.py`, `yaterc.example`, `yate/docs/yaterc.en.md`, `yate/docs/yaterc.zh.md` | `which_key` scalar boolean option: field, `KNOWN_OPTIONS`, `_extract_which_key`, `:set` apply, `SET_OPTION_SPECS`, `yaterc.example` annotation, bilingual manual table |
| [which-key-ui-redesign-plan-b.md](which-key-ui-redesign-plan-b.md) | wave-1 | L2 + L4(shell CSS) | `yate/editor_view/whichkey.py`, `yate/resources/which-key.tcss`, `yate/resources/app.tcss`, `yate/editor.py`, `tests/test_whichkey_panel.py` | Panel UI redesign (right-side floating + rounded + `border_title`), layout migration (`#bottom` → `#editor-col`, `whichkey` layer), bug fix, single column + adaptive key width + theme variables, panel test migration and positioning cases |
| [which-key-ui-redesign-plan-c.md](which-key-ui-redesign-plan-c.md) | wave-2 | L3 + docs/rules | `yate/flows/whichkey_flows.py`, `yate/editor.py`, `tests/test_whichkey_flows.py`, `yate/docs/which-key.{en,zh}.md`, `CHANGELOG.md` / `CHANGELOG.zh.md`, `yate/docs/yaterc.{en,zh}.md` (reference only, not rewritten) | L3 flow injects `which_key_enabled` predicate (re-read on every refresh), `Editor` injects `lambda: ed.config.which_key`, toggle disabled-state short-circuit, bilingual manual section wording update for this round, CHANGELOG entry |

Test files (not counted in the criteria, listed per sub-plan):
`tests/test_config.py`, `tests/test_set_options.py` (plan-a appends),
`tests/test_whichkey_panel.py` (plan-b refactors),
`tests/test_whichkey_flows.py` (plan-c adapts + appends).
`tests/test_architecture.py` only regresses at the tail of plan-c (wave-2 must go green).

## Execution wave table

| Wave | Sub-plan | Parallelism | Entry condition |
|---|---|---|---|
| wave-1 | plan-a ∥ plan-b | Files do not overlap (plan-a only touches L0 and the yaterc bilingual docs; plan-b only touches L2 + L4 app.tcss + editor.py's compose section), can run in parallel | Both Step 0 acceptance commands exit with code 0 |
| wave-2 | plan-c | Serial | All wave-1 sub-plan acceptance commands exit with code 0; both the `config.which_key` field (plan-a) and `WhichKeyPanel.is_which_key_enabled` (plan-b does not directly provide the field — it is injected by plan-c) are in place |

> Once a wave is approved, its order may not be temporarily rearranged during execution; if adjustment is truly needed, this document must be updated with the rationale backed by measured evidence.

## Dependencies

```mermaid
flowchart LR
    A["plan-a (L0)<br/>config.which_key + yaterc + :set"] --> C["plan-c (L3)<br/>inject enabled predicate + bilingual + CHANGELOG"]
    B["plan-b (L2/L4)<br/>panel UI + layout migration + bug fix"] --> C
    C --> D["wave-2 acceptance<br/>full gate + bilingual sync"]
    style A fill:#bbdefb,color:#0d47a1
    style B fill:#c8e6c9,color:#1a5e20
    style C fill:#fff3e0,color:#e65100
```

Cross-sub-plan contracts:

- **API-stability contract**: plan-b does not change `WhichKeyPanel.show_entries` / `clear`
  / `ChordEntry` shape (`header: str`, `entries: Sequence[ChordEntry]`); plan-c does not
  change the signature and existing behavior semantics of `WhichKeyFlows.refresh` /
  `toggle` / `conflicts_report` (except for the newly added `which_key_enabled: Callable[[], bool]` constructor parameter).

- **Config-field contract**: plan-a lands `YateConfig.which_key: bool = True` and
  `KNOWN_OPTIONS` contains `"which_key"`; plan-c reads it via `ed.config.which_key`
  (no extra callback injection from plan-a needed).

- **R9 contract**: the panel widget id `#which-key` is passed in by `Editor` (landed
  historically by plan-e) in `compose()` ([editor.py:162](../../yate/editor.py)); plan-b
  only migrates the yield position, the id stays unchanged.

- **R13 contract**: the panel keeps `theme.attach(self, self._repaint)` +
  `theme.active()` for color retrieval (plan-b does not touch `on_mount`/`on_unmount`/`_repaint`);
  the border color is bridged from tcss CSS variables via `themes.py::to_textual_theme`
  ([themes.py:535+](../../yate/editor_view/themes.py)).

## Risks and rollback

- **Risk A: positioning timing race** — `on_resize` and `call_after_refresh` writing back
  `styles.offset` concurrently may drift. plan-b cases cover asserting right-edge
  alignment and vertical lower bound after `show_entries`; a smoke screenshot
  (textual-pilot) is the safety net. The same offset is written idempotently, with no
  reordering storm.

- **Risk B: `#editor-col` extra layer occludes the completion popup** — `whichkey` sits
  above the completion popup (`lsp-popup`); the panel shows only in the instant a chord is
  pending, so the probability of being visible alongside completion is low, and the
  panel's transparent background does not affect the focus flow (its own `can_focus=False`,
  R10).

- **Risk C: disabled state + leftover pinned toggle** — if the user disables the panel
  right after it was pinned, the pin state is still retained; upon re-enabling it
  immediately shows the pinned full sheet (no disturbance). The doc explains this
  semantics.

- **Risk D: `call_after_refresh` failure** — if the panel is not mounted for some reason
  (Textual 8.2.8 skips layout when `display: None`), `_place` writes a 0 offset and the
  next mount `on_resize` re-anchors, with idempotent fallback.

- **Rollback**: wave-2 lands in a single commit
  `feat(which-key): float the panel on the right and add a yaterc on/off switch`;
  `git revert` rolls back the whole thing; the plan-a and plan-b commits can be reverted
  independently (the former only touches L0 and docs, the latter only touches L2 + L4
  app.tcss and editor.py's compose section).

## Relationship with prerequisite sub-plans

- All changes in this directory are UI follow-ups after `which-key-plans/overview.md`
  (wave-1~4) landed.

- `which-key-plans/which-key-keymap-observer-plan-a.md` landed `Keymap.chord_hints()` and
  `RESERVED_KEYS` (hardcoded-hints batch follow-up); this directory's plan-c no longer
  touches the L1 keymap (vocabulary ownership keeps the hardcoded-hints trade-off).

## Boundary touch list (`architecture-boundaries.md`)

| Change | Touched clause | Guard case |
|---|---|---|
| Panel id unchanged, migrated to `#editor-col` | R9 | `test_no_unregistered_upward_imports` (unchanged) + visual verification |
| Panel adds `border_title` + theme variable | R13 | `test_no_class_level_scrollbar_renderer_patch` / `test_editor_does_not_paint_widget_styles` (unchanged) |
| `WhichKeyFlows` injects `Callable[[], bool]` (holds no App handle) | §4 capability injection | `test_flow_modules_hold_no_app_handle` (unchanged); `test_app_annotations_are_precise` (unchanged) |
| `WhichKeyFlows` keeps importing `yate.editor_view.whichkey` | R11 | `UI_FROZEN_FILES` already contains this entry (unchanged) |
| `flows/whichkey_flows.py` appends config reference at the end | R11 / §3.8 | Same as above; this module adds no new `editor_view` import |
| `config.py` / `yaterc_options.py` / `yaterc.example` / `commands.py` / `yaterc.example` | R4 (UI-free L0 surface) | `test_keymaps_services_and_models_stay_ui_free` (unchanged; these files are always on the UI-free list) |
| `editor.py` only touches `compose()` yield order | R3 / R7 (not broken) | `test_editor_view_does_not_import_upward` (unchanged) |
| `app.tcss` adds `whichkey` name | R9 (id freeze synced with shell CSS) | Visual verification |

## Known issues log (user field feedback, 2026-10-19)

**ISSUE-1: panel does not re-anchor on window resize** (user field screenshot: the panel
stays at the old position, not hugging the new window's right edge).

- **Symptom**: after window scaling, the floating panel keeps its original `styles.offset`,
  losing right-edge alignment and vertical centering.

- **Root cause (verified)**: the trigger surface of `WhichKeyPanel.on_resize` is the
  panel's own region/container_size change + the `call_after_refresh` after
  `show_entries`. A window resize (or sidebar open/close) changes the size of
  `#editor-col`, but the panel is absolute + auto-sized and its own region is unchanged —
  Textual 8.2.8's normal reflow path (`screen.py` `_on_size_update` else branch) only
  sends `Resize` to the `shown | resized` set; the panel is not in it and never receives a
  re-anchor signal (hypothesis holds).

- **Fix (landed, ddfe1bb)**: `#editor-col` switched to `EditorColumn(Vertical)`
  (editor_view/whichkey.py); its `on_resize` forwards the container's own resize event to
  `WhichKeyPanel.reanchor()`; pilot regression case
  `test_container_resize_reanchors_panel` (assert offset recomputed before and after
  resize) and a real App probe (100→130 columns, offset 26→56) double-verify.

- **Disposition**: closed (landed with ddfe1bb; the clamp convergence of 2f8a86f further
  covers the box-out-of-bounds edge case after resize).

## Execution results and deviation log (backfilled 2026-10-19)

### Commit list (this task's boundary)

| Commit | Content |
|---|---|
| `e5db046` | Step 0: hardcoded-hints batch committed separately (prior task wrap-up) |
| `7b8fda9` | Plan docs (this directory) |
| `5844bdd` | wave-1 / plan-b: panel right-side floating redesign + layout migration (bug root-cause fix) |
| `6ad5673` | wave-1 / plan-a: `which_key` yaterc option (L0 data surface) |
| `ddfe1bb` | wave-2 / plan-c: L3 toggle injection + commands wiring + ISSUE-1 resize-forward fix |
| `2f8a86f` | Review iteration: all five review findings fully fixed (F1 clamp + budget convergence, F2 comment, F3 annotation, F4/F5 tests) |

### Measured gate (final state, run by main agent)

- `pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**;
- `pytest tests/ -q` → **2562+ passed, 9 skipped** (including 35 architecture cases;
  full green after review fixes);
- Coverage (reviewer measured) → **92.07%** ≥ 75 gate; changed files whichkey.py 92% /
  whichkey_flows.py 96% / config.py 99%;
- Smoke (textual-pilot, real YateApp): the `d` chord candidate panel hugs the right edge
  (offset = container width − self width − 1) + border_title `d`; F9 pins the full sheet
  with border_title `vim`, `▸ Vim: motion` grouping rows; after `set which_key=off` key
  presses no longer show the panel and re-enabling restores it; resize re-anchor 26→56
  measured; on an 80x16 short terminal the pinned full sheet clamps (box 36x12 @ (9,2),
  the `… 56 more — F1` hint line is visible inside the box).

### Deviation log (relative to the approved plan)

1. **Wave adjustment**: plan-a moved `commands.py` wiring and `test_set_options.py` out of
   wave-1 (they depend on plan-c's `WhichKeyFlows.clear()`), merging them into the wave-2
   commit (ddfe1bb) to avoid an intermediate pyright-red commit; the plan-a commit
   (6ad5673) contains only the L0 data surface. Rationale: `_apply_which_key` calling
   `editor.whichkey.clear()` cannot pass pyright strict before plan-c lands.

2. **tcss attribute names**: the plan wrote `title-color` / `title-text-style`, which
   raised a StylesheetParseError in Textual 8.2.8; the actual attributes are
   `border-title-color` / `border-title-style` (verified by the executor on mount).

3. **ISSUE-1 fix exceeds the original plan**: the plan contained no resize forwarding;
   after user field feedback, `EditorColumn` was added (see previous section), along with
   the review's F1 clamp + line-budget convergence.

4. **CHANGELOG not hand-edited**: the plan intended hand-written entries; in practice the
   CHANGELOG is generated by `python -m tools.changelog generate` (the file header
   explicitly forbids hand editing), regenerated uniformly at wrap-up, with entries
   automatically carrying commit SHAs.

5. **Review semantics correction**: `test_toggle_noop_when_which_key_disabled` asserts per
   the implementation semantics that "toggle does not pin while disabled, and stays hidden
   after re-enabling"; the "pin on enable → disable → restore" path is pinned by the F5
   supplementary test `test_pinned_sheet_survives_disable_and_reenable`.

6. The rest is consistent with the plan; review conclusion **0 blocker / 1 major (F1,
   fixed)**, F2-F5 fixed synchronously, no open items.
