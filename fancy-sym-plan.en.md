# fancy_sym Plan: Terminal Screensaver Mode (bisqwit mario.cc-style Sprite Parade)


- Branch: `feat/fancy-sym` (independent worktree; baseline after 2026-09-27 master merge =

  `19a5c1c`, master is 3 commits ahead (R13 rule / v0.2.6 release), no code conflicts)

- Status: **Implemented** (2026-09-27, landed in sub-plan order after v6.1 review;

  actual gate results and deviation record see §八)

- **Implementation plan split into sub-plans**: [fancy-sym-plans/](fancy-sym-plans/overview.md)

  (plan_A sprite pack → plan_B tools.pack rosters → plan_C config →

  plan_D Screen+wiring → plan_E docs → plan_F gate commit; A/C can run in parallel).

  This document retains feasibility/architecture/copyright/risk; execution details defer to the sub-plans below.

- Date: 2026-09-27


## 〇、Review Record (2026-09-27, after master merge)


Item-by-item verification of planned target files against post-merge code (line numbers evidenced by measurement):


1. **R13 component self-contained theme (master 9216480 added, affects plan_D)**:

   `ScreensaverScreen` as an L2 component must self-contain its styling—reference

   Textual theme variables via `DEFAULT_CSS` (`background: $background;`; yate theme bridged to

   Textual theme via L4, variables take effect automatically), and **does not** inject colors from L3/L4, nor mutate

   widget `.styles.*` in L3. Architecture guards T1/T2 already at HEAD (20 cases).

2. **Architecture tests 18→20**: plan_D/plan_F acceptance numbers updated; new package

   `editor_sprites` must be registered into `UI_FREE_PACKAGES` at `tests/test_architecture.py:84`

   (belongs to plan_A).

3. **app.py idle wiring fix**: the planned `message_hook` does not exist (0 hits across repo).

   Measured: Textual 8.2.8 `App.on_event` (textual/app.py:4060) receives **all**

   InputEvent (Key + Mouse, including those already consumed by widgets) before dispatch—the only reliable

   idle probe point. YateApp overrides `on_event`: after poke, `await super().on_event()`.

4. **Push path aligned with existing patterns**: L3 already has `Editor.push_overlay` (editor.py:1390,

   with message-line reset built in); toggle action goes through `editor.push_overlay(...)` +

   `isinstance(self.app.screen, ScreensaverScreen)` to decide pop; idle auto-trigger reuses

   `self.editor.execute_action("toggle_screensaver")` (same registry-dispatch pattern as `action_quit` at app.py:244, inherently re-entrancy-safe).

5. **Other targets verified unchanged**: `alt-shift-s` keybinding is free (0 hits in keymaps across repo);

   config.py `_KNOWN_OPTIONS` + `_extract_*` shape unchanged (plan_C still valid);

   tools/pack cli.py+icon.py structure unchanged (plan_B still valid); actions.py import of

   editor_view has no architecture-guard blocker (R5 only forbids editor.py→actions reverse).

6. **worktree has no .venv yet**: create per preparation step in [sub-plan README](fancy-sym-plans/overview.md)

   (master v0.2.6 release does not change the dependency manifest).


## 一、Goals and Non-Goals


### Goals (corresponding to the user's 4 requirements)


1. **Trigger method**:

   - Manual: `Alt+Shift+S` toggles screensaver (`Alt+Shift+P` is taken by command palette,

     `alt+shift+s` verified unclaimed across repo, see §2.2);

   - Automatic: no mouse/keyboard activity for N seconds (default 120s, configurable via yaterc, 0=disabled)

     auto-activates.

2. **Behavior**: sprites enter from off the left edge of the screen, traverse the full terminal width horizontally (spawn row

   random, covering top to bottom), each sprite displayed for a fixed duration (default 10s, configurable) or until it exits

   the screen, then switches to the next one.

3. **Character roster**: built-in 27 classic pixel characters shuffled in rotation (no consecutive repeats),

   covering FC (Famicom) classics (mario/pacman/galaga/megaman/bomberman/samus/

   link/ice climber/dig dug, etc.) + The Amazing Digital Circus quintet

   (pomni/jax/ragatha/caine/gangle) + original group;

   **all characters ≥2 frames** (see §4.4).

4. **Coverage**: covers the entire terminal (Textual `Screen` full-screen stack); any subsequent key press /

   mouse movement exits the screensaver and restores the editing session.


### Non-Goals


- No status-bar-embedded sprites (that earlier route was superseded by the screensaver approach).

- No multi-sprite-on-screen, sound effects, encrypted clock, or other classic screensaver extras (deferred as future enhancements).

- v1 does not import user PNG directories (future enhancement; render pipeline already compatible).

- Does not replicate 60Hz dithered jitter (TTY has no per-pixel redraw budget).


## 二、Feasibility Analysis (evidenced conclusions)


### 2.1 Textual capabilities (evidence: textual 8.x source in this repo's venv)


| Need | Mechanism | Evidence |
|---|---|---|
| Full terminal coverage + session restore | `App.push_screen` / `pop_screen` (Screen stack; after push main screen freezes, pop auto-redraws) | `textual/app.py:2895,3096` |
| Idle detection (global input hook) | `App(message_hook=...)`: **any** message reaching App (Key/Mouse…) passes through this callback first | `textual/app.py:2140,2187-2188` |
| Full-screen animation | Inside Screen, `set_interval(1/fps)` rebuilds entire Rich `Text` (100x30≈3k chars, microsecond-scale) | — |
| Exit consumes key | Screen overrides `on_key` → `pop` + `event.stop()` (does not leak into editor, per spirit of R10) | — |


### 2.2 yate-side status quo (evidence: `file:line`)


- `Editor` holds `self.app` (`yate/editor.py:98`) → L3 actions can directly

  `push_screen`/`pop_screen`.

- `alt+shift+p` is the command palette default key (`yate/keymaps/vsc.py:101`,

  `editor.py:674`); no `alt+shift+s` / `ctrl+alt+*` claimed across repo →

  **`Alt+Shift+S` is available**.

- Action registration goes through `reg(name, fn, desc)` in `actions.py` (`actions.py:142`);

  key bindings live in `keymaps/vsc.py` + `vim.py` (key → action name).

- Config whitelist `_KNOWN_OPTIONS` (`yate/config.py:53`); new options added per existing

  `_extract_*` pattern.

- Architecture guards 18 cases (`tests/test_architecture.py`) continue to block regressions.


### 2.3 Render spec (half-block per-pixel coloring, same mechanism as bisqwit original)


- **Half-block (▀/▄/█) per-pixel**: each half-row = 1 pixel, each pixel independently colored

  (upper = foreground / lower = background), row pair r covers pixel rows 2r/2r+1. In full-screen mode vertical

  space is abundant, color fidelity far better than braille (single color per cell)—braille only needed for single-line embedded

  schemes, already deprecated.

- Sprite spec: **12~25 px wide x 8~17 px tall** (= 6~9 text rows tall, 30-row

  terminal takes 1/3 screen), detail level aligned with bisqwit original 16x16/34x32.

- Bitmaps designed at native resolution (no lossy scaling); transparent pixels show screensaver background;

  data modules assert frames same size, palette keys complete.

- Visual baseline (verified): `fancy_sym_preview/roster.svg` — full 27-character roster

  per-pixel render + actual full-terminal-size snapshot (after landing, regenerated via one command from product bitmaps using

  `python -m tools.pack rosters`).


### 2.4 Copyright and attribution (evidence: upstream LICENSE full text, GPL-3.0)


Conclusion same as v3; key points retained:


1. **Toward that_editor**: zero copying of its code/bitmaps (GPL-3.0 strong copyleft infection),

   only borrowing ideas and format → no infringement; `editor_sprites` docstring, README,

   CHANGELOG attach `Inspired by Joel Yliluoma's "that_editor"` attribution.

2. **Toward character IP**: roster includes Nintendo (mario/goomba/mushroom/star/link/ice

   climber/samus), Bandai Namco (pac-man/ghost/dig dug/galaga),

   Capcom (megaman), Konami (bomberman), Glitch Productions

   (The Amazing Digital Circus pomni/jax/ragatha/caine/gangle) likenesses →

   low but non-zero risk; mitigation: optional screensaver off by default, original approximate drawings, non-commercial,

   no official art assets; `screen_saver["characters"]` supports enabling only fully original

   likenesses (duck/snake/frog/slime are original or generic shapes).

3. No claim of affiliation with or endorsement by any rights holder.


## 三、Alternatives and Rejection Rationale


| Alternative | Description | Rejection rationale |
|---|---|---|
| A. **Full-screen Screen screensaver** (**adopted, user decision**) | Screen stack full-terminal coverage, sprite parade | Fully satisfies the 4 requirements; maximum sprite detail; clean exit with zero residue in editing session |
| B. Textual layers overlay (no push) | Layer over main screen | Main screen still receives layout/focus events, "freeze session" semantics unclean; occludes editor but keys still enter editor |
| C. Status-bar embed/strip (v2/v3 route) | Single-line small sprites | User decided to switch to screensaver; single-line 2~4px physical limit cannot satisfy "complete character" |
| D. Real images (sixel/kitty protocol) | Terminal image paste | conhost unsupported, Textual core unsupported |
| E. IdleTracker with background thread timer | Thread + callback | Textual UI objects are not thread-safe; instead use App-side 1s polling pure-data Tracker, zero threads |


## 四、Architecture Design


### 4.1 Modules and layering


```mermaid
flowchart TD
    subgraph L4["L4 外壳 app.py"]
        HOOK["message_hook → idle.poke()"]
        POLL["set_interval(1s) → idle 检查"]
    end
    subgraph L3["L3 调度"]
        ACT["actions.py reg(toggle_screensaver)<br/>keymaps vsc/vim: alt-shift-s"]
    end
    subgraph L2["L2 组件"]
        SS["editor_view/screensaver.py<br/>ScreensaverScreen(Screen)<br/>行走状态机 + 10fps 渲染"]
    end
    subgraph L0["L0 叶子"]
        CFG["config.py<br/>screensaver_* 三选项"]
        SPR["editor_sprites/<br/>render.py 盲文渲染纯函数<br/>characters.py 注册表+shuffle<br/>chars/*.py 17 只角色位图"]
        IDLE["services/idle_tracker.py<br/>IdleTracker 纯数据(无计时器/无UI)"]
    end
    HOOK --> IDLE
    POLL -->|"due→push"| ACT
    ACT -->|"push/pop"| SS
    SS -->|"get_character/render_frame/shuffle"| SPR
    SS --> IDLE
    CFG --> ACT
```


Dependencies all point downward; no new Protocol/`TYPE_CHECKING`/`Any`; constructors pass concrete objects.


### 4.2 State machine and timing


```mermaid
sequenceDiagram
    participant U as 用户输入
    participant A as YateApp (L4)
    participant I as IdleTracker (L0)
    participant S as ScreensaverScreen (L2)
    participant R as editor_sprites (L0)

    U->>A: 任意 Key/Mouse 消息
    A->>I: message_hook → poke()
    Note over I: 1s 轮询: now-last > idle 秒?
    I-->>A: due → push ScreensaverScreen
    loop 每 1/fps (10fps)
        S->>R: walk_x / frames / 逐格 (glyph,color)
        S->>S: 重建整屏 Text → update
    end
    alt 精灵出屏 或 switch 秒到
        S->>R: shuffle_next()（不连续重复）
        S->>S: 换角色/换随机行
    end
    U->>A: 任意输入
    A->>S: on_key/on_mouse → pop_screen + stop
```


- Walk: `x = advances px_per_tick every tick after spawn`; spawn row random (clamp within

  sprite height); exits screen (x > width) → switch to next sprite (guaranteed display switch seconds:

  if not yet elapsed, stop at right edge until elapsed then exit).

- shuffle: queue-style no consecutive repeat (simple impl: `random.shuffle` full permutation, reshuffle when exhausted,

  avoid consecutive same name).

- Exit: `on_key` / `on_mouse_move` (first move within threshold exits) →

  `app.pop_screen()` + `event.stop()`.

- toggle: when active, `Alt+Shift+S` = exit; when inactive = enter (same action inspects

  current screen type).


### 4.3 Config (L0 `config.py`, yaterc dict style)


yaterc is a Python file; `screen_saver` is a plain dict literal (keys/values separated by colons):


```python
screen_saver = {
    "enable": True,       # 总开关（默认 True；False = 完全关闭，含快捷键）
    "interval": 120,      # 无输入自动触发秒数；0 = 仅手动 Alt+Shift+S
    "switch": 10,         # 每只精灵保底展示秒数
    "characters": [],     # 启用子集（角色名白名单）；空 = 全部 27 只
}
```


- Parsing: `config.py` adds `_extract_screen_saver`—value must be a dict (else error

  "screen_saver must be a dict"); frozen key set `{enable, interval, switch,

  characters}`, unknown keys reported one by one; missing keys use defaults; type-check bool/int/int/

  list[str] (int range 0–3600).

- Character-name membership check placed at L3 assembly point (`app.py` compares using `character_names()`,

  unknown names reported to message line)—config stays zero character knowledge (leaf package decoupled).

- `YateConfig` adds field `screen_saver: ScreenSaverConfig` (frozen

  dataclass, default enable=True, interval=120, switch=10, characters=()).

- docstring option table synced.


### 4.4 Character roster (v1 total 27, all original bitmaps, per-pixel colored, all characters ≥2 frames)


| Group | Character | Size (px) | Frames | Notes |
|---|---|---|---|---|
| mario group | mario | 14x17 | 3 | walk A/legs-together/C |
| | goomba | 16x11 | 2 | feet swap |
| | mushroom | 14x11 | 2 | cap pattern red/white swap |
| | star | 14x12 | 2 | blink |
| | coin | 10x8 | 4 | coin spin (wide/narrow/line/narrow) |
| | fire flower | 12x10 | 2 | petals red↔orange |
| pac-man group | pacman | 14x11 | 2 | mouth open/closed |
| | ghost ×4 (blinky/pinky/inky/clyde) | 16x10 | 2 | **same template, recolor** (red/pink/cyan/orange), pupils switch left/right |
| shooter group | galaga ship | 15x10 | 2 | engine spark/wingtip recolor |
| FC hero group | megaman | 14x14 | 2 | running leg swing |
| | bomberman | 14x14 | 2 | arm-swing walk |
| | samus | 14x12 | 2 | step |
| | link | 12x12 | 2 | step |
| | ice climber | 12x12 | 2 | leg kick |
| | dig dug | 12x12 | 2 | step |
| TADC group | pomni | 15x16 | 2 | red/blue jester hat + bells, red/blue heterochromia, blink |
| | jax | 16x22 | 2 | purple rabbit long ears pink inner, yellow vertical-pupil eyes, big front teeth, blink |
| | ragatha | 14x17 | 2 | orange yarn hair, button eyes, blush, blue dress white dots, blink |
| | caine | 16x16 | 2 | teeth head + floating eyeball + pink gums + top hat, red tailcoat white gloves, pupil drift |
| | gangle | 14x13 | 2 | white mask (comedy smile↔tragedy cry switch) + red ribbon body |
| original group | duck / snake / frog / slime | 12~25 wide | each 2 | sway/writhe/squat-jump/bounce |


v6a adjustment (user decision): removed 5 overly simple old likenesses (invader

squid/crab/octopus, ufo, battle city tank), added The Amazing Digital Circus

quintet in their place, total stays 27. shuffle queue no consecutive repeat;

`screen_saver["characters"]` empty = all 27, non-empty = whitelist subset

(original 4 can be enabled alone, for IP-concern scenarios).


### 4.5 ScreensaverScreen (L2 `editor_view/screensaver.py`)


- `class ScreensaverScreen(Screen)`, full-screen default layout; constructor injects

  `characters: tuple[str, ...]` (already filtered by rc), `switch_seconds: int`.

- `on_mount`: `set_interval(1/10)` animation; `Static` full-screen render: background

  `theme.bg`, sprite composited by (row, x) half-block/braille; dimmed hint bottom-left

  "any key exits · alt+shift+s toggles" (hidden after 5s).

- Render core reuses L0 pure functions (same algorithm as preview script); style strings assembled in L2.

- Exit = `pop_screen`; `on_unmount` removes timer (Textual auto-cleans with Screen

  lifecycle).


## 五、Step-by-step Implementation Plan (overview; detailed steps in [fancy-sym-plans/](fancy-sym-plans/overview.md))


> Interpreter unified as `.venv\Scripts\python.exe`, run from worktree root.
> The following is an overview of the original steps; **for step-by-step execution the input/files/acceptance use the corresponding sub-plan**:
> Step 1 → [plan_A](fancy-sym-plans/fancy-sym-sprites-plan-a.md);
> tools.pack rosters → [plan_B](fancy-sym-plans/fancy-sym-rosters-tool-plan-b.md);
> Step 2 → [plan_C](fancy-sym-plans/fancy-sym-config-plan-c.md);
> Step 3 → [plan_D](fancy-sym-plans/fancy-sym-screen-plan-d.md);
> Step 4 → [plan_E](fancy-sym-plans/fancy-sym-docs-plan-e.md);
> Step 5 → [plan_F](fancy-sym-plans/fancy-sym-final-plan-f.md).


### Step 0: worktree environment


- **Action**: `py -3.12 -m venv .venv`; `pip install -e ".[dev,ts]"`.

- **Acceptance**: `pytest tests/ -q` baseline all green; `pyright yate/ tests/ tools/` zero diagnostics.

- **Effort**: small.


### Step 1: L0 character package expansion + render/registry + roster generator


- **Files changed**: `yate/editor_sprites/` (`render.py` types + `walk_x` + half-block

  render pure fn + assertions; `characters.py` registry + `character_names` + `shuffle_order`;

  `chars/` 27 data modules); `tools/pack/rosters.py` (new) +

  `tools/pack/cli.py` (register `rosters` subcommand); `tests/test_editor_sprites.py`.

- **tools command**: `python -m tools.pack rosters [--output FILE]`—regenerates roster preview SVG from product

  bitmaps + renderer (enlarged pixel-grid full-roster image, single source of truth, one-click re-view after bitmap changes).

- **Tests**: half-block render four forms (█/▀/▄/empty), `walk_x` wrap-around, frame same-size assertion,

  palette key completeness assertion, all-characters-≥2-frames assertion, `shuffle_order` no consecutive repeat,

  `character_names() == 27`.

- **Acceptance**: new test file all green + pyright zero diagnostics; `python -m tools.pack

  rosters` exits 0 and regenerates roster.svg.

- **Effort**: large (bitmap drawing dominant, 27 × 2~4 frames).


### Step 2: L0 `screen_saver` dict config


- **Files changed**: `yate/config.py` (`ScreenSaverConfig` frozen dataclass +

  `YateConfig.screen_saver` field + `_KNOWN_OPTIONS` add `screen_saver` +

  `_extract_screen_saver` validation + docstring); `tests/test_config.py`

  (default values / valid dict / unknown key rejected / illegal type rejected / non-dict rejected, five cases).

- **Acceptance**: `pytest tests/test_config.py -q` all green.

- **Effort**: small. **Can run in parallel with Step 1.**


### Step 3: L2 Screen + L3 action/keybinding + L4 wiring


- **Files changed**:

  - `yate/editor_view/screensaver.py` (new, §4.5);

  - `yate/actions.py`: `reg("toggle_screensaver", ...)` (reads current screen

    type to decide push/pop);

  - `yate/keymaps/vsc.py` / `vim.py`: `alt-shift-s` → `toggle_screensaver`;

  - `yate/app.py`: when `screen_saver["enable"]` is true, install `message_hook=

    self._poke_idle` + 1s `set_interval` checking `interval` expiry → push;

    when constructing Screen pass `characters` filtered roster and `switch` seconds;

  - `tests/test_screensaver.py` (pilot: after push there is a full-screen widget; any key

    pops and `event.stop()`; toggle second execution returns to editor screen; narrow terminal does not throw).

- **Acceptance**: `pytest tests/test_screensaver.py -q` all green;

  textual-pilot-smoke smoke (enter → animation advances → after exit editor text intact);

  `pytest tests/test_architecture.py -q` 18 passed.

- **Effort**: medium.


### Step 4: Documentation


- `yate/docs/yaterc.en.md`/`.zh.md` `screen_saver` dict example;

  `README.md`/`README.zh.md` highlights + example + Inspired by attribution;

  `CHANGELOG.zh.md` Unreleased entry (incl. attribution).

- **Effort**: small.


### Step 5: Gate closure + backfill + commit


- `pyright yate/ tests/ tools/` zero diagnostics; `pytest tests/ -q` all green (incl. 18

  architecture cases); backfill this document's real results; commits:

  - `feat(sprites): add pixel sprite pack and shuffle registry`

  - `feat(config): add screen_saver dict option (enable/interval/switch/characters)`

  - `feat(tools): add pack rosters subcommand rendering roster preview`

  - `feat(screensaver): add full-terminal screensaver screen with idle trigger`

  - `feat(actions): add toggle_screensaver action (alt+shift+s)`

  - `docs: document screensaver options`


### Dependency relationships


```mermaid
flowchart LR
    S0["Step 0 环境"] --> S1["Step 1 角色包(大)"]
    S0 --> S2["Step 2 配置(小)"]
    S1 --> S3["Step 3 Screen+接线"]
    S2 --> S3
    S3 --> S4["Step 4 文档"]
    S4 --> S5["Step 5 门禁+提交"]
```


## 六、Risk List and Rollback


| Risk | Probability | Mitigation |
|---|---|---|
| 27 sprite bitmaps is large, concentrated effort | Certain | recolor/template reuse (ghost×4, slime phase frames); grouped progress; first 10 to standard usable then fill rest (registry naturally supports incremental) |
| `message_hook` high-frequency call overhead | Low | poke() only updates a monotonic timestamp, nanosecond-scale |
| Terminal panel PTY keeps outputting during screensaver | Low | output goes to existing buffer, redraw after pop shows it; screensaver does not touch PTY |
| Half-block glyph compatibility | Low | ▀/▄/█ are old CP437 glyphs, far wider coverage than braille block; Sextants unused |
| Key leak into editor on exit | Medium | Screen `on_key` pops first then `event.stop()`; pilot case asserts editor text unchanged |
| Character trademark/IP | Low | §2.4 mitigation + original subset optional |
| Screen generics/style strings under pyright strict | Low | render pure fn outputs structured tuples, no Any; Screen generic uses default `Screen[None]` |


**Rollback path**: feature consists entirely of new modules + three assembly points (actions/keymaps/app);

rollback = revert branch commits.


## 七、Pre-delivery Self-check (passed)


- [x] User's 4 requirements mapped one-by-one to goals §一;

- [x] Steps complete (input/files/output/acceptance command/effort), Step1/2 can run in parallel;

- [x] Architecture compliant: L0 pure logic (idle_tracker no UI, sprites no Textual),

      L2 self-contained Screen, L3 action registration, L4 hook wiring; no new Protocol/

      `TYPE_CHECKING`/`Any`; R10 (screensaver consumes keys), R12 (no direct devtools connection)

      not triggered;

- [x] Diagrams: layering flowchart, timing sequence, step-dependency flowchart;

- [x] Copyright compliant (§2.4): zero copy of upstream expression, attribution in docstring/README/CHANGELOG,

      roster grouped by rights holder and full-original subset provided;

- [x] Four properties: robust (narrow terminal clamp, illegal rc value rejected, exit no key leak),

      maintainable (data/render/state-machine/wiring layered), performant (10fps, poke nanosecond-scale,

      zero overhead when off by default), extensible (character = data module + one registry line; PNG dir deferred to enhancement).


## 八、Implementation Backfill (2026-09-27)


### Commit sequence (feat/fancy-sym, none pushed)


| Commit | Content |
|---|---|
| `1ba5c53` | docs(plans): fancy-sym screensaver plan + sub-plan set |
| `cb94b48` | feat(sprites): L0 sprite package editor_sprites (27, render + shuffle registry) |
| `c019f22` | feat(tools): `python -m tools.pack rosters` preview generator |
| `5937ce4` | feat(config): yaterc `screen_saver` dict option |
| `6766bed` | feat(screensaver): ScreensaverScreen + toggle_screensaver action/keybinding + idle wiring |
| `43a5c88` | docs(screensaver): yaterc guide / README bilingual attribution / bilingual changelog |
| (this backfill) | docs(plans): main plan backfill + sub-plan completion markers |


### Gate final state (measured)


- pyright (strict): `yate/ tests/ tools/` → **0 errors, 0 warnings,

  0 informations**;

- pytest: **1326 passed, 7 skipped** (baseline 1318 passed / 7 skipped +

  this branch adds 8 cases: `test_idle_tracker.py` 3 + `test_screensaver.py` 5;

  `test_action_table.py` is runtime-iterated registry, adds no parameterized cases);

- Architecture guard: `tests/test_architecture.py` → **20 passed** (baseline also 20,

  plan_A already registered `editor_sprites` into `UI_FREE_PACKAGES`);

- `python -m tools.pack rosters` → exits 0 (generates 633 KB `roster.svg`,

  untracked artifact at repo root by convention, not committed);

- Temp preview dir `.trae/documents/fancy_sym_preview` → does not exist.


### Deviations from plan (all measured-based)


1. **alt+shift+s dispatch path** (deviates from plan_D's keybinding-table approach): dual-modifier alt combo

   `textual_key_to_raw` returns None (keyproto/legacy.py:118-124 only maps single-modifier

   alt combos), raw-byte dispatch and keybinding-table binding both dead ends. Following the `alt+shift+p` precedent,

   add a global key-name special-case in `Editor.handle_key` forwarding to `toggle_screensaver`;

   vim/vsc keybinding-table entries are display-only.

2. **toggle logic landing** (deviates from plan_D's actions.py approach): the existing

   `tests/test_action_table.py` contract requires all action-table entries to be thin forwards (the stub's

   `__getattr__` only supports single-layer hook recording); putting logic in actions.py would crash the stub

   (`'function' object has no attribute 'screen'`). Moved into

   `Editor.toggle_screensaver()` (aligns with "Editor holds cross-collaborator operations" convention),

   actions.py keeps a one-line forward and registers it in `FORWARDED_HOOKS`.

3. **plan_C**: `screen_saver` not added to `_KNOWN_OPTIONS` as written, instead follows

   the `language_servers` dedicated extraction path (`_extract_screen_saver` called directly at end of

   `_extract_options`, config.py:572). Functionally equivalent: validation and

   error reporting all inside the dedicated extractor; `_KNOWN_OPTIONS` only serves scalar option collection.

4. **plan_D internal refinements** (found during implementation, fixed within design):

   - `_check_idle` adds "skip if screensaver already active" guard: otherwise idle polling due is always true,

     push/pop every second (ringing), and manually-opened screensaver gets killed by idle timer; decided using

     `self.screen` not `self.app.screen` (under pyright strict `Screen.app`

     returns `App[Unknown]`, triggering reportUnknownMemberType);

   - `ScreensaverScreen` exits via its own `self.dismiss()` (textual

     screen.py:2048, type intact, no App handle needed);

   - `IdleTracker` supports injected clock (tests avoid real sleep).


### Roster final state


27 characters consistent with §4.4 (FC classics + The Amazing Digital Circus quintet + original, all characters

≥2 frames); jax shape raised one notch per feedback; old characters with insufficient frames (cherry/heart etc.) replaced

per v6.1 review. Final preview: `python -m tools.pack rosters` → `roster.svg`.


### Second iteration (2026-09-28, feedback fixes, commit `5353c9b`)


User accepted three feedback points, all landed and rewrote §4.2/§4.5 single-sprite model into a parade troupe:


1. **scrollbar flash**: Textual `Screen` defaults to `overflow-y: auto`; on first frame

   before layout settles a momentarily over-tall scrollbar appears; screensaver Screen and canvas changed to

   `overflow: hidden` + `width/height: 1fr` to eliminate.

2. **single sprite monotonous → parade troupe**: `Walker` dataclass list—

   newest walker spawns a successor when it reaches 25%–50% (random) of the full path; successor name

   must differ from all running walkers (shuffle bag excludes running names), row band does not intersect any running walker;

   no spawn when row full; when screen empty immediately spawn one. `switch` semantics changed to "minimum

   interval seconds between two spawns" (default 0), larger slows the pace.

3. **fixed step width → follow terminal**: originally `switch`-second timing triggered before finishing walk (≈fixed

   100-column truncation); changed so walker only exits from right edge by "current terminal width + sprite width",

   step width auto-follows on window resize.


Supporting: `shuffle_order` fixed existing infinite loop (single-name whitelist + avoid name collision);

tests +5 (name/row-band distinct, 25–50% boundary, switch lower bound, max one per single name, no spawn when row full),

`test_screensaver.py` switched to public surface (`Walker` / `walkers` /

`advance_tick`) to satisfy pyright reportPrivateUsage. Gate: pyright 0 diagnostics,

1331 passed / 7 skipped, architecture guard 20 passed.


### Third iteration (2026-09-28, spawn window configurable, commit `30e4d4a`)


1. **default window retuned**: successor spawn point changed from 25%–50% to full-path **1/8–1/3**

   (random), `ScreensaverScreen._spawn` and tests synced.

2. **`dist_lower_bound` / `dist_upper_bound` new keys**: explicitly fix spawn window,

   accept float within `(0, 1)` or `"p/q"` fraction string (mixable). Setting both keys

   fully supersedes `switch`; setting only one, `lower >= upper`, or out-of-range pair

   rejected into `config.errors` (`ScreenSaverConfig.dist_bounds` property

   aggregates the check; unset or rejected = `None`, screensaver falls back to built-in window + switch lower bound).

   Parser `_parse_journey_fraction` rejects bool (int subclass), division by zero, and

   non-numeric strings.

3. Docs: bilingual yaterc (example + key table + parade-troupe paragraph, fixed lingering

   25%–50% old wording).


Gate: pyright all-repo 0 diagnostics; 1343 passed / 7 skipped (adds 6 cases:

fraction/float/mixed parsing, missing one key, reversed order, 5 illegal values, bounds override

switch=10 behavior verification).


### Fourth iteration (2026-09-28, same-band distance rule, commit `af6dbf4`; master merge `fbb8bf5`)


User instruction: on the same row band, allowing two sprites' spacing to exceed `dist_upper_bound` to permit spawning,

but **overlap is absolutely forbidden** (incl. minimal cases). Landed as four points:


1. **row-band reuse rule** (new `_row_is_available` method): a row band is either free of walkers

   (original idle rule), or all walkers intersecting it have already walked far away—the gap between a walker's tail

   (`elapsed − sprite_w`) and the spawn column (right edge 0) must be **strictly greater than**

   `dist_upper_bound × journey`; when `dist_bounds` not configured, built-in upper bound 1/3 is used.

2. **trigger timing unchanged** (one-time handoff): mathematically provable that the triggering walker's own row band is never

   available (`gap = spawn_at − w_trigger ≤ upper×(W+w_trigger) − w_trigger

   < upper×(W+w_new) = floor`), same-band reuse only happens on earlier-born, already-far walkers'

   row bands—no per-tick retry introduced, shuffle-bag semantics unaffected.

3. **overlap structurally excluded**: `gap > floor > 0` guarantees no contact at birth; all

   sprites same speed (one column per tick), birth spacing lifelong constant → if no overlap at birth then never

   overlap, no runtime collision detection needed.

4. **`_paint` same-band compositing**: original "one sprite per row" (`setdefault`) would swallow the second

   sprite on the same text row; rewritten as x-sorted + cursor-pad-spaces multi-sprite compositing, both-edge

   clipping unchanged.


Tests: parade cases rewritten to invariant "same-band pair spacing > `dist_upper_bound`×journey"

(asserted across 600 ticks), added 80×3 single row-band + `switch=8` deterministic same-band spawn

case; fixed two pyright typing issues (attribute narrowing inheritance caused `Never`, changed to capture

snapshot first then assert).


Gate: pyright all-repo 0 diagnostics; **1344 passed / 7 skipped** (baseline 1343 +

adds 1). master (e048938, only touches `tests/test_app_textual.py`) merged cleanly,

full gate re-run after merge passed.


Docs backfill: yaterc bilingual parade-troupe paragraph changed to same-band distance rule wording; changelog

four-piece each adds one entry (`af6dbf4`).


### PR #33 AI review handling (2026-09-28, after commit `1bd6975`)


Gitee PR #33 "PR Watcher" review conclusion: no blockers, 1 improvement suggestion (to add before merge),

2 minor notes. Registered and handled item by item:


| Source finding | Level | Handling | Basis |
|---|---|---|---|
| `shuffle_order` rejection sampling has no iteration cap—pigeonhole guard only guarantees a solution **exists**; a barely-satisfiable multiset (e.g. `[a,a,a,b,b,c,c]` + `avoid="b"`) may have extremely low hit rate, theoretically repeated retries stall | 🟡 Medium | **Fixed**: `while True` → `for _ in range(1000)`, over cap gracefully degrades returning original order; docstring synced; added 2 tests (stub rng forced 1000 failures to verify cap path, barely-satisfiable multiset + avoid deterministically terminates) | bot suggested add before merge; complements local P1 pigeonhole guard—guard handles "no solution", cap handles "solution exists but hard to hit" |
| `_paint` rebuilds full canvas every tick, O(walkers × terminal height) | 🟢 Minor | **Registered, no change**: ~10Hz, 2–4 walkers scale fully acceptable, bot also explicitly "no change needed"; consider incremental drawing only with heavy concurrent sprites | review long-term suggestion #2 already filed same judgment |
| `alt+shift+s` exists both in keymap binding (vsc/vim) and editor global intercept | 🟢 Minor | **Registered, no change**: global intercept runs first, no double trigger (post-P6 fix order correct); if future extension binds same key, declare priority in extension docs | behavior consistent with P6 fix |


Gate: pyright all-repo 0 diagnostics; pytest 1347 passed / 7 skipped (+2 cap tests).


### Local branch review P1-P7 handling (2026-09-28, commits `00763fb`..`6380ae6`)


Local full-branch review (robustness 92/100) found 1 serious potential + 6 suggestions/filings,

handled item by item:


| # | Finding | Handling | Commit |
|---|---|---|---|
| P1 | `shuffle_order` multiset pigeonhole infinite loop: when most-frequent name > rest count +1, `while True` has no valid permutation, permanently freezes on 10Hz tick | **Fixed**: pigeonhole guard (most-frequent > `(n+1)//2` = no solution → return as-is) + screensaver rc whitelist `dict.fromkeys` dedupe + unsalvageable multiset test; later `673da84` added 1000-cap per PR #33 | `00763fb` |
| P2 | `IdleTracker.due(now, threshold)` dual clock-source redundancy, poke/due windows may silently misalign | **Fixed**: `due(threshold)` single clock (poke-injected clock authoritative), `app.py` dropped `import time` accordingly | `eccf33f` |
| P3 | `on_mouse_move` only `stop()` not `prevent_default()`, asymmetric with `on_key` | **Fixed**: added `prevent_default()` | `eccf33f` |
| P4 | `_row_is_available` variable `behind` actually means "distance from walker tail ahead of spawn column", naming counter-intuitive | **Fixed**: renamed `tail_gap` | `eccf33f` |
| P5 | `_spawn` pops name before checking row band, when row band unavailable early-return the name already burned from shuffle bag | **Fixed**: on rejected spawn the name returns to bag front | `eccf33f` |
| P6 | `alt+shift+s` intercept before command-line early-return, typing `:` command misfires screensaver | **Fixed**: moved intercept block after command-line early-return (existing `alt+shift+p` same-pattern behavior untouched, out of scope) | `1862386` |
| P7 | L4 `YateApp.__init__` directly `config.errors.append` unknown whitelist names (roster inside sprite package, config deliberately knows no sprite—compromise) | **Fixed** (structure): extracted `_report_unknown_screen_saver_characters()`, compromise reason into docstring; behavior unchanged | `1862386` |


Three long-term suggestions registered synchronously:


1. **Sprite registration opened to extensions** → plan already on disk

   (`.trae/documents/screensaver-extension-api-plan.md`, commit `1bd6975`),

   implemented (landed this round 2026-10-01, see `reviews-plans-full-sweep-plan.md` W2;

   commit `2ac19ed`);

2. **`_paint` incremental redraw** → registered, no change (~10Hz, 2-4 walkers scale acceptable,

   PR #33 bot same judgment);

3. **roster data externalized (TOML/JSON)** → registered, keep status quo (one file per character +

   import-time validation better on maintainability).


Fix plan doc: `.trae/documents/screensaver_review_fixes_plan.md` (`6380ae6`).

Gate: pyright all-repo 0 diagnostics; pytest 1345 passed / 7 skipped (after P1-P7,

+1 unsalvageable multiset test), 1347 passed / 7 skipped (after cap).
