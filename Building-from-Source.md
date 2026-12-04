# Building from Source

Build `nexus-api-tool.exe` yourself from the source in the repository.

## What it does

The source is C++17 built with CMake: `src/main.cpp`, with everything that differs between Windows and Linux in
`src/platform_win.cpp` and `src/platform_posix.cpp` (behind `src/platform.h`). Its libraries come from vcpkg, at the
versions `vcpkg.json` pins (`builtin-baseline`): [nlohmann/json](https://github.com/nlohmann/json) on both systems,
and curl and OpenSSL on Linux. On Windows, HTTP goes through Windows' own WinHTTP. Either way the result is a single
file with no runtime dependencies.

## Needs

- Visual Studio's C++ tools (MSVC)
- CMake and Ninja
- vcpkg, with the `VCPKG_ROOT` environment variable set

## Build

```powershell
git clone https://github.com/cecell/wham-nexus-api-tool.git
cd wham-nexus-api-tool
.\build.cmd
```

`build.cmd [Debug|Release]` (Release by default) configures with Ninja and the vcpkg toolchain, builds, and runs the
tests (`ctest`). It sets up the compiler with `vcvars64.bat` from Visual Studio 2026 Community in its default folder,
with the 14.44 toolset; for another Visual Studio install, edit that line. Without `VCPKG_ROOT` set it uses `C:\vcpkg`. The result is `build\nexus-api-tool.exe`.

## Linux

Needs GCC 13 or newer, CMake, Ninja and vcpkg, with `VCPKG_ROOT` set. vcpkg builds curl and OpenSSL; the first build
takes a few minutes.

```bash
git clone https://github.com/cecell/wham-nexus-api-tool.git
cd wham-nexus-api-tool
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DNAT_STATIC_LIBSTDCXX=ON \
      -DCMAKE_TOOLCHAIN_FILE="$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
cmake --build build
ctest --test-dir build
```

`NAT_STATIC_LIBSTDCXX=ON` links the C++ runtime in too, as the release build does, so the result needs only the system's
C library (glibc). A binary built this way runs on systems with the same glibc as the one it was built on, or a newer
one. The result is `build/nexus-api-tool`; see [[Linux and SteamOS|Linux]] for installing and setting the key.

## Tests

The tests never touch the network or the real data folder: each test gets its own data folder under
`build\test_data`, a dummy API key, and a replay file (`tests\replay\`) that answers every request instead of Nexus
Mods (`NEXUS_API_TOOL_REPLAY`; a request no rule answers fails).

## See also
- [[Installation]]: putting the exe on PATH and setting the key
- [[Linux and SteamOS|Linux]]: the Linux build
- [Repository](https://github.com/cecell/wham-nexus-api-tool)
- [[Changelog]]
