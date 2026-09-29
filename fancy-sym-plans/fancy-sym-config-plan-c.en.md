# plan_C: yaterc `screen_saver` dictionary config

- **Status: completed (2026-09-27, commit `5937ce4`; deviation: `screen_saver` uses a
  `language_servers`-style dedicated extractor, not added to `_KNOWN_OPTIONS`, see main plan §8)**
- Parent: [README](overview.md) / main plan §4.3
- Effort: **small**　|　Dependencies: none (can run in parallel with plan_A)

## Goal

yaterc supports dictionary-style screensaver config; `YateConfig` gains a frozen dataclass field;
invalid values go into `config.errors` without crashing.

```python
screen_saver = {
    "enable": True,       # master switch (default True; False = fully off, including the shortcut)
    "interval": 120,      # seconds of no input before auto-triggering; 0 = manual Alt+Shift+S only
    "switch": 10,         # minimum display seconds per sprite
    "characters": [],     # character-name whitelist; empty = all
}
```

## Changed-file list (only these)

| File | Action | Description |
|---|---|---|
| `yate/config.py` | modify | `@dataclass(frozen=True) class ScreenSaverConfig` (enable/interval/switch/characters); `YateConfig.screen_saver` field; `_KNOWN_OPTIONS` gains `"screen_saver"`; `_extract_screen_saver(raw)`: error on non-dict, error per unknown key, type validation (bool/int[0–3600]/int[0–3600]/list[str]), defaults for missing keys; module docstring options table gains an entry |
| `tests/test_config.py` | modify | Five cases (see acceptance) |

## Design constraints

- config keeps **zero character knowledge**: `characters` only gets `list[str]` type validation;
  whitelist membership is checked at plan_D's L4 assembly point via `character_names()`.
- `bool` is a subclass of `int`: interval/switch explicitly exclude bool (same guard as the existing
  `tab_width`).

## Implementation steps

1. `ScreenSaverConfig` + field + `_KNOWN_OPTIONS`.
2. `_extract_screen_saver` (aligned with the shape of the existing `_extract_*` functions: return
   `(value | None, error | None)` or follow the current signature).
3. Sync the docstring options table and example.
4. Five test cases.

## Acceptance commands

```powershell
.venv\Scripts\python.exe -m pytest tests/test_config.py -q
.venv\Scripts\python.exe -m pyright yate/config.py
```

Test cases: ① absent = defaults; ② valid dict with all four keys parsed; ③ unknown key →
errors contains the key name; ④ invalid type (interval="x", enable=1, characters="mario")
→ errors; ⑤ non-dict (`screen_saver = True`) → errors.

## Rollback

Single-file incremental change; revert removes it.
