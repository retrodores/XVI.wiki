# Contributing

Read README.md, BUILDING.md, relevant source, and t/AGENTS.md. Shared document/buffer work belongs in shared modules; screen, keys, disk and CPU details belong in platform modules.

## Change workflow
1. Identify affected behavior and platforms.
2. Reproduce a defect with a small input and exact keys.
3. Add a behavioral regression when needed.
4. Build X16 and C64 with the pinned compiler.
5. Run all six wrappers with both emulators configured.
6. Perform relevant interactive UI/disk checks.
7. Update CHANGELOG and affected documentation.

Agents implementing a change own its test maintenance. Routine refactors should not force manual test rewriting. Do not copy-and-patch production code into test replacements, weaken assertions, or add skips merely to get green CI.

## Porting
Provide plat/cursor and fast-memory bindings, geometry, text/keyboard encoding, file operations, memory bounds and exit behavior. Validate before claiming support or adding a platform to the published matrix.

## Wiki
The wiki is a separate SSH repository:

```sh
git clone git@github.com:retrodores/XVI.wiki.git
```

Keep sidebar links and source revision references current. Verify commands against the dispatcher; do not import assumptions from Vim. Clearly separate APIs from user features and focused tests from full editor coverage. A wiki update does not require production-code edits.

---
Documented 14 November 2026 against [fc1f336](https://github.com/retrodores/XVI/commit/fc1f3363760eeefeff277129d5106fedc6c8fac2). [Source reference](https://github.com/retrodores/XVI/blob/fc1f3363760eeefeff277129d5106fedc6c8fac2/t/AGENTS.md).
