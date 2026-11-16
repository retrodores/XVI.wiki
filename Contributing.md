> **Historical documentation:** this page describes the gap-buffer experiment, reverted on November 16, 2026. It no longer describes the active editors. See [restored baselines](Restored-Baselines) for the current source and binary provenance.

# Contributing

Read README.md, BUILDING.md, relevant source, and t/AGENTS.md. Shared document/buffer work belongs in shared modules; screen, keys, disk and CPU details belong in platform modules.

## Change workflow
1. Identify affected behavior and X16 frontends.
2. Reproduce a defect with a small input and exact keys.
3. Add a behavioral regression when needed.
4. Build XVI2 and XVI/VTUI with the pinned compiler.
5. Run all nine wrappers, and repeat native suites with X16_RAM_KB=2048 with x16emu configured.
6. Perform relevant interactive UI/disk checks.
7. Update CHANGELOG and affected documentation.

Agents implementing a change own its test maintenance. Routine refactors should not force manual test rewriting. Do not copy-and-patch production code into test replacements, weaken assertions, or add skips merely to get green CI.

## Project boundaries
XVI/XVI2 focus on X16. Cross-platform vi work belongs in
[p8vi](https://github.com/retrodores/p8vi). Keep the shared command engine and
document model consistent across the two X16 frontends.

For VTUI binary work, edit the maintained charset extension and rebuild script,
not the archived binary. Follow [VTUI interface](VTUI-Interface) and its memory
layout and ABI checks.

## Wiki
The wiki is a separate SSH repository:

```sh
git clone git@github.com:retrodores/XVI.wiki.git
```

Keep sidebar links and source revision references current. Verify commands against the dispatcher; do not import assumptions from Vim. Clearly separate APIs from user features and focused tests from full editor coverage. A wiki update does not require production-code edits.


---
Documented 15 November 2026 against [5c4426f](https://github.com/retrodores/XVI/commit/5c4426fcd688c66561f7d46917911a73050d8a2e). [Source reference](https://github.com/retrodores/XVI/blob/5c4426fcd688c66561f7d46917911a73050d8a2e/t/AGENTS.md).
