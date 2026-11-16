> **Historical documentation:** this page describes the gap-buffer experiment, reverted on November 16, 2026. It no longer describes the active editors. See [restored baselines](Restored-Baselines) for the current source and binary provenance.

# Limitations and troubleshooting

## Current boundaries
Single-document editing with panned long lines is implemented: ISO/ASCII in XVI2 and PETSCII/VTUI in XVI. No user-facing undo/redo, editor search, substitution, visual selection, general operator-motion grammar, macros, splits, syntax highlighting, or Unicode handling is wired up.

Return opens a new blank line below and enters replace mode. It does not generally split the current line. Save-and-quit can exit after write failure; separate save and quit.

The detected banked store remains finite: 480 KiB on a stock machine, 2,016 KiB with full RAM. Large gap moves and scans are linear. Save-time .swp handling is not completed crash recovery.

## Common problems

| Symptom | What to check |
|---|---|
| Unsigned-subtraction build error | Pinned BETA3 and default -noopt; see Building |
| Platform module missing | Make's src and src/target search paths |
| No filename | First save must be :w filename |
| File exists | Use a new name, or deliberately force overwrite |
| Unsaved changes | Save before opening/clearing/quitting |
| File too big | Prefix may be truncated; do not overwrite original |
| Wrong symbols | Confirm ISO/ASCII versus PETSCII frontend; VTUI control bytes display as spaces |
| Black screen or artifacts | Try L in NAV, record reproduction, inspect saved copy independently |
| Skipped tests | X16EMU and X16ROM |
| Emulator failure | Matching ROM, executable, SDL2, ROM directory and runner diagnostics |

If saving failed, preserve and inspect the current filename and .swp before retrying. A displayed screen does not prove disk contents; reopen a copy.

The source takes precedence over historical quick-help wording. Fixed “76-column maximum” statements are stale: 76 is the X16 viewport width. Both frontends use detected banked RAM; neither is restricted to an 8 KiB text arena. Line numbers beyond 9,999 appear as #### in the four-column gutter, with full values in the footer. Historical comments and attic files do not establish supported platforms or features.


For our cross-platform vi clone, use [p8vi](https://github.com/retrodores/p8vi).

---
Documented 15 November 2026 against [5c4426f](https://github.com/retrodores/XVI/commit/5c4426fcd688c66561f7d46917911a73050d8a2e). [Source reference](https://github.com/retrodores/XVI/blob/5c4426fcd688c66561f7d46917911a73050d8a2e/src/xvi2.p8).
