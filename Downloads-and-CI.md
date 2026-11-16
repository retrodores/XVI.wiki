> **Historical documentation:** this page describes the gap-buffer experiment, reverted on November 16, 2026. It no longer describes the active editors. See [restored baselines](Restored-Baselines) for the current source and binary provenance.

# Downloads and CI

The [Build workflow](https://github.com/retrodores/XVI/actions/workflows/build.yml)
runs on master pushes, pull requests, manual dispatch and draft-* tags.

## X16 artifacts

| Artifact | Contents |
|---|---|
| xvi2-cx16-prog8-14.0-BETA3 | XVI2.PRG, ISO/ASCII |
| xvi-cx16-prog8-14.0-BETA3 | XVI.PRG, PETSCII/VTUI |

Both target Commander X16. No C64 artifact is built. The workflow uses Ubuntu
24.04, Java 21, 64tass and checksum-pinned Prog8 BETA3 with -noopt. It reproduces
the maintained VTUI binary from the pinned archive plus the charset extension
and compares the result with the checked-in binary.

## Draft prereleases

A pushed fresh draft-* tag creates one draft prerelease after both frontend
builds and VM/X16 test jobs succeed. Assets:

- XVI2-X16.PRG
- XVI-VTUI-X16.PRG
- SHA256SUMS.txt

Both PRGs embed their dependencies; no separate VTUI download is required.
A maintainer reviews/publishes a draft. Check the repository's Releases page
for actual public availability.

## Validation boundaries

Focused suites execute in Prog8 VM and headless x16emu. The VTUI suite adds
native file-round-trip and render/scan checks. This does not establish complete
interactive editor UI, arbitrary control-stream rendering, or real-hardware
coverage.

For cross-platform vi binaries and development, see
[p8vi](https://github.com/retrodores/p8vi).

---
Documented 15 November 2026 against [5c4426f](https://github.com/retrodores/XVI/commit/5c4426fcd688c66561f7d46917911a73050d8a2e). [Source reference](https://github.com/retrodores/XVI/blob/5c4426fcd688c66561f7d46917911a73050d8a2e/.github/workflows/build.yml).
