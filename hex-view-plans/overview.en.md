# Hex View Feature - Overview

## Goals

1. **Determine text vs. binary based on content sniffing**: `Workspace.is_text_file()` no longer uses the extension whitelist as the first gate; for files with unknown extensions it also reads the first 2048 bytes for sniffing (UTF-8 decodable + no NUL bytes) — text files can always be opened;

2. **Binary files are no longer blocked**; instead they open in a **hex editor (view)**: implement a read-only hex view similar to Linux `xxd`;

3. **Ordinary text files can also be opened with the hex view**, via two entry points:

   - `:hex` command: toggle between the text view and hex view in the current pane;

   - CLI startup option `--hex <file>`: open the specified file directly in hex view at startup.

## Non-Goals

- Segmented loading of large files (deferred to a later feature); this branch implements a basic hex view (read all at once + scroll browsing);

- Editing within the hex view (read-only view);

- Modifying the `TEXT_SUFFIXES` whitelist itself (keep as-is; the sniffing logic change does not affect it).

## Sub-Plan Index

| Sub-Plan | Topic | Wave |

|---|---|---|

| [hex-view-sniff-plan-a.md](hex-view-sniff-plan-a.md) | `is_text_file` semantic change: unknown extensions switch to content sniffing | wave-1 |

| [hex-view-widget-plan-b.md](hex-view-widget-plan-b.md) | HexView widget + HexScreen implementation (L2) | wave-2 |

| [hex-view-flow-plan-c.md](hex-view-flow-plan-c.md) | `:hex` command + `--hex` CLI option + flow integration (L3/L4) | wave-3 |

| [hex-view-test-fix-plan-d.md](hex-view-test-fix-plan-d.md) | Rewriting existing tests and syncing smoke scenarios | wave-4 |

| [hex-view-fix-plan-e.md](hex-view-fix-plan-e.md) | Review fixes (W1-W4 + S1 todo registration) | wave-5 |

## Execution Wave Table

```

wave-1: plan_a  (is_text_file 语义变更 + 测试改写)

   |

   v

wave-2: plan_b  (HexView widget + HexScreen)

   |

   v

wave-3: plan_c  (:hex 命令 + --hex CLI + 流程接入)

   |

   v

wave-4: plan_d  (既有测试改写与冒烟场景同步)

   |

   v

wave-5: plan_e  (评审修复 W1-W4 + S1 待办登记)

```

Waves are serial: only after all sub-plans of the previous wave pass acceptance (acceptance command exit code 0) is the next wave allowed to proceed.

## Dependency Graph

```mermaid

flowchart TD

    A[plan_a: is_text_file 语义变更] --> B[plan_b: HexView widget]

    A --> C[plan_c: :hex 命令 + --hex CLI]

    B --> C

    C --> D[plan_d: 既有测试改写]

    A --> D

    D --> E[plan_e: 评审修复 W1-W4 + S1]

    C --> E

```

## Key Facts Checklist (Investigation Evidence)

### Callers of is_text_file (impact of the semantic change)

| Caller | File:Line | Current Behavior | Behavior After Change | Decision |

|---|---|---|---|---|

| `EditorSession.open()` | `yate/session.py:106` | Non-text → returns None | Same (binary still returns None, caller opens hex view) | Unchanged |

| `EditorSession.open_async()` | `yate/session.py:126` | Same as above | Same as above | Unchanged |

| `DocumentFlows._open_document()` | `yate/flows/document_flows.py:182-185` | None → reports "not a text file" | None → calls `open_hex_view` callback | Needs change (plan-c) |

| `DocumentFlows._open_document_async()` | `yate/flows/document_flows.py:206-208` | Same as above | Same as above | Needs change (plan-c) |

| `OverlayFlows.open_diff()` | `yate/flows/overlay_flows.py:155` | Non-text → rejects diff | Same (diff still requires text) | Unchanged |

| `PreviewLog._load_preview()` | `yate/editor_view/palette.py:442` | Non-text → "(binary file)" empty payload | Same (ctrlp preview still does not show binary content) | Unchanged |

| `test_is_text_file_rejects_unknown_suffixes` | `tests/test_workspace_filter.py:486` | Asserts old behavior | Must be rewritten | Needs change (plan-a/plan-d) |

| `test_diff_integration.py:131` | `tests/test_diff_integration.py:131` | Depends on TEXT_SUFFIXES trust semantics | Unchanged (diff still rejects binary) | Unchanged |

| `smoke_test/scenarios/diffview.py:271` | `tools/smoke_test/scenarios/diffview.py:271` | Asserts "not a text file: blob.bin" | Diff scenario unchanged, this assertion still holds | Unchanged |

### Architecture Boundary Annotations

- **R11 registration**:

  - `flows/document_flows.py` does not add new `editor_view` imports (hex view opening switches to callback injection, the callback is injected by Editor at the `_build_pane_stack` stage, pointing to `ed.overlays.open_hex_view`);

  - `flows/overlay_flows.py` has registered 8 `editor_view.*` modules (`test_architecture.py:234-243`); must add `"yate.editor_view.hexview"`.

- **R9**: HexView acts as a Screen overlay (similar to DiffScreen / OverlayScreen), does not introduce a new shell id;

- **R13**: HexView manages its own theme, subscribes to `theme.subscribe` to color itself (`ThemeListener = Callable[[], None]`, `Unsubscribe = Callable[[], None]`, see `yate/editor_view/theme.py:120-125`);

- **R3**: HexView must not import `yate.editor` / `yate.app`;

- **R10**: After HexView consumes a key, `event.stop()`; unrecognized keys fall-through;

- **R12**: Logging goes through `tracing.get_logger(__name__)`.

### Large File Strategy

- The text editor's existing >2MB oversize skip logic is near `yate/editor_view/palette.py:424`;

- The hex view leans toward allowing large files per the issue, but the memory cost of reading a very large file all at once needs evaluation:

  - Upper limit threshold: **100MB** (`MAX_HEX_VIEW_SIZE`, defined in `yate/editor_view/hexview.py`, imported by OverlayFlows);

  - Under 100MB read all at once, rendered and paginated by line (16 bytes per line, 100MB ~ 6.25M lines, Textual ScrollView can handle it).

### Key Wiring Facts (basis for plan-c revision)

- **DocumentFlows has no push/pop/current_screen capability**: the constructor (`yate/flows/document_flows.py:54-84`) only injects spawn/session/workspace/lsp/explorer_tree/prompt_bar/events/message/report/refresh_ui/mounted/reveal_explorer/startup_readonly;

- **OverlayFlows holds full-screen overlay capability**: the constructor (`yate/flows/overlay_flows.py:39-81`) already injects `push_screen` / `pop_screen` / `current_screen` / `message` / `mounted`; `open_hex_view` should reside in OverlayFlows;

- **DocumentFlows is constructed before OverlayFlows** (`editor.py:188` vs `editor.py:258`): DocumentFlows' binary branch must call OverlayFlows indirectly via a callback, which Editor injects at the `_build_pane_stack` stage (`editor.py:223`) (OverlayFlows already exists at this point);

- **CLI wiring follows the `--diff` precedent** (`cli.py:235-247` + `app.py:171` + `app.py:208-214`): `YateApp.__init__` stores `self._hex_file`, and `on_mount` uses `call_after_refresh` to call `editor.overlays.open_hex_view`;

- **The `:hex` command follows the `:help` precedent** (`commands.py:367-368`): directly calls `editor.overlays.toggle_hex_view()`.

## [Execute][Review] Iteration Log Section

- 2026-10-24 main agent re-review revision: plan-c rewritten (open_hex_view moved to OverlayFlows, DocumentFlows switched to callback injection, CLI follows --diff precedent, R11 registration corrected to fully dot-separated module names); plan-b supplemented virtual_size / ModalScreen[None] / ThemeListener signature; plan-d corrected smoke verification commands, added optional smoke scenarios, and grepped the whole repo for old-behavior tests.

- 2026-10-24 review fix: added plan-e (W1-W4 + S1 todo registration), wave-5 appended to the wave table.

- 2026-10-24 review fix: first-round review (python-code-review + pr-review dual perspective) produced 4 WARNINGs (W1 width formula / W2 size-gate ordering / W3 async branch zero coverage / W4 empty-session IndexError) + 1 SUGGESTION; the main agent verified each point with evidence and then dispatched plan-e; execution committed `f3ffd60`; second-round re-review **PASS** (see plan-e iteration log section for details), with remaining S1/S2/S3 three todos + 1 pre-existing flake registered.

- 2026-10-24 wrap-up (main agent): the R11 note in architecture-boundaries.md was rewritten from its misattributed location (document_flows) to the actual registration (`flows/overlay_flows.py` adds `yate.editor_view.hexview`); the main agent independently re-ran the full gate (pyright / full pytest / architecture tests / coverage / smoke) and then committed the wrap-up artifacts.
