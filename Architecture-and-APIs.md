> **Historical documentation:** this page describes the gap-buffer experiment, reverted on November 16, 2026. It no longer describes the active editors. See [restored baselines](Restored-Baselines) for the current source and binary provenance.

# Architecture and APIs

## Source map

| Source | Responsibility |
|---|---|
| src/xvi2.p8 | Shared command engine, startup, rendering and save orchestration |
| src/xvi.p8 | PETSCII entrypoint selecting the VTUI frontend |
| src/xvitext.p8 | doctext: numbered lines, horizontal windows, normalization and disk I/O |
| src/bankstore.p8 | Active buffer: wide logical gap store, marks, scans and chunk staging |
| src/cx16/bankram.p8 | Installed-bank detection and native bank-window transport |
| src/buffer.p8, src/gapbuffer.p8 | Separate legacy contiguous buffer/undo library; not the active editor store |
| src/fastmem.p8 | Native byte scan helpers |
| src/cx16/xvi_platform.p8 | ISO/ASCII renderer, cursor, keyboard and disk helpers |
| src/vtui | PETSCII frontend, maintained binary, modern bindings and charset patch |
| t/support/bankram.p8 | VM-only test transport |
| attic | Historical screen-as-document editor and binaries |

Keys flow through platform input, the editor dispatcher, document operations and
redraw. view.CURR_TOP_LINE and doctext.first_col track vertical/horizontal
positions. Editor flags.UNSAVED and store modified are separate layer state.

## Active buffer coordinates

Logical offsets are zero-based signed 32-bit long values, excluding the gap.
Document lines are one-based long values. NONE=-1 is no result; PAGED=true.
Capacity, text length, gap position/size and four marks are wide. Native window
addresses, staging counts and chunk indices remain bounded uword values.

The gap begins at gappos and has gapsize bytes. Logical bytes before it map
directly; later bytes map to position+gapsize. Text length plus gapsize equals
capacity. Banks 0–3 are reserved; logical byte zero is bank 4 at $a000.

| Group | Active operations |
|---|---|
| Lifecycle | init, clear, loaded, length, free |
| Bytes | get, set, copy_out, insert_char, insert_bytes, insert, delete_char, delete_range, delete_nchar |
| Transfers | read_room/read_done, chunks/chunk, move_gap |
| Search | find_next, find_prev, match_at |
| Lines | line_start, line_end, next_line, prev_line, line_number |
| State | set_mark, get_mark, change_reset, change counters/ranges, check |
| Copy | yank, put |

Do not retain staging pointers over another store call. ROM disk operations
receive main-RAM staging pointers, never bank-window pointers. Native transfers
restore the previous bank and interrupt flags. See [banked RAM](Banked-RAM).

Marks adjust on insertion/deletion. Change counters invalidate document caches.
The 1,024-byte yank buffer remains separate and survives clearing a document.
No active banked-store undo API is connected to editor commands. Legacy undo
APIs remain tested separately; they do not establish editor undo support.

## Document and display

doctext provides init, clear, pos, length, fetch, commit, insert_at, delete_at,
delete_to_end, insert_empty, delete, yank, has_yank, put, load, clean and save.
fetch returns a padded 76-column window. commit preserves hidden suffixes.
clear establishes one empty line while retaining yank contents. File transfers
use 512-byte chunks. See [files and text format](Files-and-Text-Format).

plat.PETSCII selects normalization and line separators. command_key normalizes
command letters; raw getkey retains inserted bytes. show_text separates document
bytes from canonical UI strings. VTUI remains at $8800..$8c14 with BSS following;
its historical $6800 document arena is removed. No document is rebuilt from VRAM.

Cross-platform development belongs in [p8vi](https://github.com/retrodores/p8vi).

---
Documented 15 November 2026 against [5c4426f](https://github.com/retrodores/XVI/commit/5c4426fcd688c66561f7d46917911a73050d8a2e).
