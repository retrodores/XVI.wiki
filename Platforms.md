# Platforms

| Detail | Commander X16 | Commodore 64 |
|---|---|---|
| Build target | `cx16` | `c64` |
| Screen columns | 80 | 40 |
| Text columns | 76 | 40 |
| Text rows | 56, rows 2–57 | 23, rows 1–23 |
| Footer row | 59 | 24 |
| Line numbers | Enabled | Disabled |
| Exclusive text-memory top | `$9f00` | `$cfe0` |
| Escape | Escape | RUN/STOP or left-arrow |

Both use the shared editor/document/gap store and target-specific `xvi_platform.p8` and `fastmem_platform.p8`.

## X16
Uses ISO text mode, text/ROM output, and VERA text-memory scrolling. Cursor colors are inverted; exit disables ISO mode. The documented headless emulator is x16emu r49 with its matching ROM.

## C64
Writes screen memory directly to avoid CHROUT scrolling and linked rows. ASCII maps to lowercase screen codes; keyboard input maps back to ASCII.

Some ASCII glyphs are approximations: backslash displays as a pound sign, caret as an up arrow, braces as parentheses, tilde as a hyphen. The underlying stored ASCII remains distinct.

Key mappings include C= + @ for underscore, Shift + minus for vertical bar, Shift + up-arrow for tilde, Shift + plus for left brace, Shift + @ for right brace, and Shift + asterisk for backtick. Emulator host mappings may differ.

File names are translated to PETSCII. Drive status is read after writes close. There is no editor command to change drive.

## Other platforms
Current editor build and CI targets are X16/C64. Comments mentioning VIC-20 or titles mentioning OtterX do not establish a validated build for those machines. No active VIC-20, C128, PET, Amiga, or OtterX platform directory is supplied.

---
Documented 14 November 2026 against [fc1f336](https://github.com/retrodores/XVI/commit/fc1f3363760eeefeff277129d5106fedc6c8fac2). [Source reference](https://github.com/retrodores/XVI/blob/fc1f3363760eeefeff277129d5106fedc6c8fac2/src/c64/xvi_platform.p8).
