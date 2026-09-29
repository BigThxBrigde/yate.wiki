# SP3 — manual Terminal-Compatibility Annotations (D1=A)

> Prerequisites: SP1 and SP2 committed
> Estimate: 30min　|　Exclusive files: `yate/resources/manual.en.md`, `yate/resources/manual.zh.md`, `overview.md`/`README.zh.md` (if the key is listed)

## Goal

Turn "which keys are limited by terminal capabilities" into user-visible documentation: `ctrl+1` (and same-family kitty CSI-u encoded keys) is only available on kitty/CSI-u terminals;
Windows Terminal / conhost cannot reach it because the modifier is lost. `ctrl+/` and `ctrl+p` work on all platforms (fixed by SP1/refactor).

> **2026-09-28 verification addendum**: this SP's "WT/conhost unreachable" conclusion **has been superseded by the later PB2/PB6** — after the chord driver
> (`yate/keyproto/driver_windows.py`) + win32-input-mode frame decoding landed, `ctrl+1` is now reachable on Windows
> (unattended real-machine acceptance 12/12 PASS, see `keybinding-fix-wt-steps-plan-g.md` PB6 row). The bilingual manual has been rewritten by PB4 as
> "Windows enables the chord driver by default, so `Ctrl+1` works; with the `key_protocol = "legacy"` fallback it is only available on kitty/CSI-u terminals"
> (`yate/resources/manual.en.md:374-385` / `manual.zh.md:358-368`). This section is kept as the user-doc wording of the time.

## Implementation Steps

### Step 3.1　Locate the key tables

In `yate/resources/manual.en.md` / `manual.zh.md`, locate the vsc key table (bindings come from `vsc.py:100-110`):
`ctrl+1` (focus editor), `ctrl+shift+e` (focus explorer), `ctrl+p` (quick open), `ctrl+/` (toggle keymap).

### Step 3.2　Add the annotation (bilingual, structurally parallel)

Append a "terminal compatibility" note below the key table (English example below; the Chinese version mirrors it):

> Keys encoded via the kitty keyboard protocol (CSI-u), such as `ctrl+1`, are only
> delivered by terminals that support it (kitty, WezTerm, WT ≥ 1.25 preview with the
> protocol active). Windows Terminal and classic conhost drop the ctrl modifier on
> digits, so `ctrl+1` does not reach yate there; use the command palette (`alt+shift+p`)
> or `:focus editor` instead. `ctrl+/`, `ctrl+p` and `ctrl+q`/`ctrl+w` work on all terminals.

Key points:
- Give an **alternative path** (`alt+shift+p` command palette / `:` commands), not just "unsupported";
- Mention that the permanent fix described in `win-keybinding-plan.md` can be placed in `.trae` docs rather than the user manual (the manual targets users and does not reference internal plans).

### Step 3.3　README key quick reference

Check whether `overview.md` / `README.zh.md` list `ctrl+1`; if so, add a similar `(CSI-u terminals)` annotation on the same line; if not listed, skip.

### Step 3.4　help panel check (read-only verification, no code changes)

After SP1, the help panel shows `<ctrl-/>` for `ctrl+/`; `ctrl+1` shows the `parse_key` output (kitty CSI-u string,
`key_name` falls to the default branch and displays `<\x1b[49;5u>` — **known limitation**: not handled in this SP; logged under "leftover items",
to be fixed permanently by the canonical-name layer of Plan B P1 (rendered via `aliases.CANONICAL_NAMES`)).

## Tests

Documentation changes have no unit tests; run the existing changelog/doc-related smoke tests (e.g. the scenarios in `tools/smoke_test` that involve the manual):

```powershell
d:\Programming\yate\.venv\Scripts\python.exe -m pytest tests\ -q
```

(Run once in full to confirm the documentation changes did not touch code paths.)

## Acceptance Criteria

- [ ] Both the bilingual manuals contain the terminal-compatibility note with structurally parallel translations;
- [ ] An alternative operation path for `ctrl+1` is provided;
- [ ] `pytest tests/ -q` all green.

## Rollback

Single-commit revert (docs-only).
