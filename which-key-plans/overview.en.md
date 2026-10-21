# which-key Sub-plan Overview

Issue IKLY1Y "Feature - Implement Visual Feedback for Keymap" (which-key panel) implementation sub-plan index.

Main plan at [../which-key-plan.md](../which-key-plan.md): goals / non-goals, alternatives and rejection rationale,

wave table, risk list, and rollback paths are all maintained in the main plan; this document only serves as an index and scheduling view.

## Sub-plan Index

| Sub-plan | Wave | Layer | Exclusive Files (source) | Topic |

|---|---|---|---|---|

| [which-key-keymap-observer-plan-a.md](which-key-keymap-observer-plan-a.md) | wave-1 | L1 | `yate/keymaps/base.py`, `yate/keymaps/vim.py`, `yate/keymaps/vsc.py` | Pending chord observation `pending_prefix()` + `RESERVED_KEYS` constant + F9 binding |

| [which-key-conflicts-plan-b.md](which-key-conflicts-plan-b.md) | wave-1 | L1 | `yate/keymaps/conflicts.py` (new) | Keymap conflict scan (duplicate / reserved) and report formatting |

| [which-key-panel-plan-c.md](which-key-panel-plan-c.md) | wave-1 | L2 | `yate/editor_view/whichkey.py` (new), `yate/resources/which-key.tcss` (new) | which-key panel component (pure rendering, self-contained theme) |

| [which-key-flows-plan-d.md](which-key-flows-plan-d.md) | wave-2 | L3 | `yate/flows/whichkey_flows.py` (new) | Flow module: candidate computation + panel driver + pinned state + conflict report export |

| [which-key-wiring-plan-e.md](which-key-wiring-plan-e.md) | wave-3 | L3 | `yate/editor.py`, `yate/actions.py`, `yate/commands.py`, `tests/test_architecture.py` | Editor assembly + built-in table + R11 guard registration + full gate |

| [which-key-docs-plan-f.md](which-key-docs-plan-f.md) | wave-4 | docs/rules | `.trae/rules/architecture-boundaries.md`, `yate/docs/which-key.en.md` (new), `yate/docs/which-key.zh.md` (new) | R9/R11/flows list writeback + bilingual manual |

Test files (not counted toward criteria, listed per sub-plan): `tests/test_keymaps_conflicts.py`,

`tests/test_whichkey_panel.py`, `tests/test_whichkey_flows.py` (all new);

`tests/test_vim_keymap.py` / `tests/test_vsc_keymap.py` only append (belongs to plan-a);

`tests/test_keymap_set.py` unchanged (serves only as plan-a regression scope).

## Execution Wave Table

| Wave | Sub-plan | Parallelism | Entry Condition |

|---|---|---|---|

| wave-1 | plan-a ∥ plan-b ∥ plan-c | Files do not overlap, can run in parallel | None |

| wave-2 | plan-d | Serial | All wave-1 acceptance commands exit code 0 (plan-d depends on a's `pending_prefix`, b's `find_key_conflicts`, c's `WhichKeyPanel`) |

| wave-3 | plan-e | Serial | wave-2 acceptance passed (depends on d's `WhichKeyFlows`; after registering R11 whitelist, full gate turns green again) |

| wave-4 | plan-f | Serial | wave-3 acceptance passed (rule text needs to write back wave-3 measured facts) |

## Dependencies

```mermaid

flowchart LR

    A["plan-a (L1)<br/>pending_prefix + RESERVED_KEYS + F9"] --> D["plan-d (L3)<br/>WhichKeyFlows"]

    B["plan-b (L1)<br/>conflicts.py conflict scan"] --> D

    C["plan-c (L2)<br/>WhichKeyPanel + tcss"] --> D

    D --> E["plan-e (L3)<br/>Editor wiring + built-in table + guard registration"]

    E --> F["plan-f (docs/rules)<br/>R9/R11 writeback + bilingual manual"]

```

Wave order, once approved, must not be re-arranged mid-execution; if adjustment is truly needed, write it back into this document and the main plan with measured justification.

Known timing note: plan-d module imports `yate.editor_view.whichkey`, and the R11 whitelist keys

land with plan-e, so plan-d acceptance excludes the coupled guard cases with `-k` (details in plan-d acceptance section),

and plan-e turns the full architecture test green again.
