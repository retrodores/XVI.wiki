> **Historical documentation:** this page describes the gap-buffer experiment, reverted on November 16, 2026. It no longer describes the active editors. See [restored baselines](Restored-Baselines) for the current source and binary provenance.

# Files and text format

Both X16 frontends keep one active document in a RAM gap buffer, with a 76-column
window and horizontal panning. Yank/paste acts on document lines, not VRAM
rectangles. The yank storage is 1,024 bytes, with at most 1,023 copied bytes.

## Encoding

| Behavior | XVI2 | XVI / VTUI |
|---|---|---|
| Document encoding | Printable ASCII | PETSCII bytes |
| Internal/output newline | LF | CR |
| CRLF/LF/CR input | Normalize to LF | Normalize to CR |
| Other non-ASCII bytes | Replace with spaces | Preserve |
| File control bytes | Normalize unsupported bytes | Preserve; display as spaces |
| Document memory | Detected banks 4 through last | Same |

Loading removes one final separator; saving appends one separator. This is a
text-editor convention, not a promise of byte-identical newline formatting.
Stored glyph bytes are distinct from screen codes; PETSCII save never scans
the screen.

The native VTUI suite saves/reloads 202 lines and checks off-screen glyph bytes,
yank/paste and horizontal windows. Both native banked suites additionally verify full-capacity save/reload and more than 65,535 lines. Capacity is independent of the 56-row display: 480 KiB on 512 KiB hardware or 2,016 KiB on 2 MiB hardware. See [banked RAM](Banked-RAM).

## Save handling

Saving the current filename renames the old file to filename.swp, deleting an
existing backup of that name first; a successful replacement removes the backup.
This is not periodic autoswap or completed crash recovery.

Forced save-as removes an existing destination before writing. Prefer a new
filename for important work. Save-and-quit can exit after failure; use separate
save and quit and verify the result.

A File too big warning means the loaded prefix may be truncated. Never overwrite
the original with that prefix. Short simple filenames are appropriate for the
bounded command/path interface.

For cross-platform vi work, use [p8vi](https://github.com/retrodores/p8vi).

---
Documented 15 November 2026 against [5c4426f](https://github.com/retrodores/XVI/commit/5c4426fcd688c66561f7d46917911a73050d8a2e). [Source reference](https://github.com/retrodores/XVI/blob/5c4426fcd688c66561f7d46917911a73050d8a2e/src/xvitext.p8).
