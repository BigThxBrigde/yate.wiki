# full-review-fixes-plan (2026-10-12 Full-Repository Review Issue Fixes)

- Source review record: [../reviews/2026-10-12-full-review.md](../reviews/2026-10-12-full-review.md)

- Source issue: Gitee `IKL6N5` (Bugfix - 修复审查列表里的issue)

- Baseline commit: `38c29ce` (master); branch `fix/full-review-fixes`; worktree `../yate-full-review-fixes` (independent `.venv`)

- Execution mode: unattended (pre-authorized by the user; step 3 【Approval】 of the closed loop is performed by user instruction instead of waiting)

## I. Goals and Non-Goals

**Goals**: Fix all accepted items in the review report (H1-H5, M2, M4, M5, L2, L3, L7), each with a regression test; provide rejection reasons and keep a record for the non-accepted items (M1, M3, L1, L4, L5, L6).

**Non-Goals**: Making M1 configurable (requires a new yaterc option surface + bilingual documentation + smoke matrix, an independent feature task); no push to the remote; no changes to the bilingual manual (semantics unchanged).

## II. Accept/Reject Summary Table

| Item | Disposition | One-line plan |
|---|---|---|
| H1 teardown_all has no exception protection | Fix | Wrap in try/except inside `on_unmount` + `log.exception` |
| H2 `<ctrl-/>` cannot be bound | Fix | Special-case `/` in the ctrl branch → `\x1f` |
| H3 register_server lacks state notification | Fix | `_fire("state")` at the end of the replacement path |
| H4 completion cache holds closed buffer | Fix | `WeakKeyDictionary` (buffer → (version, rows)) |
| H5 `_delete_range` lacks position validation | Fix | Raise `ValueError` when `start > end` |
| M2 TabBar overflow has no indicator | Fix | `+N` overflow indicator at the right end |
| M4 pack smoke has no timeout | Fix | ps1 `Start-Process`+`WaitForExit(30s)`; sh `timeout 30` |
| M5 scrollback cleanup is O(n) | Fix | Batched cleanup (lazy trimming), **no deque** (see §IV) |
| L2 non-integer coordinates silently degrade | Fix | Warn once per diagnostic batch |
| L3 langdefs exports private names | Fix | Expose `languages()` / `name_to_key()` accessors, remove private names from `__all__` |
| L7 `_gutter_w` / `gutter_width` duplication | Fix | Delete `_gutter_w`, change 3 call sites to `gutter_width()` |
| M1 making hardcoded constants configurable | Reject | Needs a new configuration surface; feature-level task, to be filed separately |
| M3 wiki.py `_emit_mode` global | Reject | Already consciously accepted in the 2026-10-06 review R-10 (unreachable for CLI single-process single-run); the test AST guard pins that identifier, refactoring brings zero behavioral benefit |
| L1 actions.py mixes named functions and lambdas | Reject | The current state is already the written rule: single-line delegation → lambda, multi-line branching (multi-cursor) → named function; unifying would be negative-value churn |
| L4 release() has too many parameters | Reject | The actual signature has only 4 parameters (`version` + 3 keyword parameters); the review description does not match reality |
| L5 `_FakeApp.__getattr__` magic | Reject | The design intent is clear and pinned by a test (`test_fake_app_unimplemented_hooks_become_recorded_noops`); a whitelist contradicts documented flexibility |
| L6 textobjects double backslash | Reject | The review itself assessed it as "consistent with vim behavior, acceptable" |

## III. Step-by-Step Implementation (Three Parallel Waves, Exclusive File Ownership)

```mermaid

flowchart LR

    P["full-review-fixes-plan"] --> W1["Wave 1 · L0 Kernel<br/>buffer/keymaps/emulator/parsing/langdefs"]

    P --> W2["Wave 2 · L2/L3 UI and LSP<br/>editor/manager/completion/chrome"]

    P --> W3["Wave 3 · Packaging Scripts<br/>pack.ps1/pack.sh"]

    W1 --> G["Main Agent Full Gate<br/>pyright+pytest+architecture+coverage"]

    W2 --> G

    W3 --> G

    G --> R["code-review-expert review → iterate"]

```

### Wave 1 — L0 Kernel (H5 / H2 / M5 / L2 / L3)

**W1.1 H5** [yate/editor_core/buffer.py](../../yate/editor_core/buffer.py) `:385 _delete_range`

- Add validation at the top of the method body: after `(r1, c1), (r2, c2) = start, end`, if `(r1, c1) > (r2, c2)` raise

  `ValueError(f"invalid delete range: start={start!r} > end={end!r}")` (tuple comparison is row-by-row then column-by-column).

- The executor must first grep all callers (`_delete_range(` / `replace_range(`) to confirm that production code always passes canonical ranges;

  if any call site is found that may pass a reversed range (LSP range type), normalize it **at that call site**, without changing `_delete_range` semantics.

- Tests (`tests/test_editor_core.py`): reversed range → `pytest.raises(ValueError)`; normal-range regression not broken.

**W1.2 H2** [yate/keymaps/base.py](../../yate/keymaps/base.py) `:130-145 ctrl branch`

- After the `ch == " "` special case, add: `elif ch == "/": base = "\x1f"`, with a comment explaining: `/` (0x2f) has no C0 letter mapping,

  the terminal sends ASCII US `\x1f`, consistent with `KEY_ALIASES["\x1f"] = "ctrl-/"` (`:84`).

- Tests (`tests/test_key_notation.py`): `parse_key("<ctrl-/>") == "\x1f"`;

  `key_name(parse_key("<ctrl-/>")) == "<ctrl-/>"` round trip.

**W1.3 M5** [yate/editor_term/emulator.py](../../yate/editor_term/emulator.py) `:29-30, 98, 174-177, 418-420`

- **Reject the deque approach**: `view_lines` (`:747-752`) reads scrollback line by line by index, and deque indexing is O(n),

  which would degrade per-frame rendering from O(rows) to O(rows×scrollback) — worse than the occasional O(n) of `del`.

- Adopt the review alternative "batched cleanup": add module constant `_SCROLLBACK_SLACK: int = 500`; add instance method

  `_trim_scrollback()` — when `len(scrollback) > MAX_SCROLLBACK + _SCROLLBACK_SLACK`,

  `del self.scrollback[: len(self.scrollback) - MAX_SCROLLBACK]` (trim back to exactly MAX);

  the `resize` shrink path (`:174-177`) and `_scroll_up` (`:418-420`) call it instead. Comments state the amortization rationale and

  the MAX+SLACK line memory peak.

- Tests (`tests/test_terminal_emulator.py`): feed MAX+SLACK+1 lines of newline output, assert

  `len(scrollback) == MAX_SCROLLBACK`; continue feeding 100 more lines and it stays stable at MAX;

  existing tests such as `test_line_feed_scrolls_and_records_scrollback` are not broken.

**W1.4 L2** [yate/editor_lsp/parsing.py](../../yate/editor_lsp/parsing.py) `:193-197 _coord`

- Add `log = tracing.get_logger(__name__)` at the top per R12 (the module currently has no logger, verified at `:18-24`);

  inside `parse_diagnostics` set `warned = False` and inside `_coord` use `nonlocal warned`: when the value is not an int (and not a bool),

  log once `log.warning("non-integer %r for %r from server; treating as 0", value, key)`,

  warning only once per batch (to prevent a bad server from flooding), with return behavior unchanged.

- Tests (`tests/test_diagnostics.py`): string coordinate `"5"` → position 0 + exactly 1 WARNING in caplog

  (caplog convention per `tests/test_tracing.py`); a second batch parse warns again (warned resets per batch).

**W1.5 L3** [yate/editor_syntax/langdefs.py](../../yate/editor_syntax/langdefs.py) `:22-33, 241, 246`

- Add public accessors `languages() -> dict[str, LangSpec]` / `name_to_key() -> dict[str, str]`

  (docstring: returns the **live** registry, for tests to patch in place via `mock.patch.dict` and for the embedder to introspect;

  returning a copy is forbidden — the big-module-split plan-a pins the in-place clear/update semantics).

- Remove `"_LANGUAGES"` / `"_NAME_TO_KEY"` and their comment block from `__all__`.

- Rebind tests: `tests/test_ts_backend.py` `:450-451,772,895-896`, `tests/test_highlight.py`

  (`registry._LANGUAGES`/`_NAME_TO_KEY`, 6 places in total), `tests/test_extension_examples.py` `:79-89`

  — change all to `langdefs.languages()` / `langdefs.name_to_key()` (patch.dict against the same live object).

### Wave 2 — L2/L3 UI and LSP (H1 / H3 / H4 / M2 / L7)

**W2.1 H1** [yate/editor.py](../../yate/editor.py) `:462-476 on_unmount`

- Wrap `self.extension_loader.teardown_all()` (`:469`) with

  `try: ... except Exception: log.exception("extension teardown failed")`,

  noting: teardown_all is already isolated per extension, but the call itself (abnormal loader state) must not block terminal/LSP cleanup.

- Tests (`tests/test_app_lsp.py`): pilot launches the App, monkeypatch

  `app.editor.extension_loader.teardown_all` to raise RuntimeError, then exit the App normally;

  assert `app.editor.lsp.shutdown_all` is still called (spy). Use the `textual-pilot-smoke` skill for pilot details.

**W2.2 H3** [yate/editor_lsp/manager.py](../../yate/editor_lsp/manager.py) `:126-155 register_server`

- Append `self._fire("state")` to the replacement path (at the end of the `existing is not None` branch, after `self._configs.append(config)`);

  do not fire on first registration (`_fire` existence verified at `:650-652`).

- Tests (`tests/test_lsp.py`, near the existing replacement test `:993`): in the style of

  `LspManager(on_event=events.append)` (constructor parameter name per production code) — registration → no event; re-registration with the same name → events contain exactly one `"state"`.

**W2.3 H4** [yate/editor_view/completion.py](../../yate/editor_view/completion.py) `:287-310`

- Change `_row_word_cache` to `weakref.WeakKeyDictionary[TextBuffer, tuple[int, list[set[str]]]]`

  (`import weakref`): keys are buffer objects, values are `(content_version, rows)`; a hit checks version,

  otherwise recompute and overwrite the single slot. Remove `_ROW_WORD_CACHE_MAX` and the eviction loop (capacity is naturally bounded by the number of live buffers).

  Rewrite the comments accordingly (`weakref` keys disappear automatically when the buffer is closed).

- Tests (`tests/test_completion_popup.py`): (1) after caching, `del` the strong reference + `gc.collect()` →

  `weakref.ref(buf)() is None` and `len(_row_word_cache) == 0`; (2) version invalidation recomputes

  (after an edit, rows reflect the new text).

**W2.4 M2** [yate/editor_view/chrome.py](../../yate/editor_view/chrome.py) `:52-87 TabBar.build`

- Extract the fitting inner part into a local closure `_fit(budget)`; main flow: first `_fit(width)` → `hidden = len(docs) - len(regions)`

  → if `hidden > 0`: indicator `f" +{hidden}"` (dim on panel color, width computed with `theme.cell_len`),

  if it does not fit and there are already visible tabs, refit once with `width - ind_cells` and then place the indicator; if it still does not fit (extremely narrow), omit it.

  The indicator does not register a click region.

- Tests (new file `tests/test_chrome.py`): build an `EditorSession` plus multiple documents (construction per

  `tests/test_session.py` / existing TabBar cases if any): with a narrow width `build(w)` assert the text contains ` +N`

  and that the number of regions < number of documents; on a wide screen no `+` appears; click regions still hit visible tabs.

**W2.5 L7** [yate/editor_view/editor.py](../../yate/editor_view/editor.py) `:238,295,320-321,357`

- Delete `_gutter_w` (`:320-321`), change the 3 call sites to `gutter_width()`. Grep the whole repo to confirm no external references

  (`diff_pane._gutter_width` is a separate same-named entity; leave it alone).

### Wave 3 — Packaging Scripts (M4)

**W3.1** [pack/pack.ps1](../../pack/pack.ps1) `:224-229`: change `& $exe --version` to

`Start-Process -FilePath $exe -ArgumentList '--version' -NoNewWindow -PassThru -RedirectStandardOutput <stage>\smoke-out.txt`

+ `WaitForExit(30000)`, on timeout `Kill()` then `Stop-WithMessage`; change the `$LASTEXITCODE` check to

`$proc.ExitCode`; read the output from smoke-out.txt then delete it. stderr remains un-redirected (following the existing PS 5.1 avoidance comment).

**W3.2** [pack/pack.sh](../../pack/pack.sh) `:195`: change to `timeout 30 "$stage/yate" --version`; a timeout goes through the existing failure branch.

- Acceptance: PS1 must produce zero parse errors via `[System.Management.Automation.Language.Parser]::ParseFile`;

  `bash -n pack/pack.sh` passes (when bash is available); if unavailable, record that fact honestly.

## IV. Alternatives and Rejection Reasons

| Alternative | Rejection reason |
|---|---|
| H4 using WeakKeyDictionary[buffer, dict[version, rows]] multi-version slots | A single-buffer query only targets the current version; multi-version slots are dead weight |
| H5 using `assert` | It disappears under `-O`; the buffer integrity invariant deserves a real exception |
| M5 using `deque(maxlen=...)` | `view_lines` reads by index, and deque indexing is O(n), degrading per-frame rendering (the review alternative, batched cleanup, is better) |
| M2 dropdown menu component | Beyond the scope of a bugfix; the `+N` text indicator is minimally usable |
| M3 contextvars refactor | Already accepted in a previous round + pinned by an AST guard, pure churn (§II) |

## V. Risks and Rollback

- **H5** If any un-normalized caller exists, existing tests will expose it → survey callers before execution (a planned step).

- **M5** Amortization raises the memory peak by +SLACK lines (≈500 rows of Cells, a single row ≤ a few KB) — acceptable, stated in comments.

- **H4** Weak-reference keys require TextBuffer to be weakly referenceable (an ordinary class, which holds); pyright strict guards the whole way.

- **M4** Only the release script path is affected; no product behavior impact.

- Rollback: commit per fix on the branch (see §VI); a single `git revert <sha>` suffices.

## VI. Commit Split (Commit Only, No Push)

1. `docs(review): link fix plan from 2026-10-12 full review record`

2. `docs(plan): add full-review-fixes plan for gitee issue IKL6N5`

3. `fix(core): harden buffer, keymap, terminal, lsp parsing and langdefs seams`（Wave 1）

4. `fix(editor): guard teardown, notify lsp state, weakref completion cache, tab overflow`（Wave 2）

5. `fix(pack): add smoke test timeout to pack scripts`（Wave 3）

6. Review iteration fix commits (as applicable)

7. `docs(plan): backfill full-review-fixes results`

## VII. Acceptance Commands (Run Inside the Worktree)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov=tools --cov-fail-under=75 -q

```

Run targeted checks ahead of each wave: `pytest tests/test_editor_core.py tests/test_key_notation.py tests/test_terminal_emulator.py tests/test_diagnostics.py tests/test_ts_backend.py tests/test_highlight.py tests/test_extension_examples.py tests/test_completion_popup.py tests/test_chrome.py tests/test_lsp.py tests/test_app_lsp.py -q` plus pyright on the modified files.

## VIII. Execution Backfill (2026-10-12, Closed Loop Complete)

### Process Record

| Step | Result |
|---|---|
| 1【Comprehend】 | worktree `../yate-full-review-fixes` + branch `fix/full-review-fixes` (baseline `38c29ce`); independent `.venv` rebuilt and self-verified (`import yate` points to the worktree) |
| 2【Plan】 | This document written to disk, commit `62c1a83`; review record cross-link commit `c964b95` |
| 3【Approval】 | **Unattended mode**: the user instruction "enter unattended" is the pre-authorization, no waiting (deviates from the wait requirement in plan-before-execute §II.3, basis: explicit user instruction) |
| 4【Execute】 | 3 plan-executors in parallel (Waves 1/2/3, exclusive file ownership, zero boundary violations); the main agent additionally fixed the H3 `_fire` timing (moved it after the filetype index rebuild, preventing synchronous redraw from reading a stale mapping) |
| 5【Review】 | code-review-expert dual-skill (python-code-review + TRAE-code-review) merged review: **0 blocker / 1 major / 4 minor / 8 info**; gate measurements: pyright 0 diagnostics, pytest all green, architecture 29 cases green, coverage 81.16%, smoke 109/109 scenarios 1323/1323 checks (run personally by the reviewer) |
| 6【Iterate】 | 1 round to convergence: M-1 (TabBar refit branch has zero coverage) added case `test_indicator_that_does_not_fit_refits_once` (mutation-red); m-2/m-3/m-4/i-1 adopted and fixed together; m-1 (theoretical boundary of indicator digit carry after refit, unreachable in reality) logged as a todo, not implemented. commit `0cc63a7` |
| 7【Wrap-up】 | Main agent full gate (numbers below), this document backfilled, step-by-step commits, **not pushed** |

### Gate Measurements (Wrap-up, Re-run by the Main Agent)

| Gate | Result | Exit code |
|---|---|---|
| `pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations | 0 |
| `pytest tests/ -q` | All green (2124+ items; the `test_shell` process-kill case showed 1 incidental flake under high load unrelated to this change, passing on isolated re-run) | 0 |
| `pytest tests/test_architecture.py -q` | 29 passed (including the newly registered langdefs exemption guard) | 0 |
| `pytest tests/ --cov=yate --cov=tools --cov-fail-under=75 -q` | **81.16%** ≥ 75 | 0 |
| `tools.smoke_test run` | 109/109 scenarios, 1323/1323 checks (measured by the reviewer) | 0 |
| pack.ps1 parse probe | `Parser::ParseFile` 0 errors (bash unavailable on this machine, `bash -n pack/pack.sh` not executed — a mechanical `timeout 30` prefix, recorded honestly) | 0 |

### Plan Deviation Record (All with Measured Evidence)

1. **langdefs.py crosses the 813-line limit**: plan W1.5 adds accessors on top of the 796-line baseline (4 lines from the threshold), which necessarily crosses the limit. Disposition: register an exemption per the §III.7 mechanism (`SIZE_EXEMPT_FILES` + two synchronized locations in the rules doc, registered line count 813 = measured by `splitlines()`); splitting touches the plan-a in-place patch contract for zero behavioral benefit.

2. **H3 `_fire` timing**: the executor followed the plan literally, placing it after `append(config)` and before the index rebuild; the main agent's re-check found that synchronous consumers (`LspSync.on_event` full-view redraw) could read a stale `_by_filetype`, so it was moved after the rebuild.

3. **L2 test placement**: existing similar cases for `_parse_diagnostics` live in test_lsp.py (via the LspManager seam); `tests/test_diagnostics.py` actually tests the `yate.diagnostics` reporting module. Executed per the plan's placement but changed to import `_parse_diagnostics` directly; warning capture uses the repo's established `_LogCapture` handler convention (`propagate=False` on the `yate` root logger makes caplog invisible; the plan's reference to the caplog convention in test_tracing.py does not match reality).

4. **M5 test input**: pure `\n` without `\r` does not satisfy "exactly one scroll per LF" (measured: rows=2, feeding 50 pairs produced 57 lines), switched to `\r\n` for consistency with existing cases.

5. **pyright private access**: the strict gate applies to tests; new cases follow the repo's existing convention of `cast(Any, ...)` / the `__all__` exemption mechanism, without `# type: ignore` (per the R-series red lines).

### New Regression Test List (All Mutation-Red)

H5×2 (test_editor_core), H2×1 (test_key_notation), M5×1 (test_terminal_emulator), L2×2 (test_diagnostics), M2×5 (new test_chrome file: overflow indicator / no indicator on wide screen / click region / omission when extremely narrow / refit), H4×2 (test_completion_popup), H1×1 (test_app_lsp), H3×1 (test_lsp).

### Todo Registry

- **m-1** (theoretical boundary of indicator digit carry after TabBar refit): unreachable in reality (requires ≥1000 hidden documents); if a real scenario appears later, add a fallback branch per the review suggestion.

- **M1** (making hardcoded constants configurable): requires new configuration surface design, to be filed separately.

- `bash -n` syntax validation for pack.sh: to be re-run once an environment with bash is available.

### Commit List (Branch `fix/full-review-fixes`, Not Pushed)

| commit | Content |
|---|---|
| `c964b95` | docs(review): cross-link the fix plan with the review record |
| `62c1a83` | docs(plan): this plan written to disk |
| `315e278` | fix(core): Wave 1 (H5/H2/M5/L2/L3 + test rebinding) |
| `1f4469c` | chore(arch): langdefs.py 813-line exemption registration (two synchronized locations) |
| `a01ef20` | fix(editor): Wave 2 (H1/H3/H4/M2/L7 + tests) |
| `d7fd949` | fix(pack): Wave 3 (M4 timeout for both scripts) |
| `0cc63a7` | fix(review): iteration round (M-1 test supplement + m-2/m-3/m-4/i-1) |
| (to be committed) | docs(plan): this backfill |
