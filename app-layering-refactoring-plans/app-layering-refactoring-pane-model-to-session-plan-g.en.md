# Plan G — Pane model demotion: merging pane_types.py into session.py (L1)



> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: documentation statements match code artifacts.

> Affiliation: follow-up sub-plan of the **master plan** [overview.md](overview.md) (registered in §5 index), and directly governed by

> [architecture-boundaries.md](../../rules/architecture-boundaries.md) §3.1 / §3.6 / §5 constraints.

> Type: **Code relocation + deletion** (no algorithm rewrite, no behavior change)

> Gates: `python -m pyright yate/ tests/ tools/` 0 diagnostics · `python -m pytest tests/ -q` all green ·

> `python -m pytest tests/test_architecture.py -q` 12 passed



---



## G.1 Background (Problem Statement)



`yate/editor_view/pane_types.py` (155 lines) lives in the **L2 component layer**, but what it holds is not "type definitions" but

**pane model and state**:



| Content | Nature |
|---|---|
| `Leaf(id, doc, states)` | Layout state: one document slot + per-document viewport state for that slot |
| `ViewState(cursor, anchor, scroll_col, scroll_row)` | Per-viewport state (no Textual dependency) |
| `Split(axis, children, sizes)` / `Node` / `Axis` | Layout tree |
| `leaves` / `find_leaf` / `replace_node` / `remove_node` / `find_axis_split` | Pure tree operations |
| `MIN_FRACTION` / `RESIZE_STEP` | Resize constants |



Two structural problems:



1. **State placed in the wrong layer**. Per the [architecture-boundaries.md](../../rules/architecture-boundaries.md) §5 self-check table

   "**State belongs in the correct layer**: document / tab / search → `EditorSession`", but the pane tree state is neither in `EditorSession`,

   nor in any L1 model — it is hung under the L2 widget package. The reason it "looks like a type layer" is precisely that it was

   **extracted to be shared**, not because it is genuinely a type definition.

2. **Violates §3.1 "no shared type layer"**. `pane_types.py` is exactly the kind of "shared type layer" form prohibited by the rules;

   the §3.6 counter-example list even names it directly: "data operations (`pane_types.py`'s `find_leaf` / `replace_node`…)

   should all be functions" — indicating that this module's positioning was already flagged for cleanup when the rules were written.



Its currently **only** legitimate reason is written in the module docstring: breaking the type-level cycle `editor.py` ⇄ `panes.py`.

The proper cure for that cycle is not "create a new cross-layer shared type file" but **demote the model to L1** — L1 naturally allows

both L2 and L3 to import it, so the cycle vanishes naturally.



### Why it cannot be demoted into editor_core



`ViewState.scroll_row` / `scroll_col` are **viewport** concepts; `editor_core` is positioned as

"pure editing logic: buffer / document model / search engine (no Textual dependency)". Mixing in layout state would pollute

its purity — **this round will not touch a single line of editor_core**, which is a hard prerequisite.



### Terminology and naming (preserved, not renamed)



`Leaf` / `Split` / `Node` / `ViewState` **will not be renamed this time**. Reason: what this round addresses is a **location** problem,

renaming is purely cosmetic and would additionally affect `tests/test_panes.py` and the pilot cases. If in the future the vocabulary is to be aligned with vim's

`window` semantics (`Leaf` → `Window`, etc.), that should be a separate round, out of scope for this Plan.



---



## G.2 Target layering (after this round's changes)



```

L0  editor_core            Document / TextBuffer / SearchEngine          ← untouched (keep purity)

L1  session.py             EditorSession + 【pane model】(Leaf/Split/Node/ViewState/

                           Axis/tree operations/constants)               ← new home (depends only on L0)

L2  editor_view/editor.py  EditorView: `from yate.session import Leaf`

    editor_view/panes.py   PaneManager / PaneHost: `from yate.session import ...`

                           (delete deprecated re-export section)

L3  yate/editor.py         Editor: `from yate.session import Axis, Leaf`

```



Dependency graph (zero cycles):



```

editor_core ──> session.py ──> editor_view/* ──> editor.py

                  ▲

                  └── also directly imported by editor_view/panes.py, editor_view/editor.py, yate/editor.py

```



`yate/session.py` adds only the dependencies `from dataclasses import dataclass, field` and

`from yate.editor_core.buffer import Pos` (both already L0, and `Document` is already in the file).



> **Key point**: The `EditorSession` **class itself is unchanged**. Window layout is not owned by the session (still owned by

> `PaneManager`, composed by `Editor`), this Plan only places the "UI-free pane model" in the same module as `EditorSession`

> — the module docstring will make this relationship clear to avoid readers mistakenly thinking the session manages panes.



---



## G.3 Deliverables



| File | Action | Content |
|---|---|---|
| `yate/editor_view/pane_types.py` | **Delete** | all 155 lines migrated into `session.py` |
| `yate/session.py` | **Receive** | new "pane tree model" section: `Axis` / `MIN_FRACTION` / `RESIZE_STEP` / `ViewState` / `Leaf` / `Split` / `Node` / 5 pure functions / `_normalized`; add a paragraph to the module docstring; augment top-level imports |
| `yate/editor_view/panes.py` | **Change imports + delete re-exports** | change import source to `yate.session`; delete the "backward compatibility" section at lines 54–65 and `__all__`, or narrow it to only `PaneManager` / `PaneHost` |
| `yate/editor_view/editor.py` | **Change import** | line 26 `from .pane_types import Leaf` → `from yate.session import Leaf` |
| `yate/editor.py` | **Change import** | line 48 `from yate.editor_view.pane_types import Axis, Leaf` → `from yate.session import Axis, Leaf` |
| `tests/test_panes.py` | **Change import** | move from the deprecated path `yate.editor_view.panes` to `from yate.session import ...` |
| `tests/test_app_textual.py` | **Change import** | lines 29–30 migrate similarly (aliases `PaneSplit` / `pane_leaves` preserved) |



**Unchanged**: the `PaneManager` / `PaneHost` behavior and signatures in `yate/editor_view/panes.py`,

the `EditorSession` behavior and signature in `yate/session.py`, and any rendering / render order / message text.



---



## G.4 Execution steps



> The order is deliberately arranged as "land the new home first → then switch consumers → finally delete the old file", **so that at no intermediate step does a transient appear where

> "the file is deleted but references are not yet updated"** (each step committed individually can import successfully).



### G.4.1 Step 1: session.py receives the model (pure relocation)



Append a section at the end of `yate/session.py` (after `_notify_closed`, or before `EditorSession` — either works;

placing it at the **end of the file** is recommended to preserve reading continuity of `EditorSession`):



```python

# ============================================================== 窗格树模型

# 无 UI 的窗口布局模型：一个 Leaf 是一个绑定 Document 的编辑器窗口槽位，

# Split 是其水平/垂直组合。它们与 EditorSession 同属 L1（只依赖 editor_core），

# 因此 L2 的 editor_view/editor.py 与 editor_view/panes.py 都能直接 import，

# 无需中间类型层（原 editor_view/pane_types.py）。窗口布局本身仍由 Editor

# （L3）组装、PaneManager（L2）持有——EditorSession 不感知窗格。



#: Split axis: ``horizontal`` stacks top/bottom (:split), ``vertical`` puts

#: windows side by side (:vsplit).

Axis = Literal["horizontal", "vertical"]



#: Smallest share of a split any one pane may hold while resizing.

MIN_FRACTION = 0.12



#: Fraction transferred per ``ctrl+w +/-/< />`` keypress.

RESIZE_STEP = 0.08





@dataclass

class ViewState:

    """Per-(leaf, document) view: independent cursor, anchor and scroll."""



    cursor: Pos = (0, 0)

    anchor: Optional[Pos] = None

    scroll_col: int = 0

    scroll_row: int = 0





@dataclass

class Leaf:

    """One editor window bound to a document."""

    ...  # 原 pane_types.py 第 43-63 行原样



@dataclass

class Split:

    """A horizontal/vertical arrangement; ``sizes`` sum to 1.0."""

    ...  # 原 pane_types.py 第 67-72 行原样



Node = Union[Leaf, Split]





def leaves(node: Node) -> list[Leaf]:

    ...  # 原 pane_types.py 第 81-155 行原样（含 find_leaf / replace_node /

         # remove_node / find_axis_split / _normalized）

```



Top-level import changes:



```python

from dataclasses import dataclass, field          # 新增

from typing import Callable, Literal, Optional, Union   # Literal/Union 新增



from yate.editor_core.buffer import Pos           # 新增

```



docstring changes (`session.py` lines 1-12): **add, don't remove** — preserve the existing "UI free /

knows nothing about panes…" meaning (referring to the EditorSession class), append at the end:



```

The module also carries the UI-free *window* model (``Leaf`` / ``Split`` /

``ViewState`` and the tree operations from the deleted ``pane_types`` module):

one ``Leaf`` is a document slot plus its per-document viewport state.  It lives

here because it is L1 state with L0-only dependencies, shared by ``EditorView``

and ``PaneManager`` without an intermediate type-only module.  ``EditorSession``

itself stays pane-agnostic: the window layout is owned by ``PaneManager`` (L2)

and composed by ``Editor`` (L3).

```



### G.4.2 Step 2: switch the 4 consumer imports



| File | Old | New |
|---|---|---|
| `yate/editor_view/editor.py:26` | `from .pane_types import Leaf` | `from yate.session import Leaf` |
| `yate/editor_view/panes.py:39-52` | `from yate.editor_view.pane_types import (...)` | `from yate.session import (...)` (symbol list unchanged) |
| `yate/editor.py:48` | `from yate.editor_view.pane_types import Axis, Leaf` | `from yate.session import Axis, Leaf` |
| `tests/test_panes.py:18-26` | `from yate.editor_view.panes import (MIN_FRACTION, Leaf, PaneManager, Split, find_axis_split, leaves)` + `from yate.session import EditorSession` | split into `from yate.session import (EditorSession, Leaf, MIN_FRACTION, Split, find_axis_split, leaves)` + `from yate.editor_view.panes import PaneManager` |
| `tests/test_app_textual.py:29-30` | `from yate.editor_view.panes import Split as PaneSplit` / `leaves as pane_leaves` | `from yate.session import Split as PaneSplit` / `from yate.session import leaves as pane_leaves` |



> The imports in `yate/editor_view/panes.py` must be reordered per repo style: `yate.editor_view.editor` /

> `yate.session` belong to the same group; place `from yate.session import ...` within that group (the existing file already uses

> the absolute-path style `from yate.editor_view.editor import EditorView`; keep consistent).



### G.4.3 Step 3: delete the deprecated re-exports in panes.py



```python

# 删除前（panes.py 第 54-65 行）

# Re-export for backward compatibility -- external code imports from panes.

# DEPRECATED: prefer ``from yate.editor_view.pane_types import Axis, Leaf, ...``

# These re-exports may be removed in a future version.

__all__ = [

    "Axis", "Leaf", "Node", "Split", "ViewState",

    "PaneManager", "PaneHost",

]

```



```python

# 删除后：要么整段消失，要么收窄为

__all__ = ["PaneManager", "PaneHost"]

```



> **Trade-off**: `PaneManager` / `PaneHost` in `__all__` are symbols native to this module; keeping `__all__` is harmless.

> If kept, note that it no longer serves as a "compatibility entry point", so the comment must be deleted (to avoid implying a deprecated layer still exists).

> Recommendation: **delete the whole section** (clean enough); the gates will prove there are no missed reference points.



### G.4.4 Step 4: delete yate/editor_view/pane_types.py



Before deleting, confirm no residual references repo-wide:



```powershell

rg -n "pane_types" yate tests tools

# 期望：0 命中（本 Plan 文档本身除外）

```



### G.4.5 Step 5: backfill documentation (committed with the code)



| Document | Change |
|---|---|
| [architecture-boundaries.md](../../rules/architecture-boundaries.md) §1 L1 row | `yate/session.py (EditorSession)` → `(EditorSession + pane tree model: Leaf/Split/ViewState/tree operations)` |
| Same, §2 responsibility table L1 row | add "pane state model (UI-free)" to "what it may do"; keep "must not import editor_view, must not touch Textual" in "what it must not do" |
| Same, §3.6 | counter-example "(pane_types.py's find_leaf / replace_node…)" → "(session.py's find_leaf / replace_node…)" |
| Same, §6 | if a new guard is added per G.6.3, sync the test count and description |
| [overview.md](overview.md) §2 module list | remove the pane_types.py entry; add "+ pane tree model" to the session.py entry |
| Same, §4 freeze list | the "sole new cycle-breaker" wording for PaneRegistry stays unchanged (this Plan does not touch it) |
| [app-layering-refactoring-widget-selfhold-plan-b.md](app-layering-refactoring-widget-selfhold-plan-b.md) §B.2 | change the migration target of the pane_types.py row to session.py (preserve historical note: originally editor_view/pane_types.py) |
| [../split-panes-plan.md](../split-panes-plan.md) implementation-status section | update the pane_types.py path to session.py, or append "(2026-09-23 Plan G: demoted to session.py)" |
| `yate/resources/changelog.zh.md` / `.en.md` | append an internal layering entry per project convention (if this round is released together with the CHANGELOG) |



---



## G.5 Design trade-offs and rejected alternatives



| Option | Verdict | Reason |
|---|---|---|
| **Merge into session.py (this Plan)** | ✅ Adopted | eliminates two entry points at once (pane_types.py + panes.py re-exports); L1 co-located with EditorSession, so the rule "state belongs in the correct layer" can be cited directly; no new layer-level file added |
| Create new yate/panes.py (L1) | ❌ No | shifts the problem from "a type layer in L2" to "two parallel state entry points in L1", and "why pane state is not in session" still needs explaining; don't split what one file can solve |
| Merge into editor_core | ❌ No | ViewState.scroll_* are viewport concepts and would pollute editor_core's purity (explicitly required by the user, and conflicts with README/rule definitions) |
| Merge into editor_view/panes.py | ❌ No | pushes the type-level cycle back to the source level; and R6 forbids TYPE_CHECKING, so editor.py could not obtain Leaf without importing panes |
| Keep as-is + only delete re-exports | ❌ No | treats the symptom: pane_types.py would still carry state duties in L2 |
| Rename Leaf to Window at the same time | ⏸ Deferred | purely cosmetic, wide blast radius (tests + pilot + docs); a separate round |



### Explicit boundaries (not done in this Plan)



- Do not touch any method/attribute of EditorSession (the pane tree is **not** injected into the session);

- Do not touch the structural operations and sync logic of PaneManager / PaneHost (capture_active / apply_doc etc. stay in L2);

- Do not touch PaneRegistry (R2 freeze allowlist);

- Do not touch any file in editor_core;

- Do not introduce new files, new Protocol, or TYPE_CHECKING.



---



## G.6 Acceptance and gates



### G.6.1 Hard gates (all green required to complete)



```powershell

python -m pyright yate/ tests/ tools/      # 0 errors, 0 warnings, 0 informations

python -m pytest tests/ -q                 # 全绿

python -m pytest tests/test_architecture.py -q   # 12 passed（R1-R11 + 命名守卫）

python -m pytest tests/test_panes.py -q    # 窗格模型单测全绿

python -m yate --diag                      # 报告正常

python -m yate --version                   # 正常

```



### G.6.2 Manual assertions (relocation does not change behavior)



- `diff` semantic equivalence: the new section in session.py and the deleted pane_types.py are **byte-for-byte identical** (only docstring/comments

  may be augmented), comparable via `git show HEAD:yate/editor_view/pane_types.py` against the new section;

- `rg -n "pane_types" yate tests tools` → **0 hits**;

- `rg -n "TYPE_CHECKING" yate tests tools` → **0 hits** (R6 not regressed);

- import direction spot check: `python -c "import yate.session, yate.editor_view.panes, yate.editor_view.editor, yate.editor"` no error;

- reverse dependency spot check: `rg -n "yate.editor_view" yate/session.py` → **0 hits** (R4 not regressed).



### G.6.3 Optional: add an architecture guard (recommended)



`tests/test_architecture.py` currently does not guard "which layer the model belongs to". This Plan can conveniently add a low-cost test case

to prevent someone in the future from moving `Leaf` / `ViewState` back into L2:



```python

def test_pane_model_lives_in_l1_session() -> None:

    """The pane tree model is L1 state, not a widget-package type layer:

    ``session.py`` owns it; ``editor_view`` imports it, never re-exports it."""

    source = (YATE / "session.py").read_text(encoding="utf-8")

    for name in ("class Leaf", "class Split", "class ViewState", "def find_leaf"):

        assert name in source, name

    assert not (YATE / "editor_view" / "pane_types.py").exists()

    panes = (YATE / "editor_view" / "panes.py").read_text(encoding="utf-8")

    assert "backward compatibility" not in panes

```



> If adopted, the test count in rules §6 goes from 12 → 13, and the count description in [Plan E](app-layering-refactoring-tests-tools-plan-e.md) must be synced.



### G.6.4 Smoke (regression guard for behavior)



Panes are the only relevant feature area this round; just run the pane-related scenarios in the smoke test (if `tools/smoke_test/scenarios/panes.py`

does not cover everything, at least verify manually):



- after `:split` / `:vsplit` the two panes have identical content and independent cursors/scroll;

- two panes on the same document: edit on one side, the other follows content in real time (`ui_refresh` linkage);

- `ctrl+w` chords: `s` / `v` / `q` / `o` / `h j k l` / `+ - < >` / `=`;

- `:only` / `:bd` (leaf correctly rebinds after multiple panes share a document);

- host-less path: `tests/test_panes.py` fully green (the structural-operation path that bypasses widgets).



---



## G.7 Risks and mitigations



| Risk | Level | Mitigation |
|---|---|---|
| Missed reference point causing import error | Low | only 6 references repo-wide (verified); G.6.2's rg assertion is the backstop |
| session.py's responsibilities widen, misread as "session manages panes" | Medium | module docstring explicitly states the boundary (G.4.1); EditorSession class unchanged; G.6.3 guard prevents regression |
| Circular import reappears at new location | Low | session.py depends only on editor_core (already guarded by R4); import chain is one-directional |
| pyright produces diagnostics due to newly added Union / Literal imports | Low | `Node = Union[Leaf, Split]` is the existing idiom, relocated as-is; pyright strict gate verifies |
| Visible symbols change after deleting `__all__` in panes.py | Low | no caller of `from yate.editor_view.panes import <model symbol>` remains repo-wide (migrated together in G.4.2); `__all__` only affects `import *`, which is unused in the repo |
| Documentation drift | Medium | G.4.5 committed with the code; rules changes are mandatory (rule §7) |



---



## G.8 Definition of Done (DoD)



- [x] `yate/editor_view/pane_types.py` deleted; `session.py` contains the complete pane model;

- [x] all 4 source references + 2 test references migrated, no deprecated re-export residue;

- [x] `rg -n "pane_types" yate tests tools` → 0;

- [x] pyright 0 diagnostics / pytest all green / test_architecture.py all pass;

- [x] `architecture-boundaries.md`, this directory's README §2, `plan_B` §B.2, `split-panes-plan.md` backfilled;

- [x] (G.6.3 adopted) new guard test `test_pane_model_lives_in_l1_session` added and passing,

  rules §6 and [Plan E](app-layering-refactoring-tests-tools-plan-e.md) count synced (12 → 13);

- [x] CHANGELOG: the repo CHANGELOG is auto-generated by `tools.changelog` (file header states

  *do not edit by hand*), this round does not append manually; entries are generated with commit messages.



---



## G.9 Implementation log (measured 2026-09-23)



| Scope | Result |
|---|---|
| `yate/editor_view/pane_types.py` | ✅ Deleted (all 155 lines migrated into `yate/session.py`; the relocated section is byte-for-byte equivalent to the original: after normalizing newlines `segment_equal=True`) |
| `yate/session.py` | 161 → 281 lines (non-blank-line basis): EditorSession class unchanged, new pane tree model section 120 lines (2026-09-28 check: measured 297 lines, including later increments such as R12's tracing introduction) |
| Consumer imports | ✅ `editor_view/editor.py` / `editor_view/panes.py` / `editor.py` / `tests/test_panes.py` / `tests/test_app_textual.py` all changed to `yate.session` |
| Deprecated re-exports | ✅ the `backward compatibility` section and `__all__` in panes.py deleted (no residual callers of model symbols repo-wide) |
| pyright | ✅ `python -m pyright yate/ tests/ tools/` → 0 errors, 0 warnings, 0 informations |
| pytest | ✅ `python -m pytest tests/ -q` exit 0 all green; `test_architecture.py` + `test_panes.py` = 25 passed (architecture guard 12 → 13) (2026-09-28 check: 20 + 15 = 35 passed) |
| Smoke | ✅ `python -m tools.smoke_test run --fail-only` → 86/86 scenarios, 889/889 checks (100%, exit 0, 68.61s) (2026-09-28 check: 89/89 scenarios, 932/932 checks, exit 0, 94.59s) |
| `--diag` / `--version` | ✅ normal |



### Deviations from the plan (measured basis)



| # | Item | Disposition |
|---|---|---|
| 1 | G.6.2 requires `rg -n "pane_types" yate tests tools` → 0 hits, but the docstring specified in G.4.1 and the guard assertion in G.6.3 themselves contain the literal `pane_types` | preserve the historical note and guard assertion; actual `pane_types` hits: 2 places (`yate/session.py` L14 docstring, L207 section comment — both historical notes) + 2 places (`tests/test_architecture.py` L31 docstring, L307 assertion). No import or code reference exists in `yate/` / `tests/` / `tools/` |
| 2 | symbol order within parentheses in tests/test_panes.py | adopted the repo isort style "constants → classes → functions" (`MIN_FRACTION, EditorSession, Leaf, Split, find_axis_split, leaves`), slightly different from the alphabetical order in the G.4.2 snippet; the symbol set is identical |
| 3 | CHANGELOG entry in G.4.5 | not appended: CHANGELOG is an auto-generated file |
| 4 | existing line counts in README §1 (`editor.py` 1245, `commands.py` 203) disagree with measured values | backfilled per measurement (`editor.py` 1274, `commands.py` 207); the discrepancy was not caused by this round (it was already so on HEAD; the original values were stale snapshots from Plans A–F) |
