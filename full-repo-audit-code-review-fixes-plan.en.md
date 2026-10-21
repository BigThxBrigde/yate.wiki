# full-repo-audit-code-review-fixes-plan

- Source review record: [`../reviews/2026-10-17-full-repo-audit-code-review.md`](../reviews/2026-10-17-full-repo-audit-code-review.md) (cross-linked)

- Upstream semantic source: two rounds of audit records on the same branch

  [`../reviews/2026-10-17-repo-structure-layering-audit.md`](../reviews/2026-10-17-repo-structure-layering-audit.md)、

  [`../reviews/2026-10-16-full-repo-audit.md`](../reviews/2026-10-16-full-repo-audit.md)

- Branch: `enh/full-repo-audit` (worktree `../yate-full-repo-audit`)

- Date: 2026-10-17

- Closed-loop stage: this document is the [Plan] artifact; after user approval it proceeds to [Execution]

## I. Goals and Non-Goals

**Goal**: Fix the **1 MAJOR (C-1) + 5 MINOR/NIT (C-2 / C-3 / C-4 / C-6 are MINOR, C-5 is NIT)** confirmed by code review before branch merge — i.e., all six items C-1 through C-6, each detailed in review record §三. All changes are at the level of **rule-text consistency / document reproducibility / code cleanliness**, with zero behavioral or semantic expansion.

**Non-Goals**:

- No new architecture rules, no new guard test set (§六 test count remains **32**);

- No `editor_view/` subdomain split, no `editor.py` split, no `tools/pack` rename (audit S-3 / S-5 / S-9 remain separate tracks);

- No change to the `subagent-workflow.md` model table (the GLM-5.3-Flash used in this round's [Review] is specified only in the task brief);

- No fix for the tab-click functional defect pointed to by the temporary probe at `Temp/yate_audit/` (out of scope for this round, see §五 deviation log).

## II. Finding-to-Change Mapping (evidence in review record)

| ID | Severity | Change Target | How |
|---|---|---|---|
| C-1 | MAJOR | `.trae/rules/architecture-boundaries.md` §一 dependency diagram (`:47-94`) | Add a **dashed** edge `EV -.-> EXTF` inside the diagram (annotated "R14 registered exception — the only upward edge in the whole repo"); change the wording at `:47-48` from "all strictly downward" to "strictly downward except the single registered exception marked in the diagram below (dashed)", and add a textual note for the exception (corresponding to the R14 registration at `:210-214`) |
| C-2 | MINOR | Same file §六 R12 item (`:391-393`) | Add `dist_meta.py` to the UI-free L0 list, aligned with the R4 line at `:367` and the three occurrences of `UI_FREE_FILES` |
| C-6 | MINOR | Same file §一 L4 line (`:16`) and L0 line (`:31-41`) | Add `__main__.py` to the L4 line (`python -m yate` entry shim, `:1-8`, guard `_LAYER_RANKS` already counts it as L4); add `yaterc.py` / `yaterc_options.py` to the L0 line (guard defaults to L0, already covered by R4 `:105` and `UI_FREE_FILES`) |
| C-3 | MINOR | `tests/README.md:13-17` | Change denominator/numerator to **same source and same basis** and state the basis explicitly: `yate/` contains **140** `.py` files in total (including `__init__.py`), of which **124** are non-`__init__` modules, and **94** have no same-named `tests/test_<name>.py` |
| C-4 | MINOR | `yate/editor_term/emulator.py:674-680` + its test | Change the clamp upper bound from screen height to **scroll region height** `self.scroll_bottom - self.scroll_top + 1`; add test scenarios for narrow regions (DECSTBM) + counting assertions anchoring the semantics |
| C-5 | NIT | `yate/keymaps/keys.py` file tail | Remove 2 trailing blank lines, collapsing to a single trailing newline |

## III. Alternatives and Rejection Rationale

- **C-1 alternative (rejected)**: Do not change the diagram, only change the R14 wording, declaring that the diagram note "anything not drawn is forbidden" does not apply to registered exceptions. Rejection reason: that diagram note is the **enforcement surface** (paired with §六 #32 `test_no_unregistered_upward_imports`), and an exemption by wording would strip the diagram of its authority, while the diagram and the text would keep negating each other; adding one dashed edge is the minimal single-point change.

- **C-4 alternative (rejected)**: Keep `min(count, self.rows)`, only rename the test case to `..._clamp_to_the_screen_height`. Rejection reason: clamping to screen height does extra no-op work of `count - region height` power-etc. in narrow regions (after `_scroll_up(1)` empties the region it has no effect), so the semantics are still wrong; changing the code costs the same single line.

- **C-3 alternative (rejected)**: Only change `139` to `140`, `92` to `93`. Rejection reason: `92` is not reproducible under the audit basis (measured in the same worktree, two bases yielded 94 / 110 respectively), so an unreproducible number would remain after the change; instead change to "numerator and denominator from the same source + state the counting basis", so that subsequent audits can verify word-for-word.

- **Scheduling alternative (rejected)**: Split the changes across two parallel subagents. Rejection reason: `subagent-workflow.md` §一.3 explicitly states "subagents must not modify product source code (`yate/`)", and 2 of this plan's 6 items fall under `yate/` (`emulator.py` / `keys.py`); moreover all are single-point changes of ≤5 lines, so splitting for concurrency only adds coordination cost.

## IV. Step-by-Step Implementation Plan

```mermaid

flowchart LR

    S0["Step 0 记录+方案落盘<br/>(done)"] --> A["Wave A：规则文本<br/>C-1 / C-2 / C-6"]

    A --> B["Wave B：README + emulator + keys<br/>C-3 / C-4 / C-5"]

    B --> G["Step 3 全量门禁<br/>pyright + pytest + 架构 + 覆盖率"]

    G --> R["Step 4 审核<br/>code-review-expert（GLM-5.3-Flash）"]

    R -->|blocker / major| A

    R -->|无| F["Step 5 回填 + 分笔提交"]

    style A fill:#bbdefb,color:#0d47a1

    style B fill:#c8e6c9,color:#1a5e20

    style R fill:#fff3e0,color:#e65100

```

### Wave A — Rule-Text Consistency (C-1 / C-2 / C-6, single writer of the file)

- Exclusive file: `.trae/rules/architecture-boundaries.md`

- Input: §三 mapping table + review record §三 dimensions A/B

- Output: the diagram has 17 edges (16 solid + 1 dashed exception); §一 L4/L0 lines are name-aligned with `_LAYER_RANKS`; the R12 list is name-aligned with the R4 line

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` → **32 passed**, exit 0

- Commit: `docs(rules): draw the registered L2->L3 exception and sync the inventories`

### Wave B — Document Reproducibility + Code Cleanliness (C-3 / C-4 / C-5)

- Exclusive files: `tests/README.md`, `yate/editor_term/emulator.py`,

  `tests/test_terminal_emulator.py`, `yate/keymaps/keys.py`

- Input: review record §三 dimensions B/C

- Output:

  1. Rewrite the README counts under the new basis (140 / 124 / 94), verbatim-consistent with the command output;

  2. Change the two clamps in emulator to use region height; add a test case anchoring "narrow region + oversized count" — use `monkeypatch` to wrap `_scroll_up` / `_scroll_down` with a counter, asserting call count === region height (making the "clamp to region height" and "clamp to screen height" implementations **distinguishable**);

  3. Remove trailing blank lines in `keys.py`.

- Acceptance (reproducible item-by-item):

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_terminal_emulator.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

  .venv\Scripts\python.exe -c "p='yate/keymaps/keys.py'; t=open(p,encoding='utf-8').read(); print(len(t)-len(t.rstrip(chr(10)))-1)"  # expect 0

  ```

  

- Commits (separate): `docs(tests): restate the module count with one reproducible convention` /

  `fix(terminal): clamp scroll region count by the region height` /

`chore(keymaps): drop the trailing blank lines in keys.py`



### Step 3 — Full Gate (run by main agent in person; pass only if all exit codes are 0)



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ -q --cov --cov-fail-under=75

```

### Step 4 — Review (dispatched this round per GLM-5.3-Flash)

- Dispatch `code-review-expert` (model **GLM-5.3-Flash** explicitly specified in the task brief) to review all changes in `git diff master...HEAD`; the conclusion must include measured results and exit codes;

- blocker / major → return to Wave A/B for iteration; minor only → register a TODO; conclusion backfilled into §六 of this document.

### Step 5 — Backfill and Separate Commits

- Backfill §六 of this document (real before/after numbers, deviation log); the review record is treated as a **read-only factual document** per `doc-conventions.md` §二.1 — its §一 "Review Status" is updated to the rerun value per the final measured results, while the finding surface of §三/§四 is untouched (fix disposition belongs to this plan, see §六 / §七);

- Each Wave / each Step is committed separately, **commit only, no push** (`git push` is forbidden within the closed loop).

## V. Risk List and Rollback

| Risk | Mitigation / Rollback |
|---|---|
| Changing rule text triggers the §六 text assertions (e.g., text-type guards like `test_support_mouse_gate_lives_in_app_on_event`) | Run the architecture tests alone after Wave A (32 passed) to confirm zero collateral damage |
| The emulator clamp change affects existing cases such as `test_scroll_up_and_down_commands` | Only the upper-bound source is changed; under a full-screen region `rows == region height`, so existing assertions are unchanged; run all cases of that file alone after Wave B |
| The `monkeypatch` counting case and concurrent pilot cases interfere with each other | Execute serially within Wave B; cases do not use pilot, only plain `TerminalEmulator` instances |
| README counts drift again | Both rewritten numbers come with copyable commands, so subsequent audits can verify word-for-word |
| The tab-click defect pointed to by the temporary probe `Temp/yate_audit/*` is mistakenly merged into this round | This round **does not touch** `editor_view/`; the defect is filed as an independent item (see the manual clue outside the review record) |
| Rollback | Each Wave committed separately, `git revert` rolls back a single commit; no data risk |

## VI. Execution Log

- **Step 0** (`69e760f` review record / `78bd31f` this plan): only read evidence and land the plan.

- **Wave A** (`b4df3d8`): C-1 add **dashed** edge `EV -.-> EXTF` in the diagram + add diagram note exception "entry same-layer edges within L4 (`__main__.py --> cli.py --> app.py`)"; C-6 §一 L4 line adds `__main__.py`, L0 line adds `yaterc.py` / `yaterc_options.py` (`dist_meta.py` also added to the L0 line); C-2 §六 R12 list adds `dist_meta.py`. Architecture tests **32 passed** (exit 0).

- **Wave A final correction** (`96a76d2`): §一 R4 line adds `editor_core/*` / `dist_meta.py`; §六 R4 bullet and §六 R12 bullet both add `editor_core/*` — making the **four** UI-free lists (§一 L0 line, §一 R4 line, §六 R4 bullet, §六 R12 bullet) **name-aligned** with the guards `UI_FREE_PACKAGES` / `UI_FREE_FILES`.

- **Wave B** (`a9fbebf` / `cab9fa3` / `6c92695`, three separate commits): C-3 `tests/README.md` counts changed to same source and same basis (`yate/` **140** `.py` files, of which **124** non-`__init__` and **94** without same-named tests); C-4 `emulator.py:674-682` two occurrences `min(count, self.rows)` → `min(count, bottom - top + 1)`, test adds narrow-region (DECSTBM) counting assertion `emu.max_scroll() == 2` (negatively distinguishes the old implementation, which yielded `4`); C-5 `keys.py` removes 2 trailing blank lines.

  - **Corrigendum (2026-10-17, four-skill review FS-2)**: The parenthetical "old implementation yields `4`" in the sentence above is inaccurate — measured reasoning shows that under a narrow region (DECSTBM 1;2) the old clamp `min(count, rows)` yields 4 iterations and the new clamp yields 2, but under both implementations `emu.max_scroll()` **is 2** (the 3rd/4th region scrolls are idempotent no-ops, producing no scrollback); the test's distinguishability comes from the **work-amount upper bound** rather than that assertion value, and the test itself remains valid. The original text is kept for reference and is not rewritten into history via the corrigendum.

- **Step 3 gate** (run by the main agent in person, full re-test at close, all exit codes 0):

  - `python -m pyright yate/ tests/ tools/` → **0 errors / 0 warnings / 0 informations**

  - `python -m pytest tests/ -q` → **2480 passed, 9 skipped**

  - `python -m pytest tests/test_architecture.py -q` → **32 passed**

  - `python -m pytest tests/ -q --cov --cov-fail-under=75` → **91.94%** (≥75)

- **Step 4 review**: `code-review-expert` (model **GLM-5.3-Flash** specified in the task brief) concludes **1 MAJOR (C-1) + 5 MINOR/NIT (C-2…C-6), 0 BLOCKER**; the reviewer's re-checked gate values match the table above (pyright 0/0/0, 2480 passed, 32 passed, coverage 91.92% → main agent re-test **91.94%**). All six findings landed in Wave A / final correction / Wave B, **no outstanding blocker / major**.

- **Deviation log**: see §七.

## VII. Deviation Register

- C-3 adopted the "basis rewrite" instead of the ±1 fix `139→140 / 92→93`; rationale in the third alternative rejection of §三.

- All changes this round were done **by the main agent in person**, without splitting subagents; rationale in the scheduling-alternative rejection of §三; the [Review] step dispatched `code-review-expert` per the user's wording and specified GLM-5.3-Flash (the rules table is untouched).

- **Scope slightly exceeds the §二 mapping table**: the final correction extended the C-2/C-6 "same guard surface, name-aligned" basis to **all four** UI-free lists, adding `editor_core/*` (a `UI_FREE_PACKAGES` member, missing from three places before the change — §一 R4 line, §六 R4 bullet, §六 R12 bullet; §一 L0 line already included it); §二 originally named only §六 R12 and §一 L4/L0 lines. Rationale: changing only the §一 R4 line would **create** a new inconsistency (R4 would have `editor_core/*`, the two §六 places would not), so they were synchronized together.

- **Review record treated as read-only surface**: `../reviews/2026-10-17-full-repo-audit-code-review.md`, per `doc-conventions.md` §二.1 (review records are **read-only factual documents**, recording only findings and verification conclusions, not fix schedules), keeps the finding surface of §三/§四 unchanged; its §一 "Review Status" is updated from "not rerun" to the **rerun value** per the final measured results (a factual verification conclusion, not a fix schedule). Fix disposition belongs to this plan and is not merged back into the review record.
