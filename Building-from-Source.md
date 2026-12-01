# Building from Source

Build `nexus-api-tool.exe` yourself from the source in the repository.

## What it does

The source is one C++17 file (`src/main.cpp`) built with CMake. Its one dependency is
[nlohmann/json](https://github.com/nlohmann/json), from vcpkg. HTTP goes through Windows' own WinHTTP, so the result is
a single file with no runtime dependencies.

## Needs

- Visual Studio's C++ tools (MSVC)
- CMake and Ninja
- vcpkg, with the `VCPKG_ROOT` environment variable set

## Build

```powershell
git clone https://github.com/cecell/wham-nexus-api-tool.git
cd nexus-api-tool
.\build.cmd
```

`build.cmd [Debug|Release]` (Release by default) configures with Ninja and the vcpkg toolchain, builds, and runs the
tests (`ctest`). It sets up the compiler with `vcvars64.bat` from Visual Studio 2026 Community in its default folder,
with the 14.44 toolset; for another Visual Studio install, edit that line. Without `VCPKG_ROOT` set it uses `C:\vcpkg`. The result is `build\nexus-api-tool.exe`.

## Tests

The tests never touch the network or the real data folder: each test gets its own data folder under
`build\test_data`, a dummy API key, and a replay file (`tests\replay\`) that answers every request instead of Nexus
Mods (`NEXUS_API_TOOL_REPLAY`; a request no rule answers fails).

## See also
- [[Installation]]: putting the exe on PATH and setting the key
- [Repository](https://github.com/cecell/wham-nexus-api-tool)
- [[Changelog]]
