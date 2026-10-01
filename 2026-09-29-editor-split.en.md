# editor-split Series Review — 2026-09-29

> Review method: code-review-expert playbook (independent sub-agent review + main-agent recheck gate).

> Plan source: [`.trae/documents/editor-split-plans/overview.md`](../documents/editor-split-plans/overview.md)

> (Master plan + plan-a…plan-f, §8 of each sub-plan contains execution records). This document is a **read-only factual record**: it records

> only findings and verification conclusions, and contains no fix scheduling.

## I. Review Scope

Branch `ref/editor-refactoring`, baseline `a267b7d` (master merge point) → `d1c1a2c`,

5 code commits in the editor-split series:

| Commit | Content |
|---|---|
| `e6d32ac` | Unified flow module naming to `*Flows` (plan-b) |
| `d634079` | Removed all Editor thin delegates/thin shells (23), callers call directly (plan-c) |
| `0cff320` | Extracted DocumentFlows (19 document lifecycle methods, plan-d) |
| `63717cf` | Extracted WindowFlows (pane commands + ctrl+w chord, plan-e) |
| `d1c1a2c` | Extracted ExtensionFlows (extension loading/trust/LSP registration, plan-f) |

Resulting shape: editor.py reduced from 1425 → 882 lines; 3 new L3 flow modules

`document_flows.py` / `window_flows.py` / `extension_flows.py`, isomorphic with the existing

OverlayFlows / CompletionFlows / ShellFlows / PromptFlows / LspSync

(dependency injected with concrete objects via constructor, R8; zero upward dependencies).

## II. Gate Test Results (one run each by the review agent and the main agent, both exit code 0)

| Gate | Result |
|---|---|
| `pyright yate/ tests/ tools/` (strict) | 0 errors / 0 warnings |
| `pytest tests/ -q --cov=yate --cov-fail-under=75` | All green; coverage **90.70%** (document_flows 81%, window_flows 89%, extension_flows 82%, editor.py 87%) |
| `pytest tests/test_architecture.py -q` | **20 passed** |
| `python -m tools.smoke_test run` | **932/932 checks, 89/89 scenarios** |
| `python -m yate --diag` | Exit code 0, `[extensions]` section normal (additional plan-f acceptance item) |

Migration completeness probe: migrated member names (`open_path` / `cycle_tab` / `window_pending` /

`trust_cwd_extensions`, etc.) show zero grep residue in editor.py.

## III. Findings

**Blocker: none. Major: none.**

Key aspects verified by line-by-line comparison against baseline `a267b7d` (all confirmed equivalent):

- Migrated methods (open/save/close/cycle, split cluster, ctrl+w chord state machine, extension startup flow) are faithful migrations:

  kind, worker group, and guards match item by item; R10 (handle_key dispatch) untouched.

- Late-binding hook safety: `explorer_tree.open_path` / `window_prefix` are both assigned

  synchronously within `__init__` (before any event loop iteration), and all three call sites on the explorer side have `is not None` guards.

- `load_startup_services` returns `list[str]`: on_mount extends the buffer at the original point;

  headless `--diag` discarding the return value is equivalent to the old behavior (the buffer is never flushed anyway).

- Two-stage injection `DocumentFlows.attach_pane_stack` holds: all uses of panes/completion

  occur after mount or after attach.

- Architecture boundaries: flow modules have zero `yate.editor` / `yate.app` imports;

  the `UI_FROZEN_FILES` allowlist matches actual imports exactly; no new Protocol / TYPE_CHECKING / Any;

  R5 (editor does not reverse-import built-in tables) intact; rule text and guards in sync.

**Minor: 3** (none blocking):

| # | Location | Content | Disposition |
|---|---|---|---|
| 1 | `yate/document_flows.py` (attach_pane_stack dual attributes) | `panes` / `completion` are only assigned in `attach_pane_stack`, with no declaration in the class body; the two-stage injection invariant is maintained by calling discipline | ✅ Fixed on the spot (`a4990c2`: class-body annotations, consistent with the Editor factory assembly attribute convention) |
| 2 | `yate/extension_flows.py::load_startup_services` | Subtle timing difference: the old code extended the buffer first, then registered servers; now the warning is only returned after registration, so if `register_server` raises, the warning is lost. Current registration is a pure in-memory operation and not observable | ✅ Fixed after TRAE-code-review recheck confirmation the same day (`8d1fb42`: split into `load_extensions` / `register_configured_servers`, buffer before registration, precisely restoring baseline on_mount timing) |
| 3 | `yate/editor.py::_build_pane_stack` docstring | Still enumerates only 4 controllers, with no mention of DocumentFlows wiring or WindowFlows construction | ✅ Fixed on the spot (`a4990c2`) |

## IV. Conclusion

**Approved, mergeable.** 0 blocker / 0 major; of the 3 minors, 2 were fixed on the spot (`a4990c2`) and

1 retained at the informational level. The series is a disciplined behavior-preserving split: all gates green,

architecture boundaries enforced by guards, `*Flows` naming unified, and each wave committed separately so it can be reverted independently.

## V. Recheck Record (same-day TRAE-code-review, dual verification agents with consensus adjudication)

A second review of the same scope (`a267b7d..HEAD`) following the general review process: verbatim comparison

against the baseline for evidence + 2 independent verification agents performing triple adjudication (existence/severity/reachability) on all candidate issues.

- **Confirmed and fixed (`8d1fb42`, committed after all gates green)**:

  1. `extension_flows` warning timing (= §III #2, see table above);

  2. `document_flows.open_path` try block too broad (a pre-existing quirk carried over verbatim from the baseline):

     the directory-branch OSError previously fell silently into `_open_document` and misreported "not a text file";

     the try is now narrowed to the `is_dir` probe and errors are explicitly surfaced;

  3. `open_path_async` unmounted early-return guard (carried over verbatim from the baseline, all callers run after mount,

     unreachable defensive code): removed, consistent with the tail of the synchronous version.

- **Dismissed as false positive**: DocumentFlows two-stage injection has no runtime guard — `attach_pane_stack`

  completes within the synchronous `__init__` and user flows are all dispatched after mount, so a runtime guard would be dead code

  (the invariant is already fixed by the `a4990c2` class annotations).

- Post-fix gate retest: pyright 0 diagnostics / pytest all green (coverage 90.74%) /

  architecture 20 passed / smoke 932/932 / `--diag` exit code 0.

## VI. Related Registration

The same-day Gitee PR #37 platform AI review (PR observer, no blocking items, 1 maintainability suggestion)

has been registered in [2026-09-29-pr37-editor-split.md](2026-09-29-pr37-editor-split.md).
