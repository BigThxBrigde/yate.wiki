# plan-c: vim keymap state machine fix

- Wave: wave-2 (runs in parallel with plan-d)

- Covers: W-06 / W-08 / S-09 / S-10

- Exclusive file list:

  - `yate/keymaps/vim.py`

  - `tests/test_vim_keymap.py`

- Only modify the files above; do not touch any other files.

## I. Input facts (verified against source)

- W-06: [vim.py](../../yate/keymaps/vim.py) lines 738-740 only handle `;`/`,` when `last_find is not None`; otherwise it falls through to `_extension_binding`, whose table entries at lines 163-164 are named `"find repeat"`, but no such action exists anywhere in the repo.

- W-08: lines 764-830, the `u` / `ctrl-r` / `J` / `ctrl-d,u,f,b` / `i` / `o` / `O` branches all fail to clear `count_str`; `_enter_insert` at lines 1121-1124 only clears `pending_register`; the INSERT Esc at lines 447-452 does not clear pending.

- S-09: VISUAL handling at lines 500-603 has no prefix state, so `g`/`f`/`F`/`t`/`T`/`r` are swallowed.

- S-10: `_apply_operator` at lines 1261-1300 treats `j`/`k`/`G` as character motions, so `dj` leaves a half line behind.

## II. Step-by-step modifications

### Step C1: W-06 consume `;` / `,` when there is no previous find

**File**: `yate/keymaps/vim.py`

Change the NORMAL branch at lines 738-740 to:

```python

        if key in (";", ","):

            if self.last_find is None:

                ui.message("no previous find")

                return True

            self._repeat_find(ctx, key)

            return True

```

The operator-pending branch at lines 906-908 keeps "repeat only when there is history"; with no history it goes through the existing lines 912-916 "cancel operator and fall back to NORMAL", which is then consumed by the NORMAL branch above and prompts.

### Step C2: W-08 clear count for non-motion commands

**File**: `yate/keymaps/vim.py`

1. The seven branches `u` / `ctrl-r` / `J` / `ctrl-d` / `ctrl-u` / `ctrl-f` / `ctrl-b`: change `self.pending_register = None` to `self._clear_pending()`, keeping `self._exit_multi(buf)` and the action call.

2. Change `_enter_insert` (from line 1121) to:

```python

    def _enter_insert(self, ui: KeyUi) -> None:

        self._clear_pending()  # i/o/O/c must not leak a typed count

        self.mode = VimMode.INSERT

        ui.message("-- INSERT --")

```

1. In the INSERT Esc branch (lines 447-452), add `self._clear_pending()` after `buf.clear_extra_cursors()`.

### Step C3: S-09 VISUAL prefix and find repeat

**File**: `yate/keymaps/vim.py`

1. Add the keyword argument `select: bool = False` to `_resolve_find`; when `op is None`:

```python

        if op is None:

            buf.set_cursor(target, select=select)

            return

```

   Keep the default `select=False` for NORMAL/operator calls.

1. In VISUAL handling, insert after the register branch and before the `_SHIFT_KEYS` / generic motion:

```python

        if self.prefix == "g" and key == "g":

            self._resolve_visual_gg(ctx)

            return True

        if self.prefix in ("f", "F", "t", "T") and len(key) == 1 and key.isprintable():

            self._resolve_find(

                ctx,

                key,

                backward=self.prefix in ("F", "T"),

                till=self.prefix in ("t", "T"),

                select=True,

            )

            if self.mode == VimMode.VISUAL_LINE:

                self._fix_linewise(buf)

            return True

        if self.prefix == "r" and len(key) == 1 and key.isprintable():

            self._resolve_visual_replace(ctx, key)

            return True

        if self.prefix is not None:

            self.prefix = None  # unknown follower: process as a fresh key

        if key in _PREFIX_KEYS:

            self.prefix = key

            return True

        if key in (";", ","):

            if self.last_find is not None:

                ch, backward, till = self.last_find

                if key == ",":

                    backward = not backward

                self._resolve_find(

                    ctx, ch, backward=backward, till=till,

                    record=False, select=True,

                )

                if self.mode == VimMode.VISUAL_LINE:

                    self._fix_linewise(buf)

            return True

```

1. Add two helper methods (after `_handle_visual`):

```python

    def _resolve_visual_gg(self, ctx: ActionContext) -> None:

        """Complete ``gg`` in VISUAL: extend the selection to line 1/count."""

        self.prefix = None

        buf = ctx.buffer

        typed = self._typed_count()

        self.count_str = ""

        target = min((typed or 1) - 1, len(buf.lines) - 1)

        buf.set_cursor((target, first_non_blank(buf.lines[target])), select=True)

        if self.mode == VimMode.VISUAL_LINE:

            self._fix_linewise(buf)





    def _resolve_visual_replace(self, ctx: ActionContext, ch: str) -> None:

        """Replace every selected character with *ch* (vim visual ``r``)."""

        self.prefix = None

        buf = ctx.buffer

        sel = buf.selection()

        if sel is None or sel[0] >= sel[1]:

            ctx.ui.message("nothing to replace")

            return

        (r0, c0), (r1, c1) = sel

        parts: list[str] = []

        for row in range(r0, r1 + 1):

            line = buf.lines[row]

            start = c0 if row == r0 else 0

            end = c1 if row == r1 else len(line)

            parts.append(ch * max(0, end - start))

        buf.replace_range((r0, c0), (r1, c1), "\n".join(parts))

        self.mode = VimMode.NORMAL

        ctx.ui.message("replaced selection")

```

1. Add `self.prefix = None` to each of the VISUAL Esc / `v` exit / `V` toggle branches.

### Step C4: S-10 linewise operators for `j`/`k`/`G`

**File**: `yate/keymaps/vim.py`

1. In `_apply_operator`, add after `self._clear_operator()` and before `start = buf.cursor`:

```python

        if code in ("j", "k", "G"):

            self._apply_vertical_operator(ctx, op, code, count, reg)

            return

```

1. Add a helper method (before `_apply_span`):

```python

    def _apply_vertical_operator(

        self, ctx: ActionContext, op: str, code: str, count: int | None,

        reg: str | None,

    ) -> None:

        """Run a linewise operator over ``j`` / ``k`` / ``G`` (vim semantics)."""

        buf = ctx.buffer

        ui = ctx.ui

        row = buf.row

        col = buf.col

        if code == "G":

            target = (count - 1) if count is not None else len(buf.lines) - 1

            target = max(0, min(target, len(buf.lines) - 1))

            r1, r2 = sorted((row, target))

        elif code == "j":

            r1 = row

            r2 = min(row + (count or 1), len(buf.lines) - 1)

        else:

            r1 = max(row - (count or 1), 0)

            r2 = row

        buf.anchor = (r1, 0)

        buf.cursor = (r2, len(buf.lines[r2]))

        if op == "y":

            self._mirror(buf.yank_lines(named=reg), reg)

            buf.anchor = None

            buf.cursor = (r1, min(col, len(buf.lines[r1])))

            ui.message("yanked")

            return

        if op == "d":

            self._mirror(buf.delete_lines(named=reg), reg)

            ui.message("deleted")

            return

        self._store_deleted(buf, buf.delete_selection(), reg)

        self._enter_insert(ui)

```

Behavior: `dj` deletes the current line and the next; `dk` deletes the previous line and the current line; `dG` deletes from the current line to the last line (with a count, deletes down to line count); `yj` / `cj` correspond to linewise yank / change.

## III. New tests (`tests/test_vim_keymap.py`)

1. `test_semicolon_without_a_previous_find_is_consumed`

   - Setup: `_setup("abc")`

   - Action: `_press(keymap, ctx, ";")`

   - Assert: `editor.messages[-1] == "no previous find"`; `"unknown action"` is not in the messages; text unchanged.

2. `test_normal_commands_drop_a_leaked_count`

   - Parameterized action sequences: `("3", "u")`, `("3", "J")`, `("3", CTRL_D)`.

   - Press `"x"` after each group; assert only 1 character is deleted.

3. `test_insert_entry_and_escape_drop_a_pending_count`

   - Setup: `"abcdef"`; Action: `"3", "i", "X", ESC, "x"`

   - Assert: final text `"bcdef"` (the inserted X is deleted, not 3 chars at once).

4. `test_visual_find_extends_the_selection`

   - Setup: `"a.b.c.d"`; Action: `"v", "f", "."`; Assert `buf.selection()` covers columns 0..1; after `"d"` the text is `"b.c.d"`.

5. `test_visual_semicolon_repeats_the_find_and_extends`

   - Setup: `"a.b.c.d"`; Action: `"v", "f", ".", ";"`

   - Assert: `buf.cursor == (0, 3)` and the anchor is still at `(0, 0)`.

6. `test_visual_gg_extends_to_the_first_line`

   - Setup: `"alpha\nbeta\ngamma"`, cursor at `(2, 0)`; Action: `"v", "g", "g"`

   - Assert: `buf.cursor[0] == 0`; then `"d"` deletes the entire cross-line selection.

7. `test_visual_r_replaces_every_selected_character`

   - Setup: `"abcd"`; Action: `"v", "l", "l", "r", "X"`

   - Assert: text `"XXXd"`, mode back to NORMAL.

8. `test_dj_deletes_two_whole_lines`

   - Setup: `"alpha\nbeta\ngamma"`; Action: `"d", "j"`

   - Assert: text `"gamma"`, register `"alpha\nbeta\n"`.

9. `test_dk_deletes_the_previous_and_current_lines`

   - Setup: `"alpha\nbeta\ngamma"`, cursor at line 1; Action: `"d", "k"` → `"gamma"`.

10. `test_dG_deletes_to_the_last_line`

    - Setup: `"alpha\nbeta\ngamma"`, cursor at line 1; Action: `"d", "G"` → `"alpha"`.

11. `test_counted_dj_deletes_three_lines`

    - Setup: four lines; Action: `"d", "2", "j"` → deletes the first three lines.

## IV. Acceptance commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_vim_keymap.py -q

.venv\Scripts\python.exe -m pyright yate/keymaps/vim.py tests/test_vim_keymap.py

```

Pass criterion: both commands exit with code 0.

## V. Risks and rollback

- `_apply_vertical_operator` only intercepts `j`/`k`/`G`; character operations like `dw`/`d$`/`de` are unchanged.

- `visual r` replaces the entire selection at once; this is a new capability and does not change existing keybindings.

- Changing `_enter_insert` to `_clear_pending()` also clears the operator/prefix; all call sites have already consumed the operator before "entering insert", so the semantics are consistent.

- Rollback: this sub-plan is committed separately.
