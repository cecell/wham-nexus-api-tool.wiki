# Command Index

Every command and option of nexus-api-tool, one line each, with the page that explains it.

## What it does

The tables follow the help text (`nexus-api-tool --help`) and the source of 0.5.2. Where a page has the details, the
command links to it. Tasks instead of commands: [[I want to ...|I-Want-To]].

```text
nexus-api-tool <command> <mod id> [arguments] [options]
nexus-api-tool <command> --list <file> [options]
nexus-api-tool --usage [--verbose] [--per s|m|h|d]
nexus-api-tool --help [--verbose]
nexus-api-tool --version
```

## Read a mod page

| Command | Returns | API | Page |
|---|---|---|---|
| `desc <mod>` | name, author, uploader, version, status, updated, summary, description | v1 | [[desc-and-changelog]] |
| `changelog <mod>` | the changelog, per version | v1 | [[desc-and-changelog]] |
| `files <mod>` | every non-archived file, grouped into `main`, `update`, `optional`, `miscellaneous`, `old` | GraphQL | [[files-and-contents]] |
| `archived-files <mod>` | the same for `archived` and `removed` files | GraphQL | [[files-and-contents]] |
| `file-note <mod> <file#>` | the note on one file | GraphQL | [[files-and-contents]] |
| `contents <mod> <file#>` | the files inside one archive, its plugins, BSAs and `single_plugin` | GraphQL (v1 + content preview if not indexed) | [[files-and-contents]] |
| `dl-file <mod> <file#> --dest <path>` | downloads the file (needs Premium) | v1 + the download | [[dl-file]] |
| `reqs <mod>` | the mods, external links and DLC this mod requires, and `has_requirements` | GraphQL | [[reqs-and-dependents]] |
| `dependents <mod>` | the mods that require this mod | GraphQL | [[reqs-and-dependents]] |

## Many mods

| Command | Returns | API | Page |
|---|---|---|---|
| `list-mods <user>` | the mods a user uploaded for the game, newest first | GraphQL | [[list-mods]] |
| `mods <mod>[,<mod>...]` | name, author, uploader, version, status and more for many mods, 50 per request | GraphQL | [[mods]] |
| `check-updates <patch>[:<file#>]` | which mods the patch requires have a file newer than the patch | GraphQL | [[check-updates]] |
| `check-updates --pairs <file>` | the same for the pairs in a file | GraphQL | [[check-updates]] |

## Across Nexus

| Command | Returns | API | Page |
|---|---|---|---|
| `updated-since <date> [--until <date>]` | every mod of the game updated after the date, oldest update first | GraphQL | [[updated-since]] |
| `search-files --name <file name>` / `--ext <ext>` | every archive file with that file name or extension, in a range of mods | GraphQL | [[search-files]] |

## Change a mod page

| Command | Does | API | Page |
|---|---|---|---|
| `save-desc <mod> --dest <path>` | saves the description page as a BBCode text file | v3 | [[Changing-a-Description]] |
| `set-desc <mod> --file <path>` | **replaces** the description page with a BBCode text file, after a backup | v3 | [[Changing-a-Description]] |
| `upload-file <mod> --file <path> --name <label> --file-version <v>` | uploads an archive | v3 + an upload Cloudflare limits | [[Uploading-Files]] |

## Description projects

| Command | Does | API | Page |
|---|---|---|---|
| `settings [--projects-root <folder>]` | show or set the projects folder | local | [[Description-Projects]] |
| `desc-templates` | list the templates | local | [[Description-Projects]] |
| `desc-init <mod>` | start a project from the page (or `--from-file`) | v3 | [[Description-Projects]] |
| `desc-new <mod> --template <name>` | start a project from a template | v3 | [[Description-Projects]] |
| `desc-set <mod> <part> --file <f>` | replace one part's text (or `--text`) | local | [[Description-Projects]] |
| `desc-build <mod>` | assemble and check the page | local | [[Description-Projects]] |
| `desc-diff <mod>` | which parts differ from the page | v3 | [[Description-Projects]] |
| `desc-pull <mod> [--write]` | what changed on the page; `--write` takes it in | v3 | [[Description-Projects]] |
| `desc-push <mod>` | build and **replace** the page | v3 | [[Description-Projects]] |
| `desc-split --file <f>` | how a saved page splits into parts | local | [[Description-Projects]] |

## Reports and help

| Command | Does | Page |
|---|---|---|
| `--usage` (also `--rate`, `--rates`, `--limits`, `--limit` alone) | requests made, and what is left of the API limits | [[Rate-Limits-and-Usage]] |
| `--help`, `-h`, `help` | the help text | [[Installation]] |
| `--help --verbose` | the calls each command makes, and how many runs the limits allow | [[Rate-Limits-and-Usage]] |
| `--version` | `nexus-api-tool <version>` | [[Installation]] |

## Options per command

| Option | Commands | Meaning |
|---|---|---|
| `--game <domain\|id>` | every command | the game; default `NEXUS_GAME_ID`, else `skyrimspecialedition` ([[Concepts|Concepts#games]]) |
| `--interval <s>` | every command | seconds between two requests of the same kind, 0 to 3600, instead of the built-in pacing |
| `--list <file>` | `desc`, `changelog`, `files`, `archived-files`, `file-note`, `contents`, `dl-file`, `reqs`, `dependents`, `list-mods`, `save-desc`; `mods` (one batched run) | one run per line of a file ([[List-Mode]]) |
| `--plain` | `desc`, `changelog`, `file-note` | readable text instead of BBCode |
| `--limit <n>`, `--offset <n>` | `reqs`, `dependents`, `list-mods` | entries to return (1 to 200, default 50) and to skip |
| `--dest <path>` | `dl-file`, `save-desc` | where to save: a folder or a file name |
| `--force` | `dl-file`, `save-desc` | replace an existing file |
| `--skip-existing`, `--max-size <size>` | `dl-file` | leave an existing file; skip bigger files |
| `--pairs <file>` | `check-updates` | the pairs from a file |
| `--until <date>` | `updated-since` | the end of the window (included) |
| `--max-results <n>` | `updated-since`, `search-files` | stop after n results: 1 to 1,000,000 (default 100,000) for `updated-since`, 1 to 10,000 (default 1,000) for `search-files` |
| `--name <file name>`, `--ext <ext>` | `search-files` | a whole file name (no wildcards) or an extension; at least one |
| `--mod-range A-B` | `search-files` | only mods A to B (default every mod) |
| `--file <path>` | `set-desc`, `upload-file` | the input file |
| `--backup-dir <folder>` | `set-desc` | where the backups go |
| `--dry-run` | `set-desc`, `upload-file`, `desc-push` | check (and back up); change nothing |
| `--allow-html` | `set-desc`, `upload-file`, `desc-build`, `desc-diff`, `desc-push` | let HTML tags and entities through |
| `--name`, `--file-version`, `--replaces`, `--category`, `--note`, `--changelog`, `--set-mod-version` | `upload-file` | see [[Uploading-Files]] (here `--name` is the file's label on the page) |
| `--root <folder>` | `desc-templates`, `desc-init`, `desc-new`, `desc-set`, `desc-build`, `desc-diff`, `desc-pull`, `desc-push` | another projects folder |
| `--projects-root <folder>` | `settings` | set the projects folder |
| `--from-file <f>` | `desc-init` | start from a saved page |
| `--template <name>`, `--offline` | `desc-new` | the template; don't fill variables from the page |
| `--file <f>`, `--text <text>` | `desc-set` | the new text |
| `--out <file>` | `desc-build` | write the page there |
| `--write` | `desc-pull` | take the site's changes in |
| `--force` | `desc-init`, `desc-new`, `desc-pull`, `desc-push` | replace a project; overwrite templated parts; replace the site's edits |
| `--file <f>` | `desc-split` | the saved page |
| `--verbose`, `--per s\|m\|h\|d` | `--usage`, `--help` | breakdown by command; the window |

An option that doesn't apply to the command is refused (exit code 2). An option that takes a value refuses an empty
value and one that starts with `--`, so a forgotten value can't swallow the next option (say `--dry-run`). Write
`--option=<value>` for a value that starts with `--`.

**Environment variables:** `NEXUS_API_KEY` (your API key), `NEXUS_GAME_ID` (the default game),
`NEXUS_API_TOOL_DATA_DIR` (the folder of the log, state and settings files).

## Exit codes

`0` ok, `1` the request failed, `2` bad arguments, `3` rate limited, `4` only from `check-updates`: a source mod has a
file newer than the patch. See [[Output and Exit Codes|Exit-Codes]].

## See also
- [[I want to ...|I-Want-To]]: the same by task
- [[Installation]] · [[Concepts]]
