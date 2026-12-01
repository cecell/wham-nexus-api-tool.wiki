# updated-since

What changed on Nexus since a date? Every mod of the game whose page was updated after it, oldest update first.

## What it does

`updated-since <date>` lists every mod of the game updated after the date, and at or before `--until <date>` when
given, oldest update first. "Updated" is Nexus's `updatedAt`: a new file, an edited page or a changed status all count.
It is the way to bring a local copy of Nexus data up to date without asking about every mod: run it with the time of
your last run, then look up only the mods it lists.

It uses GraphQL and needs no API key. It doesn't run from `--list`.

## Quick examples

```powershell
nexus-api-tool updated-since 2026-10-11
nexus-api-tool updated-since 2026-11-30T00:00:00 --until 2026-11-30T06:00:00 --game skyrim
nexus-api-tool updated-since 1796083200 --max-results 500
```

## Options

| Option | Meaning |
|---|---|
| `<date>` | the start, not included: mods updated **after** it |
| `--until <date>` | the end, included. Must be later than the start |
| `--max-results <n>` | stop after n mods, 1 to 1,000,000. Default 100,000 |
| `--game <domain\|number>` | another game ([[Concepts|Concepts#games]]) |
| `--interval <s>` | seconds between requests instead of the built-in pacing |

**Dates** are always UTC, in one of three forms:

| Form | Example | Means |
|---|---|---|
| a date | `2026-10-11` | midnight UTC at the start of that day |
| a date and time | `2026-10-11T10:04:39` | that second, UTC. A space instead of `T`, a trailing `Z` or a fraction of a second are fine |
| Unix seconds | `1796083200` | that second |

A time without seconds (`2026-10-11T10:04`) isn't accepted.

## Output

`updated-since 2026-11-30T00:00:00 --until 2026-11-30T01:00:00 --max-results 2`:

```json
{
  "game": "skyrimspecialedition",
  "since": "2026-11-30T00:00:00Z",
  "until": "2026-11-30T01:00:00Z",
  "total": 12,
  "returned": 2,
  "truncated": true,
  "note": "stopped at --max-results; raise it or narrow the dates with --until",
  "mods": [
    {
      "mod_id": 201162,
      "name": "Tabula Weather Look a CS Postprocessing and Real Weathers Remastered",
      "version": "1",
      "author": "Julio005",
      "uploader": "Julio005",
      "status": "published",
      "adult": false,
      "created": "2026-11-30T00:01:41Z",
      "updated": "2026-11-30T00:01:41Z"
    },
    ...
  ]
}
```

| Field | Meaning |
|---|---|
| `since`, `until` | the window, as UTC times (`until` is `null` without `--until`) |
| `total` | how many mods the API counted when the run started |
| `returned` | how many are listed. It can differ a little from `total` when mods are updated during the run |
| `truncated`, `note` | `true` with a note when `--max-results` stopped the list |
| `mods` | oldest update first: `mod_id`, `name`, `version`, `author`, `uploader`, `status`, `adult`, `created`, `updated` |

A mod appears only once. A mod created in the window has `created` inside it too (the first one
above is new; the second is an older mod that was updated).

## How it pages

One GraphQL request for the total, then one per 80 mods (the most the API returns in one page). The pages are cut by
time, not only by offset: each one starts at the last update time already seen, and mods already listed are dropped.
So a mod that is updated while the run pages can't push another one out of view.

So 1,000 updated mods take 14 requests, about 40 seconds at the pacing of 1 query per 3 seconds
([[Rate Limits and Usage|Rate-Limits-and-Usage]]). Use `--until` to cut a long window into smaller runs.

## More examples

### Keep a local copy up to date

Remember when you last ran it, and ask only for what changed since:

```powershell
$last = Get-Content last_run.txt                       # say 2026-11-29T06:00:00
$now  = (Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ss")
$r = nexus-api-tool updated-since $last --until $now | ConvertFrom-Json
$r.mods | Select-Object mod_id, name, version, updated
if ($LASTEXITCODE -eq 0) { Set-Content last_run.txt $now }
```

Using `--until` with the time the run started means the next run starts exactly where this one ended, and nothing is
missed or counted twice.

### Only the new mods of a day

```powershell
$r = nexus-api-tool updated-since 2026-11-30 --until 2026-12-01 | ConvertFrom-Json
$r.mods | Where-Object { $_.created -ge '2026-11-30' } | Select-Object mod_id, name, author
```

### Files of the mods that changed

```powershell
$r.mods.mod_id | Set-Content changed.txt
nexus-api-tool files --list changed.txt > changed_files.jsonl
```

## Exit codes

0 ok (also when nothing changed or the list was cut by `--max-results`); 1 the request failed; 2 bad arguments (no
date or a bad one, `--until` not later than the date, `--max-results` outside 1 to 1,000,000, `--list`); 3 rate limited.

## See also
- [[mods]]: details of the mods it lists
- [[check-updates]]: whether your patch is older than the mods it patches
- More tasks: [[I want to ...|I-Want-To]]
