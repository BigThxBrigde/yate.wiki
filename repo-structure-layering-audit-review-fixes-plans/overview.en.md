# repo-structure-layering-audit-review-fixes —— Sub-plan Overview

- Main plan: [`../repo-structure-layering-audit-review-fixes-plan.md`](../repo-structure-layering-audit-review-fixes-plan.md) (v3: clean split)

- Source: [`../../reviews/2026-10-17-repo-structure-layering-audit.md`](../../reviews/2026-10-17-repo-structure-layering-audit.md)

- Branch / worktree: `enh/full-repo-audit` / `../yate-full-repo-audit`

- Date: 2026-10-17

- Single source of truth: this overview + each sub-plan + main plan + [`../../rules/`](../../rules/) all 8 rule documents.

  Sub-agents must execute **using their respective sub-plan as the single source of truth**, and must not add or remove anything based on common sense.

## I. Goals (v3: clean layer-rank split, without violating rules)

| ID | Fix Item | Sub-plan |

|---|---|---|

| Fix-F | S-1 code split: sink notation into `yate/keymaps/keys.py` (L0), converge `base.py` to L1, repoint `keyproto/legacy.py` | **plan-f** |

| Fix-A | S-1 layer-rank registration (new split) + S-8 `dist_meta.py` + S-7 `theme.py` exception + S-4 `yxp.py` attribution | plan-a |

| Fix-B | S-2 register L2→L3 extension facade exception (the **only** upward edge after the split) | plan-a |

| Fix-C4 | S-8 `dist_meta.py` into UI-free guard surface | plan-b |

| Fix-D | Layer-rank upward-edge guard (2-entry whitelist) | plan-b |

| Fix-C1 | S-6 `tests/README.md` stale paths and coverage-table scope | plan-c |

| Fix-C3 | S-4 portal docstring (code side) | plan-d |

| Fix-D2 | S-11 wheel resource forensics (**completed**) | plan-e |

**Out of scope** (separate effort): S-3 `editor_view/` sub-domaining, S-5 `tools/pack` rename, S-9 `editor.py` split,

S-10 `tests/` directory-ization, 6-package import-cycle refactoring.

## II. Sub-plan Index and Waves

| Wave | Sub-plan | Exclusive File List | Executor |

|---|---|---|---|

| wave-1 | [plan-f keys-split](repo-structure-layering-audit-review-fixes-keys-split-plan-f.md) | `yate/keymaps/keys.py`(new), `yate/keymaps/base.py`, `yate/keyproto/legacy.py` | plan-executor #1 |

| wave-1 | [plan-a rules](repo-structure-layering-audit-review-fixes-rules-plan-a.md) | `.trae/rules/architecture-boundaries.md` | plan-executor #2 |

| wave-2 | [plan-b guard](repo-structure-layering-audit-review-fixes-guard-plan-b.md) | `tests/test_architecture.py` | plan-executor #3 |

| wave-2 | [plan-c tests-readme](repo-structure-layering-audit-review-fixes-tests-readme-plan-c.md) | `tests/README.md` | plan-executor #4 |

| wave-2 | [plan-d services-init](repo-structure-layering-audit-review-fixes-services-init-plan-d.md) | `yate/services/__init__.py` | plan-executor #5 |

| wave-3 | [plan-e wheel-probe](repo-structure-layering-audit-review-fixes-wheel-probe-plan-e.md) | none (completed; conclusions in main plan §7.3) | main agent |

**Hard wave dependency**: plan-b **must come after plan-f** — before the split, `yate/keyproto/legacy.py → yate.keymaps.base`

is still an upward edge and the guard will go red. The rest of the files do not overlap.

## III. Cross-Sub-plan Consistency Contract (Hard)

1. **Layer-rank split (finalized after plan-f lands)**:

   | Path | Layer Rank |

   |---|---|

   | `yate/keymaps/keys.py` | **L0** (key notation: `SPECIAL_KEYS` / `KEY_ALIASES` / `parse_key` / `key_name`) |

   | rest of `yate/keymaps/` (`base.py` / `vim.py` / `vsc.py` / `registry.py` / `__init__.py`) | **L1** |

2. **Guard whitelist** (the content plan-b writes to disk must match plan-a's registration statements verbatim):

   ```

   editor_view/statusbar.py -> yate.services.extensions

   editor_view/statusbar.py -> yate.services.extensions.bridges

   ```

   Measured scope: after the split, `keyproto/legacy.py → keys.py` and `keymaps/base.py → yate.session` are same-layer,

   so the repo-wide upward edges are **exactly the 2 above** (both verified by plan-b's test cases).

3. **Rule test count**: after plan-b lands, `pytest tests/test_architecture.py -q` must be **32 passed**;

   plan-a's §6 count and comparison table backfilled to 32. Discrepancy between the two = blocker.

4. **`extensions/`** (bundled plugin examples) is **skipped** in the layer-rank guard; its facade discipline is covered by the R14 guard

   (`test_extension_machinery_hides_behind_facade`).

## IV. Unified Acceptance (wave-3, run by main agent in person)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/ -q --cov --cov-fail-under=75

```

This batch includes product code and test changes, so the pure-documentation exemption of [`misc-rules.md`](../../rules/misc-rules.md) §3 **does not apply**.

## V. Risks and Rollback

| Risk | Mitigation / Rollback |

|---|---|

| Notation symbol reference points missed in edits | `base.py` keeps notation re-exports → zero changes to existing references; only `legacy.py` single-line repoint; full pytest as safety net |

| `keys.py` accidentally pulls in upper-layer dependencies | Only move the notation block (`re` is the only import); layer-rank guard + pyright |

| Rules cross-referencing inconsistent (§1 L0/L1, §2 table, §3.5③, §6 count) | plan-a anchor-by-anchor acceptance + hit-count assertion |

| Guard whitelist inconsistent with rule registration | §3.2 verbatim contract + main agent closure comparison |

| Sub-agent zero output / plan change | Ping in same round; on death or plan change, main agent takes over and labels truthfully |

| Rollback | Single commit per step, `git revert <sha>` |

## VI. Backfill Locations

- Main plan §7.4 (pre/post-gate numbers, measured count of upward edges), §7.5 (step-commit mapping, negative drill output, deviation log);

- Audit record §4 disposition column (S-1/S-2/S-6/S-7/S-8 → fixed; S-4 → rule + doc side fixed, code-structure side registered;

  S-11 → closed).
