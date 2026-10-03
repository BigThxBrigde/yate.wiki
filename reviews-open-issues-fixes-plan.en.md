# reviews-open-issues-fixes-plan (Verification and remediation of unclosed issues in reviews)

> Source: Gitee Issue [IKJFMO](https://gitee.com/jermaine/yate/issues/IKJFMO)

> "Fix all issues listed in the review documents under `.trae/reviews/`: 1. First verify whether each still exists, has already been fixed, or is invalid (caused by subsequent code changes and refactors); 2. Fix the issues that do exist."

> Verification baseline: current code as of 2026-10-01. Index baseline: `.trae/reviews/README.md` §一 (15 unclosed items) + `legacy-issues.md` (3 trade-off items registered on 2026-10-01).



## 一、Goals and Non-Goals



**Goals**



1. Verify the current status of each of the 15 unclosed items in README §一 one by one (still exists / already fixed by subsequent refactor / disposition decision still valid);

2. Fix the items that remain valid after verification (7 groups of code fixes, see §三 F1–F7);

3. Backfill the disposition status in each review document and the README index, restoring the index to "no unverified items".



**Non-Goals**



- `ctrl+1` Phase B self-built input channel (win-keybinding-plan.md, feature-level effort, scheduled separately);

- PB5 three-terminal matrix manual retest (requires real devices, not a code item);

- Gitee Go 3.12 pipeline live test (requires Gitee infrastructure trigger, not a local code item);

- The 3 trade-off items in `legacy-issues.md` registered on 2026-10-01 (the document itself states "not fixed currently; re-evaluate when trigger conditions appear");

- Reopening items marked ⏸ no-fix / 📌 keep-for-record (verification confirmed the disposition basis still holds, maintaining the original decision).



## 二、Verification Conclusion Summary



### 2.1 Fix Category (🔧, still valid after verification → fixed this round)



| # | Source | Issue | Verification Evidence (2026-10-01) | Fix |
|---|---|---|---|---|
| F1 | 2026-09-26-full-project-review #1 | ConPTY handle cross-thread close race | `pty_proc.py:600` `write` reads `_in_write` without lock; `:608` `resize` reads `_hpc` without lock (`_hpc_lock` only used in `_close_pty:565`); `:623` `close` closes `_in_write`/`_out_read` without lock — all TOCTOU windows still present | F1 |
| F2 | Same #2 | Silent residual exceptions in completion worker | `manager.py:443` try only catches `LspError/OSError/CancelledError`; `:445-453` `_unwrap_completion`/`_parse_completion_item` are outside the try, so malformed-response exceptions propagate via `_worker` (`completion.py:165` has no try/except) and are suppressed by `exit_on_error=False` | F2 |
| F3 | Same #3 | No log on highlight degradation | Partially improved: `languages.py:151/161` already have `log.debug` (visible in trace mode); but the warning-level + per-language dedup required by the review is not done — normal sessions still have no awareness | F3 |
| F4 | Same #4 | Extension setup half-registration | `extensions.py:419-430` teardown only catches successfully-registered hooks; no registry rollback exists — per the review's "lowest-cost approach", landed via contract documentation | F4 |
| F5 | 2026-09-29-pr37 #1 | `_submit_save_as` read_only restore has no fallback | `document_flows.py:332-340` restore only in the `except (OSError, UnicodeError)` branch; unexpected exceptions (e.g. `set_root`/`refresh_tree` raising) leave the flag in an unlocked residual state | F5 |
| F6 | 2026-09-29-pr38 #1 | Duplicate raw key assertion has no diagnostic info | `test_vsc_keymap.py:24` is still `assert len(keys) == len(set(keys))` | F6 |
| F7 | 2026-10-01-pack-wiki #2 | `_collect_bilingual` TOCTOU | `wiki.py:170` `exists()` check during collection; `:523-524` `run()` calls `read_bytes()` directly with no OSError fallback | F7 |
| F8 | 2026-09-25-recheck #2 | `HighlightProbe.doc` overly broad type | `editor_view/editor.py:65` `doc: object`; `:152` `_hl_doc: object = None` neither tightened | F8 |



### 2.2 Already Fixed by Subsequent Refactor (written off after verification, no code change)



| # | Source | Issue | Write-off Evidence |
|---|---|---|---|
| — | 2026-09-26-full-project-review #5 | `editor.py` assembly overload (1323 lines) | After editor-split, `editor.py` is 822 lines; assembly split into module-level factories `_build_models`/`_build_widgets`/`_build_pane_stack`, `_build_models` docstring self-evidences (`editor.py:73` "Module-level factory (review 20260926 #5)") |
| — | Same #6 | Weak assertions on failure paths | `test_app_textual.py:3931-3956` `:wq` failure asserts `is_running` + `doc.modified` + text preserved + `"save failed"` message; `:4095`/`:4135` additionally assert unsaved/save failed messages; `test_action_table.py:163-199` covers cut/copy with/without selection both branches |



### 2.3 Maintain Original Disposition (verification confirms basis still holds, no code change)



| # | Mark | Verification Conclusion |
|---|---|---|
| 2026-09-16 # (kitty ctrl+digit) | ⏸ | `vsc.py:110` still binds `<ctrl-1>`; physical-layer fix depends on Phase B, maintain deferral |
| 2026-09-24 # (Windows `os.replace`) | ⏸ | `document.py:235` implementation unchanged, error-path safety trade-off unchanged |
| 2026-09-26-py312 (Gitee Go 3.12 image) | 👀 | `.workflow/test.yml` exists, whether it runs is on Gitee's side, maintain observation |
| 2026-09-27-pr26 (input thread broad except residual suggestion) | 👀 | Crash root cause already fixed (`b21ff37`); residual suggestion and the tension with stock-replica baseline still present, maintain "pending alignment with upstream" assessment |
| 2026-09-27-ui-refine (explorer theme switch full refresh) | ⏸ | `explorer.py:297-313` `_apply_theme` still calls `refresh_tree()`; already converged to component self-ownership (R13), maintain suspension on performance grounds |
| 2026-09-27-ui-refine (scrollbars replica upstream) | 📌 | `tests/test_scrollbars.py` in place, keep record |
| 2026-09-27-keybinding (PB5 three-terminal manual retest) | 🔧 | Manual item, not completable this round |
| 2026-09-29-pr35 (unbounded pair scan) | ⏸ | Bound to the unbounded-scan semantics of approved deviation #8, maintain no-fix |
| 2026-09-30-pr40 (handler factory defined inline) | ⏸ | `logs.py:674` still factory-internal class (textual lazy-load constraint), maintain no-fix |



## 三、Step-by-Step Implementation Plan



Branch: `fix/reviews-open-issues` (from master).



```mermaid

flowchart LR

    subgraph L0["L0 leaves"]

        F1["F1 pty_proc handle lock"]

        F3["F3 languages degradation warning"]

    end

    subgraph L2L3["L2/L3 components and flows"]

        F8["F8 HighlightProbe type"]

        F5["F5 save_as fallback"]

        F2["F2 completion parse guard"]

        F4["F4 extension contract doc"]

    end

    subgraph TOOLS["tools/tests"]

        F6["F6 vsc assertion diagnostic"]

        F7["F7 wiki TOCTOU"]

    end

    G["Full gate<br/>pyright + pytest + architecture"] --> D["Backfill review docs + README index"]

    F1 --> G

    F2 --> G

    F3 --> G

    F4 --> G

    F5 --> G

    F6 --> G

    F7 --> G

    F8 --> G

```



### F1 Unified ConPTY Handle Lock (P1)



- **Input**: review suggestion "extend `_hpc_lock` to cover `_in_write`/`_out_read`; write/resize/close uniformly hold the lock, snapshot-then-null-check-then-call inside the lock".

- **Files changed**: `yate/editor_term/pty_proc.py`, `tests/test_pty_proc.py` (+2 cases).

- **Approach**: change `_hpc_lock` from `Lock` to `RLock` (`close` → `_close_pty` has nested acquisition) and rename to `_handle_lock`;

  `write`/`resize`/`close` snapshot the handle into a local variable inside the lock before null-checking and calling; `read_loop` snapshots

  `_out_read` every iteration under the lock (the blocking ReadFile cannot hold the lock — an inherent Windows limitation, noted in comments); `_start` failure-cleanup path executes

  during the no-thread-started period, so no lock needed.

- **Output**: exit race window narrowed to a single residual of "handle closed after snapshot" (handle-reuse-class undefined behavior removed from the main path).

- **Acceptance**: `python -m pytest tests/test_pty_proc.py -q` all green; add

  `test_write_after_close_is_noop` / `test_resize_after_close_is_noop`.



### F2 Completion Parse Exception Guard (P1)



- **Files changed**: `yate/editor_lsp/manager.py`, `tests/test_lsp.py` (+1 case).

- **Approach**: wrap the parse section of `request_completion` (`_unwrap_completion` / `_parse_completion_item` loop)

  in `try/except Exception` (`noqa: BLE001` + `log.exception`, reason: a malformed server response must not blow up the

  completion worker) → `return []`. Choose the manager side rather than wrapping all of `_worker`: pinpoint "server response parsing",

  without masking real defects in the rest of `_worker` (review's two options take the narrow one).

- **Acceptance**: new case — forge raw that makes parsing raise → `request_completion` returns `[]` without raising.



### F3 Highlight Degradation Warning Once (P1)



- **Files changed**: `yate/editor_syntax/ts_backend/languages.py`, `tests/test_syntax_engine.py` (+1 case).

- **Approach**: module-level `_DEGRADED_WARNED: set[str]`; the two failure paths in `_load_builtin` changed to

  emit `log.warning` on first occurrence (deduped), and remove from the set on successful load (allowing re-warning next failure); keep existing debug lines.

- **Acceptance**: caplog asserts first warning, no duplicate on second, re-warning possible after recovery.



### F4 Extension Half-Registration Contract Documentation (P2, lowest-cost option)



- **Files changed**: `yate/services/extensions.py` (module docstring), `yate/docs/extensions.en.md`,

  `yate/docs/extensions.zh.md` (bilingual sync, doc-conventions §三).

- **Approach**: state the contract explicitly — "when `setup` raises midway, actions/commands registered before the raise are not guaranteed to be reclaimed;

  extension authors should complete potentially-failing pre-checks before registering all capabilities". Do not implement registry snapshot/rollback

  (review's thorough option, high cost, narrow trigger surface).



### F5 save_as read_only Fallback Restore (Low)



- **Files changed**: `yate/document_flows.py`, corresponding test file (+1 case).

- **Approach**: `_submit_save_as` adds a `saved` flag + `finally`: `if locked and not saved: buf.read_only = True`;

  message branches unchanged; docstring records the contract (success keeps unlocked = vim `:sav` semantics, any failure restores locked).

- **Acceptance**: monkeypatch `doc.save` to raise `RuntimeError` → assert `read_only` restored to `True`.



### F6 Duplicate Raw Key Assertion Diagnostic (Low)



- **Files changed**: `tests/test_vsc_keymap.py`.

- **Approach**: per the review's given form, change to `Counter`, naming the duplicate key on failure; passing state unchanged.



### F7 wiki TOCTOU Fallback (Low)



- **Files changed**: `tools/pack/wiki.py`, `tests/test_pack_wiki.py` (+1 case).

- **Approach**: `run()` reading `page.en_source.read_bytes()` wrapped in `try/except OSError` → follows the translation path on a missing page (review's exact fix); test covers "en source deleted after collection → run() does not crash".



### F8 HighlightProbe Precise Type (Low)



- **Files changed**: `yate/editor_view/editor.py`.

- **Approach**: `doc: object` → `doc: Document | None`; `_hl_doc: object = None` →

  `Document | None = None`. **Deviation record**: the review text says the probe field "may be written as `Document`, no need for

  Optional", but its premise requires `_hl_doc` to be non-null first — `highlight_probe()` can be called at any time

  (including the None state before the first pass), and under pyright strict `Document | None` is the honest, zero-diagnostic form,

  still far more precise than `object`; identity-assertion cases unaffected.



### Wrap-up



1. Full gate: `python -m pyright yate/ tests/ tools/` zero diagnostics;

   `python -m pytest tests/ -q` all green; `python -m pytest tests/test_architecture.py -q` 22 cases pass.

2. Backfill docs: `2026-09-25-recheck-supplement.md` (F8 checked), `2026-09-26-full-project-review.md`

   (F1–F4 disposition + #5/#6 write-off evidence), `2026-09-29-pr37-editor-split.md` (F5),

   `2026-09-29-pr38-vscode-keymap.md` (F6), `2026-10-01-pack-wiki-round3-review.md` (F7),

   `README.md` §一/§二 table status sync.

3. Commit (English conventional commit, `fix(reviews): ...` or multiple topic-separated commits).



## 四、Alternatives and Rejection Rationale



| Decision Point | Alternative | Rejection Rationale |
|---|---|---|
| F2 location | wrap all of `_worker` in except (review option A) | broad fallback would mask real defects in `_show_items`/state machine; the manager parse section is the only known malformed source, narrow capture is more observable |
| F8 probe.doc | `doc: Document` + narrow assert inside `highlight_probe` | probe can legitimately return a None-state snapshot before the first pass; assert would turn a legal call into a crash |
| F1 scope | long-term suggestion #3: ctypes handle-convergence RAII class | large refactor, beyond this round's "fix review items" scope; lock unification already removes the main TOCTOU, RAII left as long-term optimization |
| F4 approach | ExtensionContext registration snapshot/rollback (review thorough option) | narrow trigger surface (user setup raising midway), intrusive to registry; lowest-cost documentation satisfies the review suggestion |
| Scope | incidentally do ctrl+1 Phase B | feature-level engineering (win-keybinding-plan.md already a dedicated plan); mixing into the fix round would inflate risk |



## 五、Risks and Rollback



| Risk | Mitigation | Rollback |
|---|---|---|
| pty_proc concurrency change introduces regression | single-thread semantics unchanged (RLock no contention difference); `test_pty_proc.py` 624 lines existing coverage + 2 new cases; manual terminal-panel smoke test | revert single commit |
| manager broad except masks bug | `log.exception` fully logs trace (checkable with YATE_TRACE=1); returning `[]` is semantically consistent with the existing LspError path | revert single commit |
| languages warning noise | per-language dedup + reset on success, at most once per language | revert single commit |
| doc backfill omission | §三 wrap-up checklist verifies README §一 15 lines item by item | docs can be fixed independently |



## 六、Acceptance Commands (PowerShell)



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/test_pty_proc.py tests/test_lsp.py tests/test_syntax_engine.py tests/test_vsc_keymap.py tests/test_pack_wiki.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

```



## 七、Implementation Result Backfill (wrap-up 2026-10-01)



### 7.1 Commit List (branch `fix/reviews-open-issues-fixes`, worktree `../yate-reviews-open-issues-fixes`)



| Commit | Content | Corresponding Item |
|---|---|---|
| `c52ebe0` | docs(plans): this plan document | process |
| `55e1055` | fix(term): unify ConPTY handle access under single lock (`_handle_lock` RLock + snapshot-under-lock) | F1 |
| `9c8bd3a` | fix(lsp): completion parse exception guard (`log.exception` + return `[]`) | F2 |
| `aece343` | fix(syntax): tree-sitter degradation warning once per language (`_warn_degraded_once`) | F3 |
| `17e2804` | fix(flows): save_as restores read_only on any failure (saved flag + finally) | F5 |
| `3c1cee2` | test(keymaps): vsc duplicate raw key assertion names the key (Counter form) | F6 |
| `714183b` | fix(tools): no crash when en source deleted after collection (OSError degrade-to-translation path) + regression case | F7 |
| `68ad332` | refactor(view): HighlightProbe doc type tightened | F8 |
| `962666c` | docs(extensions): half-registration contract (module docstring + bilingual manual sync) | F4 |
| `f490e28` | test(pty): ConPTY fake annotation-ized (pyright blocker cleared) | review-iteration blocker |
| `e3c7105` | docs(pty): handle-lock comment made accurate + held-lock blocking-point note | review-iteration minor |
| `ddfb18e` | fix(syntax): blocked build branch warning once + regression case | review-iteration minor |
| `144931b` | docs(reviews): five-item closure write-off backfill (README + 5 review docs) | wrap-up backfill |
| `c27be65` | docs(plans): this section's implementation result backfill | wrap-up backfill |
| `1394ff2` | fix(term): spawn holds `_handle_lock` throughout (review round-2 issue 1, handle publish under lock + deep recorder case) | review round-2 |



### 7.2 Gate Measurements (wrap-up, executed by main agent personally, all exit codes 0)



| Gate | Result |
|---|---|
| `pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations |
| `pytest tests/ -q` | all green (exit 0) |
| `pytest tests/test_architecture.py -q` | 22 passed |
| `pytest tests --cov=yate --cov-branch --cov-fail-under=75` | coverage **90.78%** (threshold 75) |
| `tools.smoke_test run` | **89/89** scenarios, 932/932 checks passed |



### 7.3 Plan Deviation Record



1. **Process correction (first half of execution)**: the task initially began editing directly in the main repo without first creating a worktree;

   after the user pointed this out, remediated per task-orchestration — stash task changes → recreate

   worktree `../yate-reviews-open-issues-fixes` (branch `fix/reviews-open-issues-fixes`)

   → rebuild sandbox venv and self-verify (`yate.__file__` points to the worktree) → commit step by step.

   F1 (`55e1055`) was implemented before the process correction, completed personally by the main agent; the rest were dispatched via plan-executor scripts.

2. **F8 type form**: review text suggested `Document`; in practice the probe can be called before the first pass,

   and the precise form that yields zero pyright strict diagnostics is `Document | None` (`68ad332`); basis see

   the same row in §四 alternatives table.

3. **F3 blocked branch (review-iteration hardening)**: the initial version only covered the builtin load-failure path;

   code-review noted the `_BLOCKED_TS` branch was still silent, added `ddfb18e`

   (`_warn_degraded_once` + `test_resolve_blocked_build_warns_once_per_language`).

4. **Review-iteration blocker (test fake annotation)**: 5 lambda assignments in F1's new cases

   `impl._kernel32[...]` (`dict[str, Any]`) caused 21 pyright errors; `f490e28`

   changed them to fully-annotated local functions; `_COORD` is a Windows-only private name, and a module-level import on the POSIX leg would ImportError, so a shape-mirroring class `_FakeCoord` is used (`c_short` isomorphic,

   runtime behavior identical), explicitly reported by plan-executor and reviewed/adopted by the main agent.

5. **F2 fix location**: per §四 alternatives table, adopted the narrow capture (manager parse section) rather than review option A

   (wrap all of `_worker` in except), rationale same as the alternatives table.

6. **Review round-2 (TRAE-code-review, user-initiated)**: 5 candidates cross-adjudicated by 2 parallel verification agents,

   4 judged false positive / established trade-off (held-lock blocking call = UI thread serial, no deadlock;

   F2 broad except = recorded trade-off; degradation warning = F3 design goal; wiki disk-write not degrading =

   more correct than the review's literal suggestion); 1 confirmed valid — `spawn()` publishing the handle from the worker thread

   without holding the lock means close-during-spawn would leak the ConPTY and child process, and the lock-comment guard surface did not match reality.

   Fixed `1394ff2`: spawn holds the lock throughout (same-thread RLock reentry on failure path),

   close/terminate naturally serialize after spawn, leak impossible; added

   `test_conpty_spawn_holds_the_handle_lock` (deep recorder) to pin the invariant.
