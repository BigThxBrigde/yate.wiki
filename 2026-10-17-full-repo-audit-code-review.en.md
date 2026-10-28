# 2026-10-17 Pre-merge code review for branch `enh/full-repo-audit`

- Branch: `enh/full-repo-audit` (worktree `../yate-full-repo-audit`)

- Scope: all changes in `git diff master...HEAD` (26 files, +2385/-202) — produced by two rounds of auditing

  layering/structure governance and its plan documents

- Nature: **read-only factual document** — records only findings and verification conclusions, with no fix schedule and no code changes

  (doc-conventions §二.1)

- Cross-references: two rounds of audit records on the same branch

  [`2026-10-17-repo-structure-layering-audit.md`](2026-10-17-repo-structure-layering-audit.md)、

  [`2026-10-16-full-repo-audit.md`](2026-10-16-full-repo-audit.md)；

  fix plan [`../documents/full-repo-audit-code-review-fixes-plan.md`](../documents/full-repo-audit-code-review-fixes-plan.md)

- **Provenance statement**: this round of review was performed by the `code-review-expert` sub-agent (2026-10-17), whose report was **not persisted to disk**

  (no corresponding record exists in `.trae/reviews/`); this record was **reconstructed with evidence** by the main agent on the same branch on the same day —

  each finding below is annotated with `file:line` and reproducible read-only commands/measured output, with no code changes made.

  Where there is any discrepancy with the original sub-agent report entries, this record's measured evidence shall prevail.

## I. Gating criteria (sub-agent reported values + main agent's final re-test)

| Gate | Reported value | Final re-run value (main agent, 2026-10-17) |

|---|---|---|

| `pyright yate/ tests/ tools/` | 0 errors / 0 warnings / 0 informations | 0 / 0 / 0, exit 0 |

| `pytest tests/test_architecture.py -q` | 32 passed | 32 passed, exit 0 |

| `pytest tests/ -q` | all green | 2480 passed, 9 skipped, exit 0 |

| `pytest tests/ -q --cov --cov-fail-under=75` | 91.92% | 91.94%, exit 0 (≥75) |

Per `subagent-workflow.md` §三.2, figures reported by members must always be independently verified by the main agent; the **evidence-gathering phase** records the reported values,

and the **fix-closing phase** is fully re-run by the main agent — all four items match the reported values (coverage 91.92% → 91.94%).

Fix handling belongs in the plan `../documents/full-repo-audit-code-review-fixes-plan.md` (this record is a read-only factual

document and, per `doc-conventions.md` §二.1, does not include a fix schedule).

## II. Confirmed items (verified, not re-reported)

- `yate/keymaps/keys.py` (newly added L0 single file): zero upstream dependencies; `keyproto/legacy.py` as an

  L0 consumer takes from it — the layer-rank split holds (corresponds to audit record S-1 conclusion).

- Full-repo upward edge measurement yields exactly **2** edges, both inside `tests/test_architecture.py`

  `UPWARD_EDGES_FROZEN` (`editor_view/statusbar.py` ×2).

## III. Itemized findings

Severity: `[MAJOR]` (rule-spec gaps, structural inconsistency) / `[MINOR]` (spec/doc drift) /

`[NIT]` (cleanliness). **No BLOCKER this round.**

### Dimension A: Consistency of the rule text itself

- **[MAJOR] C-1 §一 The hard dependency diagram contradicts the R14 registered exception**

  - `.trae/rules/architecture-boundaries.md:47-48` states "solid arrows are the **allowed** dependency directions,

    **strictly all downward**; any connection **not drawn** in the diagram is prohibited (including reverse arrows and cross-layer jumps)**."

  - Measured: this diagram (`:52-94`, 16 solid edges) does **not draw** the edge `editor_view/*` (EV) →

    `services/extensions/*` (EXTF); whereas:

    - `:210-214` (R14) explicitly registers "**L2→L3 registered exception**: `editor_view/statusbar.py`

      takes this facade's public name (`ExtensionLoader`) and the frozen `.bridges` (`UiExtensionBridge`)…

      this is the **only** upward edge in the whole repo after the layer-rank split, frozen by the layer-rank guard in §六";

    - `:373-374` (after R4) also records "`keymaps/*` is simultaneously the UI-free surface and the L0/L1 mixed surface split per-file in this package".

  - Guard-side evidence: `tests/test_architecture.py` `UPWARD_EDGES_FROZEN` has exactly 2 edges,

    namely `editor_view/statusbar.py -> yate.services.extensions` and

    `… -> yate.services.extensions.bridges`, and `_LAYER_RANKS` has

    `editor_view/` = 2, `services/extensions/` = 3 → what the diagram omits is precisely **the only legal exception**.

  - Impact: the diagram note ("anything not drawn is prohibited") and R14 (which registers an exception) negate each other; when a later L2 component

    view consumes an L3 service, the diagram and the text give opposite guidance.

- **[MINOR] C-6 §一 The inventory and the layer-rank guard `_LAYER_RANKS` are out of sync**

  - The `_LAYER_RANKS` docstring in `tests/test_architecture.py` states

    "Layer rank of every ``yate/`` module, **mirroring the inventory in

    architecture-boundaries.md section 1**", but:

    - `("__main__.py", 4)` is L4 in the table (measured: the file exists, as an entry shim),

      whereas the L4 row in `architecture-boundaries.md:16` lists only

      "`app.py` (YateApp) / `cli.py` (the sole entry point)", omitting `__main__.py`;

    - `yaterc.py` / `yaterc_options.py` are admitted by R4 (`:105`) and `UI_FREE_FILES`

      as L0 guard surfaces; `_LAYER_RANKS` **defaults to L0** by not listing them (correct),

      but the L0 row at `:31-41` likewise does not list these two files.

  - Impact: the guard doc claims to "mirror the §一 inventory", yet the inventory has 3 fewer names than the guard table;

    S-8 (`dist_meta.py`) has been backfilled in the same pattern — this item is a residual of the same kind.

### Dimension B: Doc-vs-implementation consistency

- **[MINOR] C-2 §六 R12's UI-free L0 list omits `dist_meta.py`**

  - `.trae/rules/architecture-boundaries.md:391-393` (R12 entry) lists the UI-free L0 as

    "`keymaps/*` `services/*` `keyproto/*` `editor_sprites/*` `session.py`

    `registries.py` `config.py` `yaterc.py` `yaterc_options.py` `logs.py`",

    **without `dist_meta.py`**.

  - But the same file `:367` (R4) already lists `dist_meta.py`, `:41` (§一 L0 row) was backfilled in the 2026-10-17

    audit, and `tests/test_architecture.py` `UI_FREE_FILES` also contains `dist_meta.py`.

  - Impact: the same guard surface is consistent across R4 / §一 / the guard table, but the R12 entry alone omits it —

    violating the same-list spec of the R4 §六 text "R4 is a UI-coupling constraint, unrelated to layer rank".

- **[MINOR] C-3 `tests/README.md` count spec drift**

  - `tests/README.md:13-17`: "most modules have no same-named test file

    (2026-10-17 measurement: **92 of the 139** `yate/` modules)".

  - Measured (this worktree, 2026-10-17):

```powershell

    .venv\Scripts\python.exe -c "import pathlib; ps=list(pathlib.Path('yate').rglob('*.py')); print(len(ps))"

    ```

    

Outputs `140` — `yate/` now has **140** `.py` files (after the newly added `keymaps/keys.py` this round,

up from 139 to 140), so "139" is stale; the denominator and numerator (`92`) come from two different

specs during the audit period (audit record `2026-10-17-repo-structure-layering-audit.md:137` reads

"92 of the 139 modules"), and "92" cannot be reproduced as-is now.

  - Impact: as the sole test-organization convention document, the README's counts being unreproducible means they cannot be checked by later audits.



### Dimension C: Code cleanliness



- **[MINOR] C-4 emulator S/T clamp upper bound mismatches test naming semantics (clamps to screen height, not region height)**

  - `yate/editor_term/emulator.py:674-680`:

    `_scroll_region_up` / `_scroll_region_down` use `min(count, self.rows)`;

    but `self.rows` is the **screen height**, while the true height of the scroll region is

    `self.scroll_bottom - self.scroll_top + 1` (defined at `:122-123`, `:196-197`,

    updated by DECSTBM at `:530`).

  - Test side: `tests/test_terminal_emulator.py` newly adds

    `test_scroll_commands_with_huge_count_clamp_to_the_region_height` claiming

    it clamps to "region height", but under its construction (`_emu(cols=6, rows=4)` with no DECSTBM set)

    the region == full screen, so `rows` and region height happen to be equal, and **the two upper bounds cannot be distinguished**.

  - Impact: neither the semantics (should be region height) nor the test (claims region height but actually only covers full screen) is anchored;

    under a narrow region (DECSTBM) it does `count - region_height` extra no-op shifts (`_scroll_up(1)`

    becomes idempotent no-op once the region is all empty).



- **[NIT] C-5 `yate/keymaps/keys.py` has extra trailing blank lines at end of file**

  - Measured: the file ends with 3 newlines (i.e., **2 trailing blank lines**), whereas other files in the same package have a single trailing newline.



    ```powershell

    .venv\Scripts\python.exe -c "p='yate/keymaps/keys.py'; t=open(p,encoding='utf-8').read(); print(len(t)-len(t.rstrip(chr(10)))-1)"

    ```



    Outputs `2`.



## IV. Disposition summary



| Level | ID | Topic | Target file |

|---|---|---|---|

| MAJOR | C-1 | Dependency diagram omits the only registered exception (L2→L3) | `.trae/rules/architecture-boundaries.md` |

| MINOR | C-2 | R12's UI-free L0 list omits `dist_meta.py` | same as above |

| MINOR | C-3 | `tests/README.md` module count stale | `tests/README.md` |

| MINOR | C-4 | emulator S/T clamp should clamp to region height (insufficient test endorsement) | `yate/editor_term/emulator.py` + its tests |

| NIT | C-5 | `keys.py` trailing blank lines | `yate/keymaps/keys.py` |

| MINOR | C-6 | §一 inventory has 3 fewer names than `_LAYER_RANKS` | `.trae/rules/architecture-boundaries.md` |



## V. Reproduction notes (read-only)



```powershell

git -C ../yate-full-repo-audit --no-pager diff master...HEAD --stat   # 26 files / +2385-202

.venv\Scripts\python.exe -c "import ast,pathlib"                       # per-item commands in §三

```

No automated probes were committed; the snippets above can all be executed directly inside `../yate-full-repo-audit`

(misc-rules §二: one-off probes are not committed).
