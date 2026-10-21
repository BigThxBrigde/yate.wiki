# Sub-plan C — `tests/README.md` correction (Fix-C1)

- Overview: [`overview.md`](overview.md)｜Master plan: [`../repo-structure-layering-audit-review-fixes-plan.md`](../repo-structure-layering-audit-review-fixes-plan.md)

- Source: audit record S-6

- Wave: wave-2｜Exclusive file: `tests/README.md` (**modify only this single file**)

- Prerequisites: none

## I. Objective

1. Fix 2 broken path references (`overlays.py` → `overlay_flows.py`; `yate/services/extensions.py` →

   `yate/services/extensions/`);

2. Change the coverage table's framing to "spot check map", and record this round's measured figures, to prevent the next audit from re-registering "incomplete table" as a finding.

## II. Change-by-change (verbatim replacement)

### Change 1 — Lines 3-9 (intro paragraph)

Current state (includes `overlays.py`):

```

`test_action_table.py`; the L3 flow modules (`document_flows.py`,

`window_flows.py`, `overlays.py`, `prompt_flows.py`, `lsp_sync.py`,

`extension_flows.py`) are exercised indirectly through the Textual pilot

```

Target:

```

`test_action_table.py`; the L3 flow modules (`document_flows.py`,

`window_flows.py`, `overlay_flows.py`, `prompt_flows.py`, `lsp_sync.py`,

`extension_flows.py`) are exercised indirectly through the Textual pilot

```

### Change 2 — Lines 11-14 (coverage table title and preamble)

Current state:

```

## Indirect coverage map



Root modules without a same-named `test_<module>.py`, and the test files that

cover them:

```

Target:

```

## Indirect coverage map (spot checks)



This is a **spot-check map, not an exhaustive registry**: tests are organised

by behaviour domain, so most modules have no same-named test file (2026-10-17

measurement: 92 of the 139 `yate/` modules). Listed below are the root modules

whose indirect coverage is worth documenting explicitly, and the test files

that cover them:

```

### Change 3 — Line 22 (table row)

Current state:

```

| `overlays.py`        | `test_action_table.py`, `test_app_textual.py`, `test_changelog_view.py`, `test_vim_keymap.py` |

```

Target:

```

| `overlay_flows.py`   | `test_action_table.py`, `test_app_textual.py`, `test_changelog_view.py`, `test_vim_keymap.py` |

```

### Change 4 — Lines 26-27 (footnote)

Current state:

```

(`test_extensions.py` covers `yate/services/extensions.py`, the extension

loader — not `extension_flows.py`. `test_architecture.py` references several

```

Target:

```

(`test_extensions.py` covers the extension machinery under

`yate/services/extensions/` -- the facade plus the `loader` submodule, R14 --

not `extension_flows.py`. `test_architecture.py` references several

```

## III. Acceptance commands

```powershell

git --no-pager diff --stat tests/README.md

Select-String -Path tests\README.md -Pattern 'overlays\.py|services/extensions\.py'   # expect 0 hits

Select-String -Path tests\README.md -Pattern 'overlay_flows\.py|services/extensions/'  # expect ≥2 hits

```

- Criteria: 0 residual legacy references; new wording is consistent with `tests/README.md`'s existing style (English, hyphenated paths);

- Documentation-only change; test gating is merged into the overview §IV;

- Output: change list + command output.

## IV. Risks and rollback

- The table is a Markdown-aligned table: after the change, the header separator row and column count must not change;

- Rollback: `git revert <this-step commit sha>`.
