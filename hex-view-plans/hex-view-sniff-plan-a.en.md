# Hex View - Plan A: Semantic Change to is_text_file

## Goal

Modify the semantics of `Workspace.is_text_file()`: unknown-extension files also sniff the first 2048 bytes (UTF-8 decodable + no NUL bytes), instead of using the extension whitelist as the first gate — text files can always be opened.

## Non-Goals

- Do not modify the `TEXT_SUFFIXES` whitelist itself (keep as is);

- Do not modify caller behavior (this wave only changes the sniffing logic and the corresponding tests).

## Input

- `yate/services/workspace.py:388-411` (current implementation of `is_text_file`);

- `tests/test_workspace_filter.py:486-490` (`test_is_text_file_rejects_unknown_suffixes`).

## Exclusive File List

- `yate/services/workspace.py` (modify `is_text_file`);

- `tests/test_workspace_filter.py` (rewrite tests).

## Specific Changes

### 1. Modify `yate/services/workspace.py:388-411`

**Current logic**:

```python

@staticmethod

def is_text_file(path: Path) -> bool:

    """Best-effort check that *path* is editable text."""

    name = path.name.lower()

    if name in ("dockerfile", "makefile", "readme", "license"):

        return True

    if path.suffix.lower() in TEXT_SUFFIXES:

        return True

    if path.suffix == "":

        # Extension-less files: sniff the first bytes.

        try:

            with path.open("rb") as fh:

                chunk = fh.read(2048)

            try:

                chunk.decode("utf-8")

            except UnicodeDecodeError as exc:

                chunk[: exc.start].decode("utf-8")

            return b"\x00" not in chunk

        except (OSError, UnicodeDecodeError):

            return False

    return False

```

**New logic**:

```python

@staticmethod

def is_text_file(path: Path) -> bool:

    """Best-effort check that *path* is editable text.



    Known suffixes (TEXT_SUFFIXES) and conventional names (dockerfile, ...)

    are trusted without sniffing.  Every other file (unknown suffix or

    extension-less) reads the first 2048 bytes: UTF-8 decodable + no NUL

    byte => text.  This prevents unknown-suffix text files from being

    misclassified as binary.

    """

    name = path.name.lower()

    if name in ("dockerfile", "makefile", "readme", "license"):

        return True

    if path.suffix.lower() in TEXT_SUFFIXES:

        return True

    # Unknown suffix or extension-less: sniff the first bytes.

    try:

        with path.open("rb") as fh:

            chunk = fh.read(2048)

        try:

            chunk.decode("utf-8")

        except UnicodeDecodeError as exc:

            # The 2048-byte cut can land inside a multi-byte UTF-8

            # sequence; retry without the truncated tail before

            # calling a legitimate (e.g. Chinese) text file binary.

            chunk[: exc.start].decode("utf-8")

        return b"\x00" not in chunk

    except (OSError, UnicodeDecodeError):

        return False

```

**Change point**: Remove the `if path.suffix == "":` condition so the sniffing logic covers all non-whitelist files.

### 2. Rewrite `tests/test_workspace_filter.py:486-490`

**Current test**:

```python

def test_is_text_file_rejects_unknown_suffixes(tmp_path: Path) -> None:

    """A suffix outside the text list is not editable."""

    unknown = tmp_path / "thing.weird"

    unknown.write_text("x\n", encoding="utf-8")

    assert not Workspace.is_text_file(unknown)

```

**New test**:

```python

def test_is_text_file_sniffs_unknown_suffixes(tmp_path: Path) -> None:

    """An unknown suffix falls back to content sniffing."""

    # Text content => accepted

    unknown_text = tmp_path / "thing.weird"

    unknown_text.write_text("hello\n", encoding="utf-8")

    assert Workspace.is_text_file(unknown_text)



    # Binary content => rejected

    unknown_bin = tmp_path / "thing.weird2"

    unknown_bin.write_bytes(b"\xff\xfe\x00binary")

    assert not Workspace.is_text_file(unknown_bin)

```

## Output

- `Workspace.is_text_file()` also performs content sniffing for unknown-extension files;

- Tests cover both positive and negative paths.

## Acceptance Commands

```powershell

cd D:\Programming\yate-hex-view

.venv\Scripts\python.exe -m pytest tests/test_workspace_filter.py -q -n auto

.venv\Scripts\python.exe -m pyright yate/services/workspace.py tests/test_workspace_filter.py

```

Pass criteria:

- pytest exit code 0, all cases pass;

- pyright zero diagnostics.

## Risk List

| Risk | Mitigation |
|---|---|
| Binary files with unknown extensions misclassified as text (e.g. .exe content happens to be UTF-8 decodable) | 2048-byte sniffing + NUL byte check makes misclassification extremely unlikely; even if misclassified, the user can still switch via `:hex` |
| Performance impact (every unknown-extension file reads 2048 bytes) | Sniffing only triggers for non-whitelist files; whitelist files still take the fast path; 2048-byte read overhead is negligible |

## Rollback Path

Restore the `if path.suffix == "":` condition to roll back.

## Architecture Boundary Touched

- None (`Workspace` is an L0 leaf; modifying internal logic does not touch layering boundaries).

## 【Execution】【Review】Iteration Log Section

- 2026-10-24 Main agent review: plan-a requires no substantial revision; the sniffing logic change and test rewrite direction are correct.
