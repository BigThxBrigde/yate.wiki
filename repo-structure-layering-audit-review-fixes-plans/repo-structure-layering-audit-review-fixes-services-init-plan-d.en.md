# Subplan d — `yate/services/__init__.py` portal docstring (Fix-C3 code side)

- Overview: [`overview.md`](overview.md)｜Master plan: [`../repo-structure-layering-audit-review-fixes-plan.md`](../repo-structure-layering-audit-review-fixes-plan.md)

- Source: audit record S-4 (the portal docstring lists only 3 items, but there are actually 10 modules)

- Wave: wave-2｜Exclusive file: `yate/services/__init__.py` (**only this one file is changed**, and **only the module docstring is changed**)

- Prerequisites: none

## I. Goal

Supplement the module docstring with a responsibility list (10 members + subpackage), while preserving the existing "deliberately not re-exported" constraint note. **Do not** modify any code statements, `__all__`, or imports.

## II. Change-by-change (replace the entire module docstring verbatim)

Current state:

```python

"""Service layer: workspace tree, shell execution and extension loading.



Submodules are deliberately **not** re-exported: importing this package

(e.g. ``from yate.services import fonts``) must not eagerly load the

extension loader and the rest of the service stack. Import from the

submodule that defines the symbol

(``from yate.services.workspace import Workspace``).

"""

```

Target:

```python

"""Service layer: the UI-free services the editor and the shell share.



Members (each imported from its own submodule):



* :mod:`yate.services.workspace` -- workspace tree / file system browsing;

* :mod:`yate.services.shell` -- shell command execution;

* :mod:`yate.services.clipboard` -- system clipboard (degrade-safe wrapper);

* :mod:`yate.services.fonts` -- bundled Nerd Font detection and user install;

* :mod:`yate.services.trust` -- workspace trust store for extension auto-loading;

* :mod:`yate.services.user_setup` -- one-time ``~/.yate/`` setup and cleanup;

* :mod:`yate.services.events` -- editor event hub for extension scripts;

* :mod:`yate.services.idle_tracker` -- idle-input tracking for the screensaver;

* :mod:`yate.services.yxp` -- ``.yxp`` package read / verify / install (no

  extension runtime coupling, so it stays out of ``services/extensions/``);

* :mod:`yate.services.extensions` -- the L3 extension machinery subpackage.



Submodules are deliberately **not** re-exported: importing this package

(e.g. ``from yate.services import fonts``) must not eagerly load the

extension loader and the rest of the service stack. Import from the

submodule that defines the symbol

(``from yate.services.workspace import Workspace``).

"""

```

## III. Acceptance commands

```powershell

git --no-pager diff --stat yate/services/__init__.py

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/                        # expect 0/0/0

.venv\Scripts\python.exe -m pytest tests/ -q -k "services or diagnostics or dist or yxp"

```

- Criteria: the diff only shows changes in the docstring region (`git diff` inspected visually to confirm no code statement changes); import order and the position of `from __future__ import annotations` remain unchanged;

- Any source-file change → does not qualify for the pure-documentation exemption; final coverage is guaranteed by the master plan §IV full gate;

- Output: change list + command output and exit codes.

## IV. Risks and rollback

- Accidentally modifying a code statement will trigger pyright/pytest → rely on visual diff inspection plus the commands as a safety net;

- The docstring language is English (misc-rules §IV), line width ≤100 (python-coding-style §1.1);

- Rollback: `git revert <this-step commit sha>`.
