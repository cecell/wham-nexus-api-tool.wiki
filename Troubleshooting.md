# Troubleshooting and FAQ

Common problems and their one-line fixes.

## What it does

Each entry: what you see, why, and what to do. The messages are the tool's own, on stderr after `error:`.

## Double-clicking nexus-api-tool.exe only flashes a window

It's a command-line program. Open PowerShell (or Command Prompt) in its folder and run `.\nexus-api-tool.exe --help`,
or put the folder on PATH ([[Installation]]).

## "no API key: set the NEXUS_API_KEY environment variable ..."

The command uses v1 or v3 and found no key. Set it: `setx NEXUS_API_KEY "your key"` (nexusmods.com > Site preferences >
API Keys). A key set that way works at once, also in a terminal that was already open
([[Installation|Installation#set-your-api-key]]).

## "Nexus Mods refused the API key"

HTTP 401: the key in `NEXUS_API_KEY` is wrong, or was revoked. Copy it again from Site preferences > API Keys.

## "Nexus Mods won't give this key a download link"

`dl-file` needs a Premium account: Nexus gives download links through the API only to Premium members.

## `desc` or `changelog` fails on my own unpublished mod

Only the older v1 API offers them, and it refuses unpublished mods. `files`, `archived-files` and `file-note` use
GraphQL and work on unpublished mods; `save-desc` reads the description through v3.

## `file_name` is `null` in `files`

Nexus doesn't report the file name in the file list for newer uploads. `dl-file` still saves under the real name, and
its output gives `file_name`.

## "could not connect to api.nexusmods.com. Is the computer online, or is a firewall blocking nexus-api-tool.exe?"

The first time it runs, a firewall that asks about new programs has to let it reach the internet. Other connection
messages (timed out, cut off, TLS problem) say what failed; try again in a few minutes.

## Exit code 3: "Cloudflare ... is refusing requests from this program for now"

That is Cloudflare (HTTP 429, error 1015), not your Nexus API limit. Wait `retry_after` seconds. For uploads the wait
can be longer than Cloudflare says: once its upload limit is tripped it may allow as few as 4 an hour
([[Rate Limits and Usage|Rate-Limits-and-Usage]]).

## Exit code 3: "Nexus Mods' API limit for this key is used up"

The key's 2,000 an hour (or 20,000 a day) for v1 or v3 is spent; the message says when it resets. Until then the tool
refuses those requests itself. GraphQL commands still work. `nexus-api-tool --usage` shows what is left.

## "... doesn't apply to <command>" / "--limit and --offset only apply to reqs, dependents and list-mods"

Each command takes only its own options ([[Command Index|Command-Index#options-per-command]]). `--verbose` and `--per`
go with `--help` or `--usage`.

## "--name needs a value, but the next argument is --dry-run"

A value was forgotten, and the tool refuses to take the next option as the value, so the change doesn't happen for
real by accident. For a value that really starts with `--`, write `--note=--value`.

## "<command> changes a mod page, so it doesn't run from --list"

`--list` runs only the read and download commands (and `mods`). `check-updates`, `updated-since`, `search-files` and
the project commands don't run from `--list` either; for them the message is "<command> doesn't run from --list"
([[List Mode|List-Mode]]). For `check-updates` use `--pairs <file>`.

## "<file> already exists. --force replaces it; --skip-existing leaves it."

`dl-file` and `save-desc` never replace a file silently. Add `--force`, or for `dl-file` `--skip-existing`.

## `set-desc`: "... has HTML in it"

Nexus escapes what it is sent, so `<br />`, `<b>` or `&amp;` would show on the page as literal text. Use BBCode and
plain line breaks, or pass `--allow-html` if it's meant to be shown literally.

## `desc-push`: "the page was changed on the site since the last push"

Someone edited the page on the site. Take those changes into the project with `desc-pull --write`, or replace them
with `desc-push --force` ([[Description Projects|Description-Projects#desc-push]]).

## `search-files` finds nothing for `AHZ*.esp`

Wildcards don't work: the API's wildcard filter matches no `*` or `?` pattern. Give the whole file name,
`--name AHZmoreHUD.esp` ([[search-files]]).

## `search-files --name X.esp` lists files that aren't called X.esp

Nexus's index also returns names that contain the name or are close to it (`X.esp.ini`, `Patch - X.esp`). Keep the
rows whose `path` ends in the exact name ([[search-files|search-files#output]]).

## "search-files needs --ext or --name" / "search-files takes no mod id; use --mod-range A-B"

Give at least one of `--name` and `--ext`. To search one mod, use `--mod-range 12345-12345` instead of a mod id.

## `updated-since`: "the date must be a date (2026-10-11), a date and time ... or Unix seconds"

A date is `2026-10-11`, `2026-10-11T10:04:39` (UTC) or Unix seconds. A time without seconds isn't accepted
([[updated-since|updated-since#options]]).

## `mods`: "GraphQL returned N of M mods in one batch"

The API returned fewer mods than it said it held; the tool stops (exit code 1) rather than report a short list. Try
again later.

## "another copy of nexus-api-tool has held ... nexus-api-tool.lock for over two minutes"

Copies share the pacing through that file. Check for a copy that hangs, and end it.

## Accented letters are wrong

Output is always UTF-8. In a PowerShell script that reads it, set `[Console]::OutputEncoding = [Text.Encoding]::UTF8`
first ([[Scripting with JSON|Scripting-with-JSON#accented-text-in-powershell]]).

## An `upload-file` failed: can I run it again?

Look at `uploaded` in the output. `true`: the file IS on the page; don't run it again, that uploads a second copy.
`false`: no file was created from the upload; check the mod's files, then try again ([[Uploading Files|Uploading-Files]]).

## Linux: "GLIBC_2.38 not found", "Permission denied" or a certificate problem

See [[Linux and SteamOS|Linux#troubleshooting]].

## See also
- [[Exit Codes|Exit-Codes]] · [[Rate Limits and Usage|Rate-Limits-and-Usage]] · [[Command Index|Command-Index]]
- More tasks: [[I want to ...|I-Want-To]]
