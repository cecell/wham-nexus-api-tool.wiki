# reqs and dependents

What a mod requires (Nexus mods, external links, DLC), and the mods that require it.

## What it does

- `reqs <mod>` lists the mod's requirements: Nexus mods, external links and DLC, plus `has_requirements`, one clear
  yes or no.
- `dependents <mod>` lists the mods that require this mod.

Both use GraphQL and need no API key. The lists can be very long (USSEP has over 2,500 dependents), so one call returns
50 entries by default and at most 200 (`--limit`). That is at most 4 API requests (50 per request). Continue with
`--offset <next_offset>` from the output, and stop when `next_offset` is `null`.

## Quick examples

```powershell
nexus-api-tool reqs 266
nexus-api-tool dependents 266
nexus-api-tool dependents 266 --limit 200
nexus-api-tool dependents 266 --limit 200 --offset 200
```

## Options

| Option | Meaning |
|---|---|
| `<mod>` | the mod id |
| `--limit <n>` | entries to return, 1 to 200 (default 50) |
| `--offset <n>` | entries to skip (default 0) |
| `--game <domain\|number>` | another game |
| `--list <file>` | one run per line ([[List Mode|List-Mode]]) |

`--limit` and `--offset` apply only to `reqs`, `dependents` and `list-mods`.

## Output

### reqs

`reqs 266`:

```json
{
  "mod_id": 266,
  "game": "skyrimspecialedition",
  "name": "Unofficial Skyrim Special Edition Patch - USSEP",
  "legacy_requirements": true,
  "total": 0,
  "offset": 0,
  "returned": 0,
  "next_offset": null,
  "has_requirements": true,
  "nexus": [],
  "external": [],
  "dlc": [
    {"name": "Saints &amp; Seducers", "notes": ""},
    {"name": "Rare Curios", "notes": ""},
    {"name": "Fishing", "notes": ""},
    {"name": "Survival Mode", "notes": ""}
  ]
}
```

(The `dlc` entries are reformatted here. DLC names come as Nexus sends them, so an entity like `&amp;` can appear.)

| Field | Meaning |
|---|---|
| `name` | the mod's name |
| `legacy_requirements` | as GraphQL reports `legacyModRequirementsEnabled` |
| `total`, `offset`, `returned`, `next_offset` | paging: every Nexus and external requirement the mod has, where this call started, how many it returned, where to continue (`null` at the end) |
| `has_requirements` | `true` when the mod lists anything it needs: Nexus mods, external links or DLC |
| `nexus` | `mod_id`, `name`, `game_id`, `notes` of each required Nexus mod |
| `external` | `name`, `url`, `notes` of each external requirement |
| `dlc` | `name`, `notes` of each required DLC or Creation (not paged) |

### dependents

`dependents 266 --limit 2`:

```json
{
  "mod_id": 266,
  "game": "skyrimspecialedition",
  "name": "Unofficial Skyrim Special Edition Patch - USSEP",
  "total": 2536,
  "offset": 0,
  "returned": 2,
  "next_offset": 2,
  "dependents": [
    {"mod_id": 1094, "name": "Respectable Inventory -- Well-Stocked Alchemists", "game_id": 1704, "notes": null},
    {"mod_id": 1256, "name": "More Silver Weapons Special Edition", "game_id": 1704, "notes": null}
  ]
}
```

## More examples

### Every dependent, page by page, in PowerShell

```powershell
$offset = 0
$all = @()
do {
    $page = nexus-api-tool dependents 266 --limit 200 --offset $offset | ConvertFrom-Json
    $all += $page.dependents
    $offset = $page.next_offset
} while ($null -ne $offset)
$all.Count
```

Each page is up to 4 requests, paced at 1 per 3 seconds.

### Is my patch out of date with what it requires?

`check-updates <patch>` takes the patch's own requirements as the sources ([[check-updates]]).

## Exit codes

0 ok; 1 the request failed (no such mod); 2 bad arguments (`--limit` outside 1 to 200); 3 rate limited.

## See also
- [[check-updates]]: which required mods have a newer file than your patch
- [[mods]]: names and versions of the mods these lists name
- More tasks: [[I want to ...|I-Want-To]]
