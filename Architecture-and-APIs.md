# Architecture and APIs

## Source map

| Source | Responsibility |
|---|---|
| src/xvi2.p8 | Startup, key dispatcher, colon parser, rendering, save orchestration |
| src/xvitext.p8 | doctext: numbered lines, horizontal windows, normalization, disk I/O |
| src/buffer.p8 | Common buffer interface, marks, change tracking, searches, undo metadata |
| src/gapbuffer.p8 | Contiguous store merged into buffer |
| src/fastmem.p8 | Native scan helpers |
| src/cx16 | ISO/ASCII X16 renderer, cursor, keyboard and disk helpers |
| src/vtui | PETSCII/VTUI X16 frontend, binary, bindings and charset patch |
| src/xvi.p8 | PETSCII entrypoint importing the shared src/xvi2.p8 command engine |
| t | TAP programs, wrappers, adapters, runners |
| samples | Text examples/fixtures |
| attic | Historical material excluded from active build |

Keys flow through `plat.getkey()`, editor dispatch, document operations, and platform redraw. `view.CURR_TOP_LINE` tracks vertical position; `doctext.first_col` tracks horizontal position.

INSERT/REPLACE run inside dispatcher loops. Their separately named mode-handler functions are empty. Editor `flags.UNSAVED` and store `modified` are separate layer state.

## Buffer coordinates
Offsets are zero-based logical bytes excluding the gap. Document lines are one-based. `NONE=$ffff` is no result; four tracked marks are available. Current `PAGED=false`.

Core routines:

| Group | Operations |
|---|---|
| Lifecycle | init, clear, loaded, length, free |
| Read/update | get, set, copy_out, copy_line |
| Insertion/deletion | insert_char, insert_bytes, insert, delete_char, delete_range, delete_nchar |
| Bulk transfer | read_room, read_done, chunks, chunk |
| Search | find_next, find_prev, match_at, find_bytes, find_bytes_prev |
| Lines | line_start, line_end, next_line, prev_line, line_offset, line_number |
| Marks/changes | set_mark, get_mark, change_reset, change counters/ranges |
| Copy | yank, put |
| Undo | undo_init, undo_clear, undo_mark, undo_bytes, can_undo, undo |
| Diagnostics | gap_position, scramble_gap, check |

Respect return values for capacity failures and NONE results. Do not keep store pointers across mutation.

The gap occupies all free memory; its end is inclusive. Gap size equals end minus start plus one. Text length plus gap size equals capacity. Logical gap position equals gap start minus RAM start. Empty gaps have end immediately before start.

Marks adjust on insertion/deletion. Change counters invalidate document position caches.

## Document interface
doctext provides init, clear, pos, length, fetch, commit, insert_at, delete_at, delete_to_end, insert_empty, delete, yank, has_yank, put, load, clean, save.

fetch gives a padded window; commit writes it back. Direct insert/delete methods preserve off-screen text. clear retains yank contents and establishes one empty line.

## Unconnected facilities
Store undo is a bounded single-change log with grouping and reversal/redo; undo_lost reports overflow. The editor does not allocate/connect it to user commands. sync/recover hooks do not establish crash recovery.

Comments mention a page store, but no active pagestore implementation is present. New X16 frontends implement the current plat/cursor and memory bindings; new stores must fulfill the buffer interface. Cross-platform work belongs in [p8vi](https://github.com/retrodores/p8vi).



## Encoding and memory selection
plat.PETSCII selects document normalization and line separators. command_key
normalizes command letters; raw getkey keeps inserted text in the selected
encoding. show_text draws document bytes separately from canonical UI strings.

XVI2 uses program-end-to-$9f00 text memory. XVI reserves $6800..$87ff for 8 KiB of
text and embeds the maintained VTUI binary at $8800..$8c14. Its compiler BSS
follows the binary. No saved document is reconstructed from VRAM.

---
Documented 14 November 2026 against [49ca6b8](https://github.com/retrodores/XVI/commit/49ca6b894a8933004441a9372ed1bfd5a82d3ac4). [Source reference](https://github.com/retrodores/XVI/blob/49ca6b894a8933004441a9372ed1bfd5a82d3ac4/src/buffer.p8).
