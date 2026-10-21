# full-review-fixes-plan (2026-10-12 full-repo review issue fixes)

- Source review record: [../reviews/2026-10-12-full-review.md](../reviews/2026-10-12-full-review.md)

- Source issue: Gitee `IKL6N5` (Bugfix - fix the issues listed in the review)

- Baseline commit: `38c29ce` (master); branch `fix/full-review-fixes`; worktree `../yate-full-review-fixes` (independent `.venv`)

- Execution mode: unattended (pre-authorized by user; the approval in step 3 of the closed loop is substituted by the user's instruction, no waiting)

## I. Goals and Non-Goals

**Goal**: Fix all accepted items in the review report (H1-H5, M2, M4, M5, L2, L3, L7), each with a regression test; for rejected items (M1, M3, L1, L4, L5, L6), provide a rationale for rejection and archive it.

**Non-Goal**: Configurability of M1 (would require a new yaterc options surface + bilingual docs + smoke matrix, a separate feature task); no push to remote; no changes to the bilingual manual (semantics unchanged).

## II. Accept/Reject Summary

| Item | Disposition | One-line approach |
|---|---|---|
| H1 teardown_all lacks exception protection | Fix | Wrap in try/except inside `on_unmount` + `log.exception` |
| H2 `<ctrl-/>` cannot be bound | Fix | Special-case ctrl branch `/` → `\x1f` |
| H3 register_server missing state notification | Fix | Replace path end with `_fire("state")` |
| H4 completion cache holds closed buffer | Fix | `WeakKeyDictionary` (buffer → (version, rows)) |
| H5 `_delete_range` lacks position validation | Fix | `start > end` raises `ValueError` |
| M2 TabBar overflow has no indicator | Fix | Right-end `+N` overflow indicator |
| M4 pack smoke has no timeout | Fix | ps1 `Start-Process` + `WaitForExit(30s)`; sh `timeout 30` |
| M5 scrollback cleanup O(n) | Fix | Batch cleanup (lazy trim), **not deque** (see §IV) |
| L2 non-integer coordinates silently degrade | Fix | Warn once per batch of diagnostics |
| L3 langdefs exports private names | Fix | Public `languages()` / `name_to_key()` accessors; remove private from `__all__` |
| L7 `_gutter_w` / `gutter_width` duplication | Fix | Delete `_gutter_w`, change 3 call sites to `gutter_width()` |
| M1 hard-coded constants made configurable | Reject | Needs a new config surface, a feature-level task, separate initiative |
| M3 wiki.py `_emit_mode` is global | Reject | 2026-10-06 review R-10 already consciously accepted (CLI single-process single-run unreachable); test AST guard pins that identifier, refactor yields zero behavioral benefit |
| L1 actions.py mixing named functions and lambdas | Reject | Current state is an established rule: single-line delegation → lambda, multi-line branches (multi-cursor) → named function; unifying is negative-churn |
| L4 release() has too many parameters | Reject | Actual signature has only 4 params (`version` + 3 keyword params); review description does not match current state |
| L5 `_FakeApp.__getattr__` magic | Reject | Design intent is clear and pinned by a test case (`test_fake_app_unimplemented_hooks_become_recorded_noops`); whitelist conflicts with documented flexibility |
| L6 textobjects double backslash | Reject | Review self-assessment: "consistent with vim behavior, acceptable" |

## III. Step-by-Step Implementation (three parallel waves, file-exclusive)

```mermaid

flowchart LR

    P["full-review-fixes-plan"] --> W1["Wave 1 · L0 core<br/>buffer/keymaps/emulator/parsing/langdefs"]

    P --> W2["Wave 2 · L2/L3 UI and LSP<br/>editor/manager/completion/chrome"]

    P --> W3["Wave 3 · packaging scripts<br/>pack.ps1/pack.sh"]

    W1 --> G["main agent full gates<br/>pyright+pytest+architecture+coverage"]

    W2 --> G

    W3 --> G

    G --> R["code-review-expert review→iterate"]

```

### Wave 1 — L0 core (H5 / H2 / M5 / L2 / L3)

**W1.1 H5** [yate/editor_core/buffer.py](../../yate/editor_core/buffer.py) `:385 _delete_range`

- Add validation at the start of the method body: after `(r1, c1), (r2, c2) = start, end`, if `(r1, c1) > (r2, c2)` raise

  `ValueError(f"invalid delete range: start={start!r} > end={end!r}")` (tuple comparison is row-by-row, column-by-column).

- The executor must first grep all call sites (`_delete_range(` / `replace_range(`) to confirm the live code always passes normalized ranges;

  if any call site that could pass a reversed range is found (LSP range class), normalize at **that call site**, do not change `_delete_range` semantics.

- Test (`tests/test_editor_core.py`): reversed range `pytest.raises(ValueError)`; normal range regression not broken.

**W1.2 H2** [yate/keymaps/base.py](../../yate/keymaps/base.py) `:130-145 ctrl branch`

- After the `ch == " "` special case, add: `elif ch == "/": base = "\x1f"`, with comment: `/` (0x2f) has no C0 letter mapping,

  terminal sends ASCII US `\x1f`, consistent with `KEY_ALIASES["\x1f"] = "ctrl-/"` (`:84`).

- Test (`tests/test_key_notation.py`): `parse_key("<ctrl-/>") == "\x1f"`;

  `key_name(parse_key("<ctrl-/>")) == "<ctrl-/>"` round-trip.

**W1.3 M5** [yate/editor_term/emulator.py](../../yate/editor_term/emulator.py) `:29-30, 98, 174-177, 418-420`

- **Reject the deque approach**: `view_lines` (`:747-752`) reads scrollback line-by-line by index; deque indexing is O(n)

  which would degrade every frame's rendering from O(rows) to O(rows×scrollback), worse than the occasional O(n) of `del`.

- Adopt the review's alternative "batch cleanup": add module constant `_SCROLLBACK_SLACK: int = 500`; add instance method

  `_trim_scrollback()` — when `len(scrollback) > MAX_SCROLLBACK + _SCROLLBACK_SLACK`,

  `del self.scrollback[: len(self.scrollback) - MAX_SCROLLBACK]` (trim back to exactly MAX);

  the `resize` shrink path (`:174-177`) and `_scroll_up` (`:418-420`) should call it. Comment the amortization basis and

  the memory peak of MAX+SLACK lines.

- Test (`tests/test_terminal_emulator.py`): feed MAX+SLACK+1 lines of newline output, assert

  `len(scrollback) == MAX_SCROLLBACK`; continue feeding 100 lines, still stable at MAX;

  existing `test_line_feed_scrolls_and_records_scrollback` etc. not broken.

**W1.4 L2** [yate/editor_lsp/parsing.py](../../yate/editor_lsp/parsing.py) `:193-197 _coord`

- Add `log = tracing.get_logger(__name__)` at top per R12 (module currently has no logger, evidence at `:18-24`);

  in `parse_diagnostics` add `warned = False` + in `_coord` add `nonlocal warned`: when non-int (and not bool)

  on first occurrence `log.warning("non-integer %r for %r from server; treating as 0", value, key)`,

  warn only once per batch (to prevent a broken server from spamming), return value behavior unchanged.

- Test (`tests/test_diagnostics.py`): string coordinate `"5"` → position 0 + caplog exactly 1 WARNING

  (caplog convention per `tests/test_tracing.py`); second batch parse warns again (warned resets per batch).

**W1.5 L3** [yate/editor_syntax/langdefs.py](../../yate/editor_syntax/langdefs.py) `:22-33, 241, 246`

- Add public accessors `languages() -> dict[str, LangSpec]` / `name_to_key() -> dict[str, str]`

  (docstring: returns the **live** registry, for tests' `mock.patch.dict` to patch in place and for the embedder to introspect;

  returning a copy is forbidden — big-module-split plan-a pins the in-place clear/update semantics).

- Remove `"_LANGUAGES"` / `"_NAME_TO_KEY"` and their comment section from `__all__`.

- Update test bindings: `tests/test_ts_backend.py` `:450-451,772,895-896`, `tests/test_highlight.py`

  (`registry._LANGUAGES`/`_NAME_TO_KEY` total 6 places), `tests/test_extension_examples.py` `:79-89`

  — uniformly change to `langdefs.languages()` / `langdefs.name_to_key()` (patch.dict on the same live object).

### Wave 2 — L2/L3 UI and LSP (H1 / H3 / H4 / M2 / L7)

**W2.1 H1** [yate/editor.py](../../yate/editor.py) `:462-476 on_unmount`

- Wrap `self.extension_loader.teardown_all()` (`:469`) in

  `try: ... except Exception: log.exception("extension teardown failed")`,

  noting: teardown_all already isolates per-extension, but the call itself (loader state exception) must not block terminal/LSP cleanup.

- Test (`tests/test_app_lsp.py`): pilot starts App, monkeypatch

  `app.editor.extension_loader.teardown_all` to raise RuntimeError, exit App normally;

  assert `app.editor.lsp.shutdown_all` is still called (spy). Use `textual-pilot-smoke` skill for pilot details.

**W2.2 H3** [yate/editor_lsp/manager.py](../../yate/editor_lsp/manager.py) `:126-155 register_server`

- In the replacement path (end of `existing is not None` branch, after `self._configs.append(config)`), append

  `self._fire("state")`; do not fire on first registration (`_fire` existence evidence at `:650-652`).

- Test (`tests/test_lsp.py`, near existing replacement test `:993`): `LspManager(on_event=events.append)` style

  (constructor param names per live code) — register → no event; re-register same name → event contains exactly one `"state"`.

**W2.3 H4** [yate/editor_view/completion.py](../../yate/editor_view/completion.py) `:287-310`

- Change `_row_word_cache` to `weakref.WeakKeyDictionary[TextBuffer, tuple[int, list[set[str]]]]`

  (`import weakref`): key is the buffer object, value `(content_version, rows)`; on hit check version,

  if mismatch recompute and overwrite the single slot. Remove `_ROW_WORD_CACHE_MAX` and the eviction loop (capacity naturally bounded by number of active buffers).

  Rewrite comment accordingly (`weakref` key auto-disappears when buffer closes).

- Test (`tests/test_completion_popup.py`): ① after caching, `del` strong ref + `gc.collect()` →

  `weakref.ref(buf)() is None` and `len(_row_word_cache) == 0`; ② version invalidation recompute

  (after edit, rows reflect new text).

**W2.4 M2** [yate/editor_view/chrome.py](../../yate/editor_view/chrome.py) `:52-87 TabBar.build`

- Extract the inner fit logic into a local closure `_fit(budget)`; main flow: first `_fit(width)` → `hidden = len(docs) - len(regions)`

  → if `hidden > 0`: indicator `f" +{hidden}"` (dim on panel color, width counted via `theme.cell_len`),

  if it doesn't fit and there are already visible tabs, re-fit once with `width - ind_cells` and then place indicator; if still doesn't fit (extremely narrow) omit it.

  Indicator does not register a click region.

- Test (new `tests/test_chrome.py`): construct `EditorSession` + multiple docs (construction per

  `tests/test_session.py` / existing TabBar cases if any): narrow width `build(w)` asserts text contains `+N`

  and regions count < doc count; wide screen no `+`; click regions still hit visible tabs.

**W2.5 L7** [yate/editor_view/editor.py](../../yate/editor_view/editor.py) `:238,295,320-321,357`

- Delete `_gutter_w` (`:320-321`), change 3 call sites to `gutter_width()`. Grep whole repo to confirm no external references

  (`diff_pane._gutter_width` is a different, same-named variant, leave untouched).

### Wave 3 — packaging scripts (M4)

**W3.1** [pack/pack.ps1](../../pack/pack.ps1) `:224-229`: change `& $exe --version` to

`Start-Process -FilePath $exe -ArgumentList '--version' -NoNewWindow -PassThru -RedirectStandardOutput <stage>\smoke-out.txt`

- `WaitForExit(30000)`, on timeout `Kill()` then `Stop-WithMessage`; change `$LASTEXITCODE` check to

  `$proc.ExitCode`; read output from smoke-out.txt then delete it. Keep stderr un-redirected (per existing PS 5.1 workaround comment).

**W3.2** [pack/pack.sh](../../pack/pack.sh) `:195`: change to `timeout 30 "$stage/yate" --version`, on timeout fall through to existing failure branch.

- Acceptance: PS1 passes `[System.Management.Automation.Language.Parser]::ParseFile` with zero parse errors;

  `bash -n pack/pack.sh` (when bash available) passes; when unavailable, record as such.

## IV. Alternative Approaches and Rejection Reasons

| Alternative | Rejection reason |
|---|---|
| H4 use WeakKeyDictionary[buffer, dict[version, rows]] multi-version slots | A single buffer query only targets the current version; multi-version slots are dead weight |
| H5 use `assert` | Disappears under `-O`; the buffer integrity invariant deserves a real exception |
| M5 use `deque(maxlen=...)` | `view_lines` reads by index; deque indexing O(n) degrades every frame's render (review's batch-cleanup alternative is better) |
| M2 dropdown menu component | Beyond bugfix scope; `+N` text indicator is the minimal usable solution |
| M3 contextvars refactor | Previous round already accepted + AST guard pins it, pure churn (§II) |

## V. Risks and Rollback

- **H5** if an un-normalized call site exists it will be exposed by live tests → caller census before execution (in-plan step).

- **M5** amortization raises memory peak by +SLACK lines (≈500 lines of Cell, ≤ few KB per line) — acceptable, declared in comment.

- **H4** weak-reference key requires TextBuffer to be weakly referenceable (ordinary class, holds); pyright strict guards throughout.

- **M4** only affects release script path, no product behavior impact.

- Rollback: per-fix commits on branch (see §VI), a single `git revert <sha>` suffices.

## VI. Commit Splitting (commit only, no push)

1. `docs(review): link fix plan from 2026-10-12 full review record`

2. `docs(plan): add full-review-fixes plan for gitee issue IKL6N5`

3. `fix(core): harden buffer, keymap, terminal, lsp parsing and langdefs seams` (Wave 1)

4. `fix(editor): guard teardown, notify lsp state, weakref completion cache, tab overflow` (Wave 2)

5. `fix(pack): add smoke test timeout to pack scripts` (Wave 3)

6. Review-iteration fix commits (as actual)

7. `docs(plan): backfill full-review-fixes results`

## VII. Acceptance Commands (run inside worktree)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov=tools --cov-fail-under=75 -q

```

Per-wave targeted first pass: `pytest tests/test_editor_core.py tests/test_key_notation.py tests/test_terminal_emulator.py tests/test_diagnostics.py tests/test_ts_backend.py tests/test_highlight.py tests/test_extension_examples.py tests/test_completion_popup.py tests/test_chrome.py tests/test_lsp.py tests/test_app_lsp.py -q` + run pyright on changed files.

## VIII. Execution Backfill (2026-10-12, closed loop complete)

### Process Log

| Step | Result |
|---|---|
| 1 [Understand] | worktree `../yate-full-review-fixes` + branch `fix/full-review-fixes` (baseline `38c29ce`); independent `.venv` rebuilt and self-verified (`import yate` points to worktree) |
| 2 [Plan] | This document persisted, commit `62c1a83`; review record cross-linked at commit `c964b95` |
| 3 [Approve] | **Unattended mode**: user instruction "enter unattended" is pre-authorization, no waiting (deviates from plan-before-execute §II.3 waiting requirement; basis: explicit user instruction) |
| 4 [Execute] | 3 plan-executors in parallel (Wave 1/2/3, file-exclusive, zero overreach); main agent follow-up fix H3 `_fire` timing (moved after filetype index rebuild, to prevent synchronous redraw from reading stale mapping) |
| 5 [Review] | code-review-expert dual skill (python-code-review + TRAE-code-review) combined review: **0 blocker / 1 major / 4 minor / 8 info**; gates measured: pyright 0 diagnostics, pytest all green, architecture 29 cases green, coverage 81.16%, smoke 109/109 scenarios 1323/1323 checks (reviewer ran personally) |
| 6 [Iterate] | 1 round convergence: M-1 (TabBar re-fit branch zero coverage) added test `test_indicator_that_does_not_fit_refits_once` (mutation turns red); m-2/m-3/m-4/i-1 adopted and fixed together; m-1 (re-fit digit carry theoretical boundary, unreachable in reality) logged as TODO not implemented. commit `0cc63a7` |
| 7 [Wrap] | main agent full gates (numbers below), this document backfilled, split commits, **not pushed** |

### Gates Measured (wrap-up, main agent re-ran)

| Gate | Result | Exit code |
|---|---|---|
| `pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations | 0 |
| `pytest tests/ -q` | all green (2124+ items; `test_shell` process-kill case had 1 unrelated flake under high load, isolated re-run passed) | 0 |
| `pytest tests/test_architecture.py -q` | 29 passed (incl. newly registered langdefs exemption guard) | 0 |
| `pytest tests/ --cov=yate --cov=tools --cov-fail-under=75 -q` | **81.16%** ≥ 75 | 0 |
| `tools.smoke_test run` | 109/109 scenarios, 1323/1323 checks (reviewer measured) | 0 |
| pack.ps1 parse probe | `Parser::ParseFile` 0 errors (bash unavailable locally, `bash -n pack/pack.sh` not executed — mechanical `timeout 30` prefix, recorded as such) | 0 |

### Plan Deviation Log (all with measured basis)

1. **langdefs.py 813 lines over threshold**: plan W1.5 adds accessors on a 796-line baseline (4 lines from limit), inevitably over limit. Disposition: register exemption per §III.7 mechanism (`SIZE_EXEMPT_FILES` + sync in two places of rule docs, registered line count 813 = measured via `splitlines()`); splitting would touch plan-a in-place patch contract, zero behavioral benefit.

2. **H3 `_fire` timing**: executor placed it literally after `append(config)`, before index rebuild; main agent re-review found the synchronous consumer (`LspSync.on_event` full-view redraw) could read stale `_by_filetype`, moved it after rebuild.

3. **L2 test location**: existing similar cases for `_parse_diagnostics` live in test_lsp.py (via LspManager seam); `tests/test_diagnostics.py` actually tests the `yate.diagnostics` report module. Executed per plan location but changed to import `_parse_diagnostics` directly; warning capture uses the repo's established `_LogCapture` handler (the `yate` root logger has `propagate=False` making caplog invisible; the plan's reference to test_tracing.py's caplog convention does not match current state).

4. **M5 test input**: pure `\n` without `\r` does not satisfy "exactly one scroll per LF" (measured rows=2 feeding 50 pairs produced 57 lines); switched to `\r\n` consistent with existing cases.

5. **pyright private access**: strict gate applies to tests; new cases follow repo convention using `cast(Any, ...)` / `__all__` exemption mechanism, no `# type: ignore` (obeying R-series red lines).

### New Regression Test List (all mutation-red)

H5×2 (test_editor_core), H2×1 (test_key_notation), M5×1 (test_terminal_emulator), L2×2 (test_diagnostics), M2×5 (test_chrome new file: overflow indicator / wide-screen no indicator / click region / extreme-narrow omission / re-fit), H4×2 (test_completion_popup), H1×1 (test_app_lsp), H3×1 (test_lsp).

### TODO Log

- **m-1** (TabBar re-fit indicator digit-carry theoretical boundary): unreachable in reality (needs ≥1000 hidden docs); add fallback branch per review suggestion if a real scenario appears later.

- **M1** (hard-coded constants made configurable): needs new config-surface design, separate initiative.

- pack.sh `bash -n` syntax validation: to be re-run once in an environment with bash.

### Commit List (branch `fix/full-review-fixes`, not pushed)

| commit | Content |
|---|---|
| `c964b95` | docs(review): review record cross-links fix plan |
| `62c1a83` | docs(plan): this plan persisted |
| `315e278` | fix(core): Wave 1 (H5/H2/M5/L2/L3 + test rebinding) |
| `1f4469c` | chore(arch): langdefs.py 813-line exemption registration (two places synced) |
| `a01ef20` | fix(editor): Wave 2 (H1/H3/H4/M2/L7 + tests) |
| `d7fd949` | fix(pack): Wave 3 (M4 two-script timeout) |
| `0cc63a7` | fix(review): iteration round (M-1 add test + m-2/m-3/m-4/i-1) |
| (pending) | docs(plan): this backfill |
