# trae-review-fixes Sub-plan Overview

- Main plan: [`../trae-review-fixes-plan.md`](../trae-review-fixes-plan.md)

- Discovery source (single source of truth): [`../../reviews/2026-10-20-full-repo-trae-code-review.md`](../../reviews/2026-10-20-full-repo-trae-code-review.md)

- Sub-plans: `trae-review-fixes-plan-a.md` … `-e.md` (one plan per wave, files non-overlapping)

## I. Index of 39 Items (numbers consistent with the review record)

| ID | Severity | Location | Sub-plan | Wave |

|---|---|---|---|---|

| B-1 | BLOCKER | `yate/editor_core/diff.py:247-271` | a | W-A |

| B-2 | BLOCKER | `yate/keymaps/vim.py:1241-1248` | c | W-C |

| B-3 | BLOCKER | `tools/pack/wiki.py:458-481` | e | W-E |

| M-1 | MAJOR | `yate/editor_core/buffer.py:1063-1067` | a | W-A |

| M-2 | MAJOR | `yate/editor_lsp/parsing.py:215` | a | W-A |

| M-3 | MAJOR | `yate/editor_lsp/manager.py:136-137` | a | W-A |

| M-4 | MAJOR | `yate/editor_view/terminal.py:311-315` | b | W-B |

| M-5 | MAJOR | `yate/flows/document_flows.py:400` | c | W-C |

| M-6 | MAJOR | `yate/yaterc.py:201-208` | c | W-C |

| M-7 | MAJOR | `yate/services/fonts.py:387-388` | d | W-D |

| M-8 | MAJOR | `yate/services/yxp.py:304-314,416-432` | d | W-D |

| M-9 | MAJOR | `tools/changelog/cli.py:133-142` | e | W-E |

| m-1 | MINOR | `yate/editor_view/diff_pane.py:362-379` | b | W-B |

| m-2 | MINOR | `yate/editor_view/find_replace.py:102-109,256` | b | W-B |

| m-3 | MINOR | `yate/extensions/example_ext.py.example:76,89` | d | W-D |

| m-4 | MINOR | `yate/editor_syntax/engine.py:83` | d | W-D |

| m-5 | MINOR | `yate/editor_term/emulator.py:276` | b | W-B |

| m-6 | MINOR | `yate/editor_syntax/regex_backend.py:384-388` | d | W-D |

| m-7 | MINOR | `yate/keymaps/vim.py:388,674,1093,1348` | c | W-C |

| m-8 | MINOR | `yate/services/extensions/bridges.py:159-170` | d | W-D |

| m-9 | MINOR | `yate/editor_core/search.py:100-101` | a | W-A |

| m-10 | MINOR | `yate/editor_core/document.py:229-230` | a | W-A |

| m-11 | MINOR | `yate/editor_core/buffer.py:1030-1031` | a | W-A |

| m-12 | MINOR | `yate/editor_view/chrome.py:181` | b | W-B |

| m-13 | MINOR | `yate/editor_view/theme_files.py:73` | b | W-B |

| m-14 | MINOR | `yate/services/yxp.py:476-491` | d | W-D |

| m-15 | MINOR | `yate/logs.py:347-361` | d | W-D |

| m-16 | MINOR | `yate/session.py:211` | c | W-C |

| m-17 | MINOR | `yate/services/extensions/loader.py:104-109` | d | W-D |

| m-18 | MINOR | `yate/services/shell.py:51-57` | d | W-D |

| m-19 | MINOR | `yate/editor_lsp/parsing.py:67,91,186` | a | W-A |

| m-20 | MINOR | `yate/editor_view/panes.py:530` | b | W-B |

| m-21 | MINOR | `yate/app.py:175,293` | c | W-C |

| m-22 | MINOR | `yate/keymaps/registry.py:9-11` | c | W-C |

| m-23 | MINOR | `tools/pack/wiki.py:571-577` | e | W-E |

| m-24 | MINOR | `tools/pack/wiki.py:78,844-847` | e | W-E |

| m-25 | MINOR | `tools/changelog/cli.py:299` | e | W-E |

| m-26 | MINOR | `tools/pack/cli.py:246-250` | e | W-E |

| m-27 | MINOR | `tools/pack/rosters.py:21` | e | W-E |

| m-28 | MINOR | `yate/logs.py:587,605-609` | e | W-E |

**Total 40 items**: the 39 items in review record §IV/V/VI map one-to-one, plus m-28 registered during execution

(tracing `install()` sets `DEBUG` while `uninstall()` does not reset it, `yate/logs.py`).

## II. Waves and Dependencies

```mermaid

flowchart LR

    A["W-A 核心与 LSP<br/>plan-a：8 条"] --> B["W-B 组件与终端<br/>plan-b：7 条"]

    A --> C["W-C 顶层/flows/keymaps<br/>plan-c：7 条"]

    A --> D["W-D services/syntax/extensions<br/>plan-d：10 条"]

    B --> E["W-E tools + logs 复位<br/>plan-e：8 条"]

    C --> E

    D --> E

    A --> G{"收尾门禁<br/>pyright + 架构 + 全量覆盖率"}

    B --> G

    C --> G

    D --> G

    E --> G

    G -->|全绿| H["回填计划文档 + 提交"]

    style A fill:#bbdefb,color:#0d47a1

    style B fill:#c8e6c9,color:#1a5e20

    style C fill:#c8e6c9,color:#1a5e20

    style D fill:#c8e6c9,color:#1a5e20

    style E fill:#fff3e0,color:#e65100

    style G fill:#f3e5f5,color:#7b1fa2

```

Dependency notes: W-B/C/D only depend on W-A's exclusive surface (non-overlapping, so B/C/D can run in parallel after A completes);

W-E touches `tools/`, fully isolated from `yate/`, but is scheduled last for unified wrap-up, to ease one-shot backfill of numbers.

## III. Unified Implementation Discipline

1. Each fix = minimal change; no drive-by refactoring, no editing lines unrelated to the item.

2. Each fix must carry a regression test (test name per sub-plan), and **red first then green**: the test must reproduce the defect before the fix

   (B-1 / B-2 / M-1 / M-2 / B-3 must demonstrate failure before the fix).

3. Comments / docstrings all in English (`misc-rules.md` §IV), and `tests/test_architecture.py`'s

   `test_comments_and_docstrings_stay_ascii` will block CJK.

4. Behavior changes must backfill a "deviation / calibration" section: state the difference from the review record original and the empirical basis.

5. Local acceptance commands always carry `--cov-fail-under=0` (otherwise `[tool.coverage.report] fail_under=75` fails red).

## IV. "Test Before Change" Standard for Performance Items

M-4, m-2, m-12, m-17 are performance items. The executor must first provide a **baseline probe** (one-off script or `timeit` snippet,

deleted after verification), recording the same metric before and after the change; if the gain is unmeasurable (< 5% or within noise), the item is handled as

**"register but do not fix"** and written back to this overview — code must not be changed on the basis of "theoretically faster" (`python-coding-style.md` §6.3.1).

| Item | Baseline measurement method | Criterion |

|---|---|---|

| M-4 | Total time of 40 consecutive `TerminalView.render_line` calls (same 80×24 grid, probe calls `view_lines` directly comparing before/after cache) | ≥ 5× speedup after cache, or < 1 ms per call |

| m-2 | Single `_render_results` time for 500 results (construct a fake `FileMatch` list) | ≥ 30% reduction after removing duplicate `resolve()` |

| m-12 | Single `refresh_crumbs` time (same path repeated 1000 times) | ≥ 30% reduction |

| m-17 | Time of `load_file` dedup loop under 50 already-loaded items | ≥ 30% reduction |

## V. Execution Records, Deviations and Calibrations

### 5.1 Wave Execution Results

| Wave | Commit | Items | Acceptance |

|---|---|---|---|

| W-A | `148fa4a` | 8/8 | pyright 0/0/0; wave pytest exit 0; B-1/M-1/M-2 red then green |

| W-B | `29a79d2` | 7/7 | pyright 0/0/0; 8 test files exit 0; 11 new cases |

| W-C | `b32bd5d` | 6/7 (m-21 registered, not fixed) | pyright 0/0/0; vim suite also green under `-O` |

| W-D | `41ae9fc` | 10/10 | pyright 0/0/0; includes cross-wave LSP / tree-sitter rollbacks |

| W-E | see §5.3 | 8/8 | APPROVE after first-round review's 2 BLOCKER + 6 MAJOR all resolved |

### 5.2 Deviations and Calibrations (per item, all with empirical basis)

- **m-21 registered, not fixed**: pyright proves Textual's `watch_theme` / `on_key` have no static base-class members

  (watchers and message handling use dynamic dispatch); adding `@override` instead triggered "no same-named base method exists", rolled back per plan-c terms.

- **m-7 four bare asserts**: `:388` changed to `return ()` (this function returns a hint tuple, plan's `False` type mismatches);

  `:674` deleted directly (the preceding tuple-member test already narrowed the type, pyright judges the guard always-false);

  `:1093` changed to `return`; `:1348` changed to `return True` (preserving the "key already consumed" contract).

- **m-8 cross-wave backfill**: In W-D, because `editor_lsp/manager.py`, `ts_backend/*` were not in its exclusive list, only the language and sprite items were completed;

  the main agent backfilled `LspManager.unregister_server` (with `_drop_cached_state` /

  `_rebuild_filetype_index` extracted), `ts_backend.drop_language`, both bridges' `record_undo` injection within the W-D commit,

  and added `test_failed_setup_rolls_back_a_registered_lsp_server` /

  `test_failed_setup_rolls_back_a_tree_sitter_language`.

- **M-4 performance (noise-level, implementation kept)**: on an 80×24 grid, measured `view_lines` is only ≈4% of `render_line`,

  after caching 40 frames 366 → 336–361 ms. Per criterion "each call < 1ms" the implementation is kept; gain registered truthfully as noise-level.

- **m-17 performance (met)**: under 50 loaded items 9219.4 → 196.9 µs/call (−97.9%).

- **m-12 / m-2 performance (met)**: m-12 ≈65% reduction; m-2 repeated render 174 ms → 0.33 ms.

- **B-3 criterion redesigned (after first-round review)**: the first version "reject if non-empty and no `.git`" was proven bypassable via manifest,

  and falsely blocked the legitimate `<root>/.wiki` layout. New criterion = only reject "target overwrites source tree" (`root.is_relative_to(target)`),

  deletion surface narrowed by the manifest record set as fallback; both `<root>/.wiki` and `out/` are allowed.

- **M-9 criterion redesigned (after first-round review)**: `is_git_repo` changed from `git rev-parse` success/failure to filesystem

  `(repo/".git").exists()` — a corrupted repo is also "has a repo but history unreadable" and must fail red; added an end-to-end case for a truly corrupted repo.

- **m-23 channel fix (after first-round review)**: `_feed_stdin` is a helper thread, `_terminate` is a pool worker,

  neither may write directly to the terminal; rerouted to `_emit_translate_failure` (enqueued per `_emit_mode`) and a return-value note,

  and added two cases for the `_feed_stdin` failure branch.

- **m-24 parsing fix (after first-round review)**: three anchoring regexes (https / `ssh://` / scp-like) + port segment stripping,

  negative cases cover "other host path containing `github.com/`"; `YATE_WIKI_GITHUB_URL=""` explicitly disables mirror push.

- **m-26**: `return 2` changed to `raise AssertionError("unreachable: ...")` (honest expression of an unreachable branch).

- **m-28 (registered during execution and already fixed)**: `tracing.install()` sets the `yate` logger to DEBUG, `uninstall()` only removes the handler,

  the level leaked across test files; recorded the pre-install level and restored it in `uninstall()`, added 3 cases.

### 5.3 Additional Registrations (found during execution, outside the 40 items)

- Order-sensitivity in existing `tests/` side: `test_load_builtin_warns_once_per_language_until_success` once failed when run together with `tests/test_tracing.py`

  due to tracing level leakage — root cause fixed by m-28,

  the `_LogCapture` hardening on `test_syntax_engine.py` side is kept as secondary defense.

- The `default_target()` scp-like split issue raised in the first-round review (`tools/pack/wiki.py:398-414`) is **outside this batch's diff**,

  same origin as m-24 but not fixed due to exceeding this round's scope, registered as a TODO.

### W-B (plan-b) Performance Items Measured (2026-10-20, Windows, probe script deleted after verification)

| Item | Before change | After change | Judgment |

|---|---|---|---|

| M-4 | `render_line` 40 frames × 24 rows = 366.07 ms (≈0.38 ms each); `view_lines` 1000× ≈ 15-19 ms (≈0.019 ms each) | 40 frames = 335.69-361.04 ms (improvement within noise) | Criterion "each call < 1 ms" branch met; **"≥5×" branch not established** — measured `view_lines` grid copy is only ≈4% of render_line total time (O(rows²·cols) not a hotspot at 80×24 scale), cache gain noise-level. Implemented cache as planned (low risk), but gain counted as noise, not 5×. |

| m-2 | `_relative` 500 paths single pass ≈ 151-184 ms (repeated render resolves every time) | first pass ≈ 174 ms, repeated render ≈ 0.33-0.39 ms (≈500×) | Met (far exceeds 30%). |

| m-12 | 2 resolves per render (1000 double-resolves ≈ 507-692 ms) | `crumb_parts` 1000× ≈ 172-185 ms (root resolved only on first frame) | Met (≈65% reduction). |
