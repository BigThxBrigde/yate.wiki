# which-key hardcoded chord hints plan

Source: user feedback (2026-10-19) — pressing `d` shows no candidates on the panel, whereas vim-which-key

lists the continuable keys one by one. Root cause: vim operators/motions/prefixes are hardcoded

branches of `_handle_normal`, not in the binding table; `WhichKeyFlows._candidates` only scans the binding table.

Execution location: worktree `D:\Programming\yate-which-key` (feat/which-key branch).

## I. Goals and Non-goals

**Goals**: when a vim hardcoded combo is pending, the panel lists the real continuable next keys and their descriptions key by key:

operator-pending state (`d` → `w b e h l j k 0 $ G`, `dd`, `i a` text objects,

`g f F t T`, `; ,`), prefix-follow state (`g`→gg, `f/F/t/T`→`{char}`, `r`→`{char}`),

register-waiting state (`a-z` line), count state (`2` → operators/motions/prefixes/indent);

the header reflects the typed chord truthfully (`di` not `d`).

**Non-goals**: no change to any dispatch behavior; no candidates added to INSERT/VISUAL (no combo state);

no migration of hardcoded motions into the binding table (that is a behavior refactor, out of scope here).

## II. Alternatives and Rejection Rationale

- **Selected**: follow the `reserved_keys` precedent — hardcoded knowledge belongs to the L1 keymap; add a

  `Keymap.chord_hints()` hook that returns `(key, description)` pairs per current pending state;

  L3 flow merges table candidates with hook rows. The keymap is self-describing; L3 does not know vim.

- Rejected (add hardcoded keys into the binding table as mirror rows): would pollute `:check-keys`

  reserved semantics (mirror rows never dispatch, doubling report noise), and mirror rows'

  spec-prefix matching naturally fails to match count state (`2d`).

- Rejected (embed vim hardcoded table inside L3 whichkey_flows): copies keymap internal knowledge into

  L3, causes drift in two places, violates the ownership principle of R14/§I.

## III. Step-by-step Implementation

### Step 1 — L1 hook (base.py + vim.py)

- `yate/keymaps/base.py`: `Keymap` adds `chord_hints() -> tuple[tuple[str, str], ...]`

  returning `()` (docstring: continuable-key hints for hardcoded branches; table-driven keymap is empty).

- `yate/keymaps/vim.py`: `VimKeymap.chord_hints()` branches by NORMAL state:

  1. `pending_register == ""` → `(("a-z", "named register"),)`;

  2. `obj_scope` set → 8-row object table: `w` word, `'`, `"`, `t` HTML tag,

     `( b`, `[ ]`, `{ B`, `< >` (aligned with `editor_core/textobjects.py`

     `_PAIR_ALIASES` + w/'/"/t);

  3. `prefix == "g"` → `(("g", "go to line N / first line (gg)"),)`;

  4. `prefix in (f,F,t,T)` → single-line `{char}` (desc distinguishes find/till,

     forward/backward per f/F/t/T);

  5. `prefix == "r"` → `(({char}", "replace char"),)`;

  6. `op` armed → `op` row (desc distinguishes delete/yank/change line per d/y/c) +

     `i a` text objects + motions `w b e h l j k 0 $ G` + prefixes `g f F t T` +

     `; ,` (only when `last_find` is non-empty);

  7. count only (`count_str` non-empty) → operators `d y c` + motions + prefixes + `> <`;

  8. otherwise (INSERT/VISUAL/no pending) → `()`.

- `pending_prefix()` adds `obj_scope` (header reads `di`), docstring synced.

### Step 2 — L3 merge (whichkey_flows.py)

- `_candidates`: after table scan, append `self.keymaps.active.chord_hints()` rows

  (dedup by key, table rows first); remove the old "empty-result header-only" note from docstring.

### Step 3 — Tests

- `tests/test_vim_keymap.py`: `chord_hints` state matrix (op armed lists w/d/i;

  `di` header; g/f/r prefixes; register waiting; INSERT returns empty; count state).

- `tests/test_whichkey_flows.py`: after op armed, `refresh()` panel contains hardcoded rows

  (real VimKeymap instance with `op="d"` → panel rows non-empty and contain `w`).

### Step 4 — Bilingual docs

- `yate/docs/which-key.zh.md` / `.en.md`: rewrite §2 vim section (hardcoded continuation rows

  listed key by key), remove §4 "count + operator shows header only" limitation, add note that header includes

  `obj_scope`.

### Step 5 — Full gate

- `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/`

- `.venv\Scripts\python.exe -m pytest tests/ -q` (incl. 35 architecture cases)

- backfill the measured results of this plan.

## IV. Changed Files List

| File | Step |
|---|---|
| `yate/keymaps/base.py` | 1 |
| `yate/keymaps/vim.py` | 1 |
| `yate/flows/whichkey_flows.py` | 2 |
| `tests/test_vim_keymap.py` | 3 |
| `tests/test_whichkey_flows.py` | 3 |
| `yate/docs/which-key.zh.md` / `.en.md` | 4 |
| `.trae/documents/which-key-hardcoded-hints-plan.md` | backfill |

## V. Risks and Rollback

- `chord_hints` only reads instance pending state, no dispatch-path change — regression surface is panel content only;

- rows exceeding MAX_ROWS are covered by the panel's existing truncation + overflow hint;

- landed in a single commit, `git revert` to roll back entirely.

## VI. Flowchart

```mermaid

flowchart LR

    A["key in d / g / f / &quot; / 2"] --> B["VimKeymap._handle_normal<br/>hardcoded state machine advances"]

    B --> C["pending_prefix() header<br/>(di / 2df / g …)"]

    B --> D["chord_hints() hook<br/>returns (key, desc) rows per state"]

    C & D --> E["WhichKeyFlows._candidates<br/>merge table candidates + hook rows"]

    E --> F["WhichKeyPanel key-by-key grid<br/>MAX_ROWS truncation fallback"]

    style D fill:#c8e6c9,color:#1a5e20

    style E fill:#bbdefb,color:#0d47a1

```

## VII. Execution Results and Deviation Log (backfilled 2026-10-19)

**Measured gate** (worktree `D:\Programming\yate-which-key`):

- `python -m pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**;

- `python -m pytest tests/ -q` → **2551 passed, 9 skipped** (incl. architecture guard

  `test_architecture.py` 35 cases, no regression).

**Deviation log**:

1. One implementation detail: `@override` must be added to `VimKeymap.chord_hints`

   (pyright `reportImplicitOverride`), an implicit requirement of the plan;

2. Two existing tests updated assertions per new behavior:

   `test_candidates_exclude_completed_and_unrelated_specs` originally asserted

   `"G" not in keys` against the **table spec**; now `G` legitimately appears as a hardcoded motion hint row,

   changed to pin its description to `last line` (spec-exclusion semantics preserved via `gg`/`y{motion}`

   assertions); the added find-repeat test initially used a second `d` press which triggered `dd`

   instead of re-arming the operator, changed to inject `last_find` then observe `chord_hints` directly;

3. rest is consistent with the plan, no open items.
