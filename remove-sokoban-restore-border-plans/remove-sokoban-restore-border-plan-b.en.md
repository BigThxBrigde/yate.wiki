# plan-b: Remove Sokoban Design Information (Bilingual Documents)

> Subordinate to [overview.md](overview.md), wave-1. Executor: main agent (reason see overview.md §三).

> Hard constraint: the bilingual manual under `yate/docs/` must be added and updated simultaneously (doc-conventions §三).

## I. Input

- Overview §一 Goal 1; current state of `yate/docs/games.en.md` / `games.zh.md` /

  `extensions.en.md` / `extensions.zh.md`.

## II. Exclusive File List (only these may be modified)

| File | Action |

|---|---|

| `yate/docs/games.en.md` | Remove Sokoban entry + §3.3 entire section + renumber |

| `yate/docs/games.zh.md` | Mirror the same change |

| `yate/docs/extensions.en.md` | Remove sokoban from the game package list |

| `yate/docs/extensions.zh.md` | Mirror the same change |

## III. Specific Modifications (located by line)

1. **`yate/docs/games.en.md`**:

   - Remove line 30 table row `| Sokoban | :game sokoban | push every crate onto a goal |`;

   - Change usage string on line 38 `(games: nethack pacman snake sokoban tetris)` to

     `(games: nethack pacman snake tetris)`;

   - Remove the entire `### 3.3 Sokoban` section (lines 112-147, including ASCII art, key table, rules section,

     save section);

   - Change line 149 `### 3.4 NetHack` to `### 3.3 NetHack`;

   - Change line 176 `### 3.5 Tetris` to `### 3.4 Tetris`;

   - Remove save table row on line 215 `| sokoban.json | ... |`;

   - Change line 279 `engine.glyph` sample vocabulary `` (`block`, `shade`, `box`, `dot`, …) ``

     to `` (`block`, `shade`, `mid`, `dot`, …) `` (the `box` glyph is removed with plan-a,

     replaced with `mid` which remains in the vocabulary).

2. **`yate/docs/games.zh.md`** (mirror):

   - Remove line 27 table row `| 推箱子 | :game sokoban | 把所有木箱推上目标点 |`;

   - Remove sokoban from the usage string on line 35 synchronously;

   - Change line 45 "五款游戏共用同一套版式" to "四款游戏共用同一套版式";

   - Remove the entire `### 3.3 推箱子` section (lines 105-136);

   - Change line 138 `### 3.4 NetHack` to `### 3.3 NetHack`;

   - Change line 163 `### 3.5 俄罗斯方块` to `### 3.4 俄罗斯方块`;

   - Remove line 200 `| sokoban.json | ... |` row;

   - Change glyph vocabulary on line 256 ``（`block`、`shade`、`box`、`dot` …）`` to

     ``（`block`、`shade`、`mid`、`dot` …）``.

3. **`yate/docs/extensions.en.md`**: Remove `sokoban` from the `snake` / `pacman` / `sokoban` /

   `nethack` / `tetris` list on line 51.

4. **`yate/docs/extensions.zh.md`**: Same mirror on line 45.

Do not modify the four changelog generation files (veto reason see overview R1).

## IV. Test Cases

No new tests added (documentation change). Regression surface: `tests/test_mdlint.py` (md lint guard)

and `tests/test_pack_wiki.py` (wiki generated from docs, no sokoban hardcoding, confirmed by scan).

After renumbering the two documents, there are no cross-reference dependencies on `### 3.3/3.4/3.5` anchors

(confirmed by scanning the full text of games.*.md, only the heading lines themselves).

## V. Acceptance Commands (executed within wave-1, all exit code 0)

```powershell

Set-Location D:/Programming/yate-games

git grep -n -i sokoban -- yate/docs

.venv/Scripts/python.exe -m pytest tests/test_mdlint.py tests/test_pack_wiki.py tests/test_manual.py -q

```

`git grep` must return zero hits; pytest exit code 0.

## VI. Risks and Rollback

- Missing one side of the bilingual change → grep assertion red + manual diff review, then fill in;

- Wiki / manual tests have hidden dependencies on document structure → exposed by §V pytest, fix wording as needed

  (without changing structural semantics);

- Rollback: revert this commit per file.

## VII. Execution Log (backfill area)

- 2026-10-21 measured: `git grep -n -i sokoban -- yate/docs` → zero hits (exit code 1);

  `pytest tests/test_mdlint.py tests/test_pack_wiki.py tests/test_manual.py -q`

  → 78 passed, exit code 0; `tools.mdlint --auto-lang --check` run against the four modified documents and

  this plan directory — the MD013 hits in `yate/docs` are all pre-existing debt (this branch's formatting only covers

  `.trae/`, and all are on lines not modified this time; games.en.md:38 is a line changed this time, the table cell

  contains a runtime literal string that cannot be wrapped, already shortened from ~110 columns containing sokoban to 102 columns, registered as pre-existing debt to be migrated incrementally with the next modification), the 13 violations newly added by this task's plan document were all fixed to

  `0 violation(s)`.

- Commit: `a67ee59` (four documents + plan document lint fixes).
