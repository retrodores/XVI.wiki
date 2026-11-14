# Files and text format

## Document and yank
There is one active document, without tabs, splits, or multiple named buffers. Yank contents survive document clearing/loading, so a line can be copied into another file.

Yank storage is 1,024 bytes; at most 1,023 hold copied bytes. A larger line cannot be assumed to copy successfully.

## ASCII normalization
The document layer converts input in place:

- CR becomes LF.
- CRLF becomes one LF.
- Other bytes outside printable ASCII 32–126 become spaces, except LF.
- Tabs become one space, not expanded tab stops.
- Unicode/extended PETSCII are not preserved as meaningful text.

One trailing line separator is removed from internal text during load; save appends one LF. Empty text is one empty line. This is not a binary-safe editor.

## Long lines and size
The line display is a window: 76 columns on X16, 40 on C64. Panning steps by half the width. Stored lines can be longer than the window.

The gap store occupies memory from the compiled program end to the target's text-memory top. Capacity depends on platform and binary size; there is no fixed verified file-size promise.

A load that exceeds space sets `doctext.truncated` and displays **File too big!** The prefix is still loaded. Do not overwrite an original with that truncated content.

## Save handling
Current-file save renames the old file to `filename.swp`, deleting an existing backup of that name first. If writing the replacement succeeds, the backup is removed.

This is a save-time backup, not periodic autoswap, journaling, or a completed crash-recovery system. If saving fails, inspect both names before retrying.

Explicit forced save-as deletes the destination before writing, without that rename-first backup guarantee.

C64 uses PETSCII filename conversion and SEQ output; X16 delegates to Prog8 disk routines. Use short simple filenames: platform name buffers and the command prompt are bounded. There is no file-browser UI.

---
Documented 14 November 2026 against [fc1f336](https://github.com/retrodores/XVI/commit/fc1f3363760eeefeff277129d5106fedc6c8fac2). [Source reference](https://github.com/retrodores/XVI/blob/fc1f3363760eeefeff277129d5106fedc6c8fac2/src/xvitext.p8).
