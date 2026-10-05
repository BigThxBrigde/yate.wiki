# plan_E: Documentation (yaterc / README / CHANGELOG)



> **Implementation status**: ✅ Implemented — 2026-10-05 full review: documentation self-description is consistent with code artifacts.

- Parent: [README](overview.md)

- Effort: **Small** | Depends on: plan_A–D all complete



## Goal



Users can discover and configure the screensaver from the documentation; copyright attribution is persisted (main plan §2.4).



## Changed Files List (only these)



| File | Content |

|---|---|

| `yate/docs/yaterc.en.md` | `screen_saver` dictionary example + four-key description table |

| `yate/docs/yaterc.zh.md` | Same as above (Chinese) |

| `overview.md` | Features add "Screensaver mode" section: `Alt+Shift+S`, idle trigger, 27 characters, yaterc example; `Inspired by Joel Yliluoma's "that_editor" (https://github.com/bisqwit/that_editor)` attribution; note that the characters are tribute-style original approximate drawings |

| `README.zh.md` | Same as above (Chinese) |

| `yate/resources/changelog.en.md` | Unreleased add English entry (feat screensaver + tools.pack rosters + config), including attribution (embedded changelog, read by the `show_changelog` viewer) |

| `yate/resources/changelog.zh.md` | Same as above (Chinese) |

| `CHANGELOG.md` | Sync English entry (root mirror, convention since v0.2.6) |

| `CHANGELOG.zh.md` | Sync Chinese entry |



## Implementation Steps



1. yaterc bilingual documentation (placed after the existing options table).

2. README bilingual (screenshot placeholder: optionally run `.venv\Scripts\python.exe -m tools.pack

   rosters` to generate roster.svg and attach it to docs).

3. CHANGELOG entry.



## Acceptance



```powershell

.venv\Scripts\python.exe -m pytest tests/ -q        # documentation does not break any tests

```



Manual check: the three documentation examples can be directly pasted into yaterc to take effect (dictionary colon syntax);

attribution appears in README×2 and CHANGELOG.



## Rollback



Pure documentation, revert to remove.
