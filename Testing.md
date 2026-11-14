# Testing

Assertions execute in Prog8 and emit TAP consumed by Perl prove. Production
modules are imported unchanged by test programs.

| Wrappers | Execution |
|---|---|
| 01-gapbuffer.t, 02-document.t | Prog8 VM; portable scan paths |
| 03-x16-gapbuffer.t, 04-x16-document.t | Native X16 buffer/ISO document |
| 05-vtui-document.t | Native X16 PETSCII document and VTUI binary |

## Run all tests

Install Java 21, Perl/prove, Python 3, 64tass and SDL2 runtime. Use x16emu r49
with its matching ROM. From the repository root:

```sh
export X16EMU=/absolute/path/x16emu
export X16ROM=/absolute/path/rom.bin
JAR=/absolute/path/prog8c-14.0-BETA3-all.jar prove -v t/*.t
```

Without emulator variables the three native wrappers skip locally. VM tests
still run. CI explicitly requires both backends. C64/VICE runners are removed.

Each emulator execution has a fresh temporary HostFS directory. The runner
requires a completion signal and TAP plan, with timeouts and crash failures.

## Coverage

Common suites exercise gaps/capacity, page-boundary scans, marks, undo/redo API,
document lines, yank/paste, horizontal windows and ASCII newline normalization.

The PETSCII suite additionally verifies the 8 KiB arena, graphics/control-byte
preservation, CR normalization, a 202-line save/reload, off-screen yank/paste,
long-line windows, known VTUI conversion codes and native rendering. The inline
print_str conversion and direct plotting path are both checked.

No percentage is claimed. These are not complete interactive editor sessions.
The shared save/quit command parser and general ISO disk paths still require
manual checks. VM tests do not execute assembly.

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
Documented 14 November 2026 against [49ca6b8](https://github.com/retrodores/XVI/commit/49ca6b894a8933004441a9372ed1bfd5a82d3ac4). [Source reference](https://github.com/retrodores/XVI/blob/49ca6b894a8933004441a9372ed1bfd5a82d3ac4/t/AGENTS.md).
