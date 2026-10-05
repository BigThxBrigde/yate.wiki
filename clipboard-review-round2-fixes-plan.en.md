# system-clipboard PR #45 Second Round Review Fix Plan

> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: document self-description is consistent with code artifacts.

Conclusion: No blocking issues, 4 improvement suggestions. This plan fixes each item, TDD first.

## I. Goals and Non-Goals

**Goals** (corresponding to the 4 review items):

1. `pending_register` is cleared after normal-mode command branches that do not consume a register; `"ax` → `yy` must land in the unnamed register and mirror the clipboard, with `named_registers` empty.

2. "Never write an empty string to the system clipboard" is guaranteed by code: `_store_deleted`, `actions.cut` (two call sites), and `actions.copy` add truthy guards (already present in `_mirror`).

3. vsc `paste` moves the `read_only` check before the clipboard read, fully symmetric with vim `_prime_paste` (zero clipboard syscalls when read-only); regression test assertions are adjusted accordingly.

4. The keybinding layer pins the "backend unavailable does not raise" degradation semantics: `_FakeClip.copy_text` may fail, and `yy` does not raise when `copy_result=False` while the unnamed register is still filled normally.

**Non-Goals**:

- Do not change visual-mode pending semantics (not covered by review; v/V entering visual retains pending, `y`/`d`/`x` within visual consume it — existing design, tests do not anchor reverse behavior).

- Do not change `""` waiting state (non-letter following key is discarded and cleared — existing behavior, already tested).

- Do not touch the `pyperclip` service layer and type stubs.

## II. Alternatives and Rejection Rationale

**Two approaches for Problem 1**:

- ✅ **Selected: explicit per-branch cleanup** (primary review suggestion). In command branches that do not consume a register (`x` / `u` / ctrl-r / `J` / ctrl-d-u-f-b / `/` / `?` / `:` / `n` / `N` / extension bindings / unmapped swallow), add `self.pending_register = None`. Insert-class entries (`i`/`I`/`a`/`A`/`o`/`O`) are already cleaned by `_enter_insert`, so no duplicate addition.

- ❌ Rejected: **take `_take_named_register()` once at dispatch top and thread it through** — this would also clear legitimate paths for "building the next operator command" such as digits (`"a3yy`), prefix (`"agd`), motion, and v/V entering visual, creating a large behavior regression surface.

**Problem 3**: The review suggestion is already optimal (check-first), no alternative.

## III. `pending_register` Lifecycle (after Problem 1 fix)

```mermaid

stateDiagram-v2

    [*] --> Awaiting: 按 "（置 ""）

    Awaiting --> Armed: a-z（置字母）

    Awaiting --> Cleared: 其他键（丢弃）

    Armed --> Consumed: d/y/c、p/P、visual y/d/x

    Armed --> Cleared: 无关命令 x/u/J/ctrl-*/n/N//?: 及未映射键

    Armed --> Awaiting: visual 内再按 "

    Cleared --> [*]

    Consumed --> [*]

    note right of Armed

        插入入口经 _enter_insert 清理

        （既有行为，read-only 拒绝路径除外）

    end note

```

## IV. Step-by-Step Implementation

| Step | Change | Acceptance |
|---|---|---|
| S1 Test first | `tests/test_vim_keymap.py`: add `test_register_prefix_does_not_survive_an_unrelated_command` (`"ax`→`yy`→unnamed+mirror), `test_yy_survives_unavailable_clipboard_backend` (`copy_result=False`); `_FakeClip` add `copy_result: bool = True`; add empty-string guard pin case (visual d empty selection does not write clipboard). `tests/test_clipboard.py`: `test_paste_action_on_read_only_buffer_does_not_prime_register` assert `pastes == [1]` → `[]` | `pytest tests/test_vim_keymap.py tests/test_clipboard.py -q`: problem 1/3 related new assertions red, problem 4 pin case green |
| S2 Problem 1 | `yate/keymaps/vim.py` `_handle_normal`: add cleanup in x/u/ctrl-r/J/ctrl-d/u/f/b (navigation page keys), `/`/`?`/`:`, `n`/`N`, extension fallthrough, unmapped swallow branches | Same as above, problem 1 case turns green |
| S3 Problem 2 | `yate/keymaps/vim.py` `_store_deleted`: wrap `copy_text` with `if text:`; `yate/actions.py` `cut` two sites, `copy` one site add truthy guards (`buf.register` / `text`) | empty selection case green |
| S4 Problem 3 | `yate/actions.py` `paste`: wrap clipboard read + priming with `if not buf.read_only:` | read-only case `pastes == []` green |
| S5 Gate | Full run | `pytest tests/ -q` exit code 0; `pyright yate/ tests/ tools/` 0 diagnostics |
| S6 Wrap-up | Delete temp file `_review_51428848.md`; commit `fix(vim): ...` + register: append second-round section to review doc, update README round table | git log two commits (fix + docs) |

## V. Risks and Rollback

- Behavior change surface: after `"a`, pressing x/u/J/page keys/search/extension keys → pending discarded. Real vim has the same semantics; existing tests have no reverse anchoring (verified all pending-related cases in `test_vim_keymap.py`).

- The empty-string guard does not change unnamed register semantics (empty string still written to internal register, only skipping clipboard).

- Rollback: independently `revert` the two commits, no data migration.

## VI. Boundary Check

- Only touch `keymaps/vim.py` (L1-L3 permitted to depend on `services`), `actions.py` (L3), tests; no new Protocol / TYPE_CHECKING / `Any`; logging reuses existing (no new log points); architecture guard tests not involved.

## VII. Execution Results and Deviation Record (backfill)

**Results**: All 6 steps completed. S1 red light as expected (problem 1/2/3 each 1 red, problem 4 pin case green from the start); after S2-S4 both files 146 cases all green; S5 full `pytest tests/ -q` exit code 0, `pyright yate/ tests/ tools/` 0 diagnostics.

**Deviation 1 (S1 empty-string guard case shape)**: The original plan called the private method `_store_deleted` directly for "visual d empty selection", which was blocked by pyright strict `reportPrivateUsage` (rules forbid ignore comments). Changed to a public keybinding path + instance stub (`monkeypatch.setattr(editor.buffer, "delete_selection", lambda: "")`), i.e. `test_visual_delete_with_empty_result_never_touches_clipboard`.

Basis: the semantics of `has_selection()` (anchor != cursor) make the empty string unreachable via the real key path (the review text also judged it "approximately unreachable"); the guards in actions.cut/copy follow the same rationale and set no direct cases — the guard is a semantic-guarantee性质的 defense, solidified together with the existing `_mirror` cases and this pin case into an invariant.
