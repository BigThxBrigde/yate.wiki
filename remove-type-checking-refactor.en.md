# Removing the TYPE_CHECKING circular dependency — refactoring (merged document)

> This file was merged and consolidated from the following 4 historical documents (the originals have been deleted):
>
> | Original document | Content | Date |
> | --- | --- | --- |
> | `remove_type_checking_plan.md` | Main refactoring plan v2 (Protocol dependency inversion) | 2026-09-18 |
> | `remove_type_checking_review_v2.md` | PR review v2 | 2026-09-18 14:48 |
> | `remove_type_checking_review_v3.md` | PR review v3 | 2026-09-18 19:51 |
> | `remove_type_checking_v3_plan.md` | v3 refinement plan (eliminating `Any`) | 2026-09-22 |
>
> ---
>
> **Status: historical plan, superseded by the later refactoring (2026-09-22).**
>
> The direct goal of this plan (removing `TYPE_CHECKING`) was achieved, but its intermediate artifacts
> `yate/interfaces.py` (`AppProtocol`) and `app_features/*` were **deleted wholesale** in the
> "layered refactoring" that immediately followed. The current architecture no longer has an
> "application-wide protocol": shared state became
> **concrete objects** (`EditorSession` / `KeymapSet` / `ActionRegistry` /
> `CommandRegistry`), and operation logic moved up into `yate/editor.py` (`Editor`).
>
> **2026-09-28 verification addendum** (corrects only the "current architecture" descriptions; the historical body is untouched):
>
> 1. **"No `Protocol` of any kind" needs a qualifier**: the current tree still keeps **4 legacy frozen** `Protocol` classes
>    (`editor_view/editor.py::PaneRegistry`, `editor_syntax/engine.py::SyntaxBackend`,
>    `editor_syntax/ts_backend/backend.py::_TsPoint` / `_TsNode`), frozen by the
>    `tests/test_architecture.py:77-81` `ALLOWED_PROTOCOLS` whitelist and barred from growing
>    (rules R2). The accurate statement is "no `AppProtocol`, no central interface layer, no new `Protocol`".
> 2. **New L0 leaf packages**: `yate/keyproto/` (key chord model + Windows chord driver; the former
>    `yate/editor_view/keys.py` has been merged into `yate/keyproto/legacy.py`) and `yate/editor_sprites/`
>    (screensaver sprite data and pure rendering); both fall under the R4 UI-free guard together with `keymaps/*` and `services/*`.
> 3. **The rules have been extended with R12 / R13** (since 2026-09-27): R12 routes all repository logging through the `tracing` singleton and
>    forbids touching the Textual devtools channel directly; R13 gives components self-owned theme coloring and scrollbar injection. This ADR body
>    (§1–§8) was written before those two and does not cover them.
>
> **For the current authoritative architecture definition, defer to [app-layering-refactoring-plans/overview.md](app-layering-refactoring-plans/overview.md)
> and [`.trae/rules/architecture-boundaries.md`](../rules/architecture-boundaries.md)**;
> this document is kept as an architecture decision record (ADR) whose body describes the **historical implementation** — do not compare it against the current code.

**Reading guide**

- §1 Problem analysis | §2 Solution | §3 Implementation steps — from the original main plan v2
- §4 The refinement plan for eliminating `Any` — from the original v3 refinement plan
- §5 The two PR review records and their final disposition — from the original v2 / v3 reviews
- §6 Verification plan | §7 Risk analysis | §8 Follow-up evolution directions

---

## 1. Problem analysis

### 1.1 Circular dependency map

```
yate.app (composition root)
├── from yate.keymaps.base   import Keymap, ActionContext
├── from yate.keymaps.vim    import VimKeymap, VimMode
├── from yate.services.extensions import ExtensionAPI, ExtensionLoader
├── from yate.editor_view.editor   import EditorView
├── from yate.editor_view.panes    import Leaf, PaneManager
├── from yate.editor_view.*        import 8 widgets
├── from yate.app_features.*       import 5 feature modules
└── from yate.diagnostics          import (function-signature references only)

All ← directions import YateApp back through `if TYPE_CHECKING:`
```

### 1.2 Complete TYPE_CHECKING file list

| # | File | TYPE_CHECKING imports | `__future__ annotations` | Used at runtime? |
| --- | --- | --- | --- | --- |
| 1 | `keymaps/base.py` | `YateApp` | ✅ | ❌ annotations only `ActionContext.__init__(app: "YateApp")` |
| 2 | `keymaps/vim.py` | `YateApp`, `TextBuffer` | ✅ | ❌ annotations only `_enter_insert(app: YateApp)` |
| 3 | `services/extensions.py` | `YateApp`, `Keymap` | ✅ | ❌ annotations only `ExtensionAPI.__init__(app: "YateApp")` |
| 4 | `editor_view/editor.py` | `YateApp`, `Document`, `Leaf` | ✅ | ❌ annotations only `EditorView.__init__(app: YateApp)` + `leaf(self) -> Leaf` |
| 5 | `editor_view/panes.py` | `YateApp`, `EditorView` | ✅ | ❌ annotations only `PaneManager.__init__(app: "YateApp")` + the `"EditorView"` string annotation |
| 6 | `editor_view/explorer.py` | `YateApp` | ✅ | ❌ annotations only `__init__(self, yate: YateApp, ...)` |
| 7 | `editor_view/palette.py` | `YateApp` | ✅ | ❌ annotations only |
| 8 | `editor_view/commandline.py` | `YateApp` | ✅ | ❌ annotations only |
| 9 | `editor_view/statusbar.py` | `YateApp` | ✅ | ❌ annotations only |
| 10 | `editor_view/modals.py` | `YateApp` | ✅ | ❌ annotations only |
| 11 | `editor_view/completion.py` | `YateApp`, `TextBuffer` | ✅ | ❌ annotations only |
| 12 | `editor_view/terminal.py` | `YateApp` | ✅ | ❌ annotations only |
| 13 | `app_features/commands.py` | `YateApp` | ✅ | ❌ annotations only `register_commands(app: "YateApp")` |
| 14 | `app_features/completion.py` | `YateApp` | ✅ | ❌ annotations only `CompletionController.__init__(app: "YateApp")` |
| 15 | `app_features/docs.py` | `YateApp` | ✅ | ❌ annotations only |
| 16 | `app_features/explorer.py` | `YateApp` | ✅ | ❌ annotations only |
| 17 | `app_features/terminal.py` | `YateApp` | ✅ | ❌ annotations only |
| 18 | `diagnostics.py` | `YateApp` | ✅ | ❌ annotations only |
| 19 | `extensions/python_lsp.py` | `ExtensionAPI` | ✅ | ❌ annotations only |

**Key conclusions**:

- All **19 files** already have `from __future__ import annotations`
- TYPE_CHECKING imports are **used for type annotations only** (no `isinstance`, no runtime references)
- The problem is **purely at the type level**; runtime is already safe

### 1.3 The internal `editor_view` cycle (partially handled)

```
panes.py ←TYPE_CHECKING→ EditorView (editor.py)
editor.py ←TYPE_CHECKING→ Leaf (panes.py)
```

- `panes.py` already uses **string annotations** `"EditorView"` + **deferred imports inside function bodies** (`from yate.editor_view.editor import EditorView` inside `PaneHost._build()`)
- In `editor.py`, `Leaf` is used in the return-type annotation `def leaf(self) -> Leaf:`; at runtime it does **not directly depend** on the panes module (fetched via `self.yate.panes`)
- **Both TYPE_CHECKING blocks can be removed together** (in conjunction with `from __future__ import annotations`)

---

## 2. Solution: Protocol dependency inversion

Create `yate/interfaces.py`, defining the interface with `typing.Protocol`. All lower-level modules replace their `YateApp` annotations with `AppProtocol`.

```
Dependency directions after the refactoring (no cycles):

yate.interfaces (pure abstraction layer, depends only on editor_core + editor_lsp + editor_syntax)
    ↑ referenced by
    ├── yate.keymaps.*            ← AppProtocol
    ├── yate.services.extensions  ← AppProtocol
    ├── yate.editor_view.*        ← AppProtocol
    ├── yate.app_features.*       ← AppProtocol
    └── yate.diagnostics          ← AppProtocol

yate.app (concrete implementation, depends on all lower modules)
    └── YateApp automatically satisfies AppProtocol (structural subtyping)
```

### 2.1 Why the Protocol approach is best

| Option | Pros | Cons |
| --- | --- | --- |
| **Protocol dependency inversion** | Follows the Dependency Inversion Principle; no runtime impact; perfect IDE/pyright support | `AppProtocol` members require a complete audit |
| Direct runtime imports | Simple | Breaks the load order — `yate.app` tries to import lower modules before they finish initializing → `ImportError` |
| Deferred imports inside function bodies | Works around the cycle | Annotations need extra handling (unusable in function signatures); poor type-checker support |

### 2.2 Handling the internal `editor_view` cycle

The cycle inside the `editor_view` package is already handled correctly (string annotations + deferred imports inside function bodies). After removing TYPE_CHECKING, combined with `from __future__ import annotations`, all type references become strings, and pyright resolves them as follows:

- Simple names within the same package (`Leaf`, `EditorView`) → pyright looks them up inside the package
- Runtime imports inside function bodies (already present) → guarantee actual runtime availability

### 2.3 `AppProtocol` member list (exact audit result)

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

    # === from editor_view widget pointers ===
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

    # === inherited from Textual App ===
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

**`interfaces.py` import block** (top level):

```python
from __future__ import annotations
from pathlib import Path
from typing import Any, Callable, Optional, Protocol, Union

# import only the low-level modules that do not cause cycles
from yate.editor_core.buffer import TextBuffer
from yate.editor_core.document import Document
from yate.editor_core.search import SearchEngine
from yate.editor_lsp import LspManager
```

**Important notes**:

- Types such as `Keymap`, `Workspace`, `YateConfig`, `PaneManager` must **not be imported directly** (may trigger cycles); use `Any` or string forward references in Protocol method signatures
- If a type is truly needed, defer its import inside `interfaces.py` (within a function body) or use TYPE_CHECKING for `interfaces.py` itself only
- The first version used `Any` extensively for the reasons above (see §4)

---

## 3. Implementation steps (dependency order, bottom-up)

```
Step 1: interfaces.py         ← no dependencies, created first
   ↓
Step 2: keymaps/*             ← lowest-level business logic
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

After each step, run `python -c "import yate.app"` to verify the import chain is intact.

### Step 1: create `yate/interfaces.py`

**File**: `yate/interfaces.py` (new)

**Design principles**:

- Zero dependence on `yate.app` or any module that imports `yate.app`
- Import only low-level packages: `typing`, `pathlib`, `yate.editor_core.*`, `yate.editor_lsp.*`, `yate.editor_syntax.*`
- Use `Any` or a minimal Protocol for methods inherited from Textual (`run_worker`, `screen_stack`, `_push_overlay`)
- Include private attributes (`_terminal_visible`, `_explorer_target`) in the Protocol too if lower-level modules genuinely access them

For the member list see §2.3.

### Step 2: modify `yate/keymaps/base.py`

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

**Annotations to change**:

- `ActionContext.__init__(self, app: "YateApp")` → `ActionContext.__init__(self, app: AppProtocol)`

### Step 3: modify `yate/keymaps/vim.py`

**Current TYPE_CHECKING block**:

```python
if TYPE_CHECKING:
    from yate.app import YateApp
    from yate.editor_core.buffer import TextBuffer
```

**Change to**:

```python
from yate.interfaces import AppProtocol
# TextBuffer is already imported directly from yate.editor_core.buffer (not a cyclic dependency)
```

**Annotation to change**:

- `_enter_insert(self, app: YateApp)` → `_enter_insert(self, app: AppProtocol)`

### Step 4: modify `yate/services/extensions.py`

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

**Annotations to change**: all `"YateApp"` → `AppProtocol`

### Step 5: modify `yate/editor_view/*.py` (9 files)

**Generic template**:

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

**Per-file changes**:

| File | TYPE_CHECKING imports | Annotation changes |
| --- | --- | --- |
| `editor_view/editor.py` | `YateApp`, `Document`, `Leaf` | `YateApp`→`AppProtocol`; `Document` imported directly; `Leaf` kept as a string (`from __future__ import annotations`) |
| `editor_view/panes.py` | `YateApp`, `EditorView` | `YateApp`→`AppProtocol`; `EditorView` keeps its string annotation (the deferred import inside the function body already handles it) |
| `editor_view/explorer.py` | `YateApp` | → `AppProtocol` |
| `editor_view/palette.py` | `YateApp` | → `AppProtocol` |
| `editor_view/commandline.py` | `YateApp` | → `AppProtocol` |
| `editor_view/statusbar.py` | `YateApp` | → `AppProtocol` |
| `editor_view/modals.py` | `YateApp` | → `AppProtocol` |
| `editor_view/completion.py` | `YateApp`, `TextBuffer` | `YateApp`→`AppProtocol`; `TextBuffer` imported directly |
| `editor_view/terminal.py` | `YateApp` | → `AppProtocol` |

### Step 6: modify `yate/app_features/*.py` (5 files)

| File | Annotation change |
| --- | --- |
| `app_features/commands.py` | `"YateApp"` → `AppProtocol` |
| `app_features/completion.py` | `"YateApp"` → `AppProtocol` |
| `app_features/docs.py` | `"YateApp"` → `AppProtocol` |
| `app_features/explorer.py` | `"YateApp"` → `AppProtocol` |
| `app_features/terminal.py` | `"YateApp"` → `AppProtocol` |

### Step 7: modify `yate/diagnostics.py`

Remove the TYPE_CHECKING block, import `AppProtocol`, and change `"YateApp"` to `AppProtocol`.

### Step 8: modify `yate/extensions/python_lsp.py`

Remove the TYPE_CHECKING `ExtensionAPI` import and switch to a direct runtime import (`services.extensions` is fully modified by this point and no longer cycles):

```python
from yate.services.extensions import ExtensionAPI
```

### Step 9: optional — make `YateApp` explicitly inherit `AppProtocol`

```python
# yate/app.py
from yate.interfaces import AppProtocol

class YateApp(App[None], AppProtocol):
    ...
```

This is not required (Protocol is structural subtyping), but explicit inheritance:

- Lets the IDE check Protocol conformance right at the `YateApp` class definition
- Provides a better "Go to Definition" experience for Protocol members

---

## 4. Refinement plan v3: eliminating `Any` from `interfaces.py`

> Source: `remove_type_checking_v3_plan.md`.
> Prerequisite: after `b4a354f` introduced `AppProtocol`, many members were written as
> `Any` + a comment carrying the real name (e.g. `workspace: Any  # Workspace`) to keep `interfaces.py` a leaf layer. This section replaces the safely replaceable ones with concrete types,
> and the ones that cannot be imported directly with precise forward references.

### 4.1 Complete `Any` audit list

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

**Summary**: **5** spots can be safely replaced directly; **9** need forward references; **8** intentionally keep `Any` (Textual internals or opaque callbacks).

### 4.2 Why some imports are unsafe

```
interfaces.py  ←──  keymaps/base.py  (imports AppProtocol)
     ↑                                        ↑
     └──── would cause cycle if we import ────┘
              Keymap at runtime
```

Every module in the `editor_view` / `app_features` / `services` layers now imports `AppProtocol` for its type annotations.
If `interfaces.py` imported them back at **runtime**, Python would hit an import cycle before either module finishes initializing.
The remedy is `TYPE_CHECKING`: the static analyzer sees the import while the runtime interpreter skips it; combined with
`from __future__ import annotations` (annotations stringified), forward references are safe at runtime and precise for pyright.

**This differs fundamentally from the old TYPE_CHECKING pattern**: the old pattern had *downstream* modules import the *composition root*
(`yate.app.YateApp`) back — a direction that violates the dependency structure. Here `interfaces.py` only uses `TYPE_CHECKING`
to name the **concrete classes** that implement the Protocol, importing nothing that depends on itself at runtime — a legitimate use of
`TYPE_CHECKING`, not a stopgap patching bad architecture.

### 4.3 Safe / unsafe import verification

**Directly importable (zero internal dependencies)**:

| Target | Module | Internal imports | Cycle risk |
| --- | --- | --- | --- |
| `Workspace` | `yate.services.workspace` | `fnmatch, dataclasses, pathlib, typing` | None |
| `ShellResult` | `yate.services.shell` | `subprocess, sys, dataclasses, pathlib, typing` | None |
| `YateConfig` | `yate.config` | `dataclasses, pathlib, typing, yate.editor_view.theme` | theme imports only `editor_syntax.tokens` → None |
| `Axis` | `yate.editor_view.pane_types` | `dataclasses, typing, yate.editor_core.*` | None |
| `Leaf` | `yate.editor_view.pane_types` | same as above | None |

**Forward references only (would cycle at runtime)**:

| Target | Module | Imports back | Why it cycles |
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

### 4.4 Implementation steps

**Step 1 — add the directly-safe imports to `interfaces.py`**

```python
# New top-level imports (no cycle risk)
from yate.config import YateConfig
from yate.editor_view.pane_types import Axis, Leaf
from yate.services.shell import ShellResult
from yate.services.workspace import Workspace
```

Update the members:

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

**Step 2 — add a TYPE_CHECKING block for forward references**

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

Update the members (auto-stringified thanks to `from __future__ import annotations`):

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

**Step 3 — remove redundant comments**: after the replacement, comments like `# yate.services.workspace.Workspace` should be removed.

**Step 4 — update the module docstring** to reflect the "two strategies":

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

**Step 5 — verification**

```bash
python -c "from yate.interfaces import AppProtocol; print('interfaces OK')"
python -c "from yate.app import YateApp; print('YateApp OK')"
python -m pyright yate/ tests/    # expect 0 errors, 0 warnings
python -m pytest tests/ -q        # expect all pass
python -m yate --help             # expect normal CLI
```

### 4.5 Incidental fix: the `completion.py::accept()` row-range check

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

Current completion items are all single-row (`r0 == r1`), so both variants behave identically in practice; the new form is semantically unambiguous and correctly handles a hypothetical multi-row scenario. **This item is the same defect as the §5.1 review v2 blocker**; it appears again here because it was also folded into the v3 refinement plan.

### 4.6 Implementation notes

1. **Do not add `@runtime_checkable` to `AppProtocol`**: it forces runtime evaluation of members one by one, pulling the
   TYPE_CHECKING imports in and re-triggering the cycle we just avoided. pyright's structural subtyping needs no runtime support.
2. **Keep `from __future__ import annotations` at the top of `interfaces.py`**: it is the precondition for string forward references to work; removing it causes an immediate `ImportError`.
3. **Verify the TYPE_CHECKING import block incrementally**: after each added batch, run
   `python -c "from yate.app import YateApp"` to detect cycles early. Some modules (e.g. `PaneManager`)
   are reached indirectly through `EditorView`, so the cycle is not obvious.
4. **One logical step per commit**: Steps 1-2 and Step 5 (the completion fix) are mutually independent; separating them helps `git bisect`.

---

## 5. The two PR review records

### 5.1 Review v2 (2026-09-18 14:48)

| Review rule | Review content | Verdict | Completed at |
| --- | --- | --- | --- |
| Functionality & logic | Does the code behave as expected? Any logic errors or unhandled edge cases? | ❌ fail | 2026-09-18 14:48:25 |
| Security | Any risks of SQL injection, XSS, command injection, sensitive-information leaks, etc.? | ✅ pass | 2026-09-18 14:48:25 |
| Performance | Any obvious performance bottlenecks (e.g. deeply nested loops, redundant queries, memory leaks)? | ✅ pass | 2026-09-18 14:48:25 |
| Maintainability | Is the code clear and readable? Are comments sufficient? Is naming sensible? | ⚠️ needs optimization | 2026-09-18 14:48:25 |

**Verdict**: ⛔ 1 blocker, 3 improvement items. **Risk level**: medium.

This PR is a large-scale refactoring across 23 files; its main goals are removing all `TYPE_CHECKING` blocks, introducing
`AppProtocol` in `yate/interfaces.py` as a dependency-inversion layer, and extracting
`yate/editor_view/pane_types.py` as a pure data model to break the circular dependency.

- **New files**: `yate/interfaces.py` (the `AppProtocol` abstraction layer), `yate/editor_view/pane_types.py` (pane tree data structures)
- **Core pattern change**: nearly every file's function signatures changed from `app: "YateApp"` to `app: AppProtocol`
- **Import changes**: about 18 files removed `from typing import TYPE_CHECKING` and their `if TYPE_CHECKING:` blocks
- **Annotation simplification**: PEP 563 was already in place — annotations are lazily evaluated to strings at runtime, so `TYPE_CHECKING` is no longer needed to avoid import cycles
- **Feature enhancement**: `app_features/completion.py` rewritten with more thorough completion staleness detection

#### 🚫 Blocker: the `accept()` cross-row condition wrongly rejects multi-row completions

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
        if row != r0 or row != r1:    # ← problem line
            return
```

When `r0 != r1`, `row` cannot equal both `r0` and `r1` simultaneously, so the condition is always true and every cross-row completion is unconditionally rejected.

**Suggested fix** (equivalent to §4.5):

```python
if row < r0 or row > r1:      # or: if not (r0 <= row <= r1):
    return
```

#### ⚠️ Improvement items

1. **Too much `Any` in `AppProtocol` weakens type safety** (maintainability): many fields use `Any` instead of real type annotations.
   Suggest switching to string forward references where they would not trigger runtime import conflicts, e.g.
   `workspace: 'Workspace'`, `keymaps: dict[str, 'Keymap']`, `config: 'YateConfig'`,
   `actions: 'ActionRegistry'`, `commands: 'CommandRegistry'`, `extension_loader: 'ExtensionLoader'`,
   `screen_stack: list['Screen']`, `screen: 'Screen'`, with `object` for return values.
   → This item directly spawned the v3 refinement plan in §4.

2. **`Leaf.states`'s `default_factory` can be simplified** (maintainability):

   ```python
   # current (correct but verbose)
   states: dict[int, ViewState] = field(default_factory=lambda: dict[int, ViewState]())
   # suggested (behavior-equivalent, more Pythonic)
   states: dict[int, ViewState] = field(default_factory=dict)
   ```

3. **`remove_node` mutating in place may cause side effects** (maintainability): the function mutates `node.children` / `node.sizes`
   in place yet returns a new `Node` — inconsistent semantics; other code holding a reference to the same `Split` instance would be
   unexpectedly affected. Suggestion: if returning a new tree, copy `node` first and then modify, or make the
   "mutate in place" semantics explicit in the docstring.

### 5.2 Review v3 (2026-09-18 19:51)

| Review rule | Review content | Verdict | Completed at |
| --- | --- | --- | --- |
| Functionality & logic | Does the code behave as expected? Any logic errors or unhandled edge cases? | ❌ fail | 2026-09-18 19:51:25 |
| Security | Any risks of SQL injection, XSS, command injection, sensitive-information leaks, etc.? | ✅ pass | 2026-09-18 19:51:25 |
| Performance | Any obvious performance bottlenecks (e.g. deeply nested loops, redundant queries, memory leaks)? | ⚠️ needs optimization | 2026-09-18 19:51:25 |
| Maintainability | Is the code clear and readable? Are comments sufficient? Is naming sensible? | ⚠️ needs optimization | 2026-09-18 19:51:25 |

**Verdict**: ⛔ 2 blockers, 2 improvement items. **Risk level**: medium.

Change summary: added `interfaces.py` defining `AppProtocol` for dependency inversion; created `pane_types.py`
as a pure data-model layer decoupling editor from panes; extracted the `CompletionController` logic into its own file;
removed `TYPE_CHECKING` conditional imports from several files and unified on the new interface; tuned the vim-mode completion trigger logic.

#### 🚫 Blockers

1. **Direct dictionary-key access in `_vim_insert_mode` can raise `KeyError`** (functionality / logic): `yate/app_features/completion.py`

   ```python
   # current: crashes when the key is missing (e.g. during abnormal state transitions)
   vim = self._app.keymaps["vim"]

   # suggested: safe access + sensible default
   vim = self._app.keymaps.get("vim")
   if vim is None:
       return True   # safe default
   ```

2. **`reconcile` uses `id()` as the state key, which is unstable** (functionality / logic): `yate/editor_view/panes.py`

   ```python
   # current: the key goes stale when the Document is rebuilt (file reopened)
   state = leaf.states.get(id(leaf.doc))

   # suggested: use a stable identifier
   state = leaf.states.get(leaf.doc.path)
   ```

#### ⚠️ Improvement items

1. **`reconcile` rebuilds the whole widget tree, hurting performance** (performance): `yate/editor_view/panes.py`

   ```python
   for child in list(self.children):
       await child.remove()
   await self.mount(self._build(self.manager.root))
   ```

   Suggest introducing a diffing mechanism that updates only changed nodes and reuses unchanged `EditorView` instances.

2. **`panes.py` re-exports `pane_types` content without deprecation guidance** (maintainability): `__all__` lists
   `Axis`, `Leaf`, `Node`, etc. with no hint. Suggest adding a comment pointing to imports from
   `yate.editor_view.pane_types` and planning removal of these re-exports.

### 5.3 Final disposition (re-checked 2026-09-23): all items closed, but the plan itself was superseded

> Re-check conclusion: a historical review record; all blockers were fixed, and the reviewed artifact was superseded by the later refactoring.
> `yate/interfaces.py` and `AppProtocol` were **deleted wholesale** in the "layered refactoring", and the `app_features/*`
> directory was removed too; the current architecture uses concrete objects and `yate/editor.py` (`Editor`), depending no longer on `AppProtocol`
> or any central interface layer (4 frozen-whitelist `Protocol`s remain, see the 2026-09-28 addendum at the top).

| Source | Issue | Final disposition |
| --- | --- | --- |
| Review v2 blocker | the `accept()` cross-row condition `row != r0 or row != r1` | ✅ Fixed: switched to a row-range check plus column / prefix guards (see `completion-staleness-check-plan.md`) |
| Review v2 improvement 1 | too much `Any` in `AppProtocol` | ⛔ Not applicable: `AppProtocol` deleted |
| Review v2 improvement 2 | `Leaf.states`'s `default_factory` | ✅ Evolved: now `dict[int, ViewState]`, with the key changed from `id(doc)` to the stable `Document.uid` (**2026-09-28 verification correction**: the originally noted `yate/editor_view/pane_types.py` was deleted; the model now lives in `yate/session.py`, see `session.py:260` `Leaf.state_for`) |
| Review v2 improvement 3 | `remove_node` mutating in place | ✅ Design kept: `session.py` (formerly `pane_types.py`) retains the model's "rebuild in place" strategy; see the in-file comments and `split-panes-plan.md` |
| Review v3 blocker 1 | `_vim_insert_mode` directly reading `keymaps["vim"]` can raise `KeyError` | ✅ Fixed: switched to safe access (the former `app_features/completion.py` was deleted; the logic moved to `yate/completion.py`) |
| Review v3 blocker 2 | `reconcile` using `id()` as the state key | ✅ Fixed: switched to `Document.uid` (stable auto-increment id), `Leaf.states: dict[int, ViewState]`, with a comment explaining it avoids key staleness from document rebuilds |
| Review v3 improvement 1 | `reconcile` rebuilding the whole widget tree | ℹ️ Intentional design: `PaneHost` explicitly states "rebuild the whole tree + EditorView is cheap and disposable, all state lives in the external model", see `split-panes-plan.md` |
| Review v3 improvement 2 | `panes.py` re-exports lacking explanation | ✅ Resolved: the pure data model was first extracted to `pane_types.py`, then sunk to `yate/session.py` (L1) by Plan G on 2026-09-23; the deprecated re-exports and `__all__` in `panes.py` were deleted, leaving only `PaneManager` / `PaneHost` |

---

## 6. Verification plan

**6.1 Import verification (run immediately after changes)**

```bash
python -c "from yate.interfaces import AppProtocol; print('interfaces OK')"
python -c "from yate.keymaps.base import ActionContext, Keymap; print('keymaps OK')"
python -c "from yate.services.extensions import ExtensionAPI; print('extensions OK')"
python -c "from yate.editor_view.editor import EditorView; print('editor OK')"
python -c "from yate.app import YateApp; print('YateApp OK')"
```

**6.2 Type checking (pyright strict)**

```bash
python -m pyright yate/  # the project is configured with strict mode
```

Expected: zero new diagnostics (some `AppProtocol` members may need additional refinement, see §4).

**6.3 Run the tests**

```bash
python -m pytest tests/ -v --tb=short
```

**6.4 Startup smoke test**

```bash
python -m yate --help  # CLI works
```

### Success criteria

- ✅ All 19 TYPE_CHECKING blocks removed, or reduced to `editor_view`-internal types (not touching `yate.app`)
- ✅ No runtime `ImportError`
- ✅ Zero new errors under pyright strict mode
- ✅ All existing tests pass
- ✅ The CLI starts normally

---

## 7. Risk analysis

| Risk | Probability | Impact | Mitigation |
| --- | --- | --- | --- |
| A missed `AppProtocol` member makes pyright error | Medium | Low | Protocol is gradual — add members one by one as they are missed; no runtime impact |
| Protocol member types too loose (`Any` used) | Low | Low | Types can be refined in later iterations; the current goal is removing TYPE_CHECKING (→ resolved in §4) |
| pyright cannot resolve the string annotations of the internal `editor_view` cycle | Low | Medium | pyright handles same-package forward references well; a tiny TYPE_CHECKING scope may remain, used only for `editor_view`-internal types |
| After the change, some file is imported before `YateApp` finishes initializing | Very low | High | Incremental changes + import verification at every step; the Protocol does not depend on `YateApp`, so lower-level modules cannot trigger the cycle |
| (added in §4) a TYPE_CHECKING import actually cycles at runtime (a transitive dependency missed) | Medium | High | Run `python -c "from yate.app import YateApp"` after each import batch; pyright does not detect runtime cycles |
| (added in §4) pyright strict reports `reportUnknownVariableType` for the formerly `Any` members | Low | Low | `Any` suppresses that rule; concrete types are equally inferable. If it still errors, add explicit property annotations |
| (added in §4) the TYPE_CHECKING block bloats and becomes hard to maintain | Low | Low | Group by package + section comments (`# editor_view widgets`, `# services`); the current 10 entries are manageable |
| (added in §4) importing `Axis` / `Leaf` from `pane_types.py` collides with same-named names elsewhere | Very low | Low | No same-named `Axis` in the repo; grep once more before finalizing |
| (added in §4) the `completion.py` row-range change affects undocumented multi-row completion scenarios | Very low | Low | Current LSP/prefix completions produce no multi-row ranges; the new form is strictly more correct |

---

## 8. Follow-up evolution directions (§8 of the original v3 plan; none implemented)

1. **Generate a `yate.interfaces` type-alias re-export module**: create `yate/interfaces/__init__.py`,
   exporting `AppProtocol` together with the now-safely-importable concrete types (`Workspace`, `YateConfig`, `Axis`,
   `Leaf`, `ShellResult`), giving downstream a unified import surface.

2. **Automatically check for residual `Any` in `interfaces.py`**: pyright strict's `reportUnknownType` does not flag
   `Any` inside Protocol definitions; a CI script could grep `: Any` and compare against a whitelist (Textual internal types + opaque callbacks).

3. **Provide a `_TextualProtocol` for the Textual integration surface**: the 8 members kept as `Any` are all Textual types
   (`screen`, `run_worker`, `_push_overlay`, `try_window_prefix(event)`, etc.); a small Protocol could describe the subset of the Textual API that YateApp depends on — clearly beneficial when Textual breaks compatibility frequently.

4. **Split `Keymap` / `ActionRegistry` / `CommandRegistry` into leaf-level stub modules**: these classes cycle precisely because
   they themselves import `AppProtocol`; splitting a minimal stub out of each (implementations staying elsewhere) would let
   `interfaces.py` import them directly with no TYPE_CHECKING. A bigger change, but a cleaner long-term architecture.

5. **Relax `reportMissingTypeStubs=false` only for Textual-related imports**: re-examine those 8 `Any`s once Textual's type stubs mature.

> All of the above assume "continuing with the Protocol". **The actual evolution path was a different one**: the whole
> `interfaces.py` / `app_features/*` were deleted, replaced by concrete objects + logic moving up into `Editor` — see
> [app-layering-refactoring-plans/overview.md](app-layering-refactoring-plans/overview.md).
