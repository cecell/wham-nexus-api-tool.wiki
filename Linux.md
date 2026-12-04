# Linux and SteamOS

nexus-api-tool runs on 64-bit Linux, including SteamOS on the Steam Deck, as one program file with no other parts to
install. It works the same as on Windows: the same commands, options, JSON output and exit codes.

> **Coming with the next release.** Version 0.5.2 is Windows-only. Every release after it ships a Linux build next to
> the Windows one. Until then, you can [build it yourself](#build-it-yourself).

## What you need

- A 64-bit (x86-64) PC or Steam Deck.
- **glibc 2.38 or newer**: Ubuntu 24.04 or newer, current SteamOS, Arch, and other distributions of the same age.
  Ubuntu 22.04 and older are too old. To see your version:

  ```bash
  ldd --version | head -1
  ```

Nothing else: the HTTP and TLS libraries (curl, OpenSSL) and the C++ runtime are built into the program. It uses your
system's certificate store for the secure connection to Nexus Mods.

## Download

- **[Releases](https://github.com/cecell/wham-nexus-api-tool/releases)** on GitHub:
  `nexus-api-tool-<version>-linux-x86_64.tar.gz` and `SHA256SUMS-linux.txt`.
- **[Nexus Mods page](https://www.nexusmods.com/skyrimspecialedition/mods/198793)**: the main file
  "Nexus API Tool (Linux)". Use **Manual download**: a mod manager has nothing to install from it.

To check the download against its SHA-256, put both files in one folder and run:

```bash
sha256sum -c SHA256SUMS-linux.txt
```

## Install

Unpack it and copy the program into `~/.local/bin`, a folder in your home that is usually on your `PATH`:

```bash
tar -xzf nexus-api-tool-<version>-linux-x86_64.tar.gz
mkdir -p ~/.local/bin
cp nexus-api-tool-<version>-linux-x86_64/nexus-api-tool ~/.local/bin/
nexus-api-tool --version
```

If the shell says `nexus-api-tool: command not found`, `~/.local/bin` isn't on your `PATH` yet. Add it in your shell's
start-up file and open a new terminal:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

You can also run it from any folder as `./nexus-api-tool`.

### Steam Deck (SteamOS)

1. Switch to **Desktop Mode** (Steam button > Power > Switch to Desktop).
2. Download the `.tar.gz` with the browser; it lands in `~/Downloads`.
3. Open **Konsole** (the terminal) and follow [Install](#install) above, starting with `cd ~/Downloads`.

SteamOS keeps its system folders read-only and replaces them on updates, but your home folder stays. `~/.local/bin` is
in your home, so the program survives SteamOS updates. You don't need `sudo` or a developer-mode password.

## Set your API key

The same key as on Windows, from nexusmods.com > Site preferences >
[API Keys](https://www.nexusmods.com/settings/api-keys), in the same variable. Put it in your shell's start-up file:

```bash
echo 'export NEXUS_API_KEY="your key"' >> ~/.bashrc
source ~/.bashrc
```

Unlike Windows, Linux has no saved user environment that a running terminal can read: open a new terminal (or run
`source ~/.bashrc`) after setting it. The same goes for `NEXUS_GAME_ID` ([[Installation|Installation#choose-the-game]]).
Which commands need the key: [[Installation|Installation#set-your-api-key]].

Check it:

```bash
nexus-api-tool files 266        # needs no key
nexus-api-tool desc 266 --plain # needs the key
```

## Its own files

The usage log, pacing state, settings and lock file ([[Installation|Installation#its-own-files]]) are written beside the
program when that folder can be written, as with `~/.local/bin`. Otherwise they go to
`~/.local/share/nexus-api-tool` (or `$XDG_DATA_HOME/nexus-api-tool` when that is set). `NEXUS_API_TOOL_DATA_DIR`
names another folder, as on Windows.

## What's different from Windows

| | Windows | Linux |
|---|---|---|
| Program | `nexus-api-tool.exe` | `nexus-api-tool` |
| Set the key | `setx NEXUS_API_KEY "..."` | `export NEXUS_API_KEY="..."` in `~/.bashrc` |
| Data folder when the program's folder can't be written | `%LOCALAPPDATA%\nexus-api-tool` | `~/.local/share/nexus-api-tool` |
| Paths in `--dest`, `--file`, `--root` | `C:\Mods\` | `~/Mods/` |
| Firewall | may ask the first time | usually nothing to allow |

Everything else is the same. The examples in this wiki are written for PowerShell; in bash they work as written,
apart from Windows paths and `$env:` variables. Quote values with spaces the same way (`--name "My File"`).

## Troubleshooting

**`version 'GLIBC_2.38' not found`**: your system's C library is older than the program needs (Ubuntu 22.04, for
example). Use a newer system, or [build it yourself](#build-it-yourself) on yours.

**`Permission denied`** when you run it: the file lost its "executable" mark (some download tools do that). Run
`chmod +x ~/.local/bin/nexus-api-tool`.

**"the secure connection to api.nexusmods.com failed (certificate or TLS problem ...)"**: the program looks for your
system's certificates in the usual places (`/etc/ssl`, `/etc/pki`). If your system keeps them somewhere else, point
`SSL_CERT_FILE` at the bundle, for example `export SSL_CERT_FILE=/path/to/ca-bundle.crt`.

**"no API key"** in a terminal that was open before you set it: open a new terminal or run `source ~/.bashrc`.

More: [[Troubleshooting and FAQ|Troubleshooting]].

## Build it yourself

GCC 13 or newer, CMake, Ninja and vcpkg. vcpkg builds curl and OpenSSL at the versions the repository pins:
[[Building from Source|Building-from-Source#linux]].

## See also
- [[Installation and setup|Installation]]: the key, the game, which commands need the key
- [[Quick Start|Quick-Start]]: your first ten minutes
- [[Building from Source|Building-from-Source]]
- [[Troubleshooting and FAQ|Troubleshooting]]
