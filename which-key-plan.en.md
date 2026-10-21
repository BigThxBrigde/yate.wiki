# which-key Implementation Plan (issue IKLY1Y: Visual Feedback for Keymap)

Status: **Implementation complete (four waves landed + pr-review iteration), all gates green, awaiting user merge decision**.

Task criteria: cross-layer (L1+L2+L3+rules/docs),

expected changes ≥ 3 source files, requires research (chord state observation surface) — satisfies plan-before-execute

§1 all major criteria, proceed with plan-first. Split and waves see

[which-key-plans/overview.md](which-key-plans/overview.md); live backfill see §9.

## 1. Point-by-Point Response to Requirements (issue's five points)

| # | issue requirement | Plan landing point |
|---|---|---|
| 1 | A panel in the statusbar or elsewhere showing key combo and description | Standalone panel `WhichKeyPanel` (L2) composed into the bottom dock, above the statusbar (does not expand statusbar's responsibility; reason see alternative A rejection); row format = key label + description, sourced from the active `Keymap.bindings` `description` field (falls back to action name when missing, same strategy as the F1 help page) |
| 2 | UI reference which-key.nvim | When a chord is suspended, pop up a real-time "next candidate" grid + a header showing the already-typed sequence at the top; overflow truncation shows `… N more — F1` (full query still goes through the existing F1 `HelpScreen`, responsibilities do not overlap) |
| 3 | Real-time update / toggle switch | Dual channel: after a vim-mode keypress with an unresolved chord → auto-show, hidden as soon as chord ends (data source is the new `pending_prefix()` hook, via the per-key refresh channel); `<f9>` / `toggle_whichkey` action pins the whole table, press again to close. vsc mode only has the pin channel (vsc has no prefix state, see section 4) |
| 4 | vim simple, vsc needs more consideration | vim: the chord state already lives in `VimKeymap` instance fields, just override a read-only hook; vsc: stateless single-key dispatch, no "halfway typed", so which-key in vsc means "pinned quick-reference table" (grouped by category), no fake prefix inference |
| 5 | Key conflict detection | Pure scanning module `yate/keymaps/conflicts.py` (L1): duplicate bindings of the same raw key (later entry shadows earlier in `_index`) + keys preempted by vim hard-coded branches (binding never takes effect); report via `:check-keys` command → `OutputScreen` overlay |

## 2. Goals and Non-Goals

### Goals

1. L1 data plane: `Keymap.pending_prefix()` read-only observation hook (empty for vsc, overridden for vim),

   `VimKeymap.RESERVED_KEYS` export, pure conflict scan `keymaps/conflicts.py`,

   both keymaps register `<f9>` binding (action name `toggle_whichkey`).

2. L2 panel: `editor_view/whichkey.py::WhichKeyPanel` pure rendering component +

   `resources/which-key.tcss`, R13 self-contained theme, R10 consumes no keys.

3. L3 wiring: `flows/whichkey_flows.py::WhichKeyFlows` (candidate computation + panel driving +

   pin state + conflict report exit, all six steps of §3.8); `Editor` assembly (id `#which-key`,

   composed into `#bottom`, per-key refresh + ctrl+w branch supplementary refresh); built-in table registers

   `toggle_whichkey` action and `:check-keys` command; R11 whitelist registration.

4. Docs: bilingual manual added as a pair; architecture boundary rules R9 / §1 / R11 written back.

### Non-Goals

- No yaterc config option / pin-state persistence (valid within session; project later if needed);

- No exposing which-key to the extension API (`ExtensionAPI` 14 names frozen, untouched);

- No detection of "binding points to unregistered action": vim binding tables heavily use pseudo-action names with spaces

  (`"move left"` etc., actually going through hard-coded branches), static determination would inevitably false-positive; if needed, can later do runtime statistics in `ActionRunner`;

- No changes to `EditorView` / `statusbar.py` (the repo's only L2→L3 exception surface is not expanded further);

- vsc does no fake-prefix auto-popup (see requirement #4's semantic ruling);

- No new `Protocol` / shared context type / EventBus (R2, §4).

## 3. Architecture Rulings and Clause Mapping

```mermaid

flowchart TD

    subgraph L3["L3 调度"]

        ED["Editor.handle_key / handle_raw_key"]

        WK["flows/whichkey_flows.py<br/>WhichKeyFlows (新)"]

        ACT["actions.py / commands.py<br/>toggle_whichkey / :check-keys (新)"]

    end

    subgraph L2["L2 组件"]

        PN["editor_view/whichkey.py<br/>WhichKeyPanel (新, id=which-key)"]

    end

    subgraph L1["L1 会话与模型"]

        KM["keymaps/base.py<br/>pending_prefix() (新)"]

        VIM["keymaps/vim.py<br/>覆写 + RESERVED_KEYS + F9"]

        VSC["keymaps/vsc.py<br/>F9"]

        CON["keymaps/conflicts.py (新, 纯扫描)"]

    end

    ED -->|"每键 refresh_ui + ctrl+w 分支补刷"| WK

    ACT --> WK

    WK -->|"show_entries / clear (R11 冻结登记)"| PN

    WK -->|"active.pending_prefix()"| KM

    VIM -.->|"覆写"| KM

    WK -->|"find_key_conflicts"| CON

    CON --> VIM

    PN -->|"theme.active() 自持 (R13)"| PN

```

| Clause | Touched | Handling / Guard |
|---|---|---|
| R4 | `keymaps/*` must not import editor_view | New `conflicts.py` is pure logic with zero UI imports; guard `test_keymaps_services_and_models_stay_ui_free` |
| R5/R7 | action / command go through built-in table | `actions.py` / `commands.py` each +1 registration, shell load path unchanged; guard `test_editor_does_not_import_action_tables` / `test_shell_loads_the_builtin_tables` |
| R9 | New widget id `#which-key` | `Editor` passes id; styling component self-contained (`#statusbar` precedent); rule doc R9 list written back (plan-f); shell `app.tcss` needs no change |
| R10 | Panel must not swallow keys | `Static` has no focus and does not consume key events; test `test_panel_never_consumes_key_events` |
| R11 | L3 flows new editor_view import | `UI_FROZEN_FILES` registers `flows/whichkey_flows.py` (`yate.editor_view` + `yate.editor_view.whichkey`); guard `test_collaborators_keep_widget_coupling_frozen` |
| R13 | Component self-contained theme | `theme.attach` broadcasts coloring, L3 does not touch `.styles.*`; guards T1/T2 cases |
| §3.8 | New flow module integration | Named `WhichKeyFlows`, class attribute declaration, `_build_pane_stack` factory construction, `__init__` order comments, whitelist registration, rule list sync — all six steps; guards `test_flow_modules_hold_no_app_handle` / naming guard |

## 4. Key Design Decisions

1. **Suspended-state observation = L1 read-only polling, not callback broadcast**: `handle_raw_key` goes through `refresh_ui` on every key,

   synchronously reads `pending_prefix()` with zero extra channel; §4 threshold (≥3 scenarios)

   not reached, no new signal added.

2. **Candidate matching = literal-prefix rule on binding table**: `spec.startswith(pending) and

   len(spec) > len(pending)`(`{...}` placeholders only appear after the first character, literal prefix is safe:

   `d` → `dd` / `d{motion}`; `f` → `f{char}`; `"` → `"{a-z}`). Complex chord trees

   (full which-key.nvim semantics) are not done — yate's binding table is flat spec, the prefix rule already covers

   all existing forms with zero false positives (test pinned).

3. **ctrl+w window chord belongs to which-key's display scope**: `WindowFlows.window_pending`

   is already a read-only property, inject a `StateQuery` probe, the fourteen second keys rendered via a constant table (text consistent with existing prompt strings).

4. **vsc semantics = pinned quick-reference table**: vsc `handle_key` is a stateless single-key lookup, there is no "which level have I typed to";

   faking a prefix state (e.g. treating modifier keys as prefix) would produce large numbers of unreachable candidates,

   violating which-key's value, so explicitly ruled out (the vsc part of issue point #4).

## 5. Alternative Approaches and Rejection Reasons

| Alternative | Rejection reason |
|---|---|
| A. Panel folded into a single statusbar line | A single line can't fit the which-key grid; statusbar already carries R14's only L2→L3 exception, adding more responsibility violates single responsibility; `mode_chip` is already a shared pure function, adding panel logic would push statusbar over threshold |
| B. ModalScreen full-screen overlay | which-key's value is "doesn't steal focus during input"; modal would be taken over by the `has_modal_screen` gate, breaking the key dispatch path and real-time behavior |
| C. floating popup (completion-popup-style offset floating) | Floating positioning interacts complexly with pane split / scroll / terminal dock boundaries (completion has its own dedicated positioning logic); a static slot inside the dock composes in one line, zero positioning code |
| D. UI notification built into Keymap layer (chord-change callback) | L1 must stay UI-free (R4); KeyUi is already callback-recording, adding a broadcast surface violates minimal change; polling semantics here is once per key, cost negligible |
| E. Conflict detection in L3 flows | Pure logic with no UI, landing in L1 `keymaps/` can be directly reused by commands, future help pages, and tests, and does not touch R4/R11 surfaces |
| F. Use `services/events.py` EventHub to broadcast chord changes | §4 explicit: adding a signal requires ≥3 usage scenarios with dynamic subscriber add/remove; currently the only consumer is the which-key panel, synchronous polling is sufficient |
| G. Reuse F1 HelpScreen as the real-time panel | Full reference page and incremental candidate hint are two different interactions; mixing them would turn F1 into a "half-screen flash", and HelpScreen has no concept of input state |

## 6. Step-by-Step Implementation and Waves

Wave table (sole basis for scheduling, details see [which-key-plans/overview.md](which-key-plans/overview.md)):

| Wave | Sub-plan | Input | Changed files (source) | Output | Acceptance command (worktree venv, excerpt, full version see sub-plan) |
|---|---|---|---|---|---|
| wave-1 | [plan-a](which-key-plans/which-key-keymap-observer-plan-a.md) ∥ [plan-b](which-key-plans/which-key-conflicts-plan-b.md) ∥ [plan-c](which-key-plans/which-key-panel-plan-c.md) | This plan §3/§4 + each sub-plan's task brief | a: `keymaps/base.py`, `keymaps/vim.py`, `keymaps/vsc.py`; b: `keymaps/conflicts.py`(new); c: `editor_view/whichkey.py`(new), `resources/which-key.tcss`(new) | `pending_prefix()` / `RESERVED_KEYS` / F9 binding; conflict scan module; panel component and styles | `pytest tests/test_vim_keymap.py tests/test_vsc_keymap.py tests/test_keymaps_conflicts.py tests/test_whichkey_panel.py -q --cov-fail-under=0`; `pyright yate/keymaps/ yate/editor_view/whichkey.py`; `pytest tests/test_architecture.py -q --cov-fail-under=0` |
| wave-2 | [plan-d](which-key-plans/which-key-flows-plan-d.md) | wave-1 three artifacts (`pending_prefix` / `find_key_conflicts` / `WhichKeyPanel`) | `flows/whichkey_flows.py`(new) | WhichKeyFlows (candidate computation + panel driving + pin state + conflict report exit) | `pytest tests/test_whichkey_flows.py -q --cov-fail-under=0`; `pyright yate/flows/whichkey_flows.py`; architecture tests exclude R11 coupling cases via `-k` (timing note see sub-plan acceptance section) |
| wave-3 | [plan-e](which-key-plans/which-key-wiring-plan-e.md) | wave-2 artifact (`WhichKeyFlows`) | `editor.py`, `actions.py`, `commands.py`, `tests/test_architecture.py`(whitelist) | Editor assembly + built-in table + R11 registration + full gate green again | `pytest tests/test_architecture.py -q --cov-fail-under=0` (no `-k`); `pyright yate/ tests/`; `pytest tests/ -q --cov-fail-under=0`; manual smoke (sub-plan §acceptance) |
| wave-4 | [plan-f](which-key-plans/which-key-docs-plan-f.md) | wave-3 measured facts | `.trae/rules/architecture-boundaries.md`, `yate/docs/which-key.en.md`(new), `which-key.zh.md`(new) | Rule write-back + bilingual manual | Pure docs, test exempt per misc-rules §3, manual check list see sub-plan |

Each step's "input / changed files / output / acceptance command" details follow the sub-plan links above

(each sub-plan is self-contained with its three-element test cases and commands).

## 7. Risk List and Rollback Paths

| Risk | Level | Mitigation | Rollback |
|---|---|---|---|
| `pending_prefix()` misses newly added chord forms | Low | Per-form test pinning; method docstring states the contract (new chord must override synchronously) | Locally revert vim.py hook, panel degrades to pin-only |
| Panel squeezes edit area / width overflow | Low | CSS `max-height` + `display:none` default; `theme.cell_len` measures width | Closing the compose point in one place hides the whole |
| `<f9>` unreachable on some terminals | Low | action and `:check-keys` dual-channel redundancy; manual notes | No rollback needed |
| R11 whitelist missing registration / rule doc drift | Medium | Acceptance runs architecture tests to intercept; plan-f writes back after wave-3 per measurements | Restore whitelist key + rule section |
| Per-key candidate scan performance | Low | Binding table ~60 entries O(n), no pre-optimization; discuss caching only if measured regression | Stateless, no rollback surface |
| Accidental damage to existing key path (R10 double dispatch) | Low | Panel doesn't consume keys; ctrl+w branch supplementary refresh only adds rendering | Restore the single indentation change in handle_key |

**Overall rollback path**: the four waves each form an independent commit; if any wave fails

`git checkout -- <that wave's files>` + delete newly created files reverts to the previous wave; no data migration,

no config compatibility surface. After all waves complete, the feature can still be disabled in one click by removing the panel compose point (one place in editor.py), preserving L1/L3 assets for later enablement.

## 8. Relationship to Other Plans

- Depends on existing: 2026-10-17 layer-cut split (`keymaps/keys.py` L0), `WindowFlows`

  ctrl+w state machine, R14 facade (not touched by this plan).

- Does not depend on or block other in-flight tasks; within a wave can be dispatched in parallel per subagent-workflow

  (wave-1's three sub-plan files do not overlap each other).

## 9. Execution Log (Live Backfill)

Branch `feat/which-key`, baseline `1133a72`; four waves landed in planned order, each wave a separate commit:

| Step | Commit | Content |
|---|---|---|
| Plan | `6d5ebe2` | Master plan + 4 sub-plans (later refined per user request) |
| Sub-plan refinement | `e2d13f1` | Split into 6 parts (a~f), 4 waves; `overview.md` and §6 synced |
| wave-1 | `1f6434c` / `23f0ff1` / `8077e97` | plan-a key observation / plan-b conflict scan / plan-c panel component |
| wave-2 | `fb0ae85` | plan-d `WhichKeyFlows` |
| wave-3 | `b1940fe` | plan-e wiring + built-in table + R11 registration |
| wave-4 | `b8534d3` | plan-f rule write-back + bilingual manual |
| pr-review iteration | `308e5b6` | Conflict report categorized counts and reserved explanation + doc sync |

### Closing Gate Measurements (worktree venv, all real exit codes)

| Gate | Command | Result |
|---|---|---|
| Type | `pyright yate/ tests/ tools/` | Exit code 0, `0 errors, 0 warnings, 0 informations` |
| Test | `pytest tests/` | Exit code 0, `2539 passed, 9 skipped` |
| Architecture | `pytest tests/test_architecture.py` | Exit code 0, 35 passed |
| Coverage | `pytest tests/ --cov --cov-fail-under=75` | Exit code 0, `Total coverage: 92.05%` |
| Smoke | `python -m tools.smoke_test compare --fail-only` | 1354/1354 checks, 112/112 scenarios passed; exit code 1, the only red is **preexisting drift outside this branch** (see below) |
| Negative drill | Temporarily removed `yate.editor_view.whichkey` member from `UI_FROZEN_FILES["flows/whichkey_flows.py"]` | R11 guard turned red as expected, precise interception; restored and green again |

### Deviations and Unplanned Handling (each with measured basis)

1. **plan-a count regression (implementation detail)**: `pending_prefix()` — when operator is pending, vim had already cleared `count_str` and moved the count into `op_count`, so implementing exactly per the plan snippet would make the plan's own `"2d"` / `"2df"` assertions fail (probe measured `count_str='' op='d' op_count=2`). Handling: when `count_str` is empty and operator is pending, fall back to displaying `str(op_count)`; bare `d` with no count (`_typed_count()` returns `None`) does not falsely show `1d`. Assertions not downgraded.

2. **plan-b test data (internal contradiction in plan)**: Sort rule is ascending by `key_name(raw)`,

   while `key_name("zz")` is the quoted form `"'zz'"`, whose first character is less than `<`, conflicting with the plan test table's "`<esc>` comes first". Handling: only changed that case's data `"zz"` to `"z"`, the two assertions untouched character by character.

3. **plan-d type detail**: `reserved` added explicit `frozenset[str]` annotation (required by pyright strict, pure annotation); pinned whole-table header uses `self.keymaps.name` (not specified by plan, pinned by test); candidate description falls back to `str(binding.action)` same strategy as help page.

4. **plan-e premise deviation**: Plan said "architecture fully red before registration", measured baseline was green

   (`35 passed`) — the guard only iterates already-registered keys in `UI_FROZEN_FILES`, unregistered files are not in the scan surface; after registration the guard stays green and the negative drill confirmed interception works. Plan's "manual smoke"

   was replaced by `textual-pilot-smoke` three scenarios (pending chord show/hide / F9 pin and close / `:check-keys` overlay), all passed then temporary script deleted.

5. **plan-e out-of-list blockers (orchestrator handling)**: Executor reported 3 out-of-list failures per discipline,

   all companion fixes to the new surface of this task, not assertion downgrades — `tests/test_action_table.py`

   registers `whichkey.toggle` and `whichkey` namespace; `tests/test_whichkey_panel.py`

   adds `@override`; `tests/test_whichkey_flows.py`'s candidate case switched to the public `refresh()` path (eliminating private member access).

6. **plan-f acceptance adjustment**: Plan contained a `git diff --stat` command, conflicting with the "executor forbidden to run git" discipline, replaced with equivalent grep / AST verification (`UI_FROZEN_FILES` 10 keys vs §1 list's 11 names differ by the existing `extension_flows.py`, consistent with R11 registration fact). Rule R11 item's flows enumeration missed `whichkey_flows.py`, filled in by orchestrator to eliminate rule/whitelist drift.

7. **pr-review iteration (`308e5b6`)**: `:check-keys` report changed to categorized counts

   (`-- N conflict(s) (D duplicate, R reserved)`) + reserved-class trailing explanation,

   and the bilingual manual clarifies that under native vim keymaps the 8 reserved lines are help mirrors of built-in branches,

   the scan's real target is **later-added** bindings (e.g. extensions) — otherwise users would misread existing help lines as defects; also removed the unused `PendingQuery` alias, added `_candidates`'s

   raw-byte spec never-matching explanation; manual adds "count + operator shows header only" limitation.

8. **Preexisting smoke drift (unrelated to this branch, registered as existing issue)**: the only red

   `replace_single_all: DRIFT（confirm_loop_mode: new check）` originates from

   `4fcb8df test(smoke): sync replace scenarios with per-match confirm loop` changing the scenario check item without regenerating the baseline; this branch's `git diff --name-only` contains no `tools/` files, so no causal relation to this task. Baseline regeneration is a separate matter, not done this time.

### issue Five-Point Acceptance Mapping

| # | Requirement | Landing point and measurement |
|---|---|---|
| 1 | Panel shows combo and description | `WhichKeyPanel` (`#which-key`, bottom dock, above statusbar); pilot smoke observed `dd` / `d{motion}` rows |
| 2 | which-key.nvim style UI | Suspended-sequence header + grouped candidate grid + overflow truncation hint (`MAX_ROWS` 12) |
| 3 | Real-time update / toggle | vim auto show/hide per key (`pending_prefix()`) + `<f9>` pin; ctrl+w branch supplementary refresh |
| 4 | vim simple / vsc more cautious | vim reuses in-instance chord state; vsc has no prefix state, semantics is pinned grouped quick-reference (no fake prefix) |
| 5 | Key conflict detection | `keymaps/conflicts.py` pure scan (duplicate + reserved) + `:check-keys` → `OutputScreen`; native vim measured 8 reserved all help mirrors, vsc zero false positive |
