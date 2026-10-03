# system-clipboard PR #45 Second-Round Review Fix Plan

Source: Gitee PR #45 second-round bot review (comment `51428848`, triggered 2026-10-02 14:10).

Conclusion: no blockers, 4 improvement suggestions. This plan addresses each item, TDD first.

## I. Goals and Non-Goals

**Goals** (corresponding to the 4 review items):

1. `pending_register` is cleared after normal-mode command branches that do not consume a register;

   `"ax` → `yy` must land in the unnamed register and mirror the clipboard, with `named_registers` empty.

2. "Never write an empty string to the system clipboard" is guaranteed by code: `_store_deleted`,

   `actions.cut` (two call sites), and `actions.copy` gain truthiness guards (`_mirror` already has one).

3. vsc `paste` moves the `read_only` check before the clipboard read, fully symmetric with vim `_prime_paste`

   (zero clipboard syscalls when read-only); regression test assertions adjusted in sync.

4. The keymap layer pins down the "unavailable backend does not raise" degradation semantics: `_FakeClip.copy_text` may fail,

   and `yy` does not raise when `copy_result=False` while the unnamed register is filled normally.

**Non-Goals**:

- No change to visual-mode pending semantics (not covered by the review; v/V entering visual retains pending,

  and `y`/`d`/`x` inside visual consume it — existing design, tests do not anchor the reverse behavior).

- No change to the `""` waiting state (non-letter follow-up keys are discarded and reset to zero — existing behavior, already tested).

- No changes to the `pyperclip` service layer or its type stubs.

## II. Alternatives and Rejection Rationale

**Two approaches for Issue 1**:

- ✅ **Selected: explicit per-branch clearing** (main review recommendation). Add `self.pending_register = None` to the command

  branches that do not consume a register (`x` / `u` / ctrl-r / `J` / ctrl-d-u-f-b / `/` / `?` / `:` / `n` / `N` /

  extension bindings / unmapped-key swallowing).

  Insert-mode entry points (`i`/`I`/`a`/`A`/`o`/`O`) are already cleared by `_enter_insert`; do not add duplicates.

- ❌ Rejected: **single `_take_named_register()` extraction at the top of dispatch, then threading the parameter through** —

  this would also clear legitimate paths that "build the next operator command," such as digits (`"a3yy`), prefix (`"agd`), motion,

  and v/V entering visual, causing a large behavioral regression surface.

**Issue 3**: the review suggestion is already optimal (move the check earlier); no alternatives.

## III. `pending_register` Lifecycle (After Issue 1 Fix)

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

| 步骤 | 改动 | 验收 |
|---|---|---|

| S1 测试先行 | `tests/test_vim_keymap.py`：新增 `test_register_prefix_does_not_survive_an_unrelated_command`（`"ax`→`yy`→unnamed+mirror）、`test_yy_survives_unavailable_clipboard_backend`（`copy_result=False`）；`_FakeClip` 加 `copy_result: bool = True`；新增空串守卫钉用例（visual d 空选区不写剪贴板）。`tests/test_clipboard.py`：`test_paste_action_on_read_only_buffer_does_not_prime_register` 断言 `pastes == [1]` → `[]` | `pytest tests/test_vim_keymap.py tests/test_clipboard.py -q`：问题 1/3 相关新断言红，问题 4 钉用例绿 |

| S2 问题 1 | `yate/keymaps/vim.py` `_handle_normal`：在 x/u/ctrl-r/J/ctrl-d/u/f/b（导航页键）、`/`/`?`/`:`、`n`/`N`、extension fallthrough、未映射吞没分支加清理 | 同上，问题 1 用例转绿 |

| S3 问题 2 | `yate/keymaps/vim.py` `_store_deleted`：`copy_text` 外包 `if text:`；`yate/actions.py` `cut` 两处、`copy` 一处补真值守卫（`buf.register` / `text`） | 空选区用例绿 |

| S4 问题 3 | `yate/actions.py` `paste`：`if not buf.read_only:` 包住剪贴板读取+priming | 只读用例 `pastes == []` 绿 |

| S5 门禁 | 全量 | `pytest tests/ -q` 退出码 0；`pyright yate/ tests/ tools/` 0 诊断 |

| S6 收尾 | 删除临时文件 `_review_51428848.md`；提交 `fix(vim): ...` + 登记：评审文档追加第二轮章节、README 轮次表更新 | git log 两笔（fix + docs） |

## V. Risks and Rollback

- Behavior change surface: pressing x/u/J/page keys/search/extension keys after `"a` → pending discarded. Real vim has the same semantics;

  existing tests have no reverse anchoring (verified against all pending-related cases in `test_vim_keymap.py`).

- The empty-string guard does not change unnamed register semantics (empty strings are still written to the internal register; only the clipboard is skipped).

- Rollback: the two commits can be reverted independently; no data migration.

## VI. Boundary Checks

- Only touches `keymaps/vim.py` (L1-L3 may depend on `services`), `actions.py` (L3), and tests;

  no new Protocol / TYPE_CHECKING / `Any`; logging follows existing practice (no new log points);

  architecture guard tests are not involved.

## VII. Execution Results and Deviation Log (Backfilled)

**Result**: all 6 steps completed. S1 red was as expected (1 red each for issues 1/2/3, issue 4 pin case

already green); after S2-S4, all 146 cases across the two files are green; S5 full run `pytest tests/ -q` exits 0,

and `pyright yate/ tests/ tools/` reports 0 diagnostics.

**Deviation 1 (form of the S1 empty-string guard case)**: the original plan called the private

`_store_deleted` directly for "visual d with empty selection," which is blocked by pyright strict

`reportPrivateUsage` (the rules forbid ignore comments). Changed to the public keymap path plus an instance

stub (`monkeypatch.setattr(editor.buffer, "delete_selection", lambda: "")`),

namely `test_visual_delete_with_empty_result_never_touches_clipboard`.

Rationale: the semantics of `has_selection()` (anchor != cursor) make an empty string unreachable

via the real key path (the review text also deemed it "approximately unreachable"); for the same reason,

the `actions.cut`/`copy` guards have no direct cases — those guards are semantic-assurance defense,

with the invariant pinned jointly by the existing `_mirror` cases and this pin case.
