# list-mods

The mods a user uploaded for the game, newest first.

## What it does

`list-mods <user>` looks the user up by name, then lists the mods that account uploaded for the game (Skyrim Special
Edition unless `--game` or `NEXUS_GAME_ID` says otherwise), newest first. It uses GraphQL and needs no API key: one
request for the user and one per 50 mods. Like `reqs` and `dependents`, one call returns 50 entries by default and at
most 200; continue with `--offset <next_offset>`.

## Quick examples

```powershell
nexus-api-tool list-mods SomeAuthor
nexus-api-tool list-mods SomeAuthor --limit 200
nexus-api-tool list-mods SomeAuthor --game skyrim
```

## Options

| Option | Meaning |
|---|---|
| `<user>` | the user name, as on their profile |
| `--limit <n>` | mods to return, 1 to 200 (default 50) |
| `--offset <n>` | mods to skip (default 0) |
| `--game <domain\|number>` | another game |
| `--list <file>` | one run per line, each line a user name ([[List Mode|List-Mode]]) |

## Output

```json
{
  "user": "SomeAuthor",
  "member_id": 1234567,
  "game": "skyrimspecialedition",
  "total": 12,
  "offset": 0,
  "returned": 12,
  "next_offset": null,
  "mods": [
    {"mod_id": 12345, "name": "...", "version": "1.2", "author": "...", "status": "published", "adult": false,
     "created": "...", "updated": "...", "downloads": 1000, "endorsements": 100}
  ]
}
```

(A shape sketch with made-up values.)

| Field | Meaning |
|---|---|
| `user`, `member_id` | the account found |
| `total`, `offset`, `returned`, `next_offset` | paging, as for `reqs` and `dependents` |
| `mods` | each mod's `mod_id`, `name`, `version`, `author`, `status`, `adult`, `created`, `updated`, `downloads`, `endorsements` |

A name no account has is an error ("no Nexus user is called ..."), exit code 1.

## More examples

### Names and versions of several users' mods

```powershell
nexus-api-tool list-mods --list authors.txt > authors_mods.jsonl
```

`authors.txt` holds one user name per line.

## Exit codes

0 ok; 1 no such user, or the request failed; 2 bad arguments; 3 rate limited.

## See also
- [[mods]]: details of many mods by id
- [[reqs and dependents|reqs-and-dependents]]
- More tasks: [[I want to ...|I-Want-To]]
