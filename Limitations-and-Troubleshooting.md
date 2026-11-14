# Limitations and troubleshooting

## Current boundaries
Single-document ASCII editing with panned long lines is implemented. No user-facing undo/redo, editor search, substitution, visual selection, general operator-motion grammar, macros, splits, syntax highlighting, or Unicode handling is wired up.

Return opens a new blank line below and enters replace mode. It does not generally split the current line. Save-and-quit can exit after write failure; separate save and quit.

The fixed memory store limits capacity. Save-time .swp handling is not completed crash recovery.

## Common problems

| Symptom | What to check |
|---|---|
| Unsigned-subtraction build error | Pinned BETA3 and default -noopt; see Building |
| Platform module missing | Make's src and src/target search paths |
| No filename | First save must be :w filename |
| File exists | Use a new name, or deliberately force overwrite |
| Unsaved changes | Save before opening/clearing/quitting |
| File too big | Prefix may be truncated; do not overwrite original |
| Wrong symbols | ASCII normalization and C64 display substitutions |
| Black screen or artifacts | Try L in NAV, record reproduction, inspect saved copy independently |
| Skipped tests | Both X16 and both VICE environment variables |
| Emulator failure | Matching ROM, executable, SDL2, ROM directory and runner diagnostics |

If saving failed, preserve and inspect the current filename and .swp before retrying. A displayed screen does not prove disk contents; reopen a copy.

The source takes precedence over historical quick-help wording. Fixed “76-column maximum” statements are stale: 76 is X16 viewport width, and C64 uses 40. Historical comments and attic files do not establish supported platforms or features.

---
Documented 14 November 2026 against [fc1f336](https://github.com/retrodores/XVI/commit/fc1f3363760eeefeff277129d5106fedc6c8fac2). [Source reference](https://github.com/retrodores/XVI/blob/fc1f3363760eeefeff277129d5106fedc6c8fac2/src/xvi2.p8).
