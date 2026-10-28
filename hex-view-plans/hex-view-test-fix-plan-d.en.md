# Hex View - Plan D: Rewriting Existing Tests and Syncing Smoke Scenarios

## Goal

Rewrite existing tests and smoke scenarios in sync so they align with the `is_text_file` semantic change and the new hex view behavior.

## Non-Goals

- Adding new hex view functionality (plan-b / plan-c already completed);

- Modifying `is_text_file` semantics (plan-a already completed).

## Inputs

- `tests/test_workspace_filter.py:486-490` (`test_is_text_file_rejects_unknown_suffixes`, already rewritten in plan-a);

- `tests/test_diff_integration.py:131` (depends on the trust semantics of TEXT_SUFFIXES);

- `tools/smoke_test/scenarios/diffview.py:271-302` (asserts `not a text file: blob.bin`);

- `tests/test_architecture.py:193-248` (`UI_FROZEN_FILES` registration).

## Exclusive File List

- `tests/test_diff_integration.py` (check: diff scenario unchanged, assertion still holds);

- `tools/smoke_test/scenarios/diffview.py` (check: smoke scenario unchanged, assertion still holds);

- `tests/test_architecture.py` (modify: `UI_FROZEN_FILES` registers the new `yate.editor_view.hexview` in `flows/overlay_flows.py`);

- `tools/smoke_test/scenarios/hexview.py` (optional new: hex view smoke scenario);

- `tools/smoke_test/scenarios/__init__.py` (optional modify: register new scenario).

## Specific Changes

### 1. Check `tests/test_diff_integration.py:131`

**Current comment**:

```python

``Workspace.is_text_file`` trusts TEXT_SUFFIXES before any content

sniffing, so the entry point must check ``is_file()`` first --

``Document.open`` would otherwise raise ``IsADirectoryError`` straight

into the crash path (command actions have no try/except).

```

**Decision**: The diff scenario still rejects binary files (`overlay_flows.py:155` unchanged), and the semantics described in this comment (trusting TEXT_SUFFIXES) still hold — whitelisted files still take the fast path, and only unknown extensions are sniffed. **No modification needed**.

### 2. Check `tools/smoke_test/scenarios/diffview.py:271-302`

**Current assertion**:

```python

await run_command(pilot, "diff blob.bin b.txt")

checks.append(Check("binary_no_screen", 1, len(app.screen_stack)))

checks.append(Check("binary_message", True,

                    "not a text file: blob.bin" in message_text(app)))

```

**Decision**: The diff command still rejects binary files (`overlay_flows.py:155` unchanged), and `.bin` is not in `TEXT_SUFFIXES` and the content is binary bytes, so it is still judged non-text after sniffing. **Assertion still holds, no modification needed**.

### 3. Modify `tests/test_architecture.py`

**Append to the `UI_FROZEN_FILES["flows/overlay_flows.py"]` set** (`test_architecture.py:234-243`):

```python

"flows/overlay_flows.py": {

    "yate.editor_view",

    "yate.editor_view.commandline",

    "yate.editor_view.diffview",

    "yate.editor_view.find_replace",

    "yate.editor_view.hexview",  # NEW

    "yate.editor_view.manual",

    "yate.editor_view.modals",

    "yate.editor_view.palette",

    "yate.editor_view.screensaver",

},

```

**Note**: `flows/document_flows.py` does not add a new `editor_view` import (hex view opening now goes through callback injection), so no change to its registration is needed.

### 4. Repo-wide grep to verify old-behavior tests

**Verification list** (plan-a already covered `test_workspace_filter.py:486`, the remaining hits are listed here):

| File:line | Test name | Needs change? |

|---|---|---|

| `tests/test_workspace_filter.py:486` | `test_is_text_file_rejects_unknown_suffixes` | **Needs change** (already rewritten in plan-a) |

| `tests/test_diff_integration.py:131` | (comment, not assertion) | unchanged |

| `tools/smoke_test/scenarios/diffview.py:271` | (smoke scenario) | unchanged (diff still rejects binary) |

**Conclusion**: Apart from `test_workspace_filter.py:486`, no other test depends on the old behavior of "unknown extension + text content → rejected".

### 5. (Optional) Add smoke scenario `tools/smoke_test/scenarios/hexview.py`

**Scenario registration mechanism** (`tools/smoke_test/scenarios/__init__.py`):

- Each scenario module exports `SCENARIOS: list[Scenario]`;

- `__init__.py` concatenates them grouped by feature (core → edit → ... → diffview → integration → ...).

**Scenario design**:

```python

from tools.smoke_test.harness import Check, Scenario, new_app, snapshot_svg

from tools.smoke_test.scenarios._base import run_command



async def _hex_view_opens_for_binary(pilot, app):

    """Open a binary file in hex view; verify SVG contains offset:hex:ASCII."""

    # Create a binary fixture.

    bin_path = app.workspace.root / "test.bin" if app.workspace.root else Path("test.bin")

    bin_path.write_bytes(b"\x00\x01\x02\x03" * 16)

    # Open via :e command.

    await run_command(pilot, f"e {bin_path.name}")

    # Verify HexScreen is pushed (check SVG for offset pattern).

    svg = snapshot_svg(app)

    return [

        Check("hex_screen_pushed", True, "00000000:" in svg),

    ]



SCENARIOS = [

    Scenario(

        name="hex_view_opens_for_binary",

        fn=_hex_view_opens_for_binary,

        tags={"hex", "view"},

    ),

]

```

**Registration**: append to `tools/smoke_test/scenarios/__init__.py`:

```python

from tools.smoke_test.scenarios.hexview import SCENARIOS as _HEXVIEW

...

SCENARIOS: list[Scenario] = [

    ...

    *_HEXVIEW,  # Append after *_DIFFVIEW

]

```

**Judgment**: If the registration mechanism is complex or the smoke scenario is unstable, it may be judged optional and noted as such.

## Output

- Existing tests aligned with the new `is_text_file` semantics;

- `UI_FROZEN_FILES` registration complete;

- (Optional) new hex view smoke scenario added.

## Acceptance Commands

```powershell

cd D:\Programming\yate-hex-view

.venv\Scripts\python.exe -m pytest tests/test_diff_integration.py -q -n auto

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m tools.smoke_test run --jobs 4

```

Pass criteria:

- pytest exit code 0, all cases pass;

- No new architecture-test violations;

- Smoke scenarios pass (run from repo root, not `cd tools\smoke_test`).

## Risk List

| Risk | Mitigation |

|---|---|

| Smoke scenario actually depends on old behavior | Verify that diff's rejection of binary is unchanged, assertion still holds |

| `UI_FROZEN_FILES` registration omission | This wave explicitly lists the new key |

| New smoke scenario is unstable | Judge as optional, can be skipped on failure |

## Rollback Path

Restore `UI_FROZEN_FILES` in `tests/test_architecture.py` to roll back.

## Architecture Boundary Touched

- **R11**: `UI_FROZEN_FILES` registers the new `yate.editor_view.hexview` in `flows/overlay_flows.py`.

## 【Execute】【Review】Iteration Log Section

- 2026-10-24 main-agent re-review revision: unified smoke verification command to repo convention (`.venv\Scripts\python.exe -m tools.smoke_test run --jobs 4`);

  added optional smoke scenario `tools/smoke_test/scenarios/hexview.py`;

  repo-wide grep confirmed no other test depends on the old behavior (except `test_workspace_filter.py:486`).
