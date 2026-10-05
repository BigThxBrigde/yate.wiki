# SP3 — manual Terminal Compatibility Annotation (D1=A)

> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: the document's self-description is consistent with the code artifacts.

> Estimate: 30min　|　Exclusive files: `yate/resources/manual.en.md`, `yate/resources/manual.zh.md`, `overview.md`/`README.zh.md` (if this key is listed)

## Goal

Document "which keys are limited by terminal capabilities" as user-visible documentation: `ctrl+1` (and the sibling kitty CSI-u encoded keys) is only available on kitty/CSI-u terminals;

Windows Terminal / conhost are unreachable due to lost modifier keys. `ctrl+/` and `ctrl+p` are available on all platforms (fixed by SP1/refactoring).

> **2026-09-28 verification note**: The "WT/conhost unreachable" conclusion of this SP **has been revised by subsequent PB2/PB6** — after the chord driver

> (`yate/keyproto/driver_windows.py`) + win32-input-mode frame decoding landed, `ctrl+1` is now reachable on Windows

> (real-device unattended acceptance 12/12 PASS, see the PB6 line in `keybinding-fix-wt-steps-plan-g.md`). The bilingual manual has been rewritten by PB4 to

> "Windows enables the chord driver by default, `Ctrl+1` is available; when falling back via `key_protocol = "legacy"` it is only available on kitty/CSI-u terminals"

> (`yate/resources/manual.en.md:374-385` / `manual.zh.md:358-368`). This section is retained as the user-facing documentation stance at that time.

## Implementation Steps

### Step 3.1　Locate the keybinding table

In `yate/resources/manual.en.md` / `manual.zh.md`, locate the vsc keybinding table (bindings come from `vsc.py:100-110`):

`ctrl+1` (focus editor), `ctrl+shift+e` (focus explorer), `ctrl+p` (quick open), `ctrl+/` (toggle keymap).

### Step 3.2　Add annotation (bilingual, structurally identical)

Append a "Terminal Compatibility" note below the keybinding table (English example shown, with the Chinese version translated in parallel):

> Keys encoded via the kitty keyboard protocol (CSI-u), such as `ctrl+1`, are only
>
> delivered by terminals that support it (kitty, WezTerm, WT ≥ 1.25 preview with the
>
> protocol active). Windows Terminal and classic conhost drop the ctrl modifier on
>
> digits, so `ctrl+1` does not reach yate there; use the command palette (`alt+shift+p`)
>
> or `:focus editor` instead. `ctrl+/`, `ctrl+p` and `ctrl+q`/`ctrl+w` work on all terminals.

Key points:

- Provide an **alternative path** (the `alt+shift+p` command palette / `:` command), not just "unsupported";

- Mention that the root-cause fix route in `win-keybinding-plan.md` may be placed in `.trae` docs rather than the user manual (the manual is for users and does not reference internal plans).

### Step 3.3　README keybinding quick reference

Check whether `overview.md` / `README.zh.md` list `ctrl+1`; if listed, add a similar one-line annotation such as `(CSI-u terminals)`; skip if not listed.

### Step 3.4　help panel verification (read-only check, no code changes)

After SP1, `ctrl+/` shows `<ctrl-/>` in the help panel; `ctrl+1` shows the `parse_key` output (kitty CSI-u string,

`key_name` falls through to the default branch and displays `<\x1b[49;5u>` — **known limitation**: not handled in this SP, registered as a "legacy item",

to be fundamentally fixed by the canonical name layer of plan B P1 (`aliases.CANONICAL_NAMES` rendering)).

## Testing

Document changes have no unit tests; run the existing changelog/documentation-related smoke tests (e.g. manual-related scenarios in `tools/smoke_test`):

```powershell

.venv\Scripts\python.exe -m pytest tests\ -q

```

(Run the full suite once to confirm the documentation changes did not touch code paths.)

## Acceptance Criteria

- [ ] Both the bilingual manual entries contain the terminal compatibility note and the translations are structurally identical;

- [ ] An alternative operation path for `ctrl+1` is provided;

- [ ] `pytest tests/ -q` is fully green.

## Rollback

Single commit revert (documentation only).
