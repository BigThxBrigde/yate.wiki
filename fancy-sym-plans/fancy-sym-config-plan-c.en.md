# plan_C: yaterc `screen_saver` dictionary configuration


> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documentation self-description is consistent with code artifacts.

  `language_servers`-style dedicated extraction, not added to `_KNOWN_OPTIONS`; see main plan §8)**

- Parent: [README](overview.md) / main plan §4.3

- Effort: **Small**｜Dependencies: none (can run in parallel with plan_A)


## Goal


yaterc supports dictionary-style screen saver configuration; `YateConfig` adds a frozen dataclass field;

invalid values go into `config.errors` without crashing.


```python

screen_saver = {

    "enable": True,       # 总开关（默认 True；False = 完全关闭，含快捷键）

    "interval": 120,      # 无输入自动触发秒数；0 = 仅手动 Alt+Shift+S

    "switch": 10,         # 每只精灵保底展示秒数

    "characters": [],     # 角色名白名单；空 = 全部

}

```


## Changed Files (only these)


| File | Action | Content |
|---|---|---|
| `yate/config.py` | Modify | `@dataclass(frozen=True) class ScreenSaverConfig` (enable/interval/switch/characters); `YateConfig.screen_saver` field; add `"screen_saver"` to `_KNOWN_OPTIONS`; `_extract_screen_saver(raw)`: error on non-dict, error per unknown key, type validation (bool/int[0–3600]/int[0–3600]/list[str]), default on missing keys; add entry to module docstring option table |
| `tests/test_config.py` | Modify | Five test cases (see acceptance) |


## Design Constraints


- config retains **zero character knowledge**: `characters` only performs `list[str]` type validation;

  membership validation of the list happens at plan_D's L4 assembly point via `character_names()` comparison.

- `bool` is a subclass of `int`: interval/switch explicitly exclude bool (same guard as existing

  `tab_width`).


## Implementation Steps


1. `ScreenSaverConfig` + field + `_KNOWN_OPTIONS`.

2. `_extract_screen_saver` (align with existing `_extract_*` function shape: return

   `(value | None, error | None)` or per existing signature).

3. Sync docstring option table and examples.

4. Test five cases.


## Acceptance Commands


```powershell

.venv\Scripts\python.exe -m pytest tests/test_config.py -q

.venv\Scripts\python.exe -m pyright yate/config.py

```

Test cases: ① default = default values; ② valid dict with all four keys parsed; ③ unknown key →

errors contains the key name; ④ invalid type (interval="x", enable=1, characters="mario")

→ errors; ⑤ non-dict (`screen_saver = True`) → errors.


## Rollback


Single-file incremental change; revert to remove.
