# multi-cursor plan-b: vim/vsc keymap access to multi-cursor (L0 keymaps)


> wave-2. Depends on: plan-a (buffer multi-cursor API already merged). See `overview.md` for the master plan.

> Input: master plan §4.1/§4.5/§4.6 (key chain, ALT+C availability, state machine access points),

> §5 state machine diagram.



## 一、Input


- `yate/keymaps/base.py`: `handle_key` (:327-332), `handle_unbound`

  (:334-347, the sole convergence point for modeless printable characters), `parse_key` (:95-146).

- `yate/keymaps/vim.py` (1117 lines, within the exemption list): `handle_key` routing

  (:194-222), `_handle_insert` (:255-287), `_handle_normal`

  (:419-640), `_clear_pending` (:239-244), binding table (:116-189).

- `yate/keymaps/vsc.py`: binding table (:36-118), `<esc>`→`clear_selection`

  (:79).

- plan-a's buffer API: `add_cursor_at` / `add_cursor_below` /

  `clear_extra_cursors` / `has_extra_cursors` / `insert_at_points` /

  `delete_at_points` / `delete_forward_at_points` / `extra_cursors`.



## 二、Exclusive File List


Only modify the files below; do not touch any other files:


| File | Change |
|---|---|
| `yate/keymaps/base.py` | `handle_unbound` multi-point branch |
| `yate/keymaps/vim.py` | ALT+C, ESC reconciliation, INSERT multi-point branch, reconciliation rules |
| `yate/keymaps/vsc.py` | `<alt-c>` binding |
| `tests/test_vim_keymap.py` | multi-cursor vim test group |
| `tests/test_vsc_keymap.py` | `<alt-c>` / multi-point unbound tests |
| `tests/test_key_notation.py` | `<alt-c>` parsing pin |



## 三、Specific Modifications


### 3.1 base.py — `handle_unbound` multi-point branch (:334-347)


Insert a multi-point guard statement before the printable character branch:


```python

if ctx.buffer.has_extra_cursors() and len(key) == 1 and key.isprintable():
    ctx.buffer.insert_at_points(key)
    return True

```


- Place it before the `type_char` branch; behavior is byte-for-byte unchanged when multi-cursor is inactive (existing multi-point zero regression).

- `"\x1bc"` (ALT+C) has length 2 and will not fall into this branch; vsc's ALT+C goes through the binding table (§3.3).



### 3.2 vim.py


1. **Binding table** (`build_bindings` :116-189, EDT section) add a help entry (only enters help/`_index`, does not participate in `_handle_normal` branching; `category="general"`

   default will not be mistakenly triggered by `_extension_binding` (:224-237, only category≠"general")):


   ```python

   KeyBinding(parse_key("<alt-c>"), "add cursor below",

       "Add a cursor on the next row (multi-cursor)", EDT),

   ```


2. **`_handle_normal` (:419-640) new branch** — placed after the ESC branch (:423-425)

   and before pending_register (:432):


   ```python

   if key == "\x1bc":  # ALT+C: add a cursor below the bottom-most point
       buf.clear_selection()
       buf.add_cursor_below()
       return True

   ```


   (The return value of `add_cursor_below` being a False no-op on the last row is already guaranteed by plan-a;

   stay silent, no message — keep NORMAL's quiet style.)


3. **ESC branch expansion** (:423-425):


   ```python

   if key == "\x1b":
       self._clear_pending()
       buf.clear_extra_cursors()
       return True

   ```


4. **Reconciliation rules** (master plan §2 non-goals): in NORMAL, except for motion (:496-499),

   ALT+C (new branch), insert entry (:565-593), and ESC, any command must clear the extra points

   before executing. Implementation: at `x` (:517), `p`/`P` (:524/:530), `u` (:536),

   ctrl-r (:540), `J` (:544), the four page-scroll keys (:548-563), the operator branches

   `d/y/c` (:489-494), `v`/`V` (:595-606), `o`/`O` (:583-592),

   `> / <` (:501-511), `/ ? : n N` (:608-627), each branch entry uniformly calls

   `buf.clear_extra_cursors()`. **Do not** apply a blanket clear at the start of `_handle_normal`

   — motion and insert entry must preserve points. To avoid 13 repeated calls, add a private helper:


   ```python

   def _exit_multi(self, buf: TextBuffer) -> None:
       """Leave multi-cursor mode before a single-cursor NORMAL command."""
       buf.clear_extra_cursors()

   ```


5. **`_handle_insert` (:255-287) multi-point branch**:

   - ESC (:257-261): add `ctx.buffer.clear_extra_cursors()` before `self.mode = VimMode.NORMAL`

     (INSERT's ESC also reconciles).

   - `\r` (:262-264): in multi-point mode, switch to `ctx.buffer.insert_at_points("\n")`

     (no per-line indentation — a known limitation); in single-point mode keep `ui.execute_action("newline")`

     unchanged.

   - `\x7f` (:268-270): in multi-point mode `ctx.buffer.delete_at_points()`;

     in single-point mode keep the action.

   - Printable characters (:283-286): in multi-point mode `ctx.buffer.insert_at_points(key)`;

     in single-point mode keep `type_char` (paired semantics not lost).

   - `\t` (:265-267), `\x1b[3~`, ctrl-w, ctrl-u, `_ARROW` (:280-282):

     keep single-point original semantics, but reconcile at entry (arrow-key moving the primary cursor counts as "original operation", other

     editing commands exit multi-cursor — see reconciliation rules).

   - Multi-point checks uniformly use `ctx.buffer.has_extra_cursors()` guard statement; no nested if inside branches.


6. **`drop_visual` (:396-404)**: add

   `buf.clear_extra_cursors()`? —— **Do not add**: drop_visual has no buffer parameter

   and multi-cursor is mutually exclusive with visual (`v`/`V` branches already reconcile first per the rules). The `drop_visual` before

   a mouse click enters `_handle_normal` without reconciling (reconciliation of ordinary mouse clicks is handled by

   plan-c's mouse_flows; vim mode does not take mouse multi-cursor). **Do not change here**,

   only note in the docstring that multi-cursor reconciliation belongs to mouse_flows (vsc) and the ESC branch.



### 3.3 vsc.py — `<alt-c>` binding (binding table SEL section near :78)


```python

_k("<alt-c>", "add_cursor_below", "Add a cursor on the next row (multi-cursor)", SEL),

```


- `parse_key("<alt-c>")` = `"\x1bc"` (`base.py:128-129` alt branch), consistent with

   the reachability conclusion of master plan §4.5; the action `add_cursor_below` is registered by plan-c

   (`yate/actions.py`). **After this sub-plan is merged and before plan-c is merged, there is a window where a key points to**

   an unregistered action — `Keymap.dispatch` (`base.py:308-325`) will report

   `unknown action: add_cursor_below` for the unknown action and consume the key.

   Handling: this sub-plan and plan-c are both in wave-2; acceptance runs after both plans are merged;

   the task brief notes this ordering dependency.

- `<esc>` → `clear_selection` (:79) multi-point reconciliation is implemented by plan-c in the action

   (`clear_selection` action adds `clear_extra_cursors()`); the vsc table is unchanged.


## 四、Test Cases


### tests/test_key_notation.py (1 case)


| Test name | arrange | act | assert |
|---|---|---|---|
| `test_parse_alt_c_produces_esc_prefixed_byte` | — | `parse_key("<alt-c>")` | returns `"\x1bc"` (consistent with the product of `event_to_raw("alt+c")`, link aligned) |


### tests/test_vim_keymap.py (new test group)


fixture: the existing vim keymap tests' `make_keymap`/`ctx` construction (follow the file's

current state); buffer text `"alpha beta\ngamma delta\nepsilon zeta"`.


| Test name | arrange | act | assert |
|---|---|---|---|
| `test_alt_c_adds_cursor_below_in_normal_mode` | NORMAL, cursor (0,2) | `handle_key(ctx, "\x1bc")` | `buf.extra_cursors == [(1, 2)]`; `vim.mode` still NORMAL |
| `test_alt_c_twice_adds_second_cursor_below_last` | pressed ALT+C once | press again | `buf.extra_cursors == [(1, 2), (2, 2)]` |
| `test_esc_clears_extra_cursors_in_normal_mode` | two extra points | `handle_key(ctx, "\x1b")` | `buf.extra_cursors == []`; pending state cleared |
| `test_motion_keeps_extra_cursors_and_moves_primary_only` | extra point [(1,2)] | `handle_key(ctx, "l")` | `cursor == (0, 3)`; `extra_cursors == [(1, 2)]` (points unchanged, mode stays alive) |
| `test_insert_entry_keeps_multi_cursor_active` | extra point [(1,2)] | `handle_key(ctx, "i")` | `vim.mode == VimMode.INSERT`; `extra_cursors == [(1, 2)]` |
| `test_insert_printable_inserts_at_all_points` | extra point [(1,2)], already `i` into INSERT | `handle_key(ctx, "X")` | `lines[0][:3] == "alX"` (X inserted after cursor (0,2) → "alXpha beta"); `lines[1][:4] == "gamX"`; one undo restores |
| `test_insert_backspace_deletes_at_all_points` | same as above into INSERT | `handle_key(ctx, "\x7f")` | primary point (0,2) deletes 'l', (1,2) deletes 'm'; one undo restores |
| `test_insert_enter_inserts_newline_at_all_points` | three points into INSERT | `handle_key(ctx, "\r")` | `line_count == 6`; one undo restores |
| `test_insert_esc_clears_cursors_and_returns_normal` | multi-point INSERT | `handle_key(ctx, "\x1b")` | `vim.mode == VimMode.NORMAL`; `extra_cursors == []`; `cursor` moves back one cell (original ESC semantics :259 preserved) |
| `test_operator_exits_multi_cursor_before_running` | extra point [(1,2)] | `handle_key(ctx, "d")` then `"d"` | after `dd` runs `extra_cursors == []` (reconcile first, then delete line) |
| `test_visual_entry_exits_multi_cursor` | extra point [(1,2)] | `handle_key(ctx, "v")` | `vim.mode == VimMode.VISUAL`; `extra_cursors == []`; anchor=cursor (original semantics) |
| `test_alt_c_in_insert_mode_is_swallowed` | INSERT mode | `handle_key(ctx, "\x1bc")` | adds no point, inserts no char; still INSERT (original `_handle_insert` tail `return True` semantics) |


### tests/test_vsc_keymap.py (2 cases)


| Test name | arrange | act | assert |
|---|---|---|---|
| `test_alt_c_binding_resolves_add_cursor_below` | vsc keymap | `keymap.lookup(parse_key("<alt-c>"))` | binding exists and `binding.action == "add_cursor_below"`, category is SEL |
| `test_handle_unbound_printable_multi_cursor_inserts_at_points` | `ActionContext` + buffer with two points (does not depend on actions registration) | `keymap.handle_key(ctx, "X")` | X inserted at both points; in single-point mode goes through `type_char` (contrast assertion: with no extra point, bracket auto-completion still works — after `handle_key(ctx, "(")` `lines[0]` contains `"()"`) |


### Verify Commands


```powershell

.venv\Scripts\python.exe -m pytest tests/test_vim_keymap.py tests/test_vsc_keymap.py tests/test_key_notation.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pyright yate/keymaps/ tests/test_vim_keymap.py tests/test_vsc_keymap.py

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```


## 五、Risks and Rollback


| Risk | Mitigation |
|---|---|
| Missing a branch in the reconciliation rules (some NORMAL command produces undefined behavior under multiple points) | §3.2.4 lists all 13 command entries calling `_exit_multi` one by one; tests cover operator/visual representative paths |
| `_handle_insert` branch reordering breaks single-point regression (auto-indent, bracket, skip) | all multi-point branches are fronted by a `has_extra_cursors()` guard; single-point path byte-for-byte unchanged; existing ~200 regression cases in `tests/test_vim_keymap.py` |
| `<alt-c>` merged before plan-c causes unknown action window | wave-2 unified acceptance (run full suite after plan-c merges); task brief notes merge order |
| vim.py bloat | estimated +~70 lines → ~1190 lines, within exemption list; backfilled by plan-e |
| Rollback | standalone commit `feat(vim): multi-cursor entry via ALT+C` (vsc binding line merged into same commit or `feat(keymaps)`, per `git-commit-message.md`); `git revert` clean rollback |


## 六、Acceptance Criteria


1. All new cases in §4 pass; the three test files exit code 0 with `-q`;

2. `pytest tests/ -q` fully green (vim/vsc existing regressions not broken);

3. pyright `yate/keymaps/` zero diagnostics;

4. `tests/test_architecture.py` 28 passed (R4: keymaps did not add new

   editor_view import).
