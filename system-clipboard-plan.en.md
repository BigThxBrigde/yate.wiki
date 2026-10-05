# system-clipboard-plan (System Clipboard Integration, Gitee issue IKJHBO)


> **Implementation status**: ✅ Implemented — full audit on 2026-10-05: documented descriptions are consistent with code artifacts.

  Repository-root-relative paths; all commands run at the worktree root)

- Rule basis: `plan-before-execute.md` (plan first), `architecture-boundaries.md`

  (R1–R13), `python-coding-style.md` (pyright strict zero diagnostics), `doc-conventions.md`

  (bilingual paired updates, relative path references)

- User-approved design decisions (this document must not propose alternatives):

  1. pyperclip added as a **hard dependency** in pyproject.toml;

  2. vsc keybindings (ctrl-x/c/v) fully sync the system clipboard: copy/cut write the system clipboard; paste

     reads the system clipboard first and falls back to the internal register on failure or when empty;

  3. vim keybindings: the unnamed register **aliases** the system clipboard (equivalent to vim `clipboard=unnamed`);

     named registers `"a`–`"z` are explicitly specified via the `"` prefix and are stored purely internally (neither read nor written touches the system clipboard);

     scope minimized: only a–z; no A–Z append, numbered registers, `"+`/`"*`, or black-hole register.



---


## I. Research Findings (all verified in the worktree)


### 1.1 Internal Registers (yate/editor_core/buffer.py)


| Fact | Location |
|---|---|
| unnamed register field `self.register: str = ""` | `yate/editor_core/buffer.py:126` |
| `yank_lines(self) -> str`: internally writes `self.register` and returns the text | `yate/editor_core/buffer.py:575-584` |
| `yank_selection(self) -> str`: same as above | `yate/editor_core/buffer.py:586-593` |
| `delete_lines(self) -> str`: same as above | `yate/editor_core/buffer.py:595-613` |
| `delete_selection(self) -> str \| None`: **only returns text, does not write the register** | `yate/editor_core/buffer.py:402-412` |
| `paste(self, below: bool = True) -> None`: reads `self.register`, no-op if empty; pastes linewise if text ends with `\n` | `yate/editor_core/buffer.py:671-685` |


### 1.2 Action Layer and vsc Keybindings


| Fact | Location |
|---|---|
| `cut`: with a selection, `buf.register = buf.selected_text() or ""` then `delete_selection()`; otherwise `delete_lines()` | `yate/actions.py:101-108` |
| `copy`: `yank_selection()` / `yank_lines()` | `yate/actions.py:110-116` |
| `paste` is a lambda `lambda ctx: ctx.buffer.paste()` | `yate/actions.py:120` |
| vsc keybindings `ctrl-x/c/v` bound to `cut`/`copy`/`paste` | `yate/keymaps/vsc.py:82-84` |
| `ActionContext` / `KeyUi` definitions (keymaps/base.py, L0) | `yate/keymaps/base.py:180-209` |


### 1.3 vim Keybindings (yate/keymaps/vim.py)


| Fact | Location |
|---|---|
| pending state fields: `op` / `prefix` / `obj_scope` / `op_count` / `count_str` / `last_find` | `yate/keymaps/vim.py:84-90` |
| `_clear_pending` / `_clear_operator` (two entry points that clear pending) | `yate/keymaps/vim.py:199-209` |
| VISUAL y/d/x: linewise y at 272, linewise d at 279, charwise y at 283, charwise d/x via `delete_selection()` then the keymap writes the register at 290-292 | `yate/keymaps/vim.py:269-295` |
| `x` and `d` share the `("y", "d", "x")` branch at 269 (visual x also writes unnamed) | `yate/keymaps/vim.py:269` |
| p/P: `for _ in range(self._take_count()): buf.paste(...)` | `yate/keymaps/vim.py:412-419` |
| `_linewise_op` (dd/yy/cc): 548 delete_lines, 551 yank_lines; **cc at 557 goes through `delete_selection()` but discards the return value and does not write the register** | `yate/keymaps/vim.py:536-558` |
| `_resolve_gg` (linewise like `d5gg`): 579 yank_lines, 584 delete_lines; **c branch at 587 likewise discards the return value and does not write the register** | `yate/keymaps/vim.py:560-588` |
| `_finish_operator` (d/y/c + motion): 812 yank_selection; 818-821 `delete_selection()` then write register (c enters insert at 821-822) | `yate/keymaps/vim.py:754-824` |
| NORMAL mode `"` is currently silently swallowed by "swallow unmapped normal keys" (no behavior; adding handling has zero regression) | `yate/keymaps/vim.py:500-505` |
| `_handle_normal` dispatch order: esc → ctrl-g → digit → prefix resolve → operator pending → arm prefix → arm operator → motion → … | `yate/keymaps/vim.py:338-505` |


### 1.4 Service Layer Style / Architecture Guards / Packaging / Typing


| Fact | Location |
|---|---|
| L0 service module style reference: module docstring, `from __future__ import annotations`, `log = tracing.get_logger(__name__)`, both stdlib/subprocess usable | `yate/services/fonts.py:1-46` |
| Architecture guard `UI_FREE_PACKAGES = ("keymaps", "services", "keyproto", "editor_sprites")` — only forbids `editor_view` and `textual.app`; **the keymaps → services horizontal L0 dependency violates no R clause** | `tests/test_architecture.py:97-98` |
| pyproject dependencies currently only `textual>=8.0` | `pyproject.toml:12-14` |
| `[tool.pyright]`: strict, `include = ["yate", "tools", "tests"]`, `venv = ".venv"`; no stubPath set (pyright default stubPath is the repo-root `typings/`) | `pyproject.toml:55-62` |
| PyInstaller `hiddenimports = collect_submodules("yate")`; empirically verified in pyperclip 1.11.0 all backend functions (copy_windows/copy_xclip/…) are defined inside `pyperclip/__init__.py` itself, `import pyperclip` is statically visible, and Analysis can collect it automatically | `pack/yate.spec:61-63` |
| pyperclip 1.11.0 verified (worktree venv): `copy(text)` / `paste() -> str` signatures, `PyperclipException(RuntimeError)`, Windows backend is `copy_windows`/`paste_windows` inside `init_windows_clipboard` | pyperclip 1.11.0 in venv |
| pyperclip **has no py.typed and no type annotations** → pyright strict raises missing-stubs on direct import; python-coding-style forbids `# type: ignore` → solution is a minimal local stub `typings/pyperclip/__init__.pyi` (`typings/` directory does not currently exist, must be created) | — |
| Packaging spec is git-ignored by default but tracked via force-add | `pack/yate.spec:20-21` |


### 1.5 Bilingual Manual (must be updated in sync, doc-conventions §3 hard constraint)


| Fact | Location |
|---|---|
| Overview Note "does not exchange data with the system clipboard" | `yate/resources/manual.en.md:252-253`; `yate/resources/manual.zh.md:238-239` |
| vsc History/Clipboard table (three rows describing internal register) + Clipboard note | `yate/resources/manual.en.md:315-326`; `yate/resources/manual.zh.md:300-311` |
| vim 5.2 Editing table (`dd`/`yy`/`p`/`P` rows, needs a `"{a-z}` row added) | `yate/resources/manual.en.md:428-442`; `yate/resources/manual.zh.md:410-425` |
| vim cheat sheet only lists key names, semantics unchanged, **not modified** | `yate/resources/manual.en.md:1397-1405`; `yate/resources/manual.zh.md:1259-1272` |
| CHANGELOG generated by `python -m tools.changelog` ("do not edit by hand"), **not hand-edited in this task** | `CHANGELOG.md:1-4` |


### 1.6 Test Status


- `tests/test_vim_keymap.py:36-74`: headless style — real `EditorSession` +

  real built-in action table + recording-style `KeyUi`, driven via `VimKeymap.handle_key(ctx, key)`.

- `tests/test_action_table.py:1-70`: recording stub editor + real

  `EditorSession` + `ActionRegistry.execute(name, ctx)` driving the action-table closures.

- `tests/test_clipboard.py`: newly created (see §VI).



---


## II. Goals and Non-Goals


### Goals


1. Connect yate with the system clipboard: vsc keybindings ctrl-x/c/v fully synced; vim keybindings' unnamed

   register aliases the system clipboard (`clipboard=unnamed` semantics).

2. vim named registers `"a`–`"z`: explicitly specified via the `"` prefix, stored purely internally, neither read nor written touches the system clipboard.

3. Degradation safety: when the system clipboard is unavailable (no xclip/xsel/wl-clipboard backend on Linux, Windows clipboard occupied, etc., raising `PyperclipException`), the service layer returns a failure value with a debug log,

   and the editor behavior falls back to the current purely-internal register state — **never raises into the key-press path**.

4. pyperclip 1.11.0 as a hard dependency; pyright strict zero diagnostics (local stub solves the untyped problem).

5. Bilingual manual updated in sync (remove the "does not exchange data with the system clipboard" statement, write the new semantics).


### Non-Goals


- No A–Z append registers, numbered registers, `"+`/`"*` selection and clipboard registers, or black-hole register `_`.

- No change to Textual's bracketed-paste event handling (the terminal pane already handles it itself,

  `yate/editor_view/terminal.py:257`; the editor view's paste event routing is out of scope for this task).

- No clipboard awareness introduced for L2/L3 (sync points only land in L0 keymaps and L3 actions).

- No hand-editing of CHANGELOG (tool-generated).

- No change to `pack/yate.spec` (expected to need no change; only one verification note retained, see step 1.4).

- No support for vim `:registers` ex command (out of scope).



---


## III. Alternatives and Rejection Rationale


| Option | Description | Rejection Rationale |
|---|---|---|
| A. win32yank external exe | Common in the vim community: spawn win32yank.exe subprocess on Windows for read/write | Requires bundling or asking users to supply an external binary, violating the issue's "prefer Python libraries" demand; packaging (PyInstaller datas) and cross-platform distribution become complex; pyperclip uses ctypes to read the Win32 API directly on Windows, zero external dependencies |
| B. Self-implemented ctypes + CLI backends | Mimic pyperclip, hand-write Windows ctypes / macOS pbcopy / Linux xclip\|xsel\|wl-copy branches | Fully reinvents pyperclip's wheel; five-platform backend differences (encoding, newlines, error semantics) all need self-test maintenance; issue explicitly says "prefer Python libraries" |
| C. pyperclip optional dependency (extras / degrade when missing) | Put `pyperclip` in `[project.optional-dependencies]`, silently degrade on import failure | User approved hard dependency; optional dependency makes "same build behaves differently across environments", and whether the PyInstaller frozen build carries pyperclip becomes unpredictable; the degrade path is already retained at the **runtime exception** layer (backend missing), no need to degrade again at the dependency layer |
| D. Only use Textual `App.copy_to_clipboard` (OSC 52) | Zero new dependency | Verified `App.copy_to_clipboard` is write-only (site-packages/textual/app.py:1770-1786), and OSC 52 requires terminal support and is often disabled; `App.clipboard` is in-app only (1015). **Cannot satisfy the core requirement of reading the system clipboard on paste** |
| E. Embed clipboard sync in the buffer layer (editor_core) | Call pyperclip directly inside `yank_lines`/`delete_lines` | Introduces external side effects (system calls) into the editing core (pure L0 algorithm layer), forcing core tests to handle clipboard mocks; vsc action layer and vim keymap layer have different sync semantics (vsc has no named registers), so unifying them into the core would need extra switches. **Rejected**: sync points belong to the keymap layer (vim) and the action layer (vsc); the core stays pure |



---


## IV. Overall Design


### 4.1 Layered Placement


| Layer | Module | Responsibility |
|---|---|---|
| L0 service (new) | `yate/services/clipboard.py` | The only place that touches pyperclip: `copy_text` / `paste_text` + degradation |
| L0 type stub (new) | `typings/pyperclip/__init__.pyi` | Minimal signatures needed by pyright strict (type-checking only, not involved in runtime/packaging) |
| L0 core | `yate/editor_core/buffer.py` | Named-register storage model (`named_registers`) + `named` parameterized read/write; **imports no clipboard service** |
| L0 keymap | `yate/keymaps/vim.py` | `"` prefix state machine; unnamed write point mirrors to system clipboard; p/P entry reads system clipboard first |
| L3 action | `yate/actions.py` | vsc cut/copy/paste sync with system clipboard |
| Docs | `yate/resources/manual.en.md` / `manual.zh.md` | Bilingual paired updates |
| Dependency | `pyproject.toml` | `pyperclip>=1.8.2` into dependencies |


New dependency edges: `yate.keymaps.vim → yate.services.clipboard` (L0 horizontal, keymaps→services,

does not violate R4 — `tests/test_architecture.py:97`'s `UI_FREE_PACKAGES` only forbids

editor_view and textual.app); `yate.actions → yate.services.clipboard` (L3→L0,

downward dependency is legal).


### 4.2 Data Flow (vsc keybindings)


```mermaid

sequenceDiagram

    participant U as User

    participant K as vsc keybindings (keymaps/vsc.py)

    participant A as Action table (actions.py)

    participant B as TextBuffer (editor_core/buffer.py)

    participant C as services/clipboard.py

    participant S as System clipboard (pyperclip)



    U->>K: Ctrl+C

    K->>A: execute_action("copy")

    A->>B: yank_selection() / yank_lines()

    B-->>A: text (already written to buf.register)

    A->>C: copy_text(text)

    alt backend available

        C->>S: pyperclip.copy(text)

        C-->>A: True

    else PyperclipException (no backend/occupied)

        C-->>C: log.debug + return False

        Note over A: behavior falls back to current state (internal register only)

    end



    U->>K: Ctrl+V

    K->>A: execute_action("paste")

    A->>C: paste_text()

    alt returns non-empty text

        C-->>A: text

        A->>B: buf.register = text

    else None (failure) or "" (empty)

        C-->>A: None / ""

        Note over A: fall back to buf.register (current-state semantics)

    end

    A->>B: buf.paste()

```


### 4.3 Data Flow (vim keybindings)


```mermaid

sequenceDiagram

    participant U as User

    participant V as VimKeymap (keymaps/vim.py)

    participant B as TextBuffer (editor_core/buffer.py)

    participant C as services/clipboard.py



    Note over U,V: yank/delete without prefix (yy / dd / yw / dw / cc / V d …)

    U->>V: y/d/c operation

    V->>B: yank_*/delete_* (write buf.register, named=None)

    B-->>V: text

    V->>C: copy_text(text) (_mirror, only when unnamed)

    alt backend unavailable

        C-->>C: log.debug, return False (key-press path unaware)

    end



    Note over U,V: named register ("ayy / "ap)

    U->>V: `"a`

    V->>V: pending_register = "a"

    U->>V: yy

    V->>B: yank_lines(named="a") → named_registers["a"]

    Note over V,C: does not call copy_text, does not touch system clipboard

    U->>V: "ap

    V->>B: paste(named="a") reads internal named_registers



    Note over U,V: paste (p / P, with count)

    U->>V: 3p

    V->>C: paste_text() (command entry **reads only once**)

    alt non-empty

        C-->>V: text → buf.register = text

    else None/""

        Note over V: fall back to unnamed internal register

    end

    V->>B: buf.paste() × count

```


### 4.4 Core Signatures (design finalized; add docstrings per python-coding-style when implementing)


```python

# yate/services/clipboard.py (new, L0)

def copy_text(text: str) -> bool:

    """Write *text* to the system clipboard; False when unavailable."""



def paste_text() -> str | None:

    """Read the system clipboard; None when unavailable, "" when empty."""



# yate/editor_core/buffer.py (modified)

# __init__ adds (after :126):

self.named_registers: dict[str, str] = {}

# yank_lines / yank_selection / delete_lines add keyword-only parameter:

def yank_lines(self, *, named: str | None = None) -> str: ...

# named is None → current behavior (write self.register); otherwise write self.named_registers[named]

def paste(self, below: bool = True, *, named: str | None = None) -> None: ...

# named is None → read self.register; otherwise read self.named_registers.get(named, "")



# yate/keymaps/vim.py (new state and helpers)

self.pending_register: str | None = None  # ""=awaiting letter; "a".."z"=named, pending consumption

self.op_register: str | None = None       # operator's target named register

def _take_named_register(self) -> str | None: ...   # consume pending_register

def _mirror(self, text: str, named: str | None) -> None: ...

#   named is None and text non-empty → clipboard.copy_text(text)

def _store_deleted(self, buf: TextBuffer, text: str | None, named: str | None) -> None: ...

#   write + sync the result of delete_selection (None returns directly; named goes to named_registers)

def _prime_paste(self, buf: TextBuffer, named: str | None) -> None: ...

#   named not None returns directly; otherwise when paste_text() is non-empty write buf.register

```


Sync trigger rule (one-line semantics): **any yank/delete that writes the unnamed register (both vsc and vim)

mirrors to the system clipboard; any explicitly named register (`"a`–`"z`) is purely internal**. The read-direction

priority and fallback for p/P are handled by `_prime_paste` / actions.paste.



---


## V. Step-by-Step Implementation Plan


Wave summary (files within a wave do not overlap; waves are serial, the next wave proceeds only after the previous wave's acceptance commands are all green):


| Wave | Content | Changed Files |
|---|---|---|
| wave-1 | Dependency + type stub + service module + service-layer tests | `pyproject.toml`, `typings/pyperclip/__init__.pyi` (new), `yate/services/clipboard.py` (new), `tests/test_clipboard.py` (new) |
| wave-2 | Register model parameterization + vim `"` prefix + unnamed mirror | `yate/editor_core/buffer.py`, `yate/keymaps/vim.py`, `tests/test_vim_keymap.py` (append) |
| wave-3 | Action-layer sync + bilingual manual + full gating | `yate/actions.py`, `yate/resources/manual.en.md`, `yate/resources/manual.zh.md`, `tests/test_clipboard.py` (append action cases) |


### Step 1 (wave-1): pyperclip hard dependency + type stub + service module


**Input**: §1.4 research facts (pyperclip API verified, pyright stubPath default, L0 service style reference `yate/services/fonts.py`).

**Changed file list and specific modifications**:


1. `pyproject.toml`

   - `:12-14` `dependencies` appends `"pyperclip>=1.8.2"` (1.8.2 onward includes

     `copy`/`paste`/`PyperclipException` and all modern backends; worktree venv already has 1.11.0 installed, satisfying this).

2. `typings/pyperclip/__init__.pyi` (new)

   - Minimal stub, covering exactly the surface used by the service layer:

     `def copy(text: str) -> None: ...`, `def paste() -> str: ...`,

     `class PyperclipException(RuntimeError): ...`.

   - No `def __getattr__`, no `Any` introduced (clean pyright strict).

3. `yate/services/clipboard.py` (new, L0)

   - Module docstring (responsibility: degraded wrapper for pyperclip; references issue IKJHBO);

     `from __future__ import annotations`; `import pyperclip` (static import at top,

     visible to PyInstaller); `log = tracing.get_logger(__name__)` (R12).

   - `copy_text(text: str) -> bool`: `try: pyperclip.copy(text); return True`

     `except PyperclipException as exc: log.debug("clipboard copy unavailable: %s", exc)`

     `; return False`. Use lazy `%` placeholders (§4.6 / R12 guard case 14).

   - `paste_text() -> str | None`: `try: return pyperclip.paste()`; same except

     returns `None`. `""` (empty clipboard) is returned as-is, and the caller falls back to it the same as None.

   - Define no class, make no Textual/UI references; catch only `PyperclipException`

     (precise catch, avoiding broad `except Exception` + noqa, per §4.5).

4. `tests/test_clipboard.py` (new; wave-1 lands service-layer cases first, wave-3 appends action cases)

   - Cases see §VI group A.


**Output**: the service module works independently with degradation; pyright has zero diagnostics on pyperclip.

**Acceptance commands** (run at worktree root):


```powershell

python -m pytest tests/test_clipboard.py -q

python -m pyright yate/services/clipboard.py typings/

python -c "import pyperclip; pyperclip.copy('probe'); assert pyperclip.paste() == 'probe'; print('os clipboard ok')"

```


Pass criterion: pytest exit code 0; pyright `0 errors, 0 warnings, 0 informations`;

the third smoke test prints `os clipboard ok` in a real Windows session (if run in CI / non-interactive session,

this line only requires exit code 0).

**Manual verification (optional)**: in PowerShell run

`python -c "import pyperclip; pyperclip.copy('yate-probe')"` then Ctrl+V in Notepad,

`yate-probe` should appear.


### Step 2 (wave-2): Register model parameterization + vim `"` prefix + unnamed mirror


**Input**: step 1's `yate/services/clipboard.py`; §1.1/§1.3 line-number list.

**Changed file list and specific modifications**:


1. `yate/editor_core/buffer.py` (core, keep pure logic, do not import services)

   - After `:126` add `self.named_registers: dict[str, str] = {}` (with `#:` comment,

     stating "explicit `"` named registers, purely internal storage, not mirrored to system clipboard").

   - `yank_lines` (:575), `yank_selection` (:586), `delete_lines` (:595) signatures

     append keyword-only `named: str | None = None`; the internal write points (:583/:592/:605)

     change to `named is None → self.register = text`, otherwise

     `self.named_registers[named] = text`. Return value unchanged.

   - `paste` (:671) signature changes to

     `def paste(self, below: bool = True, *, named: str | None = None) -> None`;

     `:673`'s `text = self.register` changes to

     `text = self.named_registers.get(named, "") if named is not None else self.register`.

     The remaining paste logic is unchanged (empty-text no-op semantics naturally cover "named register does not exist").

2. `yate/keymaps/vim.py`

   - **State fields** (`:84-90` block): add

     `self.pending_register: str | None = None` and

     `self.op_register: str | None = None` (with comment: `""` sentinel semantics see 4.4).

   - **Cleanup paths**: `_clear_operator` (:205-209) appends

     `self.op_register = None`; `_clear_pending` (:199-203) appends

     `self.pending_register = None` (it already calls `_clear_operator`).

   - **`"` prefix handling**:

     - `_handle_normal` (from :338) inserts two branches **before** the digit branch (:351-357):

       ① `if self.pending_register == "":` if the following key is `a`–`z` then

       `self.pending_register = key`, otherwise reset to `None`, both `return True`

       (swallow key: invalid follower silently discarded, consistent with :504 unmapped swallow);

       ② `if key == '"':` set `self.pending_register = ""` and `return True`.

     - `_handle_visual` (from :236) inserts the same two branches before the `("y", "d", "x")` branch

       (supports visual `"ay`).

   - **Helpers** (add three private methods, signatures see 4.4):

     `_take_named_register` / `_mirror` / `_store_deleted` / `_prime_paste`;

     add `from yate.services.clipboard import paste_text` at module top (or

     `from yate.services import clipboard`; pick one at implementation, consistent throughout).

   - **Landing modifications** (behavior = sync unnamed to system clipboard; `x` follows `d`'s path):

     - VISUAL (:269-295): branch entry

       `reg = self._take_named_register()`; :272 →

       `self._mirror(buf.yank_lines(named=reg), reg)`; :279 →

       `self._mirror(buf.delete_lines(named=reg), reg)`; :283 →

       `self._mirror(buf.yank_selection(named=reg), reg)`; :290-292 →

       `self._store_deleted(buf, buf.delete_selection(), reg)`.

     - p/P (:412-419): at each branch entry

       `reg = self._take_named_register()`; `self._prime_paste(buf, reg)`;

       loop body changes to `buf.paste(below=True/False, named=reg)`. System clipboard read

       happens once at the command entry (`_prime_paste`); the count loop only reads the internal register.

     - arm operator (:393-397): append

       `self.op_register = self._take_named_register()`.

     - `_linewise_op` (:536-558): take `reg = self.op_register` before `self._clear_operator()` (:541); :548 → `self._mirror(buf.delete_lines(named=reg), reg)`;

       :551 → `self._mirror(buf.yank_lines(named=reg), reg)`; :557 →

       `self._store_deleted(buf, buf.delete_selection(), reg)`

       (**behavior fix**: cc now writes the register and syncs the clipboard, consistent with `cw`, see §IX.3).

     - `_resolve_gg` (:560-588): same-pattern modification of :579/:584/:587 within branches

       (:587's c branch likewise writes — **behavior fix**, see §IX.3). `op` is taken from

       `self.op_register` (used after `self._clear_operator()` (:569), so must be taken first).

     - `_finish_operator` (:754-824): take `reg = self.op_register` on entry;

       :812 → `self._mirror(buf.yank_selection(named=reg), reg)`;

       :818-821 → `self._store_deleted(buf, buf.delete_selection(), reg)`.

   - **Help form** (`build_bindings`' `KeyBinding` list, EDT category area) add

     `KeyBinding('"{a-z}', "named register", "Yank/delete/paste via register a-z", EDT)`

     style entry (visible in F1 help).

3. `tests/test_vim_keymap.py` (append, cases see §VI group B; monkeypatch injects

   `copy_text`/`paste_text` of `yate.services.clipboard` — if vim.py imports via

   `from ... import paste_text`, the patch point is `yate.keymaps.vim.paste_text`,

   unify at implementation and match in tests).


**Output**: all vim keymap unnamed write points mirror the system clipboard; `"` prefixed named registers are purely internal;

p/P reads the system clipboard once; cc/c-gg now write the register.

**Acceptance commands**:


```powershell

python -m pytest tests/test_vim_keymap.py -q

python -m pytest tests/test_editor_core.py -q

python -m pyright yate/editor_core/buffer.py yate/keymaps/vim.py

```


Pass criterion: both pytest exit code 0 (existing vim/buffer cases no regression + §VI group B new cases all green);

pyright zero diagnostics.


### Step 3 (wave-3): Action-layer sync + bilingual manual + full gating


**Input**: step 1's service module; §1.5 manual line-number list.

**Changed file list and specific modifications**:


1. `yate/actions.py`

   - Top import area (:12-21) appends

     `from yate.services import clipboard` (L3→L0 downward dependency).

   - `copy` (:110-116): both branches change to take the return value

     `text = buf.yank_selection() / buf.yank_lines()`, at the end

     `clipboard.copy_text(text)` (return value ignored — degradation already logged;

     ignoring the bool return value is legal under pyright strict).

   - `cut` (:101-108): the selection branch after `buf.register = buf.selected_text() or ""`

     adds `clipboard.copy_text(buf.register)`; the no-selection branch

     `text = buf.delete_lines()` then `clipboard.copy_text(text)`.

   - `paste` (:120): expand lambda into a named function

     `def paste(ctx: ActionContext) -> None:`; `text = clipboard.paste_text()`,

     `if text: buf.register = text`, then `buf.paste()`; registration line changes to

     `reg("paste", paste, "Paste")`.

2. `yate/resources/manual.en.md` and `yate/resources/manual.zh.md` (**bilingual paired**)

   - `en:252-253` / `zh:238-239`: rewrite the Note to — clipboard operations sync with the system clipboard by default;

     when the system clipboard is unavailable, fall back to the internal register (point to 5.1/5.2).

   - `en:315-326` / `zh:300-311`: the three table rows change to "cut/copy to the system clipboard

     (mirror of internal register)" / "paste from the system clipboard (fall back to internal register when unavailable/empty)";

     the Clipboard note rewritten to new semantics.

   - `en:428-442` / `zh:410-425`: Editing table adds a `"{a-z}` row (named register,

     purely internal, does not touch the system clipboard); `dd`/`yy`/`p`/`P` rows add "sync with system clipboard" semantics.

   - Cheat sheet (`en:1397-1405` / `zh:1259-1272`) unchanged.

3. `tests/test_clipboard.py` appends action-sync cases (§VI group C; driving style per

   `tests/test_action_table.py`'s stub editor + `ActionRegistry.execute`).


**Output**: vsc actions fully synced; manual bilingual consistent; full gating green.

**Acceptance commands** (full gating, final gate):


```powershell

python -m pytest tests/ -q

python -m pyright yate/ tests/ tools/

python -m pytest tests/test_architecture.py -q

python -m pytest tests/test_clipboard.py tests/test_vim_keymap.py tests/test_action_table.py -q

```


Pass criterion: `tests/` all green exit code 0 (including 22 architecture guard cases); pyright full-repo zero diagnostics.

**Manual verification (end-to-end, real Windows terminal, parts that cannot be automated)**:

1. Run `python -m yate`, vsc keybindings: select text Ctrl+C → in Notepad Ctrl+V shows that text;

   copy text in another app → paste with Ctrl+V inside yate shows that text.

2. Switch to vim keybindings (Ctrl+/): `yy` → Notepad can paste that line; `"ayy` → Notepad pastes the

   **previous** system clipboard content (`"a` did not leak); `"ap` pastes register a's content.

3. Count verification: `3p` pastes 3 copies at once (system clipboard read only once).

4. `F1` help overlay shows the named register entry; `F8` manual 5.1/5.2 new text is bilingual-consistent.

**Packaging verification note (non-blocking, expected zero change)**: `pack/yate.spec`'s

`hiddenimports = collect_submodules("yate")` (`pack/yate.spec:63`) does not include pyperclip,

but `yate/services/clipboard.py`'s static top-level `import pyperclip` will be auto-collected by PyInstaller

Analysis (verified all backend functions live in `pyperclip/__init__.py` itself, no lazy-loaded

submodules). If `pyinstaller pack/yate.spec` is run later, smoke-test the dist artifact

`yate.exe` with Ctrl+C/Ctrl+V to confirm; only if the frozen build is found missing pyperclip,

append `"pyperclip"` to the spec's `hiddenimports` (backfill the deviation record).


## VI. New Test Details (all three elements present)


Driving convention: service-layer cases monkeypatch `pyperclip.copy`/`pyperclip.paste` (no real

system clipboard touched); vim/action cases monkeypatch the service module (`yate.services.clipboard` or

the keymap module's import name, unified at implementation) as a recording double, to avoid system-clipboard pollution between tests.


### Group A: Service-layer degradation (`tests/test_clipboard.py`, wave-1)


| Case name | Preconditions and fixture | Action (arrange/act) | Assertion expectation |
|---|---|---|---|
| `test_copy_text_returns_true_and_forwards_on_success` | monkeypatch `pyperclip.copy` to record the call and no-op | `clipboard.copy_text("abc")` | returns `True`; recorder received `"abc"` |
| `test_copy_text_returns_false_when_backend_raises` | monkeypatch `pyperclip.copy` to raise `PyperclipException("no backend")` | `clipboard.copy_text("abc")` | returns `False` (does not propagate upward) |
| `test_paste_text_returns_clipboard_content` | monkeypatch `pyperclip.paste` to return `"xyz"` | `clipboard.paste_text()` | returns `"xyz"` |
| `test_paste_text_returns_none_when_backend_raises` | monkeypatch `pyperclip.paste` to raise `PyperclipException` | `clipboard.paste_text()` | returns `None` (does not propagate upward) |
| `test_paste_text_keeps_empty_string_distinct_from_unavailable` | monkeypatch `pyperclip.paste` to return `""` | `clipboard.paste_text()` | returns `""` (not `None` — empty and unavailable are distinguishable, fallback semantics unified by the caller) |


### Group B: vim register and sync semantics (`tests/test_vim_keymap.py`, wave-2)


Common preconditions: reuse the file's existing `_Editor` fixture style (real `EditorSession` +

recording `KeyUi` + `VimKeymap.handle_key`); `_fake_clip` fixture provides

`copies: list[str]` / `pastes: list[int]` and monkeypatches the service entry

(`copy_text` records and returns `True`; `paste_text` records call count and returns a configurable value).


| Case name | Preconditions and fixture | Action (arrange/act) | Assertion expectation |
|---|---|---|---|
| `test_linewise_yy_mirrors_unnamed_to_clipboard` | buffer with two lines of text; `_fake_clip` | keys `y` `y` | `buf.register` is first line with `\n`; `copies == [first line + "\n"]` |
| `test_delete_dd_mirrors_unnamed_to_clipboard` | same as above | keys `d` `d` | `copies == [deleted line + "\n"]`; line deleted |
| `test_charwise_yank_mirrors_to_clipboard` | text `hello`; `_fake_clip` | `y` `w` (or `v`…`y`) | `copies == ["hello"]` (per motion-defined span) |
| `test_paste_prefers_clipboard_and_reads_once_for_count` | `_fake_clip.paste_text` returns `"SYS"` with count; register pre-seeded with `OLD` | keys `3` `p` | buffer shows `SYSSYSSYS`; `pastes` call count exactly `1` |
| `test_paste_falls_back_to_unnamed_when_clipboard_unavailable` | `_fake_clip.paste_text` already caught by layer (returns `None`); first `yy` pre-seeds unnamed | keys `p` | pastes unnamed content; buffer no exception |
| `test_paste_falls_back_when_clipboard_empty` | `paste_text` returns `""`; first `yy` | keys `p` | pastes unnamed content |
| `test_named_register_yy_stores_internally_without_clipboard` | `_fake_clip`; text `alpha` | keys `"` `a` `y` `y` | `buf.named_registers["a"] == "alpha\n"`; `copies == []`; `buf.register` stays empty (unnamed not written) |
| `test_named_register_paste_reads_internal_only` | first `"ayy` pre-seeded; `_fake_clip` | keys `"` `a` `p` | pastes `alpha`; `pastes` count is `0` |
| `test_bare_quote_with_invalid_follower_is_swallowed` | `_fake_clip` | keys `"` `5` | no exception; `pending_register is None`; `5` did not enter buffer/count |
| `test_quote_then_motion_keeps_register_for_next_operator` | text `one two`; `_fake_clip` | keys `"` `a` `w` `y` `w` | `"a` first passes through motion (w moves normally), `named_registers["a"] == "two"`; `copies == []` |
| `test_visual_quote_ay_yanks_to_named_register` | multi-line text; `_fake_clip` | `v` `"` `a` `y` | `named_registers["a"]` is the selection text; `copies == []` |
| `test_linewise_cc_writes_register_and_mirrors` | two lines of text; `_fake_clip` | keys `c` `c` enter insert then write new text | original line content goes into `buf.register` and `copies == [original line + "\n"]` (behavior-fix regression anchor) |
| `test_operator_register_prefix_yiw_paths` (optional merge) | `_fake_clip` | `"` `a` `d` `w` | `named_registers["a"]` is the deleted text; `copies == []` |


### Group C: vsc action sync (`tests/test_clipboard.py`, wave-3)


Common preconditions: per `tests/test_action_table.py`'s stub editor +

`ActionRegistry` + real `EditorSession`; service entry monkeypatched as recording double.


| Case name | Preconditions and fixture | Action (arrange/act) | Assertion expectation |
|---|---|---|---|
| `test_copy_action_mirrors_register_to_clipboard` | selection text `hello`; double records | `registry.execute("copy", ctx)` | `buf.register == "hello"`; double received `"hello"` |
| `test_copy_action_without_selection_yanks_line_and_mirrors` | single line `line1`, no selection | same as above | double received `"line1"` |
| `test_cut_action_mirrors_deleted_text_to_clipboard` | selection text; double records | `execute("cut", ctx)` | text deleted; double received deleted text |
| `test_cut_action_without_selection_cuts_line_and_mirrors` | single line | same as above | line deleted; double received that line + `\n` |
| `test_paste_action_prefers_system_clipboard` | `paste_text` returns `"SYS"`; unnamed pre-seeded `OLD` | `execute("paste", ctx)` | buffer pastes `SYS` |
| `test_paste_action_falls_back_to_register_on_failure` | `paste_text` returns `None`; unnamed pre-seeded `OLD` | same as above | pastes `OLD` |
| `test_paste_action_falls_back_when_clipboard_empty` | `paste_text` returns `""` | same as above | pastes `OLD` |


### Group D: Architecture guard regression (no new cases; existing 22 cases naturally cover)


The new dependency edges `keymaps → services.clipboard` and `actions → services.clipboard`

are not in any forbidden list (R4 only forbids `editor_view`; `test_architecture.py:97`'s

`UI_FREE_PACKAGES` assertion surface naturally regresses). **If a guard case is found to alarm on the new edge (should not happen),

treat it as "architecture test failure = blocks merge", backfill this document for review, do not add an exemption comment.**


Verification command: `python -m pytest tests/test_architecture.py -q` (within wave-3 gating).


## VII. Architecture Boundary Check


| Touch point | Clause | Conclusion |
|---|---|---|
| `yate/services/clipboard.py` added in L0 services | R4 (services do not import editor_view), R12 (tracing log) | Compliant: only imports stdlib + pyperclip + `yate.logs.tracing` |
| `yate/keymaps/vim.py` imports `yate.services.clipboard` | R4's `UI_FREE_PACKAGES` | Compliant: keymaps→services is an L0 horizontal leaf dependency, guard surface (:97) only forbids editor_view / textual.app |
| `yate/actions.py` imports services | layering responsibility table (L3 action table may depend on L0) | Compliant: downward dependency |
| `yate/editor_core/buffer.py` adds `named_registers` | L0 core does not import upper layers | Compliant: pure data-model extension, no new imports |
| No new Protocol / TYPE_CHECKING / `Any` / `# type: ignore` | R2 / R6 / §4.2 | Compliant: pyperclip type gap solved with local stub (typings/), no source annotation change |
| New widget / shell CSS / key re-dispatch | R9 / R10 | Not touched: this task adds no widget, vim `"` prefix is consumed inside the keymap and `return True`, no re-dispatch |
| Logging | R12 + lazy log `%` | Compliant: `log.debug("clipboard copy unavailable: %s", exc)` |


## VIII. Risk List and Rollback Paths


| # | Risk | Impact | Mitigation | Rollback |
|---|---|---|---|---|
| 1 | pyperclip untyped → pyright strict reports missing-stubs | gating blocked | `typings/pyperclip/__init__.pyi` local stub (pyright default stubPath is `typings/`); verified at wave-1 acceptance | delete stub and revert `clipboard.py`'s import (no runtime coupling) |
| 2 | Linux without xclip/xsel/wl-clipboard backend → `PyperclipException` | paste/copy fails | service layer precisely catches and degrades, returns `False`/`None` + debug log; keymap/action layer falls back to internal register; group A cases anchor | behavior degenerates to pre-launch state (pure internal register), no code rollback needed |
| 3 | cc (`_linewise_op:557`) and c-gg (`_resolve_gg:587`) currently **do not write** the register, inconsistent with `cw` (:818-821 writes) | this modification must also write them (otherwise cc/c-gg do not mirror clipboard, behavior splits) | in-plan explicit behavior fix (§IX.3), group B `test_linewise_cc_writes_register_and_mirrors` anchors the new behavior | separately revert those two landing points to restore old behavior, rest unaffected |
| 4 | visual `x` shares a branch with `d` (:269), will mirror clipboard along with d | slightly wider than the literal "y/d/c sync" scope | semantically visual x is a delete into unnamed, syncing along with d is self-consistent; confirm at review (§IX.2) | N/A (no separate switch; if review rejects, visual x branch separately reverts to not mirror) |
| 5 | p/P reading system clipboard each loop causes count-paste inconsistency or perf waste | wrong behavior | design already avoids: `_prime_paste` reads once at command entry, loop only reads internal register; group B case asserts call count exactly 1 | — |
| 6 | tests pollute the real system clipboard | dev experience | all tests monkeypatch the service entry, zero real clipboard access | — |
| 7 | PyInstaller frozen build missing pyperclip (expected not) | packaged artifact degrades | §step 3 packaging verification note; all backends in `pyperclip/__init__.py`, static import collectible | spec `hiddenimports` appends `"pyperclip"` line |
| 8 | pending lifecycle after `"a` with inserted motion (`"aw`) differs subtly from vim | edge-behavior deviation | group B `test_quote_then_motion_keeps_register_for_next_operator` freezes this project's semantics (`"a` persists to next y/d/c/p/P), doc describes truthfully | — |
| 9 | pyperclip hard dependency conflicts with existing lock/build environment | build | venv empirically verified 1.11.0 usable; `dependencies` lower bound 1.8.2 is lenient | revert one line in pyproject |


**Overall rollback path**: functionality consists of three independently acceptable waves; if any wave fails,

`git revert` / `git restore` the corresponding files (wave-1: pyproject + 3 new files;

wave-2: buffer/vim/test; wave-3: actions/manual/test), with no half-finished coupling between them

(waves depend one-directionally; revert wave-3 → wave-2 → wave-1 first). Before merge all gates

(pyright + pytest + 22 architecture guards) are blocking lines.


## IX. Differences from Given Research Facts / Deviation Log (key review confirmation items)


1. **Acceptance command cwd**: measured that under the main repo cwd `import yate` points to the main repo, only under the worktree-root cwd does it point to the worktree — not a factual error, but all acceptance commands must first `Set-Location`

   to the worktree root (this document's commands are all written for the worktree root).

2. **visual `x`**: in `yate/keymaps/vim.py:269` `x` shares a branch with `d` and also writes

   unnamed, will mirror the system clipboard along with d (design only mentions y/d/c). Handled per the unified rule "writing unnamed means mirror",

   treated as self-consistent behavior (risk table #4).

3. **Two existing inconsistencies (not mentioned in given facts, new research findings)**:

   `_linewise_op`'s cc (`yate/keymaps/vim.py:557`) and `_resolve_gg`'s c branch

   (:587) call `delete_selection()` then **discard the return value and do not write the register**, inconsistent with

   `_finish_operator`'s c (:818-821 writes register). Unnamed sync requires all

   c landing points to be unified; this plan writes them to the register and syncs the clipboard (behavior fix, anchored by group B cases).

4. **Manual update surface is one more than the given list**: besides `en:252-253 / 315-326` and

   `zh:238-239 / 300-311`, the vim 5.2 Editing table (`en:428-442` /

   `zh:410-425`) needs a `"{a-z}` row added and dd/yy/p/P semantics rewritten; the cheat sheet

   (`en:1397-1405` / `zh:1259-1272`) only lists key names, semantics unchanged, not modified.

5. **CHANGELOG not hand-updated**: `CHANGELOG.md:3` declares generation by `python -m tools.changelog`,

   this task does not change it (refreshed by tool after merge).

6. **paste action is currently a lambda** (`yate/actions.py:120`), modification must expand it into a named function

   (given facts did not expand this, line number noted here).

7. **`pack/yate.spec` expected zero change** (consistent with given judgment), but retain the packaging verification note and

   emergency change point (end of §step 3).


### Execution-period deviation register (2026-10-02 implementation audit, all line-number drifts / actual landing points, no design-semantics change)


8. **`_finish_operator` no longer exists**: §1.3 and step 2 landing list are based on the old structure

   (`yate/keymaps/vim.py:754-824`); at implementation the actual entry had been refactored into

   `_apply_operator` / `_apply_span` / `_resolve_find` / `_apply_text_object`

   four segments, with `op_register` passed through via `_apply_span(reg=...)` parameter. The landing semantics of the plan

   (y → `_mirror(yank_selection(named=reg))`, delete →

   `_store_deleted(delete_selection(), reg)`) are covered by a single point in `_apply_span`,

   `_resolve_find` / `_apply_text_object` / `_apply_operator` all pass through via

   `reg=`, semantics equivalent at implementation.

9. **`"` arm branch landing**: step 2 suggests `_handle_normal` insert

   `pending_register == ""` and `key == '"'` two branches before the digit branch; actual only placed

   the `pending_register == ""` branch before digit, and the `"` arm branch after

   operator-pending — otherwise `"` being swallowed first would break the `ca"` text object

   (existing case `test_ca_quote_changes_including_the_quotes` anchors). Behavior is

   compatible with the plan: `"` arms normally in non-operator-pending contexts.

10. **wave-3 manual update completed in this execution**: in the worktree, wave-1/2 code and test files

    already existed before execution started (uncommitted), but the three bilingual-manual spots still had old text; completed in this run per step 3

    (overview Note, vsc History/Clipboard table + note, vim 5.2 Editing table adds

    `"{a-z}` row and rewrites dd/yy/p/P semantics, en/zh paired).

11. **One pyright fix**: first full-gate run found

    `tests/test_vim_keymap.py:1418` unused unpacked variable `editor`

    (reportUnusedVariable); renamed to `_editor` then full-repo 0 errors.

12. **All prior artifacts re-run for audit** (not citing self-reported numbers): wave-1

    `tests/test_clipboard.py` 12 passed, wave-2

    `tests/test_vim_keymap.py + tests/test_editor_core.py` 229 passed

    1 skipped, OS clipboard smoke `os clipboard ok`; all pyright scopes 0 errors.


## X. Approval and Execution


- This document is the sole source of specification for implementation; implementation does not begin without approval (plan-before-execute §II.3).

- Deviations from this document during execution (thresholds, scope, selection) must be backfilled into §IX with empirical evidence; do not silently change the design.

- After full gating passes: backfill the plan document with real results → commit (commit message per `git-commit-message.md`,

   e.g. `feat(clipboard): sync editor registers with the system clipboard`).


### Execution Result Backfill (2026-10-02, worktree root, venv interpreter)


| Acceptance command (wave) | Measured result |
|---|---|
| wave-1 `python -m pytest tests/test_clipboard.py -q` | 12 passed (group A 5 + group C 7, prior file overall output) |
| wave-1 `python -m pyright yate/services/clipboard.py typings/` | 0 errors, 0 warnings, 0 informations |
| wave-1 OS clipboard smoke | output `os clipboard ok`, exit code 0 |
| wave-2 `python -m pytest tests/test_vim_keymap.py tests/test_editor_core.py -q` | 229 passed, 1 skipped |
| wave-2 `python -m pyright yate/editor_core/buffer.py yate/keymaps/vim.py` | 0 errors, 0 warnings, 0 informations |
| wave-3 `python -m pytest tests/` | 1518 passed, 7 skipped (~4 min 13 sec) |
| wave-3 `python -m pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations (after fixing §IX.11) |
| wave-3 `python -m pytest tests/test_architecture.py -q` | 22 passed (22 architecture guards all green, no new-edge alarm) |
| wave-3 `python -m pytest tests/test_clipboard.py tests/test_vim_keymap.py tests/test_action_table.py -q` | 157 passed |


- Packaging verification note (end of §step 3): PyInstaller not run (expected zero change,

  `yate/services/clipboard.py`'s static top-level `import pyperclip` is collectible by Analysis).

- End-to-end manual verification (real terminal vsc/vim keybindings, F1 help entry, F8 manual) not in this automated

  execution round, left for pre-merge manual spot check.

- CHANGELOG not hand-edited (tool-generated); `pack/yate.spec` not changed.


### Review and Wrap-up Backfill (2026-10-02, task-orchestration steps 5-7)


- Review conclusion: **conditional pass (minor only, no blocker/major)**. Three design decisions verified one by one

  and passed; architecture boundaries R1-R13 no violations; `_store_deleted`/`_mirror` write no empty string to the system clipboard,

  all six operator convergence points take `op_register` before `_clear_operator`, p/P count reads only once,

  all empirically verified.

- Review measured gating: full `pytest --cov --cov-fail-under=75` green (coverage 90.75%);

  `pyright yate/ tests/ tools/` 0 errors; architecture 22 passed; OS clipboard smoke

  `True 'yate-review'`; `tools.smoke_test run` 89 scenarios / 932 checks all passed

  (including clipboard_roundtrip, vim_modal_editing).

- Review two minor items fixed before wrap-up:

  1. Added 3 coverage-gap cases (`test_visual_quote_with_invalid_follower_is_swallowed` /

     `test_delete_dd_into_named_register_stays_internal` /

     `test_change_gg_into_named_register_stays_internal`, anchoring visual `"` invalid-follower

     cleanup, `"add` named path, c-gg behavior-fix branch); after fix

     `test_vim_keymap.py + test_clipboard.py` 139 passed, pyright 0 errors.

  2. `tests/test_clipboard.py` import group order (stdlib `typing` moved before third-party).

- Final gating (main agent ran personally, exit code 0): full `pytest tests/ -q --cov=yate

  --cov-fail-under=75` passed, **total coverage 90.81%**; `pyright yate/ tests/ tools/`

  **0 errors, 0 warnings, 0 informations**; total cases 1521 passed + 7 skipped

  (1518 review-measured + 3 gap-filled, all green).

- Leftover (pre-merge manual spot check): real-terminal end-to-end (vsc Ctrl+C/V bidirectional, vim `yy`/`"ayy`/

  `"ap`/`3p`, F1 help entry, F8 manual bilingual); PyInstaller frozen smoke (verify only at packaging time,

  emergency point at end of §step 3).
