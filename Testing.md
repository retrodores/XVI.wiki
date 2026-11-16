> **Historical documentation:** this page describes the gap-buffer experiment, reverted on November 16, 2026. It no longer describes the active editors. See [restored baselines](Restored-Baselines) for the current source and binary provenance.

# Testing

Assertions execute in Prog8 and emit TAP consumed by Perl prove. Production
modules are imported unchanged by test programs.

| Wrappers | Execution |
|---|---|
| 01-gapbuffer.t, 02-document.t | Prog8 VM; portable scan paths |
| 03-x16-gapbuffer.t, 04-x16-document.t | Native X16 buffer/ISO document |
| 05-vtui-document.t | Native X16 PETSCII document and VTUI binary |
| 06-banked-document.t, 07-vtui-banked-document.t | Full-capacity banked ISO/PETSCII document and disk I/O |
| 08-x16-display.t, 09-vtui-display.t | Full canvas palette, viewport-edge clearing and bounded scrolling |

## Run all tests

Install Java 21, Perl/prove, Python 3, 64tass and SDL2 runtime. Use x16emu r49
with its matching ROM. From the repository root:

```sh
export X16EMU=/absolute/path/x16emu
export X16ROM=/absolute/path/rom.bin
JAR=/absolute/path/prog8c-14.0-BETA3-all.jar prove -v t/*.t
```

Without emulator variables the seven native wrappers skip locally. VM tests
still run. CI explicitly requires VM plus native X16 at 512 KiB and 2 MiB. Repeat native suites locally with X16_RAM_KB=2048. C64/VICE runners are removed.

Each emulator execution has a fresh temporary HostFS directory. The runner
requires a completion signal and TAP plan, with timeouts and crash failures.

## Coverage

Common suites exercise gaps/capacity, page-boundary scans, marks, undo/redo API,
document lines, yank/paste, horizontal windows and ASCII newline normalization.

The PETSCII suite additionally verifies detected capacity, graphics/control-byte
preservation, CR normalization, a 202-line save/reload, off-screen yank/paste,
long-line windows, known VTUI conversion codes and native rendering. The inline
print_str conversion and direct plotting path are both checked.

No percentage is claimed. These are not complete interactive editor sessions.
Full-capacity ISO and PETSCII disk round-trips, cross-bank gap movement, overflow, marks, wide windows and 70,145-line files are covered by the two banked suites. The shared save/quit command parser still requires manual checks. VM tests do not execute assembly.

## Verified snapshot

At source commit 5c4426f, all seven wrappers passed with 512 KiB (191 assertions,
including the two VM suites). All seven native wrappers also passed with 2 MiB
(126 assertions). Both editor PRGs compiled with pinned BETA3 and -noopt; the
VTUI binary rebuilt byte-for-byte. These results do not establish full
interactive-session coverage.

## Manual checks

Use regression-test.md with disposable short/empty/long/120-plus-line files.
Older fixed-width wording refers to the former implementation; current text
pans in a 76-column window.

Check scrolling, line-number transitions, insert/append/replace, quotes,
Backspace boundaries, deleting final lines, indentation in yank/paste,
long-line hidden suffixes, viewport edges, repeated file opens and saves.
Reopen saved copies and inspect contents independently.

For VTUI also check PETSCII graphics, shifted characters and control-byte
placeholders. Record exact keys, fixture, commit/compiler/emulator/ROM version,
mode, panning, expected/actual result and recovery behavior.

---
Documented 15 November 2026 against [5c4426f](https://github.com/retrodores/XVI/commit/5c4426fcd688c66561f7d46917911a73050d8a2e). [Source reference](https://github.com/retrodores/XVI/blob/5c4426fcd688c66561f7d46917911a73050d8a2e/t/AGENTS.md).

Display-fix validation: all nine wrappers passed locally (213 assertions). Both full editor PRGs were also inspected after normal ROM boot, loading a 100-line file and scrolling through it. These visual checks supplement the native frontend tests.
