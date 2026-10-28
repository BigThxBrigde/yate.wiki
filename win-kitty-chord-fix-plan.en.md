# win-kitty-chord-fix: Windows Chord-Driven Dual-Protocol Conflict Fix (issue IKPTMH)

> Source: no matching record in `.trae/reviews`; issue body

> <https://gitee.com/jermaine/yate/issues/IKPTMH> (2026-10-23).

> Related plan: [`win-keybinding-protocol-plan.md`](./win-keybinding-protocol-plan.md) (D1 / D3 / P3.2).

> Execution method: user authorized unattended execution (step-by-step approval waived), still following `task-orchestration.md`

> §2 closed-loop progression and stepwise commits.

## I. Goals and Non-Goals

**Goals**

1. Fix the regression where chords such as `alt+shift+p` / `alt+shift+s` under WezTerm (`enable_kitty_keyboard = true`) fail to work and replay stray characters like `[112;4u` after about 100ms.

2. Enable `Win32FrameStream` to recognize and normalize kitty CSI-u (`u` terminator) frames, sharing the same `chord_to_key_name` naming pipeline with win32 `_` frames (completing the framer contract of plan D1 / P3.2).

3. Clarify the decision that "only one keyboard protocol is enabled per session" and record it in protocol plan D3.

**Non-Goals**

- Do not implement the `CSI ? u` query-style negotiation state machine (plan P5, separate initiative).

- Do not change the value semantics of `key_protocol` (still `auto` / `legacy`).

- Do not change the Textual private API gateway (`textual_internals.py`).

- Do not add the `:keys` panel / `[keyboard]` diag (plan P7, not landed).

## II. Facts and Root Cause (Evidence)

| # | Fact | Location |
|---|---|---|
| F1 | The chord driver pushes both kitty (`\x1b[>1u`) and win32-input-mode (`\x1b[?9001h`) in the startup sequence | `yate/keyproto/driver_windows.py:272-279` |
| F2 | The native Textual Windows driver only pushes kitty, not `?9001h` | `.venv/Lib/site-packages/textual/drivers/windows_driver.py:95-101` |
| F3 | The framer only recognizes `_` terminated frames; the entire kitty `u`-terminated sequence enters `XTermParser` as residue | `yate/keyproto/frames.py:37`, `:44` |
| F4 | Textual 8.2.8's `_re_extended_key` can parse the complete `CSI 112;4u` (verified to yield `Key alt+shift+p`), but the ESC timeout replay path replays the unpacked sequence character by character | `textual/_xterm_parser.py:41-43`, `:176-198`, `:233-244`; verified below |
| F5 | The kitty pop of the stop sequence (`\x1b[<u`) is written by the parent class's `stop_application_mode`; this driver calls it via `super()`, so it is **not missing** (the issue's secondary defect description does not match the code) | `yate/keyproto/driver_windows.py:288-293` + `windows_driver.py:122-134` |
| F6 | Protocol plan D3 explicitly forbids "enabling both at once" (duplicate events / uncertain priority) | `win-keybinding-protocol-plan.md:219` |

Empirical evidence (Textual 8.2.8, `.venv`):

```text

>>> XTermParser().feed("\x1b[112;4u")

Key alt+shift+p None

```

Conclusion: the `?9001h` + `>1u` dual push violates D3; once a kitty-aware terminal (WezTerm) responds to the kitty push, encoding priority shifts toward kitty, and the `CSI … u` sequence enters the framer/legacy parsing path that lacks kitty frame handling; when unpacked (ESC arrives first, the rest later), the ESC timeout mechanism replays it character by character — this is the issue symptom.

## III. Alternative Solutions and Rejection Rationale

| Plan | Content | Conclusion |
|---|---|---|
| A (adopted) | Enable only one protocol at startup: under Windows only push `?9001h`, no longer push `>1u`; meanwhile complete the framer's normalization of kitty `u` frames (can still decode in residual kitty mode) | Adopted: directly eliminates the dual-protocol priority conflict (D3), and defends against "kitty residue left from a previous session crash" |
| B | Before startup send a `CSI ? u` query; only push kitty if answered, otherwise push win32 | Rejected: requires a runtime negotiation state machine + input thread preceding protocol push, within plan P5 scope; this unattended round should not introduce timing-sensitive startup logic, and there is no real WezTerm to verify against |
| C | Only delete `>1u`, without adding kitty frame decoding | Rejected: under residual kitty state (crash residue / other forwarding layers), `CSI … u` would still be handed to the legacy parser, leaving the defect class unclosed |
| D | Self-decode all kitty sequences (including navigation / F keys / text keys) | Rejected: duplicates Textual's parser implementation and risks semantic drift; only need to cover yate-nameable ctrl/alt chords, pass the rest unchanged to the parser |

## IV. Design

### 4.1 Startup Protocol (`driver_windows.py`)

- Delete `self.write("\x1b[>1u")`; keep only `\x1b[?9001h`.

- Module docstring and `start_application_mode` docstring record "only one protocol enabled", and note that the kitty pop is written by the parent class teardown (F5).

- Stop sequence unchanged (`\x1b[?9001l` + `super()`).

### 4.2 Framer (`frames.py`)

- Add kitty frame recognition: `_KITTY_FRAME_RE = \x1b\[([0-9:;]+)u`.

- Only translate frames that carry **ctrl or alt** and whose key code falls within yate's naming set (letters / digits / space / `/ \` [ \ ]`); super/hyper/meta or unnamed key codes → leave as-is in residue for Textual.

- Translated results reuse `Win32InputFrame` (VK + `dwControlKeyState` bits + character), so naming still goes through the single `frame_to_key_name` → `chord_to_key_name` pipeline (D1 convergence).

- kitty modifier bits (`1+shift|alt|ctrl`) → win32 bits (`SHIFT_BIT` / `ALT_BITS` / `CTRL_BITS`).

- `event=3` (release) → `flags=0`, dropped along with `is_key_down` to avoid double-triggering.

- The retained prefix `_HOLD_RE` is extended to `\x1b\[[0-9;:]*\Z`, so half-arrived kitty frames spanning read boundaries are also retained until the next feed.

### 4.3 Data Flow

```mermaid

flowchart LR

    A["Console KEY_EVENT text"] --> B["Win32FrameStream.feed"]

    B -->|"CSI … _ frame"| C["Win32InputFrame"]

    B -->|"CSI … u frame (ctrl/alt)"| C

    B -->|"other / half"| D["XTermParser"]

    C --> E["frame_to_key_name → chord_to_key_name"]

    E --> F["events.Key(name, character)"]

    D --> G["events.Key (Textual parsing)"]

```

## V. Step-by-Step Implementation

### Step 1: Framer Extension

- Input: `yate/keyproto/frames.py`

- Changes: kitty regex/decoding/translation, add `:` to `_HOLD_RE`, a module docstring explanation.

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_keyproto.py -q`

### Step 2: Driver Protocol Convergence

- Input: `yate/keyproto/driver_windows.py`

- Changes: delete `\x1b[>1u` write; docstring records the single-protocol decision and the pop ownership in teardown.

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_keyproto.py -q`

### Step 3: Tests

- Input: `tests/test_keyproto.py`

- New cases:

  - `test_frame_stream_translates_kitty_chords_to_canonical_names`:

    `\x1b[112;4u` → `alt+shift+p`; `\x1b[49;5u` → `ctrl+1`; `\x1b[101;6u` → `ctrl+shift+e`;

    `\x1b[47;3u` → `alt+/`; `\x1b[32;5u` → `ctrl+space`.

  - `test_frame_stream_leaves_untranslatable_kitty_sequences_to_the_parser`:

    no-modifier `\x1b[97u`, shift-only `\x1b[112;2u`, unnamed key code `\x1b[57358;5u`, super bit

    `\x1b[97;9u` all left in residue unchanged.

  - `test_frame_stream_drops_kitty_release_events`: `\x1b[112;4:3u` → frame but name/char both empty.

  - `test_frame_stream_holds_partial_kitty_sequence`: `\x1b[112` + `;4u` decoded across feeds.

  - `test_windows_driver_enables_one_keyboard_protocol`: source-text assertion contains `?9001h`,

    not `>1u` (same-shaped guard as `test_support_mouse_gate_lives_in_app_on_event`).

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_keyproto.py -q`

### Step 4: Protocol Plan Backfill

- Input: `.trae/documents/win-keybinding-protocol-plan.md`

- Changes: D3 adds 2026-10-23 calibration (issue IKPTMH: Windows chord driver enables only win32-input-mode, kitty not pushed; framer `u` terminator landed).

- Acceptance: pure documentation, test waived per `misc-rules.md` §3.

### Step 5: Gate and Commit (by the main agent personally)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/ pack/

.venv\Scripts\python.exe -m pytest tests/ -q -n auto

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov-branch -n auto

.venv\Scripts\python.exe -m tools.smoke_test run --jobs 4

```

Follow the commit discipline of `task-orchestration.md` §2, committing stepwise; do not push.

## VI. Risks and Rollback

| Risk | Impact | Mitigation / Rollback |
|---|---|---|
| Removing the kitty push causes Windows terminals that "only support kitty, not win32-input-mode" to fall back to legacy | Such terminals lose CK-level capabilities like ctrl+digit | Different from stock's prior behavior but safe (legacy path retained); `key_protocol` escape hatch unchanged; can be restored via later P5 negotiation |
| kitty frame translation inconsistent with Textual parsing semantics | Occasional key name drift | Only translate ctrl/alt + nameable keys; pass the rest back to the parser unchanged; covered by test cases |
| Retaining half-frames causes latency | At most one read cycle | Retention limited to the `ESC[` prefix; `_PENDING_MAX` cap unchanged |
| Rollback path | — | Single revert (two source files + tests + docs), no data/config migration |

## VII. Execution Results Backfill (2026-10-23)

**Deviations and Corrections**

1. F5 overturns the issue's "secondary defect": `stop_application_mode` already writes `\x1b[<u` via `super()`, **not missing**. This round does not change that path; only annotates ownership in comments to avoid diverging from upstream teardown order (no code change).

2. Did not adopt branch 1 of the issue's fix direction, "send `CSI ? u` query first": belongs to the plan P5 negotiation state machine; this round lands per the issue's permitted second branch (Windows does not push kitty by default); P5 still needs a separate initiative.

3. Plan A additionally included the issue's fix direction 2 (`u` terminator decoding) as a defense against residual kitty state, but **only translates nameable keys carrying ctrl/alt**; navigation / F keys / multi-codepoint text, etc. are all passed back to the Textual parser unchanged, avoiding divergence from upstream kitty decoding semantics.

**Empirical gates (worktree `.venv`, Python 3.13.2 / Textual 8.2.8)**

| Gate | Command | Result |
|---|---|---|
| Unit | `pytest tests/test_keyproto.py -q` | 20 passed |
| pyright | `pyright yate/ tests/ tools/ pack/` | 0 errors, 0 warnings |
| Full | `pytest tests/ -q -n auto` | all green (incl. 11 existing skips) |
| Architecture | `pytest tests/test_architecture.py -q` | 36 passed |
| Coverage | `pytest tests/ --cov=yate --cov-branch` | 92.03% (threshold 75%) |
| Smoke | `python -m tools.smoke_test run --jobs 4` | 112/112 scenarios, 1354/1354 checks |

**Added tests** (`tests/test_keyproto.py`): kitty chord translation, untranslatable sequence pass-through, release dropping, cross-feed half-frame sequences, driver single-protocol source guard — 5 in total.

## VIII. PR Pre-Review Fix Backfill (2026-10-24)

pr-review (base=master) found 1 MAJOR + 2 MINOR; all closed this round: MAJOR and int-cap hardening required code changes; MINOR 3 was verified to be a false positive (see below), only a regression test was added to lock the behavior.

**MAJOR: kitty chord frames must not fabricate printable characters**

- Root cause runs deeper than the initial review: `str.isprintable()` is **always True** for an empty string (vacuously true), so even with the UCS field set to 0 and `char_text` returning `""`, `Key(..., character="")` is still `is_printable=True` — the fix must also normalize "no character" to `None`.

- Fix point 1: the default `char` in `_kitty_to_win32_frame` changes from `code` to `0`, consistent with real win32 chord frames (e.g. `\x1b[49;2;0;1;40;1_`, UCS=0); only an explicit text field produces a character.

- Fix point 2: the two `deliver` calls in the driver change to `character=... or None`, making synthesized events consistent with Textual's own parsing result for `\x1b[112;4u` (`character=None`), preventing the `is_printable` insertion branch in `diff_pane.py` and terminal forwarding from leaking characters.

- Evidence: `Key("alt+shift+p", character="").is_printable is True`, `Key(..., character=None).is_printable is False`; Textual parsing `\x1b[112;4u` → `character=None`.

**MINOR: drop overlong parameter strings before int()**

- The review-suggested `return None` is **insufficient**: `_parse_extended_key` at `textual/_xterm_parser.py:366-374` would still `int()` the same string and throw `ValueError` too; so instead, in `Win32FrameStream.feed` (`_` frames) and `_split_kitty_frames` (`u` frames), matches with `len(参数) > _PENDING_MAX` are **dropped entirely** (keeping surrounding text), so `int()` never sees the overlong string.

- Verified: Python 3.13 throws `ValueError: Exceeds the limit (4300 digits)` for a 5000-digit string; the driver's outer `except` would terminate the input thread.

**MINOR 3: kitty function keys not translated — closed as false positive**

- The `57352` cited by the review is **not a protocol-defined key code** (kitty function-key table is 57358–57454 and 57376–57398, etc.; 57344–57357 are unassigned); Textual falls back to the PUA character name `ctrl+\ue008` for unassigned codes, which is expected, and `character=None` / not printable.

- Verified: real in-protocol function keys, after "passing back unchanged", are correctly named by Textual: `57376;5` → `ctrl+f13`, `57388;3` → `alt+f25`, `57417;5` → `ctrl+left`, `57400;5` → `ctrl+1`, `1;5D` → `ctrl+left`, `3;3~` → `alt+delete` (all `character=None`, `is_printable=False`).

- Conclusion: building a function-key mapping table on the yate side would be the duplicate implementation already rejected in plan D; instead add `test_frame_stream_leaves_functional_kitty_keys_to_textual` to lock the contract of "pass-through unchanged means no rewriting + correct downstream naming".

**Test changes**: `test_frame_stream_translates_kitty_chords_to_canonical_names` asserts `frames[0].char == 0` / `frame_to_char == ""`; added `test_frame_stream_drops_pathological_overlong_frames` (both `_` and `u`), `test_synthesized_chords_never_look_printable` (incl. two driver normalization source guards), and `test_frame_stream_leaves_functional_kitty_keys_to_textual` (function-key pass-through contract).

**Re-test gates (worktree `.venv`)**

| Gate | Command | Result |
|---|---|---|
| pyright | `pyright yate/ tests/ tools/` | 0 errors, 0 warnings |
| Unit + Architecture | `pytest tests/test_keyproto.py tests/test_architecture.py -q -n 0` | 59 passed |
| Full | `pytest tests/ -q -n auto` | all green, exit 0 |
