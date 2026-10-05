# reviews-open-issues-fixes-plan (Verification and Fixing of Open Issues from reviews)

> **Implementation status**: ✅ Implemented — Full verification on 2026-10-05: document self-description is consistent with the code artifacts.

> "Fix all issues listed in each review document under `.trae/reviews/`: 1. First verify whether they still exist, have already been fixed, or are invalid (caused by subsequent code changes and refactoring); 2. Fix the issues that still exist."

> Verification baseline: current code as of 2026-10-01. Index baseline: `.trae/reviews/README.md` §1 (15 open items) + `legacy-issues.md` (3 trade-off items registered on 2026-10-01).

## I. Goals and Non-Goals

**Goals**

1. Verify the current status of each of the 15 open items in README §1 (still exists / fixed by subsequent refactoring / disposition decision still valid);
2. Fix the items that remain valid after verification (7 groups of code fixes, see §III F1–F7);
3. Backfill the disposition status in each review document and the README index so the index returns to "no unverified items".

**Non-Goals**

- `ctrl+1` Phase B self-built input channel (win-keybinding-plan.md, feature-level effort, scheduled separately);
- PB5 three-terminal matrix manual retest (requires real devices, not a code item);
- Gitee Go 3.12 pipeline live test (requires Gitee infrastructure to trigger, not a local code item);
- The 3 trade-off items registered on 2026-10-01 in `legacy-issues.md` (the document itself states "not fixed for now, re-evaluate when triggering conditions appear");
- Reversing items marked ⏸ won't-fix / 📌 keep-for-record (after verification the disposition basis remains valid, so the original decision stands).

## II. Verification Summary Table

### 2.1 Fix Category (🔧, still valid after verification → fixed this round)

| # | Source | Issue | Verification evidence (2026-10-01) | Fix |
|---|---|---|---|---|
| F1 | 2026-09-26-full-project-review #1 | ConPTY handle cross-thread close race | `pty_proc.py:600` `write` reads `_in_write` without lock; `:608` `resize` reads `_hpc` without lock (`_hpc_lock` only used in `_close_pty:565`); `:623` `close` closes `_in_write`/`_out_read` without lock — all TOCTOU windows still present | F1 |
| F2 | Same #2 | Remaining worker exception silently swallowed | `manager.py:443` try only catches `LspError/OSError/CancelledError`; `:445-453` `_unwrap_completion`/`_parse_completion_item` are outside the try, malformed-response exceptions propagate through `_worker` (`completion.py:165` has no try/except) and are suppressed by `exit_on_error=False` | F2 |
| F3 | Same #3 | Highlight downgrade has zero logging | Partially improved: `languages.py:151/161` already have `log.debug` (visible in trace mode); but the warning-level + per-language deduplication required by the review is not done — normal sessions still have no visibility | F3 |
| F4 | Same #4 | Extension setup half-registration | `extensions.py:419-430` teardown only captures successfully registered hooks; registry rollback does not exist — per the review's "lowest-cost approach", landed as a contract documented in docs | F4 |
| F5 | 2026-09-29-pr37 #1 | `_submit_save_as` read_only restore has no fallback | `document_flows.py:332-340` restore only in `except (OSError, UnicodeError)` branch; unexpected exceptions (e.g. `set_root`/`refresh_tree` throwing) leave the flag in a residual unlocked state | F5 |
| F6 | 2026-09-29-pr38 #1 | Duplicate raw key assertion has no diagnostic info | `test_vsc_keymap.py:24` still `assert len(keys) == len(set(keys))` | F6 |
| F7 | 2026-10-01-pack-wiki #2 | `_collect_bilingual` TOCTOU | `wiki.py:170` collection-phase `exists()` check; `:523-524` `run()` directly calls `read_bytes()` with no OSError fallback | F7 |
| F8 | 2026-09-25-recheck #2 | `HighlightProbe.doc` broad type | `editor_view/editor.py:65` `doc: object`; `:152` `_hl_doc: object = None` both not narrowed | F8 |

### 2.2 Fixed by Subsequent Refactoring (verified and closed, no further code change)

| # | Source | Issue | Closure evidence |
|---|---|---|---|
| — | 2026-09-26-full-project-review #5 | `editor.py` assembly overload (1323 lines) | After editor-split, `editor.py` is 822 lines; assembly split into module-level factories `_build_models`/`_build_widgets`/`_build_pane_stack`, `_build_models` docstring self-evidences (`editor.py:73` "Module-level factory (review 20260926 #5)") |
| — | Same #6 | Weak assertions on failure paths | `test_app_textual.py:3931-3956` `:wq` failure asserts `is_running` + `doc.modified` + text retained + `"save failed"` message; `:4095`/`:4135` additionally assert unsaved/save failed messages; `test_action_table.py:163-199` covers cut/copy both with-selection and without-selection branches |

### 2.3 Original Disposition Maintained (verification basis still valid, no code change)

| # | Marker | Verification conclusion |
|---|---|---|
| 2026-09-16 # (kitty ctrl+digit) | ⏸ | `vsc.py:110` still binds `<ctrl-1>`; physical-layer fix depends on Phase B, maintain deferral |
| 2026-09-24 # (Windows `os.replace`) | ⏸ | `document.py:235` implementation unchanged, error-path safety trade-off unchanged |
| 2026-09-26-py312 (Gitee Go 3.12 image) | 👀 | `.workflow/test.yml` exists; whether it runs belongs to Gitee side, maintain observation |
| 2026-09-27-pr26 (input thread broad except residual suggestion) | 👀 | Crash root cause fixed (`b21ff37`); residual suggestion and stock-replication baseline tension still present, maintain "pending upstream alignment" assessment |
| 2026-09-27-ui-refine (explorer theme switch full refresh) | ⏸ | `explorer.py:297-313` `_apply_theme` still calls `refresh_tree()`; converged to component self-management (R13), performance decision maintains suspension |
| 2026-09-27-ui-refine (scrollbars replicating upstream) | 📌 | `tests/test_scrollbars.py` in place, record retained |
| 2026-09-27-keybinding (PB5 three-terminal manual retest) | 🔧 | Manual item, cannot be completed this round |
| 2026-09-29-pr35 (unbounded pair scanning) | ⏸ | Bound to the unbounded-scan semantics of approved deviation #8, maintain won't-fix |
| 2026-09-30-pr40 (handler factory inner-defined) | ⏸ | `logs.py:674` still factory-inner class (textual lazy-load constraint), maintain won't-fix |

## III. Step-by-Step Implementation Plan

Branch: `fix/reviews-open-issues` (from master).

```mermaid

flowchart LR

    subgraph L0["L0 leaves"]

        F1["F1 pty_proc handle lock"]

        F3["F3 languages downgrade alert"]

    end

    subgraph L2L3["L2/L3 components and flows"]

        F8["F8 HighlightProbe type"]

        F5["F5 save_as fallback"]

        F2["F2 completion parse guard"]

        F4["F4 extension contract docs"]

    end

    subgraph TOOLS["tools/tests"]

        F6["F6 vsc assertion diagnostics"]

        F7["F7 wiki TOCTOU"]

    end

    G["full gate<br/>pyright + pytest + arch"] --> D["backfill review docs + README index"]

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

- **Input**: review suggestion "extend `_hpc_lock` to cover `_in_write`/`_out_read`, with write/resize/close uniformly holding the lock — snapshot inside lock → null-check → call".
- **Files changed**: `yate/editor_term/pty_proc.py`, `tests/test_pty_proc.py` (+2 cases).
- **Approach**: change `_hpc_lock` from `Lock` to `RLock` (nested acquisition exists between `close` → `_close_pty`) and rename to `_handle_lock`;
  `write`/`resize`/`close` hold the lock and snapshot the handle into a local variable before null-check and call; `read_loop` snapshots
  `_out_read` under the lock each iteration (the blocking ReadFile cannot hold the lock — an inherent Windows limitation, noted in comments); the `_start` failure-cleanup path runs
  while the thread is not yet started, so it needs no lock.
- **Output**: the race window is narrowed to a single residual "handle closed after snapshot" (handle-reuse undefined-behavior on the main path eliminated).
- **Acceptance**: `python -m pytest tests/test_pty_proc.py -q` all green; newly add
  `test_write_after_close_is_noop` / `test_resize_after_close_is_noop`.

### F2 Completion Parse Exception Guard (P1)

- **Files changed**: `yate/editor_lsp/manager.py`, `tests/test_lsp.py` (+1 case).
- **Approach**: wrap the parse section of `request_completion` (`_unwrap_completion` / `_parse_completion_item` loop)
  in `try/except Exception` (`noqa: BLE001` + `log.exception`, rationale: a malformed server response must not crash
  the completion worker) → `return []`. Chose manager-side rather than wrapping all of `_worker`: pinpoint at "server response parsing",
  without masking real defects elsewhere in `_worker` (the narrower of the review's two options).
- **Acceptance**: new case — forge raw that makes parsing throw → `request_completion` returns `[]` without raising.

### F3 Highlight Downgrade Warning Once (P1)

- **Files changed**: `yate/editor_syntax/ts_backend/languages.py`, `tests/test_syntax_engine.py` (+1 case).
- **Approach**: module-level `_DEGRADED_WARNED: set[str]`; the two failure paths in `_load_builtin` changed to
  first-time `log.warning` (deduplicated), removed from the set on successful load (allowing re-warn on next failure); existing debug lines retained.
- **Acceptance**: caplog asserts first warning, no duplicate on second, re-warnable after recovery.

### F4 Extension Half-Registration Contract Documentation (P2, lowest-cost option)

- **Files changed**: `yate/services/extensions.py` (module docstring), `yate/docs/extensions.en.md`,
  `yate/docs/extensions.zh.md` (bilingual sync, doc-conventions §3).
- **Approach**: state the contract explicitly — "when `setup` throws midway, action/command registered before the throw is not guaranteed to be reclaimed;
  extension authors should complete possibly-failing pre-checks before registering all capabilities". No registry snapshot/rollback
  (the review's thorough option, high cost, narrow trigger surface).

### F5 save_as read_only Fallback Restore (Low)

- **Files changed**: `yate/document_flows.py`, corresponding test file (+1 case).
- **Approach**: `_submit_save_as` adds a `saved` flag + `finally`: `if locked and not saved: buf.read_only = True`;
  message branches unchanged; docstring records the contract (success keeps it unlocked = vim `:sav` semantics, any failure restores the lock).
- **Acceptance**: monkeypatch `doc.save` to throw `RuntimeError` → assert `read_only` restored to `True`.

### F6 Duplicate Raw Key Assertion Diagnostics (Low)

- **Files changed**: `tests/test_vsc_keymap.py`.
- **Approach**: change to `Counter` per the review's given form, naming the duplicate key on failure; pass-state unchanged.

### F7 wiki TOCTOU Fallback (Low)

- **Files changed**: `tools/pack/wiki.py`, `tests/test_pack_wiki.py` (+1 case).
- **Approach**: wrap `run()`'s `page.en_source.read_bytes()` in `try/except OSError` → route to translation path as a missing page (review's original fix); test covers "delete en source after collection → run() does not crash".

### F8 HighlightProbe Precise Type (Low)

- **Files changed**: `yate/editor_view/editor.py`.
- **Approach**: `doc: object` → `doc: Document | None`; `_hl_doc: object = None` →
  `Document | None = None`. **Deviation record**: the review's original text says the probe field "can be `Document` without
  being Optional", but its premise is that `_hl_doc` must be non-null first — `highlight_probe()` can be called at any time
  (including the None state before the first pass), and under pyright strict `Document | None` is the honest, zero-diagnostic form,
  still far more precise than `object`; identity-assertion cases unaffected.

### Wrap-up

1. Full gate: `python -m pyright yate/ tests/ tools/` zero diagnostics;
   `python -m pytest tests/ -q` all green; `python -m pytest tests/test_architecture.py -q` 22 cases pass.
2. Backfill docs: `2026-09-25-recheck-supplement.md` (F8 checked), `2026-09-26-full-project-review.md`
   (F1–F4 disposition + #5/#6 closure evidence), `2026-09-29-pr37-editor-split.md` (F5),
   `2026-09-29-pr38-vscode-keymap.md` (F6), `2026-10-01-pack-wiki-round3-review.md` (F7),
   `README.md` §1/§2 table status sync.
3. Commit (English conventional commit, `fix(reviews): ...` or multiple topic-separated commits).

## IV. Alternatives and Rejection Rationale

| Decision point | Alternative | Rejection rationale |
|---|---|---|
| F2 location | wrap all of `_worker` in except (review option A) | broad fallback would mask real defects in `_show_items`/state machine; the manager parse section is the known sole malformation source, narrower capture is more observable |
| F8 probe.doc | `doc: Document` + narrow assert inside `highlight_probe` | probe can legally return a None-state snapshot before the first pass; assert would turn a legal call into a crash |
| F1 scope | long-term suggestion #3: ctypes handle-converging RAII class | large refactor, beyond this round's "fix review items" scope; lock unification already eliminated the main TOCTOU, RAII left as a long-term optimization |
| F4 approach | ExtensionContext registration snapshot/rollback (review's thorough option) | narrow trigger surface (user setup throwing midway), intrusive to registry; lowest-cost documentation already satisfies the review suggestion |
| Scope | incidentally do ctrl+1 Phase B | feature-level engineering (win-keybinding-plan.md already has a dedicated plan); mixing it into the fix round would inflate risk |

## V. Risks and Rollback

| Risk | Mitigation | Rollback |
|---|---|---|
| pty_proc concurrency change introduces regression | single-thread semantics unchanged (RLock has no contention difference); `test_pty_proc.py` 624-line existing coverage + 2 new cases; manual terminal panel smoke test | revert single commit |
| manager broad except masks bug | `log.exception` logs full trace (checkable with YATE_TRACE=1); returning `[]` is consistent with the existing LspError path semantics | revert single commit |
| languages warning noise | per-language deduplication + reset on success, at most once per language | revert single commit |
| doc backfill omission | §III wrap-up checklist verifies README §1 15 lines item by item | docs can be fixed independently |

## VI. Acceptance Commands (PowerShell)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/test_pty_proc.py tests/test_lsp.py tests/test_syntax_engine.py tests/test_vsc_keymap.py tests/test_pack_wiki.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

```

## VII. Implementation Result Backfill (2026-10-01 wrap-up)

### 7.1 Commit List (branch `fix/reviews-open-issues-fixes`, worktree `../yate-reviews-open-issues-fixes`)

| Commit | Content | Corresponding item |
|---|---|---|
| `c52ebe0` | docs(plans): this plan document | process |
| `55e1055` | fix(term): unified single lock for ConPTY handle access (`_handle_lock` RLock + locked snapshot) | F1 |
| `9c8bd3a` | fix(lsp): completion parse exception guard (`log.exception` + return `[]`) | F2 |
| `aece343` | fix(syntax): tree-sitter downgrade warning once per language (`_warn_degraded_once`) | F3 |
| `17e2804` | fix(flows): save_as restore read_only on any failure (saved flag + finally) | F5 |
| `3c1cee2` | test(keymaps): name duplicate raw key in vsc assertion (Counter form) | F6 |
| `714183b` | fix(tools): no crash when en source deleted after collection (OSError downgrade to translation path) + regression case | F7 |
| `68ad332` | refactor(view): HighlightProbe doc type narrowed | F8 |
| `962666c` | docs(extensions): half-registration contract (module docstring + bilingual manual sync) | F4 |
| `f490e28` | test(pty): ConPTY fake annotation-ized (pyright blocker cleared) | review-iteration blocker |
| `e3c7105` | docs(pty): handle lock comments made factual + lock-blocking-point notes | review-iteration minor |
| `ddfb18e` | fix(syntax): blocked build branch warn-once + regression case | review-iteration minor |
| `144931b` | docs(reviews): five-item closure backfill (README + 5 review docs) | wrap-up backfill |
| `c27be65` | docs(plans): this section implementation result backfill | wrap-up backfill |
| `1394ff2` | fix(term): spawn holds `_handle_lock` throughout (review round-2 issue 1, handle publish under lock + deep logger case) | review round-2 |

### 7.2 Gate Measurements (wrap-up, executed by main agent personally, all exit codes 0)

| Gate | Result |
|---|---|
| `pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations |
| `pytest tests/ -q` | all green (exit 0) |
| `pytest tests/test_architecture.py -q` | 22 passed |
| `pytest tests --cov=yate --cov-branch --cov-fail-under=75` | coverage **90.78%** (threshold 75) |
| `tools.smoke_test run` | **89/89** scenarios, 932/932 checks passed |

### 7.3 Deviation-from-Plan Record

1. **Process correction (first half of execution)**: the task originally started editing directly in the main repo without creating a worktree first;
   after being pointed out by the user, remediated per task-orchestration — stash task changes → recreate
   worktree `../yate-reviews-open-issues-fixes` (branch `fix/reviews-open-issues-fixes`)
   → rebuild sandbox venv and self-verify (`yate.__file__` points to the worktree) → commit step by step.
   F1 (`55e1055`) was implemented before the process correction, completed personally by the main agent; the rest were dispatched via plan-executor scripts.
2. **F8 type form**: the review's original suggestion was `Document`; in practice probe can be called before the first pass,
   the precise zero-diagnostic form under pyright strict is `Document | None` (`68ad332`), rationale in
   §IV alternative table same row.
3. **F3 blocked branch (review-iteration strengthening)**: initial version only covered the builtin load-failure path;
   code-review pointed out the `_BLOCKED_TS` branch was still silent, added `ddfb18e`
   (`_warn_degraded_once` + `test_resolve_blocked_build_warns_once_per_language`).
4. **Review-iteration blocker (test fake annotation)**: the 5 lambda assignments
   `impl._kernel32[...]` (`dict[str, Any]`) in F1's new cases caused 21 pyright errors; `f490e28`
   changed them to fully-annotated local functions; `_COORD` is a Windows-only private name, importing at module level on the POSIX leg would ImportError, so a shape-mirroring class `_FakeCoord` (`c_short` isomorphic,
   runtime behavior consistent) was used instead, explicitly reported by plan-executor and adopted after main-agent review.
5. **F2 fix location**: per §IV alternative table, adopted the narrow capture (manager parse section) rather than review option A
   (wrap all of `_worker` in except), rationale same as the alternative table.
6. **Review round-2 (TRAE-code-review, user-initiated)**: 5 candidates cross-adjudicated by 2 parallel verification agents,
   4 judged false positive / established trade-off (locked blocking call = UI thread serialized, no deadlock;
   F2 broad except = recorded trade-off; downgrade warning = F3 design goal; wiki disk-write no downgrade =
   more correct than the review's literal suggestion); 1 confirmed valid — `spawn()` publishes the handle from the worker thread
   without holding the lock, so close-during-spawn would leak the ConPTY and child process, and the lock's comment guard scope doesn't match the facts.
   Fixed in `1394ff2`: spawn holds the lock throughout (same-thread RLock reentry on failure path),
   close/terminate naturally serializes after spawn, leak impossible; added
   `test_conpty_spawn_holds_the_handle_lock` (deep logger) to pin the invariant.
