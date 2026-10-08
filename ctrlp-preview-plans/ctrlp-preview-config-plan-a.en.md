# plan-a: `file_preview` Configuration Layer (L0)



> See `overview.md` for the master plan. Prerequisites: none (first wave).



## I. Goal



Add a `file_preview` dict option to yaterc and provide a `FilePreviewConfig` type:

parsing, validation, defaults, and error reporting all in place, with tests pinning down the semantics. This wave does **not touch any UI**.



## II. Exclusive File List



- `yate/config.py` (modified)

- `tests/test_config.py` (modified)



## III. Per-File Change Details



### `yate/config.py`



1. **Module docstring**: after the `screen_saver` block in the yaterc example code block, add a

   `file_preview` block (consistent with §IV defaults, with comments explaining the meaning of each key).

2. **Add a frozen dataclass** (immediately after `ScreenSaverConfig`):



   ```python

   @dataclass(frozen=True)

   class FilePreviewConfig:

       """Resolved ``file_preview`` dict option (ctrl+p preview pane)."""



       enable: bool = True

       position: str = "right"     # "right" | "left"

       size: int = 40              # percent of palette width, 10-80

       max_lines: int = 2000       # read/tokenize line cap

       max_size: int = 1048576     # byte cap before refusing to read

   ```



3. **Add field to `YateConfig`** (after the `screen_saver` field):



   ```python

   #: Ctrl+p preview pane settings (the ``file_preview`` dict option).

   file_preview: FilePreviewConfig = field(default_factory=FilePreviewConfig)

   ```



4. **Add `_extract_file_preview(namespace, config)`**, with skeleton aligned to

   `_extract_screen_saver` (config.py:446-561):

   - `raw is None` → return directly (undeclared keeps default);

   - non-`dict` → `config.errors.append(f"file_preview must be a dict, got {raw!r}")` reject the whole package;

   - known keys = `("enable", "position", "size", "max_lines", "max_size")`,

     unknown reports `file_preview has unknown keys: [...]` (sorted);

   - `enable`: only `bool` accepted, otherwise report error and fall back to `True`;

   - `position`: only `str` and ∈ `("right", "left")`, otherwise report error and fall back to `"right"`;

   - `size`: `int` and not `bool` and `10 <= v <= 80`, otherwise report error and fall back to 40;

   - `max_lines`: `int` and not `bool` and `1 <= v <= 100_000`, otherwise fall back to 2000;

   - `max_size`: `int` and not `bool` and `1024 <= v <= 16_777_216`, otherwise fall back to `1_048_576`;

   - after all pass, `config.file_preview = FilePreviewConfig(...)` **replace the whole dict**

     (consistent with `screen_saver`'s "later valid declaration wins" semantics);

   - docstring in prose style (PEP 257 project style: no `:param:` blocks), stating

     "omitted keys keep their defaults; bad keys are reported and fall back individually; a later valid declaration replaces the whole."

5. **Hook up**: at the end of `_extract_options()` (config.py:564) call

   `_extract_file_preview(namespace, config)`.



### `tests/test_config.py`



Add a test case group (immediately after the screen_saver group, reusing the `_load` helper, with the comment separator

`# --- file_preview option ---`):



| Test Case | Assertion |

|---|---|

| `test_file_preview_defaults` | `cfg.YateConfig().file_preview` five fields equal `FilePreviewConfig()` defaults |

| `test_file_preview_absent_keeps_defaults` | no rc declaration → `== cfg.FilePreviewConfig()` |

| `test_file_preview_full_valid_dict` | all five keys given valid values → each field takes effect |

| `test_file_preview_partial_dict_keeps_defaults` | only `{"size": 60}` given → size=60, rest default |

| `test_file_preview_unknown_key_reported` | `{"width": 50}` → errors contains "unknown keys", rest of fields default |

| `test_file_preview_not_a_dict_reported` | `file_preview = True` → errors contains "must be a dict", config reverts to default |

| `test_file_preview_bad_position_rejected` | `{"position": "up"}` → error, position reverts to "right" |

| `test_file_preview_bad_size_rejected` | `{"size": True}` / `{"size": 5}` / `{"size": 90}` → error and fall back to 40 (bool masquerading as int is detected) |

| `test_file_preview_bad_limits_rejected` | `max_lines=0`, `max_size=1` each report error and fall back |

| `test_file_preview_later_declaration_replaces` | two rc declarations in sequence → the second valid declaration takes effect as a whole |



## IV. Architecture Boundary Self-Check



- R4: `config.py` has no new imports, does not touch `editor_view` ✓

- §III.6 (prefer functions over classes): parsing is a module-level function, dataclass only carries data ✓

- python-coding-style §2.5: dataclass has docstring; §1.4: error messages use f-strings

  (not log calls, allowed) ✓

- Complete type annotations, pyright strict zero diagnostics ✓



## V. Acceptance Commands (within worktree)



```powershell

.venv\Scripts\python.exe -m pytest tests/test_config.py -q

.venv\Scripts\python.exe -m pyright yate/config.py tests/test_config.py

```



Expected: pytest all green (existing cases no regression), pyright zero diagnostics.



## VI. Rollback



Independent commit `feat(config): add file_preview dict option`; `git revert` yields a clean rollback,

with no cross-wave coupling.
