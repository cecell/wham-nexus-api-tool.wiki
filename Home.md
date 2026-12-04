# nexus-api-tool

**nexus-api-tool** is a small Windows command-line program for the modding community. It reads Nexus Mods pages
through the Nexus Mods API and prints them as JSON (UTF-8): the description, the changelog, every file and what is
inside it, the requirements and the mods that require it, a user's mods, many mods at once, what changed since a date,
and which mods ship a given file. It can also replace a description page and upload a file. It is made to be easy for
people, scripts and AI agents to call.

## Download

- **[Releases](https://github.com/cecell/wham-nexus-api-tool/releases)** on GitHub: `nexus-api-tool-<version>.zip`, the
  bare `nexus-api-tool.exe`, and `SHA256SUMS.txt`.
- **[Nexus Mods page](https://www.nexusmods.com/skyrimspecialedition/mods/198793)**.

It is one file with no runtime dependencies, for 64-bit Windows (and, from the release after 0.5.2, 64-bit Linux
and SteamOS: [[Linux and SteamOS|Linux]]). Unzip it into a folder of its own and run it from
PowerShell or Command Prompt ([[Installation]]).

## What it does

- **Most commands only read.** `desc`, `changelog`, `files`, `archived-files`, `file-note`, `contents`, `reqs`,
  `dependents`, `list-mods`, `mods`, `updated-since`, `search-files` and `check-updates` print what Nexus knows and
  change nothing ([[Command Index|Command-Index]]).
- **A few write on your PC.** `dl-file` downloads a file ([[dl-file]]) and `save-desc` saves a description page as
  BBCode ([[Changing a Description|Changing-a-Description]]), both where `--dest` says. Every request is logged in
  `nexus-api-tool-usage.jsonl` beside the exe ([[Rate Limits and Usage|Rate-Limits-and-Usage]]).
- **Two change a mod page.** `set-desc` replaces a description page, after saving a backup of the current one, and
  `upload-file` adds a file ([[Uploading Files|Uploading-Files]]). Both change the page straight away, so try them
  with `--dry-run` first. Description projects keep a page as BBCode sections and push it with `desc-push`
  ([[Description Projects|Description-Projects]]).
- **Many items per run.** `--list <file>` runs a read or download command for every line of a file
  ([[List Mode|List-Mode]]); `mods` looks up many mods in one request per 50 ([[mods]]).
- **Across all of Nexus.** `updated-since` lists every mod updated after a date ([[updated-since]]); `search-files`
  finds every archive that holds a given file name or extension ([[search-files]]).
- **It paces itself.** Requests are spaced out (queries 1 per 3 seconds), also across separate runs, and a rate limit
  stops the run with exit code 3 and says how long to wait ([[Rate Limits and Usage|Rate-Limits-and-Usage]]).

## Quick start

To enable all commands an API key must be retrieved from nexusmods.com > Site preferences > [API Keys](https://www.nexusmods.com/settings/api-keys) ; `files` doesn't need it, `desc` does.

```powershell
setx NEXUS_API_KEY "your key"
```

The mod id
is the number at the end of the mod page's address (`.../skyrimspecialedition/mods/266`). The game is Skyrim Special Edition
unless you say otherwise ([[Concepts]]).

```powershell
nexus-api-tool files 266
nexus-api-tool desc 266 --plain
```

```json
{
  "mod_id": 266,
  "game": "skyrimspecialedition",
  "count": 1,
  "categories": {
    "main": [
      {
        "file_id": 800977,
        "label": "Unofficial Skyrim Special Edition Patch",
        "version": "4.3.9c",
        "category": "main",
        ...
```

## Where next

| If you want to ... | Go to |
|---|---|
| find the command for a task | **[[I want to ...|I-Want-To]]** (one line per task) |
| get going in ten minutes | [[Quick Start|Quick-Start]] |
| install it, set the API key and the game | [[Installation]] |
| see every command and option | [[Command Index|Command-Index]] |
| understand mod ids, file numbers, games and the APIs | [[Concepts]] |
| stay within the API limits | [[Rate Limits and Usage|Rate-Limits-and-Usage]] |
| use the output in a script | [[Scripting with JSON|Scripting-with-JSON]] · [[Exit Codes|Exit-Codes]] |
| fix a problem | [[Troubleshooting and FAQ|Troubleshooting]] |

## See also
- [Repository](https://github.com/cecell/wham-nexus-api-tool): source, README, release notes
- [Releases](https://github.com/cecell/wham-nexus-api-tool/releases): downloads
- [Nexus Mods page](https://www.nexusmods.com/skyrimspecialedition/mods/198793)
- [[Changelog]]: what changed in each release
