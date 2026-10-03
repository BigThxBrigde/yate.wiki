# system-clipboard-plan (System clipboard integration, Gitee issue IKJHBO)


- Branch / worktree: `feat/system-clipboard` (this repo's worktree; all paths below are relative to the repo root, and all commands are executed at the worktree root)

- Rule basis: `plan-before-execute.md` (plan-first), `architecture-boundaries.md` (R1-R13), `python-coding-style.md` (pyright strict, zero diagnostics), `doc-conventions.md` (bilingual paired updates, relative-path references)

- User-approved design decisions (this document must not propose alternatives):

  1. pyperclip added as a **hard dependency** to pyproject.toml;

  2. vsc keybindings (ctrl-x/c/v) fully sync with the system clipboard: copy/cut write to the system clipboard; paste prefers reading the system clipboard, falling back to the internal register on failure or when empty;

  3. vim keybindings: the unnamed register **aliases** the system clipboard (equivalent to vim `clipboard=unnamed`); named registers `"a`-`"z` are explicitly designated via the `"` prefix, stored purely internally (neither read nor written touches the system clipboard); scope minimized: only a-z, with no A-Z append, numbered registers, `"+`/`"*`, or black-hole register.


---


## I. Investigation Findings List (all verified in the worktree)


### 1.1 Internal Registers (yate/editor_core/buffer.py)


| Fact | Location |
|---|---|
| The unnamed register field `self.register: str = ""` | `yate/editor_core/buffer.py:126` |
| `yank_lines(self) -> str`: internally writes `self.register` and returns the text | `yate/editor_core/buffer.py:575-584` |
| `yank_selection(self) -> str`: same as above | `yate/editor_core/buffer.py:586-593` |
| `delete_lines(self) -> str`: same as above | `yate/editor_core/buffer.py:595-613` |
| `delete_selection(self) -> str | None`: **only returns text, does not write to the register** | `yate/editor_core/buffer.py:402-412` |
| `paste(self, below: bool = True) -> None`: reads `self.register`, no-op if empty; pastes line-wise when ending with `\n` | `yate/editor_core/buffer.py:671-685` |


### 1.2 Action Layer and vsc Keybindings


| Fact | Location |
|---|---|
| `cut`: when there is a selection, `buf.register = buf.selected_text() or ""` then `delete_selection()`; otherwise `delete_lines()` | `yate/actions.py:101-108` |
| `copy`: `yank_selection()` / `yank_lines()` | `yate/actions.py:110-116` |
| `paste` is a lambda `lambda ctx: ctx.buffer.paste()` | `yate/actions.py:120` |
| vsc keybindings `ctrl-x/c/v` bound to `cut`/`copy`/`paste` | `yate/keymaps/vsc.py:82-84` |
| `ActionContext` / `KeyUi` definitions (keymaps/base.py, L0) | `yate/keymaps/base.py:180-209` |


### 1.3 vim Keybindings (yate/keymaps/vim.py)


| Fact | Location |
|---|---|
| pending state fields: `op` / `prefix` / `obj_scope` / `op_count` / `count_str` / `last_find` | `yate/keymaps/vim.py:84-90` |
| `_clear_pending` / `_clear_operator` (the two entry points that clear pending) | `yate/keymaps/vim.py:199-209` |
| VISUAL y/d/x: linewise y at 272, linewise d at 279, charwise y at 283, charwise d/x writes the register itself in 290-292 after `delete_selection()` | `yate/keymaps/vim.py:269-295` |
| `x` and `d` share the `("y", "d", "x")` branch at 269 (visual x also writes the unnamed register) | `yate/keymaps/vim.py:269` |
| p/P: `for _ in range(self._take_count()): buf.paste(...)` | `yate/keymaps/vim.py:412-419` |
| `_linewise_op` (dd/yy/cc): 548 delete_lines, 551 yank_lines; **the cc at 557 goes through `delete_selection()` but discards the return value and does not write the register** | `yate/keymaps/vim.py:536-558` |
| `_resolve_gg` (linewise like `d5gg`): 579 yank_lines, 584 delete_lines; **the c branch at 587 likewise discards the return value and does not write the register** | `yate/keymaps/vim.py:560-588` |
| `_finish_operator` (d/y/c + motion): 812 yank_selection; 818-821 writes the register after `delete_selection()` (c enters insert at 821-822) | `yate/keymaps/vim.py:754-824` |
| In NORMAL mode `"` is currently silently swallowed by "swallow unmapped normal keys" (no behavior; adding handling is zero-regression) | `yate/keymaps/vim.py:500-505` |
| dispatch order of `_handle_normal`: esc → ctrl-g → digit → prefix resolve → operator pending → arm prefix → arm operator → motion → … | `yate/keymaps/vim.py:338-505` |


### 1.4 Service Layer Style / Architecture Guards / Packaging / Types


| Fact | Location |
|---|---|
| L0 service module style reference: module docstring, `from __future__ import annotations`, `log = tracing.get_logger(__name__)`, both stdlib/subprocess usable | `yate/services/fonts.py:1-46` |
| architecture guard `UI_FREE_PACKAGES = ("keymaps", "services", "keyproto", "editor_sprites")` — only forbids `editor_view` and `textual.app`; **the horizontal L0 dependency keymaps → services violates no R clause** | `tests/test_architecture.py:97-98` |
| pyproject dependencies currently only `textual>=8.0` | `pyproject.toml:12-14` |
| `[tool.pyright]`: strict, `include = ["yate", "tools", "tests"]`, `venv = ".venv"`; no stubPath set (pyright's default stubPath is the repo root `typings/`) | `pyproject.toml:55-62` |
| PyInstaller `hiddenimports = collect_submodules("yate")`; it is verified that all backend functions of pyperclip 1.11.0 (copy_windows/copy_xclip/…) are defined within `pyperclip/__init__.py` itself, so `import pyperclip` is statically visible and Analysis can collect it automatically | `pack/yate.spec:61-63` |
| pyperclip 1.11.0 verified (worktree venv): `copy(text)` / `paste() -> str` signatures, `PyperclipException(RuntimeError)`, Windows backend is `copy_windows`/`paste_windows` inside `init_windows_clipboard` | pyperclip 1.11.0 in venv |
| pyperclip **has no py.typed, no type annotations** → pyright strict reports missing-stubs on direct import; python-coding-style forbids `# type: ignore` → the solution is a minimal local stub `typings/pyperclip/__init__.pyi` (the `typings/` directory does not currently exist and must be created) | — |
| the packaging spec is git-ignored by default but tracked via force-add | `pack/yate.spec:20-21` |


### 1.5 Bilingual Manual (must be updated in sync, doc-conventions §3 hard constraint)


| Fact | Location |
|---|---|
| Overview Note "Does not exchange data with the system clipboard" | `yate/resources/manual.en.md:252-253`；`yate/resources/manual.zh.md:238-239` |
| vsc History/Clipboard table (three rows describing the internal register) + Clipboard note | `yate/resources/manual.en.md:315-326`；`yate/resources/manual.zh.md:300-311` |
| vim 5.2 Editing table (`dd`/`yy`/`p`/`P` rows; a `"{a-z}` row needs to be added) | `yate/resources/manual.en.md:428-442`；`yate/resources/manual.zh.md:410-425` |
| vim quick-reference table only lists key names; semantics unchanged, **no change** | `yate/resources/manual.en.md:1397-1405`；`yate/resources/manual.zh.md:1259-1272` |
| CHANGELOG is generated by `python -m tools.changelog` ("do not edit by hand"), **not hand-edited in this task** | `CHANGELOG.md:1-4` |


### 1.6 Current Test State


- `tests/test_vim_keymap.py:36-74`: headless style — real `EditorSession` + real built-in action table + recording-type `KeyUi`, driven via `VimKeymap.handle_key(ctx, key)`.

- `tests/test_action_table.py:1-70`: recording stub editor + real `EditorSession` + `ActionRegistry.execute(name, ctx)` driving the action-table closures.

- `tests/test_clipboard.py`: newly created (see §6).


---


## II. Goals and Non-Goals


### Goals


1. Bridge yate with the system clipboard: vsc keybindings ctrl-x/c/v fully synced; vim keybindings' unnamed register aliases the system clipboard (`clipboard=unnamed` semantics).

2. vim named registers `"a`-`"z`: explicitly designated via the `"` prefix, stored purely internally, neither read nor write touches the system clipboard.

3. Graceful degradation: when the system clipboard is unavailable (Linux without xclip/xsel/wl-clipboard backend, Windows clipboard occupied, etc., raising `PyperclipException`), the service layer returns a failure value with a debug log, and editor behavior falls back to the current pure-internal-register state; **never raise into the keystroke path**.

4. pyperclip 1.11.0 added as a hard dependency; pyright strict zero diagnostics (local stub resolves the no-type issue).

5. Bilingual manual updated in sync (remove the "does not exchange data with system clipboard" statement; document the new semantics).


### Non-Goals


- No A-Z append registers, numbered registers, `"+`/`"*` selection and clipboard registers, or black-hole register `_`.

- Do not change Textual's bracketed-paste event handling (the terminal pane is self-contained, `yate/editor_view/terminal.py:257`; the editor view's paste event routing is out of scope for this task).

- Do not introduce any clipboard awareness at L2/L3 (sync points only in L0 keymaps and L3 actions).

- Do not hand-edit CHANGELOG (tool-generated).

- Do not change `pack/yate.spec` (expected to need no changes; only a verification note is retained, see step 1.4).

- No support for the vim `:registers` ex command (out of scope).


---


## III. Alternative Approaches and Rejection Reasons


| Option | Description | Rejection reason |
|---|---|---|
| A. win32yank external exe | commonly used in the vim community: on Windows it reads/writes via a win32yank.exe subprocess | requires bundling or asking users to supply an external binary, violating the issue's preference for "Python libraries first"; complicates packaging (PyInstaller datas) and cross-platform distribution; pyperclip uses ctypes to read the Win32 API directly on Windows, with zero external dependencies |
| B. Self-implemented ctypes + CLI backends | hand-write Windows ctypes / macOS pbcopy / Linux xclip\|xsel\|wl-copy branches mimicking pyperclip | completely reinvents the wheel vs pyperclip; the backend differences across five platforms (encoding, newlines, error semantics) would all need self-testing and maintenance; the issue explicitly states "Python libraries first" |
| C. pyperclip as an optional dependency (extras / degrade when missing) | put `pyperclip` in `[project.optional-dependencies]`, silently degrade on import failure | the user has approved a hard dependency; an optional dependency makes "the same build behave differently across environments", and whether a PyInstaller frozen build carries pyperclip becomes unpredictable; the degradation path is already preserved at the **runtime exception** layer (missing backend), so no need to degrade again at the dependency layer |
| D. Only use Textual `App.copy_to_clipboard` (OSC 52) | zero new dependencies | verified that `App.copy_to_clipboard` only writes, never reads (site-packages/textual/app.py:1770-1786), and OSC 52 requires terminal support and is often disabled; `App.clipboard` is app-internal only (1015). **Cannot satisfy the core requirement of paste reading the system clipboard** |
| E. Embed clipboard sync in the buffer layer (editor_core) | call pyperclip directly inside `yank_lines`/`delete_lines` | introduces external side effects (system calls) into the editing core (a pure L0 algorithm layer), forcing core tests to deal with clipboard mocks; the sync semantics of the vsc action layer and vim keymap layer differ (vsc has no named registers), so forcing it into the core would need extra switches. **Rejected**: sync points belong to the keymap layer (vim) and the action layer (vsc); the core stays pure |


---


## IV. Overall Design


### 4.1 Layered Placement


| Layer | Module | Responsibility |
|---|---|---|
| L0 service (new) | `yate/services/clipboard.py` | the only place that touches pyperclip: `copy_text` / `paste_text` + degradation |
| L0 type stub (new) | `typings/pyperclip/__init__.pyi` | minimal signature required by pyright strict (type-checking only, not involved in runtime/packaging) |
| L0 core | `yate/editor_core/buffer.py` | named-register storage model (`named_registers`) + `named`-parameterized read/write; **does not import any clipboard service** |
| L0 keymap | `yate/keymaps/vim.py` | `"` prefix state machine; mirror unnamed write points to the system clipboard; p/P entry prefers reading the system clipboard |
| L3 action | `yate/actions.py` | vsc cut/copy/paste sync with the system clipboard |
| Docs | `yate/resources/manual.en.md` / `manual.zh.md` | bilingual paired updates |
| Dependency | `pyproject.toml` | `pyperclip>=1.8.2` added to dependencies |


New dependency edges: `yate.keymaps.vim → yate.services.clipboard` (L0 horizontal, keymaps→services, does not violate R4 — the `UI_FREE_PACKAGES` in `tests/test_architecture.py:97` only forbids editor_view and textual.app); `yate.actions → yate.services.clipboard` (L3→L0, downward dependency is legal).


### 4.2 Data Flow (vsc keybindings)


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


### 4.3 Data Flow (vim keybindings)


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


### 4.4 Core Signatures (design finalized; add docstrings per python-coding-style during implementation)


```python

# yate/services/clipboard.py（新建，L0）

def copy_text(text: str) -> bool:

    """Write *text* to the system clipboard; False when unavailable."""



def paste_text() -> str | None:

    """Read the system clipboard; None when unavailable, "" when empty."""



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


Sync trigger rule (one-line semantics): **Any yank/delete that writes to the unnamed register (both vsc and vim) mirrors to the system clipboard; any explicitly named register (`"a`-`"z`) stays purely internal**. The priority and fallback for the p/P read direction are handled by `_prime_paste` / actions.paste.


---


## V. Step-by-Step Implementation Plan


Wave summary table (files within a wave do not overlap; waves run serially, and the next wave starts only after the previous wave's acceptance commands are all green):


| Wave | Content | Changed files |
|---|---|---|
| wave-1 | dependencies + type stub + service module + service-layer tests | `pyproject.toml`, `typings/pyperclip/__init__.pyi` (new), `yate/services/clipboard.py` (new), `tests/test_clipboard.py` (new) |
| wave-2 | register model parameterization + vim `"` prefix + unnamed mirroring | `yate/editor_core/buffer.py`, `yate/keymaps/vim.py`, `tests/test_vim_keymap.py` (appended) |
| wave-3 | action-layer sync + bilingual manual + full gate | `yate/actions.py`, `yate/resources/manual.en.md`, `yate/resources/manual.zh.md`, `tests/test_clipboard.py` (appended with action cases) |


---


### Step 1 (wave-1): pyperclip hard dependency + type stub + service module


**Input**: §1.4 investigation findings (pyperclip API verification, pyright stubPath default, L0 service style reference `yate/services/fonts.py`).


**List of changed files and specific modifications**:


1. `pyproject.toml`

   - append `"pyperclip>=1.8.2"` to `dependencies` at `:12-14` (from 1.8.2 onward it includes `copy`/`paste`/`PyperclipException` and all modern backends; the worktree venv already has 1.11.0 installed, satisfying this).

2. `typings/pyperclip/__init__.pyi` (new)

   - minimal stub covering exactly the surface used by the service layer: `def copy(text: str) -> None: ...`, `def paste() -> str: ...`, `class PyperclipException(RuntimeError): ...`.

   - do not write `def __getattr__`, do not introduce `Any` (keep pyright strict clean).

3. `yate/services/clipboard.py` (new, L0)

   - module docstring (responsibility: degraded wrapper around pyperclip; references issue IKJHBO); `from __future__ import annotations`; `import pyperclip` (static import at top, visible to PyInstaller); `log = tracing.get_logger(__name__)` (R12).

   - `copy_text(text: str) -> bool`: `try: pyperclip.copy(text); return True` `except PyperclipException as exc: log.debug("clipboard copy unavailable: %s", exc)` `; return False`. Use lazy `%` placeholders in the log (§4.6 / R12 guard case 14).

   - `paste_text() -> str | None`: `try: return pyperclip.paste()`; same except returns `None`. `""` (empty clipboard) is returned as-is, and the caller treats it the same as None for fallback.

   - define no classes, make no Textual/UI references; catch only `PyperclipException` (precise catch, avoiding a broad `except Exception` + noqa, per §4.5).

4. `tests/test_clipboard.py` (new; wave-1 lands service-layer cases first, wave-3 appends action cases)

   - test cases see §6 group A.


**Output**: the service module can degrade independently; pyright reports zero diagnostics for pyperclip.


**Acceptance commands** (run at the worktree root):


```powershell

python -m pytest tests/test_clipboard.py -q

python -m pyright yate/services/clipboard.py typings/

python -c "import pyperclip; pyperclip.copy('probe'); assert pyperclip.paste() == 'probe'; print('os clipboard ok')"

```


Pass criteria: pytest exit code 0; pyright `0 errors, 0 warnings, 0 informations`; the third smoke test prints `os clipboard ok` in a real Windows session (if run in CI / a non-interactive session, this item only requires exit code 0).


**Manual verification (optional)**: run `python -c "import pyperclip; pyperclip.copy('yate-probe')"` in PowerShell, then Ctrl+V in Notepad; `yate-probe` should appear.


---


### Step 2 (wave-2): register model parameterization + vim `"` prefix + unnamed mirroring


**Input**: `yate/services/clipboard.py` from Step 1; the line-number list from §1.1/§1.3.


**List of changed files and specific modifications**:


1. `yate/editor_core/buffer.py` (core, keep pure logic, do not import services)

   - after `:126` add `self.named_registers: dict[str, str] = {}` (with a `#:` comment explaining "explicit `"` named register, purely internal storage, not mirrored to the system clipboard").

   - `yank_lines` (:575), `yank_selection` (:586), `delete_lines` (:595) get a new keyword-only parameter `named: str | None = None`; the internal write points (:583/:592/:605) change to `named is None → self.register = text`, otherwise `self.named_registers[named] = text`. Return value unchanged.

   - `paste` (:671) signature changes to `def paste(self, below: bool = True, *, named: str | None = None) -> None`; the `text = self.register` at `:673` changes to `text = self.named_registers.get(named, "") if named is not None else self.register`. The rest of the paste logic is unchanged (empty-text no-op semantics naturally covers "named register does not exist").

2. `yate/keymaps/vim.py`

   - **state fields** (the `:84-90` block): add `self.pending_register: str | None = None` and `self.op_register: str | None = None` (with comments: `""` sentinel semantics see 4.4).

   - **cleanup paths**: `_clear_operator` (:205-209) appends `self.op_register = None`; `_clear_pending` (:199-203) appends `self.pending_register = None` (it already calls `_clear_operator`).

   - **`"` prefix handling**:

     - `_handle_normal` (from :338) inserts two branches **before** the digit branch (:351-357): ① `if self.pending_register == "":` if the following key is `a`-`z` then `self.pending_register = key`, otherwise reset to `None`; both return `True` (swallow the key: invalid followers are silently discarded, consistent with the :504 unmapped swallow); ② `if key == '"':` set `self.pending_register = ""` and `return True`.

     - `_handle_visual` (from :236) inserts the same two branches before the `("y", "d", "x")` branch (to support visual `"ay`).

   - **helpers** (add the four private methods, signatures see 4.4): `_take_named_register` / `_mirror` / `_store_deleted` / `_prime_paste`; add at the top of the module `from yate.services.clipboard import paste_text` (or `from yate.services import clipboard`; pick one at implementation and stay consistent throughout).

   - **landing-point changes** (behavior = mirror unnamed to the system clipboard; `x` follows the same path as `d`):

     - VISUAL (:269-295): at the branch entry `reg = self._take_named_register()`; :272 → `self._mirror(buf.yank_lines(named=reg), reg)`; :279 → `self._mirror(buf.delete_lines(named=reg), reg)`; :283 → `self._mirror(buf.yank_selection(named=reg), reg)`; :290-292 → `self._store_deleted(buf, buf.delete_selection(), reg)`.

     - p/P (:412-419): at each branch entry `reg = self._take_named_register()`; `self._prime_paste(buf, reg)`; the loop body changes to `buf.paste(below=True/False, named=reg)`. The system clipboard read happens once at the command entry (`_prime_paste`); the count loop only reads the internal register.

     - arm operator (:393-397): append `self.op_register = self._take_named_register()`.

     - `_linewise_op` (:536-558): before `self._clear_operator()` (:541) take `reg = self.op_register`; :548 → `self._mirror(buf.delete_lines(named=reg), reg)`; :551 → `self._mirror(buf.yank_lines(named=reg), reg)`; :557 → `self._store_deleted(buf, buf.delete_selection(), reg)` (**behavior fix**: cc now writes the register and syncs the clipboard, consistent with `cw`, see §9.3).

     - `_resolve_gg` (:560-588): apply the same pattern inside the branch to :579/:584/:587 (:587's c also gets the write, **behavior fix**, see §9.3). `op` is taken from `self.op_register` (used after `self._clear_operator()` at :569, so it must be taken first).

     - `_finish_operator` (:754-824): on entry take `reg = self.op_register`; :812 → `self._mirror(buf.yank_selection(named=reg), reg)`; :818-821 → `self._store_deleted(buf, buf.delete_selection(), reg)`.

   - **help form** (the `KeyBinding` list in `build_bindings`, EDT category) add a `KeyBinding('"{a-z}', "named register", "Yank/delete/paste via register a-z", EDT)`-style entry (visible in F1 help).

3. `tests/test_vim_keymap.py` (appended; cases see §6 group B; monkeypatch `yate.services.clipboard`'s `copy_text`/`paste_text` — if vim.py imports via `from ... import paste_text`, the patch point is `yate.keymaps.vim.paste_text`; unify this at implementation and match it in the tests).


**Output**: all vim keymap unnamed write points mirror to the system clipboard; the `"` prefix named registers stay purely internal; p/P reads the system clipboard once; cc/c-gg now write the register.


**Acceptance commands**:


```powershell

python -m pytest tests/test_vim_keymap.py -q

python -m pytest tests/test_editor_core.py -q

python -m pyright yate/editor_core/buffer.py yate/keymaps/vim.py

```


Pass criteria: both pytest runs exit code 0 (no regression in existing vim/buffer cases + all new §6 group B cases green); pyright zero diagnostics.


---


### Step 3 (wave-3): action-layer sync + bilingual manual + full gate


**Input**: the service module from Step 1; the manual line-number list from §1.5.


**List of changed files and specific modifications**:


1. `yate/actions.py`

   - in the top import block (:12-21) add `from yate.services import clipboard` (L3→L0 downward dependency).

   - `copy` (:110-116): both branches change to capture the return value `text = buf.yank_selection() / buf.yank_lines()`, then `clipboard.copy_text(text)` at the end (return value ignored — degradation already logged; ignoring the bool return is legal under pyright strict).

   - `cut` (:101-108): the selection branch, after `buf.register = buf.selected_text() or ""`, calls `clipboard.copy_text(buf.register)`; the no-selection branch, after `text = buf.delete_lines()`, calls `clipboard.copy_text(text)`.

   - `paste` (:120): expand the lambda into a named function `def paste(ctx: ActionContext) -> None:`; `text = clipboard.paste_text()`, `if text: buf.register = text`, then `buf.paste()`; the registration line changes to `reg("paste", paste, "Paste")`.

2. `yate/resources/manual.en.md` and `yate/resources/manual.zh.md` (**bilingual paired**)

   - `en:252-253` / `zh:238-239`: rewrite the Note to — clipboard operations sync with the system clipboard by default; when the system clipboard is unavailable, fall back to the internal register (point to 5.1/5.2).

   - `en:315-326` / `zh:300-311`: rewrite the three table rows to "cut/copy to the system clipboard (mirrors the internal register)" and "paste from the system clipboard (falls back to the internal register when unavailable/empty)"; rewrite the Clipboard note to the new semantics.

   - `en:428-442` / `zh:410-425`: the Editing table adds a `"{a-z}` row (named register, purely internal, does not touch the system clipboard); the `dd`/`yy`/`p`/`P` rows add the "syncs with system clipboard" semantics.

   - the quick-reference table (`en:1397-1405` / `zh:1259-1272`) is unchanged.

3. `tests/test_clipboard.py` append action-sync cases (§6 group C; drive them using the stub editor + `ActionRegistry.execute` approach from `tests/test_action_table.py`).


**Output**: all vsc actions synced; manual bilingual consistent; full gate green.


**Acceptance commands** (full gate, final gate):


```powershell

python -m pytest tests/ -q

python -m pyright yate/ tests/ tools/

python -m pytest tests/test_architecture.py -q

python -m pytest tests/test_clipboard.py tests/test_vim_keymap.py tests/test_action_table.py -q

```


Pass criteria: `tests/` all green, exit code 0 (including 22 architecture guard cases); pyright zero diagnostics across the whole repo.


**Manual verification (end-to-end, real Windows terminal, the parts that can't be automated)**:

1. Run `python -m yate`, vsc keybindings: select text Ctrl+C → paste into Notepad with Ctrl+V and the text appears; copy text in another app → Ctrl+V in yate pastes that text.

2. Switch to vim keybindings (Ctrl+/): `yy` → the line is pasteable in Notepad; `"ayy` → Notepad pastes the **previously** system-clipboard content (`"a` did not leak); `"ap` pastes register a's content.

3. Count verification: `3p` pastes 3 copies at once (the system clipboard is read only once).

4. The `F1` help overlay shows the named register entry; the `F8` manual 5.1/5.2 new text is bilingual-consistent.


**Packaging verification note (non-blocking, expected zero changes)**: `pack/yate.spec`'s `hiddenimports = collect_submodules("yate")` (`pack/yate.spec:63`) does not include pyperclip, but the static `import pyperclip` at the top of `yate/services/clipboard.py` is collected automatically by PyInstaller's Analysis (verified that all backend functions live in `pyperclip/__init__.py` itself, with no lazy-loaded submodules). If `pyinstaller pack/yate.spec` is later run, smoke-test `yate.exe` with Ctrl+C/Ctrl+V to confirm; only if the frozen build is found to be missing pyperclip should `"pyperclip"` be appended to the spec's `hiddenimports` (and a deviation note filed).


---


## VI. New Test List (with all three elements present)


Driving conventions: service-layer cases monkeypatch `pyperclip.copy`/`pyperclip.paste` (don't touch the real system clipboard); vim/action cases monkeypatch the service module (`yate.services.clipboard` or the keymap module's import name, unified at implementation) as a recording double, to avoid cross-test system-clipboard contamination.


### Group A: Service-layer degradation (`tests/test_clipboard.py`, wave-1)


| Case name | Preconditions & fixture | Action (arrange/act) | Assertion expectation |
|---|---|---|---|
| `test_copy_text_returns_true_and_forwards_on_success` | monkeypatch `pyperclip.copy` to record the call and no-op | `clipboard.copy_text("abc")` | returns `True`; the recorded call received `"abc"` |
| `test_copy_text_returns_false_when_backend_raises` | monkeypatch `pyperclip.copy` to raise `PyperclipException("no backend")` | `clipboard.copy_text("abc")` | returns `False` (does not propagate) |
| `test_paste_text_returns_clipboard_content` | monkeypatch `pyperclip.paste` to return `"xyz"` | `clipboard.paste_text()` | returns `"xyz"` |
| `test_paste_text_returns_none_when_backend_raises` | monkeypatch `pyperclip.paste` to raise `PyperclipException` | `clipboard.paste_text()` | returns `None` (does not propagate) |
| `test_paste_text_keeps_empty_string_distinct_from_unavailable` | monkeypatch `pyperclip.paste` to return `""` | `clipboard.paste_text()` | returns `""` (not `None` — empty is distinguishable from unavailable; the fallback semantics are unified by the caller) |


### Group B: vim registers and sync semantics (`tests/test_vim_keymap.py`, wave-2)


Common preconditions: reuse the existing `_Editor` fixture style in the file (real `EditorSession` + recording `KeyUi` + `VimKeymap.handle_key`); the `_fake_clip` fixture provides `copies: list[str]` / `pastes: list[int]` and monkeypatches the service entry (`copy_text` records and returns `True`; `paste_text` records call count and returns a configurable value).


| Case name | Preconditions & fixture | Action (arrange/act) | Assertion expectation |
|---|---|---|---|
| `test_linewise_yy_mirrors_unnamed_to_clipboard` | buffer with two lines of text; `_fake_clip` | keys `y` `y` | `buf.register` is the first line with `\n`; `copies == [first line + "\n"]` |
| `test_delete_dd_mirrors_unnamed_to_clipboard` | same as above | keys `d` `d` | `copies == [deleted line + "\n"]`; line is deleted |
| `test_charwise_yank_mirrors_to_clipboard` | text `hello`; `_fake_clip` | `y` `w` (or `v`…`y`) | `copies == ["hello"]` (per the span defined by the motion) |
| `test_paste_prefers_clipboard_and_reads_once_for_count` | `_fake_clip.paste_text` returns `"SYS"` with a count; register pre-seeded with `OLD` | keys `3` `p` | buffer shows `SYSSYSSYS`; `pastes` call count is exactly `1` |
| `test_paste_falls_back_to_unnamed_when_clipboard_unavailable` | `_fake_clip.paste_text` is already caught by the layer (returns `None`); first `yy` to pre-seed unnamed | keys `p` | pastes the unnamed content; no exception in buffer |
| `test_paste_falls_back_when_clipboard_empty` | `paste_text` returns `""`; first `yy` | keys `p` | pastes the unnamed content |
| `test_named_register_yy_stores_internally_without_clipboard` | `_fake_clip`; text `alpha` | keys `"` `a` `y` `y` | `buf.named_registers["a"] == "alpha\n"`; `copies == []`; `buf.register` stays empty (unnamed not written) |
| `test_named_register_paste_reads_internal_only` | first `"ayy` to pre-seed; `_fake_clip` | keys `"` `a` `p` | pastes `alpha`; `pastes` count is `0` |
| `test_bare_quote_with_invalid_follower_is_swallowed` | `_fake_clip` | keys `"` `5` | no exception; `pending_register is None`; `5` did not enter buffer/count |
| `test_quote_then_motion_keeps_register_for_next_operator` | text `one two`; `_fake_clip` | keys `"` `a` `w` `y` `w` | `"a` first passes through the motion (`w` moves as usual), `named_registers["a"] == "two"`; `copies == []` |
| `test_visual_quote_ay_yanks_to_named_register` | multi-line text; `_fake_clip` | `v` `"` `a` `y` | `named_registers["a"]` is the selection text; `copies == []` |
| `test_linewise_cc_writes_register_and_mirrors` | two-line text; `_fake_clip` | keys `c` `c`, enter insert, then write new text | the original line content goes into `buf.register` and `copies == [original line + "\n"]` (behavior-fix regression anchor) |
| `test_operator_register_prefix_yiw_paths` (optional, merge) | `_fake_clip` | `"` `a` `d` `w` | `named_registers["a"]` is the deleted text; `copies == []` |


### Group C: vsc action sync (`tests/test_clipboard.py`, wave-3)


Common preconditions: follow `tests/test_action_table.py`'s stub editor + `ActionRegistry` + real `EditorSession`; monkeypatch the service entry as a recording double.


| Case name | Preconditions & fixture | Action (arrange/act) | Assertion expectation |
|---|---|---|---|
| `test_copy_action_mirrors_register_to_clipboard` | selection text `hello`; recording double | `registry.execute("copy", ctx)` | `buf.register == "hello"`; double received `"hello"` |
| `test_copy_action_without_selection_yanks_line_and_mirrors` | single line `line1`, no selection | same as above | double received `"line1"` |
| `test_cut_action_mirrors_deleted_text_to_clipboard` | selection text; recording double | `execute("cut", ctx)` | text is deleted; double received the deleted text |
| `test_cut_action_without_selection_cuts_line_and_mirrors` | single line | same as above | line deleted; double received the line + `\n` |
| `test_paste_action_prefers_system_clipboard` | `paste_text` returns `"SYS"`; unnamed pre-seeded with `OLD` | `execute("paste", ctx)` | buffer pastes `SYS` |
| `test_paste_action_falls_back_to_register_on_failure` | `paste_text` returns `None`; unnamed pre-seeded with `OLD` | same as above | pastes `OLD` |
| `test_paste_action_falls_back_when_clipboard_empty` | `paste_text` returns `""` | same as above | pastes `OLD` |


### Group D: Architecture guard regression (no new cases; the existing 22 naturally cover it)


The new dependency edges `keymaps → services.clipboard` and `actions → services.clipboard` are in no forbidden list (R4 only forbids `editor_view`; the `UI_FREE_PACKAGES` assertion surface in `test_architecture.py:97` naturally regresses). **If a guard case is found to alarm on the new edge (should not happen), treat "architecture test failure = blocked merge", file a review note back into this document, and do not add an exemption comment.**


Verification command: `python -m pytest tests/test_architecture.py -q` (within the wave-3 gate).


---


## VII. Architecture Boundary Checks


| Touch point | Clause | Conclusion |
|---|---|---|
| `yate/services/clipboard.py` added under L0 services | R4 (services does not import editor_view), R12 (tracing logging) | compliant: only imports stdlib + pyperclip + `yate.logs.tracing` |
| `yate/keymaps/vim.py` imports `yate.services.clipboard` | R4's `UI_FREE_PACKAGES` | compliant: keymaps→services is an L0 horizontal leaf dependency; the guard surface (:97) only forbids editor_view / textual.app |
| `yate/actions.py` imports services | layering responsibility table (L3 action table may depend on L0) | compliant: downward dependency |
| `yate/editor_core/buffer.py` adds `named_registers` | L0 core does not import upper layers | compliant: pure data-model extension, no new imports |
| no new Protocol / TYPE_CHECKING / `Any` / `# type: ignore` | R2 / R6 / §4.2 | compliant: the pyperclip typing gap is solved with a local stub (typings/), no source annotation changes |
| new widget / shell CSS / secondary key dispatch | R9 / R10 | not touched: this task adds no widget; vim's `"` prefix is consumed inside the keymap and `return True`, no secondary dispatch |
| logging | R12 + lazy `%` logging | compliant: `log.debug("clipboard copy unavailable: %s", exc)` |


---


## VIII. Risk List and Rollback Path


| # | Risk | Impact | Mitigation | Rollback |
|---|---|---|---|---|
| 1 | pyperclip has no types → pyright strict reports missing-stubs | gate blocked | local stub `typings/pyperclip/__init__.pyi` (pyright's default stubPath is `typings/`); verified by the wave-1 acceptance | delete the stub and revert `clipboard.py`'s import (no runtime coupling) |
| 2 | Linux without xclip/xsel/wl-clipboard backend → `PyperclipException` | paste/copy fails | service layer precisely catches and degrades, returning `False`/`None` + debug log; keymap/action layers fall back to the internal register; anchored by group A cases | behavior degrades to the pre-launch state (pure internal register), no code rollback needed |
| 3 | cc (`_linewise_op:557`) and c-gg (`_resolve_gg:587`) currently **do not write** the register, inconsistent with `cw` (:818-821 writes) | this change must also write them (otherwise cc/c-gg won't mirror the clipboard, splitting behavior) | in-scope explicit behavior fix (§9.3), anchored by group B's `test_linewise_cc_writes_register_and_mirrors` | reverting only those two landing points restores the old behavior; the rest is unaffected |
| 4 | visual `x` and `d` share a branch (:269) and will mirror the clipboard along with d | slightly broader than the literal "y/d/c sync" scope | semantically, visual x is a delete into unnamed, so syncing with d is self-consistent; confirm at review (§9.2) | not applicable (no separate switch; if review rejects, the visual x branch is changed back to not mirror) |
| 5 | p/P reading the system clipboard every loop causes inconsistent count paste or wasted performance | wrong behavior | design already avoids it: `_prime_paste` reads once at the command entry, the loop only reads the internal register; group B asserts the call count is exactly 1 | — |
| 6 | tests pollute the real system clipboard | dev experience | all tests monkeypatch the service entry, zero real clipboard access | — |
| 7 | PyInstaller frozen build missing pyperclip (expected not to happen) | packaging artifact degrades | §Step 3 packaging verification note; all backends are in `pyperclip/__init__.py`, static import is collectable | append `"pyperclip"` to the spec's `hiddenimports` |
| 8 | pending lifetime of `"a` followed by a motion (`"aw`) has subtle differences from vim | edge-case behavior deviation | group B's `test_quote_then_motion_keeps_register_for_next_operator` fixes this project's semantics (`"a` persists to the next y/d/c/p/P), documented truthfully | — |
| 9 | pyperclip hard dependency conflicts with existing lock/build environment | build | venv already verified 1.11.0 works; `dependencies` lower bound 1.8.2 is lenient | revert one line in pyproject |


**Overall rollback path**: the feature consists of three independently acceptable waves; if any wave fails, `git revert` / `git restore` the corresponding files (wave-1: pyproject + 3 new files; wave-2: buffer/vim/test; wave-3: actions/manual/test), with no half-finished coupling between them (waves depend one-directionally; roll back wave-3 → wave-2 → wave-1 first). Before merge, all gates (pyright + pytest + 22 architecture guards) are blocking lines.


---


## IX. Deviations from the Given Investigation Findings (key review confirmation items)


1. **Acceptance command cwd**: it was measured that under the main repo's cwd, `import yate` points to the main repo, and only under the worktree root cwd does it point to the worktree — not a factual error, but all acceptance commands must first `Set-Location` to the worktree root (all commands in this document are written relative to the worktree root).

2. **visual `x`**: in `yate/keymaps/vim.py:269`, `x` and `d` share a branch and also write the unnamed register, so it will mirror the system clipboard along with d (the design only mentioned y/d/c). Handled per the unified rule "writing unnamed mirrors", treated as self-consistent behavior (risk table #4).

3. **Two existing inconsistencies (not mentioned in the given findings; new discoveries from the investigation)**: `_linewise_op`'s cc (`yate/keymaps/vim.py:557`) and `_resolve_gg`'s c branch (:587) call `delete_selection()` and then **discard the return value, not writing the register**, inconsistent with `_finish_operator`'s c (:818-821 writes the register). The unnamed sync requires all c landing points to be unified, so this plan writes them to the register and syncs the clipboard (behavior fix, anchored by group B cases).

4. **Manual update surface is one place more than the given list**: besides `en:252-253 / 315-326` and `zh:238-239 / 300-311`, the vim 5.2 Editing table (`en:428-442` / `zh:410-425`) needs a `"{a-z}` row added and the dd/yy/p/P semantics rewritten; the quick-reference table (`en:1397-1405` / `zh:1259-1272`) only lists key names and is unchanged, so it is not modified.

5. **CHANGELOG not hand-edited**: `CHANGELOG.md:3` declares it is generated by `python -m tools.changelog`, so this task does not change it (refreshed by the tool after merge).

6. **The paste action is currently a lambda** (`yate/actions.py:120`); the change needs to expand it into a named function (not spelled out in the given findings; landed at the line number here).

7. **`pack/yate.spec` expected zero changes** (consistent with the given judgment), but a packaging verification note and an emergency change point are retained (end of §Step 3).


### Implementation-period deviation log (2026-10-02 implementation review; all are line-number drift / actual landing points, no change to design semantics)


8. **`_finish_operator` no longer exists**: the §1.3 and Step 2 landing-point list were based on the old structure (`yate/keymaps/vim.py:754-824`); at implementation the entry had been refactored into `_apply_operator` / `_apply_span` / `_resolve_find` / `_apply_text_object` four segments, with `op_register` passed through via the `_apply_span(reg=...)` parameter. The landing-point semantics of the plan (y → `_mirror(yank_selection(named=reg))`, delete → `_store_deleted(delete_selection(), reg)`) are covered at a single point by `_apply_span`, and `_resolve_find` / `_apply_text_object` / `_apply_operator` all pass through via `reg=`, so the semantics are equivalent at implementation.

9. **`"` arm branch landing point**: Step 2 suggested `_handle_normal` insert both the `pending_register == ""` and `key == '"'` branches before the digit branch; in reality only the `pending_register == ""` branch was placed before digit, and the `"` arm branch was placed after operator-pending — otherwise `"` being swallowed first would break the `ca"` text object (anchored by the existing case `test_ca_quote_changes_including_the_quotes`). Behavior is compatible with the plan: `"` arms normally in non-operator-pending contexts.

10. **wave-3 manual update completed in this execution**: the wave-1/2 code and test files already existed (uncommitted) before execution began, but the three bilingual manual spots were still old text; this execution completed them per Step 3 (overview Note, vsc History/Clipboard table + note, vim 5.2 Editing table adds the `"{a-z}` row and rewrites dd/yy/p/P semantics, en/zh paired).

11. **One pyright fix**: the first full-gate run found `tests/test_vim_keymap.py:1418` had an unused unpacked variable `editor` (reportUnusedVariable); renaming it to `_editor` brought the whole repo to 0 errors.

12. **All prior outputs re-run for review** (not citing self-reported numbers): wave-1 `tests/test_clipboard.py` 12 passed, wave-2 `tests/test_vim_keymap.py + tests/test_editor_core.py` 229 passed 1 skipped, OS clipboard smoke `os clipboard ok`; all pyright scopes 0 errors.


---


## X. Approval and Execution


- This document is the single source of truth for implementation; implementation does not start without approval (plan-before-execute §2.3).

- Any deviation from this document during execution (thresholds, scope, selection) must be filed back into §9 with measured evidence; do not silently change the design.

- After the full gate passes: fill the real results back into the plan document → commit (commit message follows `git-commit-message.md`, e.g. `feat(clipboard): sync editor registers with the system clipboard`).


### Execution result log (2026-10-02, worktree root, venv interpreter)


| Acceptance command (wave) | Measured result |
|---|---|
| wave-1 `python -m pytest tests/test_clipboard.py -q` | 12 passed (group A 5 + group C 7, prior file's overall output) |
| wave-1 `python -m pyright yate/services/clipboard.py typings/` | 0 errors, 0 warnings, 0 informations |
| wave-1 OS clipboard smoke | output `os clipboard ok`, exit code 0 |
| wave-2 `python -m pytest tests/test_vim_keymap.py tests/test_editor_core.py -q` | 229 passed, 1 skipped |
| wave-2 `python -m pyright yate/editor_core/buffer.py yate/keymaps/vim.py` | 0 errors, 0 warnings, 0 informations |
| wave-3 `python -m pytest tests/` | 1518 passed, 7 skipped (about 4 min 13 s) |
| wave-3 `python -m pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations (after fixing §9.11) |
| wave-3 `python -m pytest tests/test_architecture.py -q` | 22 passed (22 architecture guards all green, no new-edge alarm) |
| wave-3 `python -m pytest tests/test_clipboard.py tests/test_vim_keymap.py tests/test_action_table.py -q` | 157 passed |


- Packaging verification note (end of §Step 3): PyInstaller was not run (expected zero changes; `yate/services/clipboard.py`'s static `import pyperclip` at the top is collectable by Analysis).

- End-to-end manual verification (real terminal vsc/vim keybindings, F1 help entry, F8 manual) was not done in this automated execution round; left for manual spot-checking before merge.

- CHANGELOG not hand-edited (tool-generated); `pack/yate.spec` not changed.


### Review and wrap-up log (2026-10-02, task-orchestration steps 5-7)


- Review conclusion: **conditional pass (minor only, no blocker/major)**. All three design decisions verified one by one; no violations of architecture boundaries R1-R13; `_store_deleted`/`_mirror` write no empty string to the system clipboard, all six operator convergence points take `op_register` before `_clear_operator`, and p/P count reads only once — all verified by measurement.

- Review measured gate: full `pytest --cov --cov-fail-under=75` green (coverage 90.75%); `pyright yate/ tests/ tools/` 0 errors; architecture 22 passed; OS clipboard smoke `True 'yate-review'`; `tools.smoke_test run` 89 scenarios / 932 checks all passed (including clipboard_roundtrip, vim_modal_editing).

- Two review minors already fixed before wrap-up:

  1. Added 3 coverage-hole cases (`test_visual_quote_with_invalid_follower_is_swallowed` / `test_delete_dd_into_named_register_stays_internal` / `test_change_gg_into_named_register_stays_internal`, anchoring visual `"` invalid-follower cleanup, the `"add` named path, and the c-gg behavior-fix branch); after fixing, `test_vim_keymap.py + test_clipboard.py` 139 passed, pyright 0 errors.

  2. `tests/test_clipboard.py` import group ordering (move stdlib `typing` before third-party).

- Final gate (run by the lead agent personally, exit code 0): full `pytest tests/ -q --cov=yate --cov-fail-under=75` passed, **total coverage 90.81%**; `pyright yate/ tests/ tools/` **0 errors, 0 warnings, 0 informations**; total cases 1521 passed + 7 skipped (1518 review-measured + 3 hole-filling, all green).

- Leftover (manual spot-check before merge): real-terminal end-to-end (vsc Ctrl+C/V both directions, vim `yy`/`"ayy`/`"ap`/`3p`, F1 help entry, F8 manual bilingual); PyInstaller frozen smoke (verified only at packaging time, emergency point see end of §Step 3).
