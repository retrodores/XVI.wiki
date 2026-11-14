# Commander X16 frontends

This repository focuses on Commander X16. The C64 source, VICE runners and build
jobs have been removed. For our Prog8 vi clone focused on cross-platform use,
see [p8vi](https://github.com/retrodores/p8vi).

| Detail | XVI2 | XVI / VTUI |
|---|---|---|
| Entry | src/xvi2.p8 | src/xvi.p8 |
| Build | make build | make vtui |
| Output | xvi2.prg | xvi.prg |
| Text | ISO/ASCII | PETSCII |
| Display | X16 text/VERA routines | Maintained VTUI binary |
| Document | Gap buffer | Gap buffer, 8 KiB |
| Geometry | 80 columns, 76 text columns, 56 text rows | Same |
| Commands | Shared engine | Shared engine |

Both use X16 Escape, cursor keys and ROM/DOS services. VTUI command letters/UI
strings are translated separately from document input: graphics bytes stay raw
PETSCII. Control bytes in a file are preserved but displayed as spaces rather
than executed. It is not an arbitrary color/control-stream interpreter.

The X16 renderer is kept separate for testing and to support the two X16
frontends. It is not a cross-machine portability commitment.

The original screen-only VTUI source remains in attic/xvi.p8; the modern
src/xvi.p8 shares XVI2's command/document engine and selects src/vtui modules.
See [VTUI XVI](VTUI-XVI) and [binary interface](VTUI-Interface).

---
Documented 14 November 2026 against [49ca6b8](https://github.com/retrodores/XVI/commit/49ca6b894a8933004441a9372ed1bfd5a82d3ac4). [Source reference](https://github.com/retrodores/XVI/blob/49ca6b894a8933004441a9372ed1bfd5a82d3ac4/src/cx16/xvi_platform.p8).
