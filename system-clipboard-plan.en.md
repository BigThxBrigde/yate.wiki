# system-clipboard-plan (System Clipboard Integration, Gitee issue IKJHBO)

> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documentation self-description is consistent with code artifacts.

  (Repository-root-relative paths; all commands run at the worktree root)

- Rules basis: `plan-before-execute.md` (plan-first), `architecture-boundaries.md`
  (R1-R13), `python-coding-style.md` (pyright strict, zero diagnostics),
  `doc-conventions.md` (paired bilingual updates, relative-path references)

- User-approved design decisions (this document must not propose alternatives):

  1. pyperclip added as a **hard dependency** to pyproject.toml;

  2. vsc keybindings (ctrl-x/c/v) fully sync with the system clipboard: copy/cut
     write to the system clipboard; paste reads the system clipboard first,
     falling back to the internal register on failure or when empty;

  3. vim keybindings: the unnamed register **aliases** the system clipboard
     (equivalent to vim `clipboard=unnamed`); named registers `"a`-`"z` are
     explicitly specified via the `"` prefix and are purely internal storage
     (neither read nor write touches the system clipboard); scope minimized:
     only a-z, no A-Z append, no numbered registers, no `"+`/`"*`, no
     black-hole register.

---

## I. Investigation Findings List (all reviewed in the worktree)

### 1.1 Internal Registers (yate/editor_core/buffer.py)

| Fact | Location |
|---|---|
| unnamed register field `self.register: str = ""` | `yate/editor_core/buffer.py:126` |
| `yank_lines(self) -> str`: writes `self.register` internally and returns the text | `yate/editor_core/buffer.py:575-584` |
| `yank_selection(self) -> str`: same as above | `yate/editor_core/buffer.py:586-593` |
| `delete_lines(self) -> str`: same as above | `yate/editor_core/buffer.py:595-613` |
| `delete_selection(self) -> str \| None`: **only returns text, does not write to register** | `yate/editor_core/buffer.py:402-412` |
| `paste(self, below: bool = True) -> None`: reads `self.register`, no-op if empty; pastes linewise if ending with `\n` | `yate/editor_core/buffer.py:671-685` |

### 1.2 Action Layer and vsc Keybindings

| Fact | Location |
|---|---|
| `cut`: with a selection, `buf.register = buf.selected_text() or ""` then `delete_selection()`; otherwise `delete_lines()` | `yate/actions.py:101-108` |
| `copy`: `yank_selection()` / `yank_lines()` | `yate/actions.py:110-116` |
| `paste` is the lambda `lambda ctx: ctx.buffer.paste()` | `yate/actions.py:120` |
| vsc keybindings `ctrl-x/c/v` bind `cut`/`copy`/`paste` | `yate/keymaps/vsc.py:82-84` |
| `ActionContext` / `KeyUi` definitions (keymaps/base.py, L0) | `yate/keymaps/base.py:180-209` |

### 1.3 vim Keybindings (yate/keymaps/vim.py)

| Fact | Location |
|---|---|
| pending state fields: `op` / `prefix` / `obj_scope` / `op_count` / `count_str` / `last_find` | `yate/keymaps/vim.py:84-90` |
| `_clear_pending` / `_clear_operator` (the two entry points for clearing pending) | `yate/keymaps/vim.py:199-209` |
| VISUAL y/d/x: linewise y at 272, linewise d at 279, charwise y at 283, charwise d/x writes register itself at 290-292 after `delete_selection()` | `yate/keymaps/vim.py:269-295` |
| `x` shares the `("y", "d", "x")` branch at 269 with `d` (visual x also writes unnamed) | `yate/keymaps/vim.py:269` |
| p/P: `for _ in range(self._take_count()): buf.paste(...)` | `yate/keymaps/vim.py:412-419` |
| `_linewise_op` (dd/yy/cc): 548 delete_lines, 551 yank_lines; **cc at 557 goes through `delete_selection()` but the return value is discarded and register is not written** | `yate/keymaps/vim.py:536-558` |
| `_resolve_gg` (linewise operations like `d5gg`): 579 yank_lines, 584 delete_lines; **the c branch at 587 also discards the return value and does not write to register** | `yate/keymaps/vim.py:560-588` |
| `_finish_operator` (d/y/c + motion): 812 yank_selection; writes register after `delete_selection()` at 818-821 (c enters insert at 821-822) | `yate/keymaps/vim.py:754-824` |
| In NORMAL mode, `"` is currently silently swallowed by "swallow unmapped normal keys" (no behavior; new handling introduces zero regression) | `yate/keymaps/vim.py:500-505` |
| `_handle_normal` dispatch order: esc → ctrl-g → digit → prefix resolve → operator pending → arm prefix → arm operator → motion → … | `yate/keymaps/vim.py:338-505` |

### 1.4 Service-Layer Style / Architecture Guards / Packaging / Types

| Fact | Location |
|---|---|
| L0 service module style reference: module docstring, `from __future__ import annotations`, `log = tracing.get_logger(__name__)`, stdlib/subprocess both usable | `yate/services/fonts.py:1-46` |
| Architecture guard `UI_FREE_PACKAGES = ("keymaps", "services", "keyproto", "editor_sprites")` — only forbids `editor_view` and `textual.app`; the lateral L0 keymaps → services dependency violates no R clause | `tests/test_architecture.py:97-98` |
| pyproject dependencies currently only `textual>=8.0` | `pyproject.toml:12-14` |
| `[tool.pyright]`: strict, `include = ["yate", "tools", "tests"]`, `venv = ".venv"`; no stubPath set (pyright's default stubPath is the repo root `typings/`) | `pyproject.toml:55-62` |
| PyInstaller `hiddenimports = collect_submodules("yate")`; verified that all backend functions of pyperclip 1.11.0 (copy_windows/copy_xclip/…) are defined within `pyperclip/__init__.py` itself, so `import pyperclip` is statically visible and Analysis can collect it automatically | `pack/yate.spec:61-63` |
| pyperclip 1.11.0 verified (worktree venv): `copy(text)` / `paste() -> str` signatures, `PyperclipException(RuntimeError)`, Windows backend is `copy_windows`/`paste_windows` inside `init_windows_clipboard` | pyperclip 1.11.0 in venv |
| pyperclip **has no py.typed and no type annotations** → pyright strict reports missing-stubs on direct import; python-coding-style forbids `# type: ignore` → the solution is a minimal local stub `typings/pyperclip/__init__.pyi` (`typings/` directory does not currently exist and must be created) | — |
| The packaging spec is git-ignored by default but is force-added and tracked | `pack/yate.spec:20-21` |

### 1.5 Bilingual Manual (must be updated in sync; doc-conventions §III hard constraint)

| Fact | Location |
|---|---|
| Overview Note "does not exchange data with the system clipboard" | `yate/resources/manual.en.md:252-253`;`yate/resources/manual.zh.md:238-239` |
| vsc History/Clipboard table (three rows describing the internal register) + Clipboard note | `yate/resources/manual.en.md:315-326`;`yate/resources/manual.zh.md:300-311` |
| vim 5.2 Editing table (`dd`/`yy`/`p`/`P` rows, needs a `"{a-z}` row added) | `yate/resources/manual.en.md:428-442`;`yate/resources/manual.zh.md:410-425` |
| vim quick-reference table only lists by key name, semantics unchanged, **no change** | `yate/resources/manual.en.md:1397-1405`;`yate/resources/manual.zh.md:1259-1272` |
| CHANGELOG is generated by `python -m tools.changelog` ("do not edit by hand"), **not manually changed in this task** | `CHANGELOG.md:1-4` |

### 1.6 Current Test State

- `tests/test_vim_keymap.py:36-74`: headless style — real `EditorSession` +
  real built-in action table + recording-style `KeyUi`, driven via
  `VimKeymap.handle_key(ctx, key)`.

- `tests/test_action_table.py:1-70`: recording stub editor + real
  `EditorSession` + `ActionRegistry.execute(name, ctx)` driving the
  action-table closures.

- `tests/test_clipboard.py`: newly created (see §VI).

---

## II. Goals and Non-Goals

### Goals

1. Connect yate to the system clipboard: vsc keybindings ctrl-x/c/v fully
   synced; vim keybindings' unnamed register aliases the system clipboard
   (`clipboard=unnamed` semantics).

2. vim named registers `"a`-`"z`: explicitly specified via the `"` prefix,
   purely internal storage, reads/writes do not touch the system clipboard.

3. Safe degradation: when the system clipboard is unavailable (Linux without
   xclip/xsel/wl-clipboard backend, Windows clipboard occupied, etc., raising
   `PyperclipException`), the service layer returns a failure value and logs at
   debug level, and editor behavior falls back to the current purely-internal-
   register state — **never raise an exception into the keystroke path**.

4. pyperclip 1.11.0 added as a hard dependency; pyright strict with zero
   diagnostics (local stub resolves the lack of types).

5. Bilingual manual updated in sync (remove the "does not exchange data with
   the system clipboard" statement and document the new semantics).

### Non-Goals

- No A-Z append registers, numbered registers, `"+`/`"*` selection/clipboard
  registers, or black-hole register `_`.

- Do not change Textual's bracketed-paste event handling (terminal pane
  already self-handles it, `yate/editor_view/terminal.py:257`; the editor
  view's paste event routing is out of scope for this task).

- Introduce no clipboard awareness into L2/L3 (sync points only land in L0
  keymaps and L3 actions).

- Do not manually modify CHANGELOG (tool-generated).

- Do not change `pack/yate.spec` (no change expected; only a single
  verification note is retained, see Step 1.4).

- No support for vim's `:registers` ex command (out of scope).

---

## III. Alternative Options and Rejection Rationale

| Option | Description | Rejection Rationale |
|---|---|---|
| A. win32yank external exe | Commonly used in the vim community: invokes the win32yank.exe subprocess on Windows to read/write | Requires bundling the binary or asking users to supply it themselves, violating the issue's "prefer Python libraries" requirement; complicates packaging (PyInstaller datas) and cross-platform distribution; pyperclip reads the Win32 API directly via ctypes on Windows with zero external dependencies |
| B. Self-implemented ctypes + CLI backend | Hand-write pyperclip-like Windows ctypes / macOS pbcopy / Linux xclip\|xsel\|wl-copy branches | Completely reinvents the wheel vs. pyperclip; backend differences across five platforms (encoding, line endings, error semantics) would all need self-testing and maintenance; the issue explicitly states "prefer Python libraries" |
| C. pyperclip as optional dependency (extras / degrade when missing) | Put `pyperclip` in `[project.optional-dependencies]`, silently degrade on import failure | The user has approved a hard dependency; an optional dependency would make "the same build behave differently across environments", and whether the PyInstaller frozen build carries pyperclip becomes unpredictable; the degradation path is already retained at the **runtime exception** layer (missing backend), so no further degradation at the dependency layer is needed |
| D. Only use Textual `App.copy_to_clipboard` (OSC 52) | Zero new dependency | Verified that `App.copy_to_clipboard` writes but does not read (site-packages/textual/app.py:1770-1786), and OSC 52 requires terminal support and is often disabled; `App.clipboard` is app-internal only (1015). **Cannot satisfy the core requirement of reading the system clipboard on paste** |
| E. Embed clipboard sync in the buffer layer (editor_core) | Call pyperclip directly inside `yank_lines`/`delete_lines` | Introduces external side effects (system calls) into the editing kernel (a pure L0 algorithm layer), forcing kernel tests to handle clipboard mocks; vsc action-layer and vim keymap-layer sync semantics differ (vsc has no named registers), so forcing it all into the kernel would require extra switches. **Rejected**: sync points belong to the keymap layer (vim) and the action layer (vsc); the kernel stays pure |

---

## IV. Overall Design

### 4.1 Layered Placement

| Layer | Module | Responsibility |
|---|---|---|
| L0 service (new) | `yate/services/clipboard.py` | The only place that touches pyperclip: `copy_text` / `paste_text` + degradation |
| L0 type stub (new) | `typings/pyperclip/__init__.pyi` | Minimal signature required for pyright strict (type-checking only, not involved in runtime/packaging) |
| L0 kernel | `yate/editor_core/buffer.py` | Named-register storage model (`named_registers`) + `named`-parameterized read/write; **does not import any clipboard service** |
| L0 keymap | `yate/keymaps/vim.py` | `"` prefix state machine; unnamed write points mirror to the system clipboard; p/P entry reads the system clipboard first |
| L3 action | `yate/actions.py` | vsc's cut/copy/paste sync with the system clipboard |
| Docs | `yate/resources/manual.en.md` / `manual.zh.md` | Paired bilingual updates |
| Dependency | `pyproject.toml` | `pyperclip>=1.8.2` added to dependencies |

New dependency edges: `yate.keymaps.vim → yate.services.clipboard` (L0
lateral, keymaps→services, violates no R4 — `tests/test_architecture.py:97`'s
`UI_FREE_PACKAGES` only forbids editor_view and textual.app);
`yate.actions → yate.services.clipboard` (L3→L0, downward dependency is
legal).

### 4.2 Data Flow (vsc Keybindings)

```mermaid

sequenceDiagram

    participant U as 用户

    participant K as vsc 键位 (keymaps/vsc.py)

    participant A as 动作表 (actions.py)

    participant B as TextBuffer (editor_core/buffer.py)

    participant C as services/clipboard.py

    participant S as 系统剪贴板 (pyperclip)



    U->>K: Ctrl+C

    K->>A: execute_action("copy")

    A->>B: yank_selection() / yank_lines()

    B-->>A: text（已写入 buf.register）

    A->>C: copy_text(text)

    alt 后端可用

        C->>S: pyperclip.copy(text)

        C-->>A: True

    else PyperclipException（无后端/占用）

        C-->>C: log.debug + 返回 False

        Note over A: 行为退回现状（仅内部寄存器）

    end



    U->>K: Ctrl+V

    K->>A: execute_action("paste")

    A->>C: paste_text()

    alt 返回非空文本

        C-->>A: text

        A->>B: buf.register = text

    else None（失败）或 ""（空）

        C-->>A: None / ""

        Note over A: 回落 buf.register（现状语义）

    end

    A->>B: buf.paste()

```

### 4.3 Data Flow (vim Keybindings)

```mermaid

sequenceDiagram

    participant U as 用户

    participant V as VimKeymap (keymaps/vim.py)

    participant B as TextBuffer (editor_core/buffer.py)

    participant C as services/clipboard.py



    Note over U,V: 不带前缀的 yank/delete（yy / dd / yw / dw / cc / V d …）

    U->>V: y/d/c 操作

    V->>B: yank_*/delete_*（写 buf.register，named=None）

    B-->>V: text

    V->>C: copy_text(text)（_mirror，仅 unnamed 时）

    alt 后端不可用

        C-->>C: log.debug，返回 False（按键路径无感）

    end



    Note over U,V: 命名寄存器（"ayy / "ap）

    U->>V: `"a`

    V->>V: pending_register = "a"

    U->>V: yy

    V->>B: yank_lines(named="a") → named_registers["a"]

    Note over V,C: 不调 copy_text，不碰系统剪贴板

    U->>V: "ap

    V->>B: paste(named="a") 读内部 named_registers



    Note over U,V: 粘贴（p / P，含 count）

    U->>V: 3p

    V->>C: paste_text()（命令入口**只读一次**）

    alt 非空

        C-->>V: text → buf.register = text

    else None/""

        Note over V: 回落 unnamed 内部寄存器

    end

    V->>B: buf.paste() × count

```

### 4.4 Core Signatures (design finalized; add docstrings per python-coding-style when implementing)

```python

# yate/services/clipboard.py（新建，L0）

def copy_text(text: str) -> bool:

    """Write *text* to the system clipboard; False when unavailable."""





# yate/editor_core/buffer.py（改造）

# __init__ 新增（:126 之后）：

self.named_registers: dict[str, str] = {}

# yank_lines / yank_selection / delete_lines 增加 keyword-only 参数：

def yank_lines(self, *, named: str | None = None) -> str: ...

# named is None → 现行为（写 self.register）；否则写 self.named_registers[named]

def paste(self, below: bool = True, *, named: str | None = None) -> None: ...

# named is None → 读 self.register；否则读 self.named_registers.get(named, "")



# yate/keymaps/vim.py（新增状态与 helper）

self.pending_register: str | None = None  # ""=等字母；"a".."z"=已命名待消费

self.op_register: str | None = None       # 操作符的目标命名寄存器

def _take_named_register(self) -> str | None: ...   # 消费 pending_register

def _mirror(self, text: str, named: str | None) -> None: ...

#   named is None and text 非空 → clipboard.copy_text(text)

def _store_deleted(self, buf: TextBuffer, text: str | None, named: str | None) -> None: ...

#   delete_selection 结果的写入+同步（None 直接返回；named 走 named_registers）

def _prime_paste(self, buf: TextBuffer, named: str | None) -> None: ...

#   named 非 None 直接返回；否则 paste_text() 非空时写 buf.register

```

Sync-trigger rule (one-line semantics): **any yank/delete that writes to the
unnamed register (both vsc and vim) mirrors to the system clipboard; any
explicitly named register (`"a`-`"z`) is purely internal**. The read-direction
priority and fallback of p/P are handled by `_prime_paste` / actions.paste.

---

## V. Step-by-Step Implementation Plan

Wave summary table (files within a wave do not overlap; waves run serially,
and the next wave proceeds only after the previous wave's acceptance commands
are all green):

| Wave | Content | Changed Files |
|---|---|---|
| wave-1 | Dependencies + type stub + service module + service-layer tests | `pyproject.toml`, `typings/pyperclip/__init__.pyi` (new), `yate/services/clipboard.py` (new), `tests/test_clipboard.py` (new) |
| wave-2 | Register-model parameterization + vim `"` prefix + unnamed mirror | `yate/editor_core/buffer.py`, `yate/keymaps/vim.py`, `tests/test_vim_keymap.py` (appended) |
| wave-3 | Action-layer sync + bilingual manual + full gating | `yate/actions.py`, `yate/resources/manual.en.md`, `yate/resources/manual.zh.md`, `tests/test_clipboard.py` (action cases appended) |

---

### Step 1 (wave-1): pyperclip Hard Dependency + Type Stub + Service Module

**Input**: §1.4 investigation facts (pyperclip API verified, pyright stubPath
default value, L0 service style reference `yate/services/fonts.py`).

**List of changed files and specific modifications**:

1. `pyproject.toml`

   - Append `"pyperclip>=1.8.2"` to `dependencies` at `:12-14` (1.8.2+ already
     includes `copy`/`paste`/`PyperclipException` and all modern backends; the
     worktree venv already has 1.11.0 installed, satisfying this).

2. `typings/pyperclip/__init__.pyi` (new)

   - Minimal stub, covering exactly the surface used by the service layer:
     `def copy(text: str) -> None: ...`, `def paste() -> str: ...`,
     `class PyperclipException(RuntimeError): ...`.

   - Do not write `def __getattr__`, do not introduce `Any` (keep pyright
     strict clean).

3. `yate/services/clipboard.py` (new, L0)

   - Module docstring (responsibility: a degrading wrapper around pyperclip;
     references issue IKJHBO); `from __future__ import annotations`;
     `import pyperclip` (static import at top, visible to PyInstaller);
     `log = tracing.get_logger(__name__)` (R12).

   - `copy_text(text: str) -> bool`: `try: pyperclip.copy(text); return True`
     `except PyperclipException as exc: log.debug("clipboard copy unavailable: %s", exc)`
     `; return False`. Use lazy `%` placeholders for logging (§4.6 / R12 guard
     case 14).

   - `paste_text() -> str | None`: `try: return pyperclip.paste()`; same except
     returning `None`. `""` (empty clipboard) is returned as-is, and the caller
     falls back to it the same way as None.

   - Define no classes, make no Textual/UI references; catch only
     `PyperclipException` (precise catch, avoiding a broad
     `except Exception` + noqa, consistent with §4.5).

4. `tests/test_clipboard.py` (new; wave-1 first lands service-layer cases,
   wave-3 appends action cases)

   - Test cases see §VI group A.

**Output**: the service module works independently with degradation; pyright
reports zero diagnostics for pyperclip.

**Acceptance commands** (run at the worktree root):

```powershell

python -m pytest tests/test_clipboard.py -q

python -m pyright yate/services/clipboard.py typings/

python -c "import pyperclip; pyperclip.copy('probe'); assert pyperclip.paste() == 'probe'; print('os clipboard ok')"

```

Pass criterion: pytest exit code 0; pyright `0 errors, 0 warnings, 0
informations`; the third smoke test prints `os clipboard ok` in a real Windows
session (if run in CI/non-interactive session, this item only requires exit
code 0).

**Manual verification (optional)**: In PowerShell run
`python -c "import pyperclip; pyperclip.copy('yate-probe')"`, then in Notepad
Ctrl+V should show `yate-probe`.

---

### Step 2 (wave-2): Register-Model Parameterization + vim `"` Prefix + unnamed Mirror

**Input**: the `yate/services/clipboard.py` from Step 1; §1.1/§1.3 line-number
list.

**List of changed files and specific modifications**:

1. `yate/editor_core/buffer.py` (kernel, keep pure logic, do not import
   services)

   - After `:126` add `self.named_registers: dict[str, str] = {}` (with a `#:`
     comment explaining "explicit `"` named register, purely internal storage,
     not mirrored to the system clipboard").

   - `yank_lines` (:575), `yank_selection` (:586), `delete_lines` (:595)
     signatures append keyword-only `named: str | None = None`; the internal
     write points (:583/:592/:605) change to
     `named is None → self.register = text`, otherwise
     `self.named_registers[named] = text`. Return value unchanged.

   - `paste` (:671) signature changes to
     `def paste(self, below: bool = True, *, named: str | None = None) -> None`;
     the `text = self.register` at `:673` changes to
     `text = self.named_registers.get(named, "") if named is not None else self.register`.
     The remaining paste logic is unchanged (empty-text no-op semantics
     naturally cover "named register does not exist").

2. `yate/keymaps/vim.py`

   - **State fields** (`:84-90` block): add
     `self.pending_register: str | None = None` and
     `self.op_register: str | None = None` (with comments: `""` sentinel
     semantics see 4.4).

   - **Clearing paths**: `_clear_operator` (:205-209) append
     `self.op_register = None`; `_clear_pending` (:199-203) append
     `self.pending_register = None` (it already calls `_clear_operator`).

   - **`"` prefix handling**:

     - `_handle_normal` (from `:338`) inserts two branches **before** the digit
       branch (:351-357): ① `if self.pending_register == "":` if the following
       key is `a`-`z` then `self.pending_register = key`, otherwise reset to
       `None`, both `return True` (swallow key: invalid follower silently
       dropped, consistent with :504 unmapped swallow); ②
       `if key == '"':` set `self.pending_register = ""` and `return True`.

     - `_handle_visual` (from `:236`) inserts the same two branches before the
       `("y", "d", "x")` branch (to support visual `"ay`).

   - **Helpers** (add four private methods, signatures see 4.4):
     `_take_named_register` / `_mirror` / `_store_deleted` / `_prime_paste`;
     add at the top of the module
     `from yate.services.clipboard import paste_text` (or
     `from yate.services import clipboard`; pick one consistently and apply it
     throughout).

   - **Landing-point changes** (behavior = sync unnamed to system clipboard;
     `x` follows the same path as `d`):

     - VISUAL (:269-295): at the branch entry
       `reg = self._take_named_register()`; :272 →
       `self._mirror(buf.yank_lines(named=reg), reg)`; :279 →
       `self._mirror(buf.delete_lines(named=reg), reg)`; :283 →
       `self._mirror(buf.yank_selection(named=reg), reg)`; :290-292 →
       `self._store_deleted(buf, buf.delete_selection(), reg)`.

     - p/P (:412-419): at each branch entry
       `reg = self._take_named_register()`; `self._prime_paste(buf, reg)`;
       the loop body changes to `buf.paste(below=True/False, named=reg)`. The
       system clipboard is read once at the command entry (`_prime_paste`), the
       count loop only reads the internal register.

     - arm operator (:393-397): append
       `self.op_register = self._take_named_register()`.

     - `_linewise_op` (:536-558): take `reg = self.op_register` before
       `self._clear_operator()` (:541); :548 →
       `self._mirror(buf.delete_lines(named=reg), reg)`; :551 →
       `self._mirror(buf.yank_lines(named=reg), reg)`; :557 →
       `self._store_deleted(buf, buf.delete_selection(), reg)`
       (**behavior fix**: cc now writes to the register and syncs the
       clipboard, consistent with `cw`, see §IX.3).

     - `_resolve_gg` (:560-588): same-pattern changes within branches at
       :579/:584/:587 (:587's c branch also gets the write added,
       **behavior fix**, see §IX.3). `op` is taken from `self.op_register`
       (used after `self._clear_operator()` (:569), so it must be taken first).

     - `_finish_operator` (:754-824): on entry take `reg = self.op_register`;
       :812 → `self._mirror(buf.yank_selection(named=reg), reg)`;
       :818-821 → `self._store_deleted(buf, buf.delete_selection(), reg)`.

   - **Help form** (`build_bindings`'s `KeyBinding` list, EDT category): add a
     `KeyBinding('"{a-z}', "named register", "Yank/delete/paste via register a-z", EDT)`
     style entry (visible in F1 help).

3. `tests/test_vim_keymap.py` (append; cases see §VI group B; monkeypatch
   injects `yate.services.clipboard`'s `copy_text`/`paste_text` — if vim.py
   imports via `from ... import paste_text` then the patch target is
   `yate.keymaps.vim.paste_text`; make it consistent at implementation time and
   match it in the tests).

**Output**: all vim keymap unnamed write points mirror to the system
clipboard; `"` prefix named registers are purely internal; p/P reads the
system clipboard once; cc/c-gg now also write to the register.

**Acceptance commands**:

```powershell

python -m pytest tests/test_vim_keymap.py -q

python -m pytest tests/test_editor_core.py -q

python -m pyright yate/editor_core/buffer.py yate/keymaps/vim.py

```

Pass criterion: both pytest runs exit code 0 (existing vim/buffer cases have
no regression + §VI group B new cases all green); pyright zero diagnostics.

---

### Step 3 (wave-3): Action-Layer Sync + Bilingual Manual + Full Gating

**Input**: the service module from Step 1; §1.5 manual line-number list.

**List of changed files and specific modifications**:

1. `yate/actions.py`

   - In the top import area (:12-21) append
     `from yate.services import clipboard` (L3→L0 downward dependency).

   - `copy` (:110-116): both branches changed to capture the return value
     `text = buf.yank_selection() / buf.yank_lines()`, then
     `clipboard.copy_text(text)` at the end (return value ignored — degradation
     already logged; ignoring the bool return is legal under pyright strict).

   - `cut` (:101-108): the with-selection branch, after
     `buf.register = buf.selected_text() or ""`, adds
     `clipboard.copy_text(buf.register)`; the without-selection branch adds
     `text = buf.delete_lines()` then `clipboard.copy_text(text)`.

   - `paste` (:120): expand the lambda into a named function
     `def paste(ctx: ActionContext) -> None:`:
     `text = clipboard.paste_text()`, `if text: buf.register = text`, then
     `buf.paste()`; the registration line changes to
     `reg("paste", paste, "Paste")`.

2. `yate/resources/manual.en.md` and `yate/resources/manual.zh.md`
   (**paired bilingual**)

   - `en:252-253` / `zh:238-239`: rewrite the Note to — clipboard operations
     sync with the system clipboard by default; fall back to the internal
     register when the system clipboard is unavailable (point to 5.1/5.2).

   - `en:315-326` / `zh:300-311`: rewrite the three table rows to "cut/copy to
     the system clipboard (mirroring the internal register)" / "paste from the
     system clipboard (fall back to the internal register when unavailable or
     empty)"; rewrite the Clipboard note to the new semantics.

   - `en:428-442` / `zh:410-425`: in the Editing table add a `"{a-z}` row
     (named register, purely internal, does not touch the system clipboard);
     add "syncs with system clipboard" semantics to the `dd`/`yy`/`p`/`P` rows.

   - Quick-reference table (`en:1397-1405` / `zh:1259-1272`) unchanged.

3. `tests/test_clipboard.py` append action-sync cases (§VI group C; driven in
   the style of `tests/test_action_table.py`'s stub editor +
   `ActionRegistry.execute`).

**Output**: vsc actions fully synced; manual bilingual and consistent; full
gating green.

**Acceptance commands** (full gating, final gate):

```powershell

python -m pytest tests/ -q

python -m pyright yate/ tests/ tools/

python -m pytest tests/test_architecture.py -q

python -m pytest tests/test_clipboard.py tests/test_vim_keymap.py tests/test_action_table.py -q

```

Pass criterion: `tests/` all green, exit code 0 (including the 22
architecture-guard cases); pyright zero diagnostics across the whole repo.

**Manual verification (end-to-end, real Windows terminal, the parts that
cannot be automated)**:

1. Run `python -m yate`, vsc keybindings: select text Ctrl+C → in Notepad
   Ctrl+V shows that text; copy text in another app → in yate Ctrl+V pastes
   that text.

2. Switch to vim keybindings (Ctrl+/): `yy` → Notepad can paste that line;
   `"ayy` → Notepad pastes the **previously** system-clipboard content (`"a`
   did not leak); `"ap` pastes register a's content.

3. count check: `3p` pastes 3 copies at once (system clipboard read only
   once).

4. The `F1` help overlay shows the named register entry; `F8` manual 5.1/5.2
   new copy is bilingual and consistent.

**Packaging verification note (non-blocking, zero change expected)**:
`pack/yate.spec`'s `hiddenimports = collect_submodules("yate")`
(`pack/yate.spec:63`) does not include pyperclip, but the static
`import pyperclip` at the top of `yate/services/clipboard.py` will be
collected automatically by PyInstaller Analysis (verified that all backend
functions live within `pyperclip/__init__.py` itself, with no lazily-loaded
submodules). If `pyinstaller pack/yate.spec` is later run, a smoke test of
`yate.exe`'s Ctrl+C/Ctrl+V confirms it; only if the frozen build is found to
be missing pyperclip should `"pyperclip"` be appended to the spec's
`hiddenimports` (backfill the deviation record).

---

## VI. New Test Inventory (all three elements present)

Driving conventions: service-layer cases monkeypatch `pyperclip.copy`/
`pyperclip.paste` (no touching of the real system clipboard); vim/action cases
monkeypatch the service module (`yate.services.clipboard` or the keymap
module's import name, made consistent at implementation time) with a recording
double, to avoid cross-test pollution of the system clipboard.

### Group A: Service-Layer Degradation (`tests/test_clipboard.py`, wave-1)

| Case Name | Preconditions and Fixture | Action (arrange/act) | Assertion Expectation |
|---|---|---|---|
| `test_copy_text_returns_true_and_forwards_on_success` | monkeypatch `pyperclip.copy` to record the call and no-op | `clipboard.copy_text("abc")` | returns `True`; the record receives `"abc"` |
| `test_copy_text_returns_false_when_backend_raises` | monkeypatch `pyperclip.copy` to raise `PyperclipException("no backend")` | `clipboard.copy_text("abc")` | returns `False` (does not propagate upward) |
| `test_paste_text_returns_clipboard_content` | monkeypatch `pyperclip.paste` to return `"xyz"` | `clipboard.paste_text()` | returns `"xyz"` |
| `test_paste_text_returns_none_when_backend_raises` | monkeypatch `pyperclip.paste` to raise `PyperclipException` | `clipboard.paste_text()` | returns `None` (does not propagate upward) |
| `test_paste_text_keeps_empty_string_distinct_from_unavailable` | monkeypatch `pyperclip.paste` to return `""` | `clipboard.paste_text()` | returns `""` (not `None` — empty and unavailable are distinguishable; fallback semantics unified at the caller) |

### Group B: vim Registers and Sync Semantics (`tests/test_vim_keymap.py`, wave-2)

Common setup: reuse the file's existing `_Editor` fixture style (real
`EditorSession` + recording `KeyUi` + `VimKeymap.handle_key`); the
`_fake_clip` fixture provides `copies: list[str]` / `pastes: list[int]` and
monkeypatches the service entry (`copy_text` records and returns `True`;
`paste_text` records call count and returns a configurable value).

| Case Name | Preconditions and Fixture | Action (arrange/act) | Assertion Expectation |
|---|---|---|---|
| `test_linewise_yy_mirrors_unnamed_to_clipboard` | buffer with two lines of text; `_fake_clip` | key-by-key `y` `y` | `buf.register` is the first line including `\n`; `copies == [first line + "\n"]` |
| `test_delete_dd_mirrors_unnamed_to_clipboard` | same as above | key-by-key `d` `d` | `copies == [deleted line + "\n"]`; the line is deleted |
| `test_charwise_yank_mirrors_to_clipboard` | text `hello`; `_fake_clip` | `y` `w` (or `v`…`y`) | `copies == ["hello"]` (by the span defined by the motion) |
| `test_paste_prefers_clipboard_and_reads_once_for_count` | `_fake_clip.paste_text` returns `"SYS"` and is counted; `OLD` preset inside the register | key-by-key `3` `p` | buffer shows `SYSSYSSYS`; `pastes` call count is exactly `1` |
| `test_paste_falls_back_to_unnamed_when_clipboard_unavailable` | `_fake_clip.paste_text` is already intercepted by the layer (returns `None`); first `yy` presets unnamed | key-by-key `p` | pastes the unnamed content; no exception in buffer |
| `test_paste_falls_back_when_clipboard_empty` | `paste_text` returns `""`; first `yy` | key-by-key `p` | pastes the unnamed content |
| `test_named_register_yy_stores_internally_without_clipboard` | `_fake_clip`; text `alpha` | key-by-key `"` `a` `y` `y` | `buf.named_registers["a"] == "alpha\n"`; `copies == []`; `buf.register` stays empty (unnamed not written) |
| `test_named_register_paste_reads_internal_only` | first `"ayy` presets; `_fake_clip` | key-by-key `"` `a` `p` | pastes `alpha`; `pastes` count is `0` |
| `test_bare_quote_with_invalid_follower_is_swallowed` | `_fake_clip` | key-by-key `"` `5` | no exception; `pending_register is None`; `5` did not enter buffer/count |
| `test_quote_then_motion_keeps_register_for_next_operator` | text `one two`; `_fake_clip` | key-by-key `"` `a` `w` `y` `w` | `"a` is first passed through by the motion (`w` moves normally), `named_registers["a"] == "two"`; `copies == []` |
| `test_visual_quote_ay_yanks_to_named_register` | multi-line text; `_fake_clip` | `v` `"` `a` `y` | `named_registers["a"]` is the selection text; `copies == []` |
| `test_linewise_cc_writes_register_and_mirrors` | two lines of text; `_fake_clip` | key-by-key `c` `c`, enter insert, then write new text | the original line content goes into `buf.register` and `copies == [original line + "\n"]` (behavior-fix regression anchor) |
| `test_operator_register_prefix_yiw_paths` (optional to merge) | `_fake_clip` | `"` `a` `d` `w` | `named_registers["a"]` is the deleted text; `copies == []` |

### Group C: vsc Action Sync (`tests/test_clipboard.py`, wave-3)

Common setup: in the style of `tests/test_action_table.py`'s stub editor +
`ActionRegistry` + real `EditorSession`; the service entry is monkeypatched
with a recording double.

| Case Name | Preconditions and Fixture | Action (arrange/act) | Assertion Expectation |
|---|---|---|---|
| `test_copy_action_mirrors_register_to_clipboard` | selection text `hello`; double records | `registry.execute("copy", ctx)` | `buf.register == "hello"`; the double receives `"hello"` |
| `test_copy_action_without_selection_yanks_line_and_mirrors` | single line `line1`, no selection | same as above | the double receives `"line1"` |
| `test_cut_action_mirrors_deleted_text_to_clipboard` | selection text; double records | `execute("cut", ctx)` | text is deleted; the double receives the deleted text |
| `test_cut_action_without_selection_cuts_line_and_mirrors` | single line | same as above | line deleted; the double receives that line + `\n` |
| `test_paste_action_prefers_system_clipboard` | `paste_text` returns `"SYS"`; `OLD` preset in unnamed | `execute("paste", ctx)` | buffer pastes `SYS` |
| `test_paste_action_falls_back_to_register_on_failure` | `paste_text` returns `None`; `OLD` preset in unnamed | same as above | pastes `OLD` |
| `test_paste_action_falls_back_when_clipboard_empty` | `paste_text` returns `""` | same as above | pastes `OLD` |

### Group D: Architecture-Guard Regression (no new cases added; the existing 22 cases naturally cover)

The new dependency edges `keymaps → services.clipboard` and
`actions → services.clipboard` are not in any forbidden list (R4 only forbids
`editor_view`; `test_architecture.py:97`'s `UI_FREE_PACKAGES` assertion
surface naturally regresses). **If a guard case is found to alarm on the new
edges (should not happen), treat it as "architecture test failure = merge
blocked", backfill this document's review, and do not add an exemption
comment.**

Verification command: `python -m pytest tests/test_architecture.py -q` (within
the wave-3 gate).

---

## VII. Architecture-Boundary Check

| Touchpoint | Clause | Conclusion |
|---|---|---|
| `yate/services/clipboard.py` newly added in L0 services | R4 (services do not import editor_view), R12 (tracing logging) | Compliant: only imports stdlib + pyperclip + `yate.logs.tracing` |
| `yate/keymaps/vim.py` imports `yate.services.clipboard` | R4's `UI_FREE_PACKAGES` | Compliant: keymaps→services is a lateral L0 leaf dependency; the guard surface (:97) only forbids editor_view / textual.app |
| `yate/actions.py` imports services | Layered-responsibility table (L3 action table may depend on L0) | Compliant: downward dependency |
| `yate/editor_core/buffer.py` adds `named_registers` | L0 kernel does not import upper layers | Compliant: pure data-model extension, no new import |
| No new Protocol / TYPE_CHECKING / `Any` / `# type: ignore` | R2 / R6 / §4.2 | Compliant: pyperclip's type gap is solved with a local stub (typings/), source annotations unchanged |
| New widget / shell CSS / second keystroke dispatch | R9 / R10 | Not touched: this task adds no widget; vim's `"` prefix is consumed within the keymap and `return True`, no second dispatch |
| Logging | R12 + lazy `%` logging | Compliant: `log.debug("clipboard copy unavailable: %s", exc)` |

---

## VIII. Risk List and Rollback Path

| # | Risk | Impact | Mitigation | Rollback |
|---|---|---|---|---|
| 1 | pyperclip has no types → pyright strict reports missing-stubs | gate blocker | local stub `typings/pyperclip/__init__.pyi` (pyright's default stubPath is `typings/`); verified at wave-1 acceptance | delete the stub and revert `clipboard.py`'s import (no runtime coupling) |
| 2 | Linux without xclip/xsel/wl-clipboard backend → `PyperclipException` | paste/copy fails | service layer precisely catches and degrades, returning `False`/`None` + debug log; keymap/action layers fall back to internal register; group A cases anchor this | behavior degrades to the pre-feature state (pure internal register), no code rollback needed |
| 3 | cc (`_linewise_op:557`) and c-gg (`_resolve_gg:587`) currently **do not write** to the register, inconsistent with `cw` (:818-821 writes) | this change must add the write too (otherwise cc/c-gg would not mirror the clipboard, behavior splits) | explicit in-plan behavior fix (§IX.3), anchored by group B `test_linewise_cc_writes_register_and_mirrors` | separately revert those two landing points to restore old behavior; the rest is unaffected |
| 4 | visual `x` shares a branch with `d` (:269), so it mirrors the clipboard along with `d` | slightly broader than the literal "y/d/c sync" scope | semantically visual x is a delete into unnamed, syncing with d is self-consistent; confirmed at review (§IX.2) | N/A (no separate switch; if review rejects, visual x branch alone reverts to not mirroring) |
| 5 | p/P reading the system clipboard every loop causes inconsistent count paste or wasted performance | behavior error | design already avoids this: `_prime_paste` reads once at the command entry, the loop only reads the internal register; group B asserts call count is exactly 1 | — |
| 6 | tests pollute the real system clipboard | dev experience | all tests monkeypatch the service entry, zero real clipboard access | — |
| 7 | PyInstaller frozen build missing pyperclip (not expected) | packaged artifact degrades | §Step 3 packaging verification note; backends all live in `pyperclip/__init__.py`, static import is collectable | append `"pyperclip"` to spec `hiddenimports` |
| 8 | `"a` followed by a motion (`"aw`) has subtle pending-lifecycle differences from vim | edge behavior drift | group B `test_quote_then_motion_keeps_register_for_next_operator` fixes this project's semantics (`"a` persists to the next y/d/c/p/P); document it faithfully | — |
| 9 | pyperclip hard dependency conflicts with existing lock/build environment | build | venv has empirically verified 1.11.0 works; `dependencies` lower bound 1.8.2 is lenient | revert one line in pyproject |

**Overall rollback path**: the feature consists of three independently
acceptable waves; if any wave fails, `git revert` / `git restore` the
corresponding files (wave-1: pyproject + 3 new files; wave-2: buffer/vim/test;
wave-3: actions/manual/test), with no half-finished coupling between them (waves
depend one-way, roll back wave-3 → wave-2 → wave-1 first). Before merge, all
gates (pyright + pytest + 22 architecture guards) are the blocking line.

---

## IX. Deviations from the Given Investigation Facts / Deviation Log (key items for review confirmation)

1. **Acceptance-command cwd**: empirically, under the main-repo cwd `import
   yate` points to the main repo, and only under the worktree-root cwd does it
   point to the worktree — not a factual error, but all acceptance commands
   must first `Set-Location` to the worktree root (the commands in this
   document are all written against the worktree root).

2. **visual `x`**: in `yate/keymaps/vim.py:269` `x` shares a branch with `d`
   and also writes unnamed, so it mirrors the system clipboard along with `d`
   (the design only mentions y/d/c). Handled per the uniform rule "writing
   unnamed means mirror", treated as self-consistent behavior (risk table #4).

3. **Two pre-existing inconsistencies (not mentioned in the given facts, a new
   finding from investigation)**: `_linewise_op`'s cc
   (`yate/keymaps/vim.py:557`) and `_resolve_gg`'s c branch (:587) call
   `delete_selection()` then **discard the return value and do not write to the
   register**, inconsistent with `_finish_operator`'s c (:818-821 writes the
   register). Unnamed sync requires all c landing points to be unified, so this
   plan adds the register write and syncs the clipboard (behavior fix, anchored
   by group B cases).

4. **Manual update surface is one more place than the given list**: besides
   `en:252-253 / 315-326` and `zh:238-239 / 300-311`, the vim 5.2 Editing table
   (`en:428-442` / `zh:410-425`) needs a `"{a-z}` row added and the dd/yy/p/P
   semantics rewritten; the quick-reference table (`en:1397-1405` /
   `zh:1259-1272`) only lists by key name and its semantics are unchanged, so it
   is not changed.

5. **CHANGELOG not manually updated**: `CHANGELOG.md:3` declares it is
   generated by `python -m tools.changelog`, this task does not change it
   (refreshed by the tool after merge).

6. **paste action is currently a lambda** (`yate/actions.py:120`); the change
   must expand it into a named function (the given facts did not elaborate,
   this pins it to the line number).

7. **`pack/yate.spec` expected to need zero changes** (consistent with the
   given judgment), but retains the packaging verification note and an
   emergency change point (end of §Step 3).

### Execution-Phase Deviation Log (2026-10-02 implementation review; all are line-number drift / actual landing points, no design-semantics change)

1. **`_finish_operator` no longer exists**: the §1.3 and Step 2 landing-point
   lists are based on the old structure (`yate/keymaps/vim.py:754-824`); at
   implementation time the entry had actually been refactored into four parts
   `_apply_operator` / `_apply_span` / `_resolve_find` / `_apply_text_object`,
   with `op_register` passed through via `_apply_span(reg=...)`. The plan's
   landing-point semantics (y → `_mirror(yank_selection(named=reg))`, delete →
   `_store_deleted(delete_selection(), reg)`) are covered at a single point by
   `_apply_span`, and `_resolve_find` / `_apply_text_object` / `_apply_operator`
   all pass through via `reg=`, semantically equivalent in implementation.

2. **`"` arm-branch landing point**: Step 2 suggested `_handle_normal` insert
   both the `pending_register == ""` and `key == '"'` branches before the digit
   branch; in reality only the `pending_register == ""` branch was placed
   before digit, and `"`'s arm branch was placed after operator-pending —
   otherwise `"` being swallowed first would break the `ca"` text object
   (anchored by the existing case `test_ca_quote_changes_including_the_quotes`).
   Behavior is compatible with the plan: `"` arms normally in non-operator-
   pending contexts.

3. **wave-3 manual update completed in this execution**: in the worktree the
   wave-1/2 code and test files already existed (uncommitted) before execution
   began, but the three bilingual-manual places still had old copy; this run
   completed Step 3 (Overview Note, vsc History/Clipboard table + note, vim 5.2
   Editing table adding the `"{a-z}` row and rewriting dd/yy/p/P semantics, en/zh
   paired).

4. **One pyright fix**: the first full-gate run found an unused unpacked
   variable `editor` at `tests/test_vim_keymap.py:1418` (reportUnusedVariable);
   after renaming it to `_editor`, the whole repo had 0 errors.

5. **All prior outputs re-run and reviewed** (not citing self-reported numbers):
   wave-1 `tests/test_clipboard.py` 12 passed, wave-2
   `tests/test_vim_keymap.py + tests/test_editor_core.py` 229 passed 1 skipped,
   OS clipboard smoke `os clipboard ok`; all pyright scopes 0 errors.

---

## X. Approval and Execution

- This document is the sole normative source for implementation; do not begin
  implementation without approval (plan-before-execute §II.3).

- Any deviation from this document during execution (thresholds, scope,
  selection) must be backfilled into §IX with empirical evidence; do not
  silently change the design.

- After all gates pass: backfill the real results into the plan document →
  commit (commit message per `git-commit-message.md`, e.g.
  `feat(clipboard): sync editor registers with the system clipboard`).

### Execution-Result Backfill (2026-10-02, worktree root, venv interpreter)

| Acceptance Command (wave) | Measured Result |
|---|---|
| wave-1 `python -m pytest tests/test_clipboard.py -q` | 12 passed (group A 5 + group C 7, whole prior-file output) |
| wave-1 `python -m pyright yate/services/clipboard.py typings/` | 0 errors, 0 warnings, 0 informations |
| wave-1 OS clipboard smoke | output `os clipboard ok`, exit code 0 |
| wave-2 `python -m pytest tests/test_vim_keymap.py tests/test_editor_core.py -q` | 229 passed, 1 skipped |
| wave-2 `python -m pyright yate/editor_core/buffer.py yate/keymaps/vim.py` | 0 errors, 0 warnings, 0 informations |
| wave-3 `python -m pytest tests/` | 1518 passed, 7 skipped (about 4 min 13 sec) |
| wave-3 `python -m pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations (after fixing §IX.11) |
| wave-3 `python -m pytest tests/test_architecture.py -q` | 22 passed (22 architecture guards all green, no new-edge alarm) |
| wave-3 `python -m pytest tests/test_clipboard.py tests/test_vim_keymap.py tests/test_action_table.py -q` | 157 passed |

- Packaging verification note (end of §Step 3): PyInstaller was not run (zero
  change expected; the static `import pyperclip` at the top of
  `yate/services/clipboard.py` can be collected by Analysis).

- End-to-end manual verification (real terminal vsc/vim keybindings, F1 help
  entry, F8 manual) was not executed in this automated run; left for manual
  spot-check before merge.

- CHANGELOG not manually changed (tool-generated); `pack/yate.spec` not
  changed.

### Review and Closing Backfill (2026-10-02, task-orchestration steps 5-7)

- Review conclusion: **conditional pass (minor only, no blocker/major)**. The
  three design decisions were each verified and passed; architecture boundaries
  R1-R13 have no violations; `_store_deleted`/`_mirror` never write empty
  strings to the system clipboard, all six operator convergence points take
  `op_register` before `_clear_operator`, and p/P count reads only once — all
  empirically verified.

- Review measured gate: full `pytest --cov --cov-fail-under=75` green
  (coverage 90.75%); `pyright yate/ tests/ tools/` 0 errors; architecture 22
  passed; OS clipboard smoke `True 'yate-review'`; `tools.smoke_test run` 89
  scenarios / 932 checks all passed (including clipboard_roundtrip,
  vim_modal_editing).

- Two review minors already fixed before closing:

  1. Added 3 coverage-gap cases
     (`test_visual_quote_with_invalid_follower_is_swallowed` /
     `test_delete_dd_into_named_register_stays_internal` /
     `test_change_gg_into_named_register_stays_internal`, anchoring visual `"`
     invalid-follower cleanup, `"add` named path, and the c-gg behavior-fix
     branch); after the fix `test_vim_keymap.py + test_clipboard.py` 139 passed,
     pyright 0 errors.

  2. `tests/test_clipboard.py` import group order (stdlib `typing` moved before
     third-party).

- Final gate (run personally by the main agent, exit code 0): full
  `pytest tests/ -q --cov=yate --cov-fail-under=75` passed, **total coverage
  90.81%**; `pyright yate/ tests/ tools/` **0 errors, 0 warnings, 0
  informations**; total cases 1521 passed + 7 skipped (1518 review-measured + 3
  gap-filled, all green).

- Residual (manual spot-check before merge): real-terminal end-to-end (vsc
  Ctrl+C/V both directions, vim `yy`/`"ayy`/`"ap`/`3p`, F1 help entry, F8
  bilingual manual); PyInstaller frozen smoke (verified only at packaging time,
  emergency point see end of §Step 3).
