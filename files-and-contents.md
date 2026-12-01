# files and contents

Every file of a mod by category, the archived and removed ones, the note on one file, and the files inside one archive.

## What it does

| Command | Returns |
|---|---|
| `files <mod>` | every file that isn't archived, grouped into `main`, `update`, `optional`, `miscellaneous`, `old` |
| `archived-files <mod>` | the same for `archived` and `removed` files |
| `file-note <mod> <file#>` | the note on one file |
| `contents <mod> <file#>` | the files inside one archive, with its plugins, BSAs and `single_plugin` |

All four use GraphQL and need no API key. `files`, `archived-files` and `file-note` take one request (one more for a
game other than Skyrim Special Edition, to look up its game number), and they also work on unpublished mods.

## Quick examples

```powershell
nexus-api-tool files 266
nexus-api-tool archived-files 266
nexus-api-tool file-note 266 800977 --plain
nexus-api-tool contents 266 800977
```

## Options

| Option | Meaning |
|---|---|
| `<mod>` | the mod id |
| `<file#>` | a file number from `files` or `archived-files` |
| `--plain` | `file-note` only: readable text instead of BBCode ([[desc and changelog|desc-and-changelog#plain-text---plain]]) |
| `--game <domain\|number>` | another game |
| `--list <file>` | one run per line; for `file-note` and `contents` each line holds a mod id and a file number ([[List Mode|List-Mode]]) |

## Output

### files and archived-files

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
        "uploaded": "2026-09-05T22:22:09.000+00:00",
        "uploaded_timestamp": 1788646929,
        "note": "",
        "file_name": null,
        "size_bytes": 182332270,
        "size_kb": 178058,
        "primary": true
      }
    ],
    "update": [],
    "optional": [],
    "miscellaneous": [],
    "old": []
  }
}
```

`archived-files` has the categories `archived` and `removed` instead. `count` is the number of files listed. Within a
category the newest comes first.

| Field | Meaning |
|---|---|
| `file_id` | the file number other commands take |
| `label` | the file's name on the page |
| `version`, `category` | as the page shows them |
| `uploaded`, `uploaded_timestamp` | when it was uploaded: ISO time (UTC) and Unix seconds |
| `note` | the file's description, BBCode |
| `file_name` | the archive's file name; `null` for newer uploads, where Nexus doesn't report it in the file list (`dl-file` still saves under the real name) |
| `size_bytes`, `size_kb` | the size |
| `primary` | the page's primary file |

A mod that doesn't exist (no files, and GraphQL doesn't know the mod) is an error, exit code 1.

### file-note

```json
{"mod_id": 266, "game": "skyrimspecialedition", "file_id": 800977, "label": "...", "version": "4.3.9c",
 "category": "main", "uploaded": "2026-09-05T22:22:09.000+00:00", "note": "..."}
```

(Reformatted here; the tool indents it.) A file number the mod doesn't have is an error.

### contents

`contents 266 800977`, trimmed:

```json
{
  "mod_id": 266,
  "game": "skyrimspecialedition",
  "file_id": 800977,
  "source": "graphql",
  "count": 8,
  "plugin_count": 1,
  "single_plugin": true,
  "plugins": [
    "unofficial skyrim special edition patch.esp"
  ],
  "bsa_archives": [
    "unofficial skyrim special edition patch - textures.bsa",
    "unofficial skyrim special edition patch.bsa"
  ],
  "files": [
    {"path": "Docs/Unofficial Skyrim Special Edition Patch Version History.html", "size": 2853751},
    {"path": "unofficial skyrim special edition patch.esp", "size": 21625410},
    ...
  ]
}
```

| Field | Meaning |
|---|---|
| `source` | `graphql` (Nexus's file-contents index) or `content preview` (the preview Nexus makes for every upload) |
| `count`, `files` | every file in the archive, with its `path` and `size` in bytes |
| `plugins`, `plugin_count` | the `.esp`, `.esm` and `.esl` files |
| `single_plugin` | `true` when the archive holds exactly one plugin |
| `bsa_archives` | the `.bsa` and `.ba2` files |

GraphQL's index comes first, 80 entries per request. Files it hasn't indexed yet (often the newest) fall back to the
content preview, whose link comes from the v1 API: that fallback needs your API key and makes two more requests. A file
number that belongs to another mod is an error. A file with neither is an error too ("Nexus Mods has no list of the
files inside file ...").

## More examples

### Does each file of a list hold exactly one plugin?

```powershell
nexus-api-tool contents --list files.txt > contents.jsonl
```

`files.txt` holds one `<mod id> <file#>` per line ([[List Mode|List-Mode]]).

### The newest main file's number, in PowerShell

```powershell
(nexus-api-tool files 266 | ConvertFrom-Json).categories.main[0].file_id
```

## Exit codes

0 ok; 1 the request failed (no such mod, no such file, no contents list); 2 bad arguments; 3 rate limited.

## See also
- [[dl-file]]: download one of these files
- [[check-updates]]: compare a patch's files with its sources' files
- [[Command Index|Command-Index]]
- More tasks: [[I want to ...|I-Want-To]]
