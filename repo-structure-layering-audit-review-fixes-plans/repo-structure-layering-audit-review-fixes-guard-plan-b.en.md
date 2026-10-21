# Subplan b — Layer-rank Upward Edge Guard (Fix-D / Fix-C4 guard surface)

- Overview: [`overview.md`](overview.md)｜Master plan: [`../repo-structure-layering-audit-review-fixes-plan.md`](../repo-structure-layering-audit-review-fixes-plan.md) (v3)

- Wave: wave-2 (**must come after plan-f**)｜Exclusive file: `tests/test_architecture.py` (**only this file is changed**)

- Prerequisite: plan-f (notation split) must be landed; otherwise `keyproto/legacy.py → keymaps/base` is still an upward edge and this case will be red

## 1. Objective

Make the layer-rank declaration of rule §一 into an **executable guard**: add the case `test_no_unregistered_upward_imports`

(the 32nd case), asserting that every upward edge in `yate/` ⊆ the registered whitelist (after the split, **only 2 statusbar edges**);

any upward edge outside the whitelist fails, and the failure message points to the rule registration location. Also land the S-8 guard side

(supplement `dist_meta.py` to `UI_FREE_FILES`).

## 2. Change-by-change

### Change 1 — `UI_FREE_FILES` supplement (around `:138`)

Current state:

```python

UI_FREE_FILES: tuple[str, ...] = (

    "session.py",

    "registries.py",

    "config.py",

    "yaterc.py",

    "yaterc_options.py",

)

```

Target:

```python

UI_FREE_FILES: tuple[str, ...] = (

    "session.py",

    "registries.py",

    "config.py",

    "yaterc.py",

    "yaterc_options.py",

    "dist_meta.py",

)

```

And add two comment lines above this constant (English, misc-rules §四):

```

#: ``dist_meta.py`` joined in the 2026-10-17 structure audit: stdlib-only dist

#: metadata parsing shared by ``diagnostics.py`` (runtime) and ``pack/`` (build).

```

### Change 2 — Layer-rank table and whitelist constant (insert right after `ALLOWED_PROTOCOLS`)

```python

#: Layer rank of every ``yate/`` module, mirroring the inventory in

#: architecture-boundaries.md section 1.  ``keymaps`` is split per file: the

#: key notation leaf ``keys.py`` is L0 (no upward dependency), every other

#: keymap module is L1.  Prefixes are matched in order, so the ``keys.py``

#: entry must precede the ``keymaps/`` default; anything unlisted ranks as L0,

#: which makes a new leaf module reaching upward fail the guard.

_LAYER_RANKS: tuple[tuple[str, int], ...] = (

    ("app.py", 4),

    ("cli.py", 4),

    ("__main__.py", 4),

    ("editor.py", 3),

    ("actions.py", 3),

    ("commands.py", 3),

    ("diagnostics.py", 3),

    ("flows/", 3),

    ("services/extensions/", 3),

    ("editor_view/", 2),

    ("session.py", 1),

    ("registries.py", 1),

    ("keymaps/keys.py", 0),

    ("keymaps/", 1),

)



#: Upward import edges registered in the rule text (2026-10-17 structure

#: audit, rules section 1 / R14).  After the keymaps split these are the only

#: ones left: L2 ``statusbar.py`` reads the L3 extension facade plus the

#: R14-frozen ``bridges`` type to paint extension segments (constructor

#: injected, ``statusbar.py:83-84``).

UPWARD_EDGES_FROZEN: frozenset[str] = frozenset({

    "editor_view/statusbar.py -> yate.services.extensions",

    "editor_view/statusbar.py -> yate.services.extensions.bridges",

})

```

### Change 3 — Helper functions (place after the existing `_yate_imports`)

```python

def _layer_rank(rel: str) -> int:

    """Rank a ``yate/``-relative path; unlisted modules default to L0."""

    for prefix, rank in _LAYER_RANKS:

        if rel.startswith(prefix):

            return rank

    return 0





def _ranked_target(module: str) -> str | None:

    """Resolve a ``yate.x.y`` import to its ``yate/``-relative file path."""

    parts = module.split(".")[1:]

    while parts:

        rel = "/".join(parts)

        if (YATE / f"{rel}.py").is_file():

            return f"{rel}.py"

        if (YATE / rel / "__init__.py").is_file():

            return f"{rel}/__init__.py"

        parts.pop()

    return None

```

### Change 4 — New case (place near `test_keymaps_services_and_models_stay_ui_free`)

```python

def test_no_unregistered_upward_imports() -> None:

    """Every upward import edge is registered in the rule text (2026-10-17).



    ``architecture-boundaries.md`` section 1 declares a layer for every

    ``yate/`` module; this guard makes that declaration executable: an import

    pointing at a *higher* layer must be listed in ``UPWARD_EDGES_FROZEN``,

    which mirrors the exceptions registered in the rule.  Unlisted modules

    rank as L0.  ``yate/extensions/`` (the shipped plugin examples) sits

    outside the L0-L4 stack and is skipped here -- its facade discipline is

    guarded by R14 (``test_extension_machinery_hides_behind_facade``).

    """

    offenders: list[str] = []

    for path in _yate_files():

        source = path.relative_to(YATE).as_posix()

        if source.startswith("extensions/"):

            continue

        source_rank = _layer_rank(source)

        for module in _yate_imports(path):

            target = _ranked_target(module)

            if target is None or target == source:

                continue

            if _layer_rank(target) > source_rank:

                offenders.append(f"{source} -> {module}")

    unregistered = sorted(set(offenders) - UPWARD_EDGES_FROZEN)

    assert not unregistered, (

        "unregistered upward import(s): "

        f"{unregistered}; register them in architecture-boundaries.md "

        "section 1 / R14, then extend UPWARD_EDGES_FROZEN"

    )

```

### Change 5 — Sync wording of existing cases (**do not rename cases**)

`test_leaf_package_reexports_carry_exception_note` keeps its function name and the `leaf_packages` variable name unchanged

(to avoid drift in the §六 cross-reference table numbering); only: change the "leaf package" phrasing in the docstring to "re-exporting package",

and add one line to the `leaf_packages` comment: "``keymaps`` is L1 since the 2026-10-17 split (its

``keys.py`` is the L0 leaf); its re-export exception note is still required."

## 3. Acceptance commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q          # expect 32 passed

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/                   # expect 0/0/0

(Select-String -Path tests\test_architecture.py -Pattern '^def test_').Count   # expect 32

```

## 4. Negative drill (mandatory; must be reverted after the drill)

1. Temporarily change `from yate.keymaps.keys import SPECIAL_KEYS` in `yate/keyproto/legacy.py` back to

   `from yate.keymaps.base import SPECIAL_KEYS` (simulating a split rollback);

2. Run `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q -k upward` →

   **must fail**, with the failure message containing `keyproto/legacy.py -> yate.keymaps.base` and the registration pointer;

3. Revert that line and re-run the architecture cases → 32 passed; no diff for `yate/keyproto/legacy.py` in `git status --short`;

4. Write both outputs (including exit codes) faithfully into the report.

## 5. Risks and rollback

- The whitelist and the layer-rank table must match the registration statements of plan-a / overview §三 verbatim; any mismatch blocks the report;

- If a hit outside the whitelist appears: **do not** loosen the table or expand the whitelist on your own — stop and report the actually-hit items;

- Rollback: `git revert <this step's commit sha>` (drill temporary changes are not committed).
