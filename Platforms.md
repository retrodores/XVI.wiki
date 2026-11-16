> **Historical documentation:** this page describes the gap-buffer experiment, reverted on November 16, 2026. It no longer describes the active editors. See [restored baselines](Restored-Baselines) for the current source and binary provenance.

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
| Document | Detected banked gap buffer | Same |
| Geometry | 80 columns, 76 text columns, 56 text rows | Same |
| Style | Blue canvas, line-number gutter | Original green surround, black frame, gray/blue interior |
| Text origin | Column 4, row 2 | Column 2, row 2 |
| Status row | 59 | 58, on lower frame |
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
Documented 15 November 2026 against [5c4426f](https://github.com/retrodores/XVI/commit/5c4426fcd688c66561f7d46917911a73050d8a2e). [Source reference](https://github.com/retrodores/XVI/blob/5c4426fcd688c66561f7d46917911a73050d8a2e/src/cx16/xvi_platform.p8).

Both detect installed RAM, reserving banks 0–3. Capacity is 480 KiB on 512 KiB machines or 2,016 KiB on 2 MiB machines; see [banked RAM](Banked-RAM).
