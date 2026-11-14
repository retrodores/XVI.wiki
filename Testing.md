# Testing

Assertions execute in Prog8 and emit TAP consumed by Perl `prove`. Two shared P8 suites import production modules unchanged.

| Wrappers | Execution |
|---|---|
| 01-gapbuffer.t, 02-document.t | Prog8 VM; portable branches with test adapters |
| 03-x16-gapbuffer.t, 04-x16-document.t | Native X16 under headless x16emu r49 |
| 05-c64-gapbuffer.t, 06-c64-document.t | Native C64 under VICE console mode |

## Run tests
From the source repository root, VM-only:

```sh
JAR=/absolute/path/prog8c-14.0-BETA3-all.jar prove -v t/01-*.t t/02-*.t
```

For X16, install SDL2 runtime, Python 3, Java 21, Perl/prove and 64tass, then configure:

```sh
export X16EMU=/absolute/path/x16emu
export X16ROM=/absolute/path/rom.bin
```

Use r49 and its matching ROM. The runner uses testbench mode and captures completion/TAP.

For C64, the documented tested version is Ubuntu 24.04 VICE 3.7.1:

```sh
sudo apt-get install -y vice
python3 t/fetch_vice_roms.py build/tools/vice-roms
export VICE="$(command -v x64sc)"
export VICE_ROMS="$PWD/build/tools/vice-roms"
```

VICE may need Ubuntu multiverse. The helper fetches revision- and hash-pinned ROMs into ignored build output. Tests write TAP to a fresh temporary filesystem and signal completion with the debug cartridge at $d7ff.

With both emulator pairs set:

```sh
JAR=/absolute/path/prog8c-14.0-BETA3-all.jar prove -v t/*.t
```

Unset emulator pairs cause local skips. CI explicitly requires all three backends. Compilation errors, missing plans, failed completion, crashes, and deadlines must fail.

## Coverage
Gap movement/capacity, page-boundary scans, marks, undo/redo API behavior, document lines, yank/paste, horizontal windows, and newline normalization are covered.

No percentage is claimed. The editor UI, disk load/save, real hardware, and full end-to-end sessions are not covered. VM tests do not execute native assembly.

## Manual regression
Use regression-test.md as the detailed worksheet. Its older fixed-width wording must be read in light of panning and each target's actual width.

Cold start with disposable files: short, empty, spaces-only, single-line, long, and 120-plus-line documents. Check:

1. Scrolling and X16 line-number transitions at 9/10 and 99/100.
2. Mid-line insert/append, Escape, and Backspace boundaries.
3. Replace-mode quotes and repeated mode switching.
4. Deleting only/final/blank lines.
5. Yank/paste at top/bottom and with indentation.
6. Long-line panning with hidden suffix preservation.
7. Page movement and viewport edges.
8. Save before/after scrolling and repeated saves; reopen to inspect content.
9. Many sequential file opens and repeated alternation between two files.
10. Missing files, unnamed saves, existing destinations, dirty quit and force quit.

C64 intentionally has no line numbers. Record source/compiler/emulator/ROM version, exact keys and fixture, mode, scrolling/panning, expected/actual result, and recovery. For black screens, note whether commands still work and whether a file was written.

---
Documented 14 November 2026 against [fc1f336](https://github.com/retrodores/XVI/commit/fc1f3363760eeefeff277129d5106fedc6c8fac2). [Source reference](https://github.com/retrodores/XVI/blob/fc1f3363760eeefeff277129d5106fedc6c8fac2/t/AGENTS.md).
