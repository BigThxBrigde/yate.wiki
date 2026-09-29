# Plan SP1 — config decoupling + cli injection + test fixes

> Status: ⏳ **Pending implementation** · Predecessor: [Plan SP0](theme-layer-refactor-baseline-plan-a.md) ✅ · Successor: [Plan SP2](theme-layer-refactor-guard-docs-plan-c.md)
> Effort: M · Steps: S1.1 → … → S1.9 (serial)
> Sole source of truth for interface design and behavior contracts: [README §3](overview.md#3-接口设计方案-a-落地形态).
> Hard constraints: existing error-message assertions must not change a single character (zero behavior drift); `tests/test_architecture.py` belongs to the SP2 domain and is untouched by this Plan.

---

## 1. Step table

| Step | Action | Input | Output | Acceptance |
|---|---|---|---|---|
| S1.1 | In config.py's import group, add `from collections.abc import Callable` to the stdlib group in alphabetical order; add `type ThemeRegistrar` / `type ThemeDirLoader` at module level (`Any` with a justification comment) | README §3.1 | Both aliases in place | `pyright yate/config.py` → 0 |
| S1.2 | Add keyword-only `register_theme` / `load_theme_paths` to the `load_config` signature (`… \| None = None`) | S1.1 | New signature compiles | pyright single file 0 |
| S1.3 | Implementation refactor: ① delete the lazy import comment and statement at :173-175; ② inject the namespace key only when `register_theme is not None` (missing default name → NameError, handled by the existing per-file tolerance); ③ change loading at :204 to only invoke the callback when it is not None, **kept in place** (still before `_extract_options`); ④ document in the `load_config` docstring the two-mode semantics of README §3.2; ⑤ reword the module docstring's "one injected helper" to the callback-injection phrasing | S1.2 | config.py has zero references to `editor_view` | `Select-String -Pattern "editor_view" yate\config.py` zero hits; pyright 0 |
| S1.4 | At the call site in cli.py:264, pass `register_theme=theme_mod.register_theme, load_theme_paths=theme_mod.load_theme_paths` (README §3.3) | S1.3 | Production path equivalently refactored | pyright 0; smoke-test the theme scenario (re-verified in SP3) |
| S1.5 | Call-site audit: grep the whole repo for `load_config\(`, and for each point consult the §4 audit table to decide "does the rc body call `register_theme` / declare `theme_dirs`" | §4 audit table | Per-point ✅ / fix / N/A list (recorded in "Execution log") | 1 production call site (cli.py:264) + all 3 test files adjudicated, no unchecked items |
| S1.6 | test_config.py fixes: the `_load` helper (:19-21) gains keyword pass-through; the theme section (:634-810) passes real callbacks per the S1.5 adjudication | S1.5 | Fix diff | `pytest tests/test_config.py -q` all green |
| S1.7 | test_app_textual.py:1026 / test_diagnostics.py:32/34/256 fixed per the S1.5 adjudication (most likely N/A: empty rc / extensions-only rc) | S1.5 | Fix diff or N/A record | `pytest tests/test_app_textual.py tests/test_diagnostics.py -q` all green |
| S1.8 | **Add 2 new guard test cases** (names and assertions in §2; must not be omitted) | README §3.2 contract | 2 new cases | New cases green; error messages asserted verbatim |
| S1.9 | SP1-specific gate: repo-wide pyright + full pytest | S1.6–S1.8 | Numbers recorded in "Execution log" | 0 diagnostics + exit 0; existing error-message assertions untouched verbatim (zero behavior drift) |

## 2. New test list (must-not-omit items)

**2 new cases** (in tests/test_config.py, named per `test_<behavior>_<condition>_<expected>`):

| Case | Scenario | Assertion core |
|---|---|---|
| `test_load_config_without_theme_hooks_records_register_theme_error` | Two rc files: rc1 calls `register_theme(...)`, rc2 sets `tab_width = 2`; `cfg.load_config([rc1, rc2])` without hooks | `config.errors` contains exactly one NameError record for `register_theme`; `config.tab_width == 2` (subsequent rc not aborted); `config.theme` stays at the default `mocha` |
| `test_load_config_without_theme_hooks_keeps_theme_dirs_unloaded` | rc declares `theme_dirs` pointing to a directory containing a valid theme `*.py`; no hooks passed | `config.theme_dirs` extracted as usual and non-empty; `theme.THEMES` has no new theme (not loaded); `config.errors` has no theme-loading errors |

## 3. Commit of deliverables (separate commits from SP2)

- After this Plan completes, **do not commit yet**; split into two commits together with SP2's guards/docs (see [Plan SP3](theme-layer-refactor-gate-commit-plan-d.md) S3.3):
  this Plan's deliverables form their own commit `refactor(config): decouple yaterc loader from editor_view.theme`
  (config.py + cli.py + test fixes and new cases).

## 4. Existing call-site audit/fix table (S1.5 per-point adjudication)

| Location | Adjudication points | Expected handling |
|---|---|---|
| tests/test_config.py `_load` (:19-21) | Helper signature | Add keyword pass-through (optional `register_theme` / `load_theme_paths` parameters) |
| tests/test_config.py theme section :634-810 | rc body calls `register_theme` (:641, :801) or declares `theme_dirs` (:664/:684/:697/:710/:718/:728/:735/:746, etc.) | Cases whose assertions depend on registration/loading results pass real callbacks (the test module already has `from yate.editor_view import theme as themes`); cases that only assert the extracted `config.theme_dirs` result may omit them (extraction does not depend on hooks) |
| tests/test_cli.py :254-312 | Whether the real cli startup path reaches `load_config` | Pass callbacks or monkeypatch if theme registration/loading is involved; mark N/A if not reached |
| tests/test_app_textual.py :1026 | rc body content | Add callbacks if themes are involved, otherwise N/A |
| tests/test_diagnostics.py :32/:34/:256 | rc body content | Most likely N/A (empty rc / extensions-only rc), re-verify to confirm |

---

## Execution log (backfilled 2026-09-26)

- S1.1–S1.4: config.py — `Callable` added to the stdlib import group (:43), `ThemeRegistrar` /
  `ThemeDirLoader` aliases (:167-175), new signature (:178-183), lazy import removed, namespace
  conditional injection (:207-208), loading changed to invoke only a non-None callback (:230-231), module header and `load_config`
  docstring both updated (zero drift from plan anchors); cli.py call site :266-270 injected. Acceptance:
  `Select-String editor_view` hits only 3 comment/docstring texts, no imports; pyright single file 0.
- S1.5 audit conclusion: 38 repo-wide hits for `load_config\(` — 1 production (cli.py:266, injected);
  2 doc references (logs.py:486, cli.py:178, N/A); test_config.py 21 hits (`_load` helper +
  20 direct calls); test_diagnostics.py 3 hits, test_app_textual.py 1 hit. Per-point adjudication:
  | Location | Adjudication |
  |---|---|
  | test_config.py `_load` (:19) | Fix: add keyword pass-through |
  | test_config.py theme section, 8 hits (:678/:700/:716/:734/:745/:759/:806/:845, rc body calls register_theme or declares theme_dirs and asserts loading/registration results) | Fix: pass real callbacks `themes.register_theme` / `themes.load_theme_paths` |
  | test_config.py remaining 12 hits (options/error paths/yaterc.example, rc body theme-free; example's theme_dirs/register_theme all in comments) | N/A, unchanged |
  | test_cli.py :254-312 | N/A: does not reach load_config (no calls found by grep) |
  | test_app_textual.py :1026 | N/A: rc body extensions only |
  | test_diagnostics.py :32/:34/:256 | N/A: rc body tab_width/empty |
- S1.6 / S1.7: fix diff = `_load` helper + 8 call sites (see table above); the other two files unchanged.
- S1.8: 2 new cases added (:858-888), actually run:
  `test_load_config_without_theme_hooks_records_register_theme_error` /
  `test_load_config_without_theme_hooks_keeps_theme_dirs_unloaded` both passed.
- S1.9 dedicated gate: repo-wide pyright **0 errors, 0 warnings, 0 informations**;
  `pytest tests/test_config.py -o addopts= -q` → **73 passed** (1.23s);
  `pytest tests/ -o addopts= -q` → **1218 passed / 7 skipped / exit 0** (192.50s).
  Existing error-message assertions untouched verbatim (`_extract_theme_dirs` validation preserved as-is at the config layer).
- Deviations from plan and reasons: the planned test_cli.py :254-312 row for S1.5 was confirmed by grep to
  not call `load_config`; adjudicated N/A (estimated by filename at planning time, not verified point by point).
