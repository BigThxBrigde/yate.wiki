# repo-structure-layering-audit-review-fixes-plan

- Source: [`../reviews/2026-10-17-repo-structure-layering-audit.md`](../reviews/2026-10-17-repo-structure-layering-audit.md)

  (2026-10-17 repo structure / layering / module organization audit; S-1…S-11 numbering carried over from that record)

- Sub-plan directory: [`repo-structure-layering-audit-review-fixes-plans/overview.md`](repo-structure-layering-audit-review-fixes-plans/overview.md)

  (This master plan sets scope and waves; **per-change details take the sub-plans as the sole normative source**)

- Branch: `enh/full-repo-audit` (worktree `../yate-full-repo-audit`)

- Date: 2026-10-17 (v3)

- Status: **Approved for execution** (user instruction 2026-10-17: "revise the plan, preferably with clean layered separation, but do not violate the rules")

- Sole normative source: this plan + sub-plan directory + all 8 rule documents under [`../rules/`](../rules/) (each read in full before drafting)

## I. Goals and Non-Goals

**Goals**:

1. **S-1** (MAJOR) —— **Make the layering clean** (user instruction): `keymaps/base.py` currently mixes L0/L1

   (key notation + `ActionContext` holding `EditorSession`). This round does the **code-side split**:

   - New `yate/keymaps/keys.py` (**L0**): key notation (`SPECIAL_KEYS` / `parse_key` / `key_name`), zero upper-layer dependencies;

   - `yate/keymaps/base.py` is narrowed to **L1**: `Keymap` / `KeyBinding` / `KeyUi` / `ActionContext` /

     `ActionFunc` / `ActionRunner`, and re-exports the notation symbols for the historical import surface (downward re-export, compliant);

   - `yate/keyproto/legacy.py` (L0) now takes `SPECIAL_KEYS` from `yate.keymaps.keys` —— after the split

     **zero L0→L1 edges repo-wide**, no L0 exception needed;

2. **S-2** (MAJOR): `editor_view/statusbar.py` (L2) reads the L3 extension facade —— register the L2→L3 exception,

   making it the **sole registered upward edge** repo-wide after the split (sub-plans a / b);

3. **S-6 / S-7 / S-8 / S-4** (MINOR): `tests/README.md` stale paths, `editor_view/theme.py` facade exception,

   `dist_meta.py` layer and guard surface, `services/` portal docstring and `yxp.py` ownership (sub-plans a / c / d);

4. **S-11** (INFO): wheel resource manifest forensics —— **already completed in practice** (see §VII.3).

**Acceptance criteria (hard)**: after the split, repo-wide upward edges are **exactly 2** (both `editor_view/statusbar.py → yate.services.extensions`

and `… → yate.services.extensions.bridges`), frozen by the new guard `test_no_unregistered_upward_imports`;

`keymaps` no longer has any L0/L1 exception.

**Non-goals** (tracked separately): S-3 `editor_view/` subdomain-ization, S-5 `tools/pack` rename, S-9 `editor.py` split,

S-10 `tests/` directory-ization, 6-package import-cycle refactoring; no new architectural concepts introduced.

## II. Investigation Forensics (measured this round, worktree sandbox `.venv`)

| Evidence point | Measurement | Basis |
|---|---|---|
| Baseline gate | `pyright yate/ tests/ tools/` → 0/0/0 exit 0; `pytest tests/test_architecture.py -q` → 31 passed | Measured |
| S-1 mixed-layer evidence | `yate/keymaps/base.py:17` `from yate.session import EditorSession`; `:29` `SPECIAL_KEYS`; `:97` `def parse_key`; `:155` `def key_name`; `:191` `type ActionFunc`; `:198` `KeyBinding`; `:230` `ActionContext` —— notation family (lines 1–189) and action family (from line 191) are **naturally separable** | Measured |
| S-1 notation-family external refs | `yate/keyproto/legacy.py:11` `from yate.keymaps.base import SPECIAL_KEYS` (**sole L0 consumer**); `yate/keymaps/vim.py:39`, `yate/keymaps/__init__.py:20-21`, `tests/test_editor_core.py:29`, `tests/test_extensions.py:14`, `tests/test_input_assist.py:30` also take `parse_key`/`key_name` (zero-change via compatible re-export) | Measured |
| S-1 action-family refs | `ActionContext`: `actions.py:16` / `editor.py:58` / `registries.py:21`; `KeyUi`: `editor.py:58`; `KeyBinding`: `editor_view/modals.py:13` / `keymaps/vsc.py:7` / `services/extensions/api.py:20`; `ActionRunner`: `editor_view/palette.py:34` / `flows/overlay_flows.py:30`; `Keymap`: `keymaps/registry.py:14` / `vsc.py:7` / `services/extensions/api.py:20` | Measured |
| S-1 contract constraint | `KeyBinding.action: str \| ActionFunc` (`:203`) references `ActionFunc = Callable[[ActionContext], None]` (`:191`) → action family must be co-located, hence `base.py` belongs to L1 | Measured |
| Layer measurement (v2 old table, for reference) | Under the table "`base\|vim\|vsc`=L0, registry/package-root=L1" there are exactly 3 upward edges (incl. `keymaps/base.py -> yate.session`) | Measured |
| Expected after split | Under the table "`keys.py`=L0, rest of `keymaps/`=L1", `keyproto/legacy.py → keys.py` is same-layer, `base.py → session` is same-layer → only 2 statusbar upward edges remain | To be measured by guard after plan-f lands |
| S-2 coupling shape | `yate/editor_view/statusbar.py:29-30` two imports; `:83-84` constructor-parameter injection (type-annotation level) | Measured |
| S-11 wheel | Isolated build `pip wheel . --no-deps` succeeded (exit 0): `yate/resources/` 25 items, `yate/docs/` 9 items, `yate/extensions/` 12 items, total 215 entries —— pyproject declaration holds | Measured (§VII.3) |

## III. Fix × Landing-point Matrix

| ID | Audit item | Change surface | Sub-plan |
|---|---|---|---|
| Fix-F | S-1 code split: notation sunk to `keymaps/keys.py` (L0), `base.py` narrowed to L1, `keyproto/legacy.py` repointed | `yate/keymaps/keys.py`(new) / `yate/keymaps/base.py` / `yate/keyproto/legacy.py` | f |
| Fix-A | S-1 layer registration (new split) + S-8 `dist_meta.py` + S-7 `theme.py` exception + S-4 `yxp.py` ownership | `.trae/rules/architecture-boundaries.md` | a |
| Fix-B | S-2 register L2→L3 facade exception | same as above | a |
| Fix-D | Layer guard (2-item whitelist + `dist_meta.py` into UI-free surface) | `tests/test_architecture.py` | b |
| Fix-C1 | S-6 `tests/README.md` stale paths and coverage-table wording | `tests/README.md` | c |
| Fix-C3 | S-4 portal docstring (code side) | `yate/services/__init__.py` | d |
| Fix-D2 | S-11 wheel resource forensics | none (completed) | e |

## IV. Alternative Plans and Rejection Rationale

- **Plan D (adopted)**: **notation sunk + action family to L1** (Fix-F) —— `keys.py`(L0) holds only key notation,

  `base.py`(L1) holds `Keymap`/`KeyBinding`/`KeyUi`/`ActionContext`, `base.py` re-exports notation for the historical import surface (downward);

  L0 consumer (`keyproto/legacy.py`) repointed to `keys.py`.

  Rationale: (1) layering is **clean by file**——`keys.py` is pure L0, `base.py` is pure L1, no more mixing;

  (2) **zero exceptions**: after the split, repo-wide upward edges are only the 2 registered statusbar ones;

  (3) change surface is minimal (1 new file + internal move within base + **1-line** cross-module repoint), all other reference points zero-change via compatible re-export;

  (4) enforced by the layer guard——if L0 code later imports `keymaps.base`, the guard fails immediately.

- **Plan A (rejected, v2 original)**: keep the `base|vim|vsc`=L0 split, register `keymaps/base.py -> yate.session`

  as an exception. Rejection: the user instruction demands "clean layered separation"; though the exception is compliant, L0 packages still import L1,

  so the layering remains mixed (two layer ranks within one package held together by an exception).

- **Plan B (rejected)**: reorder `keymaps/` wholesale to L1, **without moving out notation**. Rejection (measured): `yate/keyproto/legacy.py:11`

  is an L0 consumer; after reordering, `legacy.py → keymaps/base.py` becomes a new upward edge, requiring another exception —— contrary to "do not violate the rules";

  measured comparison: this plan yields 4 upward edges (incl. 1 new), Plan D yields 2.

- **Plan C (rejected)**: only move `ActionContext`/`KeyUi`/`ActionFunc`/`ActionRunner` out to a standalone L1 module,

  keep `base.py` as L0. Rejection: `ActionFunc` is referenced by `KeyBinding.action` (`base.py:191,203`),

  `KeyBinding` and the action family must be co-located; after moving out, `base.py` still must import L1 (same problem under a new name), and more touch points

  (`actions.py`/`registries.py`/`editor.py`/`flows/*`/`services/extensions/api.py`).

- **Plan E (rejected)**: only rewrite the rule text, do no split and add no guard. Rejection: the root cause of both MAJOR items is

  "rules and implementation drifted with no guard" (historical drift twice: R11 flows enum missing 2 files, 5 exempted line counts).

- **Plan G (rejected)**: do S-3 / S-5 / S-9 structural refactoring in this round too. Rejection: multi-file refactoring across guard surfaces

  (R9 id and tcss selectors, `UI_FROZEN_FILES` keys, CLI/CI references) would lose control of the acceptance surface.

## V. Step-by-step Implementation Plan

### 5.0 Execution Flowchart

```mermaid

flowchart LR

    S0[Step0 plan v3 and sub-plans on disk] --> W1

    subgraph W1["wave-1 (parallel, non-overlapping files)"]

        F[plan-f code split keys.py + base.py + legacy.py]

        A[plan-a rule layer registration]

    end

    W1 --> W2

    subgraph W2["wave-2 (parallel)"]

        B[plan-b layer guard 2-item whitelist]

        C[plan-c tests/README]

        D[plan-d services docstring]

    end

    W2 --> E[plan-e wheel forensics completed]

    E --> G[full gate run by main agent personally]

    G -->|red| F

    G --> R[code-review-expert review]

    R -->|BLOCKER/MAJOR| F

    R --> H[backfill + stepwise commits]

```

Wave dependencies (hard): **plan-b must come after plan-f** (before the split, `legacy.py → keymaps.base` is still an upward edge,

the guard would go red); plan-a and plan-f touch non-overlapping files, so they can run in parallel.

### 5.1 Sub-plan Index

| Wave | Sub-plan | Exclusive files |
|---|---|---|
| wave-1 | [`...-keys-split-plan-f.md`](repo-structure-layering-audit-review-fixes-plans/repo-structure-layering-audit-review-fixes-keys-split-plan-f.md) | `yate/keymaps/keys.py`(new), `yate/keymaps/base.py`, `yate/keyproto/legacy.py` |
| wave-1 | [`...-rules-plan-a.md`](repo-structure-layering-audit-review-fixes-plans/repo-structure-layering-audit-review-fixes-rules-plan-a.md) | `.trae/rules/architecture-boundaries.md` |
| wave-2 | [`...-guard-plan-b.md`](repo-structure-layering-audit-review-fixes-plans/repo-structure-layering-audit-review-fixes-guard-plan-b.md) | `tests/test_architecture.py` |
| wave-2 | [`...-tests-readme-plan-c.md`](repo-structure-layering-audit-review-fixes-plans/repo-structure-layering-audit-review-fixes-tests-readme-plan-c.md) | `tests/README.md` |
| wave-2 | [`...-services-init-plan-d.md`](repo-structure-layering-audit-review-fixes-plans/repo-structure-layering-audit-review-fixes-services-init-plan-d.md) | `yate/services/__init__.py` |
| wave-3 | [`...-wheel-probe-plan-e.md`](repo-structure-layering-audit-review-fixes-plans/repo-structure-layering-audit-review-fixes-wheel-probe-plan-e.md) | none (completed) |

Cross-sub-plan consistency contract (verbatim 2-item whitelist, 32 test count, `extensions/` skipped) see

[`overview.md` §III](repo-structure-layering-audit-review-fixes-plans/overview.md).

### 5.2 Sub-agent Task Brief Highlights (per subagent-workflow §II/§V)

- Sole normative source = the assigned sub-plan (incl. verbatim anchors/target text) + master plan §III; "treat it as authoritative, do not guess from common sense";

- Permissions: explicit `acceptEdits` (those needing to run commands get `bypassPermissions`); wave-internal batch size ≤3; probe liveness in the same turn after spawn;

  on death or plan change → main agent executes personally and annotates truthfully;

- Exclusive files: touch only assigned files; trust only on-disk results (main agent re-runs acceptance commands); report includes commands, output, and exit codes.

### 5.3 Steps and Commit Discipline

| Step | Content | Commit message |
|---|---|---|
| Step 0 | plan v3 + sub-plans on disk | `docs(plan): clean-split the keymaps layer for the audit fixes` |
| Step 1 | wave-1: plan-f ∥ plan-a | `refactor(keymaps): split key notation into the L0 keys module` / `docs(rules): register the clean keymaps split and the L2 facade exception` |
| Step 2 | wave-2: plan-b ∥ plan-c ∥ plan-d | `test(architecture): guard unregistered upward imports` / `docs(tests): fix the stale coverage map references` / `docs(services): list the service members in the package docstring` |
| Step 3 | plan-e: completed (§VII.3) | — |
| Step 4 | full gate (§VI) | — |
| Step 5 | code-review-expert review + iterate | — |
| Step 6 | backfill this plan §VII + audit record §IV | `docs(plan): backfill the structure audit fix execution record` |

## VI. Acceptance Commands (Step 4, run by main agent personally)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/          # 0 errors / 0 warnings / 0 informations

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q # 32 passed

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/ -q --cov --cov-fail-under=75

```

## VII. Risk List and Rollback Path / Execution Record

### 7.1 Risks

| Risk | Mitigation / Rollback |
|---|---|
| Missed reference after split (notation symbols taken from base) | `base.py` keeps notation re-export → existing reference points zero-change; `legacy.py` single-line repoint; full pytest as safety net |
| `keys.py` accidentally pulls in upper-layer deps | layer guard table + pyright; `keys.py` uses only stdlib (`re`) |
| Rule and guard whitelist inconsistent | master plan §III.1 verbatim contract; main agent reconciles verbatim at closure |
| plan-b lands before plan-f causing guard red | hard wave dependency (§V.0): plan-b is in wave-2 |
| docstring / test / product-code change trips the gate | pure-doc exemption (misc-rules §III) does not apply, run §VI in full |
| sub-agent produces nothing / plan change | probe liveness same turn; on death or change, main agent takes over and annotates truthfully (occurred once this round, see 7.4) |
| Rollback | single commit per step, `git revert <sha>`; the split itself carries no data/behavior semantic change |

### 7.2 Revision History (once before and once after execution)

1. **v1 → v2**: Fix-A changed from "reorder keymaps to L1" to "register L0→L1 exception" (measurement found reordering would newly introduce

   `keyproto/legacy.py → keymaps/base`).

2. **v2 → v3 (user instruction 2026-10-17)**: "revise the plan, preferably with clean layered separation, but do not violate the rules" ——

   adopted Plan D (notation sunk + action family to L1): v2's "register exception within L0 package" was rejected (layering still mixed);

   Plan B (wholesale L1 without moving notation) was rejected (adds an upward edge, contrary to "do not violate the rules").

   This change also discarded the v2-based on-disk output of the two wave-1 members (already shutdown; main agent reset the files per v3 and re-ran).

### 7.3 wheel Resource Forensics Conclusion (plan-e, completed)

`pip wheel . --no-deps` (isolated build, exit 0) → `yate-0.2.11-py3-none-any.whl`:

`yate/resources/` **25** items (16 tcss + 4 md + fonts 3 + theme_examples 2), `yate/docs/` **9** items,

`yate/extensions/` **12** items, total **215** entries —— the `pyproject.toml` resource declaration **holds**, S-11 closed,

no packaging-config change needed.

### 7.4 Gate Measurements (run by main agent personally, worktree sandbox `.venv`)

| Gate | Baseline | Final state |
|---|---|---|
| `pyright yate/ tests/ tools/` | 0/0/0, exit 0 | **0/0/0, exit 0** (had shown 2 `reportUnusedImport` at `yate/keymaps/base.py:21`, zeroed after fix in commit `a4e9bf0`) |
| `pytest tests/test_architecture.py -q` | 31 passed | **32 passed, exit 0** (incl. new guard `test_no_unregistered_upward_imports`) |
| `pytest tests/ -q --cov --cov-fail-under=75` | 91.98% (branch record) | **91.92% ≥ 75%, exit 0** (coverage run is the full run; the two commands merged into one execution) |
| Upward edges measured (post-split) | 3 edges (v2 old table, incl. L0 exception) | **2 edges**: `editor_view/statusbar.py -> yate.services.extensions`, `… -> yate.services.extensions.bridges` —— verbatim consistent with guard whitelist |
| Negative drill | — | Temporarily added `from yate.keymaps.base import SPECIAL_KEYS` in `yate/keyproto/frames.py` → `pytest tests/test_architecture.py -q -k upward` **1 failed, exit 1**, the failure precisely reported `keyproto/frames.py -> yate.keymaps.base` and the "register them in architecture-boundaries.md section 1 / R14" guidance; after revert, 32 passed, `frames.py` zero diff |
| Notation import-surface check | — | Importers of `yate.keymaps.base` all sit at L1 and above (`actions.py`/`editor.py`/`registries.py`/`flows/overlay_flows.py`/`editor_view/{modals,palette}.py`/`services/extensions/api.py`/`keymaps/*`); on the L0 side only `keyproto/legacy.py → yate.keymaps.keys` |

### 7.5 Step-Commit Mapping / Deviation Record

| Step | Commit | Content |
|---|---|---|
| Step 0a | `0089483` | Master plan + sub-plan directory on disk (v2 split into sub-plans) |
| Step 0b | `178115d` | Plan v3: switched to clean split (keys sunk to L0) + rewrote sub-plans a/b |
| Step 1 (plan-a) | `e13cce3` | Rule layer registration: `keys.py`=L0 / rest of `keymaps/`=L1, statusbar L2→L3 exception, `theme.py`, `dist_meta.py`, `yxp.py`, 32 test count |
| Step 1 (plan-c) | `846e5ed` | `tests/README.md` stale paths and coverage-table wording |
| Step 1 (plan-f) | `c525d70` | New L0 `keymaps/keys.py`, `base.py` narrowed to L1, `keyproto/legacy.py` repointed |
| Step 2 (plan-d) | `f80727b` | `yate/services/__init__.py` portal docstring member list |
| Step 2 (plan-f fix) | `a4e9bf0` | Explicitly re-export `KEY_ALIASES` / `SPECIAL_KEYS` (fix pyright `reportUnusedImport` ×2) |
| Step 2 (plan-b) | `a812261` | Layer guard test + `UI_FREE_FILES` adds `dist_meta.py` (32 tests) |
| Step 3 | — | plan-e wheel forensics (read-only, conclusion in §7.3) |
| Step 4 | — | All four full gates green (see §7.4) |
| Step 5 | — | code-review-expert review (conclusion below) |
| Step 6 | this commit | Backfill this plan §7 + audit record §IV |

**Review conclusion (Step 5)**: **Overall: APPROVE** (0 BLOCKER / 0 MAJOR / 1 MINOR fixed on the spot).

Review performed by the main agent personally —— the dispatched `code-review-expert` member gave no report for 15 minutes, declared dead per

`subagent-workflow.md` §V.3 (no review artifact landed on disk), so the main agent executed it and annotated truthfully.

| Review area | Conclusion | Basis (measured) |
|---|---|---|
| Notation move verbatim | Pass | Script-generated unified diff between `base.py` notation block and `keys.py` body: the only diff is the 3 `ActionFunc` comment lines the main agent carried over at the block boundary (`keys.py` 183 lines, section 167 verbatim identical) |
| `keys.py` zero upper-layer deps | Pass | Whole-file imports only `from __future__ import annotations` + `import re`; docstring declares L0 and "L0 code imports from here" |
| `base.py` residual unused imports / missing refs | Pass | `pyright yate/ tests/ tools/` → 0/0/0 (had reported 2 `reportUnusedImport`, fixed by `a4e9bf0` via explicit PEP 484 re-export) |
| Does any L0 side still import `keymaps.base` | Pass | Import-surface scan: importers of `yate.keymaps.base` are all L1+ (`actions.py`/`editor.py`/`registries.py`/`flows/overlay_flows.py`/`editor_view/{modals,palette}.py`/`services/extensions/api.py`/`keymaps/*`); the sole L0-side one is `keyproto/legacy.py → yate.keymaps.keys` |
| Guard executable without false-positive/false-negative | Pass | Layer table 14 entries match rule §I item by item (`keymaps/keys.py` entry precedes `keymaps/`); whitelist exactly 2; negative drill `1 failed` (precisely reports `keyproto/frames.py -> yate.keymaps.base` + registration guidance), after revert 32 passed, zero diff |
| Rule-text self-consistency | Pass | §I text/Mermaid, §II table, §III.5②/③, R14, §VI R4 and the three test-count spots (`:49` / `:358` / `:435`) all read 32; old phrasing `keymaps/base\|vim\|vsc` has 0 hits |
| Doc out-of-bounds check | Pass | `tests/README.md` and `yate/services/__init__.py` diffs land only in doc/docstring regions; docstring in English, line width ≤100 |
| New doc path compliance | **1 MINOR fixed** | Sub-plan f §III had once contained a drive-letter absolute `cd` path (forbidden by doc-conventions §V; this record does not repeat that path), changed to a portable form |

**Deviation record (all with measured basis)**:

1. **Partial wave-order adjustment**: plan-c / plan-d (`tests/README.md` and `yate/services/__init__.py` docstring)

   ran in parallel with wave-1 —— both files are completely non-overlapping with wave-1 and carry no code-semantic change, only shortening the critical path;

   **plan-b strictly follows plan-f** (before the split, `legacy.py → keymaps.base` is still an upward edge and the guard would go red).

2. **plan-b negative-drill file swapped**: sub-plan b §IV originally planned to temporarily modify `yate/keyproto/legacy.py`,

   but to avoid concurrent edits to the same file with the plan-f member, instead temporarily inserted

   `from yate.keymaps.base import SPECIAL_KEYS` in `yate/keyproto/frames.py` (same L0→L1 violation class, equivalent interception effect, output in §7.4).

3. **plan-f first round failed pyright**: after `c525d70` landed, `yate/keymaps/base.py:21` reported 2 `reportUnusedImport`

   (`KEY_ALIASES` / `SPECIAL_KEYS` unreferenced within base.py, and no `__all__`).

   Fixed by the main agent via the PEP 484 explicit re-export idiom (`X as X`) in a separate commit `a4e9bf0`.

   Gap in sub-plan f: it did not write "re-exported names must be explicitly marked" into acceptance (only listed pyright 0/0/0).

4. **plan-a missing-item backfill**: the same file had 2 more stale "31" entries (§I edge-graph note, end-of-file comparison-table title),

   not covered by sub-plan a's 9-item checklist; the main agent ruled and authorized the member to backfill both to 32 / 2026-10-17 (keeping the in-file count self-consistent).

5. **v2 plan artifacts voided**: the first-round wave-1 member outputs (based on v2 "register L0 exception") of rule and guard changes were

   `git checkout`-reverted and re-run per v3; this is the settled cost of the user's plan change (2026-10-17).

6. **plan-e executed early**: wheel forensics completed during wave-1 (read-only, occupies no files).

7. **Main-agent takeover items**: plan-b negative drill (implemented and reverted by main agent after member shutdown), plan-f pyright fix.
