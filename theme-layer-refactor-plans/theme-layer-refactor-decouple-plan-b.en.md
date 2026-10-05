# Plan SP1 — config decoupling + cli injection + test patching


> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: documentation self-description matches code artifacts.

> Effort: M · Steps: S1.1 → … → S1.9 (serial)

> Sole source for interface design and behavior contract: [README §3](overview.md#3-接口设计方案-a-落地形态).

> Hard constraint: existing error message assertions unchanged verbatim (zero behavior drift); `tests/test_architecture.py` belongs to the SP2 domain and is not touched by this Plan.



---


## 1. Step table


| Step | Action | Input | Output | Acceptance |

|---|---|---|---|---|

| S1.1 | In config.py's stdlib import group add `from collections.abc import Callable` in alphabetical order; add module-level `type ThemeRegistrar` / `type ThemeDirLoader` (with `Any` and a rationale comment) | README §3.1 | Two aliases in place | `pyright yate/config.py` → 0 |

| S1.2 | Add keyword-only `register_theme` / `load_theme_paths` to the `load_config` signature (`… \| None = None`) | S1.1 | New signature compiles | pyright single-file 0 |

| S1.3 | Implementation changes: ① Remove lazy import comments and statements at :173-175; ② Inject the key into namespace only when `register_theme is not None` (missing default name → NameError, falls through to existing per-file fault tolerance); ③ At :204, change loading so the callback is invoked only when non-None, **in place** (still before `_extract_options`); ④ Write the README §3.2 two-mode semantics into the `load_config` docstring; ⑤ Change the module docstring "one injected helper" to a callback-injection description | S1.2 | config.py has zero references to `editor_view` | `Select-String -Pattern "editor_view" yate\config.py` zero hits; pyright 0 |

| S1.4 | At the call site cli.py:264 pass `register_theme=theme_mod.register_theme, load_theme_paths=theme_mod.load_theme_paths` (README §3.3) | S1.3 | Production path equivalent refactor | pyright 0; smoke theme scenario (re-verified in SP3) |

| S1.5 | Call-site audit: grep the whole repo for `load_config\(`, and judge each point against the §4 audit table — "does the rc body call `register_theme` / declare `theme_dirs`" | §4 audit table | Per-point ✅ / patch / N/A list (write to "Execution Record") | 1 production site (cli.py:264) + 3 test files all judged, no unverified items |

| S1.6 | test_config.py patch: add keyword pass-through to the `_load` helper (:19-21); pass real callbacks in the theme section (:634-810) per the S1.5 judgment | S1.5 | Patch diff | `pytest tests/test_config.py -q` all green |

| S1.7 | Patch test_app_textual.py:1026 / test_diagnostics.py:32/34/256 per the S1.5 judgment (most likely N/A: empty rc / extension rc) | S1.5 | Patch diff or N/A record | `pytest tests/test_app_textual.py tests/test_diagnostics.py -q` all green |

| S1.8 | **Add 2 guard cases** (names and assertions in §2, must not be omitted) | README §3.2 contract | 2 new cases | New cases green; error messages asserted verbatim |

| S1.9 | SP1 special gate: pyright whole repo + pytest full run | S1.6–S1.8 | Write numbers in "Execution Record" | 0 diagnostics + exit 0; existing error message assertions unchanged verbatim (zero behavior drift) |



## 2. New test checklist (must-not-omit items)


**Add 2 cases** (in tests/test_config.py, named per `test_<behavior>_<condition>_<expected>`):



| Case | Scenario | Core assertion |

|---|---|---|

| `test_load_config_without_theme_hooks_records_register_theme_error` | Two rcs: rc1 calls `register_theme(...)`, rc2 sets `tab_width = 2`; `cfg.load_config([rc1, rc2])` is called without hooks | `config.errors` contains exactly one NameError record for `register_theme`; `config.tab_width == 2` (subsequent rc not aborted); `config.theme` keeps default `mocha` |

| `test_load_config_without_theme_hooks_keeps_theme_dirs_unloaded` | rc declares `theme_dirs` pointing to a directory containing valid theme `*.py` files; no hooks passed | `config.theme_dirs` is extracted as non-empty as usual; `theme.THEMES` has no new theme (not loaded); `config.errors` has no theme-loading error |



## 3. Artifact commit (separate from SP2)



- After this Plan completes, **do not commit yet**; keep it separate from SP2's guards/docs as two commits (see [Plan SP3](theme-layer-refactor-gate-commit-plan-d.md) S3.3):

   This Plan's artifacts form an independent commit `refactor(config): decouple yaterc loader from editor_view.theme`

  (config.py + cli.py + test patches and new cases).



## 4. Existing call-site audit/patch table (per-point judgment in S1.5)



| Location | Key judgment | Expected handling |

|---|---|---|

| tests/test_config.py `_load` (:19-21) | Helper signature | Add keyword pass-through (`register_theme` / `load_theme_paths` optional parameters) |

| tests/test_config.py :634-810 theme section | rc body calls `register_theme` (:641, :801) or declares `theme_dirs` (:664/:684/:697/:710/:718/:728/:735/:746, etc.) | Cases whose assertions depend on registration/loading results pass real callbacks (the test module already has `from yate.editor_view import theme as themes`); cases that only assert `config.theme_dirs` extraction results may omit hooks (extraction does not depend on hooks) |

| tests/test_cli.py :254-312 | Whether the real cli startup path reaches `load_config` | Pass callbacks or monkeypatch for theme registration/loading; if not reached, record N/A |

| tests/test_app_textual.py :1026 | rc body content | Add callback if theme-related, otherwise N/A |

| tests/test_diagnostics.py :32/:34/:256 | rc body content | Most likely N/A (empty rc / extension rc), verify to confirm |



---

## Execution Record (backfilled 2026-09-26)



- S1.1–S1.4: config.py — `Callable` added to the stdlib import group (:43), `ThemeRegistrar` /
  `ThemeDirLoader` aliases (:167-175), new signature (:178-183), lazy import removed, namespace
  conditional injection (:207-208), loading changed to invoke callback only when non-None (:230-231), module header and `load_config`
  docstring both updated (zero offset from planned anchors); cli.py call site :266-270 injected. Acceptance:
  `Select-String editor_view` hits only 3 comment/docstring text occurrences, no import; pyright single-file 0.

- S1.5 audit conclusion: grep across the whole repo for `load_config\(` yields 38 hits — 1 production site (cli.py:266, already injected);
  2 documentation references (logs.py:486, cli.py:178, N/A); 21 in test_config.py (`_load` helper +
  20 direct calls); 3 in test_diagnostics.py, 1 in test_app_textual.py. Per-point judgment:
  | Location | Judgment |
  |---|---|
  | test_config.py `_load` (:19) | Patch: add keyword pass-through |
  | test_config.py theme section 8 sites (:678/:700/:716/:734/:745/:759/:806/:845, rc body calls register_theme or declares theme_dirs and asserts loading/registration results) | Patch: pass real callbacks `themes.register_theme` / `themes.load_theme_paths` |
  | test_config.py remaining 12 sites (options/error paths/yaterc.example, rc body not theme-related; example's theme_dirs/register_theme are all comments) | N/A, as-is |
  | test_cli.py :254-312 | N/A: does not reach load_config (no call found via grep) |
  | test_app_textual.py :1026 | N/A: rc body has only extensions |
  | test_diagnostics.py :32/:34/:256 | N/A: rc body tab_width/empty |

- S1.6 / S1.7: patch diff = `_load` helper + 8 call sites (see table above); the other two files unchanged.

- S1.8: 2 new cases added (:858-888), tested:
  `test_load_config_without_theme_hooks_records_register_theme_error` /
  `test_load_config_without_theme_hooks_keeps_theme_dirs_unloaded` both passed.

- S1.9 special gate: pyright whole repo **0 errors, 0 warnings, 0 informations**;
  `pytest tests/test_config.py -o addopts= -q` → **73 passed** (1.23s);
  `pytest tests/ -o addopts= -q` → **1218 passed / 7 skipped / exit 0** (192.50s).
  Existing error message assertions unchanged verbatim (`_extract_theme_dirs` validation preserved as-is at the config layer).

- Deviation from plan and reason: the test_cli.py :254-312 line planned in S1.5 was confirmed via grep to not call `load_config`,
  judged N/A (estimated by file name during planning, not verified point-by-point).
