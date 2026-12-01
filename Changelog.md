# Changelog

User-facing changes per release. Downloads: the [releases page](https://github.com/cecell/wham-nexus-api-tool/releases)
and the [Nexus Mods page](https://www.nexusmods.com/skyrimspecialedition/mods/198793); the release notes are in the
repository's `release_notes` folder.

## 0.5.2

New commands:

- **`updated-since <date>`**: every mod of the game updated after a date (and up to `--until`), oldest update first.
  A date is `2026-10-11`, `2026-10-11T10:04:39` (UTC) or Unix seconds. Paged by time, so a mod updated during the run
  can't hide another one ([[updated-since]]).
- **`search-files`**: every archive file on Nexus with an extension (`--ext .esp`) or a whole file name
  (`--name AHZmoreHUD.esp`), optionally in a range of mods (`--mod-range A-B`). 1,000 results by default, at most
  10,000 (`--max-results`) ([[search-files]]).
- **`mods`**: name, author, uploader, version, status and more for many mods, one GraphQL request per 50; `--list`
  takes every id in a file in one batched run ([[mods]]).
- **`check-updates`**: which source mods have a file newer than your patch, with each newer file's changelog; exit code
  4 when something is newer ([[check-updates]]).
- **Description projects**: a page kept as BBCode sections with templates and partials: `settings`, `desc-templates`,
  `desc-init`, `desc-new`, `desc-set`, `desc-build`, `desc-diff`, `desc-pull`, `desc-push`, `desc-split`
  ([[Description Projects|Description-Projects]]).

Changed:

- **`upload-file`**: a step that fails after the upload says how far it got (`uploaded`), so it isn't run again by
  mistake.
- **Options**: a value-taking option no longer swallows the next `--option`; `--option=<value>` passes a value that
  starts with `--`.
- **`--list`**: a bad line (a header, a wrong value) fails only that line, and the run goes on.
- Commands that don't run from `--list` no longer say they change a mod page unless they do.

## 0.5.1

- **`--plain`** on `desc`, `changelog` and `file-note`: readable text instead of the stored BBCode. Links become
  `text (url)`, list items `- item`; images are dropped, videos become `[video: url]`, invisible characters are
  removed and runs of blank lines collapse to one.

## 0.5.0

- **`--list <file>`**: runs a read or download command once per line of a file, one JSON object per line. A rate limit
  stops the run so it can be resumed.
- **`contents <mod> <file#>`**: the files inside one archive, with its plugins, BSAs and `single_plugin`.
- **`--usage`** (also `--rate`, `--rates`, `--limits`, `--limit` alone): requests of the last hour by API and what
  Nexus Mods says is left.
- **Pacing**: queries 1 per 3 seconds, downloads 1 per 4, uploads 1 per 31, also across runs; `--interval` overrides it.
- **`dl-file`**: `--skip-existing`, `--max-size`, and the saved file name in the output.
- **`reqs`**: `has_requirements`.
- **`NEXUS_GAME_ID`** sets the default game.
- **`--help`** names the API each command uses; `--help --verbose` shows the calls per command.
- **Errors** in plain words; a rate limit is exit code 3 with who refused and `retry_after`.

## 0.4.0

First release:

- **`desc`, `changelog`, `files`, `archived-files`, `file-note`**: a mod page's description, changelog and file lists
  as JSON.
- **`reqs`, `dependents`, `list-mods`**: what a mod requires, what requires it, and a user's mods, 50 at a time.
- **`dl-file`**: downloads one file (needs a Premium account).
- **`save-desc`, `set-desc`**: saves a description page as BBCode, or replaces it from a BBCode file after backing it
  up.
- **`upload-file`**: uploads an archive as a new file or a new version of one.

## See also
- [[Installation]] · [[Building from Source|Building-from-Source]]
