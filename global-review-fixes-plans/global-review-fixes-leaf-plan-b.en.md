# plan-b: LSP / key-chord / key-notation / syntax-backend / terminal-backend fixes

- Wave: wave-1 (parallel with plan-a)

- Coverage: W-05 / W-07 / W-11 / W-13 / S-12 / S-13 / S-19

- Exclusive file list:

  - `yate/editor_lsp/parsing.py`

  - `yate/editor_lsp/protocol.py`

  - `yate/keyproto/frames.py`

  - `yate/keymaps/keys.py`

  - `yate/editor_syntax/ts_backend/languages.py`

  - `yate/editor_term/pty_proc.py`

  - `tests/test_lsp_parsing.py`

  - `tests/test_lsp.py`

  - `tests/test_keyproto.py`

  - `tests/test_key_notation.py`

  - `tests/test_ts_backend.py`

  - `tests/test_pty_proc.py`

- Only modify the files above; do not touch any other files.

## I. Input facts (verified against source)

- W-11: [parsing.py](../../yate/editor_lsp/parsing.py) `_range_to_buffer_cols`

  Lines 115-123 only guard the column extraction; the returned `r0/r1` are not clamped;
  `_from_utf16` also does not clamp ASCII columns.

- S-19: [protocol.py](../../yate/editor_lsp/protocol.py) `uri_to_path` lines 161-173

  uses `urlparse` first, so `C:\foo\bar` is parsed with scheme=`c`.

- W-05: [frames.py](../../yate/keyproto/frames.py) `char_text` lines 94-97 directly do

  `chr(self.char)`.

- W-07: [keys.py](../../yate/keymaps/keys.py) `parse_key` lines 93-107

  after `modifiers = set(tokens[:-1])` only recognizes shift/alt/ctrl; unknown modifier
  words are silently ignored.

- S-12: [languages.py](../../yate/editor_syntax/ts_backend/languages.py)

  `load_language` lines 240-277 accepts any name; `drop_language` lines 280-295 returns
  directly for `BUILTIN_PACKS` names.

- W-13: [pty_proc.py](../../yate/editor_term/pty_proc.py) read loop lines 600-620

  `read_bytes` is only initialized once; a failed read reuses the previous count.

- S-13: same file lines 511-518, when the second `CreatePipe` fails, the first pipe is
  not closed.

## II. Step-by-step modifications

### Step B1: W-11 clamp rows and columns returned by LSP

**File**: `yate/editor_lsp/parsing.py`

Change `_range_to_buffer_cols` to:

```python

    r0, c0, r1, c1 = rng

    lines = doc.buffer.lines

    last = len(lines) - 1

    r0 = max(0, min(r0, last))

    r1 = max(0, min(r1, last))

    line0 = lines[r0]

    line1 = lines[r1]

    col0 = min(max(0, _from_utf16(line0, c0)), len(line0))

    col1 = min(max(0, _from_utf16(line1, c1)), len(line1))

    return (r0, col0, r1, col1)

```

(`lines` is guaranteed by `TextBuffer` to have at least one line.)

### Step B2: S-19 tolerate bare Windows drive-letter paths

**File**: `yate/editor_lsp/protocol.py`

Add a drive-letter prefix check at the beginning of `uri_to_path`:

```python

    if len(uri) >= 2 and uri[0].isascii() and uri[0].isalpha() and uri[1] == ":":

        return Path(uri)

```

Place it before `urlparse`; `file://` URIs have a scheme longer than 1 char, so they are
unaffected.

### Step B3: W-05 `char_text` validate code point

**File**: `yate/keyproto/frames.py`

```python

    @property

    def char_text(self) -> str:

        """Return the frame's UCS character as text (``""`` when absent)."""

        if not 0 < self.char <= 0x10FFFF:

            return ""

        return chr(self.char)

```

### Step B4: W-07 reject unknown modifier words

**File**: `yate/keymaps/keys.py`

In `parse_key`, after `modifiers = set(tokens[:-1])` add:

```python

    unknown = modifiers - {"shift", "alt", "ctrl"}

    if unknown:

        raise ValueError(f"unknown modifier(s) in spec: {spec!r}")

```

Then parse the key name; keep the existing explicit `raise` for shift/ctrl combinations
that are not supported.

### Step B5: S-12 reject overriding built-in tree-sitter languages

**File**: `yate/editor_syntax/ts_backend/languages.py`

In `load_language`, after `key = name.lower()` add:

```python

    if key in BUILTIN_PACKS:

        raise ValueError(

            f"cannot replace the built-in tree-sitter language {name!r}"

        )

```

Also update one docstring line: built-in languages are owned by `BUILTIN_PACKS` and must
not be overridden by extensions.

### Step B6: W-13 / S-13 ConPTY fixes

**File**: `yate/editor_term/pty_proc.py`

1. Lines 515-518, when the second `CreatePipe` fails, close the first pipe:

```python

        if not k["CreatePipe"](ctypes.byref(out_read), ctypes.byref(out_write), None, 0):

            k["CloseHandle"](in_read)

            k["CloseHandle"](in_write)

            raise PtyProcessError("CreatePipe (output) failed")

```

1. Read loop lines 616-620 changed to:

```python

                count = read_bytes.value

                if ok and count:

                    self._owner.emit_output(buffer.raw[:count])

                if not ok or count == 0:

                    break

```

## III. New tests

### `tests/test_lsp_parsing.py`

1. `test_range_to_buffer_cols_clamps_negative_and_past_end_rows`

   - Setup: `Document(TextBuffer("aaa\nbbb\nccc\nddd"))` (4 lines).

   - Assert: `_range_to_buffer_cols((-1, 0, 9, 0), doc) == (0, 0, 3, 0)`.

2. `test_range_to_buffer_cols_clamps_columns_to_the_line_length`

   - Assert: columns of `_range_to_buffer_cols((0, 99, 1, 99), doc)` equal the two
     line lengths.

### `tests/test_lsp.py`

1. `test_uri_to_path_keeps_a_bare_windows_drive_path`

   - Assert: `protocol.uri_to_path("C:\\foo\\bar") == Path("C:\\foo\\bar")`

     (compare by `Path` string across platforms).

   - Append: `protocol.uri_to_path("D:/work/x.py") == Path("D:/work/x.py")`.

### `tests/test_keyproto.py`

1. `test_win32_frame_char_text_rejects_out_of_range_codepoints`

   - Assert: `Win32InputFrame(1, 0, 0x110000, 0, 0, 0).char_text == ""`;

     `char=-1` is also `""`; `char=0x41` is `"A"`.

### `tests/test_key_notation.py`

1. `test_parse_key_rejects_unknown_modifiers`

   - Parametrized: `"<meta-s>"` / `"<cmd-s>"` / `"<ctr-s>"`.

   - Assert: `pytest.raises(ValueError, match="unknown modifier")`.

### `tests/test_ts_backend.py`

1. `test_load_language_refuses_a_builtin_pack_name`

   - Setup: when `ts = tree_sitter()` is available, build a minimal `Language`; if not
     available, `pytest.skip`.

   - Assert: `load_language("python", lang, "(identifier) @variable")` raises
     `ValueError`, and the original object in `_LANGS["python"]` is not replaced.

   - Append: subsequently `drop_language("python")` is still a no-op (does not delete the
     built-in entry).

### `tests/test_pty_proc.py` (all with `@pytest.mark.skipif(os.name != "nt", ...)`)

1. `test_conpty_read_loop_does_not_repeat_a_stale_count`

   - Setup: a real `PtyProcess`'s `_ConPty` with `_out_read = 0x1000`, `_proc_info=None`;
     replace `_owner.emit_output` with a recorder; `_kernel32["ReadFile"]` writes back 3
     bytes and returns 1 on the first call, returns 0 and does not write `written` on the
     second.

   - Assert: after `impl.read_loop()` the recorder received `b"abc"` exactly once.

2. `test_conpty_second_create_pipe_failure_closes_the_first_pair`

   - Setup: replace `_kernel32` with a fake: `CreatePipe` succeeds the first time (writes
     two handle values), returns 0 the second time; `CloseHandle` records its arguments.

   - Assert: `_spawn_locked()` raises `PtyProcessError`, and the recorder contains the two
     handles `in_read` / `in_write` of the first pipe.

## IV. Acceptance commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_lsp_parsing.py tests/test_lsp.py tests/test_keyproto.py tests/test_key_notation.py tests/test_ts_backend.py tests/test_pty_proc.py -q

.venv\Scripts\python.exe -m pyright yate/editor_lsp yate/keyproto yate/keymaps/keys.py yate/editor_syntax/ts_backend yate/editor_term tests/test_lsp_parsing.py tests/test_lsp.py tests/test_keyproto.py tests/test_key_notation.py tests/test_ts_backend.py tests/test_pty_proc.py

```

Pass criterion: both commands exit with code 0.

## V. Risks and rollback

- `_from_utf16` returns 0 for negative columns; clamping only corrects row numbers and
  over-long columns; it does not change the behavior for valid inputs.

- `load_language` rejecting built-in names will cause extensions attempting to override to
  fail at `setup` stage; the loader's A13 snapshot-rollback path already covers this, which
  is expected behavior.

- The two ConPTY tests run only on real Windows machines; POSIX CI skips them
  automatically.

- Rollback: this sub-plan is committed separately; there is no persisted state.
