> **Historical documentation:** this page describes the gap-buffer experiment, reverted on November 16, 2026. It no longer describes the active editors. See [restored baselines](Restored-Baselines) for the current source and binary provenance.

# Getting started

## Choose your build
Choose XVI2 (`xvi2.prg`, ISO/ASCII) or XVI (`xvi.prg`, PETSCII/VTUI). Both run on Commander X16. VTUI is embedded in the latter PRG. For other platforms, see [p8vi](https://github.com/retrodores/p8vi).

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

The VTUI frontend uses the same command engine, with PETSCII input preserved during editing. See [VTUI XVI](VTUI-XVI) for its encoding and detected banked-RAM capacity.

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
Documented 15 November 2026 against [5c4426f](https://github.com/retrodores/XVI/commit/5c4426fcd688c66561f7d46917911a73050d8a2e). [Source reference](https://github.com/retrodores/XVI/blob/5c4426fcd688c66561f7d46917911a73050d8a2e/README.md).
