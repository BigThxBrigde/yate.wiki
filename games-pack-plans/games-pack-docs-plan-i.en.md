# Wave I: Bilingual documentation (`games.*.md` + extension manual + CHANGELOG)

Upstream: [overview.md](overview.md) ｜ Depends on: C–G behavior finalized ｜ Exclusive files:

`yate/docs/games.en.md` (new), `yate/docs/games.zh.md` (new), `yate/docs/README.md`,

`yate/docs/extensions.en.md`, `yate/docs/extensions.zh.md`, `CHANGELOG.md`, `CHANGELOG.zh.md`

## I. Goals

1. Add **game manuals** (Chinese–English pairs): gameplay, key bindings, scoring, save-file format, resumable-play semantics,

   glyph switching, player name, and the module contract plus minimal example for "writing your own game with `game_engine`".

2. The extension manual (Chinese–English pairs) adds: the bundled list includes the game pack, an `api.data` subsection (4.15),

   §6 adds a "Shared Lua modules (`extensions/lib/`)" subsection, and the appendix function table gains 4 rows.

3. The guide list in `yate/docs/README.md` adds `games.*.md` (both the Chinese and English halves must be changed).

4. CHANGELOG is **not hand-edited**: it is generated from commit history by `python -m tools.changelog generate`

   (the file header already declares `do not edit by hand`); this wave only runs the generation command and commits the output.

## II. `games.en.md` / `games.zh.md` section structure (section numbers correspond one-to-one across both files)

| Section | Key content (writing notes for the English version / Chinese version is the matching translation) |
|---|---|
| 1. Quick start | `:game` lists available games; `:game snake` launches; `escape` quits; `r` restarts. The canvas is modal; keyboard input does not reach the editor |
| 2. The `:game` command | Argument syntax `:game <name>` / `:game player` / `:game player <name>`; three error messages (usage / unknown / already running) listed verbatim |
| 3. Games | 5 subsections: snake / pacman / sokoban / nethack / tetris, each containing: a screen mock (code block, monospace), key-binding table, scoring rules, win/lose conditions |
| 4. Saved data | Path `~/.yate/data/games/`; one table per file (field / type / meaning); the "resume play" semantics for `sokoban` and `nethack`; corrupt-file fallback behavior; how to clear saves manually (delete file / `yate.data.remove`) |
| 5. Player name and score authors | Defaults to the OS user name; `:game player <name>` overrides; the high-score board records `player` and local time |
| 6. Glyphs (NetHack) | nerd default, `v` toggles, ASCII fallback; font prerequisite (Nerd Font); glyph table 12 rows (semantic / nerd codepoint / ascii) |
| 7. Writing your own game | Where to put the file (`yate/extensions/*.lua` or user directory), the `require("game_engine")` contract table (full table in §III), `setup/teardown/snapshot` conventions, **minimal runnable example** (~30 lines: a red dot moving up/down + high score), how to store JSON via `yate.data` |
| 8. Lua lint | `python tools/lint_lua.py`, nine-rule table, exit code, how to skip (not provided — described as a hard gate) |

Writing constraints:

- Consistent with the positioning of `yate/docs/README.md`: this directory is the **off-site authority**; do not duplicate the extension manual's API details,

  cross-reference with relative links `[extensions.en.md](extensions.en.md)`.

- **No absolute local paths** may appear in the text (`doc-conventions.md` §5); always write the home directory as `~/.yate/data/games/`.

- The Chinese version uses Chinese punctuation; code identifiers stay in English; the two files must have identical section numbers and identical table row counts.

## III. `extensions.en.md` / `extensions.zh.md` additions

1. §2 list (around `extensions.en.md:49-55`): bundled additions

   "the `games` (the `:game` launcher for the bundled game pack) along with `snake` / `pacman` / `sokoban` /

   `nethack` / `tetris`; shared Lua modules live in `yate/extensions/lib/` (they are not loaded as extensions)".

2. New subsection (placed after 4.14): `### 4.15 Persistent data (api.data)`:

```markdown

`api.data` reads and writes small UTF-8 text documents under `~/.yate/data`.

It is the only file channel an extension gets: names are relative, absolute

paths and `..` are rejected (`ValueError`, surfaced to Lua as a Lua error or a

`false` return), and every write is atomic (temp file + replace).



| Lua | Returns |

|---|---|

| `yate.data.read(name)` | text, or `nil` when missing |

| `yate.data.write(name, text)` | `true` / `false` |

| `yate.data.remove(name)` | `true` / `false` (whether it existed) |

| `yate.data.list(prefix)` | Python list of names in a sub-directory (0-based) |



Bundled games keep one JSON document per game under `games/` -- see

[games.en.md](games.en.md) for the schemas.

```

   The Chinese version is the matching translation.

1. §6 "Lua extensions" adds a subsection `### Shared Lua modules (extensions/lib/)`:

   - Directory convention, `require("<stem>")`, each runtime gets its own copy (state is not shared between them),

     `lib/` is not loaded as an extension by the loader, adding a module requires no Python change (the loader preloads automatically),

     modules **must not** define `setup`/`teardown`;

   - Example: `local engine = require("game_engine")`.

2. The appendix function table (around `extensions.en.md:919-927`) gains 4 rows for `yate.data.*`.

## IV. `yate/docs/README.md`

The English list adds `- games.*.md -- the bundled game pack and the shared game engine;`,

The Chinese list adds `- games.*.md -- 随身游戏包与共享游戏引擎；`.

## V. CHANGELOG

```powershell

.venv\Scripts\python.exe -m tools.changelog generate

```

- This command regenerates `CHANGELOG.md` / `CHANGELOG.zh.md` from git history; the Chinese translation of new entries may be missing

  (`--require-zh` is only used in the release process), so this wave does **not** aim for a green `--require-zh`.

- If the tool behaves abnormally under a worktree (e.g., it needs the main branch name), record the actual observed output and fall back to the main agent manually appending

  the "commits for this task" entry to the Unreleased section — but prefer using the tool.

## VI. Acceptance commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_pack_wiki.py tests/test_manual.py -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

Manual text self-check:

```powershell

Select-String -Path yate\docs\games.*.md -Pattern 'C:\\Users|/home/|d:\\'

```

Must yield no matches (`doc-conventions.md` §5).

## VII. Risks

| Risk | Mitigation |
|---|---|
| Chinese–English version drift | Compare section by section; after writing, copy the same table and translate it |
| Duplicating API descriptions with the extension manual | The game manual only covers games and the engine contract; link API details to the extension manual |
| CHANGELOG tool depends on git history | Only run it after committing; on failure, fall back per section V and record honestly |
| Documentation references absolute paths | Section IV self-check command + `doc-conventions.md` §5 |
