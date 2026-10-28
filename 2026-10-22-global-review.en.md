# 2026-10-22 Full-Repository Global Code Review (master `f7adf9d`, v0.2.12)

- Branch / baseline: `master` @ `f7adf9d` (working tree clean, version v0.2.12)

- Scope: **entire repository** — `yate/` ~140 `.py` (all L0–L4 packages, `flows/`, `extensions/`) +

  `tools/` ~70 `.py` (mdlint / pack / smoke_test / changelog / release / translate / yxp / probes);

  `tests/` not reviewed line-by-line, covered by gates

- Form: **read-only factual document** (`../rules/doc-conventions.md` §二.1) — records only findings and verification conclusions,

  no fix schedule; approved fixes get a separate `.trae/documents/<task>-plan.md`

- Execution: **5 `code-review-expert` agents by domain** (4 main domains + 1 blind-spot supplement), each agent:

  reads `.trae/agents/code-review-expert.md` → loads `python-code-review` and

  `TRAE-code-review` dual frameworks in sequence → merges findings by `file:line` (conflicts resolved by `TRAE-code-review`) →

  performs mandatory self-critique; the lead agent re-reads and verifies every one of the **18 WARNINGs** against source, and personally runs the four gates

- Cross-references: prior full-repo reviews

  [`2026-10-20-full-repo-trae-code-review.md`](2026-10-20-full-repo-trae-code-review.md),

  [`2026-10-18-full-repo-audit-r3.md`](2026-10-18-full-repo-audit-r3.md),

  [`2026-10-17-four-skill-review.md`](2026-10-17-four-skill-review.md)

- Fix plan: [global-review-fixes-plans/overview.md](../documents/global-review-fixes-plans/overview.md)

  (all 38 items completed; execution log in that overview §八)

## I. Gate Retests (run personally by lead agent, this session)

| Gate | Command | Result |
|---|---|---|
| pyright strict | `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | **0 errors / 0 warnings / 0 informations**, exit 0 |
| Architecture guard | `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | **36 passed**, exit 0 |
| Coverage | `.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75 -n auto` | **2858 passed / 9 skipped**, coverage **91.96% ≥ 75**, exit 0 (142.98s) |
| Smoke | `.venv\Scripts\python.exe -m tools.smoke_test run --jobs 4` | **112/112 scenarios, 1354/1354 checks**, exit 0 (87.39s) |

Note: coverage is measured over `--cov=yate`; `tools/` is excluded from the coverage gate and only covered at the type level by pyright.

## II. Execution Approach

1. **Partitioning**:

   - **A** L4 shell + L3 scheduling core (`app/cli/__main__/editor/actions/commands/registries/session/`

     `diagnostics/dist_meta/paths/config/yaterc*/logs`);

   - **B** L3 flow modules (`flows/*`) + extension system (`services/extensions/*`, `extensions/*`)

     - remaining `services/*` modules;

   - **C** L2 component `editor_view/*` + L1 `keymaps/*` + `keyproto/*`;

   - **D** L0 leaf packages (`editor_core` / `editor_lsp` / `editor_syntax` / `editor_term` /

     `editor_sprites`) + `tools/*`;

   - **E supplement**: `manual.py` / `diff_pane.py` / `themes.py` / `icons.py` not deeply reviewed in C/D self-reports,

     remaining `vim.py` sections (all 1368 lines), `ts_backend/languages.py`, `tools/smoke_test` scenarios and reports.

2. **Dual-framework merge**: each agent first runs the `python-code-review` six-dimension framework, then re-runs independently with `TRAE-code-review`;

   the two finding sets are aligned by location; on conflict `TRAE-code-review` wins; items reported by only one side are kept

   and tagged with their source. This round had **no conclusion conflicts** in any domain.

3. **Mandatory self-critique**: re-read evidence for each item, remove false positives, correct severity, record status; the lead agent then re-reads source to verify all WARNINGs

   (see "Lead agent verification" under each item).

## III. Summary of Findings

**0 CRITICAL / 18 WARNING / 20 SUGGESTION. All four gates green; no defect triggered under normal use found;

all 18 WARNINGs are latent defects or risk surfaces not covered by tests.**

| Domain | WARNING | SUGGESTION |
|---|---|---|
| L4/L3 core | 1 | 3 |
| flows / services / extensions | 2 | 3 |
| editor_view / keymaps / keyproto | 6 | 2 |
| L0 leaf packages / tools | 7 | 8 |
| Supplement (editor_view blind-spot / vim / smoke) | 2 | 4 |
| **Total** | **18** | **20** |

## IV. WARNING (18)

### L4/L3 core (1)

**W-01 `language_servers[].filetypes` not trimmed of whitespace, silently produces LSP config that never matches**

[yaterc_options.py:590-603](../../yate/yaterc_options.py#L590-L603):

`filetypes = [ft.lstrip(".") for ft in filetypes]` only strips the leading dot; `_require_str_list`

([:646-660](../../yate/yaterc_options.py#L646-L660)) only rejects all-whitespace items and returns the original string,

so `" py "` is accepted. This value is then written as a `_by_filetype` key in

[manager.py:186-189](../../yate/editor_lsp/manager.py#L186-L189), and never matches any document

filetype (the comment already declares the canonical-form intent). Fix: `ft.strip().lstrip(".")`; if empty after `.strip()`

follow the existing `any(not ft)` rejection path.

**Lead agent verification**: source matches `_require_str_list` behavior; confirmed.

### flows / services / extensions (2)

**W-02 Replace-confirm loop counts "skip" toward "replaced" count**

[prompt_flows.py:147-150](../../yate/flows/prompt_flows.py#L147-L150),

[:184-190](../../yate/flows/prompt_flows.py#L184-L192): the `n` branch executes

`self._confirm_done += 1  # skip the match _advance selected`, while `_finish_or_advance`

uses the same counter to build the closing message `replaced {self._confirm_done} occurrence(s)`. A fully `n` run (0 actual

replacements) still reports "replaced N occurrence(s)"; mixed y/n also over-reports. Existing tests only cover "all y" and

"n then q". Fix: use a separate `_replaced` counter incremented only when `replace_current()` returns True, and reset it in

`_end_confirm`; add a `y, n, y` case.

**Lead agent verification**: counter reuse path confirmed.

**W-03 Opening a document does not handle `OSError`: sync path crashes on startup / async path silently fails**

[document_flows.py:171-188](../../yate/flows/document_flows.py#L171-L188) (sync),

[:190-205](../../yate/flows/document_flows.py#L190-L205) (async) only handle "non-text file returns None";

[session.py:96-115](../../yate/session.py#L96-L115) `Document.open(path)` →

`read_bytes()` can raise `PermissionError`/`OSError` (file in use, insufficient permissions; `.py`/`.txt` are judged text directly via

`is_text_file` without a read probe). The sync path (startup target / open after explorer creation) has no fallback and exits directly via the process-level exception hook; the async path (`:e`/`:sp`, `exit_on_error=False` worker) only goes to

the devtools log. [overlay_flows.py:160-163](../../yate/flows/overlay_flows.py#L160-L163) already sets a precedent with `except OSError` for the same

risk. Fix: catch `OSError` in both places → warn on the message line and return `None`.

**Lead agent verification**: `session.open` does no exception translation; confirmed.

### editor_view / keymaps / keyproto (6)

**W-04 Zero-width characters make rendering and cursor coordinate systems inconsistent**

[cells.py:97-118](../../yate/editor_view/cells.py#L97-L118) `cell_offsets` for

`cell_width == 0` still advances one cell via `max(1, …)`, while

[:121-131](../../yate/editor_view/cells.py#L121-L131) `expand_char` appends combining marks to the previous cell

(occupying 0 cells). [editor_view/editor.py:385-390](../../yate/editor_view/editor.py#L385-L390) uses both

(cells for fixed width, offsets for positioning), so after a combining mark the cursor/selection/syntax highlighting all shift right. Fix: `cell_offsets`

reuses the previous cell's offset for zero-width characters.

**W-05 `chr()` does not validate range, can permanently terminate the input thread**

[frames.py:94-97](../../yate/keyproto/frames.py#L94-L97): `char_text` directly does

`chr(self.char)`; frame fields are arbitrary decimals (module docstring states frame input is unauthenticated). `CSI 1114112;…_` triggers

`ValueError` → [driver_windows.py:238-242](../../yate/keyproto/driver_windows.py#L238-L242)

blanket `except Exception` logs and exits the monitor loop, after which the keyboard is fully dead (only visible in logs).

Fix: `if not 0 <= self.char <= 0x10FFFF: return ""`.

**Lead agent verification**: `_decode_frame` already guards empty fields, only the range is missed; exception catch location confirmed to end `run()`.

**W-06 `;` / `,` report "unknown action: find repeat" when no history find exists**

[vim.py:738-740](../../yate/keymaps/vim.py#L738-L740): repeat-find only when `self.last_find is not None`,

otherwise falls through to `_extension_binding` ([:265-278](../../yate/keymaps/vim.py#L265-L278));

the table entry [vim.py:163-164](../../yate/keymaps/vim.py#L163-L164) has action name `"find repeat"`,

which is registered nowhere in the repo (grep finds only this one occurrence), ultimately printing unknown action in the status bar. Fix: in the empty state explicitly

`return True` or remove that table entry.

**W-07 `parse_key` silently drops unknown modifier words**

[keys.py:93-107](../../yate/keymaps/keys.py#L93-L107): after `modifiers = set(tokens[:-1])`

only shift/alt/ctrl are recognized; `<meta-s>`/`<cmd-s>`/typo `<ctr-s>` all return `"s"`, so extension bindings silently bind to the bare key; the same function explicitly `raise`s for unrepresentable shift/ctrl combos ([:114-130](../../yate/keymaps/keys.py#L114-L130)).

Fix: unknown modifier words always `ValueError`.

**W-08 vim NORMAL count state leaks after non-motion commands**

[vim.py:764-830](../../yate/keymaps/vim.py#L764-L830): the `u` / `ctrl-r` / `J` / `ctrl-d,u,f,b`

/ `i` / `o` / `O` branches all fail to clear `count_str` (`_exit_multi` does not clear), and insert-mode Esc does not call

`_clear_pending`. Probe repro: after `3 i X <Esc>` press `x` to delete 3 chars; after `3 u` then `x` also deletes 3.

Same class as the already-fixed R-57 (`d2dd`); existing case only pins `d2dd`

(`tests/test_vim_keymap.py:1689`). Fix: these branches uniformly call `_clear_pending()` (or consume the

count per vim semantics); add cases.

**Lead agent verification**: none of the listed branches have a cleanup call.

**W-09 `validate_theme` misses 20+ color fields, illegal user theme crashes at render time after registration**

[themes.py:461-532](../../yate/editor_view/themes.py#L461-L532) only iterates

`_MAPPED_COLOR_FIELDS` (13 fields), while the module docstring

([:19-22](../../yate/editor_view/themes.py#L19-L22)) promises "every color must parse";

`selection_bg` / `match_bg` / `on_accent` / `mode_*_bg` / `syn_*` etc. are unchecked, yet consumed directly by

[find_replace.py:342](../../yate/editor_view/find_replace.py#L342) (Rich markup),

[themes.py:125-135](../../yate/editor_view/themes.py#L125-L135) (`Style(color=...)`),

[statusbar.py:68-74](../../yate/editor_view/statusbar.py#L68-L74). Probe:

a theme with `match_bg='not-a-color'` / `syn_keyword='nope'` returns empty from `validate_theme()`, then later

`StyleSyntaxError` / `ColorParseError`. Fix: iterate all color slots via `dataclasses.fields`.

### L0 leaf packages / tools (7)

**W-10 Whole-word search loses boundary anchors in regex mode**

[project_search.py:59-68](../../yate/editor_core/project_search.py#L59-L68):

`rf"(?:(?<=\W)|^){pattern}(?=\W|$)"` does not group `pattern`, so top-level `|` breaks the anchors.

`foo|bar` + `whole_word` produces `(?:(?<=\W)|^)foo|bar(?=\W|$)`: `xbar` matches `bar` (missing leading boundary),

`foobar` matches `foo` (missing trailing boundary). Fix: `rf"(?:(?<=\W)|^)(?:{pattern})(?=\W|$)"`.

**Lead agent verification**: concatenation code confirmed.

**W-11 Negative line numbers returned by LSP are not clamped, can collapse the document into one line**

[parsing.py:117-125](../../yate/editor_lsp/parsing.py#L117-L125): `_range_from` only `int()`,

`_range_to_buffer_cols` only protects "column fetch" with `0 <= r < len(lines)`, the returned `r0/r1` are not clamped;

[completion_flows.py:319-332](../../yate/flows/completion_flows.py#L319-L332) sends

`(r0, c0)` straight to `replace_range`, [buffer.py:399-406](../../yate/editor_core/buffer.py#L399-L406)

`_delete_range` uses Python negative indexing for negative line numbers. Probe:

`TextBuffer('aaa\nbbb\nccc\nddd').replace_range((-1,0),(2,0),'X')` → `['Xccc']`, four lines become one.

Fix: clamp line/col to `[0, len(lines)-1]` / line length (discard out-of-range completion if necessary).

**Lead agent verification**: the three-segment consumption chain is consistent in source; recoverable via Ctrl+Z, so kept as WARNING rather than CRITICAL.

**W-12 `max_file_bytes` is checked after reading the whole file, rate limit does not protect memory**

[project_search.py:145-152](../../yate/editor_core/project_search.py#L145-L152):

`data = path.read_bytes()` is followed by `if len(data) > max_file_bytes`; a 2 GB file is still read fully

then discarded, contradicting the docstring "are skipped" semantics. Fix: compare `path.stat().st_size` first.

**Lead agent verification**: order confirmed.

**W-13 ConPTY read loop reuses un-reset `read_bytes`, failed read re-emits old chunk**

[pty_proc.py:600-620](../../yate/editor_term/pty_proc.py#L600-L620): `read_bytes` is initialized only once outside the loop;

on `ReadFile` failure it does not write the count, but the code does `count = read_bytes.value` /

`if count: emit_output(...)` first, then checks `if not ok … break`. One failed read re-posts the previous terminal

bytes before exiting (screen ghosting). Fix: set `read_bytes.value = 0` before each call, or change to `if ok and count`.

**Lead agent verification**: order and init position confirmed.

**W-14 Orphan English wiki pages are never cleaned up**

[wiki.py:1534-1539](../../tools/pack/wiki.py#L1534-L1539): `digests[page.zh_target]`

only records the Chinese target; [wiki.py:1613-1652](../../tools/pack/wiki.py#L1613-L1652)

`recorded = set(manifest)` therefore only contains `*.zh.md`, while

[`prune_orphan_pages`](../../tools/pack/wiki.py#L566-L595) only deletes files where `posix in recorded`.

After the source doc is deleted, `foo.en.md` is in neither keep nor recorded → permanently lingers, contradicting the docstring

"Deletes generated wiki pages whose source document no longer exists" (existing test only asserts zh orphans). Fix: manifest also records/derives en targets.

**Lead agent verification**: `recorded = set(manifest)` and manifest only writing zh keys confirmed.

**W-15 `crlf` rule never triggers**

[lint_lua.py:243-253](../../tools/lint_lua.py#L243-L253): `path.read_text(encoding="utf-8")`

universal newlines normalizes any platform's `\r\n` to `\n`, so `if "\r" in source` can only match a lone `\r`

(old Mac); all CRLF files are missed, while the module docstring explicitly lists "crlf LF line endings only".

Fix: `path.open(encoding="utf-8", newline="")` (precedent at

[mdlint/lint.py:147](../../tools/mdlint/lint.py#L147)).

**Lead agent verification**: read mode confirmed.

**W-16 `yxp --create … --force` does `rmtree` on any same-named directory**

[yxp/cli.py:246-264](../../tools/yxp/cli.py#L246-L264): `if target.exists(): …

shutil.rmtree(target)` does not verify the target is a scaffold (no manifest / marker check), yet the docstring claims

"an existing **scaffold** directory of the same name is removed"; running

`--create foo --force` inside an existing project directory deletes that directory entirely (unrecoverable). Fix: only allow deletion when the target contains `MANIFEST_NAME` and the name matches, otherwise require explicit confirmation.

**Lead agent verification**: delete path unconditional; confirmed.

### Supplement (2)

**W-17 Smoke report counts "crashed scenarios" as passed**

[report.py:219-235](../../tools/smoke_test/report.py#L219-L235): grouped table

`passed = sum(1 for r in group if r.fail_count == 0)` does not look at `r.error`; while

[:356-374](../../tools/smoke_test/report.py#L356-L374) summary and CLI exit code use

`fail_count == 0 and r.error is None`. A crashed scenario has empty checks → fail_count 0, so the grouped subtitle shows

`1/1 scenarios` with a green check, while exit code is 1 — two conclusions in one report. Fix: add `and r.error is None` in both places.

**W-18 Smoke scenarios rely on fixed sleeps for debounce to settle**

[regression.py:23-26](../../tools/smoke_test/scenarios/regression.py#L23-L26) defines

`_SETTLE_S = 0.3`, used to wait for the 0.12s autocomplete debounce + worker settle (comment: "so a late

popup.show() cannot race an assertion"); used at

[:262](../../tools/smoke_test/scenarios/regression.py#L262), 266, 279, 284, 299.

Violates `../rules/python-coding-style.md` §4.7 "assertions must not depend on real sleep durations"; under `--jobs 4` a

worker slower than 0.3s causes flakiness. The same file already has a `wait_until` precedent. Fix: monkeypatch the debounce constant or switch to

`wait_until(pilot, lambda: …)` polling a predicate.

## V. SUGGESTION (20)

| # | Location | Issue and Suggestion |
|---|---|---|
| S-01 | [app.py:103-111](../../yate/app.py#L103-L111), [theme.py:98-108](../../yate/editor_view/theme.py#L98-L108) | yaterc `theme` and `--theme` are passed as-is to exact-match `set_theme`, while `Editor.set_theme` first does `strip().lower()`; case/whitespace input reports unknown theme at startup. Suggest normalizing uniformly at the L4 entry |
| S-02 | [config.py:66-67](../../yate/config.py#L66-L67), [diagnostics.py:171-173](../../yate/diagnostics.py#L171-L173) | `Any` annotations missing `# noqa: Any - <reason>` (python-coding-style §3.3; sibling `yaterc_options.py` already annotates per spec) |
| S-03 | [editor.py:727-734](../../yate/editor.py#L727-L734) vs [:768-771](../../yate/editor.py#L768-L771) | `ctrl+space` branch sits before the `prompt_bar.active_mode` early return, so when the command line is active it may pop editor completion above it (code-path reasoning, no pilot repro) |
| S-04 | [data_store.py:54-57](../../yate/services/data_store.py#L54-L57) | Drive-letter check misses `C:foo/bar` (drive-relative) form: POSIX accepts, Windows rejects, contradicting the docstring's portability promise (still within data_root, no escape risk) |
| S-05 | [api.py:254-267](../../yate/services/extensions/api.py#L254-L267) | `buffer` / `doc` / `workspace` public properties lack return annotations (python-coding-style §3.1; pyright strict does not flag this) |
| S-06 | [user_setup.py:274-279](../../yate/services/user_setup.py#L274-L279) | `cleanup_defaults`'s `any(base.iterdir())` is outside the try, so an unreadable directory throws `OSError` into the "error collection" function; reuse `_cleanup_plan`'s entries or `suppress(OSError)` |
| S-07 | [terminal.py:393-416](../../yate/editor_view/terminal.py#L393-L416) | `_cell_style(cell: Any, t: Any)` / `_cursor_style` use `Any` to hide the readily available `Cell` and `theme.Theme` |
| S-08 | [find_replace.py:102-125](../../yate/editor_view/find_replace.py#L102-L125) | Render path calls `path.resolve()` per file group (`root.resolve()` participates in lru key), first-result render does a synchronous stat per hit file; suggest resolving root once and pushing it down to the worker |
| S-09 | [vim.py:500-603](../../yate/keymaps/vim.py#L500-L603), [:1254-1256](../../yate/keymaps/vim.py#L1254-L1256) | VISUAL mode has no prefix state, `g`/`f`/`F`/`t`/`T`/`r` are silently swallowed; manual [manual.en.md:599-601](../../yate/resources/manual.en.md#L599-L601) claims "motions extend the selection". Reuse `self.prefix` or explicit fall-through and document it |
| S-10 | [vim.py:1260-1299](../../yate/keymaps/vim.py#L1260-L1299), [manual.en.md:546](../../yate/resources/manual.en.md#L546) | `dj`/`dk`/`dG` delete character-wise rather than vim's line-wise semantics (`dj` leaves a half line); switch to linewise or note "character range only" in the manual (docstring already states charwise) |
| S-11 | [manual.py:477-485](../../yate/editor_view/manual.py#L477-L485) | worker `exit_on_error=False`, read only catches `OSError`; an escaping `UnicodeDecodeError` leaves the viewer permanently loading (same file's `_render_or_failure` already argues this risk). Catch `Exception` + `log.exception` and degrade to an error line |
| S-12 | [languages.py:280-295](../../yate/editor_syntax/ts_backend/languages.py#L280-L295) | `load_language` accepts any name, `drop_language` returns immediately for `BUILTIN_PACKS` names; an extension registered under a builtin language name then rolled back does not unload. `load_language` should reject or flag-overwrite builtin names |
| S-13 | [pty_proc.py:511-519](../../yate/editor_term/pty_proc.py#L511-L519) | Second `CreatePipe` failure raises directly, first pipe `in_read/in_write` not closed (leaks 2 handles per occurrence) |
| S-14 | [buffer.py:1047-1060](../../yate/editor_core/buffer.py#L1047-L1060) | Pasting an empty line at last line: when `text[:-1]` is empty, `move_line_end(); move_left()` moves left from column 0 to the end of the previous line, landing the cursor on the wrong line; only `move_left()` when `text[:-1]` is non-empty |
| S-15 | [release/cli.py:119-129](../../tools/release/cli.py#L119-L129), [:280-286](../../tools/release/cli.py#L280-L286), [:363-368](../../tools/release/cli.py#L363-L368) | Snapshot `read_text` / rollback `write_text` "byte-exact" depends on the working tree being exactly CRLF; when `autocrlf=input/false` is detected, rollback is not byte-for-byte identical. Use `read_bytes`/`write_bytes` |
| S-16 | [translations.py:31-52](../../tools/changelog/translations.py#L31-L52) | On `zh_overrides.json` syntax error, `JSONDecodeError` bubbles straight into a traceback (`changelog/cli.py` has no fallback); catch and emit a single-line `error:` + exit 1 |
| S-17 | [search.py:151-172](../../yate/editor_core/search.py#L151-L172) | `replace_all` directly writes `buffer.lines[row] = "".join(out)`; a replacement string containing `"\n"` breaks the line invariant (UI cannot input newlines, only extensions/API can reach it); switch to `replace_range` or reject |
| S-18 | [diff.py:56-63](../../yate/editor_core/diff.py#L56-L63) | `align(row)` has no bounds check, `align(-1)` silently returns the last-row mapping; add `0 <= row < len(...)` validation |
| S-19 | [protocol.py:161-173](../../yate/editor_lsp/protocol.py#L161-L173) | Docstring claims tolerance of bare OS paths, but `C:\foo\bar` is parsed by `urlparse` as scheme=`c`, returning `Path('\\foo\\bar')` (drive letter lost); detect single-letter drive-letter prefix and pass `Path(uri)` as-is |
| S-20 | [document.py:86-95](../../yate/editor_core/document.py#L86-L95) | `_decode` prefers `utf-8`; a BOM file leaves `\ufeff` as the first character of the first line (affects cursor/column computation/search); use `utf-8-sig` then `utf-8`, keeping the writeback consistent |

## VI. Self-Critique Register (removed / downgraded items)

Each domain performed a mandatory self-critique before output; main removals follow (kept for traceability):

- **Domain A removed**: `registries.unregister` rollback drops builtin entries (`ExtensionAPI` already snapshot-restores),

  `ctrl+@` behavior when unfocused (`TerminalPanel.on_key` consumes it itself), `ctrl+w` swallowed by window chord

  (`try_window_prefix` checks `active_mode` first), `diagnostics` concern over `root_markers=None`

  (type always has a default), `YateApp.self.config` override (Textual `App` has no such member),

  `session.retarget` stale path (`Document.path` setter invalidates `_resolved`), `Leaf.states`

  unbounded growth (no measured impact); one WARNING downgraded to SUGGESTION (theme case consistency).

- **Domain B removed**: `shell.run_shell` Windows UTF-8 garbling (probe not reproduced), `open_diff` catch surface

  (`_decode` never raises), `Workspace.validate_name` keeping device names (caller already catches `OSError`),

  `:saveas` root-dir linkage (consistent with `open_target` strategy), extension load-count口径 (de-dup already documented),

  synchronous `api.shell` blocking (docstring explicitly states design).

- **Domain C removed**: statusbar non-str provider (unreachable, unproven), `terminal.on_paste` empty stub consumes nothing

  (no other Paste handler, no consequence); `find_replace` render-time `resolve()` downgraded from WARNING to

  SUGGESTION (lru cache only on first frame).

- **Domain D removed**: `manager.ensure_client` STARTING client (unreachable inside `_starting` table),

  `LspClient.start()` cancel path (covered by `stop()`/`shutdown_all()`), `PtyProcess.write` UI blocking

  (docstring declares bounded), `_ConPty` per-block copy / `notify_edit` per-key `get_text()` (premature optimization),

  `win32im_probe` missing `__main__` guard (one-off probe); two WARNINGs downgraded

  (`CreatePipe` leak → SUGGESTION; release byte-exact → SUGGESTION).

- **Domain E removed**: `_warn_degraded_once` invisible without tracing (comment and implementation mismatch, no behavior loss),

  `_schedule_rerender` timer not cancelled (no correctness impact), same-name override of builtin theme (possibly a feature);

  `manual` doc read downgraded from WARNING to SUGGESTION (low trigger probability, Esc to exit).

## VII. Coverage Gaps and Review Blind Spots

- Coverage (branch mode, `--cov=yate`): total **91.96%** (16274 statements / 1047 missed, 499

  partial branches). Relatively weak: `keyproto/driver_windows.py` **26%** (122-242, 259-294, Windows real-driver wholly untested), `flows/shell_flows.py` 63%, `extensions/example_ext.py.example` 48%,

  `editor_term/pty_proc.py` 81% (228-351), `editor_term/shells.py` 78%,

  `editor_view/explorer.py` 81%, `cli.py` 86%, `user_setup.py` 80%.

- `tools/` is outside the coverage measurement surface (only covered at the pyright type level).

- Parts still not deeply reviewed after this supplement: `editor_syntax/langdefs.py`'s 757-line language data table (only construction /

  registration / parsing sections verified), `editor_sprites/chars/*` bitmap data (relies on import-time `_validate` unified check),

  `tools/smoke_test`'s `harness.py` / `cli.py` / `baselines.py` (cross-checked only). All are declarative

  data or test infrastructure.

## VIII. Caliber Notes

- Rule text [architecture-boundaries.md](../rules/architecture-boundaries.md) §三.7 records

  `editor.py` line count as 1060 (retested 2026-10-20); this round measured **1133 lines**; `SIZE_EXEMPT_FILES`

  stores only file names, not line counts, so the guard is unaffected — suggest syncing the rule text on next edit.

- Architecture guard measured 36 items, consistent with the 36-item list in rule §六.

- Full gate commands match the CI caliber (`-n auto` / `--jobs 4`); all passed on first try this round, no parallel timing failures.
