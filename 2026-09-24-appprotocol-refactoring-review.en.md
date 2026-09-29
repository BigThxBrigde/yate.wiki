# yate Code Review — Full Code Review — 2026-09-24 (issues/appprotocol-refactoring branch)

## Full Code Review — 2026-09-24 (issues/appprotocol-refactoring branch)

> Review target: all changes on the branch relative to `master` (merge-base `673b077`, HEAD = `33584e6`;
> the working-tree changes were committed with that commit). Scale: 54 commits, 132 files, +16655 / −4469 lines
> (of which `yate/` source accounts for 52 files, +4101 / −3260).
> Method: 5 grouped review subagents (L3/L4 shell, L1 session registry, L2 components, services & flows, L0 kernel & tests)
> → 2 independent verifiers re-checked all 43 findings → lead agent personally verified every Major finding.
> Gates (run by the lead agent): `pyright yate/ tests/ tools/` **0 errors**; `pytest tests/ -q` **all green**.

### Change Overview

**Architecture migration (technical stream):**

```mermaid
flowchart TB
    subgraph BEFORE["重构前 master"]
        OLD["YateApp ~1800 行<br/>业务操作全在外壳"] --> AP["AppProtocol / interfaces.py"]
        OLD --> AF["app_features/*"]
    end
    subgraph AFTER["重构后本分支"]
        APP["YateApp（薄壳）<br/>CSS / 主题 / 生命周期"] --> ED["Editor（L3 新建）<br/>跨协作者的操作"]
        ED --> SE["Session（L1）<br/>Leaf / Split / ViewState"]
        ED --> EV["editor_view（L2）<br/>chrome / panes / terminal 注入协作者"]
        ED --> RG["Registries + Keymaps（L1）"]
        ED --> EX["services/*（L0）<br/>extensions + trust"]
        ED --> CO["editor_core（L0）<br/>buffer / document 原子写"]
    end
    BEFORE -.->|分层重构| AFTER
    style OLD fill:#ffcdd2,color:#7f0000
    style AP fill:#ffcdd2,color:#7f0000
    style AF fill:#ffcdd2,color:#7f0000
    style ED fill:#c8e6c9,color:#1a5e20
    style SE fill:#c8e6c9,color:#1a5e20
    style RG fill:#c8e6c9,color:#1a5e20
```

**Atomic-write save chain (core path of this change, defect locations annotated):**

```mermaid
flowchart LR
    TXT["buffer.get_text()"] --> ENC["encode(encoding)<br/>编码前置"] --> MK["mkstemp 兄弟目录<br/>恒 0600 ⚠Minor"]
    MK --> WR["fdopen + write<br/>⚠Minor fd 边角"]
    WR --> CS{"target.exists()?"}
    CS -->|是| CP["shutil.copystat<br/>❗Major mtime 冻结"]
    CS -->|否| SK["跳过 → 新文件 0600 ⚠Minor（POSIX）"]
    CP --> RP["os.replace<br/>⚠Minor 句柄占用面变宽 / symlink 语义"]
    SK --> RP
    RP --> OK["保存成功"]
    CP -.->|异常| CL["unlink tmp<br/>⚠Minor 顶掉原异常"]
    style CP fill:#ffcdd2,color:#7f0000
    style MK fill:#fff3e0,color:#e65100
    style WR fill:#fff3e0,color:#e65100
    style RP fill:#fff3e0,color:#e65100
    style SK fill:#fff3e0,color:#e65100
    style CL fill:#fff3e0,color:#e65100
```

**Intent of the change**: complete the "de-AppProtocol" layered refactor — delete `AppProtocol` / `interfaces.py` / `app_features/*`;
slim the ~1800-line `YateApp` down to a pure Textual shell (CSS, theme bridge, lifecycle), sinking all editor state and operations into
the newly created L3 `Editor`; create the new L1 `session.py` (pure pane-tree operations with `Leaf`/`Split`/`ViewState`) and `registries.py`
(`ActionRegistry` / `CommandRegistry`); convert all L2 components to constructor injection of concrete collaborators; add `trust.py`
(a workspace trust store, preventing unfamiliar repositories from auto-executing their `./extensions` code); rework `Document.save` into
an atomic write via mkstemp + `os.replace`; expose concrete registries to the extension system through `ExtensionContext`.

**Overall conclusion**: the migration is faithful to the layering plan; all architecture boundaries R1–R11 are in place (no Protocol regression, no TYPE_CHECKING,
R7/R9/R10 verified compliant along the call chains), and all gates are green. However, the refactor introduced **4 reproducible functional regressions** (the Majors below),
plus several pre-existing defects in the heavily reworked files that were not fixed in passing.

### Disposition Summary (backfilled 2026-09-24)

**Majors (4)**: all fixed with guards. M2 / M3 were calibrated via `git blame` as **pre-existing defects**
(introduced by `ecadd41` / `bcd0426`; `2ee2586` / `9fa5ac8` merely moved the code), so the original report's classification
"all introduced by this change" does not hold for these two.

**Minors**: of the 17 introduced by this change, **15 have been handled** (`run_worker` switched to `partial`; `--version` version lines sunk into
`cli.py`; `Editor.message()` restored `refresh_status()` and the `mounted` guard; three docstrings added;
built-in generics in `registries.py`; long lines wrapped; F-key unknown actions uniformly consume the key; trust permissions tightened; false shadowed warning;
explorer `Optional[X]`; palette uses `cell_len`; `document.py` writes new files per umask, no fd leak,
cleanup no longer swallows the original exception, docstring notes symlink/hardlink semantics); **2 explicitly not fixed** (Windows `os.replace`
compatibility surface = an accepted trade-off; stale comment in `test_app_textual.py`), 1 partially (`except BaseException` comment added only on the
`document.py` side). The 10 pre-existing items are out of scope for this round.

**Guard-effectiveness mutation check (2026-09-24)**: all 8 guards of the 7 fix groups in this round underwent **mutation checks** — with the fix
temporarily reverted, the corresponding tests must fail; after restoring, all 8 tests are green — thereby ruling out false guards of the "passes even with the fix reverted" kind:

| Fix | Guard | Reversion method | Result |
|---|---|---|---|
| `cycle_tab` search reset | `test_cycle_tab_resets_the_previous_search` | remove `reset_search()` | ❌ fails ✅ |
| `remove_node` survivor fractions | `..._keeps_each_survivor_fraction` / `..._renormalizes_nested_survivors` | restore positional slicing `sizes[: len(kept)]` | ❌ both fail ✅ |
| trailing-separator path completion | `test_path_prefix_with_trailing_separator_lists_the_directory` | disable the trailing-separator branch | ❌ fails ✅ |
| save resets mtime | `test_save_resets_the_timestamp_and_keeps_permission_bits` | remove `os.utime(tmp)` | ❌ fails ✅ |
| false shadowed warning | `test_rc_declaring_the_bundled_dir_does_not_warn_shadow` | remove the `resolve()` comparison on both sides | ❌ fails ✅ |
| `--version` avoids the TUI stack | `test_version_never_imports_the_tui_stack` | `import yate.editor` in the `--version` branch | ❌ fails ✅ |
| F-key unknown action consumes key | `test_binding_to_an_unknown_action_is_reported_and_consumed` | restore `return self.dispatch(...)` | ❌ fails ✅ |

**Gates (measured by the lead agent)**: `pytest tests/ -q` exit 0, all green; `pyright yate/ tests/ tools/`
**0 errors, 0 warnings, 0 informations**; `tools.smoke_test run --fail-only`
**87/87 scenarios, 907/907 checks** (exit 0).

### 🔴 Critical — none

### 🟠 Majors (4; M2 / M3 calibrated via `git blame` as pre-existing defects)

- [x] **M1 `cycle_tab` loses the search-state reset; search bleed-through after `:bn`/`:bp`** —
  [`editor.py:475-483`](../../yate/editor.py#L475-L483)
  The old `app.py` `cycle_tab` rebuilt the `SearchEngine` after switching; after the refactor it only calls `session.cycle(delta)`,
  whereas `open_path`/`close_tab`/`new_buffer` all reset. `SearchEngine.matches` caches `(row, start, end)` from the **old document**;
  `next()` does not rescan and directly sets the cursor on the new buffer.
  **Repro**: `/pattern` multi-line match in file A → `:bn` switches to file B → highlights drawn on B using A's coordinates;
  `n` jumps to out-of-bounds coordinates. **Fix**: after `show_doc`, add `self.session.reset_search()`.
  *✅ Fixed (2026-09-24): `cycle_tab` adds `self.session.reset_search()` after `show_doc`; guard `test_cycle_tab_resets_the_previous_search`.*

- [x] **M2 `remove_node` mismatched sizes positionally when shrinking a split** —
  [`session.py:303-321`](../../yate/session.py#L303-L321)
  `node.sizes[: len(new_children)]` takes the **first** N−1 sizes instead of the sizes of the **surviving children**
  (children and sizes are parallel by index). **Repro**: a three-pane split with sizes `[0.5, 0.25, 0.25]`; closing the first pane
  → survivors are renormalized to `[0.667, 0.333]`, whereas the correct result is `[0.5, 0.5]`; closing the middle pane mismatches the same way,
  and `panes.apply_sizes` consumes the wrong ratios directly.
  **Fix**: filter `(child, size)` pairs by index first, then normalize using the surviving size list via `_normalized`.
  *✅ Fixed (2026-09-24): filter `(child, size)` pairs first, then normalize with the surviving sizes via `_normalized`.*
  *Attribution calibration (`git blame`): the line existed since `ecadd41`; `2ee2586` merely moved it — a **pre-existing defect**,
  not introduced by this change. Guards: `test_remove_node_keeps_each_survivor_fraction`,
  `test_remove_node_renormalizes_nested_survivors`.*

- [x] **M3 path completion produces corrupted candidates for a trailing-separator prefix** —
  [`prompt_completion.py:107-138`](../../yate/prompt_completion.py#L107-L138)
  `Path("src/")` has its trailing slash swallowed by pathlib normalization → `p.name == "src"`, taking the parent-directory branch;
  `dir_part = prefix[: len(prefix) - len(base)]` = `"src/"[:1]` = `"s"`,
  so candidates become `"s" + entry.name` (e.g. `ssrc`), and the matching scope wrongly extends to the parent directory.
  **Repro**: typing `:e src/` at the workspace root triggers completion and yields garbled strings starting with `s` instead of entries inside `src/`.
  **Fix**: at entry, detect `expanded.endswith(("/", os.sep))`; with a trailing separator, set `parent = Path(expanded)`,
  `base = ""`, `dir_part = prefix`.
  *✅ Fixed (2026-09-24): with a trailing separator, set `parent = Path(expanded)`, `base = ""`, `dir_part = prefix`.*
  *Attribution calibration: existed since `bcd0426`; `9fa5ac8` merely moved it — a **pre-existing defect**. Guard:
  `test_path_prefix_with_trailing_separator_lists_the_directory`.*

- [x] **M4 `copystat` carries the old mtime onto the new file; timestamp frozen after save** —
  [`document.py:140-152`](../../yate/editor_core/document.py#L140-L152)
  `shutil.copystat(target, tmp)` copies atime/mtime in addition to mode; after `os.replace` the file's
  mtime equals the time of the **previous save** rather than now, breaking external consumers (`make`, polling file watchers, backup tools comparing mtimes);
  the old implementation (write_bytes) had mtime = time of save.
  *This item is a side effect of the "PR #13 review fix" copystat metadata-retention scheme above; the docstring presented "copying timestamps" as a
  feature, but that argument only holds for permission bits/ACLs, not for mtime.*
  **Fix**: copy only the mode (`os.chmod(tmp, stat.S_IMODE(...))`), or reset the timestamp after `copystat` via `os.utime(tmp)`.
  *✅ Fixed (2026-09-24): after `copystat`, `os.utime(tmp)` resets the timestamps to now
  (permission bits / xattr still inherited). Guard: `test_save_resets_the_timestamp_and_keeps_permission_bits`.*

### 🟡 Minors (27)

**Introduced by this change (17):**

- [x] **`run_worker` passes bare coroutine objects, contradicting the module's own convention** —
  [`editor.py:667-682`](../../yate/editor.py#L667-L682)
  `only_pane`/`close_pane` pass the `self.panes.only_active()` coroutine object; `_split_pane` in the same file uses
  `partial(...)`, and the `_lsp_documents_closed` docstring explicitly states "never pass coroutines — a worker that never starts
  leaks a never-awaited coroutine". **Fix**: switch to `partial(self.panes.only_active)` etc.
  *✅ Fixed (2026-09-24): switched to `partial(self.panes.only_active)` etc.*

- [x] **`--version` drags in the whole TUI stack** — [`diagnostics.py:24`](../../yate/diagnostics.py#L24)
  The module-top `from yate.editor import Editor` makes the "stays instant" promise of `cli.py --version` fail
  (textual/editor_view/keymaps/services all loaded). Under the R6 constraint, the old TYPE_CHECKING route is unavailable.
  **Fix**: sink `version_lines` into a leaf module, or accept the cost and document it in the docstring.
  *✅ Fixed (2026-09-24): `version_lines` sunk into `cli.py` (a leaf module); `--version` no longer imports
  `yate.editor` / `textual`; guard `test_version_never_imports_the_tui_stack` (subprocess assertion).*

- [x] **`Editor.message()` loses two behaviors versus the old version** — [`editor.py:303-305`](../../yate/editor.py#L303-L305)
  The old version called `status_bar.refresh_status()` after writing the message and had a `mounted` guard; the new version only does `prompt_bar.write`,
  so when extensions notify via `api.message`, mode chips may be briefly stale, and writing happens directly when unmounted.
  **Fix**: restore `refresh_status()` and branch buffering on `self.mounted`.
  *✅ Fixed (2026-09-24): restored `status_bar.refresh_status()` and branching on `self.mounted`.*

- [x] **Three public methods lack docstrings** —
  [`editor.py:439`](../../yate/editor.py#L439), [621](../../yate/editor.py#L621), [1190](../../yate/editor.py#L1190)
  `new_buffer` / `insert_char` / `close_completion`, violating guideline §2.1.
  *✅ Added (2026-09-24): `new_buffer` / `insert_char` / `close_completion`.*

- [x] **New code uses legacy `Dict`/`List` generics** — [`registries.py:17,38,58`](../../yate/registries.py#L17-L58)
  Violates §3.2 "new code must not use Dict/List"; lines 62/71/79 in the same file already use lowercase generics — self-contradictory style.
  *✅ Fixed (2026-09-24): `registries.py` switched to built-in generics.*

- [x] **Line width exceeds the 100 limit** — [`vim.py:106`](../../yate/keymaps/vim.py#L106) (102 characters),
  [`actions.py:38,70-71`](../../yate/actions.py#L70-L71) (102/105/108 characters)
  *✅ Wrapped (2026-09-24): the `vim.py` F5 binding, three `reg(...)` spots in `actions.py`.*

- [x] **Inconsistent behavior when F-key dispatch fails** — [`vim.py:122-128`](../../yate/keymaps/vim.py#L122-L128)
  When an extension-bound F-key action fails, `return dispatch(...)` lets False bubble up, whereas
  the same kind of False in `_extension_binding` is absorbed by `return True` at line 421. Small impact surface (extension failure scenarios only).
  *✅ Fixed (2026-09-24): unified to "report the unknown action, then consume the key", consistent with the absorbed failure in `_extension_binding`;
  guard `test_binding_to_an_unknown_action_is_reported_and_consumed`.*

- [x] **Trust store permission guarantee mismatches the comment** — [`trust.py:61-68`](../../yate/services/trust.py#L61-L68)
  `0o700` only takes effect when the directory is **newly created**; existing permissive directories are not tightened; the store file itself is
  created with the default umask (0644), so the trust list is readable by other users on the same machine; Windows ignores mode (platform-limited).
  **Fix**: `os.chmod` on existing directories (POSIX), or fix the comment.
  *✅ Fixed (2026-09-24): existing directories are also tightened to `0700`; store file `0600` (POSIX).*

- [x] **False shadowed warning when an rc declares the bundled directory itself** —
  [`extensions.py:489-499`](../../yate/services/extensions.py#L489-L499)
  Deduplicating the same resolved path returns its own record; `owner == record` still triggers "shadowed by the bundled default".
  **Fix**: compare `owner.path.resolve() != record.path.resolve()` before warning.
  *✅ Fixed (2026-09-24): compare `owner.path.resolve() != record.path.resolve()` before warning;
  guard `test_rc_declaring_the_bundled_dir_does_not_warn_shadow` (added the same day — the `cf889b5` commit message
  claimed this group had a guard, but it was found missing in testing).*

- [x] **explorer mixes `X | None` with `Optional[X]`** —
  [`explorer.py:124,146-148,157,163`](../../yate/editor_view/explorer.py#L124-L163)
  New signatures use `| None` while the prompt flow in the same file uses `Optional`, violating §3.2. **Fix**: unify on `Optional[...]`.
  *✅ Fixed (2026-09-24): new signatures unified to `Optional[X]`.*

- [x] **palette hint column aligned with `len()` instead of cell count; CJK filenames misaligned** —
  [`palette.py:266`](../../yate/editor_view/palette.py#L266)
  `pad = max(1, 30 - len(display))`; wide characters occupy 2 cells, shifting the hint column leftward line by line.
  **Fix**: switch to `theme.cell_len(display)`.
  *✅ Fixed (2026-09-24): switched to `theme.cell_len(display)`.*

- [ ] **Windows `os.replace` compatibility narrows for externally held handles** —
  [`document.py:149`](../../yate/editor_core/document.py#L149)
  Requires `FILE_SHARE_DELETE`; when antivirus/preview tools hold handles, the old version could save while the new one raises `PermissionError`
  (error path is safe, no data loss, Windows-only).
  *⏸ Not fixed (re-checked 2026-09-24): an accepted trade-off; error path safe, no data loss (Windows-only).*

- [x] **First-save new-file permissions 0600 (POSIX-only)** —
  [`document.py:140-148`](../../yate/editor_core/document.py#L140-L148)
  mkstemp is always 0600 and `copystat` only runs when the target exists; new files land owner-only, whereas the old implementation went through umask (0644).
  **Fix**: when the target does not exist, `os.chmod(tmp, 0o666 & ~umask)`.
  *✅ Fixed (2026-09-24): when the target does not exist, `os.chmod(tmp, 0o666 & ~umask)`;
  guard `test_save_resets_the_timestamp_and_keeps_permission_bits` (covers timestamp/mode together).*

- [x] **Two rare corners of the save path** — [`document.py:144-152`](../../yate/editor_core/document.py#L144-L152)
  ① If `os.fdopen(fd)` itself raises, the fd leaks; ② if `tmp.unlink` in the except block raises, it replaces the original exception
  (`__context__` still leaves a trace). **Fix**: move fdopen into the try; wrap unlink in try/except OSError.
  *✅ Fixed (2026-09-24): `fdopen` moved into the try; cleanup `unlink` wrapped in try/except OSError.*

- [x] **Undeclared symlink/hardlink semantic change** —
  [`document.py:147-149`](../../yate/editor_core/document.py#L147-L149)
  `os.replace` replaces the symlink **itself** with a regular file (the old implementation wrote through to the target); hard links fork.
  **Fix**: resolve before saving, or document the behavior change.
  *✅ Disposed as "documented" (2026-09-24): the docstring notes symlink / hardlink and Windows handle semantics.*

- [x] **Stale comment contradicts the landed behavior** —
  [`test_app_textual.py:3781-3786`](../../tests/test_app_textual.py#L3781-L3786)
  The comment still says the atomic write is a "separate hardening change", though it is already implemented.
  **Fix**: update the comment and assert the on-disk bytes are intact.
  *✅ Fixed (2026-09-24) — comment corrected to "the save itself is atomic (temp file + `os.replace`, encoding before writing to disk)", and a new assertion `target.read_bytes() == "café".encode("cp1252")` added to lock in intact on-disk bytes.*

- [x] **`except BaseException:` lacks a rationale comment** —
  [`pty_proc.py:78`](../../yate/editor_term/pty_proc.py#L78),
  [`document.py:150`](../../yate/editor_core/document.py#L150)
  Other broad catches in the same files all have rationale comments; these two do not (re-raise swallows nothing; purely stylistic).
  *✅ Fixed (2026-09-24) — [pty_proc.py:78](../../yate/editor_term/pty_proc.py#L78) gained a rationale comment (re-raise swallows nothing; settle only guarantees shutdown does not block forever; the document.py side was already added earlier); the :501 observation (`_ConPty.spawn`'s similar broad catch) also got a rationale comment the same day (re-raise cleans up ConPTY/pipe handles, so no failure path leaks).*

**Pre-existing (not introduced by this branch; not fixed in passing in the heavily reworked files) (10):**

- [x] **Operator deletes (`dw`/`d$`) do not write a register; `p` pastes stale content** —
  [`vim.py:477-490`](../../yate/keymaps/vim.py#L477-L490)
  The return value of `buf.delete_selection()` is discarded and the method does not set a register itself; compare the visual path
  (vim.py:217-219), which explicitly writes `buf.register`. Repro: `yy` → move → `dw` → `p` pastes the old line.
  **Fix**: capture the return value and write the register like the visual path. *Pre-existing (same in the old vim.py); real impact, so it stays registered.*
  *✅ Fixed (2026-09-24) — [vim.py](../../yate/keymaps/vim.py) the delete branch captures the `buf.delete_selection()` return value and writes `buf.register` (consistent with the visual path); guards: 3 tests covering `dw`→`p` pasting the deleted word and `yy`→`d$` replacing the register.*

- [x] **Terminal permanently blank and unrevivable after PTY start failure** —
  [`terminal.py:104-121`](../../yate/editor_view/terminal.py#L104-L121)
  `self.proc = proc` is assigned **before** `await proc.start()`; a failed spawn only settles the future without calling
  `_on_exit`, so `dead` stays False → `started` stays True → the reviving branch never triggers; only an app restart helps.
  *Pre-existing (old terminal.py logic identical); this branch moved the spawn lifecycle into the newly written `TerminalPanel`,
  so restoring the contract is the new code's responsibility. **Fix**: in the `spawn_shell` failure branch, reset `proc=None`/`dead=True`.*
  *✅ Fixed (2026-09-24) — [terminal.py](../../yate/editor_view/terminal.py) `await proc.start(...)` wrapped in `try/except Exception`; the failure branch resets `proc=None`, `dead=True`, then re-raises (deliberately not catching BaseException — on cancellation, the reference to the child process already created by the spawn thread is kept for `shutdown()` to reap); guard `test_spawn_failure_marks_the_view_dead_and_revivable` (a second start succeeds; the revival path is reachable end-to-end).*

- [x] **`add_binding` overwrites `_index` but the old binding lingers; duplicate help entries** —
  [`keymaps/base.py:229-240`](../../yate/keymaps/base.py#L229-L240)
  The modals help iterates the `bindings` list and shows two entries for the same raw key. *Pre-existing.*
  *✅ Fixed (2026-09-25, P2 wave 2 SP5): when overwriting the same raw key, the old entry is also removed from the `bindings` list (`_index`/list kept consistent); the docstring documents the replace-in-place semantics. Guards (Keymap layer): `test_add_binding_twice_for_a_key_keeps_one_list_entry` / `test_add_binding_over_a_built_in_key_keeps_one_list_entry`.*

- [x] **visual-mode `gg` never jumps; the condition is dead code** —
  [`vim.py:240-245`](../../yate/keymaps/vim.py#L240-L245)
  `pending` is always empty and `"g"` ∈ `_MOTION_CODES`, so the second branch is unreachable. *Pre-existing.*
  *✅ Fixed (2026-09-25, P2 wave 2 SP5): the dead branch was removed per the sub-plan's default policy (the condition collapses to `key in _MOTION_CODES`; implementing visual gg would be a new feature and was not done); semantics unchanged after removal (under visual, `g` hits the motion table and `code == "g"` breaks immediately). Guard: `test_visual_gg_presses_change_nothing` locks in the post-removal behavior.*

- [x] **Render hot path queries LSP diagnostics twice per line** —
  [`editor_view/editor.py:424,576`](../../yate/editor_view/editor.py#L424-L576)
  `render_line` and `_diagnostic_underlines` each query the same line once (each scan iterates all diagnostics).
  *Pre-existing; this round heavily reworked that file, so the result could be passed along to remove it in passing.*
  *✅ Fixed (2026-09-24) — same as S12 (backfilled earlier for the same item in the 2026-09-16 Suggestion section); guard `test_render_line_queries_diagnostics_once_per_row`.*

- [x] **Doc search re-renders all block widgets on every keystroke with no debounce** —
  [`manual.py:341-379`](../../yate/editor_view/manual.py#L341-L379)
  Large documents lag while typing. *Pre-existing.* **Fix**: debounce with `call_later`, modeled on `EditorView._HIGHLIGHT_DEBOUNCE_S`.
  *✅ Fixed (2026-09-24) — [manual.py](../../yate/editor_view/manual.py) search switched to trailing-edge debounce (`_SEARCH_DEBOUNCE_S = 0.12`, merging queries during the window via `asyncio.get_running_loop().call_later`); Enter-commit flushes first to preserve hit semantics, and the callback carries an `is_mounted` guard; guards `test_doc_search_debounce_merges_rapid_typing` / `test_doc_search_enter_flushes_pending_query_immediately`.*

- [x] **Failed extension modules linger in `sys.modules`** —
  [`extensions.py:389-423`](../../yate/services/extensions.py#L389-L423)
  `sys.modules` is not cleaned after `exec_module` raises. *Pre-existing.*
  *✅ Fixed (2026-09-24) — [extensions.py](../../yate/services/extensions.py) the except branch pops `sys.modules.pop(mod_name, None)` before logging the error; guard: an extension that raises on import → its module name is absent from `sys.modules`.*

- [x] **`bind_key` with a misspelled keymap name silently binds nothing** —
  [`extensions.py:290-301`](../../yate/services/extensions.py#L290-L301)
  `keymaps.get(target)` returning None is skipped without any notice. *Pre-existing.*
  *✅ Fixed (2026-09-24) — [extensions.py](../../yate/services/extensions.py) on a miss, `log.warning` lists the available keymap names; guard: a nonexistent name → a warning is logged and no exception is raised (the guard carries its own handler capture — the `yate` root logger has `propagate=False`, so caplog cannot see it).*

- [x] **L0 config lazily imports L2 `editor_view.theme`; a layering-direction violation** —
  [`config.py`](../../yate/config.py)
  The pre-existing coupling was only made lazy; sinking it later or injecting a callback is recommended, plus registering it in the architecture rules (similar to freezing R11).
  *⏸ Deferred (2026-09-25, P2 decision gate G3): noted "make a refactor plan next time"; then a separate project choosing either sinking or callback injection + registration in the architecture rules.*
  *✅ Landed (2026-09-26): decided on **callback injection** — `load_config` gains keyword-only
  `register_theme` / `load_theme_paths` (PEP 695 aliases); the L4 `cli.py` injects
  `editor_view.theme`'s same-named functions; the default `None` yields a headless UI-free loader (rc calls to
  `register_theme` record a NameError without interrupting; `theme_dirs` only extracts, never loads); `config.py`
  adopts `UI_FREE_FILES` (guard + negative-validation interception in effect); registered in R4 / §4 interaction table / §6.
  Gates measured: architecture 13 passed; pyright whole repo 0; pytest 1218+7 skipped; smoke
  88/88 scenarios · 917/917 checks. Plan comparison and 19-step implementation record:
  [theme-layer-refactor-plans](../documents/theme-layer-refactor-plans/overview.md).*

- [x] **`visible_tree` recursion lacks symlink cycle protection** —
  [`workspace.py:255-272`](../../yate/services/workspace.py#L255-L272)
  The same round already fixed `walk_files`; this recursive path was not covered; expanding a link pointing to an ancestor can stack-overflow. *Pre-existing; limited Windows impact.*
  *✅ Fixed (2026-09-24) — same as S11: `visible_tree` switched to explicit-stack iteration along with S11, adding the same symlink cycle protection as `walk_files`.*

### 💡 Suggestions (12)

- [x] **`KeymapSet` with an empty dict raises a bare `StopIteration`** —
  [`keymaps/registry.py:19-21`](../../yate/keymaps/registry.py#L19-L21)
  An explicit `raise ValueError(...)` locates the problem better.
  *✅ Fixed (2026-09-24) — [registry.py](../../yate/keymaps/registry.py) an empty registry explicitly `raise ValueError("no keymaps registered")`; guards: two `pytest.raises(ValueError)` tests for an empty registry.*
- [x] **Two unrelated types share the name `Action`** (callable alias vs dataclass) —
  [`base.py:160`](../../yate/keymaps/base.py#L160) / [`registries.py:26`](../../yate/registries.py#L26);
  easy to confuse extension authors; the alias could become `ActionFunc`.
  *✅ Fixed (2026-09-25, P2 wave 2 SP5): the alias inside base.py renamed to `ActionFunc` (definition + `KeyBinding.action` + `add_binding` parameter); a repo-wide grep confirmed no external references (`keymaps/__init__` does not re-export; the `docs/` directory does not exist); the `registries.py` dataclass untouched.*
- [x] **`if key == "o": pass` dead code** — [`vim.py:372-373`](../../yate/keymaps/vim.py#L372-L373). *Pre-existing.*
  *✅ Fixed (2026-09-25, P2 wave 2 SP5): removed (`entry` only contains `i/I/a/A`, so the branch is always unreachable).*
- [x] **`dg`/`yg` with an empty motion still report "deleted"/"yanked"** —
  [`vim.py:303-321`](../../yate/keymaps/vim.py#L303-L321): `"g"` should be excluded from operator motions.
  *✅ Fixed (2026-09-24) — [vim.py](../../yate/keymaps/vim.py) the operator-pending state excludes `"g"` (`gg` is a positional jump), falling into the existing unknown-motion discard path; guards: after `dg`/`yg` no message, buffer and register unchanged (verified that `yg` originally went through `yank_selection()`'s else branch and wrongly wrote the whole line into the register).*
- [x] **`handle_key` docstring "every check is pure" is untrue** —
  [`editor.py:529-535`](../../yate/editor.py#L529-L535):
  `try_window_prefix` mutates `_window_pending`, and the popup branch executes `accept_completion`; there is currently no double dispatch,
  but the wording would mislead future maintainers.
  *✅ Fixed (2026-09-25, P2 wave 2 SP6): the docstring was rewritten against the current implementation — truthfully stating that `try_window_prefix` arms/clears the `ctrl+w` pending chord, that the popup branch calls `accept_completion`, and that a `True` return requires the caller to stop the event (R10).*
- [x] **`PromptBar.on_cancel` attribute name falls into Textual's `on_*` reflection namespace** —
  [`commandline.py:213`](../../yate/editor_view/commandline.py#L213)
  An instance attribute, not a class method, and currently no conflicting messages — purely a naming hazard; could become `cancel_hook`.
  *✅ Fixed (2026-09-25, P2 wave 2 SP6): `on_cancel` → `cancel_hook` (the commandline.py definition/attribute/`cancel()` call sites + the editor.py constructor kwarg); a repo-wide grep shows 0 remnants in code (only historical planning documents mention it).*
- [x] **`score += 0  # consecutive: best` dead statement** —
  [`palette.py:58-59`](../../yate/editor_view/palette.py#L58-L59).
  *✅ Fixed (2026-09-25, P2 wave 2 SP6): the dead statement could not be deleted outright (clearing it in the first branch would change the consecutive semantics); changed to assign `penalty` in all three branches and then uniformly `score += penalty` (value-by-value equivalent: +0/+1/+2+gap).*
- [x] **`_last_selected` dangles after deleting the last selected item** —
  [`explorer.py:107,119-123`](../../yate/editor_view/explorer.py#L107-L123)
  `_restore_cursor` clears to `None` on a miss.
  *✅ Fixed (2026-09-24) — [explorer.py](../../yate/editor_view/explorer.py) `_restore_cursor` sets `_last_selected = None` on a miss; guard `test_restore_cursor_forgets_vanished_selection`.*
- [x] **Internal import group not alphabetically ordered** — [`extensions.py:49-53`](../../yate/services/extensions.py#L49-L53).
  *✅ Fixed (2026-09-25, P2 wave 2 SP7): the group reordered into full alphabetical order (`registries` moved up, `trust` moved after `shell`); the diff is only import order.*
- [x] **trust.py uses `Path | None` throughout** ([`trust.py:27,50,71`](../../yate/services/trust.py#L27-L71))
  inconsistent with the guideline `Optional[X]` (same kind as the explorer Minor item; fixed together).
  *✅ Fixed (2026-09-25, P2 wave 2 SP7): three signatures changed to `Optional[Path]` (measured line numbers 45/68/115; added `from typing import Optional`); runtime logic unchanged.*
- [x] **`modified` query does O(N) tuple allocation on every call while dirty** —
  [`document.py:86-88`](../../yate/editor_core/document.py#L86-L88)
  queried by the status bar on every keystroke; the last verdict could be cached by `content_edits` (a code comment already acknowledges the trade-off).
  *✅ Fixed (2026-09-24) — [document.py](../../yate/editor_core/document.py) `modified` memoized by `content_edits` count (returns the cache directly when the count is unchanged; the cache is invalidated at the end of save to prevent a stale True); guard `test_modified_memo_stays_correct_across_save_and_undo` (save invalidation + recompute across undo + redo round trip).*
- [x] **Harness rewritten lines continue `# type: ignore`** —
  [`harness.py:274-283`](../../tools/smoke_test/harness.py#L274-L283)
  tool code follows the old pattern; if this is an established exemption, add a rationale comment for the record.
  *✅ Fixed (2026-09-25, P2 wave 1 SP4): all 7 eliminated rather than archived via comments — 1 via `cast(Callable[..., None], ...)`, 6 deleted directly after their signatures were verified to match exactly; confirmed zero diagnostics under pyright strict.*

### Four-Dimension Conclusions

| Dimension | Conclusion |
|---|---|
| **Functional correctness** | 4 Major regressions (M1–M4) + 2 pre-existing functional defects (operator register, PTY failure deadlock); the remaining logic was compared segment by segment against the old app.py and is faithful: `close_tab`'s LSP notification via the session callback is equivalent, the `content_edits` accounting reasoning is self-consistent, search clamping is correct, and completion debounce and key division of labor have no swallowed-key regression. |
| **Performance** | No new deep loops/duplicated computation. The `modified` O(N) fallback and the un-debounced `manual` are pre-existing; the duplicate diagnostic query in `render_line` is pre-existing but removable in passing; fc-cache carries a timeout and does not block. |
| **Readability & maintainability** | Docstring quality is generally high (prose style + Sphinx references); logs all use `%` placeholders, and no bare except lacks a comment (except the 2 BaseException spots); flaws concentrate in 3 missing docstrings, legacy generics, line width, 3 dead-code spots, and 1 stale comment. |
| **Design quality** | R1–R11 all compliant: app.py is a thin shell, R7 load point correct, R9 ids all passed in by Editor, R10 no double dispatch (including the new "unknown action reported fall-through" path, verified safe along the call chain), R2/R6 zero violations, `__init__.py` laziness achieved. The atomic-write direction is correct with complete failure recovery; the gaps are the three corners: mtime/permissions/handles. The only pre-existing direction violation is config→editor_view (registered). |

### Verification and Confidence Notes

- Every finding was re-checked by **2 independent verifiers** (existence + severity + false-positive exclusion); disagreement handling:
  the operator-register and PTY-failure items were downgraded from Major to Minor as pre-existing (kept, because the impact is real and they touch new-code contracts);
  new-file 0600 was downgraded to Minor as POSIX-only; `PromptBar.on_cancel` stayed a Suggestion because an instance attribute never enters Textual's class scan;
  the `vim.py:106` line width was adjudicated valid by the lead agent's measurement of 102 characters.
- All 4 Majors were **personally verified by reading the code** by the lead agent (not merely citing subagent conclusions).
- Exclusions: wording issues found during verification but not worth a full entry (e.g. "the same file has noqa elsewhere" was inaccurate for document.py)
  were corrected in wording; no entries were dropped wholesale.
