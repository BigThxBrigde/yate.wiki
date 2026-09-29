# Plan G — Pane-Model Sink: `pane_types.py` Merged into `session.py` (L1)

> Status: ✅ **Completed** (landed 2026-09-23) · Prerequisite: [Plan A](app-layering-refactoring-leaf-models-plan-a.md)–[Plan F](app-layering-refactoring-gate-docs-plan-f.md) all complete
> Attribution: a follow-up sub-plan of the master plan [overview.md](overview.md) (registered in the §5 index), and directly constrained by
> [architecture-boundaries.md](../../rules/architecture-boundaries.md) §3.1 / §3.6 / §5.
> Type: **code moves + deletions** (no algorithm rewrites, no behavior changes)
> Gates: `python -m pyright yate/ tests/ tools/` 0 diagnostics · `python -m pytest tests/ -q` all green ·
> `python -m pytest tests/test_architecture.py -q` 12 passed

---

## G.1 Background (Problem Statement)

`yate/editor_view/pane_types.py` (155 lines) sits in the **L2 widget layer**, but what it carries is not "type
definitions" — it is **pane model and state**:

| Content | Nature |
|---|---|
| `Leaf(id, doc, states)` | Layout state: one document slot + that slot's per-document viewport state |
| `ViewState(cursor, anchor, scroll_col, scroll_row)` | Per-viewport state (no Textual dependency) |
| `Split(axis, children, sizes)` / `Node` / `Axis` | Layout tree |
| `leaves` / `find_leaf` / `replace_node` / `remove_node` / `find_axis_split` | Pure tree operations |
| `MIN_FRACTION` / `RESIZE_STEP` | Resize constants |

Two structural problems:

1. **State in the wrong layer**. Per the [architecture-boundaries.md](../../rules/architecture-boundaries.md) §5 self-check
   table's "**state lives in the right layer**: documents / tabs / search → `EditorSession`", the pane tree state is
   neither in `EditorSession` nor in any L1 model, but hung in L2's widget package. It "looks like a type layer" precisely
   because it was **extracted for sharing**, not because it truly is a type definition.
2. **Violates §3.1 "no 'shared type layer'"**. `pane_types.py` is exactly the "shared type layer" form the rule forbids;
   the §3.6 counterexample list even names it directly: "data operations (`pane_types.py`'s `find_leaf` /
   `replace_node`…) must be functions" — showing the module's placement was already flagged for action when the rules
   were written.

Its currently **sole** legitimate justification is written in the module docstring: breaking the type-level cycle between
`editor.py` ⇄ `panes.py`. But the root cure for that cycle is not "creating a new cross-layer shared type file" — it is
**sinking the model into L1** — L1 is naturally importable by both L2 and L3, and the cycle disappears on its own.

### Why it cannot sink into `editor_core`

`ViewState.scroll_row` / `scroll_col` are **viewport** concepts; `editor_core`'s positioning is
"pure editing logic: buffer / document model / search engine (no Textual dependencies)". Mixing layout state in would
pollute its purity — **this round touches not a single line of `editor_core`**; that is a hard premise.

### Terminology and Naming (kept, no renames)

`Leaf` / `Split` / `Node` / `ViewState` are **not renamed this time**. Rationale: what this round solves is a
**placement** problem; renaming is purely cosmetic and would additionally ripple into `tests/test_panes.py` and the
pilot cases. If the vocabulary is ever to be aligned with vim's `window` semantics (`Leaf` → `Window`, etc.), that is a
separate round, out of scope for this Plan.

---

## G.2 Target Layering (after this round's changes)

```
L0  editor_core            Document / TextBuffer / SearchEngine          ← untouched (purity kept)
L1  session.py             EditorSession + 【pane model】(Leaf/Split/Node/ViewState/
                           Axis/tree ops/constants)                       ← new home (depends on L0 only)
L2  editor_view/editor.py  EditorView: `from yate.session import Leaf`
    editor_view/panes.py   PaneManager / PaneHost: `from yate.session import ...`
                           (deprecated re-export section deleted)
L3  yate/editor.py         Editor: `from yate.session import Axis, Leaf`
```

Dependency graph (zero cycles):

```
editor_core ──> session.py ──> editor_view/* ──> editor.py
                  ▲
                  └── also imported directly by editor_view/panes.py, editor_view/editor.py, yate/editor.py
```

`yate/session.py` gains only two new dependencies: `from dataclasses import dataclass, field` and
`from yate.editor_core.buffer import Pos` (both already L0, and `Document` is already in the file).

> **Key point**: the `EditorSession` **class itself is untouched**. Window layout is not held by session (still held by
> `PaneManager`, composed by `Editor`); this Plan only puts the "UI-free pane model" in the **same module** as
> `EditorSession` — the module docstring will spell out this relationship to avoid readers assuming session manages panes.

---

## G.3 Deliverables

| File | Action | Content |
|---|---|---|
| `yate/editor_view/pane_types.py` | **Delete** | All 155 lines migrate into `session.py` |
| `yate/session.py` | **Receive** | New "pane tree model" section: `Axis` / `MIN_FRACTION` / `RESIZE_STEP` / `ViewState` / `Leaf` / `Split` / `Node` / 5 pure functions / `_normalized`; one docstring paragraph added; top-level imports extended |
| `yate/editor_view/panes.py` | **Change imports + drop re-exports** | Import source switched to `yate.session`; delete lines 54–65's "backward compatibility" section and `__all__`, or narrow it to just `PaneManager` / `PaneHost` |
| `yate/editor_view/editor.py` | **Change import** | Line 26 `from .pane_types import Leaf` → `from yate.session import Leaf` |
| `yate/editor.py` | **Change import** | Line 48 `from yate.editor_view.pane_types import Axis, Leaf` → `from yate.session import Axis, Leaf` |
| `tests/test_panes.py` | **Change import** | From `yate.editor_view.panes`'s deprecated path to `from yate.session import ...` |
| `tests/test_app_textual.py` | **Change import** | Lines 29–30 migrated likewise (`PaneSplit` / `pane_leaves` aliases kept) |

**Not changed**: `yate/editor_view/panes.py`'s `PaneManager` / `PaneHost` behavior and signatures,
`yate/session.py`'s `EditorSession` behavior and signatures, any rendering / render order / message wording.

---

## G.4 Execution Steps

> The order is deliberately arranged as "land the new home first → then switch consumers → finally delete the old
> file", so that **no intermediate step ever has a transient of "file deleted but references unchanged"** (each step
> alone, as a commit, imports successfully).

### G.4.1 Step 1: `session.py` receives the model (pure move)

Append a section at the end of `yate/session.py` (after `_notify_closed`, or before `EditorSession` — either works;
**end of file** is recommended to keep `EditorSession` reading continuously):

```python
# ============================================================== Pane tree model
# UI-free window layout model: a Leaf is one editor window slot bound to a
# Document, Split is its horizontal/vertical composition. They belong to L1
# along with EditorSession (editor_core-only dependencies), so both L2's
# editor_view/editor.py and editor_view/panes.py can import them directly,
# with no intermediate type layer (the former editor_view/pane_types.py).
# The window layout itself is still composed by Editor (L3) and held by
# PaneManager (L2) — EditorSession knows nothing about panes.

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
    ...  # verbatim from pane_types.py lines 43-63

@dataclass
class Split:
    """A horizontal/vertical arrangement; ``sizes`` sum to 1.0."""
    ...  # verbatim from pane_types.py lines 67-72

Node = Union[Leaf, Split]


def leaves(node: Node) -> list[Leaf]:
    ...  # verbatim from pane_types.py lines 81-155 (including find_leaf /
         # replace_node / remove_node / find_axis_split / _normalized)
```

Top-level import changes:

```python
from dataclasses import dataclass, field          # new
from typing import Callable, Literal, Optional, Union   # Literal/Union new

from yate.editor_core.buffer import Pos           # new
```

Docstring change (`session.py` lines 1-12): **additive only** — keep the meaning of the existing
"UI free / knows nothing about panes…" wording (referring to the `EditorSession` class), and append at the end:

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
| `tests/test_panes.py:18-26` | `from yate.editor_view.panes import (MIN_FRACTION, Leaf, PaneManager, Split, find_axis_split, leaves)` + `from yate.session import EditorSession` | Split into `from yate.session import (EditorSession, Leaf, MIN_FRACTION, Split, find_axis_split, leaves)` + `from yate.editor_view.panes import PaneManager` |
| `tests/test_app_textual.py:29-30` | `from yate.editor_view.panes import Split as PaneSplit` / `leaves as pane_leaves` | `from yate.session import Split as PaneSplit` / `from yate.session import leaves as pane_leaves` |

> The imports of `yate/editor_view/panes.py` need reordering per repo style: `yate.editor_view.editor` /
> `yate.session` are in the same group, with `from yate.session import ...` placed inside that group (the existing
> file already uses the absolute-path style `from yate.editor_view.editor import EditorView`; stay consistent).

### G.4.3 Step 3: delete `panes.py`'s deprecated re-exports

```python
# Before deletion (panes.py lines 54-65)
# Re-export for backward compatibility -- external code imports from panes.
# DEPRECATED: prefer ``from yate.editor_view.pane_types import Axis, Leaf, ...``
# These re-exports may be removed in a future version.
__all__ = [
    "Axis", "Leaf", "Node", "Split", "ViewState",
    "PaneManager", "PaneHost",
]
```

```python
# After deletion: either the whole block disappears, or narrow it to
__all__ = ["PaneManager", "PaneHost"]
```

> **Trade-off**: `PaneManager` / `PaneHost` in `__all__` are this module's own symbols; keeping `__all__` is harmless.
> If kept, note it no longer serves as a "compatibility entry", and the comment must be deleted (avoiding the
> impression that a deprecated layer remains). Recommendation: **delete the whole block** (clean enough); the gates
> will prove no referers were missed.

### G.4.4 Step 4: delete `yate/editor_view/pane_types.py`

Before deletion, confirm no leftover references repo-wide:

```powershell
rg -n "pane_types" yate tests tools
# Expectation: 0 hits (other than this Plan document itself)
```

### G.4.5 Step 5: doc back-fill (same batch of commits as the code)

| Document | Change |
|---|---|
| [architecture-boundaries.md](../../rules/architecture-boundaries.md) §1 L1 line | `yate/session.py (EditorSession)` → `(EditorSession + pane tree model: Leaf/Split/ViewState/tree ops)` |
| Same doc §2 responsibility table L1 row | "May do" gains "pane state model (UI-free)"; "May not do" stays `no editor_view imports, no Textual` |
| Same doc §3.6 | Counterexample "(`pane_types.py`'s `find_leaf` / `replace_node`…)" → "(`session.py`'s `find_leaf` / `replace_node`…)" |
| Same doc §6 | If the new guard from G.6.3 is adopted, sync case count and description |
| [overview.md](overview.md) §2 module inventory | Delete the `pane_types.py` entry; the `session.py` entry gains "+ pane tree model" |
| Same doc §4 frozen list | `PaneRegistry`'s "the only new cycle breaker" wording stays unchanged (this Plan does not touch it) |
| [app-layering-refactoring-widget-selfhold-plan-b.md](app-layering-refactoring-widget-selfhold-plan-b.md) §B.2 | The `pane_types.py` row's migration target changes to `session.py` (keep the historical note: originally `editor_view/pane_types.py`) |
| [../split-panes-plan.md](../split-panes-plan.md) implementation-status section | `pane_types.py` path updated to `session.py`, or append "（2026-09-23 Plan G: sunk into `session.py`）" |
| `yate/resources/changelog.zh.md` / `.en.md` | Append one internal-layering entry per project convention (if this round ships with the CHANGELOG) |

---

## G.5 Design Trade-offs and Rejected Options

| Option | Verdict | Rationale |
|---|---|---|
| **Merge into `session.py` (this Plan)** | ✅ Adopted | Kills both entries at once (`pane_types.py` + `panes.py` re-exports); L1 in the same module as `EditorSession` allows directly citing the "state lives in the right layer" rule wording; no new flat layer file |
| New `yate/panes.py` (L1) | ❌ Rejected | The problem changes from "L2 has a type layer" to "L1 has two parallel state entries", and "why isn't pane state in session" still needs explaining; what one file can solve is not split into two |
| Merge into `editor_core` | ❌ Rejected | `ViewState.scroll_*` are viewport concepts and would pollute `editor_core`'s purity (explicit user requirement, and conflicts with README/rule definitions) |
| Merge into `editor_view/panes.py` | ❌ Rejected | Pushes the type-level cycle straight back into the source layer; and R6 forbids `TYPE_CHECKING`, so `editor.py` could not obtain `Leaf` without importing `panes` |
| Keep status quo + delete re-exports only | ❌ Rejected | Treats symptoms: `pane_types.py` still carries state duties in L2 |
| Also rename `Leaf` to `Window` | ⏸ Deferred | Purely cosmetic, wide blast radius (tests + pilot + docs); a separate round |

### Explicit Boundaries (this Plan does not)

- Touch no `EditorSession` methods/attributes (the pane tree is **not** injected into session);
- Touch no `PaneManager` / `PaneHost` structural operations or sync logic (`capture_active` / `apply_doc` etc. stay in L2);
- Touch no `PaneRegistry` (R2 frozen whitelist);
- Touch no `editor_core` files at all;
- Introduce no new files, no new `Protocol`, no `TYPE_CHECKING`.

---

## G.6 Acceptance and Gates

### G.6.1 Hard gates (all green counts as done)

```powershell
python -m pyright yate/ tests/ tools/      # 0 errors, 0 warnings, 0 informations
python -m pytest tests/ -q                 # all green
python -m pytest tests/test_architecture.py -q   # 12 passed (R1-R11 + naming guard)
python -m pytest tests/test_panes.py -q    # pane model unit tests all green
python -m yate --diag                      # report normal
python -m yate --version                   # normal
```

### G.6.2 Manual assertions (move without behavior change)

- `diff` semantic equivalence: the new `session.py` section and the deleted `pane_types.py` are **verbatim
  identical** (only docstring/comments may be added); compare with `git show HEAD:yate/editor_view/pane_types.py`
  against the new section;
- `rg -n "pane_types" yate tests tools` → **0 hits**;
- `rg -n "TYPE_CHECKING" yate tests tools` → **0 hits** (no R6 regression);
- Import direction spot check: `python -c "import yate.session, yate.editor_view.panes, yate.editor_view.editor, yate.editor"` with no error;
- Reverse-dependency spot check: `rg -n "yate.editor_view" yate/session.py` → **0 hits** (no R4 regression).

### G.6.3 Optional: add one architecture guard (recommended)

`tests/test_architecture.py` currently does not guard "which layer owns the model". This Plan can opportunistically add
one low-cost case to prevent someone moving `Leaf` / `ViewState` back to L2 in the future:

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

> If adopted, rules §6's case count goes 12 → 13, and [Plan E](app-layering-refactoring-tests-tools-plan-e.md)'s
> count description must be synced.

### G.6.4 Smoke (behavioral-regression protection)

Panes are the only relevant functional area this round; running the pane-related smoke scenarios suffices (if
`tools/smoke_test/scenarios/panes.py` does not cover everything, verify manually at minimum):

- After `:split` / `:vsplit`, the two panes show identical content with independent cursors/scrolling;
- Same document in two panes: editing one side, the other follows content in real time (`ui_refresh` coupling);
- `ctrl+w` chords: `s` / `v` / `q` / `o` / `h j k l` / `+ - < >` / `=`;
- `:only` / `:bd` (with panes sharing a document, leaves rebind correctly);
- Host-less path: `tests/test_panes.py` all green (the path where structural operations bypass widgets).

---

## G.7 Risks and Mitigations

| Risk | Level | Mitigation |
|---|---|---|
| Missed reference points causing import errors | Low | Only 6 references repo-wide (verified); G.6.2's `rg` assertions as backstop |
| `session.py`'s duties widen, misread as "session manages panes" | Medium | Module docstring states the boundary explicitly (G.4.1); `EditorSession` class untouched; G.6.3 guard prevents regression |
| Circular import recurring at the new location | Low | `session.py` depends only on `editor_core` (guarded by R4); import chain is one-way |
| pyright diagnostics from the new `Union` / `Literal` imports | Low | `Node = Union[Leaf, Split]` is pre-existing wording, moved verbatim; verified by the pyright strict gate |
| Changed externally visible symbols after deleting `panes.py`'s `__all__` | Low | No callers of `from yate.editor_view.panes import <model symbols>` remain repo-wide (migrated together in G.4.2); `__all__` only affects `import *`, unused in the repo |
| Doc drift | Medium | G.4.5 committed in the same batch as the code; rules changes are mandatory (rule §7) |

---

## G.8 Definition of Done (DoD)

- [x] `yate/editor_view/pane_types.py` deleted; `session.py` contains the complete pane model;
- [x] 4 source references + 2 test references all migrated, no deprecated re-exports left;
- [x] `rg -n "pane_types" yate tests tools` → 0;
- [x] pyright 0 diagnostics / pytest all green / `test_architecture.py` all pass;
- [x] `architecture-boundaries.md`, this directory's README §2, `plan_B` §B.2, `split-panes-plan.md` back-filled;
- [x] (G.6.3 adopted) new guard case `test_pane_model_lives_in_l1_session` added and passing,
  rules §6 and [Plan E](app-layering-refactoring-tests-tools-plan-e.md) counts synced (12 → 13);
- [x] CHANGELOG: the repo CHANGELOG is auto-generated by `tools.changelog` (the file header says
  *do not edit by hand*); no manual entries this round; entries generated from the commit message.

---

## G.9 Landing Record (measured 2026-09-23)

| Scope | Result |
|---|---|
| `yate/editor_view/pane_types.py` | ✅ Deleted (155 lines migrated wholesale into `yate/session.py`; the moved section is **verbatim equivalent** to the original file: after newline normalization `segment_equal=True`) |
| `yate/session.py` | 161 → **281 lines** (non-blank-line convention): `EditorSession` class untouched; new pane tree model section of 120 lines (**2026-09-28 verification: measured 297 lines**, including later increments such as R12's `tracing` introduction) |
| Consumer imports | ✅ `editor_view/editor.py` / `editor_view/panes.py` / `editor.py` / `tests/test_panes.py` / `tests/test_app_textual.py` all switched to `yate.session` |
| Deprecated re-exports | ✅ `panes.py`'s `backward compatibility` section and `__all__` deleted (no remaining callers of the model symbols repo-wide) |
| pyright | ✅ `python -m pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations** |
| pytest | ✅ `python -m pytest tests/ -q` exit 0 all green; `test_architecture.py` + `test_panes.py` = **25 passed** (architecture guard 12 → **13**) (**2026-09-28 verification: 20 + 15 = 35 passed**) |
| Smoke | ✅ `python -m tools.smoke_test run --fail-only` → **86/86 scenarios, 889/889 checks** (100%, exit 0, 68.61s) (**2026-09-28 verification: 89/89 scenarios, 932/932 checks, exit 0, 94.59s**) |
| `--diag` / `--version` | ✅ Normal |

### Deviations from the Plan (measured evidence)

| # | Item | Disposition |
|---|---|---|
| 1 | G.6.2 requires `rg -n "pane_types" yate tests tools` → **0 hits**, but the docstring specified by G.4.1 and the guard assertion in G.6.3 themselves contain the `pane_types` literal | Kept the historical note and the guard assertion; actual `pane_types` hits: **2** (`yate/session.py` L14 docstring, L207 section comment, both historical notes) + **2** (`tests/test_architecture.py` L31 docstring, L307 assertion). **No import or code references** remain in `yate/` / `tests/` / `tools/` |
| 2 | Symbol order inside the parentheses of `tests/test_panes.py` | Adopted the repo isort style "constants → classes → functions" (`MIN_FRACTION, EditorSession, Leaf, Split, find_axis_split, leaves`), slightly different from G.4.2's snippet's alphabetical order; the symbol set is identical |
| 3 | G.4.5's CHANGELOG entry | Not appended: the CHANGELOG is an auto-generated file |
| 4 | README §1's pre-existing line counts (`editor.py` 1245, `commands.py` 203) did not match measurements | Back-filled from measurements (`editor.py` 1274, `commands.py` 207); the discrepancy was not caused by this round (already so on HEAD; the old values were Plan A–F point-in-time values) |
