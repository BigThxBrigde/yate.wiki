# 2026-10-20 Full-Repo TRAE-code-review Audit (master `d8c1dee`, Rerun in New Worktree)

- Branch: `enh/full-repo-trae-review` (worktree `../yate-full-repo-trae-review`, sandbox `.venv` freshly created/rebuilt and self-verified)

- Scope: Per user instruction, run the `TRAE-code-review` skill audit over the **entire repo** (`yate/` 15 packages/dirs, 144 `.py` files;

  `tools/` 60 `.py` files; `tests/` not line-by-line reviewed, covered by gate checks); baseline = `master` `d8c1dee`

- Skill source: IDE built-in skill `TRAE-code-review` (`builtin_skills/TRAE-code-review/SKILL.md`)

- Form: **Read-only fact document** (doc-conventions §2.1) — records only findings and verification conclusions, no fix schedule;

  if fix actions are approved, a separate `.trae/documents/<task>-plan.md` will be created

- Cross-references: prior full-repo audits

  [`2026-10-18-full-repo-audit-r3.md`](2026-10-18-full-repo-audit-r3.md),

  [`2026-10-17-full-repo-audit.md`](2026-10-17-full-repo-audit.md),

  four-skill joint review [`2026-10-17-four-skill-review.md`](2026-10-17-four-skill-review.md)

## I. Gate Re-testing (Run by Main Agent, Worktree Sandbox)

| Gate | Command | Result |
|---|---|---|
| pyright strict | `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | **0 errors / 0 warnings / 0 informations**, exit 0 |
| Architecture guard | `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | **36 passed**, exit 0 (rule §6 records 35, actual measured 36) |
| Coverage | `pytest tests/ -q --cov --cov-branch` | **92.06% ≥ 75%**, fail_under passed |
| Full regression | `.venv\Scripts\python.exe -m pytest tests/ -q` | First run (with `--cov`) `1 failed`: `tests/test_manual.py::test_dismiss_within_debounce_window_leaves_no_pending_timer`; this case **passed on isolated rerun** → judged a timing flake under full-suite load (known pattern per `subagent-workflow.md` §3.3). Second full rerun (without `--cov`): progress **100%**, log `FAILED|ERROR|failed` hit count **0**, **all green** |

All four gates clear red lines: pyright / architecture / coverage all green; the only failure passed on isolated rerun.

## II. Execution Method

Executed per skill Steps 1–6, review partitioned and parallelized, read-only:

1. **Partitioning (5 read-only `code-explorer` sub-agents, batch 3 + 2)**:

   P1 `editor_core` + `editor_lsp`; P2 `editor_view` + `editor_term` + `editor_sprites`;

   P3 `yate/` top-level 16 modules + `flows/` + `keymaps/` + `keyproto/`;

   P4 `services/` (incl. `extensions/` facade) + `editor_syntax/` + `extensions/`;

   P5 `tools/`. Task briefs uniformly bound `.trae/rules/architecture-boundaries.md` and

   `python-coding-style.md`, requiring `file:line + evidence + reachability + severity`, forbidding purely descriptive/guessed opinions.

2. **Main agent line-by-line review**: All 20 BLOCKER/MAJOR candidates re-read against source; 2 of them verified with runtime probes

   (`diff3_regions` raised `ValueError` on all four input groups; cursor landing points across three `TextBuffer.paste` paste groups).

3. **Skill Step 5.5 cross-validation**: 2 independent read-only sub-agents judged the same 20-item list in parallel for

   `exists / severity / line_ok`, mutually invisible. Result: **20/20 all received 2/2 confirmation** (high confidence);

   4 severity disagreements resolved as "take the more conservative side + annotate" (see §V).

## III. Change and Defect Distribution

```mermaid

flowchart LR

    U["User instruction: full-repo TRAE-code-review"] --> S["Scope: master d8c1dee full repo<br/>144 + 60 .py"]

    S --> G["Gate baseline: pyright / architecture / pytest / coverage"]

    S --> P1["P1 editor_core + editor_lsp"]

    S --> P2["P2 editor_view + term + sprites"]

    S --> P3["P3 top-level + flows + keymaps + keyproto"]

    S --> P4["P4 services + editor_syntax"]

    S --> P5["P5 tools/"]

    P1 --> M["Main agent line-by-line review<br/>read code + runtime probes"]

    P2 --> M

    P3 --> M

    P4 --> M

    P5 --> M

    M --> CV["Step 5.5 dual-validation sub-agents<br/>20/20 received 2/2 confirmation"]

    CV --> R["Review records persisted + index registered"]

    style U fill:#bbdefb,color:#0d47a1

    style G fill:#c8e6c9,color:#1a5e20

    style M fill:#fff3e0,color:#e65100

    style CV fill:#f3e5f5,color:#7b1fa2

    style R fill:#c8e6c9,color:#1a5e20

```

Actual reachable paths of the three highest-severity defects:

```mermaid

flowchart TD

    A["Open three-way merge view"] --> B["diff3_regions: one side purely inserts at file start/middle/end only"]

    B --> C["_merge_spans keeps zero-length base span (k, k)"]

    C --> D["_side_span: all opcodes skipped by i2<=start / i1>=end"]

    D --> E["diff.py:270 ValueError<br/>← diffview.py:240 on_mount no try"]



    F["NORMAL mode press 5G"] --> G["_motion(code=G, count=5)"]

    G --> H["r = count - 1, not clamped"]

    H --> I["buf.lines[r] IndexError<br/>← handle_raw_key only catches BufferReadOnlyError"]



    J["python -m tools.pack wiki --target some-dir"] --> K["run() only mkdir, no check whether it is a wiki repo"]

    K --> L["prune_orphan_pages iterates target.rglob('*.md')"]

    L --> M["not in keep and not Home/_Sidebar → unlink unconditionally"]

    M --> N["Source documents deleted unrecoverably"]



    style E fill:#ffcdd2,color:#b71c1c

    style I fill:#ffcdd2,color:#b71c1c

    style N fill:#ffcdd2,color:#b71c1c

    style B fill:#fff3e0,color:#e65100

    style G fill:#fff3e0,color:#e65100

    style L fill:#fff3e0,color:#e65100

```

## IV. BLOCKER (3 items, 2/2 cross-confirmed)

### B-1 `yate/editor_core/diff.py:269-270` — Three-way merge always raises `ValueError` on "single-side pure insertion"

- Evidence (verified via runtime probe, all four input groups raised):

  `base=["a","b","c"]` + `local` adds one line at start/middle/end, `remote` unchanged,

  `diff3_regions(...)` → `RAISE ValueError base span [0,0) / [1,1) / [3,3) is not covered by opcodes`.

- Root cause: `diff3_regions` (:179-182) hands the spans merged by `_merge_spans` directly to `classify`,

  while the base span of `SequenceMatcher`'s `insert` opcode is zero-length `(k, k)`; `_side_span`'s

  two skip conditions (`i2 <= start continue` / `i1 >= end break`) skip **all** opcodes for zero-length spans,

  leaving `pieces` empty and thus `raise`.

- Reachability: `yate/editor_view/diffview.py:240` calls within `_recompute()` without `try`, invoked directly by

  `on_mount` (:153) — i.e., "open a three-way merge where one side only appends a line at the end" crashes.

  `tests/test_editor_core_diff.py:105-124` three cases are all equal-length replacement type, insertion path has zero coverage.

- Suggestion: when `start == end`, return `(j, j)` fold mapping (map insert point to the same position on the other side) instead of falling through to `raise`.

### B-2 `yate/keymaps/vim.py:1241` — `{count}G` out-of-bounds `IndexError` (exception escapes key pump)

- Evidence: `if count is not None: r = count - 1` (:1241) → `first_non_blank(buf.lines[r])` (:1248) /

  `len(buf.lines[r])` (:1245). `set_cursor`'s clamping happens **after** argument evaluation,

  pressing `5G` in a 3-line file gives `buf.lines[4]` out of bounds.

- Reachability: `_MOTION_CODES` contains `"G"` (:53), NORMAL branch `_handle_normal` (:716-719)

  passes `_typed_count()` directly; `yate/editor.py::handle_raw_key` (:801-811) only catches

  `BufferReadOnlyError` → exception enters Textual `on_key`.

- Comparison: `_resolve_gg` (:1016) in the same file already does `min(target-1, len-1)`, so this is a missed clamp, not by design.

- Suggestion: `r = max(0, min(count - 1, len(buf.lines) - 1))`, and add an out-of-bounds `5G` test case.

### B-3 `tools/pack/wiki.py:467-480` — `prune_orphan_pages` unconditionally deletes all non-generated `*.md` under target

- Evidence: in `for existing in target.rglob("*.md")`, except `.git` paths and the four protected names

  `Home.md` / `_Sidebar.md` / `Home.en.md` / `_Sidebar.en.md`, everything else is `unlink()`;

  `run()` (:1419-1467) only does `target.mkdir(parents=True, exist_ok=True)` then calls

  `prune_orphan_pages(target, expected)`, **without checking whether target is a wiki repo** (no `.git` check, no manifest required).

- Reachability: `--target` in `tools/pack/cli.py:105-112` is only used as a plain directory;

  `wiki --target .` (or `--target .trae/documents`) would delete all source Markdown inside the repo.

- Suggestion: before pruning, assert `(target/".git").exists() or target is an empty directory`, and reject a target located inside `repo_root`.

## V. MAJOR (9 items)

| # | Location | Problem | Evidence summary | Verification |
|---|---|---|---|---|
| M-1 | `yate/editor_core/buffer.py:1063-1067` | Line-wise paste (register ends with `\n`): cursor lands on the **next line** after `p`/`P` in the middle of a document, and count paste (`3p`) interleaves block order | Probe: `["aaa","bbb","ccc"]` + cursor `(1,0)` + register `"aaa\n"` → lines correct but cursor `(3,2)` (should be `(2,3)`); last-line branch (:1052) correct | 2/2 (A judged MINOR, took conservative MAJOR) |
| M-2 | `yate/editor_lsp/parsing.py:215` | `for entry_raw in cast(list[Any], raw)`: `TypeError` when `diagnostics` is `null`/missing | `manager.py:550` passes `params.get("diagnostics")`; `client.py:471-491` read loop falls back to `except` → `_fail_pending` + `state=FAILED`, contradicting the function docstring (:191-196) "a single malformed notification must not kill the connection" | 2/2 |
| M-3 | `yate/editor_lsp/manager.py:136-137` | Re-registering a same-name server only `pop`s the old `LspClient` without `stop` → language server subprocess leak | `shutdown_all` (:631) only iterates `self._clients`, the removed item is never cleaned up again; `client.stop()` is the only path that terminates the subprocess | 2/2 |
| M-4 | `yate/editor_view/terminal.py:315` | `render_line` calls `emulator.view_lines()` every line (`editor_term/emulator.py:755-778` does per-line `list(line)` copying all rows) → O(rows²·cols) copy per frame | Textual calls `render_line` line-by-line every frame; `view_lines`'s comment only avoids line-pointer concatenation, not cell copying | 2/2 |
| M-5 | `yate/flows/document_flows.py:400` | `:saveas` uses `Path(text)`, not the same file's `resolve_input_path` (:101-115, `expanduser` + workspace root) | `:e` / async open both go through `resolve_input_path`; Windows shell passes `~` verbatim → lands as literal `~` directory or resolves by process cwd | 2/2 (A judged MINOR, took conservative MAJOR) |
| M-6 | `yate/yaterc.py:201-208` | Three `_extract_*` are outside the `exec`'s `try`; `yaterc_options.py:236` `sorted(...)` raises `TypeError` on mixed-type keys → startup crash | Conflicts with `yaterc.py:195` contract "rc errors only go into `config.errors`" | 2/2 |
| M-7 | `yate/services/fonts.py:387-388` | `cast(dict[str, Any], data.setdefault("profiles", {}))` is runtime-ineffective; old WT `"profiles": [...]` raises `AttributeError` on `profiles.setdefault` | `configure_windows_terminal`'s `try` only covers read/write; `ensure_font` has no catch, breaking the `(bool, message)` contract | 2/2 |
| M-8 | `yate/services/yxp.py:309` | `_verify_digests` does `zf.read(name)` for every member, reading fully into memory, with no `file_size`/total cap anywhere | `.yxp` is external input; high-compression-ratio members can exhaust memory during verification | 2/2 |
| M-9 | `tools/changelog/cli.py:136-140` | Under `--check`, **any** `GitError` `return 0` (prints SKIP), and the 15s timeout in `gitdata.py:47` also raises `GitError` | Real git failure → CI gate silently turns green | 2/2 |

## VI. MINOR

### 6.1 Cross-confirmed (2/2)

| # | Location | Problem |
|---|---|---|
| m-1 | `yate/editor_view/diff_pane.py:362-379` | Inline highlight `span` auto-increments by "non-empty cell", while `cells` is expanded by `theme.expand_char` (tab occupies multiple `" "` cells) → inline highlight on tab-containing lines shifts left (direction corrected by verifier, defect stands) |
| m-2 | `yate/editor_view/find_replace.py:106,256` | Each redraw does two `Path.resolve()` per matched file; root can be hoisted out of the loop |
| m-3 | `yate/extensions/example_ext.py.example:76,89` | Template directly mutates `buf.lines[row]` without calling `mark_content_changed()` (`buffer.py:177-190` explicitly requires it) → copied `:upper` highlight cache / modification marker not refreshed |
| m-4 | `yate/editor_syntax/engine.py:83` | `return ts_backend  # type: ignore[no-any-return]`: this is a mypy code, not recognized by pyright (equivalent to silently ignoring the whole line), should be `cast(SyntaxBackend, ts_backend)` (§4.4) |
| m-5 | `yate/editor_term/emulator.py:276` | `elif ord(ch) >= 0x20` writes DEL (0x7f) into the grid as a 1-wide printable character |
| m-6 | `yate/editor_syntax/regex_backend.py:385` | Truncates by `line.find(spec.line_comment)` before scanning quotes → `key = "a#b"` gets the whole line from `#` painted as comment |
| m-7 | `yate/keymaps/vim.py:388,674,1093,1348` | Bare `assert` on hot paths (disabled under `-O`), inconsistent with `session.py:339` convention "use explicit raise" |
| m-8 | `yate/services/extensions/bridges.py:159-170` | `HighlightExtensionBridge.register` not wired to `_record_undo` (contrast events/ui bridges), `register_language` has no reverse deregistration → language spec lingers after setup-failure rollback (memory state only) |

### 6.2 Main-agent single verification (not entered into Step 5.5 list)

| # | Location | Problem |
|---|---|---|
| m-9 | `yate/editor_core/search.py:100-101` | Search jump writes `buffer.anchor`/`buffer.cursor` directly, bypassing `set_cursor` → `_goal_col` residual (`buffer.py:127-132`) |
| m-10 | `yate/editor_core/document.py:229-230` | `save(path)` rebinds `self.path` before writing to disk; on write failure leaves wrong path and stale `_resolved` |
| m-11 | `yate/editor_core/buffer.py:1030-1031` | Three ineffective assignments inside `delete_to_line_start` (anchor cleared immediately, cursor equal to current value), easily misread as "build selection first" |
| m-12 | `yate/editor_view/chrome.py:181` | Breadcrumb does two `resolve()` per redraw (`refresh_ui` → per keystroke) |
| m-13 | `yate/editor_view/theme_files.py:73` | Failed theme file not added to `_loaded_theme_files` → each `load_theme_paths` re-`exec`s and repeats the same error |
| m-14 | `yate/services/yxp.py:480-484` | Backup read failure only `log.warning`, then still `unlink` → on rollback that file's content is already lost |
| m-15 | `yate/logs.py:347-361` | `_write_header` / `faulthandler.enable` failure branches do not `handle.close()` (handle still inside `try`) |
| m-16 | `yate/session.py:211` | Repeated `old.resolve()` inside loop (loop invariant) |
| m-17 | `yate/services/extensions/loader.py:104-109` | Deduplication loop does `resolve()` per already-loaded item → O(n²) syscalls at startup (`resolved` already computed but not reused) |
| m-18 | `yate/services/shell.py:53` | `except OSError: pass` silently swallows exception (§4.5 requires logging) |
| m-19 | `yate/editor_lsp/parsing.py:67,91,186` | Three `Any` missing `# noqa: Any - <reason>` (same file :124 has it, an omission) |
| m-20 | `yate/editor_view/panes.py:530` | `compose()` missing return annotation (same-package convention `-> ComposeResult`) |
| m-21 | `yate/app.py:175,293` | `watch_theme` / `on_key` missing `@override` (all other hooks in same file have it) |
| m-22 | `yate/keymaps/registry.py:9-11` | Two blank lines after `from __future__` (§1.1 inter-group one blank line) |
| m-23 | `tools/pack/wiki.py:571-577` | `except OSError: pass` silently swallows exception |
| m-24 | `tools/pack/wiki.py:78,844-847` | `GITHUB_WIKI_URL` hardcodes upstream wiki, `--push` unconditionally `remote add github` and pushes (wrong repo in fork scenario; downgraded from sub-agent MAJOR) |
| m-25 | `tools/changelog/cli.py:299` | `--limit` has no range validation; `--limit 0` yields empty history yet still overwrites four changelogs |
| m-26 | `tools/pack/cli.py:246-250` | Fallback `error(...)` after `add_subparsers(required=True)` is unreachable (dead code) |
| m-27 | `tools/pack/rosters.py:21` | `from tools.pack.icon import repo_root` re-exports via detour, should import directly from `tools._util` |

## VII. Withdrawal / Downgrade Records (Skill Step 5 Discipline)

- **Withdrawn**: `tools/pack/wiki.py:629` `subprocess.Popen(..., shell=True)` judged **non-defect** —

  the CLI help for `--translate-cmd` (`tools/pack/cli.py:113-120`) explicitly defines it as

  "shell command translating ... on stdin"; shell semantics is a documented contract, not an injection surface.

- **Downgraded**: `tools/pack/wiki.py:78` hardcoded upstream wiki (sub-agent judged MAJOR) → MINOR:

  `--push` is an explicit maintainer action; failure only yields non-zero exit, no data corruption.

- **Downgraded**: `bridges.py:159` not recording undo (one verifier judged MAJOR) → MINOR: residue is memory-state only,

  disappears on restart, and `api.sprites` side already provides manual `unregister`.

- **Corrected**: `diff_pane.py` highlight misalignment direction is **left shift** (verifier B corrected), defect itself stands.

- **Excluded**: `editor.py:669` "active view written twice" was misread (:674-676 explicitly skips active), not entered into this table;

  `whichkey.refresh()` rebuilds per keystroke (:683) is per-keystroke design explicitly stated in `whichkey_flows.py:91` docstring, not reported.

## VIII. Limitations and Uncovered Areas

- `tests/` (108 `.py` files) not reviewed line-by-line: covered by pyright / 36 architecture guards / full regression,

  internal test-quality issues (e.g., weak assertions) are out of scope for this round.

- The 19 MINOR items in 6.2 are main-agent single verification (not entered into the Step 5.5 dual-validation list), confidence lower than §IV/§V items.

- Performance conclusions are all static hot-path judgments, **no profiler measurement** (§6.3 "no baseless optimization"),

  must be confirmed by measurement before fixing (M-4 / m-2 / m-12 / m-17).

- Package size, smoke / Textual pilot manual visual inspection, real terminal matrix are out of scope for this round.

## IX. Conclusion

- Gates: pyright 0/0/0, architecture 36 passed, coverage 92.06% ≥ 75%, **all exit 0**;

  full regression first run had 1 timing flake (passed on isolated rerun).

- Defects: **3 BLOCKER / 9 MAJOR / 27 MINOR** (all 20 candidates cross-confirmed 2/2,

  plus 19 MINOR from main-agent single verification).

- All three BLOCKERs are "triggerable under normal use": opening a three-way merge with single-side insertion, `5G` under vim,

  `tools.pack.wiki` with wrong `--target`. **Must not be merged to main unmodified before fixing**.

## X. Disposition Status (Backfilled, 2026-10-20)

Fix plan: [`../documents/trae-review-fixes-plan.md`](../documents/trae-review-fixes-plan.md)

(sub-plans `trae-review-fixes-plans/`, waves W-A → W-E serial).

| Scope | Commit | Items | Status |
|---|---|---|---|
| W-A core and LSP | `148fa4a` | B-1, M-1, M-2, M-3, m-9, m-10, m-11, m-19 | 8/8 fixed (red first, then green) |
| W-B widgets and terminal | `29a79d2` | M-4, m-1, m-2, m-5, m-12, m-13, m-20 | 7/7 fixed |
| W-C top-level/flows/keymaps | `b32bd5d` | B-2, M-5, M-6, m-7, m-16, m-22 | 6/6 fixed; **m-21 registered as won't-fix** (pyright proves Textual has no static base member, `@override` illegal) |
| W-D services/syntax/extensions | `41ae9fc` | M-7, M-8, m-3, m-4, m-6, m-8, m-14, m-15, m-17, m-18 | 10/10 fixed (incl. cross-wave LSP / tree-sitter rollback) |
| W-E tools + logs | see `trae-review-fixes-plans/overview.md` §5.1 | B-3, M-9, m-23, m-24, m-25, m-26, m-27, m-28 | 8/8 fixed (after first-round review 2 BLOCKER + 6 MAJOR all resolved, APPROVE) |

Total: **39 fixed + 1 registered won't-fix (m-21) + 1 runtime-added (m-28, fixed)**;

`sanity` item (performance-class M-4) measured benefit was noise-level, kept implementation per criterion and recorded truthfully.

Deviations and measurement basis (incl. B-3 / M-9 criterion redesign, worker thread not writing to terminal, URL anchor parsing) recorded item-by-item in

`trae-review-fixes-plans/overview.md` §5.2, not repeated here.
