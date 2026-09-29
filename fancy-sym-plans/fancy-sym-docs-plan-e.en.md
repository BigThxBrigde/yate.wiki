# plan_E: Documentation (yaterc / README / CHANGELOG)

- **Status: Completed (2026-09-27, commit `43a5c88`)**
- Parent: [README](overview.md)
- Effort: **Small** | Dependencies: plan_A–D all completed

## Goal

Users can discover and configure the screensaver from the documentation; copyright attribution is committed to disk (main plan §2.4).

## Change File List (only these are changed)

| File | Content |
|---|---|
| `yate/docs/yaterc.en.md` | `screen_saver` dictionary example + four-key description table |
| `yate/docs/yaterc.zh.md` | Same as above (Chinese) |
| `overview.md` | Features gains a "Screensaver mode" subsection: `Alt+Shift+S`, idle trigger, 27 characters, yaterc example; `Inspired by Joel Yliluoma's "that_editor" (https://github.com/bisqwit/that_editor)` attribution; note that the characters are tribute-style original approximations |
| `README.zh.md` | Same as above (Chinese) |
| `yate/resources/changelog.en.md` | Unreleased gains an English entry (feat screensaver + tools.pack rosters + configuration), including attribution (embedded changelog, read by the `show_changelog` viewer) |
| `yate/resources/changelog.zh.md` | Same as above (Chinese) |
| `CHANGELOG.md` | Sync English entry (root-directory mirror, convention since v0.2.6) |
| `CHANGELOG.zh.md` | Sync Chinese entry |

## Implementation Steps

1. Bilingual yaterc documentation (placed after the existing options table).
2. Bilingual README (screenshot placeholder: optionally run `.venv\Scripts\python.exe -m tools.pack
   rosters` to generate roster.svg and attach it to docs).
3. CHANGELOG entries.

## Acceptance

```powershell
.venv\Scripts\python.exe -m pytest tests/ -q        # Documentation breaks no tests
```

Manual check: the examples in the three documents can be pasted directly into yaterc and take effect (dictionary colon syntax);
attribution appears in README ×2 and CHANGELOG.

## Rollback

Pure documentation; a revert removes it.
