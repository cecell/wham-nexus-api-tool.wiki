# Installation and setup

Download, unzip, set your API key, choose the game, run it in a terminal. nexus-api-tool needs 64-bit Windows and nothing else.
On Linux or a Steam Deck, see [[Linux and SteamOS|Linux]] (from the release after 0.5.2).

## What it does

nexus-api-tool is one file, `nexus-api-tool.exe`, with no runtime dependencies. Get `nexus-api-tool-<version>.zip` (or
the bare `nexus-api-tool.exe`) from the [releases page](https://github.com/cecell/wham-nexus-api-tool/releases), or
from the [Nexus Mods page](https://www.nexusmods.com/skyrimspecialedition/mods/198793). Each GitHub release lists the
SHA-256 of its files (`SHA256SUMS.txt`). Unzip it into a folder of its own, for example
`C:\tools\nexus-api-tool` (any folder works; this one is only an example).

Put it in a folder you can write to: the tool keeps its usage log, pacing state and settings beside the exe
([Its own files](#its-own-files)).

These pages describe version 0.5.2. An older copy lacks some commands (`mods`, `check-updates`, `updated-since`,
`search-files` and the description projects arrived in 0.5.2; see the [[Changelog]]). `nexus-api-tool --version` and
`--help` show what your copy has.

`nexus-api-tool.exe` is a command-line program. **Double-clicking it only flashes a window.** Open PowerShell or
Command Prompt and run it there. On a machine with a firewall that asks about new programs, allow it to reach the
internet the first time.

## Put it on PATH

So that `nexus-api-tool` works from any folder, which is how every example in this wiki writes it. For the current
PowerShell window only:

```powershell
$env:Path += ";C:\tools\nexus-api-tool"
```

For good: Start > "Edit environment variables for your account" > Path > New > `C:\tools\nexus-api-tool`, then open
a new terminal. Without PATH, run it from its folder as `.\nexus-api-tool.exe`.

## Set your API key

Commands that use the v1 or v3 API need your personal API key, from nexusmods.com > Site preferences > API Keys. Put it
in one environment variable; the name is fixed, so the same setup works for everybody:

```powershell
setx NEXUS_API_KEY "your key"
```

The key is sent only to the Nexus API and is never printed. The tool also reads the variable from your user
environment in the registry, so it works in a terminal that was already open when you ran `setx`.

Which commands need it:

| Needs the key | Commands |
|---|---|
| yes (v1) | `desc`, `changelog`, `dl-file` |
| yes (v3) | `save-desc`, `set-desc`, `upload-file`, `desc-init` (not with `--from-file`), `desc-new` (not with `--offline`), `desc-diff`, `desc-pull`, `desc-push` |
| only sometimes | `contents`: only when GraphQL hasn't indexed the file and it falls back to the v1 content preview |
| no (GraphQL) | `files`, `archived-files`, `file-note`, `reqs`, `dependents`, `list-mods`, `mods`, `updated-since`, `search-files`, `check-updates` |
| no (local only) | `settings`, `desc-templates`, `desc-set`, `desc-build`, `desc-split`, `--usage`, `--help` |

`dl-file` also needs a Premium account: Nexus gives download links through the API only to Premium members.

## Choose the game

Without `--game`, every command works on Skyrim Special Edition (`skyrimspecialedition`). To change that for one
command, add `--game <domain|number>`; to change the default, set `NEXUS_GAME_ID`:

```powershell
nexus-api-tool files 12345 --game skyrim
setx NEXUS_GAME_ID "skyrim"
```

`--game` wins over `NEXUS_GAME_ID`. Like the key, `NEXUS_GAME_ID` is also read from your user environment in the
registry, so it works in a terminal that was already open. A value that is neither a domain nor a known game number
stops the command and names where it came from (`--game` or `NEXUS_GAME_ID`). To go back to the default, remove the
variable (`reg delete HKCU\Environment /v NEXUS_GAME_ID`, then open a new terminal).

More on domains and game numbers: [[Concepts|Concepts#games]].

## Check that it works

```powershell
nexus-api-tool --version
nexus-api-tool --help
nexus-api-tool --help --verbose
nexus-api-tool files 266
```

```text
nexus-api-tool 0.5.2
```

`--help` lists every command with the API it uses, the options, the rate limits and the exit codes.
`--help --verbose` adds how many calls each command makes ([[Rate Limits and Usage|Rate-Limits-and-Usage]]).
`files 266` needs no key; `desc 266` checks the key too.

## Its own files

| File | What it is |
|---|---|
| `nexus-api-tool-usage.jsonl` | every request: time, command, API, status, and the limits Nexus reported |
| `nexus-api-tool-state.json` | the time of the last request of each kind, and the last reported limits (for the pacing) |
| `nexus-api-tool-settings.json` | the projects folder of the description projects (`settings --projects-root`) |
| `nexus-api-tool.lock` | lets several copies running at once share the pacing |

They are written beside the exe, or in `%LOCALAPPDATA%\nexus-api-tool` when that folder can't be written (on Linux
`~/.local/share/nexus-api-tool`; see [[Linux|Linux#its-own-files]]). The
environment variable `NEXUS_API_TOOL_DATA_DIR` names another folder for all of them (the tests use it).

## See also
- [[Quick Start|Quick-Start]]: your first ten minutes
- [[Linux and SteamOS|Linux]]: the Linux build
- [[Concepts]]: mod ids, file numbers, games, the APIs
- [[Command Index|Command-Index]]: every command and option
- More tasks: [[I want to ...|I-Want-To]]
