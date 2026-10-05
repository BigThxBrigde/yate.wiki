# yate Code Review Report: tcss Split Implementation (2026-09-27)



> Generated: 2026-09-27 09:30 +08:00

> Review target: commit `3105f66` (feat(app): move app-level CSS to bundled app.tcss resource) + fix `7e51d6b`, worktree `<worktree>`, branch `enh/tcss-enh` (baseline master@479f192)

> Related issue: [IKINFT](https://gitee.com/jermaine/yate/issues/IKINFT) (ENH - extract css from app into tcss file, integrate into bundle)

> Review scope: [yate/app.py](../../yate/app.py), [yate/resources/app.tcss](../../yate/resources/app.tcss), [tests/test_app_css.py](../../tests/test_app_css.py), pyproject.toml (comment lines only)

> Review method: main-agent multi-dimensional review + 2 cross-validation sub-agents (see §6 honesty note) → main-agent self-review fallback; all conclusions based on first-hand diff and measured commands

> Plan document: [tcss-split-plan.md](../documents/tcss-split-plan.md) (option A selection, alternative rejection record, 8-step execution log)



---



## 1. Gating Checks and Baseline (Measured Numbers)



| Gate | Result | Evidence |

|---|---|---|

| `pyright` strict (yate/ + tests/ + tools/) | **0 errors / 0 warnings / 0 informations** | run once after implementation and once after review fix |

| `pytest tests/` (Windows, isolated venv) | **exit=0** (since pytest 9.1.1 `-q` no longer prints a summary line; use exit code as acceptance signal) | run once after implementation and once after fix |

| Architecture guard tests | 13 cases included in full run, exit=0 | `tests/test_architecture.py` |

| pilot smoke (permanent runner) | `tools.smoke_test run`: **870/870 checks, 83/83 scenarios**, 76.8s | includes `--svg` text extraction |

| smoke baseline diff | `compare`: **81/83 MATCH**; 2 DRIFT cases byte-for-byte reproduced on master and qualified as **pre-existing** (see §5) | exit 1 unrelated to this branch |

| wheel packaging | `pip wheel` artifact contains `yate/resources/app.tcss` (zip assertion passed) | hatchling auto-includes |

| PyInstaller one-folder | `pack.ps1 -SkipChangelog` build succeeded; `dist\yate\yate.exe --version` exit=0; bundle `_internal\yate\resources\app.tcss` exists | spec **zero diff** |

| CSS equivalence | tcss content vs original inline literal line-by-line diff differs only in leading blank line (CSS-semantically irrelevant) | programmatic difflib comparison |



---



## 2. Overall Quality Score



| Dimension | Score | Basis |

|---|---|---|

| Robustness | 9.5 / 10 | fail-fast on import (OSError + UnicodeDecodeError → path-bearing RuntimeError); single read, no resource leak; deduction: initial error message precision (fixed) |

| Extensibility | 9.5 / 10 | single-point load function, no new abstraction; CSS_PATH upgrade path filed in plan §4.2 with unchanged file body |

| Maintainability | 9 / 10 | isomorphic to `manual.py` resource precedent; docstring/annotation/import-order compliant; R2/R6/R8/R9 untouched; deduction: initial tcss lacked R9 pointer (fixed) |

| Test quality | 9 / 10 | two invariant guards (resource exists and non-empty + CSS consistent with file, prevents fallback to inline); full pilot regression corroborates zero render drift |

| **Overall** | **93 / 100** | 0 critical / 0 severe / 3 suggestions (all fixed on the spot in `7e51d6b`) |



---



## 3. Core Issue List (Review-Time State, All Fixed)



**No "critical / severe" level defects found.** 3 suggestion-level issues:



### 1. Error message "is missing" covers all OSError, and `UnicodeDecodeError` escapes the wrapper

- **Location**: [app.py:44-48](../../yate/app.py#L44-L48)

- **Dimension**: robustness / observability

- **Problem**: `PermissionError`, `IsADirectoryError`, etc. are all `OSError`, reporting "missing" is inaccurate; `UnicodeDecodeError` is a `ValueError` subclass and is not caught, so resource-corruption scenarios lose actionable path-bearing info (a bare decode error contains no file path).

- **Consequence**: misleading troubleshooting message under packaging defect/corruption scenarios.

- **Fix** (`7e51d6b`): `except (OSError, UnicodeDecodeError)`, wording changed to "could not be read", docstring updated accordingly.



### 2. `app.tcss` lacks R9 synchronization pointer

- **Location**: [app.tcss:1-3](../../yate/resources/app.tcss#L1-L3)

- **Dimension**: maintainability

- **Problem**: after CSS was moved out of `app.py`, the synchronization target of R9 "changing id must sync-change CSS" became this file, but the file itself gives no hint; searching CSS globally in `.py` no longer hits, so future id-changers easily miss the update.

- **Fix** (`7e51d6b`): added 3-line `/* */` header comment declaring id freeze and synchronization obligation, pointing to the rule doc.



### 3. Unnecessary line break on return statement

- **Location**: [app.py:43](../../yate/app.py#L43)

- **Dimension**: maintainability (style consistency)

- **Problem**: single-line form is 87 chars, within the project's 100-char limit, so the 3-line break is defensive noise.

- **Fix** (`7e51d6b`): merged into a single line.



### Candidates Excluded (anti-false-positive record)



- "Reading resources on import breaks `--version`/`--changelog`" —— false positive: [cli.py:193-206](../../yate/cli.py#L193-L206) both branches return before the lazy import of `YateApp` (L308).

- "The two tests should extract a fixture to share the read lines" —— rejected: a 19-line file repeating 1 line; extracting a fixture adds boilerplate, violating the minimal-complexity principle.



---



## 4. Remediation Log



| Commit | Content | Post-fix gate |

|---|---|---|

| `7e51d6b` refactor(app): polish tcss loader after review | the above 3 items fixed in one pass (2 files, +9/−8) | pyright 0 diagnostics; pytest exit=0 (incl. pilot UI tests — annotated tcss parsing verified on mount path) |



---



## 5. Pre-existing Items Unrelated to This Branch (Recorded Honestly, Out of Scope for This Round)



1. **master smoke baseline stale**: in `compare`, 3 readonly checks of `set_options_matrix` report "new check" — readonly feature (master `108f763`) landed without re-snapshot. Same DRIFT byte-for-byte reproduced on master@479f192. Suggestion: add "re-snapshot after feature merge" to release checklist.

2. **`stress_key_fuzz` timing flaky**: key-order difference causes saved-content diff, also reproduced on master. On encountering this, rerun to confirm before concluding; do not directly modify the baseline.

3. **pytest 9.1.1 output behavior change**: `-q` no longer prints a summary line; CI/local acceptance should rely on exit code (`pyproject.toml` does not pin pytest upper bound, an environment evolution).



---



## 6. Honesty Note



- The 2 verification sub-agents dispatched per the cross-validation flow **both misread the main repo directory** (`<worktree>`, where master has no such change), concluding erroneously that "app.tcss does not exist"; when the path was corrected and retried, the sub-agents had already ended (SendMessage returned finished), so per the sub-agent rule fallback path it shifted to **main-agent self-review**: the 3 issues are all deterministic facts (language semantics, file content, character-count arithmetic) with no speculative component; the sub-agents' zero output is recorded honestly and not passed off as cross-validation conclusions.

- All packaging/gating numbers are measured in the worktree's isolated venv (`.venv`: textual 8.2.8 / pytest 9.1.1 / pyright 1.1.414 / PyInstaller build extra); no sub-agent self-reported numbers are referenced.
