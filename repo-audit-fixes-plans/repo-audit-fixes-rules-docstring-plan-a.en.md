# Sub-plan plan-a: Rule and docstring revisions (A3 / A11 / A18 / A20 registration)

> Wave: **wave-1** (non-overlapping with the tests-guard / changelog-zh / assets sub-plan files; can run in parallel).

> Executor: **main agent** (involves the authoritative `.trae/rules/` rules and `yate/` source docstrings).

> Source: reviews A3 / A11 / A18 / A20; investigation facts F3, F5 (see main plan §一).



## 一、Inputs

- A3: `yate/registries.py:5-6` docstring claims "live in their own leaf module (below `keymaps` ...)", but `registries.py:19` does `from yate.keymaps.base import ActionContext`, and `keymaps/base.py:17` imports `yate.session` — registries actually sits above keymaps. (The half-line about session.py is a false positive in the review — **no change**, see main plan F3.)

- A11: 8 files exceed the 800-line threshold and the rules lack an exemption list and a split-criteria standard; measured line counts follow F5 (regex_backend 1225 / vim 1107 / diffview 1035 / config 924 / editor 907 / buffer 871 / emulator 856 / manager 818).

- A18: New L3 flow-module integration steps are undocumented (editor.py 30 class attribute declarations + `OverlayFlows` 16-parameter manual injection).

- A20: editor.py at 907 lines is critically over the limit; `editor.py:769-840` is the `:set` backend setter (~70 lines, partly consolidated in wave-4 plan-d).



## 二、Exclusive file list (this sub-plan changes only these)

1. `yate/registries.py` (docstring, the module docstring at lines 1-12)

2. `.trae/rules/architecture-boundaries.md` (§一 L1 description, new §二.5 or §三.7 clause "file size threshold handling", new L3 flow-module integration checklist entry)



## 三、Specific changes

### 3.1 A3 — registries.py docstring describes the layering faithfully

Change `registries.py:5-6`: replace "They live in their own leaf module (below `keymaps` and below `yate.editor`) ..." with a faithful description — registries is an L1 container that depends on `yate.keymaps.base` (`ActionContext`), `keymaps.base` which sits above `yate.session`, and `yate.logs`; make clear "above `keymaps.base` (which imports `yate.session`), below `actions.py` / `commands.py` / `editor.py`". Do not move `ActionContext` (review option ① sinking the true leaf is a structural change; this round takes the lowest-cost option ②, reasoning: `ActionContext` depends on `EditorSession`/`KeyUi`, and sinking it would require moving `KeyUi` too, dragging the entire keymaps chain, with the only benefit being docstring wording).



### 3.2 A11 — rules add a "file size threshold handling" clause

In `.trae/rules/architecture-boundaries.md` §二 (after the layering-responsibility table) add a subsection with the following content:

- Threshold: a single file > 800 lines triggers a handling review;

- Split criteria: multi-responsibility mixed files must be split (criterion: the module docstring cannot be summarized in one sentence, or contains ≥2 mutually unreferenced responsibility blocks); single-responsibility long files may be registered as exempt;

- Exemption list (registered = compliant; line counts must be updated in sync when modified): `editor_syntax/regex_backend.py` (LangSpec data table and tokenizer in one unit, split as a separate project), `keymaps/vim.py` (motion/operator/text-object single key-mapping domain), `editor_view/diffview.py` (single-responsibility diff rendering pipeline), `config.py` (re-reviewed after wave-4 plan-d split), `editor.py` (constructor factory ~300 lines + `:set` setter, re-reviewed in wave-4), `editor_core/buffer.py`, `editor_term/emulator.py` (single-responsibility VT state machine), `editor_lsp/manager.py` (single-responsibility LSP client);

- Negative list: `logs.py` is explicitly not split (three services cohesive, argued in its docstring).



### 3.3 A18 — L3 flow-module integration checklist

In the same new subsection add a "new L3 flow-module integration checklist" (keep explicit injection, do not build a shared context type):

1. Module naming `*_flows.py` / class name `*Flows` (name `lsp_sync`-style classes by verb);

2. `editor.py` declares class attributes (type annotation + `None` initial value);

3. Construct inside the corresponding `_build_*` factory, injecting concrete collaborators and callbacks (do not hold an App handle; guarded by `test_flow_modules_hold_no_app_handle`);

4. Update the assembly-order comment in `editor.py`'s `Editor.__init__`;

5. If `editor_view` imports are needed, register them in `tests/test_architecture.py`'s `UI_FROZEN_FILES`;

6. Sync the rule §一 L3 checklist with this checklist.



### 3.4 A20 — exemption registration

A20 is merged into the 3.2 exemption-list entry (the `editor.py` line, noted "re-check line count after wave-4 plan-d lands; if still >800 keep the exemption").



## 四、Test and verification plan

This sub-plan is a docstring / rule-text change with no behavioral change, so no tests are added. Guard regression: the 22 cases in `tests/test_architecture.py` stay green.

Verification goals and commands (exit code 0):

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/test_registries.py -q

```

Manual verification: read through the revised `architecture-boundaries.md` and confirm there is no text referencing the §一 L1 checklist that is out of sync, apart from A1 (wave-2 plan-e will change §三.5).



## 五、Risks and rollback

- Risk: rule text and later waves (plan-e changes §三.5, plan-g changes §一/R11) modify the same file consecutively, producing merge conflicts — but with the same executor running waves serially, there is no actual conflict.

- Rollback: single-commit revert; restoring the docstring to the original text has no effect on behavior.
