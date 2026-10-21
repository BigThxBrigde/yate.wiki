# Sub-plan a — Rule-Level Hierarchy Registration (Fix-A / Fix-B / Fix-C2 / Fix-C3 rule side / Fix-C4 rule side)

- Master plan: [`overview.md`](overview.md) | Main plan: [`../repo-structure-layering-audit-review-fixes-plan.md`](../repo-structure-layering-audit-review-fixes-plan.md) (v3)

- Source: [`../../reviews/2026-10-17-repo-structure-layering-audit.md`](../../reviews/2026-10-17-repo-structure-layering-audit.md) (S-1 / S-2 / S-4 / S-7 / S-8)

- Wave: wave-1 | Exclusive file: `.trae/rules/architecture-boundaries.md` (**only this one file is to be changed**)

- Prerequisites: none (runs in parallel with plan-f; finalized level hierarchy see master plan §三.1, whitelist contract see §三.2)

## I. Objective

Write the v3 clean split into the rules:

1. `keymaps/keys.py` = **L0** (key notation, zero upper-layer dependencies); the rest of `keymaps/` = **L1**;

   After the split, **there are zero L0→L1 exceptions across the entire repo**;

2. Register the **only** upward connection after the split: `editor_view/statusbar.py` (L2) → `yate.services.extensions` (L3);

3. Register the `editor_view/theme.py` facade re-export exception (S-7), the `dist_meta.py` level (S-8), and the `services/yxp.py` attribution (S-4);

4. Test case count 31 → **32** (in coordination with plan-b).

## II. Change-by-Change (anchors are the current text; **replace verbatim, do not reword**)

> Execution discipline: First locate the "current text"; if any anchor fails to match, stop and report immediately; do not guess at an approximate edit.

> When editing Chinese documents, preserve the existing layout and line-width style; do not introduce absolute paths (doc-conventions §五).

### Change 1 — §一 L1 text (around `:24-26`)

Current:

```

         registries.py（依赖 keymaps.base 的 ActionContext，层级位于 keymaps 之上、

         actions/commands/editor 之下）/ keymaps/registry.py（KeymapSet）

```

Target:

```

         registries.py（依赖 keymaps.base 的 ActionContext，层级位于 keymaps 之上、

         actions/commands/editor 之下）/

         keymaps/（2026-10-17 层秩切分：`keys.py` 属 **L0**（键位记法，零上层依赖）；

         `base.py` / `vim.py` / `vsc.py` / `registry.py` / `__init__.py` 属 **L1** ——

         `base.py` 持有 `ActionContext`（内含 `EditorSession`）与 `ActionFunc`，

         `registry.py` 持有 `KeymapSet`）

```

### Change 2 — §一 L0 text (around `:27-33`)

Current (two places, replace respectively):

```

L0 叶子：editor_core / editor_lsp / editor_syntax / editor_term / keyproto /

        editor_sprites / logs / paths / config / services/* / keymaps/base|vim|vsc

```

Target:

```

L0 叶子：editor_core / editor_lsp / editor_syntax / editor_term / keyproto /

        editor_sprites / logs / paths / config / services/* / keymaps/keys.py

```

And replace the existing note's final sentence:

```

        `yate.logs` 为 R12 统一 tracing 的豁免依赖）

```

with:

```

        `yate.logs` 为 R12 统一 tracing 的豁免依赖；

        2026-10-17 层秩切分（S-1）：键位记法下沉为 L0 单文件 `keymaps/keys.py`，

        `keymaps/` 其余收敛为 L1 —— 切分后 **L0 无任何向上连线**（`keyproto/legacy.py`

        作为 L0 消费者改从 `keymaps/keys.py` 取记法），故本行不再登记 L0 例外；

        补入 `dist_meta.py`（stdlib-only：运行期供 `diagnostics.py`、构建期供 `pack/_common.py`））

```

### Change 3 — §一 dependency graph Mermaid (two nodes)

Current (L1 node):

```

        SES["session.py（EditorSession + 窗格树）/ registries.py / keymaps/registry.py"]

```

Target:

```

        SES["session.py（EditorSession + 窗格树）/ registries.py /

        keymaps/（base · vim · vsc · registry · __init__；keys.py 为 L0，见下）"]

```

Current (L0 node):

```

        LEAVES["editor_core / editor_lsp / editor_syntax / editor_term / keyproto /

        editor_sprites / keymaps.base|vim|vsc / services/* / config / yaterc* / logs / paths"]

```

Target:

```

        LEAVES["editor_core / editor_lsp / editor_syntax / editor_term / keyproto /

        editor_sprites / keymaps.keys / services/* / config / yaterc* / logs / paths /

        dist_meta"]

```

### Change 4 — §二 layer-responsibility table (L1 row and L0 row)

Current (L1 row):

```

| `EditorSession` / `KeymapSet` / 注册表（L1） | 文档、标签、搜索、键映射集合、动作与命令容器、**窗格状态模型**（`Leaf` / `Split` / `ViewState` + 树纯操作，无 UI） | 不 import `editor_view`、不碰 Textual |

```

Target (only add a level-split note to the "what is allowed" column):

```

| `EditorSession` / `KeymapSet` / 注册表（L1） | 文档、标签、搜索、键映射集合（`keymaps/` 除 L0 记法 `keys.py` 外整体在本层）、动作与命令容器、**窗格状态模型**（`Leaf` / `Split` / `ViewState` + 树纯操作，无 UI） | 不 import `editor_view`、不碰 Textual |

```

Current (L0 row, end of row):

```

… 字体、空闲跟踪 `services/idle_tracker.py`） | 不 import 上层 |

```

Target:

```

… 字体、空闲跟踪 `services/idle_tracker.py`、dist 元数据 `dist_meta.py`、键位记法 `keymaps/keys.py`） | 不 import 上层（2026-10-17 切分后：零例外） |

```

### Change 5 — §三.5③ (around `:225-230`, leaf package list and keymaps attribution)

Current:

```

  ③ 纯 L0 叶包（`editor_core` / `editor_lsp` / `editor_syntax` / `editor_term` /

  `keymaps`）允许**有限** re-export 作为插件公共 API 面（插件手册明文示例

  `from yate.editor_syntax import LangSpec`），且**重量级实现模块**（如

  `editor_lsp.manager`）不得进包根；例外须在各包 `__init__.py` docstring 注明

  （守卫：`test_leaf_package_reexports_carry_exception_note`、

  `test_editor_lsp_package_root_is_light`）。

```

Target:

```

  ③ 纯 L0 叶包（`editor_core` / `editor_lsp` / `editor_syntax` / `editor_term`）

  允许**有限** re-export 作为插件公共 API 面（插件手册明文示例

  `from yate.editor_syntax import LangSpec`），且**重量级实现模块**（如

  `editor_lsp.manager`）不得进包根；例外须在各包 `__init__.py` docstring 注明

  （守卫：`test_leaf_package_reexports_carry_exception_note`、

  `test_editor_lsp_package_root_is_light`）。`keymaps` 自 2026-10-17 起整体属 **L1**

  （`keys.py` 除外），其包根 re-export 仍按本款登记并受同一守卫检查。

```

### Change 6 — §三.5② (around `:222-224`, `editor_view/theme.py` exception)

Current:

```

  ② UI / 服务包（`editor_view` / `services`）**禁止** re-export（现状惯例成文化，

  `editor_view/__init__.py` 与 `services/__init__.py` 的"deliberately not re-exported"

  声明为范本）；

```

Target:

```

  ② UI / 服务包（`editor_view` / `services`）**禁止** re-export（现状惯例成文化，

  `editor_view/__init__.py` 与 `services/__init__.py` 的"deliberately not re-exported"

  声明为范本）；**唯一例外**：`editor_view/theme.py` 作为主题广播枢纽与门面再导出

  （big-module-split d 波产物，2026-10-17 审计登记，模块 docstring 已自述），不视为本款禁止项；

```

### Change 7 — End of R14 entry (insert before `**守卫**：§六「R14」条目（…）`)

Insertion content (the following "**守卫**" sentence remains unchanged):

```

  **L2→L3 已登记例外**（2026-10-17 审计）：`editor_view/statusbar.py` 取本门面公共名

  （`ExtensionLoader`）与冻结的 `.bridges`（`UiExtensionBridge`，见 §六

  `EXTENSION_SUBMODULE_FROZEN`）以渲染扩展状态段，`statusbar.py:83-84` 为构造参数注入；

  这是 2026-10-17 层秩切分后全仓**唯一**的向上连线，由 §六 的层秩守卫冻结；

  L2 新增到 L3 的连线必须先在本条登记。

  `yate/services/yxp.py`（`.yxp` 包装卸逻辑）**不随迁**本子包：它不含扩展运行时耦合，

  归属仍为 `services/`（与 `events.py` / `user_setup.py` 同理）。

```

### Change 8 — §六 R4 entry (around `:348`) and UI-free wording

Current (`- **R4** …` line):

```

- **R4** `keymaps/*`、`services/*`、`keyproto/*`、`editor_sprites/*`、`session.py`、

```

Target:

```

- **R4** `keymaps/*`、`services/*`、`keyproto/*`、`editor_sprites/*`、`dist_meta.py`、`session.py`、

```

And add one sentence at the end of the same entry:

```

  （R4 是 **UI 耦合**约束，与层秩无关：`keymaps/*` 同时是 UI-free 面与该包按文件切分的

  L0/L1 混合面，见 §一。）

```

### Change 9 — §六 test case count and comparison table

Current:

```

`tests/test_architecture.py` 已落地 **31 个用例**（2026-10-13 实测复核：

`python -m pytest tests/test_architecture.py -q` → `31 passed`；用例清单见文末对照）：

```

Target (numbers are based on the actual measurement after plan-b is completed; expected 32):

```

`tests/test_architecture.py` 已落地 **32 个用例**（2026-10-17 实测复核：

`python -m pytest tests/test_architecture.py -q` → `32 passed`；用例清单见文末对照）：

```

Append one row to the end-of-document comparison table (the current last row is `| 31 | test_extension_facade_exports_the_frozen_plugin_names | … |`):

```

| 32 | `test_no_unregistered_upward_imports` | 层秩向上连线（2026-10-17：切分后白名单仅 statusbar 2 条，`extensions/` 跳过） |

```

## III. Acceptance Commands

```powershell

git --no-pager diff --stat .trae/rules/architecture-boundaries.md

Select-String -Path .trae/rules/architecture-boundaries.md -Pattern 'keymaps/base\|vim\|vsc'   # 期望 0 命中

Select-String -Path .trae/rules/architecture-boundaries.md -Pattern 'keymaps/keys\.py'          # 期望 ≥2 命中

Select-String -Path .trae/rules/architecture-boundaries.md -Pattern '已落地 \*\*32 个用例\*\*'  # 期望 1 命中

Select-String -Path .trae/rules/architecture-boundaries.md -Pattern 'L0 例外|零例外'            # 期望命中新增句

```

- Judgment: all 9 changes are replaced in place, the old `keymaps/base|vim|vsc` wording is reduced to zero, and all in-repo references use relative paths;

- This is a pure documentation file, but the whole batch includes code/test changes → the gate is merged into master plan §四 (no separate exemption).

## IV. Risks and Rollback

- The four cross-references (§一 text / §一 Mermaid / §二 table / §六 count) must be synchronized; otherwise the rules become self-contradictory → verify each change in place;

- Anchor mismatch = stop and report;

- Rollback: `git revert <this step's commit sha>`.
