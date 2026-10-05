# screensaver Branch Review P1–P7 Fix Plan

> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: document self-statement matches code artifacts.

> The user instruction "generate a fix plan, then fix P1-P7" constitutes scope approval; this document records the fix approach as verifiable steps.

## I. Goals and Non-Goals

**Goals**: Fix all 7 items in review P1–P7, each independently verifiable; full gate remains

pyright strict 0 diagnostics + pytest all green.

**Non-goals**:

- Do not update changelog / yaterc bilingual docs (following the convention of the user's separate "update docs" instruction);

- Do not change `alt+shift+p` existing behavior (P6 only handles the newly added `alt+shift+s`);

- Do not touch roster data organization (review "long-term suggestion" #3, explicitly maintain status quo).

## II. Per-Item Fix Approach and Rejection Rationale

| # | Selected Approach | Rejected Alternatives |
|---|---|---|
| P1 | Belt and suspenders: ① `ScreensaverScreen.__init__` deduplicates `characters` (`dict.fromkeys` preserves order); ② `shuffle_order` adds pigeonhole guard: when the most frequent name count > `(n+1)//2` there is no solution, return as-is directly, never infinite loop | Only deduplicate on screensaver side — `shuffle_order` is a public function, future callers could still trigger; loop cap as fallback — returning a half-finished product with adjacent duplicates violates the function contract |
| P2 | `IdleTracker.due(threshold)` uses the constructively injected clock to get current time, remove `now` parameter; app.py removes `import time` accordingly | Keep dual-clock entry — poke/due clocks can silently drift, redundant API |
| P3 | `on_mouse_move` adds `event.prevent_default()`, symmetric with `on_key` (R10 full semantics) | Keep as-is — hidden default behavior difference |
| P4 | `_row_is_available` local variable `behind` → `tail_gap` (real meaning: distance the walker's tail leads ahead to produce a column) | —— |
| P5 | When a row band is unavailable and spawn is rejected, `self._bag.insert(0, name)` returns the name to the front of the bag (the name was never shown, retries with priority on next hand-off) | Pick row band first then take name — `gap_floor = upper × (width + w_new)` depends on the new sprite width, circular dependency; using the widest sprite for a conservative floor would wrongly kill valid spawns; don't fix — name gets burned, rotation sequence drifts + `_last_name` pollution |
| P6 | Move the `alt+shift+s` interception block to after `prompt_bar.active_mode` early return (editor.py:683-686): in command-line input the key bubbles to Input, no longer triggers screensaver; normal-mode path order unchanged | Move `alt+shift+p` together — changes existing behavior, out of scope; don't fix — popping screensaver during command input is a real UX defect |
| P7 | Extract `YateApp._report_unknown_screen_saver_characters()`, one-line call in `__init__`; docstring records the layering rationale "roster only known at shell layer" | Let config.py know roster — breaks the established decision that config does not depend on the sprite package (declared in app.py comment) |

## III. Post-Fix Decision Flow (Mermaid)

```mermaid
flowchart TD
    A["advance_tick → hand-off trigger"] --> B["_next_name(taken)<br/>pop name from shuffle bag"]
    B --> C{"name is None?"}
    C -->|是| Z["return（all on stage）"]
    C -->|否| D["rows / travel / gap_floor"]
    D --> E{"available row band exists?"}
    E -->|否| F["bag.insert(0, name) return (P5)<br/>return"]
    E -->|是| G["random row / spawn_at, enqueue Walker"]
    G --> H["_paint composite multiple sprites on same band"]
```

```mermaid
flowchart TD
    S["shuffle_order(names, rng, avoid)"] --> T{"< 2 names after dedup?"}
    T -->|是| R1["return as-is (single name cannot avoid adjacent duplicates)"]
    T -->|否| C{"most frequent name > (n+1)//2 ?<br/>（pigeonhole: no valid permutation）"}
    C -->|是| R2["return as-is, never infinite loop (P1)"]
    C -->|否| L["reshuffle until no adjacent duplicates and first element ≠ avoid"]
```

## IV. Step-by-Step Implementation Plan

### Step 1 — P1 (Independent Commit)

- **Files changed**: `yate/editor_sprites/characters.py` (+`Counter` import, pigeonhole guard, docstring revision),

  `yate/editor_view/screensaver.py` (`__init__` dedup one line), `tests/test_editor_sprites.py`

  (+`test_shuffle_order_unsalvageable_multiset_returns_as_is`, same style as existing shuffle tests).

- **Acceptance**: `.venv\Scripts\python.exe -m pyright` (three files) 0 diagnostics;

  `pytest tests/test_editor_sprites.py tests/test_screensaver.py -q` all green.

- **Commit**: `fix(sprites): make shuffle_order total for unsalvageable multisets`

### Step 2 — P2–P5 (Independent Commit)

- **Files changed**: `yate/services/idle_tracker.py` (due signature), `yate/app.py` (call site + remove `import time`),

  `tests/test_idle_tracker.py` (3 cases changed to single-clock driven), `yate/editor_view/screensaver.py` (P3/P4/P5 three places).

- **Acceptance**: pyright (four files) 0 diagnostics; `pytest tests/test_idle_tracker.py tests/test_screensaver.py -q` all green.

- **Commit**: `refactor(screensaver): tighten tracker clocking and spawn bookkeeping`

### Step 3 — P6–P7 (Independent Commit)

- **Files changed**: `yate/editor.py` (move interception block down + add one comment line), `yate/app.py` (extract private method).

- **Acceptance**: full pyright 0 diagnostics + full pytest all green.

- **Commit**: `fix(editor): keep alt+shift+s out of command-line editing`

### Step 4 — Wrap-Up

- Full gate: `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` +

  `.venv\Scripts\python.exe -m pytest tests/ -q` (baseline 1344 passed / 7 skipped + 1 new case = 1345).

- Report measured numbers; documentation bundle of four and main plan backfill await separate user instruction.

## V. Risks and Rollback

- **P2 signature change**: only product call site in the repo is app.py:283 (grep evidence collected), tests changed in sync; low risk.

- **P6 block moved down**: alt+shift combos have no raw byte form, keymap routing unreachable (keyproto.legacy only maps

  single-modifier alt), after key bubbles in command-line mode it will no longer trigger screensaver — behavior closure argued.

- **P5 behavior change**: no test asserts rotation order; returning name to bag on rejection is pure gain.

- **Rollback**: three commits are each independent, `git revert <hash>` reverts them one by one; involves 5 product files + 2 test files.

## VI. Self-Check

- [x] Each step includes input/file/output/acceptance commands

- [x] Architecture compliance: characters.py / idle_tracker.py are both L0 pure logic (Counter is stdlib);

      P7 is an L4 private method, no new cross-layer imports; does not touch R2/R6/R10/R12/R13

- [x] Four properties: robustness (P1/P5), maintainability (P2/P4/P7), performance (no hot-path change), extensibility (shuffle_order contract completed)

- [x] Alternatives and rejection rationale listed
