# yate Code Review (Review Master Index)



> The directory was originally named `.trae/issues/`; after this reorganization it is unified as `.trae/reviews/`.

> The original 111 KB giant file `review.md` has been split chapter by chapter into standalone files following the rule "**one review round = one timestamped document**",

> with content **migrated verbatim** (including evidence and disposition records for already-fixed items; no review content was deleted).

> Directory depth is unchanged; relative links within the files pointing to `yate/**`, `tests/**`, `tools/**`, `.trae/documents/**`,

> `.trae/rules/**` all remain valid; each has been individually verified.



**Naming convention**: `YYYY-MM-DD-<topic>.md` (topic is lowercase English hyphenated). Historical items with no ascertainable date are placed separately in

`legacy-issues.md` (see "Legacy Issues" at the end of the document).



---



## I. Overview: Items Still Open / Not Yet Passed



The table below is an overview of leftover items from each review round (⏸ = deferred/won't fix/suspended, 🔧 = to be fixed, 👀 = to be observed,

📌 = record only, 🟡 = partially closed, ✅ fixed = closed and written off). 40 items in total:

**16 open**, 23 closed (#1 / #3 / #5 / #6 / #12 / #13 / #15 / #17 / #19 /

#20 / #22 / #24 / #25 / #27 / #28 / #30 / #31 / #32 / #33 / #37 / #38 / #39), 1 partially closed (#18: in three review rounds the first two rounds were fixed,

the third round was registered as won't-fix per user decision). Closed items keep their row and are annotated with disposition;

#26 / #27 were back-registered during the 2026-10-05 full sweep round (previously missed by the index),

#28 is the same round's full documentation review (document governance, not a code defect),

#29 is the AI teammate review of PR !56 (0 blockers / 4 improvements, registered only, not disposed),

#30 is the AI teammate review of PR !57 (1 blocker + 2 improvements, fully written off),

#34 is the second-round review of PR !59 (0 blockers + 3 improvements, registered only as won't-fix per user instruction),

#40 is the second-round review of PR !64 (0 blockers + 3 improvements, registered only as won't-fix per user instruction).



> **Numbering discrepancy registration** (2026-10-06): This branch has one more item than master, #31

> (the pack wiki skill review round), so master's #31 (PR !58 bundle layout) is #32 in this branch;

> new items in this branch continue from #33 (registered up to #40). When merging back to master, numbers must be re-sorted once by date.



Remediation plans and commit numbers are in [reviews-open-issues-fixes-plan.md](../documents/reviews-open-issues-fixes-plan.md)

and [reviews-plans-full-sweep-plan.md](../documents/reviews-plans-full-sweep-plan.md) (2026-10-01 full sweep round).



| # | Date | Open Item | Marker | Source |

|---|---|---|---|---|

| 1 | 2026-09-16 | `ctrl+digit` binding uses the kitty protocol, which most terminals do not support | ✅ Fixed (2026-10-01 backfill: keybinding-fix-wt Phase B win32-input-mode landed covering WT (PB6 probe confirmed ctrl+1 frame); legacy terminal limitations annotated in PB4 bilingual manual; conhost / VS Code residue merged into #10 PB5 manual matrix) | [2026-09-16-full-review.md](2026-09-16-full-review.md) |

| 2 | 2026-09-24 | Windows `os.replace` narrows compatibility for externally held handles | ⏸ Explicitly won't fix (deliberate trade-off: error paths are safe, no data loss, Windows-specific) | [2026-09-24-appprotocol-refactoring-review.md](2026-09-24-appprotocol-refactoring-review.md) |

| 3 | 2026-09-25 | `HighlightProbe.doc` should use the precise type `Document` | ✅ Fixed (2026-10-01, `68ad332`: actually `Document | None`, callable before the first pass; deviation record in plan doc) | [2026-09-25-recheck-supplement.md](2026-09-25-recheck-supplement.md) |

| 4 | 2026-09-26 | Gitee Go 3.12 pipeline has never actually run; image availability unverified | 👀 To be observed (not a code defect; confirm when the pipeline next triggers) | [2026-09-26-py312-upgrade.md](2026-09-26-py312-upgrade.md) |

| 5 | 2026-09-26 | Full-project review's 6 suggestion-level issues (ConPTY handle race / completion worker silent exceptions / highlight downgrade with zero logging / extension setup half-registered / `editor.py` assembly overload / weak assertions on failure paths) | ✅ All fixed (2026-10-01 remediation: 4 code fixes `55e1055` / `9c8bd3a` / `aece343` / `962666c` + 2 write-offs, see §8 of that doc) | [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md) |

| 6 | 2026-09-26 | Under WT, `ctrl+1` key loss at the physical layer (conhost doesn't encode C0 codes, WT has no kitty CSI-u) | ✅ Fixed (2026-10-01 backfill: Phase B main body complete — chord driver enables win32-input-mode (CSI ?9001h), ctrl+1 reachable under WT, app-layer pilot assertion in place; conhost / VS Code manual retest falls under #10 PB5 matrix) | [2026-09-26-wt-keybinding-ikh1ra.md](2026-09-26-wt-keybinding-ikh1ra.md) |

| 7 | 2026-09-27 | Input thread's broad `except Exception` residual suggestions (`exc_info` / reset driver / UI notification) | 👀 Registered for evaluation (tension with "replicating stock baseline"; needs alignment with upstream fix approach) | [2026-09-27-pr26-keybinding.md](2026-09-27-pr26-keybinding.md) |

| 8 | 2026-09-27 | `explorer._apply_theme` does a full `refresh_tree()` on every theme switch | ⏸ Suspended (current frequency acceptable; split coloring and rebuild if stutter appears) | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |

| 9 | 2026-09-27 | `scrollbars.py::render_bar` replicates upstream's 1/8 granularity algorithm | 📌 Record retained (Textual upgrade requires regressing `tests/test_scrollbars.py`) | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |

| 10 | 2026-09-27 | PB5 three-terminal matrix: conhost / VS Code pending manual retest (WT already covered by real-device harness) | 🔧 Leftover manual item | [2026-09-27-keybinding-branch-review.md](2026-09-27-keybinding-branch-review.md) |

| 11 | 2026-09-29 | Pairing/tag scanning has no search radius upper bound (AI suggested `max_lines` fallback) | ⏸ Explicitly won't fix (conflicts with approved deviation #8 "unbounded scanning" semantics; truncation would silently mismatch deeply nested pairs) | [2026-09-29-pr35-vim-keymap.md](2026-09-29-pr35-vim-keymap.md) |

| 12 | 2026-09-29 | `_submit_save_as`'s temporarily released `read_only` flag is only restored in the OSError/UnicodeError branch; unexpected exceptions have no fallback | ✅ Fixed (2026-10-01, `17e2804`: saved flag + finally fallback + regression case) | [2026-09-29-pr37-editor-split.md](2026-09-29-pr37-editor-split.md) |

| 13 | 2026-09-29 | `test_vsc_has_no_duplicate_raw_keys` assertion only reports count mismatch, doesn't list the duplicate raw key (`Keymap._index` silently overwrites; the guarding test's failure output should name the duplicate key) | ✅ Fixed (2026-10-01, `3c1cee2`: Counter form, failure output names the duplicate key) | [2026-09-29-pr38-vscode-keymap.md](2026-09-29-pr38-vscode-keymap.md) |

| 14 | 2026-09-30 | `_TracingGatedTextualHandler` is defined inside the `create_devtools_bridge` factory, recreating the class object on every call (reviewer self-assessed "staying as-is is fine, record-only") | ⏸ Explicitly won't fix (cannot do top-level module inheritance under textual's lazy-load constraint; the bridge is constructed at a single point, re-evaluate if reuse is needed) | [2026-09-30-pr40-logs-tcss-shell-refactor.md](2026-09-30-pr40-logs-tcss-shell-refactor.md) |

| 15 | 2026-10-01 | `_collect_bilingual` TOCTOU: the `en_source` determined by `exists()` in the collection phase may have been deleted by the time `run()` reads it; uncaught `FileNotFoundError` crashes the whole flow | ✅ Fixed (2026-10-01, `714183b`: OSError downgraded to a missing page taking the translation path + regression case) | [2026-10-01-pack-wiki-round3-review.md](2026-10-01-pack-wiki-round3-review.md) |

| 16 | 2026-10-02 | PR #43 AI review 3 improvements: `_submit_save_as`'s `saved = True` placement causes ambiguous semantics in partially-successful scenarios (Low, functional); `_rebuild_tokens_on_edit` does a full traversal in extreme multiline scenarios (Low, performance, reviewer assessed current state reasonable, record-only); `_warn_degraded_once` placeholders `%r`/`%s` inconsistent in style (Nit, maintainability) | 👀 Registered for decision (all 3 are Low/Nit, no blockers) | [2026-10-02-pr43-reviews-sweep-review.md](2026-10-02-pr43-reviews-sweep-review.md) |

| 17 | 2026-10-02 | PR #44 AI review 1 improvement: RST inline markup in `tools/__init__.py` module docstring was mis-inserted (an extra pair of backticks before "hatchling", inline-literal never closes) | ✅ Fixed (2026-10-02, `56815e0`) | [2026-10-02-pr44-py-style-audit-review.md](2026-10-02-pr44-py-style-audit-review.md) |

| 18 | 2026-10-02 | PR #45 AI review (three rounds): first round vsc paste read-only buffer overwrites unnamed register; second round pending_register lifecycle too broad, empty-string mirror guard missing, read-only paste extra clipboard read, missing backend-unavailable pin case; third round vsc cut atomicity (write register first then delete), read-only paste suggested to silently return | 🟡 First/second rounds fixed (2026-10-02, `64f5eeb` + 3 fixes 1 pin); third round ⏸ registered as won't-fix (2026-10-02 user decision) | [2026-10-02-pr45-system-clipboard-review.md](2026-10-02-pr45-system-clipboard-review.md) |

| 19 | 2026-10-02 | PR #46 AI review 1 improvement: `test_app_css.py`'s `_default_css_violations` only scans `ast.Assign`, `DEFAULT_CSS: str = "inline"` (`ast.AnnAssign`) silently passes | ✅ Fixed (branch commit `5fca69b`: whole module scans Assign + AnnAssign + negative drills; fix not pushed at review time so PR's visible commits didn't include it, closed with PR after push); this round ⏸ registered, no separate fix (2026-10-02 user decision) | [2026-10-02-pr46-remove-inline-default-css-review.md](2026-10-02-pr46-remove-inline-default-css-review.md) |

| 20 | 2026-10-03 | PR #47 AI review 2 improvements: `_section_packages()` computes column width by canonical name (key) but renders using display name (value), misaligning the `[packages]` column when display name is longer; two specs hardcode core dependency names, conflicting with the "single source of truth" goal | ✅ Fixed (2026-10-03: `2696aa1` extracts stdlib-only `yate/dist_meta.py` + `c9c8348` column width by `.values()` + `736c637` spec derived at build time, see that doc) | [2026-10-03-pr47-ai-review.md](2026-10-03-pr47-ai-review.md) |

| 21 | 2026-10-03 | PR #49 AI review 3 improvements: inline diff highlight offset for rows containing tabs (render correctness, not re-reviewed); full `expand_char` expansion for overlong rows is wasteful (performance, not re-reviewed); two `on_unmount` missing `@override` (consistency, verified true) | ⏸ Registered this round, no separate fix (2026-10-03 user decision; registered in diff-tool-plan.md leftover todo) | [2026-10-03-pr49-diff-tool-ai-review.md](2026-10-03-pr49-diff-tool-ai-review.md) |

| 22 | 2026-10-03 | Full python-code-review 83 items (0 CRITICAL / 15 WARNING / 68 SUGGESTION, covering yate/ tools/ tests/ pack/): R-19 (on_key unconditionally swallows keys) conflicts with architecture rule R10 and is not fixed per rule, the other 82 items all fixed and backfilled | ✅ All fixed (2026-10-03, `90ad524`…`867acea` ten fix/case commits; plan and disposition table in [python-code-review-fixes-plan.md](../documents/python-code-review-fixes-plan.md), gate measured pyright 0 errors + pytest all green + coverage 91.26%) | [2026-10-03-python-code-review.md](2026-10-03-python-code-review.md) |

| 23 | 2026-10-03 | PR #52 AI teammate review 3 improvements (no blockers, risk low): ① `session.py` split invariant uses `assert` (stripped under `-O`); ② `pack/_common.py` `_pkg_path` duplicates `SpecInputs.pkg_path`; ③ `gitdata.py` `read_tags` space-separated can't tolerate tag names containing spaces | 👀 Registered for disposition (2026-10-04 registration; review record [2026-10-03-pr52-ai-review.md](2026-10-03-pr52-ai-review.md)) | [2026-10-03-pr52-ai-review.md](2026-10-03-pr52-ai-review.md) |

| 24 | 2026-10-04 | syntax-langs branch review + plan implementation check ([PR !53](https://gitee.com/jermaine/yate/pulls/53#note_51442774_conversation_191380732) note 51442774; issue IKJLTB built-in syntax highlighting extension, 7 commits / 51 files): W3 acceptance not executed (`tree-sitter-fsharp` not installed, fsharp query node names all untested); `markdown.scm:17`'s `@builtin` not registered into `DEFAULT_CAPTURE_MAP` silently ineffective; 4 doc promises exceed implementation (batch `%VAR%` / manual "two extension examples" actually 7 / README counts Perl as ts coverage / `.gitignore` suffix derivation); scss/less routed to CSS grammar; missing two static guards for scm capture names vs three lists consistency | ✅ Fixed (2026-10-04, user approved full scope; G1–G8 + H1–H10 item-by-item disposition in [syntax-langs-review-fixes-plan.md](../documents/syntax-langs-review-fixes-plan.md); W3 acceptance covered by new `tests/test_extension_examples.py`; gate pyright 0 + 1747 passed + 22 architecture + coverage 91.19%) | [2026-10-04-syntax-langs.md](2026-10-04-syntax-langs.md) |

| 25 | 2026-10-05 | Gitee PR !54 AI teammate review **two rounds** ([note 51443873](https://gitee.com/jermaine/yate/pulls/54#note_51443873_conversation_191386654) conversation 191386654 + [note 51445224](https://gitee.com/jermaine/yate/pulls/54#note_51445224_conversation_191392268) conversation 191392268; `enh/input-assist` input assistance): second round ⛔ 1 blocker (`vim.py::_shift_row` multi-count semantics is "current line × N levels", inconsistent with vim's "down 3 lines, each 1 level" for `3>`)+ 2 improvements (`delete_backward` bypasses `set_cursor`; G9 baseline takes average); third round ⚠️ 0 blockers + 2 improvements (PR mixed in unrelated ai-specs docs; `closes_block` not wired) | ✅ Second-round blocker and improvement 1 fixed (2026-10-05, adopted **align-with-vim-semantics** route: `3>` changed to down 3 lines each 1 level, truncated at file end, help text `Indent [count] lines` thereby correct; also changed `delete_backward`, 3 cases pinning old semantics + 3 wording spots in zh/en manuals; gate pyright 0 + 22 architecture + 1788 passed + coverage 91.27%); third-round improvement 1 manually disposed by user (`6937900` deleted three ai-specs docs, not registered as todo); ⏸ second-round improvement 2 registered per reviewer self-assessment, record-only; 👀 third-round improvement 2 registered as G9-3 (`closes_block` long unwired, reviewer endorsed keeping the ruling); VISUAL-mode count difference registered as won't-fix (out of review scope). Disposition in [input-assist-review-fixes-plan.md](../documents/input-assist-review-fixes-plan.md) §5 | [2026-10-05-pr54-input-assist-ai-review.md](2026-10-05-pr54-input-assist-ai-review.md) |

| 26 | 2026-10-03 | Gitee PR #51 AI teammate review ([note 51435445](https://gitee.com/jermaine/yate/pulls/51#note_51435445_conversation_191349311) conversation 191349311; `fix/path-space-handling`, issue IKJK0B, space-containing path parsing `_split_paths` / `_strip_quotes`): 1 improvement — `_saveas` / `_split` / `_vsplit`'s `_strip_quotes` calls lack a preceding `.strip()` | ⏸ Registered this round, no separate fix (2026-10-03 user decision; verification conclusion is the scenario is currently unreachable: `run_command` entry already does `text.strip()` + `split(maxsplit=1)`, a defensive consistency issue) | [2026-10-03-pr51-path-space-ai-review.md](2026-10-03-pr51-path-space-ai-review.md) |

| 27 | 2026-10-03 | wiki translation progress change review (PR !50, `feat/wiki-translate-progress`, `tools/pack/wiki.py` pre-scan + rich Progress): 2 major + 3 minor fixed (`19f44f0`), 1 NTH not adopted | ✅ Fixed (2026-10-03, `19f44f0`; this item back-registered in the 2026-10-05 full sweep round, previously missed by index) | [2026-10-03-wiki-translate-progress.md](2026-10-03-wiki-translate-progress.md) |

| 28 | 2026-10-05 | **Full documentation review** (207 controlled Markdown files, excluding rules/agents; mechanical health check + 12 user-visible docs deep semantic review + 147 plan status proofs): naming violations 26→0, real machine paths 51→0, broken links 22→6 files (only truly broken targets remain), `yate/docs` bilingual always paired; discovered and fixed README 9 categories, `yate/docs` 8 categories, wikis 12 categories of semantic deviation | ✅ Disposed (2026-10-05, branch `ref/doc-review-sweep`; 2 not implemented / 4 partially implemented / 7 superseded have unified status blocks and summarized to [`.trae/documents/overview.md`](../documents/overview.md); gate pyright 0 + 1818 tests 0 failures + 22 architecture + coverage 91.27%. This is a documentation governance round, not a code defect) | [2026-10-05-doc-review-sweep.md](2026-10-05-doc-review-sweep.md) |

| 29 | 2026-10-05 | Gitee PR !56 AI teammate review ([note 51450173](https://gitee.com/jermaine/yate/pulls/56#note_51450173_conversation_191412615) conversation 191412615; `enh/pack-wiki-parallel`, issue IKJPEK, self-rated risk low): 4 improvements — ① `store_manifest` goes through `_write_page_text` always using `WIKI_PAGE_WRITE`, the defined `WIKI_MANIFEST_WRITE` (`WIKI-0105`) has no references; ② `_read_source_bytes` reports generic `OSError` also as `WIKI_ZH_SOURCE_MISSING`, `WIKI_SOURCE_UNREADABLE` (`WIKI-0103`) unused; ③ `_emit_mode` / `_COLLECTED_FAILURES` module-level globals cleared early in `finally`, `run()` not reentrant; ④ `needs_translation` and `_prepare_pages` have duplicated judgment logic | ✅ Fixed (2026-10-06, `python-code-review` skill review round landed as R-03/R-04/R-05/R-06/R-10; evidence and status in review record, plan disposition in [pack-wiki-progress-refresh-plan.md](../documents/pack-wiki-progress-refresh-plan.md) §6.9/§6.11) | [2026-10-05-pr56-pack-wiki-parallel-ai-review.md](2026-10-05-pr56-pack-wiki-parallel-ai-review.md) |

| 30 | 2026-10-05 | Gitee PR !57 AI teammate review (**two rounds**: [note 51450178](https://gitee.com/jermaine/yate/pulls/57#note_51450178_conversation_191412657) conversation 191412657 + [note 51450575](https://gitee.com/jermaine/yate/pulls/57#note_51450575_conversation_191414938) conversation 191414938; `enh/smoke-test-scenarios` smoke expansion, scenarios 89 → 104): first round ⛔ 1 blocker (`screensaver.py` two apps share `rows`, first app's SVG snapshot becomes dead storage, and because the invariant only scans the last app it was never covered) + 2 improvements (`guards.py` theme candidate count `8` and two hardcoded derived theme names; `workspace_nav.py` loop upper bound `12` is a magic number); second round ⚠️ 0 blockers + 1 improvement (`tests/test_smoke_cli.py` has no fixtures, asymmetric with `test_smoke_harness.py`'s global state isolation) | ✅ First-round blocker and 2 improvements all fixed (2026-10-05, `c7099d0` split into two single-app scenarios / `77475d8` three expected values derived from `theme.available()` / `6a95fd8` upper bound derived from `MIN_FRACTION`+`RESIZE_STEP`; reviewer-suggested `theme.names()` doesn't exist, replaced; gate pyright 0 + 1875 passed / 8 skipped + 22 architecture + smoke 104/104 (1252 checks, covering 45/45 and 66/66) + `compare` all MATCH + coverage 91.27%); 👀 Second-round M3 registered for disposition (2026-10-05 user instruction register-only don't fix; verified as **potential** risk not current symptom — the only truly-run scenario `keymap_toggle` self-restores keys, didn't pass `--seed` so doesn't change global seed, theme restored at harness end; reviewer wrongly claimed both fixtures are autouse, `restore_theme` is on-demand). Disposition in [smoke-review-fixes-plan.md](../documents/smoke-review-fixes-plan.md) | [2026-10-05-pr57-smoke-expansion-ai-review.md](2026-10-05-pr57-smoke-expansion-ai-review.md) |

| 31 | 2026-10-06 | **pack wiki progress refresh + Ctrl+C governance skill review round** (`fix/pack-wiki-progress-refresh`, issue IKJPEK comment `note_51450440` + user Ctrl+C stack report; `python-code-review` skill six dimensions × 6 rounds: lead agent 4 rounds + read-only review subagents 2 rounds, mutation testing and one-off probe evidence): cumulative 0 CRITICAL / 15 WARNING / 16 SUGGESTION; among them R-01 (overall-line text lags the progress bar by one page, probe `delta=1`) was introduced by this round's own fix, round 3 found R-16 (R-05 only half-fixed: late-arriving messages stuck and lost) and R-17 (case always true), round 4 added the **missed by all four rounds** structural defect R-21 (collect strategy installed outside `try` → after setup exception silently errors, added AST structural guard); round 5 re-reviewed the **uncommitted** R-15 draft from the previous session, found it itself doesn't hold (4 red + always-true assertion + referencing nonexistent symbols) and located R-28 (cancel signal is process-level global ANDed with emit strategy → workers outside the closing window never see the signal, which is the cause of exit delay); `needs_translation` judgment refactor verified **behaviorally equivalent** across all combinations | ✅ Code converged (round 4 zero new WARNING; rounds 5/6 fixed R-28/R-29/R-30/R-32, and added end-to-end guard "stage closing → worker personally kills its own child process", mutation M1 turned red; 4 items accepted as risk with reasons: R-09/R-10/R-13/R-31; M2/M3 expected no-red accounted truthfully); ⚠️ Leftover: real TTY visual verification absent, pipe handoff only counts as hardening | [2026-10-06-pack-wiki-progress-skill-review.md](2026-10-06-pack-wiki-progress-skill-review.md) |

| 32 | 2026-10-06 | PR !58 `enh/pack-bundle-layout` python-code-review (issue IKJPVB packaging slimming + single-directory flat layout; `pack/_common.py` / two specs / new `tests/test_pack_spec.py`): first round 4 WARNING + 5 SUGGESTION, plus during review found and fixed 1 build-time blocker (on POSIX `contents_directory="."` makes exe and `yate/` package data directory same name, COLLECT must fail) | 🔧 Closed (6 rounds total: 4 + 2 + 2 + 4 + 1 + 0 items found, all code-level fixed; round records and tracking table in that doc; manual leftovers: R-04 limited to issue platform, R-12/R-13/R-15 registered as coverage boundaries) | [2026-10-06-pack-bundle-layout-review.md](2026-10-06-pack-bundle-layout-review.md) |

| 33 | 2026-10-06 | Gitee PR !59 AI teammate review ([note 51456136](https://gitee.com/jermaine/yate/pulls/59#note_51456136_conversation_191435254) conversation 191435254; review after `fix/pack-wiki-progress-refresh` merged master, issue IKJPEK): ⛔ 1 blocker (`_run_translate` polls and reuses `communicate()` causing output loss) + 3 improvements (`_terminate`'s `wait()` has no timeout fallback / entry drain misses `highlight=False` / `feeder.join` comment doesn't match behavior) | ✅ 3 improvements fixed (2026-10-06, `6f036cd` + `23f536a`: `_terminate` changed to bounded wait and incorporate "kill didn't take effect" into that page's failure message (worker doesn't write directly to terminal), entry drain adds `highlight=False` and AST guard, `feeder.join` comment made accurate; mutations M1/M2 both turned red); ⛔ blocker judged **false positive** by actual testing (CPython 3.13.2 `communicate` has no short-circuit branch; 1s slow subprocess × 200 KB output × 4 timeout probes: output complete), per "adopt its test suggestion" added slow real-subprocess pin case; ⚠️ also registered 3 existing limitations (`shell=True` can't kill grandchild processes, etc., see that doc §5 O-1…O-3); gate pyright 0 + 1950 passed / 9 skipped + 22 architecture + coverage 91.25% | [2026-10-06-pr59-pack-wiki-refresh-ai-review.md](2026-10-06-pr59-pack-wiki-refresh-ai-review.md) |

| 34 | 2026-10-06 | Gitee PR !59 AI teammate review **second round** ([note 51457690](https://gitee.com/jermaine/yate/pulls/59#note_51457690_conversation_191441088) conversation 191441088; same branch `fix/pack-wiki-progress-refresh`, issue IKJPEK, body retrieved via Gitee API): ⚠️ 0 blockers + 3 improvements (`KeyboardInterrupt` path discards `_terminate` kill-resistance note / two AST structural guards sensitive to refactoring / two test files have both `import io` and `from io import StringIO`), risk low; review didn't raise the first round's blocker again, nor object to the first round's three fixes | 👀 Registered, not disposed (2026-10-06; register-only don't fix per user instruction. All three are improvement-level: M1 phenomenon true but the two suggested fixes respectively conflict with `raise` semantics and R-05 queue semantics, safe landing is docstring declaration; M2 "add comment" partially already covered by existing docstring, "change behavior test" contradicts the case's own argument; M3 confirmed by full-repo scan as **only these two coexist**, Nit-level zero behavioral impact) | [2026-10-06-pr59-round2-ai-review.md](2026-10-06-pr59-round2-ai-review.md) |

| 35 | 2026-10-07 | **Full repository architecture and structure review** (master, user-specified five dimensions: overall architecture / structural clarity / extensibility / reasonableness / normativeness; 3 read-only exploration subagents parallel partition deep review + lead agent independently re-reviewing all majors): overall 8.5/10 passed (0 Critical / 8 Major / 9 Minor / 3 Suggestion, numbered A1–A20). Major: A1 five subpackages `__init__` re-export and lazy-rule two approaches coexist; A2 keyproto layer declaration distorted (imports `yate.logs` + textual private API); A3 registries/session layer docstring distorted (L1 actually depends on keymaps.base); A4 pyright strict gate has no CI step; A5 `CHANGELOG.zh.md` 40+ entries `[缺中文]`; A6 dev/ts dependency group 26 lines manual duplication; A7 `test_app_textual.py` 5222-line giant file; A8 `:set` options double hardcoded. Also includes that doc §6 flows/ subpackage migration suggestion (8 flow modules folded into `yate/flows/`, 16 import change points fully checked) | ✅ Disposed (2026-10-07, worktree branch `ref/repo-audit-fixes` 16 commits: A1–A11, A13–A18, A20 all landed, A12/A19 registered as won't-fix; gate pyright 0 + full 0 failures + coverage 91.42% + smoke normal; `--require-zh` per user decision not in CI gate (`36728aa`); plan and deviation records in [repo-audit-fixes-plan.md](../documents/repo-audit-fixes-plan.md) §11. A3's half-entry on session.py verified as review false positive, A13's originally-pointed `55e1055` is actually a ConPTY fix — both calibrations in that doc's addendum) | [2026-10-07-repo-architecture-audit.md](2026-10-07-repo-architecture-audit.md) |

| 36 | 2026-10-07 | Gitee PR !61 AI teammate review ([note 51464779](https://gitee.com/jermaine/yate/pulls/61#note_51464779_conversation_191468771) conversation 191468771; `ref/repo-audit-fixes` audit-fix branch full 94 files, body retrieved via Gitee API): ⚠️ 0 blockers + 1 improvement (low) — `SET_APPLY[spec.name]` direct indexing lacks runtime fallback, when a new option forgets to add apply `:set` throws bare `KeyError` (invariant only guarded by tests); positively acknowledged table-driven / private API gateway / module splitting / test coverage overall improve maintainability | ✅ Fixed (2026-10-07, adopted option two: change to `SET_APPLY.get()` + `log.error` + `internal error` warn message, added `test_set_dispatch_survives_a_missing_apply` regression; didn't adopt import-time assertion — `assert` stripped by `-O` (same kind of precedent as overview #23) and explicit fail-fast would upgrade test-interceptable table inconsistency into startup failure; gate pyright 0 + related tests all green) | [2026-10-07-pr61-audit-fixes-ai-review.md](2026-10-07-pr61-audit-fixes-ai-review.md) |

| 37 | 2026-10-07 | **Smoke existing failure** (byproduct of issue IKJUWP callback-aliasing branch review; `set_options_matrix / keymap_warned`, constantly failing since table-driven `:set` at `8b529d4`): assertion nailed the string `"unknown keymap"`, but that message was changed to option table `invalid_message` (`"keymap must be vsc or vim"`); baseline still records `ok: true`, pure comparison doesn't participate in judgment, long masking the failure | ✅ Fixed (2026-10-07, branch `ref/callable-aliases`: assertion changed to take text from `SET_OPTION_INDEX["keymap"].invalid_message`, following the option table, product behavior unchanged; gate pyright 0 + smoke full **102/102 scenarios, 1236/1236 checks** (101/102 before fix) + full pytest green; see [callable-aliases-plan.md](../documents/callable-aliases-plan.md) §10) | [2026-10-07-smoke-set-options-matrix.md](2026-10-07-smoke-set-options-matrix.md) |

| 38 | 2026-10-07 | Gitee PR !62 AI teammate review ([note 51465923](https://gitee.com/jermaine/yate/pulls/62#note_51465923_conversation_191474743) conversation 191474743; `ref/callable-aliases` callback-aliasing full 6 commits, issue IKJUWP, self-rated risk low, body retrieved via Gitee API): ⚠️ 0 blockers + 2 improvements (both maintainability, **both verified true**) — M1 guard case's string substring matching on `ast.Assign` values mis-reports module-level string constants; M2 doesn't cover tuple-unpack alias `X, Y = Callable[...], Callable[...]` (`ast.Tuple` directly returns `return False`); positively acknowledged pure-annotation refactor doesn't change runtime behavior, PEP 695 unified callback type writing, AST scan enhancement prevents regression | ✅ 2 improvements fixed (2026-10-07: M1 limits string heuristic to the annotation branch (under deferred annotation only annotations can be quoted forward refs), `Assign` branch excludes string constants; M2 adds `ast.Tuple` / `ast.List` element recursion in `_is_callable_annotation` instead of registering exemptions; negative drills 7 violation types all blocked + 4 allowed types zero false positives; gate pyright 0 + 1996 passed / 9 skipped + 25 architecture + coverage 91.44% + smoke 102/102) | [2026-10-07-pr62-alias-types-ai-review.md](2026-10-07-pr62-alias-types-ai-review.md) |

| 39 | 2026-10-08 | Gitee PR !64 AI teammate review ([note 51468217](https://gitee.com/jermaine/yate/pulls/64#note_51468217_conversation_191486229); `enh/test-perf` test performance optimization three commits, issue IKJVL6, body retrieved via Gitee API): ⛔ 1 blocker (`run_shell`'s timeout-fallback second `communicate()` has no timeout, `_kill_tree` blocks infinitely when it doesn't fully kill pipe holders) + 2 improvements (`test_manual_command_selects_language` hardcodes `return_value` losing the language-routing guard; 1500-level chain walk case globally patches `Path.stat/read_text` with too large intrusion surface) | ✅ All fixed (2026-10-08, `6578714` both drain segments bounded + downgrade `proc.kill()` + `log.error` forensics + pin case (negative drill turns red); `c733fcb` language routing changed to `side_effect` capture assertion, seam narrowed to `Workspace._dir_ignores`; gate pyright 0 + 1998 passed / 9 skipped + 25 architecture + coverage 91.35%; fix performance A/B tested with zero regression) | [2026-10-08-pr64-test-perf-ai-review.md](2026-10-08-pr64-test-perf-ai-review.md) |

| 40 | 2026-10-08 | Gitee PR !64 AI teammate review **second round** ([note 51468439](https://gitee.com/jermaine/yate/pulls/64#note_51468439_conversation_191486965) conversation 191486965; same branch `enh/test-perf`, issue IKJVL6; body retrieved via Gitee API): ⚠️ 0 blockers + 3 improvements (all maintainability, risk low) — M1 drain timeout magic number `5.0` extract constant; M2 `test_shell.py`'s `0x1000` naming; M3 `test_app_manual.py`'s `pause(0.15)` coupled with `_SEARCH_DEBOUNCE_S`. Review didn't raise the first round's blocker again, nor object to the two fixes | 👀 Registered, not disposed (2026-10-08; register-only don't fix per user instruction. All three are Nit-level: M1 full-file grep confirmed literal appears 2 places (review said three, calibrated); M2 true isolated case; M3 actually 5 places and 0.15 > 0.12 margin currently holds, optional hardening not a current symptom) | [2026-10-08-pr64-test-perf-ai-review.md](2026-10-08-pr64-test-perf-ai-review.md) §5 |



---



## II. Review Rounds Master Table



Conclusions taken from each document's own records (four-dimension table, ⛔/✅ conclusion lines, item check status); "current disposition status" is annotated faithfully,

this is only document reorganization; no code changes were made to any unfixed items.



| Date | Review Scope / Target | Conclusion (Pass/Fail) | Blocker / Improvement Count | Current Disposition | Doc |

|---|---|---|---|---|---|

| (early, undated) | Historical issues registration: input flicker, stuck on non-existent filename | Pass | 0 blockers / 2 items | ✅ All fixed | [legacy-issues.md](legacy-issues.md) |

| 2026-09-16 | **Full code review (first full, whole `yate/` repo)** | ❌ Failed (10 Critical must fix) | 10 Critical / 29 Suggestion / 15 Nice-to-have | ✅ All fixed (2026-10-01 backfill: last item kitty `ctrl+digit` covered by Phase B win32-input-mode, see overview #1) | [2026-09-16-full-review.md](2026-09-16-full-review.md) |

| 2026-09-23 | Full code review (second round: atomic write / undo limit / `modified` O(n) / expected column / extension auto-load / silent except / symlink cycle) | ✅ Pass | 0 blockers / 7 items | ✅ All fixed (`05106d5` / `5190225` / `b0d154d` / `a89a720`) | [2026-09-23-full-review.md](2026-09-23-full-review.md) |

| 2026-09-23 | Invalidated items archived (recheck baseline 2026-09-23 current code) | ➖ N/A (invalidated, archive only) | 0 / 0 (3 table rows) | ⬜ Invalidated: Python 3.9 compatibility, Chinese docstring, unused imports | [2026-09-23-invalidated-items.md](2026-09-23-invalidated-items.md) |

| 2026-09-23 | Smoke scenario supplement investigation (`run --coverage` gap, `0984361`) | ✅ Pass | 0 blockers / 2 items | ✅ All fixed (P2 decision gate G2 + wave-two SP6, incl. smoke `terminal_focus_editor`) | [2026-09-23-smoke-scenarios.md](2026-09-23-smoke-scenarios.md) |

| 2026-09-23 | Incidental finding from completion popup key-release fix (Esc then in-flight worker reopens popup) | ✅ Pass | 0 blockers / 1 item | ✅ All fixed (three-state flag + 3 guards) | [2026-09-23-completion-popup-race.md](2026-09-23-completion-popup-race.md) |

| 2026-09-23 | Test mock target check (22 places / 15 different targets, after layered refactor) | ✅ Pass (no changes needed) | 0 blockers / 0 defects | ✅ Conclusion: no silent failures, `tests/` needs no changes | [2026-09-23-test-mock-audit.md](2026-09-23-test-mock-audit.md) |

| 2026-09-24 | **PR #13 review fix** (Gitee AI review, two rounds triggered) | ❌ Initial fail → ✅ Re-review pass | 2 blockers / 4 improvements (+1 incidental finding) | ✅ All fixed (9/9), gate measured all green | [2026-09-24-pr13-review.md](2026-09-24-pr13-review.md) |

| 2026-09-24 | **Full code review** (branch `issues/appprotocol-refactoring`, 54 commits / 132 files / +16655−4469) | ❌ Failed (4 reproducible Major regressions M1–M4 + 2 existing functional defects) | 0 Critical / 4 Major / 27 Minor / 12 Suggestion | 🟡 Partially pending: 42/43 fixed, 1 item ⏸ explicitly won't fix (Windows `os.replace`) | [2026-09-24-appprotocol-refactoring-review.md](2026-09-24-appprotocol-refactoring-review.md) |

| 2026-09-24 | Re-review supplement `yate/logs.py` (external review tool 2 items) | ✅ Pass (both Low) | 0 blockers / 2 items | ✅ All fixed (`warn()` stderr None silently discarded; crash/trace filename adds pid) | [2026-09-24-logs-review.md](2026-09-24-logs-review.md) |

| 2026-09-25 | Re-review supplement (external review tool 2 items, `issues/nice-to-have-enh`) | 🟡 Partially passed (1 false positive + 1 valid) | 0 blockers / 2 items | ✅ All fixed (2026-10-01 remediation: EOL write-back = ⛔ false positive archived; `HighlightProbe.doc` fixed `68ad332`) | [2026-09-25-recheck-supplement.md](2026-09-25-recheck-supplement.md) |

| 2026-09-26 | Python 3.12 upgrade migration review (branch `py-upgrade-3.12`, 4 commits) | ✅ Pass (no critical / major) | 0 blockers / 2 minor | 🟡 Partially pending: 1 fixed (`harness.py` import flattening); Gitee Go 3.12 image 👀 to be observed | [2026-09-26-py312-upgrade.md](2026-09-26-py312-upgrade.md) |

| 2026-09-26 | readonly feature review (two rounds: local self-check + Gitee PR #24) | ⛔ PR initial fail → ✅ pass after fix | 1 blocker / 13 improvements (6 self-check + 8 PR, 1 dedup) | ✅ All fixed (`8b6b1b4` / `d960a08` / `1f82fae` / `dd47be0`) | [2026-09-26-readonly-feature.md](2026-09-26-readonly-feature.md) |

| 2026-09-26 | **Full project review report** (master `faa6d75`, 5 read-only subagents + lead agent re-review) | ✅ Pass (overall 8.5/10, no fatal / severe) | 0 blockers / 6 suggestion-level | ✅ All fixed (2026-10-01 remediation round: 4 code fixes + 2 write-offs, see that doc §8) | [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md) |

| 2026-09-26 | Windows Terminal keybinding failure (Gitee Issue IKH1RA) | 🟡 Partially passed | 0 blockers / 1 item (3 sub-root-causes) | ✅ Fixed (2026-10-01 backfill: `ctrl+p` / `ctrl+/` fixed, `ctrl+1` covered by Phase B win32-input-mode; residual manual retest under PB5, see overview #6 / #10) | [2026-09-26-wt-keybinding-ikh1ra.md](2026-09-26-wt-keybinding-ikh1ra.md) |

| 2026-09-27 | logs/devtools bridge review (branch `fix/logging-tracing-wt`, 3 commits, 2 verification subagents cross-check) | ✅ Pass (no fatal / severe, all suggestion-level) | 0 blockers / 4 items | ✅ All fixed (`44972c9` / `5d3399d` / `e754b27` / `905385f`) | [2026-09-27-devtools-bridge.md](2026-09-27-devtools-bridge.md) |

| 2026-09-27 | logs/devtools bridge review (**PR #28** Gitee AI review) | ⚠️ No blockers, mergeable after optimization | 0 blockers / 3 improvements | ✅ All fixed (`c13f407`, all 3 suggestions adopted) | [2026-09-27-pr28-devtools-bridge.md](2026-09-27-pr28-devtools-bridge.md) |

| 2026-09-27 | Branch review `issues/keybinding-fix-wt` (keyproto + layered trace logging) | ✅ Pass (overall 9/10, branch mergeable quality) | 0 blockers / 2 items (1 severe + 1 suggestion) | ✅ All fixed (`b21ff37`); leftover PB5 three-terminal matrix 🔧 manual retest | [2026-09-27-keybinding-branch-review.md](2026-09-27-keybinding-branch-review.md) |

| 2026-09-27 | **Gitee PR #26** review (keybinding-fix branch, AI teammate review) | ⚠️ No blockers, mergeable after optimization | 0 blockers / 3 improvements | 🟡 Partially pending: 3 items disposed, 1 residual suggestion 👀 registered for evaluation | [2026-09-27-pr26-keybinding.md](2026-09-27-pr26-keybinding.md) |

| 2026-09-27 | tcss split implementation review (branch `enh/tcss-enh`, Issue IKINFT) | ✅ Pass (overall 93/100) | 0 blockers / 3 suggestions | ✅ All fixed (all fixed on the spot in `7e51d6b`) | [2026-09-27-tcss-split.md](2026-09-27-tcss-split.md) |

| 2026-09-27 | UI refine review (branch `enh/ui-refine`, Issue IKINF3) + **PR #29** AI review | ❌ PR #29 functional fail (1 blocker) → ✅ fixed | 1 blocker / 3 improvements (PR #29) + 2 architecture tensions | 🟡 Partially pending: blocker and improvements fixed + T1/T2 governed; 1 performance item ⏸ suspended, 1 item 📌 record retained | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |

| 2026-09-29 | **Gitee PR #35** review (vim keybinding fidelity branch, AI teammate review) | ⛔ 1 blocker (operator exclusive endpoint not clamped) → ✅ pass after fix | 1 blocker / 3 improvements | ✅ Blocker and 2 improvements fixed (`c7c7f69`); 1 item ⏸ explicitly won't fix (see overview #11) | [2026-09-29-pr35-vim-keymap.md](2026-09-29-pr35-vim-keymap.md) |

| 2026-09-29 | editor-split series review (branch `ref/editor-refactoring`, 5 commits, editor.py 1425→882 lines) | ✅ Pass (0 blockers / 0 major) | 0 blockers / 3 minor | ✅ All 3 fixed (`a4990c2` + same-day TRAE-code-review re-check `8d1fb42`) | [2026-09-29-editor-split.md](2026-09-29-editor-split.md) |

| 2026-09-29 | **Gitee PR #37** review (editor-split branch, AI teammate review) | ⚠️ No blockers, mergeable after optimization | 0 blockers / 1 improvement | ✅ Fixed (2026-10-01, `17e2804`: `read_only` exception-recovery fallback + regression case) | [2026-09-29-pr37-editor-split.md](2026-09-29-pr37-editor-split.md) |

| 2026-09-29 | **Gitee PR #38** review (vscode keymap review branch, AI teammate review) | ⚠️ No blockers, mergeable after optimization | 0 blockers / 1 improvement | ✅ Fixed (2026-10-01, `3c1cee2`: Counter assertion form, see overview #13) | [2026-09-29-pr38-vscode-keymap.md](2026-09-29-pr38-vscode-keymap.md) |

| 2026-09-30 | **Gitee PR #40** review (logs/tcss shell refactor branch, AI teammate review) | ⚠️ No blockers, mergeable after optimization | 0 blockers / 1 improvement | ✅ No changes needed (only improvement item reviewer self-assessed "keep as-is", record-only, see overview #14) | [2026-09-30-pr40-logs-tcss-shell-refactor.md](2026-09-30-pr40-logs-tcss-shell-refactor.md) |

| 2026-10-01 | **Gitee PR #39** third-round review (wiki generator + translate module, AI teammate review) | ✅ No blockers, mergeable after optimization | 0 blockers / 1 improvement | ✅ Fixed (2026-10-01, `714183b`: TOCTOU OSError downgrade + regression case, see overview #15) | [2026-10-01-pack-wiki-round3-review.md](2026-10-01-pack-wiki-round3-review.md) |

| 2026-10-02 | **Gitee PR #43** review (reviews-open-issues-fixes branch full 22 commits, AI teammate review) | ⚠️ No blockers, mergeable after optimization | 0 blockers / 3 improvements (Low×2 + Nit×1) + 2 positives | 👀 Registered for decision (improvement item 2 reviewer self-assessed current state reasonable, record-only, see overview #16) | [2026-10-02-pr43-reviews-sweep-review.md](2026-10-02-pr43-reviews-sweep-review.md) |

| 2026-10-02 | **Gitee PR #44** review (py-style-audit style normalization branch full, AI teammate review, two rounds) | ⚠️ No blockers, mergeable after optimization (first round 1 blocker → re-review downgraded to 1 improvement) | first round 1 blocker / 1 improvement → re-review 0 blockers / 1 improvement | ✅ Fixed (2026-10-02, `56815e0`: restored paired RST markers in docstring, see overview #17) | [2026-10-02-pr44-py-style-audit-review.md](2026-10-02-pr44-py-style-audit-review.md) |

| 2026-10-02 | **Gitee PR #45** review (system-clipboard integration branch, AI teammate review, three rounds) | ⚠️ No blockers (all three rounds no blockers; third round 2 items registered as won't-fix per user decision) | first round 1 improvement → second round 4 improvements (low) → third round 2 improvements (medium) | 🟡 First/second rounds fixed (`64f5eeb`: read-only guard; `ec2606e`: pending-prefix lifecycle + empty-string guard + paste zero-read symmetry); ⏸ third round won't fix (read-only contract keeps explicit raise, see overview #18) | [2026-10-02-pr45-system-clipboard-review.md](2026-10-02-pr45-system-clipboard-review.md) |

| 2026-10-02 | **Gitee PR #46** review (remove-inline-default-css branch, issue IKJHPH, AI teammate review) | ⚠️ No blockers, mergeable after optimization (risk low) | 0 blockers / 1 improvement | ✅ Improvement already fixed in branch (`5fca69b`, AnnAssign into scan; not pushed at review time); ⏸ Registered this round, no separate fix (user decision, see overview #19) | [2026-10-02-pr46-remove-inline-default-css-review.md](2026-10-02-pr46-remove-inline-default-css-review.md) |

| 2026-10-03 | **Gitee PR #47** review (diag-package-sync branch, issue IKJJFI, AI teammate review) | ⚠️ No blockers, mergeable after optimization (risk low) | 0 blockers / 2 improvements | ✅ All fixed (2026-10-03, `2696aa1` / `c9c8348` / `736c637`, see overview #20) | [2026-10-03-pr47-ai-review.md](2026-10-03-pr47-ai-review.md) |

| 2026-10-03 | **Gitee PR #49** review (diff-tool branch, issue IKJC88, AI teammate review) | ⚠️ No blockers, mergeable after optimization (risk low) | 0 blockers / 3 improvements | ⏸ Registered this round, no separate fix (2026-10-03 user decision, see overview #21) | [2026-10-03-pr49-diff-tool-ai-review.md](2026-10-03-pr49-diff-tool-ai-review.md) |

| 2026-10-03 | **Full python-code-review** (master `2c124a7` whole-repo Python, skill six-dimension framework, 7 read-only review subagents parallel + lead agent verify fixes) | ⚠️ MINOR ISSUES (0 CRITICAL, no blockers; R-19 conflicts with R10, not fixed per rule) | 0 CRITICAL / 15 WARNING / 68 SUGGESTION | ✅ All fixed (82/83, `90ad524`…`867acea`; disposition table in [python-code-review-fixes-plan.md](../documents/python-code-review-fixes-plan.md)) | [2026-10-03-python-code-review.md](2026-10-03-python-code-review.md) |

| 2026-10-03 | **Gitee PR #52 AI teammate review** (python-code-review fix branch, note 51438554, AI teammate "PR watcher") | ⚠️ No blockers, mergeable after optimization (risk low) | 0 blockers / 3 improvements | 👀 Registered for disposition (2026-10-04 registration, see overview #23) | [2026-10-03-pr52-ai-review.md](2026-10-03-pr52-ai-review.md) |

| 2026-10-03 | **Gitee PR #51 review** (path-space-handling branch, space-containing path parsing, AI teammate review) | ⚠️ No blockers, mergeable after optimization (risk low) | 0 blockers / 1 improvement | ⏸ Registered, no separate fix (2026-10-03 user decision; verification: scenario unreachable, defensive consistency) | [2026-10-03-pr51-path-space-ai-review.md](2026-10-03-pr51-path-space-ai-review.md) |

| 2026-10-03 | **PR !50 review** (wiki translation progress change, `tools/pack/wiki.py` pre-scan + rich Progress) | ⚠️ MINOR ISSUES (no blockers) | 2 major / 3 minor / 1 NTH | ✅ 2 major + 3 minor fixed (`19f44f0`); 1 NTH not adopted | [2026-10-03-wiki-translate-progress.md](2026-10-03-wiki-translate-progress.md) |

| 2026-10-04 | **syntax-langs branch review + plan implementation check + three-round fix** ([PR !53](https://gitee.com/jermaine/yate/pulls/53#note_51442774_conversation_191380732) note 51442774; `enh/syntax-langs`, issue IKJLTB, at review time 7 commits / 51 files / +2182 −223; 3 read-only review subagents + 2 rounds `code-review-expert` re-check + lead agent item-by-item re-check) | ⚠️ MINOR ISSUES (0 CRITICAL; W1/W2/W4/W5 passed, W3 acceptance not executed) | 0 CRITICAL / 5 WARNING (plan-check phase G1–G5) / several SUGGESTION (18 total by item: G1–G8 + H1–H10) | ✅ All fixed (full disposition: G1–G8 + H1–H10, 2026-10-04, three rounds: review 6 WARNING → re-check 5 actually-fixed + W2' over-coloring → comment residue and assertion hardening; gate pyright 0 + 1747 passed + 22 architecture + coverage 91.19%; see [syntax-langs-review-fixes-plan.md](../documents/syntax-langs-review-fixes-plan.md)) | [2026-10-04-syntax-langs.md](2026-10-04-syntax-langs.md) |

| 2026-10-05 | **Gitee PR !54 AI teammate review** (two rounds: [note 51443873](https://gitee.com/jermaine/yate/pulls/54#note_51443873_conversation_191386654) conversation 191386654 + [note 51445224](https://gitee.com/jermaine/yate/pulls/54#note_51445224_conversation_191392268) conversation 191392268; `enh/input-assist` input assistance, issue IKJMQ2, self-rated risk both low) | ⛔ Second round failed (1 blocker + 2 improvements) → ⚠️ Third round no blockers (2 improvements, blocker didn't reappear) | second round 1 blocker / 2 improvements; third round 0 blockers / 2 improvements | ✅ Second-round blocker and improvement 1 fixed (2026-10-05, align vim multiline semantics + `delete_backward` goes through `set_cursor`; plus 3 cases and 3 wording spots in zh/en manuals); third-round improvement 1 manually disposed by user (`6937900`); ⏸ second-round improvement 2 (G9 average baseline) registered won't-fix; 👀 third-round improvement 2 registered G9-3; VISUAL count difference registered won't-fix (see overview #25) | [2026-10-05-pr54-input-assist-ai-review.md](2026-10-05-pr54-input-assist-ai-review.md) |



| 2026-10-05 | **Gitee PR !57 AI teammate review** (two rounds: [note 51450178](https://gitee.com/jermaine/yate/pulls/57#note_51450178_conversation_191412657) conversation 191412657 + [note 51450575](https://gitee.com/jermaine/yate/pulls/57#note_51450575_conversation_191414938) conversation 191414938; `enh/smoke-test-scenarios` smoke expansion, scenarios 89 → 104; body retrieved via Gitee API, page comments collapsed) | ⛔ First round failed (1 blocker + 2 improvements) → ⚠️ Second round no blockers (1 improvement) | first round 1 blocker / 2 improvements; second round 0 blockers / 1 improvement | ✅ First-round blocker and 2 improvements all fixed (`c7099d0` split scenarios eliminating dead storage and bringing first app back under invariant coverage / `77475d8` theme expected value derived from registry / `6a95fd8` loop upper bound derived from product constant); 👀 Second-round M3 (CLI test global-state isolation asymmetry) registered for disposition, verified as potential risk not current symptom; see overview #30 and [smoke-review-fixes-plan.md](../documents/smoke-review-fixes-plan.md) | [2026-10-05-pr57-smoke-expansion-ai-review.md](2026-10-05-pr57-smoke-expansion-ai-review.md) |

| 2026-10-05 | **Full documentation review (doc-review-sweep)** (207 controlled Markdown files, excluding `.trae/rules` and `.trae/agents`; 3 read-only subagents file-parallel + lead agent item-by-item re-check + mechanical health script) | ✅ Pass (no blockers) | naming 26 / real paths 51 / broken links 22 files; semantic deviation 29 categories (README 9 + `yate/docs` 8 + wikis 12); plan status 147 files each forensically checked | ✅ Disposed (naming violations → 0, real paths → 0, broken links → 6 files only truly-broken targets remain; 147 files unified status blocks + `.trae/documents/overview.md` summary; gate pyright 0 + 1818 tests + 22 architecture + coverage 91.27%) | [2026-10-05-doc-review-sweep.md](2026-10-05-doc-review-sweep.md) |

| 2026-10-05 | **Gitee PR !56 AI teammate review** ([note 51450173](https://gitee.com/jermaine/yate/pulls/56#note_51450173_conversation_191412615) conversation 191412615; `enh/pack-wiki-parallel`, pack wiki enhancement for issue IKJPEK: ≤10 files per batch + thread pool with concurrency cap CPU×2, `error[CODE]: message` error-code system, `--jobs`/`--debug`) | ⚠️ No blockers, mergeable after optimization (risk low) | 0 blockers / 4 improvements (2 functional + 2 maintainability) | 👀 Registered, not disposed (2026-10-05; P1 manifest error code / P2 `_read_source_bytes` OSError code / P3 emitter global shutdown race / P4 `needs_translation` and `_prepare_pages` duplicated judgment) | [2026-10-05-pr56-pack-wiki-parallel-ai-review.md](2026-10-05-pr56-pack-wiki-parallel-ai-review.md) |



| 2026-10-06 | **Gitee PR !59 AI teammate review** ([note 51456136](https://gitee.com/jermaine/yate/pulls/59#note_51456136_conversation_191435254) conversation 191435254; review after `fix/pack-wiki-progress-refresh` merged master, issue IKJPEK; body retrieved via Gitee API, page comments collapsed) | ❌ Bot self-rated failed (functional 1 blocker + maintainability 3 improvements) → ✅ Lead agent re-check: 0 blockers (false positive) + 3 improvements fixed | 1 blocker / 3 improvements | ✅ 3 improvements fixed (`6f036cd` + `23f536a`: `_terminate` bounded wait, note merged into failure message / entry drain adds `highlight=False` and AST guard / `feeder.join` comment made accurate; first version silently threw `TypeError` because parallel suite's stubs didn't sync signatures, full suite still green, assertion added by `23f536a`); ⛔ blocker judged false positive via stdlib source + slow real-subprocess probe, switched to new pin case to lock behavior; see overview #33 and [pr59-pack-wiki-refresh-review-fixes-plan.md](../documents/pr59-pack-wiki-refresh-review-fixes-plan.md) | [2026-10-06-pr59-pack-wiki-refresh-ai-review.md](2026-10-06-pr59-pack-wiki-refresh-ai-review.md) |

| 2026-10-06 | **Gitee PR !59 AI teammate review (second round)** ([note 51457690](https://gitee.com/jermaine/yate/pulls/59#note_51457690_conversation_191441088) conversation 191441088; same branch, issue IKJPEK; triggered by comment note 51457689, body retrieved via Gitee API) | ⚠️ No blockers, mergeable after optimization (risk low) | 0 blockers / 3 improvements (1 functional + 2 maintainability) | 👀 Registered, not disposed (2026-10-06; register-only don't fix per user instruction. M1 phenomenon true (`wiki.py:672-674` discards `_terminate` return value, while the timeout path `:665-667` has it), but "append to exception info" and "go through queue" both conflict with `raise` propagation-interruption semantics and R-05's "must write directly after drain" invariant; M2 true (guard nails function name/variable name/literal/method name/occurrence count), "change behavior test" contradicts the case's own argument, and the accompanying behavior case also takes attributes by name; M3 true and confirmed by full-repo scan as isolated case, Nit-level) | [2026-10-06-pr59-round2-ai-review.md](2026-10-06-pr59-round2-ai-review.md) |

| 2026-10-07 | **Full repository architecture and structure review** (master; user-specified five dimensions: overall architecture / structural clarity / extensibility / reasonableness / normativeness; 3 read-only exploration subagents parallel partition deep review + lead agent independently re-checking all majors) | ✅ Pass (overall 8.5/10) | 0 Critical / 8 Major / 9 Minor / 3 Suggestion (A1–A20) | ✅ Disposed (2026-10-07, branch `ref/repo-audit-fixes`: plan + 12 sub-plans + 16 commits, A1–A11, A13–A18, A20 landed / A12, A19 registered; gate pyright 0 + full 0 failures + coverage 91.42%; execution records and deviations in [repo-audit-fixes-plan.md](../documents/repo-audit-fixes-plan.md) §11) | [2026-10-07-repo-architecture-audit.md](2026-10-07-repo-architecture-audit.md) |

| 2026-10-07 | **Gitee PR !61 AI teammate review** ([note 51464779](https://gitee.com/jermaine/yate/pulls/61#note_51464779_conversation_191468771) conversation 191468771; `ref/repo-audit-fixes` audit-fix branch full 94 files, body retrieved via Gitee API) | ⚠️ No blockers, mergeable after optimization (risk low) | 0 blockers / 1 improvement (maintainability) | ✅ Fixed (adopted option two: `SET_APPLY.get()` runtime fallback + `internal error` warn + regression case; didn't adopt import-time assertion, `assert` stripped by `-O` and fail-fast excessive, see overview #36) | [2026-10-07-pr61-audit-fixes-ai-review.md](2026-10-07-pr61-audit-fixes-ai-review.md) |

| 2026-10-07 | **Smoke existing-failure fix** (byproduct of issue IKJUWP callback-aliasing branch `ref/callable-aliases` review; `set_options_matrix / keymap_warned`, constantly failing since `8b529d4`) | ✅ Fixed (product behavior correct, test assertion stale) | 1 stale assertion | ✅ Fixed (assertion follows `SET_OPTION_INDEX["keymap"].invalid_message`, no longer nails literal; gate pyright 0 + smoke 102/102 scenarios, 1236/1236 checks + full pytest green; root cause and broader implications are in the record) | [2026-10-07-smoke-set-options-matrix.md](2026-10-07-smoke-set-options-matrix.md) |

| 2026-10-07 | **Gitee PR !62 AI teammate review** ([note 51465923](https://gitee.com/jermaine/yate/pulls/62#note_51465923_conversation_191474743) conversation 191474743; `ref/callable-aliases` callback-aliasing 6 commits, issue IKJUWP, body retrieved via Gitee API) | ⚠️ No blockers, mergeable after optimization (risk low) | 0 blockers / 2 improvements (both maintainability) | ✅ 2 improvements fixed (M1 string heuristic limited to annotation branch, M2 adds `ast.Tuple` / `ast.List` recursion; negative drills 7 violation types all blocked + 4 allowed types zero false positives; gate pyright 0 + 1996 passed / 9 skipped + 25 architecture + coverage 91.44% + smoke 102/102; see overview #38) | [2026-10-07-pr62-alias-types-ai-review.md](2026-10-07-pr62-alias-types-ai-review.md) |

| 2026-10-08 | **Gitee PR !64 AI teammate review** ([note 51468217](https://gitee.com/jermaine/yate/pulls/64#note_51468217_conversation_191486229); `enh/test-perf` test performance optimization three commits, issue IKJVL6, body retrieved via Gitee API) | ⛔ Failed (1 blocker + 2 improvements, risk medium) | 1 blocker / 2 improvements | ✅ All fixed (`6578714` bounded drain + pin case; `c733fcb` language routing capture + seam narrowed; gate pyright 0 + 1998 passed / 9 skipped + 25 architecture + coverage 91.35%; see overview #39) | [2026-10-08-pr64-test-perf-ai-review.md](2026-10-08-pr64-test-perf-ai-review.md) |

| 2026-10-08 | **Gitee PR !64 AI teammate review (second round)** ([note 51468439](https://gitee.com/jermaine/yate/pulls/64#note_51468439_conversation_191486965) conversation 191486965; same branch `enh/test-perf`, issue IKJVL6; body retrieved via Gitee API) | ⚠️ No blockers, mergeable after optimization (risk low) | 0 blockers / 3 improvements (all maintainability) | 👀 Registered, not disposed (2026-10-08; register-only don't fix per user instruction, three items verified see overview #40. Registration merged into original doc §5, not a separate file) | [2026-10-08-pr64-test-perf-ai-review.md](2026-10-08-pr64-test-perf-ai-review.md) |



**Status legend**: ✅ All fixed ｜ 🟡 Partially pending ｜ ⬜ Invalidated ｜ ➖ N/A



---



## III. Appendix A: Original `review.md` Section → New File Mapping Table



| Original `review.md` section (top-level `##`) | Original line range | New file |

|---|---|---|

| `# yate Code Review` (file title) | 1 | This file (index title) |

| `## 历史问题` | 3–6 | `legacy-issues.md` |

| `## 日志/devtools 桥接评审（fix/logging-tracing-wt）— 2026-09-27`（首次，分支评审） | 8–57 | `2026-09-27-devtools-bridge.md` |

| `## 日志/devtools 桥接评审（fix/logging-tracing-wt）— 2026-09-27`（第二节，PR #28 AI 审查） | 61–97 | `2026-09-27-pr28-devtools-bridge.md` |

| `## Windows Terminal 键位失效（IKH1RA）— 2026-09-26` | 101–123 | `2026-09-26-wt-keybinding-ikh1ra.md` |

| `## 全量代码审查 — 2026-09-16`（含 Critical / Suggestion / Nice-to-have 三个子节） | 126–426 | `2026-09-16-full-review.md` |

| `## 全量代码审查 — 2026-09-23` | 428–448 | `2026-09-23-full-review.md` |

| `## 已失效条目` | 451–461 | `2026-09-23-invalidated-items.md` |

| `## 冒烟补场景调查 — 2026-09-23` | 464–483 | `2026-09-23-smoke-scenarios.md` |

| `## 补全弹窗按键放行修复的附带发现 — 2026-09-23` | 487–503 | `2026-09-23-completion-popup-race.md` |

| `## 测试 mock 目标核对 — 2026-09-23` | 507–532 | `2026-09-23-test-mock-audit.md` |

| `## PR #13 审查修复 — 2026-09-24` | 536–601 | `2026-09-24-pr13-review.md` |

| `## 全量代码审查 — 2026-09-24（issues/appprotocol-refactoring 分支）` | 605–984 | `2026-09-24-appprotocol-refactoring-review.md` |

| `## 复审补充（logs.py）— 2026-09-24` | 988–1010 | `2026-09-24-logs-review.md` |

| `## 复审补充 — 2026-09-25` | 1014–1058 | `2026-09-25-recheck-supplement.md` |

| `## Python 3.12 升级迁移审查 — 2026-09-26` | 1062–1123 | `2026-09-26-py312-upgrade.md` |

| `## readonly feature 评审（两轮）— 2026-09-26` | 1127–1235 | `2026-09-26-readonly-feature.md` |

| `## Gitee PR #26 评审（键位修复分支）— 2026-09-27` | 1237–1283 | `2026-09-27-pr26-keybinding.md` |



**Original standalone file renames:**



| Original file (`.trae/issues/`) | New file (`.trae/reviews/`) |

|---|---|

| `review_20260926.md` | `2026-09-26-full-project-review.md` |

| `review_20260927.md` | `2026-09-27-tcss-split.md` |

| `review_keybinding_20260927.md` | `2026-09-27-keybinding-branch-review.md` |

| `review_ui_refine_20260927.md` | `2026-09-27-ui-refine.md` |



---



## IV. Appendix B: Legacy Issues (Requires Lead Agent Decision)



1. **`legacy-issues.md` has no date**: The original `## 历史问题` section records no date (two early UX issues,

   predating the 2026-09-16 first full review), so it was not named with the `YYYY-MM-DD-` prefix.

   **(2026-09-29 decision: keep as-is** — filename retains `legacy-issues.md` without date prefix**)**.

2. ~~Three references in the repo still point to the old path `.trae/issues/review.md`~~

   **(2026-09-29 fixed**: all three changed to point to `.trae/reviews/2026-09-24-pr13-review.md`,

   using `tools/changelog/zh_overrides.json` as source, modified and regenerated all four changelog targets,

   `python -m tools.changelog check` passed; meanwhile per the d66ace9 convention backfilled the newly-appeared post-merge

   8 commits' Chinese summaries, untranslated 112 → 104, the remainder are all backlog before v0.2.6**)**:

   - `CHANGELOG.zh.md` (regenerated)

   - `yate/resources/changelog.zh.md` (regenerated)

   - `tools/changelog/zh_overrides.json` (source)

3. **Same-day same-name sections**: In the original `review.md`, "日志/devtools 桥接评审（fix/logging-tracing-wt）— 2026-09-27"

   appears twice with identical titles (the former a branch review, the latter PR #28 AI review); when splitting, distinguished by content into

   `-devtools-bridge` and `-pr28-devtools-bridge`, two files, not merged.
