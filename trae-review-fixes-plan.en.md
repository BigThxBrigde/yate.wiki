# trae-review-fixes Main Plan (2026-10-20 Full-Repo Audit, 39 Fixes)

- Task source: [`../reviews/2026-10-20-full-repo-trae-code-review.md`](../reviews/2026-10-20-full-repo-trae-code-review.md)

  (`TRAE-code-review` skill full-repo audit: 3 BLOCKER / 9 MAJOR / 27 MINOR, 20 items confirmed 2/2 by two verification sub-agents)

- Branch / worktree: `enh/full-repo-trae-review` @ `../yate-full-repo-trae-review` (baseline `d8c1dee`)

- User decision: **fix all 39 items** (scope approved in-session on 2026-10-20; this plan is the detailed implementation plan prior to execution)

- Sub-plan directory: [`trae-review-fixes-plans/overview.md`](trae-review-fixes-plans/overview.md)

  (master outline + `trae-review-fixes-plan-a…e.md` five-wave sub-plans, **implementation details follow the sub-plans**)

## I. Goals and Non-Goals

**Goals**: Eliminate the 39 confirmed defects so that all of the following gates exit 0 with no behavioral regressions:

- `pyright yate/ tests/ tools/` zero diagnostics;

- `pytest tests/ -q --cov=yate --cov-branch` all green, coverage ≥ 75 (currently 92.06%);

- `pytest tests/test_architecture.py -q` 36 passed.

**Non-Goals** (explicitly excluded, to avoid incidental refactoring):

- No module reordering / no splitting `editor.py` / no changing layering boundaries (R1–R14 and `_LAYER_RANKS` untouched);

- No rewriting working logic "for elegance"; performance items must be measured before changing (see overview §IV);

- No adding `Protocol` / `TYPE_CHECKING` / `Any` / `# type: ignore` (the existing 10 inline ignores are out of scope for this round,

  only m-4's `engine.py:83` switches to `cast` due to a rule conflict);

- No touching documentation rewrites outside `tests/` (except for backfilling the status of this plan document and this round's review records).

## II. Waves and Acceptance

| Wave | Sub-plan | Exclusive file surface | Items |
|---|---|---|---|
| W-A | [plan-a](trae-review-fixes-plans/trae-review-fixes-plan-a.md) | `yate/editor_core/*`、`yate/editor_lsp/*` | B-1、M-1、M-2、M-3、m-9、m-10、m-11、m-19（8） |
| W-B | [plan-b](trae-review-fixes-plans/trae-review-fixes-plan-b.md) | `yate/editor_view/*`、`yate/editor_term/*` | M-4、m-1、m-2、m-5、m-12、m-13、m-20（7） |
| W-C | [plan-c](trae-review-fixes-plans/trae-review-fixes-plan-c.md) | `yate/*.py` top-level、`yate/flows/*`、`yate/keymaps/*` | B-2、M-5、M-6、m-7、m-16、m-21、m-22（7） |
| W-D | [plan-d](trae-review-fixes-plans/trae-review-fixes-plan-d.md) | `yate/services/*`、`yate/editor_syntax/*`、`yate/extensions/*` | M-7、M-8、m-3、m-4、m-6、m-8、m-14、m-15、m-17、m-18（10） |
| W-E | [plan-e](trae-review-fixes-plans/trae-review-fixes-plan-e.md) | `tools/*`、`yate/logs.py` | B-3、M-9、m-23、m-24、m-25、m-26、m-27、m-28（8） |

**Wave discipline**: Files within a wave do not overlap → can run in parallel (2–3 per batch); waves are serial — only after all acceptance commands of the previous wave exit 0

does the next wave begin. Test files are exclusively assigned per wave: `tests/test_editor_core_diff.py` / `test_editor_core.py`

/ `test_lsp_parsing.py` / `test_lsp.py` (W-A), `tests/test_terminal*.py` / `test_diffview.py` /

`test_app_find_replace.py` / `test_chrome.py` / `test_theme_files.py` / `test_panes.py` (W-B),

`tests/test_vim_keymap.py` / `test_session.py` / `test_yaterc_options.py` / `test_app_textual.py` /

`test_keymap_set.py` / `tests/test_architecture.py` (W-C), `tests/test_fonts.py` / `test_yxp.py` /

`test_tools_yxp.py` / `test_extension_api.py` / `test_extension_bridges.py` /

`test_extension_examples.py` / `test_syntax_engine.py` / `test_tracing.py` / `test_shell.py` /

`test_extensions.py` (W-D), `tests/test_pack_wiki*.py` / `test_changelog_tool.py` /

`test_smoke_cli.py` (W-E).

## III. Closing Gates (Run by Main Agent in Person)

```powershell

.\.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.\.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.\.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-branch

```

Judgment: all three commands exit 0; coverage ≥ 75%; architecture guard 36 passed (if new guards are added, ≥ 36).

## IV. Risks and Rollback

| Risk | Mitigation | Rollback |
|---|---|---|
| M-1 cursor recalculation changes `3p` block order, possibly hitting existing pin cases | Read `tests/test_editor_core.py` related cases first; write behavioral changes into a deviation record | Single `git revert` |
| B-1 zero-length interval maps to the wrong side, causing incorrect merge region marking | Only add the `start == end` early-return branch; do not touch existing equal/replace paths; add first/middle/last three groups of cases | Same as above |
| M-5 `:saveas` switching to `resolve_input_path` changes the relative-path base | Cases cover the three states `~`, relative path, absolute path | Same as above |
| M-6 yaterc fallback too broad swallows real bugs | Only wrap `_extract_*` call sites; `except Exception` must `log.debug` + write `config.errors` | Same as above |
| m-8 extension undo registration needs a new `_record_undo` injection point | Only change inside `services/extensions/` (R14 facade, 14 names unchanged) | Same as above |
| M-9 `--check` changing from 0 to 1 may turn CI red when local history lacks data | Distinguish "not a git repo" (SKIP, 0) from "git call failed" (1); the CI environment itself has git | Same as above |

## V. Approval and Execution Record

- 2026-10-20: User chose "fix all (39 items)" in-session; after plan approval, execute serially W-A → W-B/C/D → W-E.

- W-A `148fa4a` (8 items), W-B `29a79d2` (7 items), W-C `b32bd5d` (6 items + m-21 registered as not-fixing),

  W-D `41ae9fc` (10 items, including cross-wave LSP / tree-sitter rollbacks), W-E (8 items, including m-28 registered during execution).

- W-E went through two rounds of `code-review-expert` review: first round 2 BLOCKER (B-3 guard can be bypassed via manifest, `<root>/.wiki`

  wrongly rejected) + 6 MAJOR (`is_git_repo` criterion, test stubs, worker writing to terminal, raw URL substring, env empty-string semantics,

  `is_git_repo` test subject being mocked) → after all fixed, second round **APPROVE**, no new BLOCKER/MAJOR.

- Closing gates (run by main agent in person, 2026-10-20):

  | Gate | Command | Result |
  |---|---|---|
  | pyright strict | `python -m pyright yate/ tests/ tools/` | 0 errors / 0 warnings / 0 informations |
  | Architecture guard | `python -m pytest tests/test_architecture.py -q` | 36 passed |
  | Full regression + coverage | `python -m pytest tests/ -q --cov=yate --cov-branch` | **exit 0**, coverage **91.99% ≥ 75** |

- Deviations and measured evidence (item by item) in [`trae-review-fixes-plans/overview.md`](trae-review-fixes-plans/overview.md) §5.2;

  disposal status summary in review record §X.
