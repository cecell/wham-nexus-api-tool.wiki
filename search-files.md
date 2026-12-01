# search-files

Which mods ship a given file? Search the contents of every archive uploaded to Nexus for a file name or an extension.

## What it does

Nexus indexes the files inside every uploaded archive (the same index `contents` reads). `search-files` searches that
index across all mods of the game, or a range of mod ids, and lists every match with the mod, the file (archive) it is
in and its path inside the archive.

- `--name <file name>` takes the **whole file name**, without its folder: `AHZmoreHUD.esp`, `Telengard.esp`. Upper or
  lower case doesn't matter.
- **Wildcards don't work.** The API's wildcard filter doesn't match `*` or `?` patterns (tested 2026-12-01: every
  pattern returns nothing), so `AHZ*.esp` finds nothing. Give the whole name.
- `--ext <extension>` takes an extension, with or without the dot (`.esp`, `esp`).
- At least one of `--name` and `--ext` is needed; both together are allowed.

It uses GraphQL and needs no API key. It doesn't take a mod id and doesn't run from `--list`. Archives that Nexus
hasn't indexed yet (often the newest uploads) aren't found.

## Quick examples

```powershell
nexus-api-tool search-files --name Telengard.esp
nexus-api-tool search-files --name AHZmoreHUD.esp --max-results 5000
nexus-api-tool search-files --ext .esp --mod-range 12688-12688
nexus-api-tool search-files --ext esl --mod-range 190000-199999 --max-results 10000
```

## Options

| Option | Meaning |
|---|---|
| `--name <file name>` | a whole file name, without its folder. No wildcards |
| `--ext <extension>` | an extension: `.esp`, `esp`, `.bsa`... |
| `--mod-range A-B` | only mods A to B (both included), say `1000-2000`. Default: every mod (`1-999999`) |
| `--max-results <n>` | stop after n files, 1 to 10,000. Default 1,000 |
| `--game <domain\|number>` | another game ([[Concepts|Concepts#games]]) |
| `--interval <s>` | seconds between requests instead of the built-in pacing |

## Output

`search-files --name Telengard.esp`, trimmed:

```json
{
  "game": "skyrimspecialedition",
  "extension": null,
  "name": "Telengard.esp",
  "mod_range": [1, 999999],
  "total": 138,
  "returned": 138,
  "truncated": false,
  "note": null,
  "files": [
    {"mod_id": 3258, "file_id": 190134, "path": "Telengard/Telengard.esp", "size": 353769},
    {"mod_id": 11750, "file_id": 120747, "path": "URN Extended_Telengard.esp", "size": 1921},
    {"mod_id": 17423, "file_id": 55159, "path": "Telengard.esp", "size": 318020},
    ...
    {"mod_id": 126970, "file_id": 601614, "path": "SKSE/plugins/Skypatcher/npc/ExquisiteNPC_Extras/Telengard.esp.ini", "size": 627},
    ...
  ]
}
```

(Reformatted; the tool prints one field per line.)

| Field | Meaning |
|---|---|
| `extension`, `name` | what was searched for (`null` when not given). The extension is lower case with its dot |
| `mod_range` | the range searched |
| `total` | how many files matched in the index |
| `returned` | how many are listed |
| `truncated`, `note` | `true` with a note when `--max-results` stopped the list |
| `files` | each match: `mod_id`, `file_id` (the archive, as `files` numbers it), `path` (inside the archive) and `size` in bytes |

**Check `path` yourself.** As the example shows, Nexus's index also returns files whose names contain the name you
gave or are close to it (`URN Extended_Telengard.esp`, `Telengard.esp.ini`). To keep only exact matches, compare the
last part of `path`:

```powershell
$r = nexus-api-tool search-files --name Telengard.esp | ConvertFrom-Json
$r.files | Where-Object { ($_.path -split '[\\/]')[-1] -eq 'Telengard.esp' } | Select-Object mod_id, file_id, path
```

The same mod usually appears several times, once per archive (main file, old versions, archived files). Each
`file_id` is one archive; `contents <mod> <file_id>` lists everything in it ([[files and contents|files-and-contents]]).

## Limits and requests

- One GraphQL request per 80 files, plus one to count each range.
- Nexus's index serves only the first 10,000 results of one search. When a range holds more, the tool splits it in
  halves until each part fits (one more request per split), so a broad search like `--ext .esp` still works, but it
  takes many requests. A single mod with more than 10,000 matching files is an error: narrow the search with `--name`.
- `--max-results` (default 1,000, at most 10,000) caps what is listed. A search for every `.esp` on Nexus matches far
  more than 10,000 files: use `--mod-range` to go through it in parts.
- Requests are paced 1 per 3 seconds like every query, so 10,000 results take about 125 requests, roughly six minutes
  ([[Rate Limits and Usage|Rate-Limits-and-Usage]]).

## More examples

### Every plugin in one mod's archives

```powershell
nexus-api-tool search-files --ext .esp --mod-range 12688-12688
```

### Which mods ship a plugin, as a list of mod ids

```powershell
$r = nexus-api-tool search-files --name AHZmoreHUD.esp | ConvertFrom-Json
$r.files | Where-Object { ($_.path -split '[\\/]')[-1] -eq 'AHZmoreHUD.esp' } |
    Select-Object -ExpandProperty mod_id -Unique
```

Feed those ids to `mods` for their names and versions ([[mods]]).

## Exit codes

0 ok (also when nothing matched or the list was cut by `--max-results`); 1 the request failed, or one mod alone has
more than 10,000 matches; 2 bad arguments (no `--name` or `--ext`, a bad `--mod-range`, `--max-results` outside 1 to
10,000, a mod id given, `--list`); 3 rate limited.

## See also
- [[files and contents|files-and-contents]]: what is inside one archive
- [[mods]]: names and versions of the mods found
- More tasks: [[I want to ...|I-Want-To]]
