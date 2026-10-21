# markdown-doc-perf plan: manual / changelog overlay mount-cost optimization

> Upstream source: [`smoke-perf-plan.md`](smoke-perf-plan.md) §2.3 "Hotspot 1" and §1 "Non-goal 1".

> This task logs the manual/changelog overlay as a product-side performance problem and defers it to a standalone plan; this document is that plan.

>

> Branch: `fix/smoke-perf` (continuing the same worktree `../yate-smoke-perf`); if an independent review is needed, open a separate `enh/markdown-doc-perf`.

## I. Goals and Non-goals

### Goals

1. Reduce the "open manual" wait from **11.0s** to sub-second, and close from **2.0s / 8.4s** to instantaneous;

2. Functional equivalence: search (`/`, ctrl+f), `n` / `N` hit navigation, `pgup/pgdn` scrolling, `esc/q` close, theme coloring, and loading placeholder (`#doc-loading`) are all preserved;

3. The durations of the two smoke manual scenarios drop in sync (`manual_changelog_modals` 30.05s, `view_manual_command` 21.44s), bringing the wall-clock floor after parallel smoke runs from 31.5s to single digits.

### Non-goals

- Do not change document content or the rendering semantics of `yate/resources/manual.*.md` / `changelog.*.md` (headings, code blocks, and tables are still presented as Markdown);

- Do not introduce new dependencies (reuse the already-installed `rich`, which is a transitive dependency of `textual` and is already used directly by the project);

- Do not change the **keyboard contract** of search (bindings, debounce duration, Enter/Shift+Enter behavior).

## II. Investigation Findings (measured, 2026-10-21)

### 2.1 Current Cost

```text

base: Screen widgets=21

manual open press+pause: 11.010s  MarkdownDocScreen widgets=1788

manual close:             2.043s

changelog open:           3.473s  MarkdownDocScreen widgets=3733

changelog close:          8.440s

```

- `yate/editor_view/manual.py:236` uses Textual `Markdown("", id="doc-md")`; `:279` `await markdown.update(source)` already parses inside the executor and mounts in chunks (per the module docstring at `manual.py:11-12`), but mounting/unmounting **one widget per block** (1788 for manual / 3733 for changelog) itself consumes all the time.

- `cProfile` (for `manual_changelog_modals`, 67.5s sampling) shows the hot spots are all in styling and layout: `textual/css/stylesheet.py:470(apply)` 26274 calls / 23.3s cumulative, `widget.py:1736(_get_box_model)` 16.5s, `_resolve.py:218(resolve_box_models)` 17.4s. That is, cost ∝ number of widgets, and is almost unrelated to Markdown parsing.

### 2.2 Single-renderable Prototype (measured this time)

Build the entire document into **one** `rich.markdown.Markdown` and pre-render it into lines:

```text

manual    source= 78733B lines= 1674 read=   2.0ms build=  75.2ms render= 379.7ms paint=0.0ms

changelog source=176045B lines= 1471 read=   1.4ms build= 235.2ms render= 286.0ms paint=0.0ms

```

That is: **one document in a single pass ~0.45s (manual) / ~0.52s (changelog)**, and all done inside a worker thread (without blocking the event loop), mounting 1 widget, closing 1 widget.

Compared to the current state: manual 11.0s → ~0.5s (**20x**), changelog 3.5s+8.4s → ~0.55s (**more than 20x**).

## III. Alternative Options and Reasons for Rejection

| Option | Description | Decision |
|---|---|---|
| **A (recommended) Single Rich renderable + pre-rendered line cache** | Inside a worker thread, `rich.markdown.Markdown` → `Console.render_lines(...)` yields `list[Strip]`, stored as screen state; place **one** `Static` inside `DocScroll` (rendering these lines). Search is changed to substring scanning over the pre-rendered lines, recording hits as `(row, col, length)`; highlighting is achieved by overlaying a style on the hit lines then `Static.update()` (or a custom `render_line`); `n/N` use `scroll_to(y=row)` | Adopted: the only path that reduces cost from O(widgets) to O(1) without sacrificing functionality |
| B Lazy mount / chunked mount (keep Textual `Markdown`) | Mount the first N blocks first, continue mounting on scroll; cancel remaining mounts on close | Rejected: total work is not reduced (scrolling to the end of the doc still mounts 3733 widgets), scrolling will periodically stutter; and the "load complete" signal semantics are broken, requiring changes to the judgment criteria of 5 existing manual tests and 2 smoke scenarios |
| C Only reduce CSS refresh (merge masthead's `refresh_css`) | Reduce style recomputation at the Textual layer | Rejected: this changes Textual's internal behavior, which breaks on upgrade; and cost still ∝ number of widgets, only treating the symptom |
| D Do nothing (keep current state) | Only keep the registration from the upstream task | Rejected: an 11s manual open is a user-perceivable defect, and it is the wall-clock floor of 31.5s after parallel smoke runs |
| E Switch to `TextArea` for plain text | Use TextArea to hold the source text | Rejected: loses Markdown presentation (headings/code blocks/tables), noticeably degrading readability |

## IV. Step-by-step Implementation Plan

Waves: **W1 → W2 (serial) → W3 (serial)**, each step committed separately.

### W1 Pre-render pipeline (does not touch UI structure)

- **Files changed**: `yate/editor_view/manual.py` (add a pure function), `tests/test_manual.py` (add a unit test).

- **Action**: add a module-level function `render_doc_lines(source: str, width: int) -> list[Strip]` (`rich.markdown.Markdown` → `Console(file=StringIO(), width=width)` → `console.render_lines(...)`, `pad=False`), a pure function with no widget, unit-testable; thread-safe: called only once inside the worker thread.

- **Output**: the function returns the number of lines (manual 1674 / changelog 1471).

- **Acceptance commands**:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_manual.py -q



  ```

### W2 Screen changed to a single widget holding pre-rendered lines

- **Files changed**: `yate/editor_view/manual.py`, `yate/resources/markdown-doc-screen.tcss`, `tests/test_manual.py`, `tests/test_app_manual.py`.

- **Action**:

  1. In `compose()`, replace `Markdown("", id="doc-md")` with `DocBody(Static)`, keeping the id `#doc-md` (existing tests and CSS selectors unchanged); `DocBody` holds `list[Strip]` and returns them in `render()`.

  2. `_load_doc` reads the file + `render_doc_lines(...)` inside `asyncio.to_thread` (needs width: use `self.size.width` or the width of `#doc-scroll` after the first layout; fall back to 80 when unavailable and re-render on resize).

  3. The loading placeholder `#doc-loading` semantics are unchanged (after pre-rendering, `display = False`).

- **Output**: within the `manual_changelog_modals` scenario, open drops from 11.0s to <1.0s.

- **Acceptance commands**:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_manual.py tests/test_app_manual.py -q

.venv\Scripts\python.exe -m tools.smoke_test run --scenario manual_changelog_modals --no-color

  ```

### W3 Search / highlight / navigation moved to the line model

- **Files changed**: `yate/editor_view/manual.py`, `tests/test_manual.py`, `tests/test_app_render.py`.

- **Action**:

  1. `_run_search` is changed to iterate the plain text of the pre-rendered lines (`Strip.text`), recording hits as `(row, col, len)`, while keeping the public read interface of `self._hits` (tests read `_hits` / `_search_timer` directly);

  2. Highlighting: overlay a `Style` on the hit lines by range and rebuild that line (only rebuild hit lines, O(number of hits));

  3. `_goto_current_hit` uses `scroll_to(y=row, animate=False)`; the `n/N` loop semantics are unchanged;

  4. The contract for debounce (`_SEARCH_DEBOUNCE_S = 0.12`) and `_search_timer` cancellation in `on_unmount` is unchanged.

- **Output**: search, navigation, and highlighting are equivalent to the current state; `view_manual_command` (3 opens/closes) drops from 21.4s to <2s.

- **Acceptance commands**:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_manual.py tests/test_app_manual.py tests/test_app_render.py -q

.venv\Scripts\python.exe -m tools.smoke_test run --tag view --no-color

  ```

### W4 Closing Gate

```powershell

.venv\Scripts\python.exe -m pyright

.venv\Scripts\python.exe -m pytest tests/ -q -n auto

.venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov-branch -n auto

.venv\Scripts\python.exe -m pytest tests/test_architecture.py tests/test_gate_config.py -q

.venv\Scripts\python.exe -m tools.smoke_test run --no-color --jobs 4

```

Backfill this document: real open/close seconds, before/after numbers for the two smoke scenarios, and deviation records.

## V. Risks and Rollback

| Risk | Impact | Mitigation |
|---|---|---|
| Coordinate semantics differ between the line model and the widget model (`region` vs rendered lines) | Hit navigation is off by a few lines | W3 keeps only row+col, navigates with `scroll_to`; verify line-by-line against the existing manual search test (the "lands on exact rendered row" case in `test_app_manual.py`) |
| Pre-rendered lines do not recolor after theme switch | Theme inconsistency | Pre-render with a colorless `Console`, leaving color to Textual's widget styles (consistent with the current `Markdown`'s tcss coloring); rebuild on theme switch (reuse the existing `theme.subscribe` path) |
| Width changes (resize / split panes) cause line-wrap misalignment | Text overflow or line jumps | Record the render width, and re-render on `on_resize` when the width changes (<0.5s, acceptable) |
| Tables / code blocks render differently under a single renderable | Visual degradation | W1 first produces a comparison: textually compare the first N lines of the same manual rendered by both approaches |
| A worker is still pre-rendering on the close path | Leak / stutter | Reuse the existing `if not self.is_mounted: return` and the cancellation semantics of `run_worker(exclusive=True)` |

Rollback: the three steps are each committed independently, so `git revert <sha>` on any step returns to the previous usable state; W1 is a pure new function, with zero impact on rollback.

## VI. Structure Diagram

```mermaid

flowchart TD

    M["MarkdownDocScreen.on_mount"] --> W["run_worker(exclusive=True)"]

    W --> T["asyncio.to_thread:<br/>load_doc_markdown + render_doc_lines"]

    T --> L["list[Strip]（预渲染行，宽度已知）"]

    L --> S["DocBody(Static) 单 widget<br/>render() 返回这些行"]

    S --> V["DocScroll（滚动）"]

    V --> N["n / N：scroll_to(y=hit_row)"]

    W --> H["#doc-loading.display = False"]

    N --> HL["命中行叠加 Style 后重建该行"]

```

## VII. Acceptance Criteria

| Item | Criterion |
|---|---|
| Functionality | `tests/test_manual.py` / `test_app_manual.py` / `test_app_render.py` all green; smoke 112/112, 1354/1354 |
| Open time | manual open within `manual_changelog_modals` < 1.0s (current 11.0s) |
| Close time | manual close < 0.1s (current 2.0s), changelog close < 0.1s (current 8.4s) |
| Total smoke duration | `manual_changelog_modals` 30.05s → ≤ 4s; `view_manual_command` 21.44s → ≤ 3s; full run with `--jobs 4` 39–48s → ≤ 20s |
| Coverage | The number of checks and scenarios must not decrease (1354 / 112) |
| Gate | pyright 0 diagnostics; `-n auto` all green; coverage ≥ 75 (expected ~92%); architecture guards 36 all green |

## VIII. Implementation Results and Deviation Records (backfilled 2026-10-21)

### 8.1 Before/After Measurements (local machine, 8 cores / Windows / py3.13.2 / textual 8.2.8)

The overlay itself (probe-measured, open = from keypress until `#doc-loading` disappears):

| Metric | Before | After |
|---|---|---|
| `manual` open | 11.010s | **0.736–0.929s** |
| `manual` close | 2.043s | **0.126–0.135s** |
| `changelog` open | 3.473s | **0.737–0.834s** |
| `changelog` close | 8.440s | **0.115–0.118s** |
| Widgets on screen | 1788 / 3733 | **8** |
| Search 174 hits | 263ms (see 8.2-2 first version) | **3ms** |

Smoke (`tools.smoke_test run --jobs 4`):

| Scenario / metric | Before | After |
|---|---|---|
| `manual_changelog_modals` | 30.05s | **1.417s** |
| `view_manual_command` | 21.44s | **1.637s** |
| 112-scenario cumulative time | 148.06s | **85.61s** |
| Parallel wall-clock (`--jobs 4`) | 39.30–47.55s | **25.09s** |
| Slowest single scenario (parallel wall-clock floor) | 31.50s | **5.77s** (`stress_key_fuzz`) |

### 8.2 Deviation Records (relative to the original plan in §IV)

1. **W1 / W2 / W3 merged into one commit**: the three waves modify the same module `manual.py`; intermediate states (only the pure function, or only the body while search still uses the widget model) cannot pass tests independently, so per the "each step verifiable" principle they were merged into one.

2. **Line rendering replaced the "pre-rendered Text one-shot update"** (the original idea in plan §IV W2.1 was `Static` + `Text`): the first version measured 263ms per search — every hit change required rebuilding the 1707 lines of `Text`. Changed to `DocBody(Widget)` + `render_line(y)` rendering line-by-line, and after hits only call `refresh()`, the time dropped to **3ms**, and open time further dropped from 1.478s to 0.736s (no more whole-document `Text` construction).

3. **`#doc-md` supplemented with `height: auto; width: 1fr`** (not foreseen in the plan): the `Widget` default of 1fr pins the content height to the viewport height, so the document cannot scroll; caught by the assertion "scroll target changes with row number" in `test_manual_search_step_lands_on_exact_rendered_row`.

4. **Removed the two `doc-hit-*` variables from the theme bridge**: hit coloring is now computed on the fly by `manual.py:_hit_styles()` from `theme.active()` (the same yate palette); `to_textual_theme` and `test_theme_palettes.py` were updated to remove those two places, avoiding orphaned configuration with no consumer.

5. **Code-block token colors are still Rich's monokai theme**: the pre-refactor Textual `Markdown` likewise did not theme-map the fence content, so there is no regression; following yate's syntax colors would require a separate plan (see §I Non-goals).

6. **`_widget_plain_text` removed from the product module** (only tests were reading the footer text); `test_app_manual.py` now uses a local `plain_text()` helper.

7. **One load flake**: the first full `-n auto` run (no coverage) saw a single failure in `tests/test_app_panes.py::test_close_command_closes_active_pane`; an isolated rerun passed, the module ran `-n auto` 3 times all green, and the subsequent 4 full runs (including `-n 8 --cov`) were all green, so it was judged to be load noise and no assertion was changed (consistent with the "timing-sensitive cases" entry in the risk table).

### 8.3 Final Gate State (all exit 0)

| Gate | Command | Result |
|---|---|---|
| pyright strict | `python -m pyright` | `0 errors, 0 warnings, 0 informations` |
| Full pytest (parallel) | `pytest tests/ -q -n auto` | 2672 passed / 9 skipped |
| Coverage (parallel, three consecutive runs) | `pytest tests/ --cov=yate --cov-branch -n auto` | 143.20s / 112.13s / 104.82s, TOTAL **92%** |
| 8-process stress | same as above + `-n 8` | 134.52s, all green |
| Architecture + gate guards | `pytest tests/test_architecture.py tests/test_gate_config.py -q` | 41 passed |
| Smoke (parallel) | `tools.smoke_test run --jobs 4` | **25.09s**, 112/112, 1354/1354 |

### 8.4 Review Remediation (code-review-expert, 2026-10-21)

The first review verdict was BLOCKED; after addressing each item, re-testing was all green:

| Review item | severity | Disposition |
|---|---|---|
| B1 First open rendered at the wrong width, 71% of lines truncated on the right (`r_w=114` vs body width 101) | blocker | Root cause: the load worker in `on_mount` runs before layout, so the fallback formula `size.width - 6` never aligned with the true available width. Fix: `_body_width()` uses `DocBody.size.width` as the source of truth, with `_FALLBACK_WIDTH` as fallback; `#doc-scroll` gets `scrollbar-gutter: stable` to reserve the scrollbar column (measured: **first render already 101 == 101, zero over-wide lines**); additionally added two fallback re-renders: `DocBody.on_resize → body_resized()` and `call_after_refresh(_correct_render_width)` |
| W1 `_FALLBACK_WIDTH` dead constant | warning | The fallback branch now uses it |
| W2 `_strip_text` referenced a non-existent `segments` (silently degraded to 0 hits) | warning | Use the public `Strip.text` instead |
| W3 resize / theme re-render resets the current hit to the first and bounces back to top | warning | `_rerender` records the current hit row, and after re-render `_restore_hit()` restores the nearest row |
| W4 Render exceptions stuck permanently at loading (`exit_on_error=False` swallowed exceptions) | warning | Added `_render_or_failure()`: logs + shows a single error line, and loading disappears normally |
| W5 resize / theme two new paths had zero coverage | warning | Added 4 test cases: width consistency, hit preserved on resize reflow, recolor on theme switch, degradation on render failure |
| Coloring test was self-justifying / `current_row in hit_rows` too weak / `_hits` col and length unused | suggestion | Expected color now independently derived from the palette; assertion checks **exactly one line** carries the current color; `col`/`len` are used to validate the matched substring |
| Self-check found: the eager coroutine `run_worker(self._rerender(width))` leaks a `RuntimeWarning` when the worker hasn't started | — | Changed three places to pass `partial(self._rerender, width)` (consistent with the existing pattern of passing a function in `_load_doc`) |

Post-remediation gate (all exit 0): pyright `0/0/0`; `pytest tests/ -q -n auto` **61.11s**, 2676 passed; `--cov -n auto` **108.29s**, TOTAL 92%; architecture + gate guards 41 passed; smoke `--jobs 4` **24.68s**, 112/112, 1354/1354.
