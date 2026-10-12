# plan-a: yate/ Package Relative-to-Absolute Imports (wave-1)



> Belongs to [main plan](../abs-import-api-style-plan.md) topic 1. Exclusive file domain: `yate/**` (zero overlap with plan-b's `tools/**`, can run in parallel).



## 1. Input



- Main plan §2 topic 1 fact list: `yate/` has 72 relative imports across 46 files (full scan `^\s*from\s+\.+`).

- Current rule [../../rules/python-coding-style.md](../../rules/python-coding-style.md) §1.3 (text changes only in wave-2; this step changes code first).



## 2. Rewrite Rules (Unified Mapping)



| Relative form | Absolute form |
|---|---|
| `from .X import Y` | `from yate.<pkg>.X import Y` (`<pkg>` is the full package name of the file's location) |
| `from . import X` (submodule) | `from yate.<pkg> import X` |
| `from ..X import Y` | `from yate.<parentpkg>.X import Y` |
| Explicit re-import `from .X import Y as Y` | After absolutizing, **keep** the `as Y` clause (explicit re-export semantics of pyright strict) |



Multi-line parenthesized imports (`from .cells import (`) only change the module path on the `from` line; the parenthesized body is left untouched.



## 3. Change File List (47 files)



### editor_view (16 files, 40 occurrences)



| File | Line numbers and rewrite |
|---|---|
| [editor.py](../../../yate/editor_view/editor.py) | 33 `from . import theme` → `from yate.editor_view import theme`; 34-36 `.highlighting`/`.scrollbars`/`.welcome` same approach |
| [statusbar.py](../../../yate/editor_view/statusbar.py) | 28-30 (`. import theme` / `.commandline` / `.icons`) |
| [explorer.py](../../../yate/editor_view/explorer.py) | 26-29 |
| [theme.py](../../../yate/editor_view/theme.py) | 32 (multi-line `.cells`) / 40 (multi-line `.theme_files`) / 45 (multi-line `.themes`) |
| [theme_files.py](../../../yate/editor_view/theme_files.py) | 20 `.themes` |
| [welcome.py](../../../yate/editor_view/welcome.py) | 17 `. import theme` |
| [terminal.py](../../../yate/editor_view/terminal.py) | 44-45 |
| [palette.py](../../../yate/editor_view/palette.py) | 40-42 |
| [modals.py](../../../yate/editor_view/modals.py) | 18-19 |
| [manual.py](../../../yate/editor_view/manual.py) | 43-44 |
| [diffview.py](../../../yate/editor_view/diffview.py) | 44-45 |
| [diff_pane.py](../../../yate/editor_view/diff_pane.py) | 36-37 |
| [commandline.py](../../../yate/editor_view/commandline.py) | 25-26 |
| [completion.py](../../../yate/editor_view/completion.py) | 30 |
| [chrome.py](../../../yate/editor_view/chrome.py) | 23-24 |
| [scrollbars.py](../../../yate/editor_view/scrollbars.py) | 26 |



Example (editor.py:33-36 after rewrite):



```python

from yate.editor_view import theme

from yate.editor_view.highlighting import HighlightMixin

from yate.editor_view.scrollbars import apply_scrollbar_theme, apply_slim_scrollbars

from yate.editor_view.welcome import _WelcomeRow, render_welcome_row, welcome_rows

```



### editor_lsp (3 files, 5 occurrences)



| File | Line numbers and rewrite |
|---|---|
| [parsing.py](../../../yate/editor_lsp/parsing.py) | 24 → `from yate.editor_lsp.client import Completion, Diagnostic, DiagnosticSeverity` |
| [client.py](../../../yate/editor_lsp/client.py) | 30 `. import protocol` → `from yate.editor_lsp import protocol` |
| [manager.py](../../../yate/editor_lsp/manager.py) | 32 `. import parsing, protocol`; 33 multi-line `.client`; 41-42 `from yate.editor_lsp.parsing import _from_utf16 as _from_utf16` / `_to_utf16 as _to_utf16` (keep `as`) |



### editor_term (2 files, 6 occurrences)



| File | Line numbers and rewrite |
|---|---|
| [__init__.py](../../../yate/editor_term/__init__.py) | 13-16 package-root re-export → `from yate.editor_term.emulator import ...` etc. 4 lines |
| [emulator.py](../../../yate/editor_term/emulator.py) | 26 `from yate.editor_term.keys import key_to_terminal as key_to_terminal` (keep `as`); 27 `.palette` |



### editor_sprites (25 files, 25 occurrences)



- 24 sprite data files under `yate/editor_sprites/chars/`, 1 occurrence each: `from ._shared import SHARED` → `from yate.editor_sprites.chars._shared import SHARED`. Full filenames: bomberman, caine, coin, digdug, duck, fireflower, frog, galaga, gangle, ghost, goomba, iceclimber, jax, link, mario, megaman, mushroom, pacman, pomni, ragatha, samus, slime, snake, star (each at `:7`).

- [characters.py](../../../yate/editor_sprites/characters.py) | 25 multi-line `from .chars import (` → `from yate.editor_sprites.chars import (`.



### Side-alignment (topic 3 table #4, same-theme import region cleanup)



- [extensions.py](../../../yate/services/extensions.py) | 42-43: swap the order of the two lines so the yate import group restores alphabetical order (`client` before `manager`). After change:



```python

from yate.editor_lsp.client import DEFAULT_ROOT_MARKERS, ServerConfig

from yate.editor_lsp.manager import LspManager

```



(`extensions.py` has no relative imports; only these 2 lines are reordered, zero behavioral change.)



## 4. Output



- All 72 relative imports under `yate/` become absolute form; `from .` / `from ..` under `yate/` drop to zero.

- Zero behavioral change: import resolution result is fully equivalent to before the rewrite.



## 5. Acceptance Commands (run at worktree root)



```powershell

# 1. Relative imports drop to zero (should produce no output, exit code 1 = no match)

rg -n "^\s*from\s+\.+" yate/ ; if ($LASTEXITCODE -eq 1) { "CLEAN" } else { "FAIL" }



# 2. Type gate zero diagnostics

.venv\Scripts\python.exe -m pyright yate/



# 3. Full test regression (including 28 architecture guards)

.venv\Scripts\python.exe -m pytest tests/ -q

```



## 6. Risk and Rollback



- Risk: no circular-import risk (import graph unchanged); `from yate.editor_view import theme` is a submodule import, equivalent to `from . import theme`, and `editor_view/__init__.py` is lazy (does not re-export) so it is unaffected.

- `editor_view/editor.py` / `editor_core/buffer.py` / `keymaps/vim.py` are on the exemption list — this plan does not change their line counts (each replacement preserves line count), so `SIZE_EXEMPT_FILES` needs no update.

- Rollback: this plan is committed separately; on anomaly, `git revert` that commit to roll back, without affecting plan-b.



## 7. Execution Result Backfill (wave-1 wrap-up, 2026-10-10)



- **Changes**: 47 files, 72 occurrences, fully matching the per-file line-number list in §3, zero behavioral change.

  Group count corrections (the summary numbers in the §3 group headings were typos; the per-file list is accurate):

  editor_view 16 files **35** occurrences (plan heading wrongly wrote 40), editor_lsp 3 files **6** occurrences (wrongly wrote 5),

  editor_term 6 occurrences, editor_sprites 25 occurrences, extensions.py 2 lines sort-aligned — total 72 consistent with the overall fact list.

- **Execution**: plan-executor (wave-1 parallel); independent re-review after execution (main agent re-ran):

  - Grep `^\s*from\s+\.+` in `yate/`: **0 hits** (72 before change);

  - `pyright yate/`: 0 errors / 0 warnings / 0 informations, exit 0;

  - `pytest tests/test_architecture.py -q`: 28 passed, exit 0;

  - Full `pytest tests/ -q`: run once by the main agent after wave-1 merge

    (wave-1's two agents run in parallel; to avoid pytest concurrency interference causing scheduling drift), all green.

- **Commit**: `dd68645 refactor(yate): rewrite relative imports as absolute imports`.

- **Deviation register**: only the above group-count typo correction and the centralized full pytest run — no scope/design deviation.
