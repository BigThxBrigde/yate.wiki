# Remove TYPE_CHECKING Circular Dependency Refactoring (Merged Document)


> **Implementation Status**: ↩️ Superseded — Verified in full on 2026-10-05: superseded by the layering refactoring starting 2026-09-22; `TYPE_CHECKING` has been eliminated to zero and is guarded by architecture tests.

> ℹ️ This plan has been **superseded** and is kept only as historical record; please refer to the current authoritative source indicated above.

>

> | Original Document | Content | Time |
> | --- | --- | --- |
> | `remove_type_checking_plan.md` | Refactoring master plan v2 (Protocol dependency inversion) | 2026-09-18 |
> | `remove_type_checking_review_v2.md` | PR review v2 | 2026-09-18 14:48 |
> | `remove_type_checking_review_v3.md` | PR review v3 | 2026-09-18 19:51 |
> | `remove_type_checking_v3_plan.md` | v3 refinement plan (eliminate `Any`) | 2026-09-22 |
>

> ---

>

> **Status: Historical plan, superseded by subsequent refactoring (2026-09-22).**

>

> The plan's direct goal (removing `TYPE_CHECKING`) was achieved, but the intermediate artifacts `yate/interfaces.py` (`AppProtocol`) and `app_features/*` have been **entirely deleted** in the immediately following "layering refactoring". The current architecture no longer has an "app-wide protocol": shared state was changed to **concrete objects** (`EditorSession` / `KeymapSet` / `ActionRegistry` / `CommandRegistry`), and operation logic was raised into `yate/editor.py` (`Editor`).

>

> **Verification note added 2026-09-28** (only correcting descriptions related to "current architecture"; historical body text unchanged):

>

> 1. **The statement "does not use any `Protocol`" needs qualification**: the current codebase still retains **4 frozen legacy** `Protocol` classes (`editor_view/editor.py::PaneRegistry`, `editor_syntax/engine.py::SyntaxBackend`, `editor_syntax/ts_backend/backend.py::_TsPoint` / `_TsNode`), which are frozen by the `tests/test_architecture.py:77-81` `ALLOWED_PROTOCOLS` whitelist and new additions are forbidden (rule R2). The accurate statement is "no `AppProtocol`, no central interface layer, no new `Protocol`".

> 2. **New L0 leaf packages**: `yate/keyproto/` (keychord model + Windows chord driver; the former `yate/editor_view/keys.py` has been merged into `yate/keyproto/legacy.py`) and `yate/editor_sprites/` (screensaver sprite data and pure rendering), both of which, together with `keymaps/*` and `services/*`, are subject to the R4 UI-free guard.

> 3. **Rules have been extended to R12 / R13** (since 2026-09-27): R12 requires all logging across the repo to go through the `tracing` singleton and forbids direct connection to the Textual devtools channel; R13 requires components to hold their own theme and scrollbar injection. The body of this ADR (§1–§8) was written before these and does not cover them.

>

> **The current authoritative architecture definition should follow [app-layering-refactoring-plans/overview.md](app-layering-refactoring-plans/overview.md) and [`.trae/rules/architecture-boundaries.md`](../rules/architecture-boundaries.md)**; this document is retained as an Architecture Decision Record (ADR). The body describes **historical implementation** and should not be compared against the current code.


**Reading Navigation**


- §1 Problem Analysis｜§2 Solution｜§3 Implementation Steps — from the original master plan v2

- §4 Refinement plan to eliminate `Any` — from the original v3 refinement plan

- §5 Two rounds of PR review records and final disposition — from the original v2 / v3 reviews

- §6 Verification Plan｜§7 Risk Analysis｜§8 Future Evolution Directions


---


## 1. Problem Analysis


### 1.1 Circular Dependency Map


```
yate.app (composition root)
├── from yate.keymaps.base   import Keymap, ActionContext
├── from yate.keymaps.vim    import VimKeymap, VimMode
├── from yate.services.extensions import ExtensionAPI, ExtensionLoader
├── from yate.editor_view.editor   import EditorView
├── from yate.editor_view.panes    import Leaf, PaneManager
├── from yate.editor_view.*        import 8 Widgets
├── from yate.app_features.*       import 5 feature modules
└── from yate.diagnostics          import (function-signature references only)

All ← directions reverse-import YateApp via `if TYPE_CHECKING:`
```


### 1.2 Complete TYPE_CHECKING File List


| # | File | TYPE_CHECKING imports | `__future__ annotations` | Used at runtime? |
| --- | --- | --- | --- | --- |
| 1 | `keymaps/base.py` | `YateApp` | ✅ | ❌ Only annotates `ActionContext.__init__(app: "YateApp")` |
| 2 | `keymaps/vim.py` | `YateApp`, `TextBuffer` | ✅ | ❌ Only annotates `_enter_insert(app: YateApp)` |
| 3 | `services/extensions.py` | `YateApp`, `Keymap` | ✅ | ❌ Only annotates `ExtensionAPI.__init__(app: "YateApp")` |
| 4 | `editor_view/editor.py` | `YateApp`, `Document`, `Leaf` | ✅ | ❌ Only annotates `EditorView.__init__(app: YateApp)` + `leaf(self) -> Leaf` |
| 5 | `editor_view/panes.py` | `YateApp`, `EditorView` | ✅ | ❌ Only annotates `PaneManager.__init__(app: "YateApp")` + `"EditorView"` string annotation |
| 6 | `editor_view/explorer.py` | `YateApp` | ✅ | ❌ Only annotates `__init__(self, yate: YateApp, ...)` |
| 7 | `editor_view/palette.py` | `YateApp` | ✅ | ❌ Annotation only |
| 8 | `editor_view/commandline.py` | `YateApp` | ✅ | ❌ Annotation only |
| 9 | `editor_view/statusbar.py` | `YateApp` | ✅ | ❌ Annotation only |
| 10 | `editor_view/modals.py` | `YateApp` | ✅ | ❌ Annotation only |
| 11 | `editor_view/completion.py` | `YateApp`, `TextBuffer` | ✅ | ❌ Annotation only |
| 12 | `editor_view/terminal.py` | `YateApp` | ✅ | ❌ Annotation only |
| 13 | `app_features/commands.py` | `YateApp` | ✅ | ❌ Only annotates `register_commands(app: "YateApp")` |
| 14 | `app_features/completion.py` | `YateApp` | ✅ | ❌ Only annotates `CompletionController.__init__(app: "YateApp")` |
| 15 | `app_features/docs.py` | `YateApp` | ✅ | ❌ Annotation only |
| 16 | `app_features/explorer.py` | `YateApp` | ✅ | ❌ Annotation only |
| 17 | `app_features/terminal.py` | `YateApp` | ✅ | ❌ Annotation only |
| 18 | `diagnostics.py` | `YateApp` | ✅ | ❌ Annotation only |
| 19 | `extensions/python_lsp.py` | `ExtensionAPI` | ✅ | ❌ Annotation only |


**Key conclusions**:


- All **19 files** already have `from __future__ import annotations`

- TYPE_CHECKING imports are **used only for type annotations** (no `isinstance`, no runtime references)

- The problem is **purely at the type level**; runtime is already safe


### 1.3 `editor_view` Internal Cycle (Partially Handled)


```
panes.py ←TYPE_CHECKING→ EditorView (editor.py)
editor.py ←TYPE_CHECKING→ Leaf (panes.py)
```


- `panes.py` already uses **string annotation** `"EditorView"` + **deferred import inside function body** (`from yate.editor_view.editor import EditorView` inside `PaneHost._build()`)

- In `editor.py`, `Leaf` is used in the return type annotation `def leaf(self) -> Leaf:`; at runtime it does **not directly depend** on the panes module (obtained via `self.yate.panes`)

- **These two TYPE_CHECKING blocks can be removed together** (in conjunction with `from __future__ import annotations`)


---


## 2. Solution: Protocol Dependency Inversion


Create `yate/interfaces.py` and define interfaces using `typing.Protocol`. All lower-layer modules replace the `YateApp` annotation with `AppProtocol`.


```
Dependency direction after refactoring (no cycle):

yate.interfaces (pure abstraction layer, depends only on editor_core + editor_lsp + editor_syntax)
    ↑ referenced by
    ├── yate.keymaps.*            ← AppProtocol
    ├── yate.services.extensions  ← AppProtocol
    ├── yate.editor_view.*        ← AppProtocol
    ├── yate.app_features.*       ← AppProtocol
    └── yate.diagnostics          ← AppProtocol

yate.app (concrete implementation, depends on all lower-layer modules)
    └── YateApp automatically satisfies AppProtocol (structural subtyping)
```


### 2.1 Why the Protocol Approach Is Optimal


| Approach | Pros | Cons |
| --- | --- | --- |
| **Protocol dependency inversion** | Follows the dependency inversion principle; no impact on runtime; IDE/pyright fully supported | `AppProtocol` enumerates members that need a complete audit |
| Direct runtime import | Simple | Breaks load order — `yate.app` tries to import lower-layer modules before they finish initializing → `ImportError` |
| Deferred import inside function body | Bypasses the cycle | Type annotations need extra handling (cannot be used in function signatures); poor type-checker support |


### 2.2 `editor_view` Internal Cycle Handling


The cycle inside the `editor_view` package is already correctly handled (string annotations + deferred import inside function body). After removing TYPE_CHECKING, in conjunction with `from __future__ import annotations`, all type references become strings, and pyright can resolve them as follows:


- Simple names within the same package (`Leaf`, `EditorView`) → pyright will look them up within the package

- Runtime imports inside function bodies (already present) → guarantee actual runtime availability


### 2.3 `AppProtocol` Member List (Precise Audit Result)


```python
class AppProtocol(Protocol):

    # === from editor_core ===

    buffer: TextBuffer              # keymaps/base, services/extensions, editor/editor

    doc: Document                   # almost all modules

    docs: list[Document]            # app_features/explorer, app_features/completion, editor/panes

    doc_index: int                  # editor/panes, app_features/explorer



    # === from config ===

    config: YateConfig              # app_features/terminal, diagnostics



    # === from services ===

    workspace: Workspace            # services/extensions, editor/explorer, app_features/completion

    keymaps: dict[str, Keymap]      # services/extensions, app_features/completion

    keymap_name: str                # editor/editor

    lsp: LspManager                 # services/extensions, editor/editor, diagnostics

    search: SearchEngine            # editor/editor, app_features/explorer

    actions: ActionRegistry         # services/extensions

    commands: CommandRegistry       # services/extensions

    extension_loader: ExtensionLoader  # diagnostics

    completion_popup: Optional[CompletionPopup]  # editor/editor, app_features/completion



    # === from app_features ===

    mounted: bool                   # panes, app_features/completion, app_features/docs

    welcome_visible: bool           # editor/editor



    # === from editor_view Widget pointers ===

    panes: Optional[PaneManager]    # editor/editor

    prompt_bar: Optional[PromptBar] # commandline, app_features/explorer

    editor_view: Optional[EditorView]  # app_features/completion

    explorer_tree: Optional[ExplorerTree]  # app_features/explorer

    terminal_panel: Optional[TerminalPanel]  # app_features/terminal



    # === private/internal attributes (accessed by app_features) ===

    _terminal_visible: bool

    _terminal_starting: bool

    _terminal_factory: Optional[Callable[..., Any]]

    _explorer_target: Optional[Path]

    _explorer_is_dir: bool

    ext_dirs: list[Path]            # diagnostics

    ext_files: list[Path]           # diagnostics



    # === from Textual App inheritance ===

    screen_stack: list[Any]         # editor/editor, app_features/completion

    screen: Any                     # app_features/docs



    # === methods ===

    def execute_action(self, name: str) -> None: ...

    def insert_char(self, ch: str) -> None: ...

    def page(self, direction: int, half: bool = False) -> None: ...

    def handle_raw_key(self, raw: str) -> bool: ...

    def try_window_prefix(self, event: Any) -> bool: ...

    def toggle_terminal(self) -> None: ...

    def open_terminal(self) -> None: ...

    def message(self, text: str, kind: str = "info") -> None: ...

    def focus_editor(self) -> None: ...

    def focus_explorer(self) -> None: ...

    def open_path(self, path: Path) -> None: ...

    def open_path_later(self, path: Path) -> None: ...

    def save_document(self) -> None: ...

    def run_command(self, name: str) -> None: ...

    def ui_refresh(self) -> None: ...

    def after_pane_focus(self) -> None: ...

    def request_completion(self, manual: bool = False) -> None: ...

    def accept_completion(self) -> None: ...

    def run_worker(self, coro: Any, **kwargs: Any) -> Any: ...

    def prompt_completions(self, text: str, mode: str) -> list[str]: ...

    def on_prompt_cancel(self) -> None: ...



    # === called by app_features/explorer ===

    def explorer_new_file_prompt(self, dir: Optional[Path]) -> None: ...

    def explorer_new_dir_prompt(self, dir: Optional[Path]) -> None: ...

    def explorer_rename_prompt(self, path: Optional[Path]) -> None: ...

    def explorer_delete_prompt(self, path: Optional[Path]) -> None: ...

    def new_buffer(self, show: bool = True) -> None: ...

    def _open_document_path(self, path: Path, *, target_leaf: Optional[Any] = None) -> Optional[Document]: ...



    # === called by app_features/docs ===

    def _push_overlay(self, screen: Any) -> None: ...



    # === called by services/extensions ===

    def run_shell_command(self, command: str, show_output: bool = True) -> Any: ...

```


**`interfaces.py` import declarations** (top level):


```python
from __future__ import annotations

from pathlib import Path

from typing import Any, Callable, Optional, Protocol, Union



# Only import lower-layer modules that won't cause cycles

from yate.editor_core.buffer import TextBuffer

from yate.editor_core.document import Document

from yate.editor_core.search import SearchEngine

from yate.editor_lsp import LspManager

```


**Important notes**:


- Types such as `Keymap`, `Workspace`, `YateConfig`, `PaneManager` should **not be imported directly** (may cause cycles); use `Any` or string forward references in Protocol method signatures

- If a type is genuinely needed, you can defer-import it inside `interfaces.py` (inside a function body) or use TYPE_CHECKING only for `interfaces.py` itself

- The first version heavily used `Any` due to the concerns above (see §4)


---


## 3. Implementation Steps (dependency order, bottom-up)


```
Step 1: interfaces.py         ← no dependencies, created first
   ↓
Step 2: keymaps/*             ← bottom-most business logic
   ↓
Step 3: services/extensions   ← depends on keymaps
   ↓
Step 4: editor_view/*         ← depends on keymaps + services
   ↓
Step 5: app_features/*        ← already extracted but still references YateApp
   ↓
Step 6: diagnostics.py
   ↓
Step 7: extensions/python_lsp
   ↓
Step 8: yate/app.py (optional explicit inheritance)
```


After each step, run `python -c "import yate.app"` to verify the import chain is healthy.


### Step 1: Create `yate/interfaces.py`


**File**: `yate/interfaces.py` (new)


**Design principles**:


- Zero dependency on `yate.app` or any module that imports `yate.app`

- Only import lower-layer packages: `typing`, `pathlib`, `yate.editor_core.*`, `yate.editor_lsp.*`, `yate.editor_syntax.*`

- For methods inherited from Textual (`run_worker`, `screen_stack`, `_push_overlay`) use `Any` or a minimal Protocol

- For private attributes (`_terminal_visible`, `_explorer_target`) that lower-layer modules actually access, also include them in the Protocol


See §2.3 for the member list.


### Step 2: Modify `yate/keymaps/base.py`


**Current TYPE_CHECKING block**:


```python
from typing import TYPE_CHECKING, Callable, Optional, Union



if TYPE_CHECKING:
    from yate.app import YateApp

```


**Change to**:


```python
from typing import Callable, Optional, Union
from yate.interfaces import AppProtocol

```


**Positions needing annotation changes**:


- `ActionContext.__init__(self, app: "YateApp")` → `ActionContext.__init__(self, app: AppProtocol)`


### Step 3: Modify `yate/keymaps/vim.py`


**Current TYPE_CHECKING block**:


```python
if TYPE_CHECKING:
    from yate.app import YateApp
    from yate.editor_core.buffer import TextBuffer

```


**Change to**:


```python
from yate.interfaces import AppProtocol
# TextBuffer is already imported directly from yate.editor_core.buffer (not a circular dependency)

```


**Annotation changes needed**:


- `_enter_insert(self, app: YateApp)` → `_enter_insert(self, app: AppProtocol)`


### Step 4: Modify `yate/services/extensions.py`


**Current TYPE_CHECKING block**:


```python
if TYPE_CHECKING:
    from yate.app import YateApp
    from yate.keymaps.base import Keymap

```


**Change to**:


```python
from yate.interfaces import AppProtocol
from yate.keymaps.base import Keymap  # direct runtime import (keymaps.base no longer cycles)

```


**Annotation changes needed**: all `"YateApp"` → `AppProtocol`


### Step 5: Modify `yate/editor_view/*.py` (9 files)


**Common template**:


```python
# Before
from typing import TYPE_CHECKING, ...
if TYPE_CHECKING:
    from yate.app import YateApp
    from ... # others

# After
from typing import ...  # remove TYPE_CHECKING
from yate.interfaces import AppProtocol
```


**Specific changes per file**:


| File | TYPE_CHECKING imports | Annotation changes |
| --- | --- | --- |
| `editor_view/editor.py` | `YateApp`, `Document`, `Leaf` | `YateApp`→`AppProtocol`; import `Document` directly; keep `Leaf` as string (`from __future__ import annotations`) |
| `editor_view/panes.py` | `YateApp`, `EditorView` | `YateApp`→`AppProtocol`; keep `EditorView` as string annotation (deferred import inside function body already handled) |
| `editor_view/explorer.py` | `YateApp` | → `AppProtocol` |
| `editor_view/palette.py` | `YateApp` | → `AppProtocol` |
| `editor_view/commandline.py` | `YateApp` | → `AppProtocol` |
| `editor_view/statusbar.py` | `YateApp` | → `AppProtocol` |
| `editor_view/modals.py` | `YateApp` | → `AppProtocol` |
| `editor_view/completion.py` | `YateApp`, `TextBuffer` | `YateApp`→`AppProtocol`; import `TextBuffer` directly |
| `editor_view/terminal.py` | `YateApp` | → `AppProtocol` |


### Step 6: Modify `yate/app_features/*.py` (5 files)


| File | Annotation changes |
| --- | --- |
| `app_features/commands.py` | `"YateApp"` → `AppProtocol` |
| `app_features/completion.py` | `"YateApp"` → `AppProtocol` |
| `app_features/docs.py` | `"YateApp"` → `AppProtocol` |
| `app_features/explorer.py` | `"YateApp"` → `AppProtocol` |
| `app_features/terminal.py` | `"YateApp"` → `AppProtocol` |


### Step 7: Modify `yate/diagnostics.py`


Remove the TYPE_CHECKING block, import `AppProtocol`, and change `"YateApp"` to `AppProtocol`.


### Step 8: Modify `yate/extensions/python_lsp.py`


Remove the TYPE_CHECKING import of `ExtensionAPI` and change it to a direct runtime import (`services.extensions` has been modified by now and no longer cycles):


```python
from yate.services.extensions import ExtensionAPI

```


### Step 9: Optional — Make `YateApp` Explicitly Inherit `AppProtocol`


```python
# yate/app.py
from yate.interfaces import AppProtocol



class YateApp(App[None], AppProtocol):
    ...

```


This is not mandatory (Protocol is structural subtyping), but explicit inheritance can:


- Let the IDE check at `YateApp` class definition time whether it satisfies the Protocol

- Provide a better "Go to Definition" experience for Protocol members


---


## 4. Refinement Plan v3: Eliminate `Any` in `interfaces.py`


> Source: `remove_type_checking_v3_plan.md`.
> Prerequisite: After `b4a354f` introduced `AppProtocol`, to keep `interfaces.py` a leaf layer, many members were written as `Any` + real-name comments (e.g., `workspace: Any  # Workspace`). This section replaces those that can be safely replaced with concrete types, and converts those that cannot be directly imported into precise forward references.


### 4.1 Complete `Any` Audit List


| # | Location | Current type | Target type | Safety |
| --- | --- | --- | --- | --- |
| 1 | `workspace` | `Any` | `Workspace` | ✅ direct |
| 2 | `keymaps: dict[str, ...]` | `Any` | `Keymap` | ⚠️ forward |
| 3 | `actions` | `Any` | `ActionRegistry` | ⚠️ forward |
| 4 | `commands` | `Any` | `CommandRegistry` | ⚠️ forward |
| 5 | `extension_loader` | `Any` | `ExtensionLoader` | ⚠️ forward |
| 6 | `active_keymap` (property) | `Any` | `Keymap` | ⚠️ forward |
| 7 | `config` | `Any` | `YateConfig` | ✅ direct |
| 8 | `completion_popup` | `Optional[Any]` | `Optional[CompletionPopup]` | ⚠️ forward |
| 9 | `prompt_bar` | `Optional[Any]` | `Optional[PromptBar]` | ⚠️ forward |
| 10 | `panes` | `Optional[Any]` | `Optional[PaneManager]` | ⚠️ forward |
| 11 | `editor_view` | `Optional[Any]` | `Optional[EditorView]` | ⚠️ forward |
| 12 | `explorer_tree` | `Optional[Any]` | `Optional[ExplorerTree]` | ⚠️ forward |
| 13 | `terminal_panel` | `Optional[Any]` | `Optional[TerminalPanel]` | ⚠️ forward |
| 14 | `screen_stack` (property) | `list[Any]` | **keep `list[Any]`** | Textual |
| 15 | `screen` (property) | `Any` | **keep `Any`** | Textual |
| 16 | `_terminal_factory` | `Optional[Callable[..., Any]]` | **keep** | callback |
| 17 | `_open_document_path(..., target_leaf)` | `Optional[Any]` | `Optional[Leaf]` | ✅ direct |
| 18 | `try_window_prefix(event)` | `Any` | **keep `Any`** | Textual |
| 19 | `run_worker(work, ...) -> Any` | `Any` | **keep `Any`** | Textual |
| 20 | `_push_overlay(screen)` | `Any` | **keep `Any`** | Textual |
| 21 | `_split_with_path(axis, ...)` | `Any` | `Axis` | ✅ direct |
| 22 | `run_shell_command(...) -> Any` | `Any` | `ShellResult` | ✅ direct |


**Summary**: **5** can be safely replaced directly; **9** need forward references; **8** are intentionally kept as `Any` (Textual internals or opaque callbacks).


### 4.2 Why Some Imports Are Unsafe


```
interfaces.py  ←──  keymaps/base.py  (imports AppProtocol)
     ↑                                        ↑
     └──── would cause cycle if we import ────┘
              Keymap at runtime
```


Each module in the `editor_view` / `app_features` / `services` layers now imports `AppProtocol` for type annotations. If `interfaces.py` reverse-imports them at **runtime**, Python will hit an import cycle before any module finishes initializing. The solution is `TYPE_CHECKING`: the static analyzer sees the import, the runtime interpreter skips it; combined with `from __future__ import annotations` (annotations become strings), forward references are runtime-safe while remaining precise for pyright.


**This is fundamentally different from the old TYPE_CHECKING pattern**: the old pattern had *downstream* modules reverse-import the *composition root* (`yate.app.YateApp`), a direction that violates the dependency structure; here `interfaces.py` only uses `TYPE_CHECKING` for the **concrete classes** that implement that Protocol, and imports nothing at runtime that depends on itself — this is a legitimate use of `TYPE_CHECKING`, not a stopgap patch for a broken architecture.


### 4.3 Safe / Unsafe Import Verification


**Can be imported directly (zero internal dependencies)**:


| Target | Module | Internal imports | Cycle risk |
| --- | --- | --- | --- |
| `Workspace` | `yate.services.workspace` | `fnmatch, dataclasses, pathlib, typing` | None |
| `ShellResult` | `yate.services.shell` | `subprocess, sys, dataclasses, pathlib, typing` | None |
| `YateConfig` | `yate.config` | `dataclasses, pathlib, typing, yate.editor_view.theme` | theme only imports `editor_syntax.tokens` → None |
| `Axis` | `yate.editor_view.pane_types` | `dataclasses, typing, yate.editor_core.*` | None |
| `Leaf` | `yate.editor_view.pane_types` | same as above | None |


**Only forward references allowed (would cycle at runtime)**:


| Target | Module | Reverse import | Cycle reason |
| --- | --- | --- | --- |
| `Keymap` | `yate.keymaps.base` | `from yate.interfaces import AppProtocol` | direct |
| `ActionRegistry` | `yate.actions` | imports `keymaps.base.ActionContext` → keymaps.base imports interfaces | indirect |
| `CommandRegistry` | `yate.app_features.commands` | `from yate.interfaces import AppProtocol` | direct |
| `ExtensionLoader` | `yate.services.extensions` | `from yate.interfaces import AppProtocol` | direct |
| `CompletionPopup` | `yate.editor_view.completion` | `from yate.interfaces import AppProtocol` | direct |
| `PromptBar` | `yate.editor_view.commandline` | `from yate.interfaces import AppProtocol` | direct |
| `EditorView` | `yate.editor_view.editor` | `from yate.interfaces import AppProtocol` | direct |
| `ExplorerTree` | `yate.editor_view.explorer` | `from yate.interfaces import AppProtocol` | direct |
| `PaneManager` | `yate.editor_view.panes` | imports `editor` → editor imports interfaces | indirect |
| `TerminalPanel` | `yate.editor_view.terminal` | `from yate.interfaces import AppProtocol` | direct |


### 4.4 Implementation Steps


**Step 1 — Add safe direct imports in `interfaces.py`**


```python
# New top-level imports (no cycle risk)
from yate.config import YateConfig
from yate.editor_view.pane_types import Axis, Leaf
from yate.services.shell import ShellResult
from yate.services.workspace import Workspace

```


Update members:


```python
workspace: Workspace

config: YateConfig

_split_with_path(self, axis: Axis, args: str) -> None: ...

_open_document_path(
    self, path: Path, *, target_leaf: Optional[Leaf] = None
) -> Optional[Document]: ...

run_shell_command(
    self, command: str, show_output: bool = True
) -> ShellResult: ...
```


**Step 2 — Add TYPE_CHECKING block for forward references**


```python
from typing import Any, Callable, Optional, Protocol, TYPE_CHECKING



if TYPE_CHECKING:
    from yate.actions import ActionRegistry
    from yate.app_features.commands import CommandRegistry
    from yate.editor_view.commandline import PromptBar
    from yate.editor_view.completion import CompletionPopup
    from yate.editor_view.editor import EditorView
    from yate.editor_view.explorer import ExplorerTree
    from yate.editor_view.panes import PaneManager
    from yate.editor_view.terminal import TerminalPanel
    from yate.keymaps.base import Keymap
    from yate.services.extensions import ExtensionLoader

```


Update members (with `from __future__ import annotations` auto-stringifying):


```python
keymaps: dict[str, Keymap]

actions: ActionRegistry

commands: CommandRegistry

extension_loader: ExtensionLoader



@property
def active_keymap(self) -> Keymap: ...



completion_popup: Optional[CompletionPopup]
prompt_bar: Optional[PromptBar]
panes: Optional[PaneManager]
editor_view: Optional[EditorView]
explorer_tree: Optional[ExplorerTree]
terminal_panel: Optional[TerminalPanel]
```


**Step 3 — Remove redundant comments**: after replacement, comments like `# yate.services.workspace.Workspace` should be removed.


**Step 4 — Update module docstring** to reflect the "two strategies":


```python
"""...



This module uses two strategies for type precision:



1. **Direct top-level imports** for types that live in truly leaf-level
   packages (``Workspace``, ``YateConfig``, ``Axis``, ``Leaf``,
   ``ShellResult``).  These create no cycle.



2. **TYPE_CHECKING + string forward refs** for types whose module imports
   ``AppProtocol`` back (``Keymap``, ``ActionRegistry``, ``CommandRegistry``,
   all editor_view widgets).  The imports are resolved at static-analysis
   time only, so no runtime cycle occurs.



Textual framework internals (``screen``, ``run_worker``, ``_push_overlay``)
remain ``Any`` because their concrete types are defined in the third-party
library and are out of this project's control.
"""
```


**Step 5 — Verification**


```bash
python -c "from yate.interfaces import AppProtocol; print('interfaces OK')"
python -c "from yate.app import YateApp; print('YateApp OK')"
python -m pyright yate/ tests/    # expect 0 errors, 0 warnings
python -m pytest tests/ -q        # expect all pass
python -m yate --help             # expect normal CLI
```


### 4.5 Side Fix: `completion.py::accept()` Row-Range Judgment


```python
# Before (semantically obscure — "row != r0 or row != r1" means
# "row is not simultaneously equal to both", which is always true when
# r0 != r1)
if row != r0 or row != r1:
    return



# After (semantically clear — "cursor left the completion row range")
if row < r0 or row > r1:
    return
```


All current completion items are single-line (`r0 == r1`), so both forms behave the same in practice; the new form is semantically unambiguous and also correctly handles the hypothetical multi-line scenario. **This item is the same defect as the blocker in review v2 §5.1**; it appears again here because it was also included in the v3 refinement plan.


### 4.6 Execution Notes


1. **Do not add `@runtime_checkable` to `AppProtocol`**: it would force runtime evaluation of members one by one, pulling in the TYPE_CHECKING imports and re-triggering the very cycle we just avoided. pyright's structural subtyping needs no runtime support.

2. **Keep `from __future__ import annotations` at the top of `interfaces.py`**: this is the prerequisite for string forward references to work; removing it would immediately cause `ImportError`.

3. **Incrementally verify the TYPE_CHECKING import block**: after adding each batch, run `python -c "from yate.app import YateApp"` to detect cycles early. Some modules (e.g., `PaneManager`) are reached indirectly via `EditorView`, so the cycle is not obvious.

4. **One logical step per commit**: Step 1-2 and Step 5 (completion fix) are independent; splitting them helps `git bisect`.


---


## 5. Two Rounds of PR Review Records


### 5.1 Review v2 (2026-09-18 14:48)


| Review rule | Review content | Conclusion | Completion time |
| --- | --- | --- | --- |
| Functionality & logic | Does the code execute as expected? Any logic errors or unhandled edge cases? | ❌ Failed | 2026-09-18 14:48:25 |
| Security | Any risks such as SQL injection, XSS, command injection, sensitive-info leakage? | ✅ Passed | 2026-09-18 14:48:25 |
| Performance | Any obvious performance bottlenecks (e.g., overly deep nesting, redundant queries, memory leaks)? | ✅ Passed | 2026-09-18 14:48:25 |
| Maintainability | Is the code clear and readable? Are comments sufficient? Are names reasonable? | ⚠️ To optimize | 2026-09-18 14:48:25 |


**Conclusion**: ⛔ 1 blocker, 3 improvement items. **Risk level**: medium.


This PR involves a large-scale refactoring of 23 files, with the main goal of removing all `TYPE_CHECKING` blocks, introducing `AppProtocol` in `yate/interfaces.py` as a dependency-inversion layer, while extracting `yate/editor_view/pane_types.py` as a pure data model to break the circular dependency.


- **New files**: `yate/interfaces.py` (`AppProtocol` abstraction layer), `yate/editor_view/pane_types.py` (pane-tree data structure)

- **Core pattern change**: function signatures in nearly all files change from `app: "YateApp"` to `app: AppProtocol`

- **Import changes**: about 18 files remove `from typing import TYPE_CHECKING` and the `if TYPE_CHECKING:` block

- **Type annotation simplification**: PEP 563 already defers annotation evaluation to strings at runtime, so `TYPE_CHECKING` is no longer needed to avoid circular imports

- **Feature enhancement**: `app_features/completion.py` rewritten, introducing more complete completion staleness detection


#### 🚫 Blocker: `accept()` Cross-Line Condition Wrongly Rejects Multi-Line Completions


Location: `yate/app_features/completion.py` (functionality / logic)


```python
def accept(self) -> None:
    ...
    if item.has_range():
        r0 = item.range_start_row or 0
        c0 = item.range_start_col or 0
        r1 = item.range_end_row or 0
        c1 = item.range_end_col or 0
        # Cursor left the row(s) the completion was for — discard.
        if row != r0 or row != r1:    # ← problematic line
            return
```


When `r0 != r1`, `row` can never equal both `r0` and `r1` simultaneously, so this condition is always true and all cross-line completions are rejected unconditionally.


**Suggested fix** (equivalent to §4.5):


```python
if row < r0 or row > r1:      # or if not (r0 <= row <= r1):
    return
```


#### ⚠️ Improvement Items


1. **Too much `Any` in `AppProtocol` weakens type safety** (maintainability): many fields use `Any` instead of real type annotations. It is recommended to use string forward references where no runtime import conflict arises, e.g., `workspace: 'Workspace'`, `keymaps: dict[str, 'Keymap']`, `config: 'YateConfig'`, `actions: 'ActionRegistry'`, `commands: 'CommandRegistry'`, `extension_loader: 'ExtensionLoader'`, `screen_stack: list['Screen']`, `screen: 'Screen'`, and return values as `object`. → This item directly gave rise to the v3 refinement plan in §4.


2. **`Leaf.states` `default_factory` can be simplified** (maintainability):


   ```python
   # Current (correct but verbose)
   states: dict[int, ViewState] = field(default_factory=lambda: dict[int, ViewState]())
   # Suggested (behaviorally equivalent, more Pythonic)
   states: dict[int, ViewState] = field(default_factory=dict)
   ```


3. **`remove_node` in-place modification may cause side effects** (maintainability): the function modifies `node.children` / `node.sizes` in place yet returns a new `Node`, an inconsistent semantics; if other code holds a reference to the same `Split` instance, it will be unexpectedly affected. Suggestion: if returning a new tree, copy `node` before modifying, or clearly state the "in-place modification" semantics in the docstring.


### 5.2 Review v3 (2026-09-18 19:51)


| Review rule | Review content | Conclusion | Completion time |
| --- | --- | --- | --- |
| Functionality & logic | Does the code execute as expected? Any logic errors or unhandled edge cases? | ❌ Failed | 2026-09-18 19:51:25 |
| Security | Any risks such as SQL injection, XSS, command injection, sensitive-info leakage? | ✅ Passed | 2026-09-18 19:51:25 |
| Performance | Any obvious performance bottlenecks (e.g., overly deep nesting, redundant queries, memory leaks)? | ⚠️ To optimize | 2026-09-18 19:51:25 |
| Maintainability | Is the code clear and readable? Are comments sufficient? Are names reasonable? | ⚠️ To optimize | 2026-09-18 19:51:25 |


**Conclusion**: ⛔ 2 blockers, 2 improvement items. **Risk level**: medium.


Change summary: added `interfaces.py` defining `AppProtocol` to achieve dependency inversion; created `pane_types.py` as a pure data-model layer to decouple editor and panes; extracted `CompletionController` logic into a standalone file; removed TYPE_CHECKING conditional imports from multiple files and unified them to use the new interface; optimized completion trigger logic in vim mode.


#### 🚫 Blockers


1. **Direct dictionary-key access in `_vim_insert_mode` may raise `KeyError`** (functionality / logic): `yate/app_features/completion.py`


   ```python
   # Current: crashes if key does not exist (e.g., during abnormal state transitions)
   vim = self._app.keymaps["vim"]

   # Suggested: safe access + reasonable default
   vim = self._app.keymaps.get("vim")
   if vim is None:
       return True   # safe default value
   ```


2. **`reconcile` using `id()` as a state key is unstable** (functionality / logic): `yate/editor_view/panes.py`


   ```python
   # Current: key becomes invalid when Document is rebuilt (file reopened)
   state = leaf.states.get(id(leaf.doc))

   # Suggested: use a stable identifier
   state = leaf.states.get(leaf.doc.path)
   ```


#### ⚠️ Improvement Items


1. **`reconcile` full rebuild of the widget tree hurts performance** (performance): `yate/editor_view/panes.py`


   ```python
   for child in list(self.children):
       await child.remove()
   await self.mount(self._build(self.manager.root))
   ```


   Suggestion: introduce a diffing mechanism that only updates changed nodes and reuses unchanged `EditorView` instances.


2. **`panes.py` re-exports `pane_types` contents without deprecation guidance** (maintainability): `__all__` lists `Axis`, `Leaf`, `Node`, etc., but gives no hint. Suggestion: add a comment indicating imports should come from `yate.editor_view.pane_types`, and plan to remove these exports in the future.


### 5.3 Final Disposition (reviewed 2026-09-23): All items closed, but the plan itself was superseded


> Review conclusion: historical review record; all blockers have been fixed, and the reviewed objects have been superseded by subsequent refactoring. `yate/interfaces.py` and `AppProtocol` were **entirely deleted** in the "layering refactoring", and the `app_features/*` directory was also deleted; the current architecture uses concrete objects and `yate/editor.py` (`Editor`), no longer depending on `AppProtocol` or any central interface layer (still retaining 4 frozen whitelist `Protocol`s, see the 2026-09-28 note at the top).


| Source | Problem | Final disposition |
| --- | --- | --- |
| Review v2 blocker | `accept()` cross-line condition `row != r0 or row != r1` | ✅ Fixed: changed to row-range judgment, plus column / prefix guards (see `completion-staleness-check-plan.md`) |
| Review v2 improvement 1 | Too much `Any` in `AppProtocol` | ⛔ N/A: `AppProtocol` deleted |
| Review v2 improvement 2 | `Leaf.states` `default_factory` | ✅ Evolved: now `dict[int, ViewState]`, key changed from `id(doc)` to stable `Document.uid` (**2026-09-28 verification correction**: the original `yate/editor_view/pane_types.py` was deleted; the model now lives in `yate/session.py`, see `session.py:260` `Leaf.state_for`) |
| Review v2 improvement 3 | `remove_node` in-place modification | ✅ Design retained: `session.py` (formerly `pane_types.py`) maintains the model's "rebuild in place" strategy, see in-file comments and `split-panes-plan.md` |
| Review v3 blocker 1 | `_vim_insert_mode` direct `keymaps["vim"]` may `KeyError` | ✅ Fixed: changed to safe access (original `app_features/completion.py` deleted, logic migrated to `yate/completion.py`) |
| Review v3 blocker 2 | `reconcile` using `id()` as state key | ✅ Fixed: changed to `Document.uid` (stable auto-increment id), `Leaf.states: dict[int, ViewState]`, with a comment explaining it avoids key invalidation caused by document rebuilds |
| Review v3 improvement 1 | `reconcile` full rebuild of widget tree | ℹ️ Intentional design: `PaneHost` explicitly states "whole-tree rebuild + EditorView is cheap and disposable, all state externalized to the model", see `split-panes-plan.md` |
| Review v3 improvement 2 | `panes.py` re-export lacks guidance | ✅ Converged: the pure data model was first extracted to `pane_types.py`, then sunk to `yate/session.py` (L1) in Plan G on 2026-09-23; the deprecated re-exports and `__all__` in `panes.py` are deleted, leaving only `PaneManager` / `PaneHost` |


---


## 6. Verification Plan


**6.1 Import Verification (run immediately after changes)**


```bash
python -c "from yate.interfaces import AppProtocol; print('interfaces OK')"
python -c "from yate.keymaps.base import ActionContext, Keymap; print('keymaps OK')"
python -c "from yate.services.extensions import ExtensionAPI; print('extensions OK')"
python -c "from yate.editor_view.editor import EditorView; print('editor OK')"
python -c "from yate.app import YateApp; print('YateApp OK')"
```


**6.2 Type Checking (pyright strict)**


```bash
python -m pyright yate/  # project configured in strict mode
```


Expected: zero new diagnostics (some `AppProtocol` members may need refinement, see §4).


**6.3 Run Tests**


```bash
python -m pytest tests/ -v --tb=short
```


**6.4 Startup Smoke Test**


```bash
python -m yate --help  # CLI normal
```


### Success Criteria


- ✅ All 19 TYPE_CHECKING blocks removed, or reduced to `editor_view`-internal types (not involving `yate.app`)

- ✅ No runtime `ImportError`

- ✅ pyright strict mode with zero new errors

- ✅ All existing tests pass

- ✅ CLI starts normally


---


## 7. Risk Analysis


| Risk | Probability | Impact | Mitigation |
| --- | --- | --- | --- |
| `AppProtocol` missing a member, pyright errors | Medium | Low | Protocol is incremental; just add the missing one when found; no runtime impact |
| Protocol member types too broad (used `Any`) | Low | Low | Can iteratively refine types later; current goal is removing TYPE_CHECKING (→ resolved by §4) |
| `editor_view` internal cycle string annotations unresolvable by pyright | Low | Medium | pyright handles same-package forward references well; can keep a minimal TYPE_CHECKING for `editor_view`-internal types only |
| After change, some file imports before `YateApp` initializes | Very low | High | Step-by-step changes + per-step import verification; Protocol does not depend on `YateApp`, lower-layer modules won't trigger cycles |
| (§4 addendum) A TYPE_CHECKING import actually cycles at runtime (missing transitive dependency) | Medium | High | After adding each import batch, run `python -c "from yate.app import YateApp"`; pyright does not detect runtime cycles |
| (§4 addendum) pyright strict reports `reportUnknownVariableType` on former `Any` members | Low | Low | `Any` suppresses this rule; concrete types are equally inferable. If still reported, add explicit property annotations |
| (§4 addendum) TYPE_CHECKING block bloat hurts maintainability | Low | Low | Group by package + section comments (`# editor_view widgets`, `# services`); current 10 entries are manageable |
| (§4 addendum) `Axis` / `Leaf` imported from `pane_types.py` conflict with same names elsewhere | Very low | Low | No `Axis` with the same name exists in the repo; grep once more before finalizing |
| (§4 addendum) `completion.py` row-range change affects undocumented multi-line completion scenarios | Very low | Low | Current LSP/prefix completions produce no multi-line ranges; the new form is strictly more correct |


---


## 8. Future Evolution Directions (original v3 plan §8, none implemented)


1. **Generate a `yate.interfaces` type-alias re-export module**: create `yate/interfaces/__init__.py`, re-exporting `AppProtocol` together with the now-safely-importable concrete types (`Workspace`, `YateConfig`, `Axis`, `Leaf`, `ShellResult`), providing a unified import surface for downstream.


2. **Automatically check for residual `Any` in `interfaces.py`**: pyright strict's `reportUnknownType` does not flag `Any` inside Protocol definitions; a CI script can grep `: Any` and compare against a whitelist (Textual internal types + opaque callbacks).


3. **Provide a `_TextualProtocol` for the Textual integration surface**: the 8 members kept as `Any` are all Textual types (`screen`, `run_worker`, `_push_overlay`, `try_window_prefix(event)`, etc.); a small Protocol can describe the subset of the Textual API that YateApp depends on; the payoff is significant when Textual frequently breaks compatibility.


4. **Extract leaf-level stub modules for `Keymap` / `ActionRegistry` / `CommandRegistry`**: currently these classes themselves import `AppProtocol`, which causes the cycle; if each splits out a minimal stub while keeping the implementation elsewhere, `interfaces.py` could import them directly without TYPE_CHECKING. This is a larger change, but yields a cleaner long-term architecture.


5. **Relax `reportMissingTypeStubs=false` only for Textual-related imports**: revisit those 8 `Any`s once Textual's type stubs mature.


> All the directions above are premised on "continuing to use Protocol". **The actual evolution path was a different one**: the entire `interfaces.py` / `app_features/*` was deleted in favor of concrete objects + `Editor` raised up — see [app-layering-refactoring-plans/overview.md](app-layering-refactoring-plans/overview.md).
