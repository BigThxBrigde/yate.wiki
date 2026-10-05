# fancy_sym Proposal: Terminal Screensaver Mode (bisqwit mario.cc-style Sprite Parade)


> **Implementation Status**: ✅ Implemented — 2026-10-05 full audit: documentation claims match code artifacts.

  `19a5c1c`, master ahead by 3 commits (R13 rule / v0.2.6 release), no code conflicts)

- Status: **Implemented** (2026-09-27, landed in order per sub-plans after v6.1 review;

  gate results and deviation records see §八)

- **Implementation plan split into sub-plans**: [fancy-sym-plans/](fancy-sym-plans/overview.md)

  (plan_A sprite pack → plan_B tools.pack rosters → plan_C config →

  plan_D Screen+wiring → plan_E docs → plan_F gate+commit; A/C can run in parallel).

  This document retains feasibility/architecture/copyright/risk; execution details defer to the sub-plans.

- Date: 2026-09-27



## 〇、Review Record (2026-09-27, after master merge)



Verified the planned landing files against the post-merge code item by item (all cited line numbers measured):



1. **R13 component self-contained theming (added in master 9216480, affects plan_D)**:

   `ScreensaverScreen` as an L2 component must self-contain its styling — uses `DEFAULT_CSS` to

   reference Textual theme variables (`background: $background;`; yate's theme is bridged into a

   Textual theme at L4, variables take effect automatically), does **not** inject colors from L3/L4,

   and does not mutate widget `.styles.*` at L3. Architecture guards T1/T2 are at HEAD (20 cases).

2. **Architecture tests 18→20**: plan_D/plan_F acceptance numbers updated; new package

   `editor_sprites` must be registered in `tests/test_architecture.py:84`'s

   `UI_FREE_PACKAGES` (owned by plan_A).

3. **app.py idle wiring correction**: the originally planned `message_hook` does not exist (0 hits

   in the whole repo). Measured Textual 8.2.8 `App.on_event` (textual/app.py:4060) receives

   **all** InputEvents (Key + Mouse, including those already consumed by widgets) before dispatch,

   so it is the only reliable idle probe point — YateApp overrides `on_event`: after poking,

   `await super().on_event()`.

4. **Push path aligned with existing pattern**: L3 already has `Editor.push_overlay` (editor.py:1390,

   with built-in message-line reset); the toggle action goes through `editor.push_overlay(...)` +

   `isinstance(self.app.screen, ScreensaverScreen)` to decide pop; idle auto-trigger reuses

   `self.editor.execute_action("toggle_screensaver")` (same registry-dispatch pattern as

   app.py:244 `action_quit`, naturally reentrancy-safe).

5. **Other landing points verified unchanged**: `alt-shift-s` key is free (0 hits across keymaps);

   config.py's `_KNOWN_OPTIONS` + `_extract_*` shape unchanged (plan_C still valid as-is);

   tools/pack cli.py+icon.py structure unchanged (plan_B still valid as-is); actions.py importing

   editor_view has no architecture-guard obstacle (R5 only forbids editor.py→actions reverse).

6. **worktree has no .venv yet**: create it via the prep step in the [sub-plan README](fancy-sym-plans/overview.md)

   before execution (master v0.2.6 release does not change the dependency manifest).



## 一、Goals and Non-Goals



### Goals (matching the user's 4 requirements)



1. **Trigger methods**:

   - Manual: `Alt+Shift+S` toggle screensaver (`Alt+Shift+P` is taken by the command palette,

     `alt+shift+s` is verified free across the repo, see §2.2);

   - Auto: no mouse/keyboard activity for N seconds (default 120s, configurable in yaterc, 0=disabled)

     auto-enters.

2. **Behavior**: a sprite enters from off the left edge of the screen, walks horizontally across the

   full terminal width (spawn row random, covering top to bottom), each sprite shows for a fixed

   duration (default 10s, configurable) or until it exits the screen, then switches to the next one.

3. **Roster**: 27 built-in classic pixel characters shuffled in rotation (no consecutive repeats),

   covering FC (Famicom) classics (mario/pacman/galaga/megaman/bomberman/samus/

   link/ice climber/dig dug etc.) + the five members of "The Amazing Digital Circus"

   (pomni/jax/ragatha/caine/gangle) + an original group;

   **all characters have ≥2 frames** (see §4.4).

4. **Coverage**: covers the entire terminal (Textual `Screen` full-screen stack); any further key

   press / mouse movement exits the screensaver and restores the editing session.



### Non-Goals



- No in-status-bar sprite embedding (that earlier route was superseded by the screensaver approach).

- No multi-sprite-on-screen, sound effects, encrypted clock, or other classic-screensaver extras

  (listed as future enhancements).

- v1 does not import user PNG directories (future enhancement; render pipeline already compatible).

- Does not reproduce 60Hz dithered dithering (TTY has no per-pixel repaint budget).



## 二、Feasibility Analysis (evidence-based conclusions)



### 2.1 Textual Capabilities (evidence: textual 8.x source within this repo's venv)



| Need | Mechanism | Evidence |
|---|---|---|
| Full-terminal coverage + restore session | `App.push_screen` / `pop_screen` (Screen stack, main screen frozen after push, auto-repaint after pop) | `textual/app.py:2895,3096` |
| Idle detection (global input hook) | `App(message_hook=...)`: **any** message reaching App (Key/Mouse…) passes through this callback first | `textual/app.py:2140,2187-2188` |
| Full-screen animation | Within Screen, `set_interval(1/fps)` rebuilds the entire Rich `Text` (100x30≈3k chars, microsecond-scale) | — |
| Consume exit key | Screen overrides `on_key` → `pop` + `event.stop()` (does not leak into editor, in the spirit of R10) | — |



### 2.2 yate Side Status Quo (evidence: `file:line`)



- `Editor` holds `self.app` (`yate/editor.py:98`) → L3 actions can directly

  `push_screen`/`pop_screen`.

- `alt+shift+p` is the command palette default key (`yate/keymaps/vsc.py:101`,

  `editor.py:674`); no `alt+shift+s` / `ctrl+alt+*` is taken repo-wide →

  **`Alt+Shift+S` is available**.

- Action registration goes through `actions.py`'s `reg(name, fn, desc)` (`actions.py:142`);

  key bindings live in `keymaps/vsc.py` + `vim.py` (key→action name).

- Config whitelist `_KNOWN_OPTIONS` (`yate/config.py:53`), new options added following the

  existing `_extract_*` pattern.

- Architecture guard 18 cases (`tests/test_architecture.py`) continue to block regressions.



### 2.3 Render Spec (half-block per-pixel coloring, same mechanism as bisqwit's original)



- **Half-block (▀/▄/█) per-pixel**: each half-row = 1 pixel, each pixel independently colored

  (top half=foreground / bottom half=background), row pair r covers pixel rows 2r/2r+1. At full

  screen the vertical space is ample, color fidelity far exceeds Braille (one color per cell) — Braille

  was only needed for the single-line-embedded approach, now abandoned.

- Sprite spec: **12~25 px wide x 8~17 px tall** (= 6~9 text rows tall, 1/3 of a 30-row terminal),

  detail scale aligned with bisqwit's original 16x16/34x32.

- Bitmaps designed at native resolution (no lossy scaling), transparent pixels show the screensaver

  base color; data modules assert frames are same-size and palette keys are complete.

- Appearance baseline (verified): `fancy_sym_preview/roster.svg` — full 27-character roster rendered

  pixel-by-pixel + actual full-terminal-size snapshot (after landing, regenerate in one step from

  product bitmaps via `python -m tools.pack rosters`).



### 2.4 Copyright and Attribution (evidence: upstream LICENSE full text, GPL-3.0)



Same conclusion as v3; key points retained:



1. **Toward that_editor**: zero copying of its code/bitmaps (GPL-3.0 strong copyleft is contagious),

   only borrowing ideas and format → no infringement; `editor_sprites` docstring, README,

   CHANGELOG carry `Inspired by Joel Yliluoma's "that_editor"` attribution.

2. **Toward character IP**: the roster includes Nintendo (mario/goomba/mushroom/star/link/ice

   climber/samus), Bandai Namco (pac-man/ghost/dig dug/galaga), Capcom (megaman), Konami

   (bomberman), Glitch Productions (The Amazing Digital Circus pomni/jax/ragatha/caine/gangle)

   likenesses → low but non-zero risk; mitigation: opt-in screensaver off by default, original

   approximate bitmap drawing, non-commercial, no official art assets used; `screen_saver["characters"]`

   supports enabling only fully original likenesses (duck/snake/frog/slime are original or generic shapes).

3. No claim of affiliation with or endorsement by any rights holder.



## 三、Alternatives and Rejection Reasons



| Alternative | Description | Rejection Reason |
|---|---|---|
| A. **Full-screen Screen screensaver** (**adopted, user decision**) | Screen stack full-terminal coverage, sprite parade | Fully satisfies the 4 requirements; maximum sprite detail; exit restores session with zero residue |
| B. Textual layers overlay (no push) | Overlay on top of main screen | Main screen still receives layout/focus events, "freeze session" semantics not clean; obscures edit area but keys still reach editor |
| C. Status-bar embed / strip (v2/v3 route) | Single-line small sprite | User decided to switch to screensaver; single-line 2~4px physical ceiling cannot satisfy "complete character" |
| D. Real images (sixel/kitty protocol) | Terminal texture | conhost unsupported, Textual core unsupported |
| E. IdleTracker with background-thread timer | Thread + callback | Textual UI objects are not thread-safe; instead use App-side 1s polling pure-data Tracker, zero threads |



## 四、Architecture Design



### 4.1 Modules and Layering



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



### 4.2 State Machine and Timing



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



- Walking: `x = spawn then advance px_per_tick each tick`; spawn row random (clamped within

  sprite height); once off-screen (x > width) switch to next (with a guaranteed show of switch

  seconds: if time not yet up, hold at right edge until time elapses then exit).

- Shuffle: queue-style no-consecutive-repeat (simple implementation: `random.shuffle` full

  permutation, reshuffle when exhausted, avoid consecutive same names).

- Exit: `on_key` / `on_mouse_move` (first move within threshold exits) →

  `app.pop_screen()` + `event.stop()`.

- Toggle: when active, `Alt+Shift+S` = exit; when inactive = enter (same action checks the

  current screen type).



### 4.3 Configuration (L0 `config.py`, yaterc dict style)



yaterc is a Python file; `screen_saver` is a plain dict literal (keys and values separated by colon):



```python

screen_saver = {

    "enable": True,       # 总开关（默认 True；False = 完全关闭，含快捷键）

    "interval": 120,      # 无输入自动触发秒数；0 = 仅手动 Alt+Shift+S

    "switch": 10,         # 每只精灵保底展示秒数

    "characters": [],     # 启用子集（角色名白名单）；空 = 全部 27 只

}

```



- Parsing: `config.py` adds `_extract_screen_saver` — value must be a dict (else error

  "screen_saver must be a dict"); frozen key set `{enable, interval, switch,

  characters}`, unknown keys reported one by one; missing keys use defaults; type checks

  bool/int/int/list[str] (int range 0–3600).

- Character-name membership validation lives at the L3 assembly point (`app.py` compares via

  `character_names()`, unknown names reported to message line) — config keeps zero character

  knowledge (leaf-package decoupling).

- `YateConfig` adds field `screen_saver: ScreenSaverConfig` (frozen

  dataclass, defaults enable=True, interval=120, switch=10, characters=()).

- docstring option table updated in sync.



### 4.4 Character Roster (v1 totals 27, all original bitmaps, pixel-colored, all ≥2 frames)



| Group | Character | Size (px) | Frames | Notes |
|---|---|---|---|---|
| mario group | mario | 14x17 | 3 | walk A/legs-together/C |
| | goomba | 16x11 | 2 | foot swap |
| | mushroom | 14x11 | 2 | cap pattern red/white swap |
| | star | 14x12 | 2 | blink |
| | coin | 10x8 | 4 | coin spin (wide/narrow/line/narrow) |
| | fire flower | 12x10 | 2 | petals red↔orange |
| pac-man group | pacman | 14x11 | 2 | mouth open/closed |
| | ghost ×4 (blinky/pinky/inky/clyde) | 16x10 | 2 | **same template, recolor** (red/pink/cyan/orange), pupils shift left/right |
| shooter group | galaga ship | 15x10 | 2 | engine spark/wingtip recolor |
| FC hero group | megaman | 14x14 | 2 | running leg swing |
| | bomberman | 14x14 | 2 | arm-swing walk |
| | samus | 14x12 | 2 | step |
| | link | 12x12 | 2 | step |
| | ice climber | 12x12 | 2 | leg kick |
| | dig dug | 12x12 | 2 | step |
| TADC group | pomni | 15x16 | 2 | red/blue jester hat+bells, red/blue heterochromia, blink |
| | jax | 16x22 | 2 | purple rabbit long ears pink inner, yellow vertical-pupil eyes, big front teeth, blink |
| | ragatha | 14x17 | 2 | orange yarn hair, button eyes, blush, blue dress white dots, blink |
| | caine | 16x16 | 2 | teeth head+floating eyeball+pink gums+top hat, red tailcoat white gloves, pupil drift |
| | gangle | 14x13 | 2 | white mask (comedy smile↔tragedy cry swap)+red ribbon body |
| original group | duck / snake / frog / slime | 12~25 wide | 2 each | sway/writhe/squat-jump/bounce |



v6a adjustment (user decision): removed 5 overly simple old figures (invader

squid/crab/octopus, ufo, battle city tank), replaced by the five TADC members, total held at 27.

Shuffle queue with no consecutive repeats; `screen_saver["characters"]` empty = all 27,

non-empty = whitelist subset (the 4 original-group ones can be enabled alone for IP-concern scenarios).



### 4.5 ScreensaverScreen (L2 `editor_view/screensaver.py`)



- `class ScreensaverScreen(Screen)`, full-screen default layout; constructor injects

  `characters: tuple[str, ...]` (already filtered by rc), `switch_seconds: int`.

- `on_mount`: `set_interval(1/10)` animation; `Static` full-screen render: base color

  `theme.bg`, sprites composited per (row, x) with half-block/Braille; dim hint at bottom-left

  "any key exits · alt+shift+s toggles" (fades after 5s).

- Render core reuses L0 pure functions (same algorithm as preview script); style strings assembled at L2.

- Exit = `pop_screen`; `on_unmount` removes timer (Textual auto-cleans with Screen lifecycle).



## 五、Step-by-step Implementation Plan (overview; detailed steps in [fancy-sym-plans/](fancy-sym-plans/overview.md))



> Interpreter unified as `.venv\Scripts\python.exe`, run from worktree root.

> The following is an overview of the original steps; **the inputs/files/acceptance for each step

> follow the corresponding sub-plan**:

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



### Step 1: L0 character pack expansion + render/registry + roster generator



- **Files changed**: `yate/editor_sprites/` (`render.py` types+`walk_x`+half-block

  render pure functions+asserts; `characters.py` registry+`character_names`+`shuffle_order`;

  `chars/` 27 data modules); `tools/pack/rosters.py` (new) +

  `tools/pack/cli.py` (register `rosters` subcommand); `tests/test_editor_sprites.py`.

- **tools command**: `python -m tools.pack rosters [--output FILE]` — regenerate the roster preview

  SVG from product bitmaps + renderer (pixel-grid magnified full-roster image, single source of

  truth, re-view in one step after bitmap changes).

- **Tests**: four half-block forms (█/▀/▄/empty), `walk_x` wraparound, frame same-size assert,

  palette-key completeness assert, all-characters ≥2-frames assert, `shuffle_order` no-consecutive-repeat,

  `character_names() == 27`.

- **Acceptance**: new test file all green + pyright zero diagnostics; `python -m tools.pack

  rosters` exits 0 and regenerates roster.svg.

- **Effort**: large (mostly bitmap drawing, 27 characters × 2~4 frames).



### Step 2: L0 `screen_saver` dict config



- **Files changed**: `yate/config.py` (`ScreenSaverConfig` frozen dataclass +

  `YateConfig.screen_saver` field + `_KNOWN_OPTIONS` adds `screen_saver` +

  `_extract_screen_saver` validation + docstring); `tests/test_config.py`

  (five cases: defaults / valid dict / unknown key rejected / invalid type rejected / non-dict rejected).

- **Acceptance**: `pytest tests/test_config.py -q` all green.

- **Effort**: small. **Can run in parallel with Step 1**.



### Step 3: L2 Screen + L3 action/keymap + L4 wiring



- **Files changed**:

  - `yate/editor_view/screensaver.py` (new, §4.5);

  - `yate/actions.py`: `reg("toggle_screensaver", ...)` (reads current screen

    type to decide push/pop);

  - `yate/keymaps/vsc.py` / `vim.py`: `alt-shift-s` → `toggle_screensaver`;

  - `yate/app.py`: when `screen_saver["enable"]` is true, install `message_hook=

    self._poke_idle` + 1s `set_interval` checking `interval` expiry → push;

    when constructing Screen pass the rc-filtered roster and `switch` seconds;

  - `tests/test_screensaver.py` (pilot: after push there is a full-screen widget; any key

    pops and `event.stop()`; toggle a second time returns to edit screen; narrow terminal throws no exception).

- **Acceptance**: `pytest tests/test_screensaver.py -q` all green;

  textual-pilot-smoke smoke (enter→animation advances→editor text intact after exit);

  `pytest tests/test_architecture.py -q` 18 passed.

- **Effort**: medium.



### Step 4: Documentation



- `yate/docs/yaterc.en.md`/`.zh.md` `screen_saver` dict example;

  `README.md`/`README.zh.md` highlight+example+Inspired by attribution;

  `CHANGELOG.zh.md` Unreleased entry (with attribution).

- **Effort**: small.



### Step 5: Gate + backfill + commit



- `pyright yate/ tests/ tools/` zero diagnostics; `pytest tests/ -q` all green (incl. 18

  architecture cases); backfill this doc with real results; commit:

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
| 27 bitmaps is a large amount of drawing, concentrated schedule | Certain | recolor/template reuse (ghost×4, slime phase frames); group-by-group progress; get 10 done and usable first then fill the rest (registry naturally supports incremental addition) |
| `message_hook` high-frequency call overhead | Low | poke() only updates one monotonic timestamp, nanosecond-scale |
| Terminal panel PTY keeps outputting during screensaver | Low | output goes to existing buffer, visible after repaint on pop; screensaver does not touch PTY |
| Half-block glyph compatibility | Low | ▀/▄/█ are old CP437 glyphs, far wider coverage than Braille block; Sextants not used |
| Key leaks into editor on exit | Medium | Screen `on_key` pops first then `event.stop()`; pilot case asserts editor text unchanged |
| Character trademark/IP | Low | §2.4 mitigation + optional original subset |
| Screen generics/style strings under pyright strict | Low | render pure function outputs structured tuple, no Any; Screen generic uses default `Screen[None]` |



**Rollback path**: the feature is entirely composed of new modules + three assembly points

(actions/keymaps/app); rollback = revert branch commits.



## 七、Pre-delivery Self-check (passed)



- [x] User's 4 requirements mapped one by one to goals §一;

- [x] Steps complete (input/file/output/acceptance command/effort), Step1/2 parallelizable;

- [x] Architecture compliant: L0 pure logic (idle_tracker no UI, sprites no Textual),

      L2 self-contained Screen, L3 action registration, L4 hook wiring; no new Protocol/

      `TYPE_CHECKING`/`Any`; R10 (screensaver consumes key), R12 (no direct devtools connect)

      both not triggered;

- [x] Diagrams: layering flowchart, timing sequence, step-dependency flowchart;

- [x] Copyright compliant (§2.4): zero copying of upstream expression, attribution in

      docstring/README/CHANGELOG, roster grouped by rights holder with fully original subset;

- [x] Four properties: robust (narrow-terminal clamp, invalid rc value rejected, no key leak on exit),

      maintainable (data/render/state-machine/wiring layered), performant (10fps, poke nanosecond-scale,

      zero overhead when off by default), extensible (character = data module + one registry line; PNG

      directory deferred to enhancement).



## 八、Implementation Backfill (2026-09-27)



### Commit sequence (feat/fancy-sym, all unpushed)



| Commit | Content |
|---|---|
| `1ba5c53` | docs(plans): fancy-sym screensaver proposal + sub-plan set |
| `cb94b48` | feat(sprites): L0 sprite pack editor_sprites (27 characters, render + shuffle registry) |
| `c019f22` | feat(tools): `python -m tools.pack rosters` preview generator |
| `5937ce4` | feat(config): yaterc `screen_saver` dict option |
| `6766bed` | feat(screensaver): ScreensaverScreen + toggle_screensaver action/keymap + idle wiring |
| `43a5c88` | docs(screensaver): yaterc guide / README bilingual attribution / bilingual changelog |
| (this backfill) | docs(plans): main proposal backfill + sub-plan completion markers |



### Gate final state (measured)



- pyright (strict): `yate/ tests/ tools/` → **0 errors, 0 warnings,

  0 informations**;

- pytest: **1326 passed, 7 skipped** (baseline 1318 passed / 7 skipped +

  8 new cases on this branch: `test_idle_tracker.py` 3 + `test_screensaver.py` 5;

  `test_action_table.py` is runtime iterative registry, adds no parameterized cases);

- Architecture guard: `tests/test_architecture.py` → **20 passed** (baseline also 20,

  plan_A already registered `editor_sprites` into `UI_FREE_PACKAGES`);

- `python -m tools.pack rosters` → exit 0 (generates 633 KB `roster.svg`,

  untracked artifact at repo root by convention, not committed);

- Temp preview dir `.trae/documents/fancy_sym_preview` → does not exist.



### Deviations from plan (all measured-based)



1. **alt+shift+s dispatch path** (deviates from plan_D's keymap-table approach): the double-modifier

   alt combo `textual_key_to_raw` returns None (keyproto/legacy.py:118-124 only maps single-modifier

   alt combos), so both the raw-byte dispatch and the keymap-table binding paths are dead. Following

   the `alt+shift+p` precedent, in `Editor.handle_key` a global name-based special-case routes to

   `toggle_screensaver`; the vim/vsc keymap entries serve only as help display.

2. **toggle logic landing point** (deviates from plan_D's actions.py approach): the existing

   `tests/test_action_table.py` contract requires all action-table entries to be thin forwards (the

   stub's `__getattr__` only supports single-level hook recording); putting logic in actions.py would

   crash the stub (`'function' object has no attribute 'screen'`). Moved into

   `Editor.toggle_screensaver()` (aligning with the "Editor holds cross-collaborator operations"

   convention), actions.py keeps a one-line forward and registers it in `FORWARDED_HOOKS`.

3. **plan_C**: `screen_saver` was not added to `_KNOWN_OPTIONS` as written, instead takes the

   same dedicated extraction path as `language_servers` (`_extract_screen_saver` called directly at

   the end of `_extract_options`, config.py:572). Functionally equivalent: validation and error

   reporting all live in the dedicated extractor, `_KNOWN_OPTIONS` only serves scalar option collection.

4. **plan_D internal refinement** (found during implementation, fixed within design):

   - `_check_idle` adds a "skip if screensaver already active" guard: otherwise the idle poll due is

     always true, ringing push/pop every second, and a manually opened screensaver gets killed by the

     idle timer; uses `self.screen` rather than `self.app.screen` (under pyright strict `Screen.app`

     returns `App[Unknown]`, triggering reportUnknownMemberType);

   - `ScreensaverScreen` exit uses `self.dismiss()` to pop itself (textual

     screen.py:2048, types intact, no App handle needed);

   - `IdleTracker` supports an injectable clock (tests avoid real sleeps).



### Roster final state



27 characters consistent with §4.4 (FC classics + The Amazing Digital Circus five + originals, all

≥2 frames); jax figure raised one tier per feedback; old characters lacking frames (cherry/heart etc.)

replaced per v6.1 review. Final preview: `python -m tools.pack rosters` → `roster.svg`.



### Second iteration (2026-09-28, feedback fixes, commit `5353c9b`)



User acceptance gave three feedback points, all landed and rewrote the single-sprite model in

§4.2/§4.5 into a parade troop:



1. **scrollbar flash**: Textual `Screen` defaults to `overflow-y: auto`, so on first frame before

   layout settles a transient oversize scrollbar appears; screensaver Screen and canvas changed to

   `overflow: hidden` + `width/height: 1fr` to eradicate it.

2. **single sprite monotonous → parade troop**: `Walker` dataclass list —

   the newest walker, upon reaching 25%–50% (random) of its full journey, spawns one successor; the

   successor name must differ from all running walkers (shuffle bag excludes running names), and its

   row band must not intersect any running walker's; no spawn when the row is full; if the whole field

   is empty, spawn one immediately. `switch` semantics changed to "minimum interval seconds between two

   spawns" (default 0); raising it slows the pace.

3. **fixed step width → follow terminal**: originally `switch` seconds timed out before the walk

   finished (≈fixed 100-column truncation); changed so a walker only exits from the right edge by

   "current terminal width + sprite width", so resizing the window auto-follows step width.



Supporting: `shuffle_order` fixed an existing infinite loop (single-name whitelist + avoid name

collision); tests +5 (name/row-band distinctness, 25–50% boundary, switch lower bound, single name

≤1 walker, no spawn on full row), `test_screensaver.py` switched to public surface (`Walker` /

`walkers` / `advance_tick`) to satisfy pyright reportPrivateUsage. Gate: pyright 0 diagnostics,

1331 passed / 7 skipped, architecture guard 20 passed.



### Third iteration (2026-09-28, spawn window configurable, commit `30e4d4a`)



1. **default window retuned**: successor spawn point changed from 25%–50% to **1/8–1/3**

   of the full journey (random), `ScreensaverScreen._spawn` and tests updated in sync.

2. **`dist_lower_bound` / `dist_upper_bound` new keys**: explicitly fix the spawn window, accepting

   a float within `(0, 1)` or a `"p/q"` fraction string (can be mixed). If both keys are set they

   fully supersede `switch`; setting only one, `lower >= upper`, or out-of-range rejects the pair into

   `config.errors` (`ScreenSaverConfig.dist_bounds` property aggregates the check; unset or rejected is

   `None`, screensaver falls back to built-in window + switch lower bound). Parser

   `_parse_journey_fraction` rejects bool (int subclass), division by zero, and non-numeric strings.

3. Docs: bilingual yaterc (example + key table + parade-troop paragraph, also fixed leftover

   25%–50% old wording).



Gate: pyright whole-repo 0 diagnostics; 1343 passed / 7 skipped (6 new cases:

fraction/float/mixed parsing, missing one key, reversed order, 5 illegal values, bounds-override-

switch=10 behavior verification).



### Fourth iteration (2026-09-28, same-band distance rule, commit `af6dbf4`; master merge `fbb8bf5`)



User instruction: on the same row band, if the gap between two sprites exceeds `dist_upper_bound`,

spawning is allowed, but **overlap is absolutely forbidden** (including trivial cases). Landed as

four points:



1. **Row-band reuse rule** (new `_row_is_available` method): a row band is either free of walkers

   (original idle rule), or all walkers intersecting it have already walked far away — the gap between

   a walker's tail (`elapsed − sprite_w`) and the spawn column (right edge 0) must be **strictly

   greater than** `dist_upper_bound × journey`; when `dist_bounds` is not configured, the built-in

   upper bound 1/3 is used.

2. **Trigger timing unchanged** (one-time handoff): mathematically provable that the triggering

   walker's own row band is never available (`gap = spawn_at − w_trigger ≤ upper×(W+w_trigger) −

   w_trigger < upper×(W+w_new) = floor`), so same-band reuse only happens on row bands of earlier-born,

   already-distant walkers — no per-tick retry introduced, shuffle-bag semantics unaffected.

3. **Structural overlap exclusion**: `gap > floor > 0` guarantees no contact at birth; all sprites

   move at the same speed (one column per tick), so the birth gap is preserved for life → if no overlap

   at birth then never overlap, no runtime collision detection needed.

4. **`_paint` same-band composition**: the original "one sprite per row" (`setdefault`) swallowed the

   second sprite on the same text row; rewritten as x-sorted + cursor-pad-spaces multi-sprite

   composition, dual-edge clipping unchanged.



Tests: parade case rewritten to the invariant "same-band pair gap > `dist_upper_bound`×journey"

(asserted across 600 ticks), added 80×3 single-row-band + `switch=8` deterministic same-band-spawn

case; fixed two pyright type issues (attribute narrowing inheritance caused `Never`, changed to

capture a snapshot first then assert).



Gate: pyright whole-repo 0 diagnostics; **1344 passed / 7 skipped** (baseline 1343 +

1 new). master (e048938, only touches `tests/test_app_textual.py`) merged clean, full gate re-run

after merge passed.



Doc backfill: yaterc bilingual parade-troop paragraph changed to same-band-distance-rule wording;

changelog four-piece each adds one entry (`af6dbf4`).



### PR #33 AI Review Handling (2026-09-28, after commit `1bd6975`)



Gitee PR #33 "PR Watcher" review conclusion: no blockers, 1 improvement suggestion (to add before

merge), 2 minor notes. Registered and handled one by one:



| Source finding | Level | Handling | Basis |
|---|---|---|---|
| `shuffle_order` rejection sampling has no iteration cap — the pigeonhole guard only guarantees a solution **exists**; a barely-satisfiable multiset (e.g. `[a,a,a,b,b,c,c]` + `avoid="b"`) may have a very low hit rate, theoretically stalling on repeated retries | 🟡 Medium | **Fixed**: `while True` → `for _ in range(1000)`, gracefully degrades to returning the original order on overflow; docstring updated; added 2 tests (stub rng forcing 1000 failures to verify cap path, barely-satisfiable multiset + avoid deterministically terminates) | bot suggested adding before merge; complements local P1 pigeonhole guard — guard handles "no solution", cap handles "solution exists but hard to hit" |
| `_paint` rebuilds the whole canvas every tick, O(walkers × terminal height) | 🟢 Minor | **Registered, no change**: ~10Hz, 2–4 walker scale is perfectly acceptable, bot also explicitly said "no change needed"; consider incremental drawing only with heavy concurrent sprites | long-term review note #2 already recorded the same judgment |
| `alt+shift+s` exists both in keymap binding (vsc/vim) and editor global intercept | 🟢 Minor | **Registered, no change**: global intercept runs first, no double trigger (after P6 fix the order is correct); if future extension binds the same key, declare priority in extension docs | consistent with P6-fixed behavior |



Gate: pyright whole-repo 0 diagnostics; pytest 1347 passed / 7 skipped (+2 cap tests).



### Local Branch Review P1-P7 Handling (2026-09-28, commit `00763fb`..`6380ae6`)



Local full-branch review (robustness 92/100) found 1 serious potential + 6 suggestions/registrations,

handled one by one:



| # | Finding | Handling | Commit |
|---|---|---|---|
| P1 | `shuffle_order` multiset pigeonhole infinite loop: when the most frequent name > all others +1, `while True` has no valid permutation, permanently freezes on the 10Hz tick | **Fixed**: pigeonhole guard (most frequent > `(n+1)//2` → no solution, return as-is) + screensaver dedup rc whitelist via `dict.fromkeys` + unsolvable-multiset test; later `673da84` added the 1000-cap per PR #33 | `00763fb` |
| P2 | `IdleTracker.due(now, threshold)` dual clock-source redundancy, poke/due window may silently misalign | **Fixed**: `due(threshold)` single clock (poke-injected clock is authoritative), `app.py` drops `import time` accordingly | `eccf33f` |
| P3 | `on_mouse_move` only `stop()` not `prevent_default()`, asymmetric with `on_key` | **Fixed**: added `prevent_default()` | `eccf33f` |
| P4 | `_row_is_available` variable `behind` actually means "distance the walker tail leads the spawn column", counter-intuitive naming | **Fixed**: renamed to `tail_gap` | `eccf33f` |
| P5 | `_spawn` pops name before checking row band; when band unavailable and early-return, that name was already burned from the shuffle bag | **Fixed**: on rejected spawn, name returned to bag front | `eccf33f` |
| P6 | `alt+shift+s` intercept was before the command-line early-return, so typing `:` command mis-triggered screensaver | **Fixed**: moved intercept block after the command-line early-return (existing `alt+shift+p` same-pattern behavior untouched, out of scope) | `1862386` |
| P7 | L4 `YateApp.__init__` directly `config.errors.append`s unknown whitelist names (roster is inside sprite package, config deliberately unaware of sprite — a compromise) | **Fixed** (structural): extracted `_report_unknown_screen_saver_characters()`, compromise rationale into docstring; behavior unchanged | `1862386` |



Three long-term suggestions registered in sync:



1. **Open sprite registration to extensions** → plan already on disk

   (`.trae/documents/screensaver-extension-api-plan.md`, commit `1bd6975`),

   implemented (landed this round 2026-10-01, see `reviews-plans-full-sweep-plan.md` W2;

   commit `2ac19ed`);

2. **`_paint` incremental repaint** → registered, no change (~10Hz, 2-4 walker scale acceptable,

   PR #33 bot same judgment);

3. **Roster data externalized (TOML/JSON)** → registered, keep status quo (one file per character +

   import-time validation is better for maintainability).



Fix plan doc: `.trae/documents/screensaver_review_fixes_plan.md` (`6380ae6`).

Gate: pyright whole-repo 0 diagnostics; pytest 1345 passed / 7 skipped (after P1-P7,

+1 unsolvable-multiset test), then 1347 passed / 7 skipped (after cap).
