# Downloads and CI

[Build workflow](https://github.com/retrodores/XVI/actions/workflows/build.yml) runs on master pushes, pull requests, manual dispatch, and pushed `draft-*` tags.

## Artifacts
Ubuntu 24.04 jobs independently build cx16 and c64 using Java 21, checksum-verified BETA3, 64tass, and -noopt.

| Artifact | Contents |
|---|---|
| xvi2-cx16-prog8-14.0-BETA3 | X16 XVI2.PRG |
| xvi2-c64-prog8-14.0-BETA3 | C64 XVI2.PRG |

Choose a successful run and download the proper target artifact. Both contain the same filename, so extract separately. GitHub may require login to download artifacts.

## Draft releases
A fresh pushed `draft-*` tag triggers the release job after both builds and all three test backends succeed. It creates **one draft prerelease** with:

- XVI2-X16.PRG
- XVI2-C64.PRG
- SHA256SUMS.txt

A maintainer reviews and publishes the draft. A draft is not a public stable release. Consult [Releases](https://github.com/retrodores/XVI/releases) for actual availability.

Maintainer example:

```sh
git tag draft-your-build-name COMMIT_SHA
git push origin draft-your-build-name
```

Release creation has contents-write permission; ordinary build/test jobs have read permission. Passing CI establishes native compilation and focused tests, not full editor UI, disk-I/O, or real-hardware validation.

---
Documented 14 November 2026 against [fc1f336](https://github.com/retrodores/XVI/commit/fc1f3363760eeefeff277129d5106fedc6c8fac2). [Source reference](https://github.com/retrodores/XVI/blob/fc1f3363760eeefeff277129d5106fedc6c8fac2/.github/workflows/build.yml).
