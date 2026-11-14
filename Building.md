# Building

The current reproducible Linux build pins **Prog8 14.0-BETA3**, Java 21, 64tass, and `-noopt`.

## Ubuntu 24.04 setup

```sh
sudo apt-get update
sudo apt-get install -y openjdk-21-jdk-headless 64tass make curl
git clone git@github.com:retrodores/XVI.git
cd XVI
mkdir -p build/tools
curl -fL --retry 3 https://github.com/irmen/prog8/releases/download/v14.0-BETA3/prog8c-14.0-BETA3-all.jar -o build/tools/prog8c-14.0-BETA3-all.jar
echo '7117cabdb1d3ecf11d4f38aa7e2cea570056a3eb2c3b3f4e8593838b1b4115c0  build/tools/prog8c-14.0-BETA3-all.jar' | sha256sum -c -
```

## Build each target

```sh
make build TARGET=cx16 JAR="$PWD/build/tools/prog8c-14.0-BETA3-all.jar"
cp xvi2.prg /tmp/XVI2-X16.PRG
make build TARGET=c64 JAR="$PWD/build/tools/prog8c-14.0-BETA3-all.jar"
cp xvi2.prg /tmp/XVI2-C64.PRG
```

Both write `xvi2.prg` in the repository root. Preserve one output before building the other. Assembly and monitor-label output are also generated.

Make supplies `src` and `src/<target>` module paths. Selecting neither platform or both platform directories can cause incorrect module resolution.

## Why no optimization?
BETA3's optimizer rejects unsigned subtraction in gap-buffer `log_change` with “can only take negative of a signed number type.” Default `OPT=-noopt` is the supported workaround. `make build OPT=` deliberately tests optimization; it is not the recommended recipe.

## Make interface

| Target/variable | Purpose |
|---|---|
| default / build / all | Build only, cx16 by default |
| run | Run existing PRG in x16emu |
| br | Build then run |
| debug / trace | Run with corresponding x16emu flag |
| clean | Remove generated program, assembly, labels and preprocessed files |
| JAR / JAVA | Compiler JAR / Java executable |
| TARGET | Compiler target and module directory |
| EMU | Emulator used by run/debug/trace |

Run/debug/trace remain X16 recipes even with TARGET=c64. Use VICE separately for a C64 build. See [Getting started](Getting-Started) for Windows launch and [Testing](Testing) for headless execution.

---
Documented 14 November 2026 against [fc1f336](https://github.com/retrodores/XVI/commit/fc1f3363760eeefeff277129d5106fedc6c8fac2). [Source reference](https://github.com/retrodores/XVI/blob/fc1f3363760eeefeff277129d5106fedc6c8fac2/BUILDING.md).
