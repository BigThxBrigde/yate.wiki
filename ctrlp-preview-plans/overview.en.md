# ctrlp-preview Master Plan (issue IKJRGP)

> Source: `https://gitee.com/jermaine/yate/issues/IKJRGP`

> —— Preview feature when searching files via Ctrl+P (enhancement).

> Branch `feat/ctrlp-preview`, worktree `../yate-ctrlp-preview` (independent sandbox rebuilt,

> `python -c "import yate"` self-proves pointing to this worktree).

The Ctrl+P file search palette gains a preview pane: previews the content of the currently highlighted file, with automatic syntax highlighting by filetype; yaterc configures the toggle/position/width/large-file cap via the `file_preview` dict item; reading and tokenizing never block the UI thread.

## I. Goals and Non-Goals

### Goals

1. Preview pane: In `PaletteScreen` file mode, show the read-only content of the file pointed to by the input box + result list cursor beside it, reusing the `editor_syntax` token pipeline and theme syntax palette for automatic highlighting.

2. Configuration: yaterc adds the `file_preview` dict item

   (`enable` / `position` / `size` / `max_lines` / `max_size`),

   with parsing mode aligned to the existing `screen_saver` precedent (frozen dataclass + per-field validation + errors into `config.errors` + post-declared whole-dict replacement).

3. Large-file and binary protection: line/byte cap truncation, binary sniffing skip,

   tokenizing and file reading both in an exclusive worker thread, mtime/size invalidation-key cache.

### Non-Goals

- Does not support `up` / `down` preview positions (the palette is a centered narrow-and-tall modal; side-by-side split is the only meaningful layout;

  `position` values reserve room for extension, but this iteration only accepts `right` / `left`).

- No in-preview-pane search/jump (fzf's preview is also preview-only).

- commands mode (Alt+Shift+P) does not involve preview.

- No pygments / Textual `Syntax` widget (highlighting must go through yate's own syntax layer,

  consistent with editor coloring, see §IV).

- With `file_preview.enable = False`, palette behavior is **byte-for-byte identical** to current

  (DOM, key paths, and rendering logic all unchanged).

## II. Investigation Facts (design basis; paths relative to repo root)

| Fact | Location |
|---|---|
| Ctrl+P entry: `OverlayFlows.open_file_palette()` → `_palette("files")` | `yate/overlays.py:108-116` |
| `_palette()` constructs `PaletteScreen` and injects collaborator objects | `yate/overlays.py:170-182` |
| `OverlayFlows.__init__` already holds `self.config: YateConfig` | `yate/overlays.py:41,60` |
| `PaletteScreen(ModalScreen[None])`: `__init__` injects workspace/commands/actions/callbacks; entry payload is a `Path` | `yate/editor_view/palette.py:74-146` |
| File index built in worker thread (`asyncio.to_thread` + `is_mounted` race check precedent) | `yate/editor_view/palette.py:173-185` |
| `fuzzy_match` / `refilter()` / `MAX_VISIBLE = 12`; result Rich Text render reads `theme.active()` | `yate/editor_view/palette.py:36-71,187-252` |
| Cursor movement handled in `on_key` (Screen level); up/down branches only call `_render_results()`; tab/ctrl+n/up/down all `event.stop()` | `yate/editor_view/palette.py:299-317` |
| Layout: inside `#palette` (70% width, 14 lines) are `#palette-input` + `#palette-results`; component's own tcss via `load_tcss` | `yate/resources/palette-screen.tcss` |
| Highlight entry `tokenize_document(lines, filetype) -> list[list[Token]]`: tree-sitter first, regex fallback, unknown type yields zero tokens; thread-safe pure function (used by editor worker) | `yate/editor_syntax/engine.py:86-97` |
| `Token(start, end, kind)`; `SYNTAX_KINDS` is the kind → theme-attribute contract | `yate/editor_syntax/tokens.py:17-44` |
| `Theme.syntax_style(kind, bgcolor) -> rich.style.Style` (comment gets italic) | `yate/editor_view/theme.py:110-126` |
| filetype detection = path suffix lowercased and dot-stripped (`Document.filetype` logic) | `yate/editor_core/document.py:168-180` |
| Precedent of "tokenize in thread, Text assembly in UI thread" division of labor | `yate/editor_view/editor.py:500-579` |
| L2 component importing `yate.config` precedent | `yate/editor_view/terminal.py:23` |
| `screen_saver` dict-item precedent: `ScreenSaverConfig` + `_extract_screen_saver` | `yate/config.py:97-134,446-561` |
| How `YateConfig.screen_saver` field is attached | `yate/config.py:184` |
| Large-file rejection precedent: `MAX_DIFF_LINES = 20000` | `yate/editor_view/diffview.py:70` |
| Binary sniffing: `Workspace.is_text_file(path)` (suffix + first 2048 bytes, staticmethod) | `yate/services/workspace.py:389+` |
| slim scrollbar per-widget injection precedent (overlay scenario) | `yate/editor_view/manual.py:223` |
| yaterc manual bilingual-sync hard constraint; `yaterc.example` sample; manual §3.8 palette section | `yate/docs/yaterc.en.md` / `yaterc.zh.md` / `yaterc.example` / `yate/resources/manual.en.md:304-309` |
| pilot precedent: `_Host(App)` + `push_screen` + `run_test(size=(100,30))` + `pilot.pause()`; `conftest.wait_until` | `tests/test_diffview.py:34-96` |
| config dict-item test precedent (`_load` helper) | `tests/test_config.py:18-30,824-865` |
| No existing dedicated `PaletteScreen` tests (new test file won't conflict) | `tests/` full grep no hits |

## III. Architecture Boundary Review (per-change compliance declaration)

| Change | Rules involved | Compliance argument |
|---|---|---|
| `config.py` adds `FilePreviewConfig` + parsing function | R4 / L0 responsibility table | Pure-data dataclass + pure parsing, no new imports, no UI touch; adding a field to `YateConfig` is L0 model responsibility before L1 |
| `palette.py` adds `from yate.config import FilePreviewConfig` | R3 (L2 does not go upward) | `yate.config` is an L0 leaf; downward dependency is legal, and `editor_view/terminal.py:23` already sets a same-direction precedent |
| `palette.py` adds `from yate.editor_syntax.engine import tokenize_document` | R3 | `editor_syntax` is an L0 leaf; `editor_view/editor.py:23` already sets a same-direction precedent |
| `palette.py` constructor gains `preview: FilePreviewConfig` param | R8 (pass concrete object) | No protocol, no callback built; directly pass frozen dataclass instance |
| Preview coloring `theme.active()` + `syntax_style` | R13 | Component self-colors; does not directly modify `.styles.*` coloring at L3, does not define `apply_theme` forwarding |
| `#palette-preview` width set at runtime per config | R13 | L2 component setting geometry of **its own composed child widget** is component self-maintenance; what's forbidden is L3 cross-layer coloring (T2 asserts `editor.py`) |
| New `PreviewLog(RichLog)` subclass with `can_focus = False` | R10 | No new key path; prevents mouse clicks from stealing focus from the input box causing double-dispatch/defocus |
| Scrollbar `apply_slim_scrollbars(preview)` | T1 | Only per-widget instance injection (same as manual.py:223), no class-level patch |
| `palette-screen.tcss` adds `#palette-body` / `#palette-preview` / `.with-preview` selectors | R9 | palette's ids are not in the R9 frozen list (#sidebar etc.); tcss is the component's own resource (`load_tcss`), synced within the same file |
| `overlays.py` `_palette()` adds `preview=self.config.file_preview` | R11 / capability injection | Zero new imports (`YateConfig` already on import surface), no whitelist change; current state where the flow module holds no App handle is preserved |
| New test `tests/test_palette_preview.py` | — | Tests are outside the architecture guard surface; may reference internals (test_diffview.py precedent with `pyright: reportPrivateUsage=false`) |
| `tests/test_architecture.py` | — | **Zero changes**: no new Protocol / TYPE_CHECKING / editor_view import-surface change |

Guard expectations: `tests/test_architecture.py` all 22 cases green; `pyright` strict zero diagnostics.

## IV. Alternative Approaches and Rejection Reasons

| Alternative | Rejection reason |
|---|---|
| Textual built-in `Syntax` widget (pygments) | Highlighting decoupled from editor coloring and adds a dependency; issue requires "auto-associate file type" should reuse yate's syntax layer (tree-sitter/regex dual backend + theme palette) |
| `Static` rendering only first screen, non-scrollable | Simplest to implement but the line cap becomes meaningless; `RichLog` brings its own scroll and `max_lines` safety net at comparable cost |
| Assembling preview Rich Text also in worker thread | Breaks the existing "tokenize in thread, assemble in UI thread" division (editor.py:500-579); `theme.active()` contract belongs to the UI layer |
| Re-read file on every cursor move | Repeated IO + tokenize; mtime/size invalidation key + FIFO 16-entry cache is only a dozen lines |
| Config uses flat top-level variables | Issue explicitly requires a "dict item"; repo precedent (`screen_saver`) is dict + frozen dataclass |
| `size` supports absolute cell values | palette total width is itself a percentage; mixing two units only adds cognitive load; one percentage item is enough |
| Extra debounce timer | `exclusive=True` worker semantics are equivalent (old task cancelled, new task exclusive), one fewer timer state |

## V. Wave Partitioning and Dependencies

```mermaid

flowchart LR

    A["plan-a config layer L0<br/>config.py + test_config.py"] --> B["plan-b preview UI L2<br/>palette.py + palette-screen.tcss<br/>+ test_palette_preview.py"]

    B --> C["plan-c wiring L3<br/>overlays.py one-line param"]

    C --> E["plan-e smoke scenarios<br/>tools/smoke_test scenarios"]

    C --> D["plan-d docs and gate<br/>yaterc manual bilingual + example + manual"]

    E --> D

```

- Waves are **serial** (b depends on a's `FilePreviewConfig` type; c depends on b's new constructor param;

  e depends on b+c's end-to-end path; d's gate wrap-up depends on a-e all complete).

- e (smoke) and d (docs) files don't overlap; can proceed in parallel after c completes.

- Each sub-plan's exclusive file list is mutually exclusive; see each plan doc.

## VI. Commit Splitting (git-commit-message.md, commit only, no push)

1. `feat(config): add file_preview dict option` (plan-a)

2. `feat(palette): syntax-highlighted file preview pane for ctrl+p` (plan-b + plan-c)

3. `test(smoke): add ctrl+p file preview scenarios` (plan-e)

4. `docs(manual): document the file_preview option` (plan-d)

## VII. Risk List and Overall Rollback

| Risk | Mitigation |
|---|---|
| tree-sitter parse quality drops on truncated text | Preview is a read-only glance; precision loss acceptable; regex backend as fallback |
| `RichLog` large-text write stutter | Single `write` of the whole Text segment; `max_lines` cap; smoke test includes a real 20k-line file |
| Worker vs screen close race | `is_mounted` check precedent (palette.py:180) + exclusive worker; on callback arrival re-read current cursor path, mismatch only writes cache not render |
| Windows wide-char misalignment | `wrap=False` keeps source lines intact, horizontal scroll as fallback |
| New config key misspelled | unknown keys error into `config.errors`, visible in startup message line |
| plan-b touches existing render path causing regression | `enable=False` and commands-mode DOM/logic zero-change pinned by tests |

Rollback: branch not merged means no impact; each wave maps to an independent commit, `git revert` of a single commit leaves no residue;

plan-b is the only commit with a larger change surface, but CSS and methods are all pure additions.

## VIII. Execution Record (filled back after implementation)

- [x] plan-a: `pytest tests/test_config.py -q` → 98 passed (incl. 10 new

  `test_file_preview_*` cases), exit code 0; `pyright yate/config.py

  tests/test_config.py` → 0 errors, 0 warnings, 0 informations, exit code 0

- [x] plan-b: `pytest tests/test_palette_preview.py tests/test_config.py -q`

  → 108 passed (incl. 10 new palette preview cases), exit code 0;

  `pyright yate/editor_view/palette.py yate/overlays.py

  tests/test_palette_preview.py` → 0 errors, 0 warnings, 0 informations,

  exit code 0

- [x] plan-c: `pytest tests/test_architecture.py tests/test_dispatch_guards.py

  -q` → 24 passed (22 architecture + 2 dispatch guards), exit code 0;

  `pytest tests/test_architecture.py -q` alone → 22 passed, exit code 0

- [x] plan-e: `pytest tests/test_smoke_harness.py -q` → 25 passed (registry

  guard), exit code 0; `tools.smoke_test run` (--scenario three new scenarios) →

  renders 13/13, truncates 9/9, disabled 12/12, total 3/3 scenarios, 34/34 checks,

  exit code 0 (full 107-scenario smoke run executed uniformly by the wrap-up gate)

- [x] plan-d: 5 exclusive files synced (yaterc bilingual manual each +1 table row +1

  `file_preview` subsection, `yaterc.example` +15-line sample, manual bilingual §3.8 each +1 sentence),

  diff +84/-2, no out-of-bounds files; pure doc change exempt from tests per misc-rules §III,

  gate executed uniformly by wrap-up

- [x] Deviation record:

  - plan-b: `preview` constructor param carries default `FilePreviewConfig()` (test_app_textual.py:4827

    constructs with old signature, and that file is not in this wave's exclusive list); plan typo `_preview_cache = ()`

    implemented as `dict` per context; note payload retains real mtime/size so cache can hit;

    `_update_preview()` hangs inside `on_key`'s `if self._filtered:` block (empty result cursor unchanged);

  - plan-d: `yaterc.example` actual path is `yate/yaterc.example` (path fix only);

  - plan-e: no deviation.

## IX. Review Conclusion and Wrap-up Gate (measured 2026-10-07)

**Review** (code-review-expert): no blocker; 1 major (test host didn't disable

Textual's built-in ctrl+p keybinding, causing cache cases to spin idle on keys, zero coverage on the up-move branch) — fixed

(`_Host.ENABLE_COMMAND_PALETTE = False` + bidirectional cursor assertion, commit `9c08ffc`,

up-move branch enters coverage after fix). minor/suggestion logged: `preview` default acceptable

(better to drop default and add param when test_app_textual.py is later unlocked); error/race paths could add 2-3 direct tests;

`tokenize_document` exception fallback exposes the same surface as the editor.py precedent, not introduced by this branch.

**Wrap-up gate** (run by main agent personally, worktree `.venv`):

| Gate | Result | Exit code |
|---|---|---|
| `pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations | 0 |
| `pytest tests/ -q` | 1969 passed, 1 failed, 9 skipped; the only failure

`test_pack_wiki_parallel.py::test_batch_row_names_the_page_in_flight_and_escapes_markup`

is a pre-existing environment issue (fails identically on master main repo, unrelated to this branch's zero change surface, logged separately) | 1 (pre-existing) |
| `pytest tests/ -q --cov=yate --cov-fail-under=75` | coverage 91.30% (palette.py 93%, config.py 99%) | meets threshold |
| `tools.smoke_test run --no-color --quiet` | **107/107 scenarios, 1286/1286 checks all pass**, 97.35s | 0 |

## X. Leftover Issue Disposition Record (2026-10-07 fix scan)

User instruction: fix all issues logged in review, except `test_pack_wiki_parallel`.

| Logged item | Disposition | Evidence |
|---|---|---|
| tokenize exception silently kills worker (WARNING) | **Fixed** (last round `a9311bb`): tokenize wrapped in try, downgrade to plain text + `log.warning` | palette.py `_load_preview` tail |
| `preview` constructor default deviation (stricter R8 shape) | **Fixed**: removed default; `test_app_textual.py`'s only old-signature call now passes `FilePreviewConfig()` | palette.py:132, test_app_textual.py:4821,4838 |
| Stale cache entries lingering until FIFO eviction | **Fixed**: `_update_preview` miss branch immediately `pop`s expired entries; cache write extracted to `_cache_store` for direct testing | palette.py:351-353,425-434 |
| Error/race paths lack direct tests | **Fixed**: added 4 cases — `test_load_preview_reports_unreadable` (stat failure downgrade), `test_cache_store_evicts_oldest` (FIFO capacity/re-store no eviction), `test_cache_current_detects_stale` (mtime/size invalidation + file missing), `test_file_preview_bad_enable_rejected` (enable non-bool rejected, fallback) | test_palette_preview.py:303-349, test_config.py:1038-1043 |
| `test_pack_wiki_parallel` pre-existing failure | **Excluded (per user instruction)**: zero change surface with this branch, fails identically on master main repo; recommend a separate follow-up task to log and handle | pytest full run 1969 passed / 1 failed (this is the only failure) |

**Verification**: `pytest tests/test_palette_preview.py tests/test_config.py

tests/test_app_textual.py tests/test_architecture.py -q` → 156 passed (exit code 0);

`pyright yate/editor_view/palette.py tests/test_palette_preview.py

tests/test_app_textual.py` → 0 errors (exit code 0).
