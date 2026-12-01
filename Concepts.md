# Concepts

The few ideas every page uses: mod ids, file numbers, games, the three APIs, BBCode and file categories.

## What it does

Every command takes the same kinds of arguments and prints JSON the same way. This page explains them once.

## Mod ids

The mod id is the number in the mod page's address: `https://www.nexusmods.com/skyrimspecialedition/mods/266` is mod
`266` of the game `skyrimspecialedition`. A mod id is only unique within its game. Commands take the number only, not
the whole address.

## File numbers

A file number (`file_id`) is one file of a mod page, the number `files` and `archived-files` print for each file
([[files and contents|files-and-contents]]). `file-note`, `contents` and `dl-file` take a mod id and a file number;
`upload-file --replaces` takes one; `check-updates` takes one as `<mod>:<file#>`.

## Games

The game is a Nexus domain (`skyrim`, `skyrimspecialedition`, the word in the page's address) or a Nexus game number.
It comes from, in this order:

1. `--game <domain|number>` on the command;
2. the `NEXUS_GAME_ID` environment variable;
3. `skyrimspecialedition`.

A game number is turned into its domain with one GraphQL request, except 1704 (Skyrim Special Edition), which the
tool knows. A domain may hold letters, digits, `-` and `_`. The JSON output gives the game as a domain.

## The three APIs

| API | Key | Used for |
|---|---|---|
| v1 (REST) | yes | `desc`, `changelog`, `dl-file`, and `contents` when it falls back to the content preview |
| v3 (REST) | yes | everything that changes a mod page, and reading the description as BBCode (`save-desc`, `set-desc`, `upload-file`, the `desc-` commands) |
| GraphQL (v2) | no | file lists, file contents, requirements, dependents, a user's mods, `mods`, `check-updates`, `updated-since`, `search-files` |

v1 and v3 each allow 2,000 requests an hour and
20,000 a day per key; GraphQL publishes no limit ([[Rate Limits and Usage|Rate-Limits-and-Usage]]).

Only v1 offers `desc` and `changelog`, and it refuses unpublished mods. The GraphQL commands (`files`,
`archived-files`, `file-note`) also work on unpublished mods.

## BBCode and plain text

Nexus stores descriptions, changelogs and file notes as BBCode (`[b]bold[/b]`, `[url=...]`). `desc`, `changelog` and
`file-note` return that text as Nexus stores it, with the API's `<br />` line breaks and HTML entities (`&amp;`) turned
back into ordinary characters. That is what `save-desc` and `set-desc` round-trip. `--plain` returns readable text
instead ([[desc and changelog|desc-and-changelog#plain-text---plain]]).

## File categories

`files` groups a mod's files the way the page shows them: `main`, `update`, `optional`, `miscellaneous`, `old`.
`archived-files` gives the other two: `archived` and `removed`. A category Nexus adds later would come out as
`category_<number>`. Within a category the newest file comes first.

## Output

Every command prints one JSON object on stdout, in UTF-8, indented by two spaces. `--list` prints one compact object
per line instead ([[List Mode|List-Mode]]). Errors go to stderr as `error: <message>` in plain words, and the exit code
says what happened ([[Exit Codes|Exit-Codes]]).

## See also
- [[Glossary]]: short definitions
- [[Command Index|Command-Index]]
- More tasks: [[I want to ...|I-Want-To]]
