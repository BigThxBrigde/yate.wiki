# Sub-plan f — keymaps layer-rank clean split (Fix-F, S-1)

- Master plan: [`overview.md`](overview.md) | Main plan: [`../repo-structure-layering-audit-review-fixes-plan.md`](../repo-structure-layering-audit-review-fixes-plan.md) §4 Plan D

- Wave: wave-1 | Exclusive files: `yate/keymaps/keys.py` (new), `yate/keymaps/base.py`, `yate/keyproto/legacy.py`

- Prerequisites: none (the plan-b guard depends on this step landing first; see master plan §2)

## 1. Goal (clear layer split, while not violating rules)

`yate/keymaps/base.py` currently mixes **key notation** (pure logic, L0) with the **action family** (`ActionContext` holds `EditorSession`, L1) in the same file, causing L0 module `yate/keyproto/legacy.py` to conflict with the L0 definition in rule §1.

Split plan:

| File | Layer rank | Content |
|---|---|---|
| `yate/keymaps/keys.py` (**new**) | **L0** | Key notation: `SPECIAL_KEYS` / `KEY_ALIASES` / `_KEY_ALIASES_INV` / `parse_key` / `key_name` |
| `yate/keymaps/base.py` (converged) | **L1** | `Keymap` / `KeyBinding` / `KeyUi` / `ActionContext` / `ActionFunc` / `ActionRunner`, and **re-exports** the notation symbols for the historical import surface (downward re-export, compliant) |
| `yate/keyproto/legacy.py` | L0 | Changed to take `SPECIAL_KEYS` from `yate.keymaps.keys` (the only cross-module reference that must change) |

After the split: every file in `keymaps/` has a unique layer rank; `keyproto/legacy.py → keys.py` is same-layer; the whole-repo L0→L1 links drop to zero.

## 2. Changes by location

### Change 1 — create `yate/keymaps/keys.py`

- Structure (fixed order):

```python

"""Key notation for keymaps (L0 leaf, no upward dependencies).



``KEY_ALIASES`` / ``SPECIAL_KEYS`` plus the two codecs :func:`parse_key` and

:func:`key_name` are the whole of this module: pure string logic that any

layer may import, including the L0 key codecs in :mod:`yate.keyproto`.

``keymaps/base.py`` (L1) re-exports them for the historical import surface;

**L0 code must import them from here** -- the layer guard in

``tests/test_architecture.py`` rejects an L0 module reaching into ``base``.



from __future__ import annotations



import re

```

- Then **move in verbatim** the notation block currently at lines 19–189 of `yate/keymaps/base.py` (move word-for-word, **must not change any implementation, comment text, constant order, or number of blank lines**):

  - The `# --- Key notation ---` banner at lines 19–27;

  - `SPECIAL_KEYS`, `KEY_ALIASES`, `_KEY_ALIASES_INV`;

  - `def parse_key(...)`, `def key_name(...)` and their `#:` comments.

  - Boundary: the notation block = everything from the `# ----------` banner up to **before** `type ActionFunc`.

- After moving, `keys.py` may only import `re` (besides `from __future__ import annotations`). If you find the notation block references upper-layer names like `TextBuffer` / `Document` / `EditorSession`, **stop and report** (do not add imports yourself).

### Change 2 — converge `yate/keymaps/base.py` to L1

1. The module docstring first line changes from

   `"""Keymap infrastructure: key notation, bindings and dispatch context.`

   to

   `"""Keymap infrastructure: bindings and dispatch context (L1).`

   and add a paragraph (in English) at the end of the docstring (before `"""`):

   ```

   Key *notation* moved to the L0 leaf :mod:`yate.keymaps.keys` in the

   2026-10-17 layer split; the four notation names are re-exported below so

   the historical import surface keeps working.  L0 code (``keyproto/*``)

   must import them from :mod:`yate.keymaps.keys` directly.

   ```

2. Delete the notation block moved away in Change 1 (including the banner comment).

3. Adjust the import section:

   - Remove `import re` (after notation moves out this file no longer uses `re`; verified that `re.` only appears inside `key_name`);

   - Add `from yate.keymaps.keys import KEY_ALIASES, SPECIAL_KEYS, key_name, parse_key`

     (place in alphabetical order within the project-internal import group between `from yate.editor_core...` and `from yate.session...`, keeping the existing grouping order: this item goes after `yate.editor_core` and before `yate.session`).

   - **Keep** `from yate.editor_core.buffer import TextBuffer` / `document.Document` /
     `from yate.session import EditorSession` (the action family still needs them).

   - If notation symbols still used in this file (e.g. `Keymap` internally calls `parse_key`) are still referenced after the block is deleted, they resolve via the import above; **do not** add other imports.

4. If the file defines `__all__`: keep `SPECIAL_KEYS` / `KEY_ALIASES` / `parse_key` / `key_name` in it (re-export surface unchanged); if there is no `__all__`, do not add one.

### Change 3 — change the import target of `yate/keyproto/legacy.py`

```python

from yate.keymaps.base import SPECIAL_KEYS

```

→

```python

from yate.keymaps.keys import SPECIAL_KEYS

```

(Do not touch anything else in this file; this is the only reference on the L0 side that needs changing after the split.)

### Change 4 — items not to change (explicit list, to avoid opportunistic refactoring)

- `yate/keymaps/__init__.py`, `vim.py`, `vsc.py`, `registry.py` **unchanged** (resolved via `base.py` re-export);

- `yate/actions.py`, `registries.py`, `editor.py`, `flows/*`, `editor_view/*`,
  `services/extensions/api.py` **unchanged** (they take the action-family symbols);

- `tests/**` **unchanged** (`test_editor_core.py:29` / `test_extensions.py:14` / `test_input_assist.py:30`
  etc. resolve via `base.py` re-export; if the full test suite fails due to the changed target, stop and report, do not privately modify tests).

## 3. Acceptance commands (must actually run and truthfully report output and exit code)

```powershell

# 在 worktree 根目录（本仓库的 `../yate-full-repo-audit`）下执行

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/          # 期望 0 errors, 0 warnings, 0 informations

.venv\Scripts\python.exe -m pytest tests/ -q -k "key or keymap or keyproto or extensions or input_assist or editor_core or app_"

.venv\Scripts\python.exe -c "import yate.keymaps.keys as k; print(k.parse_key('<ctrl-s>'), k.key_name('\x13'))"

.venv\Scripts\python.exe -c "from yate.keymaps.base import SPECIAL_KEYS, parse_key; print(len(SPECIAL_KEYS), parse_key('<esc>'))"

Select-String -Path yate\keyproto\legacy.py -Pattern 'keymaps\.keys'

Select-String -Path yate\keymaps\base.py -Pattern '^import re|SPECIAL_KEYS: dict'

```

- Expected: pyright 0/0/0; `keys.parse_key('<ctrl-s>')` → `\x13`, `key_name('\x13')` → `<ctrl-s>`; `base` re-export usable; `legacy.py` matches `keymaps.keys`; `base.py` no longer contains `import re` or the `SPECIAL_KEYS` definition.

## 4. Risks and rollback

| Risk | Mitigation / rollback |
|---|---|
| Logic or comments changed during move | Verbatim move + acceptance-command cross-check (behavior assertions for `parse_key`/`key_name`) |
| Hidden upper-layer references inside the notation block | Stop and report on discovery; do not add imports yourself |
| Missing reference after deleting the block in `base.py` | pyright strict will directly report the undefined name; 0/0/0 is a hard gate |
| Tests fail due to changed target | Stop and report (do not change tests/); roll back with `git revert <sha of this step's commit>` |
