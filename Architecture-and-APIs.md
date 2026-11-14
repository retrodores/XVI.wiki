# Architecture and APIs

## Source map

| Source | Responsibility |
|---|---|
| src/xvi2.p8 | Startup, key dispatcher, colon parser, rendering, save orchestration |
| src/xvitext.p8 | doctext: numbered lines, horizontal windows, normalization, disk I/O |
| src/buffer.p8 | Common buffer interface, marks, change tracking, searches, undo metadata |
| src/gapbuffer.p8 | Contiguous store merged into buffer |
| src/fastmem.p8 | Native scan helpers |
| src/cx16 and src/c64 | Platform screen/cursor/keyboard/disk and memory bindings |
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

Comments mention a page store, but no active pagestore implementation is present. New platforms must provide the current plat/cursor and memory bindings; new stores must fulfill the buffer interface.

---
Documented 14 November 2026 against [fc1f336](https://github.com/retrodores/XVI/commit/fc1f3363760eeefeff277129d5106fedc6c8fac2). [Source reference](https://github.com/retrodores/XVI/blob/fc1f3363760eeefeff277129d5106fedc6c8fac2/src/buffer.p8).
