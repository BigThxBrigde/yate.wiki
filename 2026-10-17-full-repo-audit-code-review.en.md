# Pre-merge code review for branch `enh/full-repo-audit` (2026-10-17)

- Branch: `enh/full-repo-audit` (worktree `../yate-full-repo-audit`)

- Scope: all changes in `git diff master...HEAD` (26 files, +2385/-202) — the layering/structural governance work produced by two rounds of audit, and its plan documents

- Nature: **read-only facts document** — records only findings and verification conclusions; contains no remediation schedule and no code changes (doc-conventions §二.1)

- Cross-references: the two rounds of audit records for this branch

  [`2026-10-17-repo-structure-layering-audit.md`](2026-10-17-repo-structure-layering-audit.md),

  [`2026-10-16-full-repo-audit.md`](2026-10-16-full-repo-audit.md);

  remediation plan [`../documents/full-repo-audit-code-review-fixes-plan.md`](../documents/full-repo-audit-code-review-fixes-plan.md)

- **Provenance statement**: this round of review was performed by the `code-review-expert` sub-agent (2026-10-17); its report was **not persisted to disk**

  (no corresponding record exists under `.trae/reviews/`); this record was **reconstructed with evidence** by the lead agent on the same day on this branch —

  each finding below is accompanied by `file:line` and reproducible read-only commands/measured output; no code changes were made.

  Where this record diverges from items in the original sub-agent report, the measured evidence in this record prevails.

## 一、Gate criteria (sub-agent reported values + lead agent final re-test)

| Gate | Reported value | Final re-run value (lead agent, 2026-10-17) |
|---|---|---|
| `pyright yate/ tests/ tools/` | 0 errors / 0 warnings / 0 informations | 0 / 0 / 0, exit 0 |
| `pytest tests/test_architecture.py -q` | 32 passed | 32 passed, exit 0 |
| `pytest tests/ -q` | all green | 2480 passed, 9 skipped, exit 0 |
| `pytest tests/ -q --cov --cov-fail-under=75` | 91.92% | 91.94%, exit 0 (≥75) |

Per `subagent-workflow.md` §三.2, member-reported numbers must always be independently verified by the lead agent; the **evidence-gathering phase** records the reported values,

and the **remediation closeout** is fully re-run by the lead agent — all four items match the reported values (coverage 91.92% → 91.94%).

Remediation handling belongs to the plan `../documents/full-repo-audit-code-review-fixes-plan.md` (this record is a read-only facts document and, per `doc-conventions.md` §二.1, carries no remediation schedule).

## 二、Confirmed items (verified, not re-reported)

- `yate/keymaps/keys.py` (newly added L0 single-file module): zero upstream dependencies; `keyproto/legacy.py` consumes from it as an

  L0 consumer — the layer-rank split holds (corresponds to audit record S-1 conclusion).

- Measured full-repo upward edges total exactly **2**, both inside `tests/test_architecture.py`

  `UPWARD_EDGES_FROZEN` (`editor_view/statusbar.py` ×2).

## 三、Individual findings

Severity: `[MAJOR]` (rule-spec gaps, structural inconsistencies) / `[MINOR]` (spec/documentation drift) /

`[NIT]` (cleanliness). **No BLOCKER this round.**

### Dimension A: Internal consistency of the rule text itself

- **[MAJOR] C-1 §一 The hard-dependency diagram contradicts the registered R14 exception**

  - `.trae/rules/architecture-boundaries.md:47-48` states "solid arrows are the **permitted** dependency directions,

    **strictly all downward**; any connections **not drawn** in the diagram are forbidden (including reverse arrows and cross-layer jumps)".

  - Measured: this diagram (`:52-94`, 16 solid edges) **does not draw** the edge `editor_view/*` (EV) →

    `services/extensions/*` (EXTF); whereas:

    - `:210-214` (R14) explicitly registers "**L2→L3 registered exception**: `editor_view/statusbar.py`

      takes this facade's public name (`ExtensionLoader`) and the frozen `.bridges` (`UiExtensionBridge`)…

      this is the **only** upward edge in the whole repo after the layer-rank split, frozen by the layer-rank guard in §六";

    - `:373-374` (appended after R4) also records "`keymaps/*` is simultaneously a UI-free surface and, per the file-level split of this package, an

      L0/L1 mixed surface".

  - Guard-side evidence: `tests/test_architecture.py` `UPWARD_EDGES_FROZEN` has exactly 2 entries,

    namely `editor_view/statusbar.py -> yate.services.extensions` and

    `… -> yate.services.extensions.bridges`, with `_LAYER_RANKS` showing

    `editor_view/` = 2, `services/extensions/` = 3 → the edge the diagram omits is precisely the **only legitimate exception**.

  - Impact: the diagram note ("anything not drawn is forbidden") and R14 (which registers an exception) negate each other; when a later L2 component

    views taking an L3 service, the diagram and the rule text give opposite guidance.

- **[MINOR] C-6 §一 The inventory and the layer-rank guard `_LAYER_RANKS` are out of sync**

  - The `_LAYER_RANKS` docstring in `tests/test_architecture.py` states

    "Layer rank of every ``yate/`` module, **mirroring the inventory in

    architecture-boundaries.md section 1**", but:

    - `("__main__.py", 4)` is L4 in the table (measured: this file exists, as an entry-point shim),

      whereas the L4 row at `architecture-boundaries.md:16` lists only

      "`app.py` (YateApp) / `cli.py` (sole entry point)", and does not list `__main__.py`;

    - `yaterc.py` / `yaterc_options.py` are captured as L0 guard surfaces by R4 (`:105`) and `UI_FREE_FILES`,

      and `_LAYER_RANKS` **defaults them to L0** by not listing them (correct),

      but the L0 row at `:31-41` also does not list these two files.

  - Impact: the guard docstring claims to "mirror the §一 inventory", yet the inventory has 3 fewer names than the guard table;

    S-8 (`dist_meta.py`) has already been patched in the same pattern — this item is a similar leftover.

### Dimension B: Consistency between documentation and implementation

- **[MINOR] C-2 §六 R12's UI-free L0 list omits `dist_meta.py`**

  - `.trae/rules/architecture-boundaries.md:391-393` (R12 item) lists UI-free L0 as

    "`keymaps/*` `services/*` `keyproto/*` `editor_sprites/*` `session.py`

    `registries.py` `config.py` `yaterc.py` `yaterc_options.py` `logs.py`",

    **without `dist_meta.py`**.

  - But the same file `:367` (R4) already lists `dist_meta.py`, `:41` (§一 L0 row) was supplemented during the 2026-10-17

    audit, and `tests/test_architecture.py` `UI_FREE_FILES` also contains `dist_meta.py`.

  - Impact: the same guard surface is consistent across R4 / §一 / the guard table, yet the R12 item alone omits it —

    violating the same-list convention of the R4 §六 text "R4 is a UI-coupling constraint, unrelated to layer rank".

- **[MINOR] C-3 `tests/README.md` count convention drift**

  - `tests/README.md:13-17`: "most modules have no same-named test file

    (2026-10-17 measurement: **92 of the 139** `yate/` modules)".

  - Measured (this worktree, 2026-10-17):

```powershell

    .venv\Scripts\python.exe -c "import pathlib; ps=list(pathlib.Path('yate').rglob('*.py')); print(len(ps))"

    ```

Output `140` — `yate/` now has **140** `.py` files (increased from 139 to 140 after this round added `keymaps/keys.py`),

so "139" is stale; the denominator and numerator (`92`) come from two different conventions during the audit period

(the audit record `2026-10-17-repo-structure-layering-audit.md:137` originally reads

"92 of 139 modules"), and currently "92" cannot be reproduced as-is.

  - Impact: as the sole document of the test-organization convention, an unreproducible count in the README cannot be verified by later audits.

### Dimension C: Code cleanliness

- **[MINOR] C-4 emulator S/T clamp upper bound does not match the test-name semantics (clamps to screen height, not region height)**

  - `yate/editor_term/emulator.py:674-680`:

    `_scroll_region_up` / `_scroll_region_down` use `min(count, self.rows)`;

    but `self.rows` is the **screen height**, while the true scroll-region height is

    `self.scroll_bottom - self.scroll_top + 1` (defined at `:122-123`, `:196-197`,

    updated by DECSTBM at `:530`).

  - Test side: `tests/test_terminal_emulator.py` newly added

    `test_scroll_commands_with_huge_count_clamp_to_the_region_height` claims

    it clamps to "region height", but under its construction (`_emu(cols=6, rows=4)` without DECSTBM set)

    the region == full screen, so `rows` and the region height happen to be equal, and **the two upper bounds cannot be distinguished**.

  - Impact: neither the semantics (should be region height) nor the test (claims region height but only covers full screen) is anchored;

    under a narrow region (DECSTBM) it performs `count - region_height` extra no-op shifts (`_scroll_up(1)`

    becomes idempotent no-op once the region is fully empty).

- **[NIT] C-5 `yate/keymaps/keys.py` has extra trailing blank lines at end of file**

  - Measured: the file ends with 3 newlines (i.e. **2 trailing blank lines**), whereas other files in the same package end with a single trailing newline.

```powershell

    .venv\Scripts\python.exe -c "p='yate/keymaps/keys.py'; t=open(p,encoding='utf-8').read(); print(len(t)-len(t.rstrip(chr(10)))-1)"

    ```

Output `2`.

## 四、Disposition summary

| Severity | ID | Topic | Target file |
|---|---|---|---|
| MAJOR | C-1 | Dependency diagram omits the only registered exception (L2→L3) | `.trae/rules/architecture-boundaries.md` |
| MINOR | C-2 | R12's UI-free L0 list omits `dist_meta.py` | same as above |
| MINOR | C-3 | `tests/README.md` module count is stale | `tests/README.md` |
| MINOR | C-4 | emulator S/T clamp should clamp to region height (insufficient test backing) | `yate/editor_term/emulator.py` + its tests |
| NIT | C-5 | `keys.py` trailing blank lines | `yate/keymaps/keys.py` |
| MINOR | C-6 | §一 inventory has 3 fewer names than `_LAYER_RANKS` | `.trae/rules/architecture-boundaries.md` |

## 五、Reproduction notes (read-only)

```powershell

git -C ../yate-full-repo-audit --no-pager diff master...HEAD --stat   # 26 文件 / +2385-202

.venv\Scripts\python.exe -c "import ast,pathlib"                       # 逐条见 §三 附带命令

```

No automated probes were committed; the snippets above can all be executed directly inside `../yate-full-repo-audit`

(misc-rules §二: one-off probes are not committed).
