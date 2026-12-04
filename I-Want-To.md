# I want to ...

Find your goal, run the command, follow the link for options and examples. `<mod>` is the number in the mod page's
address, `<file#>` a file number from `files` ([[Concepts]]). The game is Skyrim Special Edition unless you add
`--game <domain>` or set `NEXUS_GAME_ID`.

## Contents

- [A. Get started](#a-get-started)
- [B. Read a mod page](#b-read-a-mod-page)
- [C. Files, archives and downloads](#c-files-archives-and-downloads)
- [D. Requirements and dependents](#d-requirements-and-dependents)
- [E. Many mods at once](#e-many-mods-at-once)
- [F. Is my patch out of date?](#f-is-my-patch-out-of-date)
- [G. What changed on Nexus?](#g-what-changed-on-nexus)
- [H. Which mods ship a file?](#h-which-mods-ship-a-file)
- [I. Change a description page](#i-change-a-description-page)
- [J. Keep a description as sections](#j-keep-a-description-as-sections)
- [K. Upload a file](#k-upload-a-file)
- [L. Limits and usage](#l-limits-and-usage)
- [M. Scripting](#m-scripting)

## A. Get started

- **Download it** — [Releases](https://github.com/cecell/wham-nexus-api-tool/releases) or the [Nexus page](https://www.nexusmods.com/skyrimspecialedition/mods/198793) → [[Installation]]
- **Use it on Linux or a Steam Deck** — `nexus-api-tool-<version>-linux-x86_64.tar.gz` → [[Linux and SteamOS|Linux]]
- **Put it on PATH** — `$env:Path += ";C:\tools\nexus-api-tool"` → [[Installation|Installation#put-it-on-path]]
- **Set my API key** — `setx NEXUS_API_KEY "your key"` → [[Installation|Installation#set-your-api-key]]
- **Know which commands need the key** — → [[Installation|Installation#set-your-api-key]]
- **Work on another game for one command** — `--game skyrim` → [[Concepts|Concepts#games]]
- **Change the default game** — `setx NEXUS_GAME_ID "skyrim"` → [[Installation|Installation#choose-the-game]]
- **Check that it works and which version I have** — `nexus-api-tool --version` → [[Installation|Installation#check-that-it-works]]
- **See every command** — `nexus-api-tool --help` → [[Command Index|Command-Index]]
- **Try it in ten minutes** — → [[Quick Start|Quick-Start]]

## B. Read a mod page

- **Read a mod's description** — `nexus-api-tool desc <mod>` → [[desc and changelog|desc-and-changelog]]
- **... as readable text, not BBCode** — `nexus-api-tool desc <mod> --plain` → [[desc and changelog|desc-and-changelog#plain-text---plain]]
- **Read a mod's changelog** — `nexus-api-tool changelog <mod> --plain` → [[desc and changelog|desc-and-changelog]]
- **See a mod's name, author, version and status** — `nexus-api-tool desc <mod>`, or `nexus-api-tool mods <mod>` without a key → [[desc and changelog|desc-and-changelog]] / [[mods]]
- **See when a mod was last updated** — `nexus-api-tool mods <mod>` → `updated` → [[mods]]
- **Read the note on one file** — `nexus-api-tool file-note <mod> <file#> --plain` → [[files and contents|files-and-contents#file-note]]
- **Save the description as a BBCode file** — `nexus-api-tool save-desc <mod> --dest page.bbcode` → [[Changing a Description|Changing-a-Description#save-desc]]
- **Read my own unpublished mod** — `files`, `archived-files`, `file-note` (GraphQL) and `save-desc` work; `desc` and `changelog` don't → [[Troubleshooting|Troubleshooting#desc-or-changelog-fails-on-my-own-unpublished-mod]]

## C. Files, archives and downloads

- **List a mod's files** — `nexus-api-tool files <mod>` → [[files and contents|files-and-contents]]
- **See archived files (and removed ones)** — `nexus-api-tool archived-files <mod>` → [[files and contents|files-and-contents#files-and-archived-files]]
- **Find the newest main file's number** — `(nexus-api-tool files <mod> | ConvertFrom-Json).categories.main[0].file_id` → [[files and contents|files-and-contents#the-newest-main-files-number-in-powershell]]
- **See what is inside an archive before downloading it** — `nexus-api-tool contents <mod> <file#>` → [[files and contents|files-and-contents#contents]]
- **List the plugins and BSAs in an archive** — `contents` → `plugins`, `bsa_archives` → [[files and contents|files-and-contents#contents]]
- **Know whether an archive holds exactly one plugin** — `contents` → `single_plugin` → [[files and contents|files-and-contents#contents]]
- **Download a file (Premium)** — `nexus-api-tool dl-file <mod> <file#> --dest D:\Downloads\` → [[dl-file]]
- **... under a name I choose** — `--dest "D:\Downloads\USSEP.7z"` → [[dl-file|dl-file#options]]
- **... replacing a file that is already there** — `--force` → [[dl-file|dl-file#options]]
- **Download a list, skipping what I have and big files** — `nexus-api-tool dl-file --list files.txt --dest D:\Downloads\ --skip-existing --max-size 200MB` → [[dl-file|dl-file#download-a-list-skipping-what-you-have-and-anything-over-200-mb]]

## D. Requirements and dependents

- **Find what a mod requires (mods, external links, DLC)** — `nexus-api-tool reqs <mod>` → [[reqs and dependents|reqs-and-dependents#reqs]]
- **Know in one word whether it requires anything** — `reqs` → `has_requirements` → [[reqs and dependents|reqs-and-dependents#reqs]]
- **Find which mods require mine** — `nexus-api-tool dependents <mod>` → [[reqs and dependents|reqs-and-dependents#dependents]]
- **Count them** — `dependents <mod> --limit 1` → `total` → [[reqs and dependents|reqs-and-dependents#dependents]]
- **Get more than 50 entries, or the next page** — `--limit 200`, then `--offset <next_offset>` → [[reqs and dependents|reqs-and-dependents]]
- **Get every dependent of a big mod** — loop on `next_offset` → [[reqs and dependents|reqs-and-dependents#every-dependent-page-by-page-in-powershell]]
- **Check the requirements of many mods** — `nexus-api-tool reqs --list mods.txt` → [[List Mode|List-Mode]]

## E. Many mods at once

- **List a user's mods** — `nexus-api-tool list-mods <user>` → [[list-mods]]
- **... for another game, or more than 50** — `--game skyrim`, `--limit 200` → [[list-mods|list-mods#options]]
- **Look up many mods at once (name, author, version, status)** — `nexus-api-tool mods 266,12604,3863` → [[mods]]
- **... from a file of mod ids** — `nexus-api-tool mods --list mod_ids.txt` → [[mods|mods#a-list-file]]
- **Find which ids don't exist (or are hidden from GraphQL)** — `mods` → `not_found` → [[mods|mods#output]]
- **Run any read command over a list** — `nexus-api-tool <command> --list items.txt` → [[List Mode|List-Mode]]
- **Know what a list file may look like (commas, quotes, comments)** — → [[List Mode|List-Mode#the-file]]
- **Find which items of a list failed** — the `ok: false` lines → [[List Mode|List-Mode#more-examples]]
- **Resume a list a rate limit stopped** — start again from the line it names → [[List Mode|List-Mode#failures-and-rate-limits]]

## F. Is my patch out of date?

- **Check my patch against the mods it requires** — `nexus-api-tool check-updates <patch>` → [[check-updates]]
- **... against one file of my patch** — `nexus-api-tool check-updates <patch>:<file#>` → [[check-updates]]
- **... for my own list of source and patch pairs** — `nexus-api-tool check-updates --pairs pairs.txt` → [[check-updates|check-updates#the-pairs-file]]
- **See the changelog of each newer source file** — `check-updates` → `newer_files[].changelog` → [[check-updates|check-updates#output]]
- **Use it in a script** — exit code 4 means "a source is newer", not a failure → [[check-updates|check-updates#exit-codes]]

## G. What changed on Nexus?

- **Find mods updated since a date** — `nexus-api-tool updated-since 2026-10-11` → [[updated-since]]
- **... in a window of time** — `nexus-api-tool updated-since 2026-11-30T00:00:00 --until 2026-11-30T06:00:00` → [[updated-since|updated-since#options]]
- **... from Unix seconds** — `nexus-api-tool updated-since 1796083200` → [[updated-since|updated-since#options]]
- **Keep a local copy of Nexus data up to date** — remember the last run, `updated-since <last> --until <now>` → [[updated-since|updated-since#keep-a-local-copy-up-to-date]]
- **Find only the new mods of a day** — `updated-since` → `created` → [[updated-since|updated-since#only-the-new-mods-of-a-day]]
- **Find the newest mods of one author** — `nexus-api-tool list-mods <user>` (newest first) → [[list-mods]]

## H. Which mods ship a file?

- **Find which mods ship a given plugin** — `nexus-api-tool search-files --name AHZmoreHUD.esp` (the whole name, no wildcards) → [[search-files]]
- **... keeping only exact name matches** — filter `path` → [[search-files|search-files#output]]
- **... more than 1,000 results** — `--max-results 5000` (at most 10,000) → [[search-files|search-files#options]]
- **List every plugin in one mod's archives** — `nexus-api-tool search-files --ext .esp --mod-range 12688-12688` → [[search-files|search-files#every-plugin-in-one-mods-archives]]
- **Search a range of mods for an extension** — `nexus-api-tool search-files --ext .esl --mod-range 190000-199999` → [[search-files]]
- **See everything else in an archive that was found** — `nexus-api-tool contents <mod> <file_id>` → [[files and contents|files-and-contents#contents]]

## I. Change a description page

- **Replace my description safely** — `save-desc`, edit, `set-desc --dry-run`, then `set-desc` → [[Changing a Description|Changing-a-Description]]
- **Try it first without changing anything** — `nexus-api-tool set-desc <mod> --file page.bbcode --dry-run` → [[Changing a Description|Changing-a-Description#set-desc]]
- **Put the backups somewhere else** — `--backup-dir <folder>` → [[Changing a Description|Changing-a-Description#set-desc]]
- **Restore a page from its backup** — `nexus-api-tool set-desc <mod> --file <backup>.bbcode` → [[Changing a Description|Changing-a-Description#restore-a-page-from-its-backup]]
- **Send text with HTML in it anyway** — `--allow-html` → [[Changing a Description|Changing-a-Description#set-desc]]
- **Save the pages of all my mods** — `nexus-api-tool save-desc --list my_mods.txt --dest D:\Pages\` → [[Changing a Description|Changing-a-Description#save-the-pages-of-all-your-mods]]

## J. Keep a description as sections

- **Set the projects folder** — `nexus-api-tool settings --projects-root D:\Modding\Descriptions` → [[Description Projects|Description-Projects#where-they-live]]
- **Start a project from the live page** — `nexus-api-tool desc-init <mod>` → [[Description Projects|Description-Projects#desc-init]]
- **Start a project from a template** — `nexus-api-tool desc-new <mod> --template standard` → [[Description Projects|Description-Projects#desc-new]]
- **List my templates** — `nexus-api-tool desc-templates` → [[Description Projects|Description-Projects#templates]]
- **Mark sections in a page** — `[url=#nat-s-<id>][/url]` at the start of the heading line → [[Description Projects|Description-Projects#section-markers]]
- **Replace one section** — `nexus-api-tool desc-set <mod> intro.install --file install.bbcode` → [[Description Projects|Description-Projects#desc-set]]
- **Build the page and check it** — `nexus-api-tool desc-build <mod>` → [[Description Projects|Description-Projects#desc-build]]
- **See what differs from the live page** — `nexus-api-tool desc-diff <mod>` → [[Description Projects|Description-Projects#desc-diff]]
- **Take in changes made on the site** — `nexus-api-tool desc-pull <mod> --write` → [[Description Projects|Description-Projects#desc-pull]]
- **Push the page** — `nexus-api-tool desc-push <mod> --dry-run`, then without → [[Description Projects|Description-Projects#desc-push]]
- **See how a saved page splits into sections** — `nexus-api-tool desc-split --file page.bbcode` → [[Description Projects|Description-Projects#desc-split]]

## K. Upload a file

- **Upload a file as a new file** — `nexus-api-tool upload-file <mod> --file "My Mod 1.2.7z" --name "My Mod" --file-version 1.2` → [[Uploading Files|Uploading-Files]]
- **Check an upload without sending it** — `... --dry-run` → [[Uploading Files|Uploading-Files]]
- **Upload a new version of an existing file (archiving the old one)** — `... --replaces <file#>` → [[Uploading Files|Uploading-Files#options]]
- **Add a changelog entry, a note, or set the mod's version** — `--changelog "..."`, `--note "..."`, `--set-mod-version` → [[Uploading Files|Uploading-Files#options]]
- **Know what to do when an upload failed halfway** — read `uploaded` → [[Uploading Files|Uploading-Files#if-a-step-fails]]

## L. Limits and usage

- **Check my API usage and what is left of the limits** — `nexus-api-tool --usage` → [[Rate Limits and Usage|Rate-Limits-and-Usage#the-usage-report]]
- **... by command, or over a day** — `nexus-api-tool --usage --verbose --per d` → [[Rate Limits and Usage|Rate-Limits-and-Usage#options]]
- **See how many requests each command makes** — `nexus-api-tool --help --verbose` → [[Rate Limits and Usage|Rate-Limits-and-Usage#calls-per-command]]
- **Know the rate limits** — 2,000 an hour and 20,000 a day for v1 and v3 each; GraphQL has none published → [[Rate Limits and Usage|Rate-Limits-and-Usage]]
- **Stay within the limits on a big job** — prefer GraphQL commands (`mods`, `files`) over v1 (`desc`) → [[Rate Limits and Usage|Rate-Limits-and-Usage#staying-within-the-limits]]
- **Slow down or speed up the pacing** — `--interval <seconds>` → [[Rate Limits and Usage|Rate-Limits-and-Usage#options]]
- **Know what to do after exit code 3** — wait `retry_after` seconds → [[Rate Limits and Usage|Rate-Limits-and-Usage#when-a-limit-is-hit]]
- **Find the usage log** — `nexus-api-tool-usage.jsonl` beside the exe → [[Rate Limits and Usage|Rate-Limits-and-Usage#the-files-behind-it]]

## M. Scripting

- **Read the output in PowerShell** — `nexus-api-tool files <mod> | ConvertFrom-Json` → [[Scripting with JSON|Scripting-with-JSON#powershell]]
- **Filter it with jq** — `nexus-api-tool files <mod> | jq ...` → [[Scripting with JSON|Scripting-with-JSON#git-bash-with-jq]]
- **Call it from Python** — `subprocess.run([...])` + `json.loads` → [[Scripting with JSON|Scripting-with-JSON#python]]
- **Check success in a script** — exit codes 0 / 1 / 2 / 3 / 4 → [[Exit Codes|Exit-Codes]]
- **Fix accented letters in PowerShell** — `[Console]::OutputEncoding = [Text.Encoding]::UTF8` → [[Scripting with JSON|Scripting-with-JSON#accented-text-in-powershell]]
- **Pass a value that starts with `--`** — `--note=--value` → [[Command Index|Command-Index#options-per-command]]
- **Fix a problem** — → [[Troubleshooting and FAQ|Troubleshooting]]
