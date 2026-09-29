# Screensaver Branch Review P1–P7 Fix Plan

> Basis: the feat/fancy-sym branch review report (2026-09-28). The review already listed the issues and suggested fixes,
> and the user instruction "generate a fix plan, then fix P1-P7" constitutes scope approval; this document lands the fixes as verifiable steps.

## 1. Goals and Non-Goals

**Goals**: fix all 7 review items P1–P7, each independently verifiable; keep the full gates at
pyright strict 0 diagnostics + pytest all green.

**Non-goals**:
- No updating of the changelog / yaterc bilingual docs (following the convention of the user's separate "update docs" instruction);
- No changing of the existing `alt+shift+p` behavior (P6 only handles the newly added `alt+shift+s`);
- No touching of the roster data organization (review "long-term suggestion" item 3, explicitly kept as-is).

## 2. Chosen Fixes and Rejection Rationale

| # | Chosen approach | Rejected alternatives |
|---|---|---|
| P1 | Double protection: ① `ScreensaverScreen.__init__` deduplicates `characters` (`dict.fromkeys` preserving order); ② `shuffle_order` gains a pigeonhole guard: when the most frequent name count > `(n+1)//2` there is no solution, return as-is, never loop forever | Dedupe only on the screensaver side — `shuffle_order` is a public function and future callers could still trigger it; a loop-count fallback — returning a half-finished result with adjacent duplicates violates the function contract |
| P2 | `IdleTracker.due(threshold)` uses the constructor-injected clock to get the current time, removing the `now` parameter; app.py accordingly drops `import time` | Keep the dual clock entries — poke/due clocks can silently drift apart, redundant API |
| P3 | `on_mouse_move` adds `event.prevent_default()`, symmetric with `on_key` (full R10 semantics) | Keep as-is — a hidden default-behavior discrepancy |
| P4 | `_row_is_available` local variable `behind` → `tail_gap` (meaningful: the distance a walker's tail stays ahead when generating a column) | — |
| P5 | When a row-band unavailability rejection occurs, `self._bag.insert(0, name)` returns the name to the head of the bag (the name was never displayed, so the next hand-off retries it first) | Pick the row band before taking a name — `gap_floor = upper × (width + w_new)` depends on the new sprite's width, a circular dependency; using the widest sprite as a conservative floor would wrongly kill legitimate spawns; don't fix — the name gets burned, the rotation order drifts + `_last_name` gets polluted |
| P6 | Move the `alt+shift+s` interception block after the `prompt_bar.active_mode` early return (editor.py:683-686): while typing on the command line, keys bubble to the Input and no longer trigger the screensaver; the normal-mode path order is unchanged | Move `alt+shift+p` along with it — changes existing behavior, out of scope; don't fix — the screensaver popping up while typing a command is a real UX defect |
| P7 | Extract `YateApp._report_unknown_screen_saver_characters()`, called with one line from `__init__`; the docstring records the layering rationale that "the roster is only knowable at the shell layer" | Let config.py know about the roster — breaks the established decision that config does not depend on the sprite package (already declared in an app.py comment) |

## 3. Post-Fix Decision Flows (Mermaid)

```mermaid
flowchart TD
    A["advance_tick → hand-off triggered"] --> B["_next_name(taken)<br/>pop name from shuffle bag"]
    B --> C{"name is None?"}
    C -->|是| Z["return（everyone on stage）"]
    C -->|否| D["rows / travel / gap_floor"]
    D --> E{"available row band?"}
    E -->|否| F["bag.insert(0, name) return it (P5)<br/>return"]
    E -->|是| G["random row / spawn_at, enqueue Walker"]
    G --> H["_paint composes multiple sprites in same band"]
```

```mermaid
flowchart TD
    S["shuffle_order(names, rng, avoid)"] --> T{"< 2 names after dedup?"}
    T -->|是| R1["return as-is (single name cannot avoid adjacent duplicates)"]
    T -->|否| C{"most frequent name > (n+1)//2 ?<br/>（pigeonhole: no valid permutation）"}
    C -->|是| R2["return as-is, never loop forever (P1)"]
    C -->|否| L["repeatedly reshuffle until no adjacent duplicates and first element ≠ avoid"]
```

## 4. Step-by-Step Implementation Plan

### Step 1 — P1 (independent commit)
- **Files changed**: `yate/editor_sprites/characters.py` (+`Counter` import, pigeonhole guard, docstring revision),
  `yate/editor_view/screensaver.py` (one dedup line in `__init__`), `tests/test_editor_sprites.py`
  (+`test_shuffle_order_unsalvageable_multiset_returns_as_is`, in the same style as the existing shuffle tests).
- **Acceptance**: `.venv\Scripts\python.exe -m pyright` (three files) 0 diagnostics;
  `pytest tests/test_editor_sprites.py tests/test_screensaver.py -q` all green.
- **Commit**: `fix(sprites): make shuffle_order total for unsalvageable multisets`

### Step 2 — P2–P5 (independent commit)
- **Files changed**: `yate/services/idle_tracker.py` (due signature), `yate/app.py` (call site + drop `import time`),
  `tests/test_idle_tracker.py` (3 cases switched to single-clock driving), `yate/editor_view/screensaver.py` (three spots: P3/P4/P5).
- **Acceptance**: pyright (four files) 0 diagnostics; `pytest tests/test_idle_tracker.py tests/test_screensaver.py -q` all green.
- **Commit**: `refactor(screensaver): tighten tracker clocking and spawn bookkeeping`

### Step 3 — P6–P7 (independent commit)
- **Files changed**: `yate/editor.py` (move interception block down + one extra comment line), `yate/app.py` (extract private method).
- **Acceptance**: full pyright 0 diagnostics + full pytest all green.
- **Commit**: `fix(editor): keep alt+shift+s out of command-line editing`

### Step 4 — Wrap-up
- Full gates: `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` +
  `.venv\Scripts\python.exe -m pytest tests/ -q` (baseline 1344 passed / 7 skipped + 1 new case = 1345).
- Report the measured numbers; the four-piece doc set and backfilling the master plan await separate user instruction.

## 5. Risks and Rollback

- **P2 signature change**: the only product call site in the repo is app.py:283 (verified via grep), tests updated in sync; low risk.
- **P6 block relocation**: alt+shift combos have no raw-byte form and are unreachable via keymap routing (keyproto.legacy only maps
  single-modifier alt), so in command-line mode a bubbling key will no longer trigger the screensaver — the behavioral closure is argued.
- **P5 behavior change**: no test asserts rotation order; returning the name to the bag on rejection is pure gain.
- **Rollback**: the three commits are each independent, `git revert <hash>` reverts them one by one; 5 product files + 2 test files involved.

## 6. Self-Checks

- [x] Each step includes inputs/files/outputs/acceptance commands
- [x] Architecture compliance: characters.py / idle_tracker.py are both L0 pure logic (Counter is stdlib);
      P7 is an L4 private method with no new cross-layer imports; does not touch R2/R6/R10/R12/R13
- [x] Four qualities: robustness (P1/P5), maintainability (P2/P4/P7), performance (no hot-path changes), extensibility (shuffle_order contract completed)
- [x] Alternatives and rejection rationales listed
