# Plan SP1 — config decoupling + cli injection + test fixes


> Status: ✅ **Completed (implemented and backfilled on 2026-09-26; status header retroactively noted on 2026-10-01)** · Prerequisite: [Plan SP0](theme-layer-refactor-baseline-plan-a.md) ✅ · Follow-up: [Plan SP2](theme-layer-refactor-guard-docs-plan-c.md)

> Effort: M · Steps: S1.1 → … → S1.9 (serial)

> Sole source of truth for interface design and behavioral contract: [README §3](overview.md#3-接口设计方案-a-落地形态).

> Hard constraint: existing error message assertions must remain verbatim (zero behavioral drift); `tests/test_architecture.py` belongs to the SP2 scope and is not touched by this Plan.



---


## 1. Step table


| Step | Action | Input | Output | Acceptance |
|---|---|---|---|---|
| S1.1 | config.py import group: add `from collections.abc import Callable` in alphabetical order within the stdlib group; add module-level `type ThemeRegistrar` / `type ThemeDirLoader` (`Any` with a rationale comment) | README §3.1 | both aliases in place | `pyright yate/config.py` → 0 |
| S1.2 | `load_config` signature gains keyword-only `register_theme` / `load_theme_paths` (`… \| None = None`) | S1.1 | new signature compiles | pyright single-file 0 |
| S1.3 | Implementation changes: ① delete the lazy import comment and statement at :173-175; ② the namespace injects this key only when `register_theme is not None` (missing default name → NameError, falls through to existing per-file fault tolerance); ③ the :204 load changes to calling the callback only when non-None, **in place** (still before `_extract_options`); ④ `load_config` docstring documents the two-mode semantics of README §3.2; ⑤ change the module docstring "one injected helper" to a callback-injection wording | S1.2 | config.py has zero references to `editor_view` | `Select-String -Pattern "editor_view" yate\config.py` zero matches; pyright 0 |
| S1.4 | cli.py:264 call site passes `register_theme=theme_mod.register_theme, load_theme_paths=theme_mod.load_theme_paths` (README §3.3) | S1.3 | production path equivalent change | pyright 0; smoke theme scenario (reverified in SP3) |
| S1.5 | Call-site audit: grep the whole repo for `load_config\(`, and per §4 audit table determine point-by-point whether the rc body calls `register_theme` / declares `theme_dirs` | §4 audit table | point-by-point ✅ / fix / N/A list (write in "Execution Record") | 1 production site (cli.py:264) + 3 test files all judged, no unchecked items |
| S1.6 | test_config.py fixes: `_load` helper (:19-21) gains keyword pass-through; theme section (:634-810) passes real callbacks per S1.5 judgment | S1.5 | fix diff | `pytest tests/test_config.py -q` all green |
| S1.7 | test_app_textual.py:1026 / test_diagnostics.py:32/34/256 fix per S1.5 judgment (likely N/A: empty rc / extension rc) | S1.5 | fix diff or N/A record | `pytest tests/test_app_textual.py tests/test_diagnostics.py -q` all green |
| S1.8 | **Add 2 guard test cases** (names and assertions see §2, must not be omitted) | README §3.2 contract | 2 new cases | new cases green; error messages asserted verbatim |
| S1.9 | SP1 dedicated gate: pyright whole repo + pytest full | S1.6–S1.8 | write numbers in "Execution Record" | 0 diagnostics + exit 0; existing error message assertions unchanged verbatim (zero behavioral drift) |


## 2. New test checklist (must-not-omit items)


**Add 2 test cases** (placed in tests/test_config.py, named per `test_<behavior>_<condition>_<expected>`):


| Case | Scenario | Core assertion |
|---|---|---|
| `test_load_config_without_theme_hooks_records_register_theme_error` | Two rcs: rc1 calls `register_theme(...)`, rc2 sets `tab_width = 2`; `cfg.load_config([rc1, rc2])` called without hooks | `config.errors` contains exactly one NameError record for `register_theme`; `config.tab_width == 2` (subsequent rc not aborted); `config.theme` stays default `mocha` |
| `test_load_config_without_theme_hooks_keeps_theme_dirs_unloaded` | rc declares `theme_dirs` pointing to a directory containing valid theme `*.py` files; no hooks passed | `config.theme_dirs` extracted as non-empty as usual; `theme.THEMES` has no new theme (not loaded); `config.errors` has no theme-loading error |


## 3. Artifact commit (separate from SP2)


- After this Plan is complete, **do not commit yet**; keep it separate from SP2's guards/docs as two commits (see [Plan SP3](theme-layer-refactor-gate-commit-plan-d.md) S3.3):

  This Plan's artifacts form an independent commit `refactor(config): decouple yaterc loader from editor_view.theme`

  (config.py + cli.py + tests fixes and new cases).


## 4. Existing call-site audit fix table (S1.5 point-by-point)


| Location | Judgment key | Expected handling |
|---|---|---|
| tests/test_config.py `_load` (:19-21) | helper signature | add keyword pass-through (`register_theme` / `load_theme_paths` optional params) |
| tests/test_config.py :634-810 theme section | rc body calls `register_theme` (:641, :801) or declares `theme_dirs` (:664/:684/:697/:710/:718/:728/:735/:746 etc.) | cases whose assertions depend on registration/loading results pass real callbacks (test module already has `from yate.editor_view import theme as themes`); cases that only assert `config.theme_dirs` extraction results may omit it (extraction does not depend on hooks) |
| tests/test_cli.py :254-312 | whether it reaches `load_config` via the real cli startup path | if it involves theme registration/loading, pass callbacks or monkeypatch; if not reached, record N/A |
| tests/test_app_textual.py :1026 | rc body content | if it involves themes, add callback; otherwise N/A |
| tests/test_diagnostics.py :32/:34/:256 | rc body content | likely N/A (empty rc / extension rc), verify to confirm |


---


## Execution Record (backfilled 2026-09-26)


- S1.1–S1.4: config.py — `Callable` added to stdlib import group (:43), `ThemeRegistrar` /
  `ThemeDirLoader` aliases (:167-175), new signature (:178-183), lazy import removed, namespace
  conditionally injected (:207-208), load changed to call callback only when non-None (:230-231), module header and `load_config`
  docstring all updated (zero offset from planned anchors); cli.py call site :266-270 injected. Acceptance:
  `Select-String editor_view` matched only 3 comment/docstring texts, no import; pyright single-file 0.

- S1.5 audit conclusion: whole-repo grep for `load_config\(` hit 38 sites — 1 production (cli.py:266, already injected);
  doc references 2 sites (logs.py:486, cli.py:178, N/A); test_config.py 21 sites (`_load` helper +
  20 direct calls); test_diagnostics.py 3 sites, test_app_textual.py 1 site. Point-by-point judgment:

  | Location | Judgment |
  |---|---|
  | test_config.py `_load` (:19) | fix: add keyword pass-through |
  | test_config.py theme section 8 sites (:678/:700/:716/:734/:745/:759/:806/:845, rc body calls register_theme or declares theme_dirs and asserts loading/registration results) | fix: pass real callbacks `themes.register_theme` / `themes.load_theme_paths` |
  | test_config.py remaining 12 sites (options/error paths/yaterc.example, rc body does not involve themes; example's theme_dirs/register_theme are all comments) | N/A, as-is |
  | test_cli.py :254-312 | N/A: does not reach load_config (no call found via grep) |
  | test_app_textual.py :1026 | N/A: rc body only extensions |
  | test_diagnostics.py :32/:34/:256 | N/A: rc body tab_width/empty |
- S1.6 / S1.7: fix diff = `_load` helper + 8 call sites (see table above); the other two files unchanged.

- S1.8: 2 new cases added (:858-888), tested:
  `test_load_config_without_theme_hooks_records_register_theme_error` /
  `test_load_config_without_theme_hooks_keeps_theme_dirs_unloaded` both passed.

- S1.9 dedicated gate: pyright whole repo **0 errors, 0 warnings, 0 informations**;
  `pytest tests/test_config.py -o addopts= -q` → **73 passed** (1.23s);
  `pytest tests/ -o addopts= -q` → **1218 passed / 7 skipped / exit 0** (192.50s).
  Existing error message assertions unchanged verbatim (`_extract_theme_dirs` validation preserved as-is at the config layer).

- Deviation from plan and reason: the test_cli.py :254-312 line planned in S1.5 was confirmed by grep to not call `load_config`,
  judged N/A (the plan estimated based on file name without point-by-point verification).
