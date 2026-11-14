# Contributing

Read README.md, BUILDING.md, relevant source, and t/AGENTS.md. Shared document/buffer work belongs in shared modules; screen, keys, disk and CPU details belong in platform modules.

## Change workflow
1. Identify affected behavior and X16 frontends.
2. Reproduce a defect with a small input and exact keys.
3. Add a behavioral regression when needed.
4. Build XVI2 and XVI/VTUI with the pinned compiler.
5. Run all five wrappers with x16emu configured.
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
Documented 14 November 2026 against [49ca6b8](https://github.com/retrodores/XVI/commit/49ca6b894a8933004441a9372ed1bfd5a82d3ac4). [Source reference](https://github.com/retrodores/XVI/blob/49ca6b894a8933004441a9372ed1bfd5a82d3ac4/t/AGENTS.md).
