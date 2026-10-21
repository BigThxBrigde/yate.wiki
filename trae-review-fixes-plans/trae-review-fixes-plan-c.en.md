# plan-c (W-C): Top-level modules / flows / keymaps — 7 items

- Wave: W-C (depends on W-A; runs in parallel with W-B / W-D)

- Exclusive files (**only modify these**): `yate/keymaps/vim.py`, `yate/keymaps/registry.py`, `yate/flows/document_flows.py`,

  `yate/yaterc.py`, `yate/session.py`, `yate/app.py`;

  Tests: `tests/test_vim_keymap.py`, `tests/test_keymap_set.py`, `tests/test_session.py`,

  `tests/test_yaterc_options.py`, `tests/test_app_textual.py`

- Input: review records §四 B-2, §五 M-5/M-6, §六 m-7/m-16/m-21/m-22

## 1. B-2 (BLOCKER) `yate/keymaps/vim.py:1241-1248` `{count}G` out-of-bounds

**Fix**:

```python

if count is not None:

    r = max(0, min(count - 1, len(buf.lines) - 1))

else:

    r = len(buf.lines) - 1

```

(Both the `select` branch at :1245 and the normal branch at :1248 share the clamped `r`.)

**Regression tests** (`tests/test_vim_keymap.py`, must be red before fix):

- `test_gg_with_count_beyond_the_last_line_clamps_to_the_last_line` (3-line doc `5G` → cursor `(2, …)`, no exception)

- `test_visual_G_with_count_beyond_the_last_line_clamps` (VISUAL mode `5G`)

- existing `2G` / `3gg` cases stay green

## 2. M-5 (MAJOR) `yate/flows/document_flows.py:400` `:saveas` does not expand `~`

**Fix**: `path = Path(text)` → `path = self.resolve_input_path(Path(text))`

(The same file at :101-115 already implements `expanduser` + workspace root resolution; `:e` uses the same entry point.)

**Regression tests** (`tests/test_app_textual.py` or this flow's existing test file):

- `test_saveas_expands_a_home_relative_path` (fake HOME/`Path.home` via `tmp_path`, `~` path lands in home dir)

- `test_saveas_resolves_a_relative_path_against_the_workspace_root` (cwd differs from workspace root, file lands at workspace root)

- if existing `:saveas` cases pinned "resolve by cwd", update assertions to new semantics and record in the deviations section

## 3. M-6 (MAJOR) `yate/yaterc.py:201-208` extraction-phase exceptions not caught

**Fix**: wrap the four extraction calls in try (per-file sections + final options section), convert exceptions to `config.errors`:

```python

        config.sources.append(path)

        try:

            _extract_extensions(namespace, config, path.parent)

            _extract_theme_dirs(namespace, config, path.parent)

            _extract_disabled_extensions(namespace, config)

        except Exception as exc:  # noqa: BLE001 - rc values are user data

            config.errors.append(f"{path}: {type(exc).__name__}: {exc}")

            continue

    ...

    try:

        _extract_options(namespace, config)

    except Exception as exc:  # noqa: BLE001 - rc values are user data

        config.errors.append(f"{type(exc).__name__}: {exc}")

```

**Regression tests** (`tests/test_yaterc_options.py`):

`test_mixed_key_types_in_screen_saver_are_reported_not_raised` (`screen_saver = {1: True, "x": 1}` →

`load_yaterc` returns config, `config.errors` non-empty, process does not raise).

## 4. m-7 (MINOR) `yate/keymaps/vim.py:388,674,1093,1348` bare `assert`

**Fix**: replace each with an explicit guard, keeping behavior consistent before/after `-O`:

- :388 / :674: `if <condition> is None: return False` (dispatch-not-consumed semantics);

- :1093: `if self.last_find is None: return`;

- :1348: `if <condition> is None: return`.

Do not introduce new exception types; do not change the normal path.

**Regression tests**: all existing `tests/test_vim_keymap.py` cases green (no new cases; behavior equivalent,

spot-check with `python -O -m pytest tests/test_vim_keymap.py -q --cov-fail-under=0`).

## 5. m-16 (MINOR) `yate/session.py:211` repeated `resolve()` inside loop

**Fix**: hoist `target = old.resolve()` before the `for`, compare `doc.resolved_path == target` inside the loop.

**Regression tests**: all existing `tests/test_session.py` cases green.

## 6. m-21 (MINOR) `yate/app.py:175,293` missing `@override`

**Fix**: add `@override` to `watch_theme` and `on_key` (`typing.override` already imported in this file or add as needed).

First verify the base class indeed has same-named members (Textual `App.watch_theme` / `App.on_key`); otherwise do not add (expected to exist).

## 7. m-22 (MINOR) `yate/keymaps/registry.py:9-11` excess blank lines

**Fix**: remove one blank line between `from __future__ import annotations` and the next import group (1 line between groups).

## Acceptance commands

```powershell

.\.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.\.venv\Scripts\python.exe -m pytest tests/test_vim_keymap.py tests/test_keymap_set.py tests/test_session.py tests/test_yaterc_options.py tests/test_app_textual.py -q --cov-fail-under=0

.\.venv\Scripts\python.exe -O -m pytest tests/test_vim_keymap.py -q --cov-fail-under=0

```

## Risks and rollback

- `m-7` changing assert to "silent return" may mask real invariant violations: when the guard branch is hit, behavior must stay consistent with

  the original under `-O` (originally "assertion fails → raise AssertionError", now "return directly without consuming").

  If an assertion is a **must-hold** invariant, use `raise RuntimeError(...)` instead of return, and explain in the deviations section.

- `M-5` changes path semantics affecting `:saveas` relative-path base; requires one-time review of existing cases and manual wording.

- Rollback: per-item `git revert`.
