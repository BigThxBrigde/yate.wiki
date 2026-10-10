# big-module-split Sub-plan Overview

Main plan: [`../big-module-split-plan.md`](../big-module-split-plan.md) (issue IKK5F7).

Line-count basis: includes blank lines (PowerShell `Get-Content ... .Count`, 2026-10-08, worktree HEAD ab820d4); the issue text uses a blank-line-excluded basis, and the two sets of figures must not be mixed.

## I. Wave Summary Table

| Wave | Sub-plan | New Modules | Extracted Objects |
|---|---|---|---|
| a | [big-module-split-regex-langdefs-plan-a.md](big-module-split-regex-langdefs-plan-a.md) | `editor_syntax/reregex_langdefs.py` | regex_backend language definition sections |
| b | [big-module-split-diff-pane-plan-b.md](big-module-split-diff-pane-plan-b.md) | `editor_view/diff_pane.py` | diffview's Pane side |
| c | [big-module-split-view-highlight-plan-c.md](big-module-split-view-highlight-plan-c.md) | `editor_view/highlighting.py`, `editor_view/welcome.py` | editor_view/editor highlighting and welcome page |
| d | [big-module-split-theme-registry-plan-d.md](big-module-split-theme-registry-plan-d.md) | `editor_view/themes.py`, `cells.py`, `theme_files.py` | theme.py data/bridge/file-loading/geometry |
| e | [big-module-split-leaf-extracts-plan-e.md](big-module-split-leaf-extracts-plan-e.md) | `editor_core/words.py`, `editor_term/palette.py`, `editor_term/keys.py` | buffer word motion; emulator palette/keymap |
| f | [big-module-split-lsp-yaterc-plan-f.md](big-module-split-lsp-yaterc-plan-f.md) | `editor_lsp/parsing.py`, `yaterc_options.py` | manager line-format parsing; yaterc option validation |

Maintained exemptions (not split; rationale in main plan §II): `keymaps/vim.py`, `yate/editor.py`.

## II. Wave Dependencies and Serialization Requirements (Hard)

1. **Wave a goes first**: Wave a lands the `test_source_files_within_size_threshold` line-count guard and the full exemption list, and calibrates `.trae/rules/architecture-boundaries.md` §III.7—b–f depend on the guard's existence to "remove exemptions", so b–f may not start until a has passed acceptance.

2. **b–f must be serialized, not parallel**: The product source files do not overlap across waves, but each wave modifies two **shared files**:

   - `tests/test_architecture.py`—the line-count guard exemption set shrinks wave by wave (b removes diffview, c removes editor_view/editor.py, d removes theme.py, e removes emulator.py and updates buffer.py line count, f removes manager.py/yaterc.py and appends yaterc_options.py);
   - `.trae/rules/architecture-boundaries.md` §III.7—the exemption list shrinks in sync.

   A single file being modified by multiple waves constitutes file overlap; per the subagent-workflow file-exclusivity discipline, execution must be serial; the next wave may only begin after all acceptance commands of the previous wave exit with code 0.

3. **Per-wave closing acceptance** = the acceptance commands listed in that wave's sub-plan + the full-gate prerequisite `python -m pyright yate/ tests/ tools/` with zero diagnostics; after all waves complete, run the full gate uniformly (`python -m pytest tests/ -q --cov=yate --cov-fail-under=75`, command in the final section of plan f).

```mermaid

flowchart LR

    A["wave a<br/>regex_langdefs + 行数守卫落地"] --> B["wave b<br/>diffview → diff_pane"]

    B --> C["wave c<br/>editor_view/editor → highlighting + welcome"]

    C --> D["wave d<br/>theme → themes/cells/theme_files"]

    D --> E["wave e<br/>buffer→words；emulator→palette/keys"]

    E --> F["wave f<br/>manager→parsing；yaterc→yaterc_options"]

    F --> G["全量门禁<br/>pyright + pytest --cov-fail-under=75"]

    style A fill:#bbdefb,color:#0d47a1

    style G fill:#c8e6c9,color:#1a5e20

```

## III. Execution Status Tracking Table (isomorphic to main plan §V execution log; backfill wave by wave)

| Wave | Sub-plan | Status | Acceptance Command Exit Codes | Commits (hash/description) | Deviation Log |
|---|---|---|---|---|---|
| a | regex-langdefs-plan-a | Completed | 4/4 exit code 0 (pyright zero diagnostics; pytest 5 files passed, 1 pre-existing skip; filetypes probe 72 = HEAD baseline; measured line count 794/500) | `074ed7d` extract regex_langdefs | line count 794/500 slightly exceeds the estimate ~780/~490; the private registry re-export additionally requires declaring module `regex_langdefs.__all__` to eliminate `reportPrivateUsage` |
| b | diff-pane-plan-b | Completed | 3/3 exit code 0 (pyright `yate/editor_view/` zero diagnostics; pytest 4 files 96 passed; measured line count 475/581; also tested full repo `pyright yate/ tests/ tools/` zero diagnostics) | `966a686` extract diff_pane | line count 475/581 matches the estimate; diff_pane makes no logging calls so `yate.logs` was not introduced; dependency surface matches the sub-plan checklist |
| c | view-highlight-plan-c | Completed | 3/3 exit code 0 (pyright `yate/editor_view/` zero diagnostics; pytest 4 files 41 passed; measured line count 416/128/599; also tested full repo `pyright yate/ tests/ tools/` zero diagnostics) | `7e32bcc` extract highlighting and welcome | HighlightMixin landed as a pure mixin + host-surface declaration stub (dual base classes would trigger a Textual `scroll_to` signature-split pyright conflict); highlighting.py at 416 lines exceeds the ~300 estimate; editor.py at 599 is below estimate |
| d | theme-registry-plan-d | Completed | 4/4 exit code 0 (pyright `yate/editor_view/` zero diagnostics; pytest `test_theme_palettes.py`+`test_config.py` `-q` 134 passed; facade probe `len(THEMES)=8`; measured line count themes 575 / cells 98 / theme_files 102 / theme 182; also tested full repo `pyright yate/ tests/ tools/` zero diagnostics) | `ece4f89` split theme into themes, cells and theme_files | line counts exceed the ~500/~80/~75/~140 estimate (docstring, `__all__`, and facade re-export section overhead, all below threshold); `tests/test_theme_palettes.py` accesses the loader namespace via `theme._theme_namespace()` and that test is not in wave d's exclusive checklist, so per wave a's private re-export precedent it is registered in `theme_files.__all__` / `theme.__all__` to preserve the facade (zero external import changes) |
| e | leaf-extracts-plan-e | Completed | 3/3 exit code 0 (pyright `yate/editor_core/` + `yate/editor_term/` zero diagnostics; pytest 6 files 398 passed / 1 pre-existing skip; measured line count words 82 / buffer 820 / palette 47 / keys 74 / emulator 757) | `67e9d9a` extract words, palette and keys | plan-e's "zero call-site" assertion proved false in practice (4 word-function call sites in buffer.py); per the ruling, adopted approach X: split out words.py as usual and add a buffer→words import, criterion corrected (see main plan §V); emulator.py's `key_to_terminal` re-export uses an explicit `import as` form to eliminate `reportUnusedImport`; buffer.py at 820 still >800, maintaining exemption and updating registration |
| f | lsp-yaterc-plan-f | Completed | 3/3 exit code 0 (pyright `yate/editor_lsp/` + `yate/` zero diagnostics; pytest 6 files 239 passed; measured line count parsing 243 / manager 652 / yaterc_options 669 / yaterc 189; also tested full repo `pyright yate/ tests/ tools/` zero diagnostics) | `c9d2b6f` extract parsing and yaterc_options | `tests/test_lsp.py:668/684/873` references `_parse_diagnostics` / monkeypatches `_unwrap_completion` via `LspManager` class attributes (plan-f only registers the :646 forwarding import surface); tests are not in this wave's exclusive checklist, so per main plan §IV's "keep thin delegation" contingency: all implementations moved into parsing.py, manager keeps two forwarding staticmethods, call sites go through `self` (monkeypatch can intercept), the anchorless `_parse_completion_item` changed to `parsing.*`, zero test changes; line counts slightly above estimate (docstring + `__all__` private re-export registration, a/e-wave precedent), all four files below threshold |
| Full Gate | (main agent closing) | Completed | Main agent verified all green: full-repo pyright zero diagnostics (exit code 0); architecture tests 27 passed; `pytest tests/ -q --cov=yate --cov-fail-under=75` exit code 0 (2045 passed / 9 skipped, coverage 91.44% ≥ 75); smoke 107/107 scenarios all passed | — | Review conclusion: no blocker / major; 2 minor doc-sync items corrected |

Backfill discipline: status may only transition `To Do → In Progress → Completed`; "Completed" must include the acceptance commands' actual exit codes and commit hash; deviations from the plan (line-count estimates, exemption list, split scope) must record the measured basis in the "Deviation Log" column.
