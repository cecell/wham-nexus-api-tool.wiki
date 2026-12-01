# mods

Name, author, uploader, version, status and more for many mods at once, one request per 50 mods.

## What it does

`mods <mod>[,<mod>...]` looks up many mods of one game in one GraphQL request per 50 (`legacyModsByDomain`), instead
of one v1 request per mod with `desc`. It needs no API key. Ids come out in the order asked; repeats are dropped.

Every request passes the number of ids as `count`: without it the API returns only its default page of 20 and drops
the rest without saying so. If a response still says it holds more mods than it returned, the run stops with exit
code 1 rather than report a short list.

## Quick examples

```powershell
nexus-api-tool mods 266,12604,3863
nexus-api-tool mods --list mod_ids.txt
```

## Options

| Option | Meaning |
|---|---|
| `<mod>[,<mod>...]` | mod ids, separated by commas (or given as separate arguments) |
| `--list <file>` | every id in the file, in one batched run |
| `--game <domain\|number>` | another game (all ids are of one game) |

## Output

```json
{
  "game": "skyrimspecialedition",
  "requested": 3,
  "returned": 2,
  "not_found": [99999999],
  "mods": [
    {"mod_id": 266, "name": "...", "author": "...", "uploader": "...", "uploader_id": 123, "version": "...",
     "status": "published", "adult": false, "created": "...", "updated": "...", "summary": "..."}
  ]
}
```

(A shape sketch: `mods 266,12604,99999999`, where the last id doesn't exist.)

| Field | Meaning |
|---|---|
| `requested` | distinct ids asked for |
| `returned` | mods found |
| `not_found` | ids GraphQL didn't return: a wrong id, a mod of another game, or a mod GraphQL won't show. It doesn't change the exit code |
| `invalid` | `--list` only: values that aren't mod ids, each with its `line`, `value` and `error` |
| `mods` | in the order asked: `mod_id`, `name`, `author`, `uploader`, `uploader_id`, `version`, `status` (`published`, `hidden`, `removed`... as Nexus gives it), `adult`, `created`, `updated`, `summary` |

The API has no language field for a mod, so there is none here.

## A list file

`--list <file>` takes every id in the file (spaces, commas or lines between them, `#` comments) and still makes one
request per 50. Unlike other commands' `--list`, it prints **one object for the whole file**, not one per line. A value
that isn't a mod id (a header line, say) is listed under `invalid` with its line, the other ids are still looked up,
and the exit code is 1.

```text
# mod_ids.txt
266
12604, 3863
```

## Exit codes

0 ok (also with `not_found` entries); 1 the request failed, a batch came back short, or `--list` had invalid values;
2 bad arguments (a value that isn't a mod id on the command line); 3 rate limited.

## See also
- [[desc and changelog|desc-and-changelog]]: one mod's full description
- [[List Mode|List-Mode]]: how other commands read list files
- More tasks: [[I want to ...|I-Want-To]]
