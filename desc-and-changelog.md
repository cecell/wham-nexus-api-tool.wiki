# desc and changelog

A mod's name, author, version, summary and description, and its changelog per version.

## What it does

- `desc <mod>` prints the mod's `name`, `author`, `uploader`, `version`, `status`, `updated`, `summary` and
  `description`.
- `changelog <mod>` prints the changelog, one entry per version, each with its lines.

Both use the v1 API, so they need your API key and make one request. v1 refuses unpublished mods, so these two don't
work on them (`files` does). The text is BBCode as Nexus stores it; `--plain` gives readable text.

## Quick examples

```powershell
nexus-api-tool desc 266
nexus-api-tool desc 266 --plain
nexus-api-tool changelog 266 --plain
nexus-api-tool desc 12345 --game skyrim
```

## Options

| Option | Meaning |
|---|---|
| `<mod>` | the mod id |
| `--plain` | readable text instead of BBCode |
| `--game <domain\|number>` | another game ([[Concepts|Concepts#games]]) |
| `--list <file>` | one run per line of a file ([[List Mode|List-Mode]]) |
| `--interval <s>` | seconds between requests instead of the built-in pacing |

## Output

`desc 266 --plain`, trimmed:

```json
{
  "mod_id": 266,
  "game": "skyrimspecialedition",
  "name": "Unofficial Skyrim Special Edition Patch - USSEP",
  "author": "The Unofficial Patch Project Team",
  "uploader": "Arthmoor",
  "version": "4.3.9c",
  "status": "published",
  "updated": "2026-09-05T22:22:09.000+00:00",
  "summary": "A comprehensive bugfixing mod for ...",
  "description": "Requires Skyrim Special Edition 1.7.99 or greater.\n\n..."
}
```

| Field | Meaning |
|---|---|
| `name`, `author`, `version` | as the page shows them |
| `uploader` | the account that uploaded the mod |
| `status` | as Nexus gives it (`published`...) |
| `updated` | when the mod was last updated |
| `summary`, `description` | the page's text: BBCode, or readable text with `--plain` |

`changelog`:

```json
{
  "mod_id": 266,
  "game": "skyrimspecialedition",
  "changelog": [
    {"version": "4.3.9c", "entries": ["...", "..."]}
  ]
}
```

Each `entries` item is one line of that version's changelog.

## Plain text: `--plain`

Without `--plain` the text is BBCode, with the API's `<br />` line breaks and HTML entities turned back into ordinary
characters. That is the text `save-desc` and `set-desc` round-trip. `--plain` (on `desc`, `changelog` and
`file-note`) makes it readable:

- links become `text (url)`, list items `- item`;
- headings and spoiler titles go on their own lines;
- images are dropped, videos become `[video: url]`;
- byte-order marks and zero-width characters are removed, and runs of blank lines collapse to one.

Only known BBCode tag names count as tags, so bracketed text that isn't one (`[WIP]`, `[SSE]`) stays.

## More examples

### The description as a BBCode file to edit

`desc` prints JSON. To get the page as a text file you can edit and send back, use `save-desc`
([[Changing a Description|Changing-a-Description]]):

```powershell
nexus-api-tool save-desc 266 --dest page.bbcode
```

### Many mods' names and versions at once

`desc` makes one v1 request per mod. For names, authors, versions and summaries of many mods, `mods` makes one
GraphQL request per 50 ([[mods]]):

```powershell
nexus-api-tool mods 266,12604,3863
```

### Every changelog of a list of mods

```powershell
nexus-api-tool changelog --list mod_ids.txt --plain > changelogs.jsonl
```

## Exit codes

0 ok; 1 the request failed (an unknown mod, an unpublished mod, a refused key; the reason is printed); 2 bad arguments;
3 rate limited. See [[Exit Codes|Exit-Codes]].

## See also
- [[files and contents|files-and-contents]]: the files of a mod and their notes
- [[mods]]: many mods in one request
- [[Command Index|Command-Index]]
- More tasks: [[I want to ...|I-Want-To]]
