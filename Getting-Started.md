# Getting started

## Choose your build
Use the X16 binary for Commander X16 and the C64 binary for Commodore 64. Local builds both produce a file named `xvi2.prg`, so keep track of the target.

On Windows, from the installed x16emu directory with its matching ROM:

```powershell
.\x16emu.exe -prg "C:\path\to\XVI2.PRG" -run
```

Use an emulator-accessible filesystem or disk for text files. A host Windows path is not automatically an editor filename.

## First editing session
1. At the splash, press `i` to begin insertion into a new buffer. The splash also advertises Escape then `i`.
2. Type a short line.
3. Press Escape to return to navigation.
4. Enter `:w hello.txt`, then Return.
5. Check for a write error.
6. Enter `:q`, then Return.

On C64, RUN/STOP or the left-arrow key acts as Escape.

## Open and edit
Use `:e hello.txt` to load an existing file. Normal open refuses to replace dirty content. Save first; use forced open only if discarding content is intentional.

- `h j k l`: left, down, up, right.
- `i` / `a`: insert before / after cursor.
- `R`: overwrite until Escape.
- `yy`: copy a line; `p` / `P`: paste below / above.
- `dd`: delete a line.
- `o` / `O`: create a line below / above and enter **replace mode**.
- `L`: redraw.

Return during insertion or replacement commits the line, opens a blank line below, and enters replace mode. It is not a general split-at-cursor operation.

New buffers have no filename. First use `:w filename`; later `:w` saves to that name. Prefer a separate save and quit; see [Command reference](Command-Reference).

---
Documented 14 November 2026 against [fc1f336](https://github.com/retrodores/XVI/commit/fc1f3363760eeefeff277129d5106fedc6c8fac2). [Source reference](https://github.com/retrodores/XVI/blob/fc1f3363760eeefeff277129d5106fedc6c8fac2/README.md).
