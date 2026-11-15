# XVI2
XVI2 is a vi-style text editor written in Prog8 for the **Commander X16**. It has modal editing, file loading/saving, line copy/paste, and horizontal panning. XVI2 is the ISO/ASCII frontend; the restored XVI uses PETSCII/VTUI with the shared detected banked-RAM gap buffer, replacing the historical screen-only document.

For our Prog8 vi clone focused on cross-platform use, see [p8vi](https://github.com/retrodores/p8vi). This repository now focuses on X16.

The default XVI2 splash identifies it as **2.0.RC-0**; older help calls it pre-alpha. Treat it as development software rather than a completed Vim implementation.

Both frontends provide 480 KiB of document capacity with 512 KiB installed, or 2,016 KiB with 2 MiB installed. Offsets and line numbers are 32-bit. See [banked RAM](Banked-RAM) for allocation and limits.

## User guide
- [Getting started](Getting-Started)
- [Command reference](Command-Reference)
- [Files and text format](Files-and-Text-Format)
- [X16 frontends](Platforms)
- [PETSCII / VTUI XVI](VTUI-XVI)
- [VTUI binary interface](VTUI-Interface)
- [Limitations and troubleshooting](Limitations-and-Troubleshooting)

## Developer guide
- [Building](Building)
- [Downloads and CI](Downloads-and-CI)
- [Detected banked RAM](Banked-RAM)
- [Architecture and APIs](Architecture-and-APIs)
- [Testing](Testing)
- [Contributing](Contributing)

The wiki follows the implementation, including differences from Vim. Editor undo and search are not connected; save-and-quit has safety limitations documented in the command reference.

[Repository](https://github.com/retrodores/XVI) · [P8UG](https://p8ug.org/) · [Prog8 documentation](https://prog8.readthedocs.io/)


---
Documented 15 November 2026 against [5c4426f](https://github.com/retrodores/XVI/commit/5c4426fcd688c66561f7d46917911a73050d8a2e). [Source reference](https://github.com/retrodores/XVI/blob/5c4426fcd688c66561f7d46917911a73050d8a2e/README.md).
