# plan-b: Confirm each replacement individually (wave-2)

> For the overview, see [overview.md](overview.md). Wave: wave-2 (runs in parallel with plan-c; files do not overlap; no data dependency on plan-a — it only consumes the existing `replace_current` / `replace_all` / `next` from search.py).

## 1. Input

- Overview D1/D2/D2b, F1/F4/F5/F6/F7;

- [prompt_flows.py](../../yate/flows/prompt_flows.py) (145 lines):

  `_do_replace` (L94-103) currently does two-step prompt then directly calls `replace_all`;

- [commandline.py](../../yate/editor_view/commandline.py): `PREFIXES`

  (L36-50), `CommandInput.on_key` (L153-188), `PromptBar.activate`

  (L267-305), `_show_message` (L317-326, which hides the input — progress display can only go through `input.placeholder`).

## 2. Exclusive file change list

| File | Action |
|---|---|
| `yate/editor_view/commandline.py` | Modify (`PREFIXES` +1 line; `activate` adds `on_key` parameter; `CommandInput.on_key` adds hook; cleanup point +1 line, delta ≤30 lines) |
| `yate/flows/prompt_flows.py` | Modify (`_do_replace` rework + confirm-loop private method, delta ≤120 lines) |
| `tests/test_app_find.py` | Append pilot test cases (test file; exclusive to this wave, does not overlap with plan-c's `test_app_find_replace.py`) |

## 3. Specific changes

### 3.1 `yate/editor_view/commandline.py`

1. `PREFIXES` (L36-50) append one line:

```python

"replace_confirm": ("Replace:", "accent2"),

```

1. `PromptBar.__init__` (L199-225) callback fields section append:

```python

#: Single-key confirm hook (confirm-style prompts); receives the raw
#: event.key, returns True when the key was consumed.
self._on_key: Callable[[str], bool] | None = None

```

1. `activate` (L267-305) signature append keyword argument

   `on_key: Callable[[str], bool] | None = None`, and in the function body add

   `self._on_key = on_key` next to `self._on_changed = on_changed`.

   Add one sentence to the docstring: *"on_key* (confirm prompts) intercepts every key

   before the Input sees it; returning True consumes the key."*

2. `CommandInput.on_key` (L153-188) **insert the hook at the very beginning of the method body** (before

   the escape/ctrl+c branches, so the confirm state can intercept escape):

```python

hook = self.bar._on_key
if hook is not None and hook(event.key):
    event.stop()
    event.prevent_default()
    return

```

   When `on_key` is not passed (all existing prompt modes), the hook is None and behavior is unchanged (R10:

   only stop when consumed, no unconditional interception).

1. Cleanup point: in `_show_message` (L317-326) and `cancel` (L344-349), next to

   `self._on_submit = None` add `self._on_key = None` (message/exit unloads the hook to prevent dangling callbacks).

### 3.2 `yate/flows/prompt_flows.py`

1. `_do_replace` (L94-103) rework into confirm-loop startup (read_only guard and

   0-match warn semantics preserved):

```python

def _do_replace(self, find: str, replacement: str) -> None:
    if self.session.buffer.read_only:
        self._readonly_notice()
        return

    matches = self.session.search.update(find, self.session.buffer)
    if not matches:
        self._message(f"no matches for {find!r}", "warn")
        return

    self._replacement = replacement
    self._confirm_total = len(matches)
    self._confirm_done = 0

    self.prompt.activate(
        "replace_confirm",
        placeholder="",
        on_key=self._confirm_step,
    )
    self._advance()

```

   New private state fields (`__init__` or class attribute declarations):

   `self._replacement: str = ""`, `self._confirm_total: int = 0`,

   `self._confirm_done: int = 0`.

1. Add private methods (semantics belong to the flow; the component does not know the meaning of y/n/a/q):

```python

def _confirm_step(self, key: str) -> bool:
    """One keypress of the per-match confirm loop; True = consumed."""
    if key == "y":
        if self.session.search.replace_current(
            self.session.buffer, self._replacement
        ):
            self._confirm_done += 1
        self._finish_or_advance()
        return True

    if key == "n":
        self._confirm_done += 1  # skip the match _advance selected
        self._finish_or_advance()
        return True

    if key == "a":
        count = self.session.search.replace_all(
            self.session.buffer, self._replacement
        )
        self._end_confirm(
            f"replaced {count} occurrence(s) of "
            f"{self.session.search.query!r}"
        )
        return True

    if key in ("q", "escape", "ctrl+c"):
        self._end_confirm("replace cancelled")
        return True

    if key in ("enter",) or (len(key) == 1 and key.isprintable()):
        return True  # swallow stray keys; the Input stays empty

    return False  # up/down/history etc. fall through



def _advance(self) -> None:
    """Select the next unconfirmed match and show loop progress."""
    match = self.session.search.next(self.session.buffer, forward=True)
    if match is None:
        self._end_confirm("no further matches")
        return

    self.prompt.input.placeholder = (
        f"[{self._confirm_done + 1}/{self._confirm_total}] replace "
        f"{self.session.search.query!r} with {self._replacement!r}? "
        "(y)es (n)o (a)ll (q)uit"
    )



def _finish_or_advance(self) -> None:
    """Stop after the fixed total, else move to the next match."""
    if self._confirm_done >= self._confirm_total:
        self._end_confirm(
            f"replaced {self._confirm_done} occurrence(s) of "
            f"{self.session.search.query!r}"
        )
        return
    self._advance()



def _end_confirm(self, text: str) -> None:
    """Leave the confirm loop; write() hides the prompt and restores focus."""
    self._confirm_total = 0
    self._confirm_done = 0
    self._replacement = ""
    self._message(text, "ok" if "replaced" in text else "info")

```

**Termination argument** (overview D2 / R2, write into the implementation docstring):

- Each y/n step increments `done += 1`, and `total` stays unchanged after entering the loop → `_finish_or_advance`

  is guaranteed to hit `done >= total` within `total` steps (**check before advancing**);

- After y replaces, `replace_current` internally calls `update()` to recompute and sets `index = -1`, with the cursor

  at the end of the replaced text; inside the replaced text (including cross-boundary concatenated ones) the self-match start is always

  `< cursor`, and the forward branch of `_nearest_index` only selects `>= (row, col)`, so

  `_advance`'s `next` will never select a match inside the replaced text (anchored by plan-a's

  `test_engine_next_skips_text_inside_replaced_match`);

  when matches are exhausted `next` returns None → `_end_confirm` serves as the fallback exit.

Note: progress is shown via `prompt.input.placeholder` (F7: `write()` hides the

input, so it cannot be used during the loop); only on termination does `_end_confirm` call `_message` (internally

`prompt.write(...)` automatically returns to idle and restores focus, reusing the existing path).

### 3.3 Cursor semantics of the `n` branch

`_advance` already uses `search.next(forward=True)` to select the match to be confirmed (cursor/

anchor set by the engine); `n` only counts then calls `_advance` again — subsequent

calls to `next` go through `(index + 1) % len`, naturally skipping the just-shown match (F4).

## 4. Output

- F4 enters the `[i/N]` confirm loop after two-step input, all paths y/n/a/q/esc available;

- Existing prompt modes (find/goto/shell/…) have zero behavioral change (hook defaults to None).

## 5. Test cases (pilot, appended to `tests/test_app_find.py`; pattern F23)

| Case | Setup and operations | Assertions |
|---|---|---|
| `test_f4_confirm_loop_replace_yes_consumes_matches` | tmp_path doc `"cat cat cat"`; `press f4 → "cat" → enter → "dog" → enter → y → y → y` | `buffer.get_text() == "dog dog dog"`; `prompt_bar.active_mode is None`; `message_text` contains `replaced 3` |
| `test_f4_confirm_loop_skip_keeps_match` | `"cat cat"`; after full input `n → q` | buffer unchanged (`"cat cat"`); no replaced message |
| `test_f4_confirm_loop_all_replaces_everything` | `"cat cat cat"`; one `y` then `a` | buffer `"dog dog dog"`; message contains replaced |
| `test_f4_confirm_loop_quits_early` | `"cat cat cat"`; `y → q` | only the 1st occurrence is replaced; prompt returns to idle |
| `test_f4_confirm_loop_escape_cancels` | same as above but `escape` | equivalent to q (hook intercepts escape and goes to `_end_confirm`) |
| `test_f4_confirm_loop_read_only_refuses` | read-only doc (`:set readonly` path) | after two-step input buffer unchanged, `readonly_notice` text appears, confirm not entered |
| `test_f4_confirm_loop_regex_backreference_replaces` | `"a@x"`; find `(\w+)@x`, repl `\1`, `y` | buffer `"a"` (regex single-match sub semantics preserved) |
| `test_confirm_mode_swallows_other_printable_keys` | after entering confirm `press "z"` | `prompt_bar.input.value == ""` and buffer unchanged (R10 no key leaks) |
| `test_f4_no_matches_reports_warn_and_skips_loop` | no-match text; full input | `message_text` contains `no matches`; `active_mode is None` (confirm not entered) |
| `test_f4_confirm_loop_replacement_self_match_terminates` | `"xfoo"`; find `foo`, repl `foofoo`, `y → y` (self-match scenario) | loop terminates within `total` steps (pilot hangs = failure); buffer matches stepwise semantics |

## 6. Acceptance commands (should be all green at wave end)

```powershell

.venv\Scripts\python.exe -m pytest tests/test_app_find.py -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pyright yate/

```

Passing criteria: all three exit codes 0; full `tests/ -q` regression has no new reds (existing prompt tests unchanged).

## 7. Risks and rollback

- R2 infinite loop: D2 check-before-advance + plan-a engine test + self-match termination case form a triple defense;

- R8 key-sequence race: hook at the very front of `on_key`, consumes via `stop + prevent_default`,

  Input produces no `Changed`;

- Rollback: a single commit revert restores the direct `replace_all`; the hook in commandline.py is pure

  incremental (defaults to None), so even if it lingers after reverting prompt_flows.py there is no behavioral impact.
