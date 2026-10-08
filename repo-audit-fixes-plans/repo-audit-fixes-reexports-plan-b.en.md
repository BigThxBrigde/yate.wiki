# Sub-plan plan-e: re-export documentation exceptions and editor_lsp targeted convergence (A1)



> Belongs to wave: **wave-2** (no file overlap with keyproto-plan-b, can run in parallel; both executed by the main agent).

> Executor: **main agent** (modifies `yate/` product source code).

> Source: review A1; selection rationale main plan §四.1 (route (b') adopted, comprehensive ban rejected).



## 一、Inputs



- The five L0 leaf-package `__init__.py` re-exports (`editor_core/__init__.py:12-27`, `editor_lsp/__init__.py:18-36`, `editor_syntax/__init__.py:25-49`, `editor_term/__init__.py:9-21`, `keymaps/__init__.py:11-29`) coexist with rule §三.5 "no re-export", two approaches running in parallel;

- The only substantive laziness violation: `import yate.editor_lsp` transitively loads the 818-line `manager.py`;

- Consumer-side measurement (`from yate.editor_lsp import LspManager`, etc., 8 places that need to be changed to submodule paths):

  `yate/services/extensions.py:41`, `yate/lsp_sync.py:21`, `yate/editor_view/statusbar.py:20`, `yate/editor_view/editor.py:22`, `yate/editor.py:35`, `yate/document_flows.py:28`, `yate/completion.py:21`, `tests/test_lsp.py:21`;

- Plugin API contract: `yate/docs/extensions.en.md:307` / `extensions.zh.md:281` explicitly exemplify `from yate.editor_syntax import LangSpec` — re-export is a publicly documented API surface.



## 二、Exclusive file list



1. `yate/editor_lsp/__init__.py` (remove the `LspManager` re-export, keep the lightweight client symbols, docstring notes the exception)

2. `yate/editor_core/__init__.py`, `yate/editor_syntax/__init__.py`, `yate/editor_term/__init__.py`, `yate/keymaps/__init__.py` (only add one line of exception note to each docstring; re-exports unchanged)

3. 7 consumer-side places changed to submodule imports: `yate/services/extensions.py:41`, `yate/lsp_sync.py:21`, `yate/editor_view/statusbar.py:20`, `yate/editor_view/editor.py:22`, `yate/editor.py:35`, `yate/document_flows.py:28`, `yate/completion.py:21` (changed to `from yate.editor_lsp.manager import LspManager`)

4. `tests/test_lsp.py:21` (same as above)

5. `tests/test_architecture.py` (add a guard test case, see §四)

6. `.trae/rules/architecture-boundaries.md` §三.5 (three-tier wording revision)



## 三、Specific modifications



### 3.1 editor_lsp/__init__.py



- Remove `from yate.editor_lsp.manager import LspManager` and `"LspManager"` from `__all__`;

- Append an exception-note paragraph to the docstring: "The package root re-exports the lightweight client data types

  (public API shared with extensions); the heavyweight `LspManager` deliberately lives

  only in `yate.editor_lsp.manager` so importing the package root stays cheap. This is

  the documented exception to the lazy-`__init__` rule (architecture-boundaries §三.5)."



### 3.2 docstrings of the other four packages



Each adds one line (wording adjusted to the package context): "The re-exports below are the documented public API

exception (architecture-boundaries §三.5): pure-leaf packages may re-export their

public surface; UI/service packages may not."



### 3.3 rule §三.5 revision



Original text: "Package `__init__.py` stays lazy: do not re-export submodule symbols, to avoid `import yate.X` transitively loading the whole layer."

Changed to a three-tier wording:

1. Package `__init__.py` is lazy by default: do not re-export submodule symbols, to avoid `import yate.X` transitively loading the whole layer;

2. UI / service packages (`editor_view` / `services`) are forbidden from re-exporting (codifying the existing convention; `editor_view/__init__.py:23-26`, `services/__init__.py:3-7` serve as exemplars);

3. Pure L0 leaf packages (`editor_core` / `editor_syntax` / `editor_term` / `keymaps`) are permitted **limited** re-export as a plugin public API surface, and **heavyweight implementation modules** (such as `editor_lsp.manager`) must not enter the package root — the exception must be noted in each package's `__init__.py` docstring (decided in the 2026-10 review A1, route b').



Register in sync: R2 unaffected, R clauses unchanged; `python-coding-style.md` requires no co-change.



## 四、New tests and verification plan



`tests/test_architecture.py` adds guard test cases:



1. `test_editor_lsp_package_root_is_light`

   - Precondition: none (AST static scan, consistent in style with the existing `test_no_type_checking`);

   - act: AST-parse the import statements of `yate/editor_lsp/__init__.py`;

   - assertion: there must be no `from yate.editor_lsp.manager import ...` (or `import yate.editor_lsp.manager`) — proving the package root no longer transitively loads the 818-line implementation module; guards the R-unrelated item: §三.5 tier 3 "heavyweight modules must not enter the package root".

2. `test_leaf_package_reexports_carry_exception_note`

   - Precondition: none;

   - act: read the text of the five packages' `__init__.py`;

   - assertion: packages containing re-exports must all have an exception note containing "§三.5" or "architecture-boundaries" in their docstring — preventing future new re-export packages from omitting the exception explanation (keeping rule and implementation from diverging again).



Verification commands (exit code 0):



```powershell

.venv\Scripts\python.exe -c "import yate.editor_lsp, sys; assert 'yate.editor_lsp.manager' not in sys.modules; print('lazy ok')"

.venv\Scripts\python.exe -m pytest tests/test_architecture.py tests/test_lsp.py tests/test_extensions.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

```



Negative drill: temporarily re-add the manager import in `editor_lsp/__init__.py`, confirm the two new cases + the import probe fail, then revert.



## 五、Risks and rollback



- Risk: plugin/user code that directly does `from yate.editor_lsp import LspManager` will break — the registration channel facing plugins is `api.lsp` (`LspExtensionBridge`), and `LspManager` is a host-internal type, so the blast radius is negligible; add a developer-facing changelog entry (summarized in wave-6).

- Rollback: single-commit revert (including the rule text), no data migration.
