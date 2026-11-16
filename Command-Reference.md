> **Historical documentation:** this page describes the gap-buffer experiment, reverted on November 16, 2026. It no longer describes the active editors. See [restored baselines](Restored-Baselines) for the current source and binary provenance.

# Command reference

Keys are case-sensitive. This reference describes the dispatcher in `src/xvi2.p8`, not generic Vim behavior.

## Modes
INIT is the splash; NAV handles movement and commands. INSERT shifts text as you type, REPLACE overwrites. Escape commits an editing line and returns to NAV. The colon prompt uses Return to execute and Escape to cancel.

## Movement

| Key | Action |
|---|---|
| `h`, Left, Backspace variants | Left in NAV |
| `j`, Down | Down |
| `k`, Up | Up |
| `l`, Right, Space | Right |
| `0`, `^` | Start of line; reset horizontal pan |
| `$` | Toward last visible non-space character; pans toward the line end |
| `g` | Start of document, with one key |
| `G` | End of document |
| `nG` | Line n; `1G` is first line |
| Ctrl+F or uppercase `F` | Page forward |
| Ctrl+B or uppercase `B` | Page backward |
| `L` | Redraw |

Only `nG` and `ndd` are explicit count uses. There is no general operator/motion/count engine. Out-of-range `nG` goes to the end. `g` is not Vim's `gg`.

## Editing

| Key | Action |
|---|---|
| `i` / `a` | Insert before / after cursor |
| `I` / `A` | Start-of-line insert / end-of-line append |
| `R` | Continuous replace |
| `rX` | Replace one character; Escape cancels waiting for X |
| `x` or Delete code 127 | Delete under cursor |
| `D` | Delete from cursor through line end |
| `dd` / `ndd` | Delete current line / repeat n times |
| `yy` or `Y` | Yank current line |
| `p` / `P` | Paste yanked line below / above |
| `o` / `O` | New line below / above, then replace mode |
| `s` | Inserts one space and returns to NAV; not Vim substitute |

XVI2 accepts printable ASCII bytes 32–126. The VTUI frontend accepts printable PETSCII and graphics bytes while normalizing command letters to the same key names. Insert Backspace deletes leftward without joining the preceding line. Replace Backspace moves left; Delete code 127 deletes. Host key mapping depends on the emulator.

## Colon commands

| Command | Current behavior |
|---|---|
| `:e filename` | Load; refuses dirty replacement |
| `:e! filename` | Force open attempt |
| `:e` | Clear/create document and enter replace mode, subject to unsaved guard |
| `:e!` | Force clear/create |
| `:w` | Save current filename; warn if unnamed |
| `:w filename` | Save as; refuse existing destination |
| `:w! filename` | Delete existing destination and save as |
| `:q` | Quit unless unsaved |
| `:q!` | Quit and discard unsaved changes |
| `:wq`, `:wq!` | Attempt current-file save, then quit |
| `ZZ` | Attempt current-file save, then quit |

**Save-and-quit limitation:** `:wq` calls quit after the save routine without checking success. An unnamed-buffer warning or write failure does not reliably prevent exit. `ZZ` has a filename guard but also does not gate exit on write success. Use `:w`, inspect the result, then `:q`.

`:wq filename`, `:x`, `:set`, ranges, substitutions, searches, and command chaining are not implemented as such. `:w!` without a filename follows the current-file save path.

A failed forced open preserves a dirty buffer, but a failed open on a clean buffer can fall through to an empty document. Save valuable content first.

The prompt has 60 bytes of storage and currently accepts up to 58 command bytes. Backspace edits the prompt; Escape cancels.

## Status
Mode and document information appear in the status area. Historical notes mention Ctrl+G verbose status, but that branch is after the non-terminating main loop in this revision; do not rely on it as an active command.


---
Documented 15 November 2026 against [5c4426f](https://github.com/retrodores/XVI/commit/5c4426fcd688c66561f7d46917911a73050d8a2e). [Source reference](https://github.com/retrodores/XVI/blob/5c4426fcd688c66561f7d46917911a73050d8a2e/src/xvi2.p8).
