# Output and Exit Codes

What the tool prints, where, and what each exit code means.

## Output

- **stdout holds only JSON**, in UTF-8. A normal run prints one JSON object, indented by two spaces.
- **`--list` prints JSON Lines**: one compact object per line, written as each item finishes, with `line`, `args`,
  `ok`, and `result` or `error` ([[List Mode|List-Mode]]). `mods --list` is the exception: one object for the whole
  file ([[mods]]).
- **stderr holds the messages**: errors in plain words as `error: <message>`, and the end-of-run notes of `--list` (how
  many items failed, or the line a rate limit stopped at). So stdout always parses.
- **`--help` and `--version`** print plain text.

Common fields:

| Field | Meaning |
|---|---|
| `mod_id`, `game` | the mod and the game (as its domain, `skyrimspecialedition`) the result is about. Commands about one mod start with them |
| `file_id` | a file number, as `files` prints it |
| `total`, `offset`, `returned`, `next_offset` | paging on `reqs`, `dependents` and `list-mods`: continue with `--offset <next_offset>` until it is `null` |
| `total`, `returned`, `truncated`, `note` | on `updated-since` and `search-files`: `truncated: true` and a `note` when `--max-results` stopped the list |
| `null` | a value Nexus didn't give (say `file_name` for newer uploads) |

Times come as ISO 8601 in UTC. The file lists (`files`, `check-updates`) write them as `2026-09-05T22:22:09.000+00:00`
and also give Unix seconds where useful (`uploaded_timestamp`); `updated-since` writes `2026-11-30T00:01:41Z`; others
pass on Nexus's own format. Text such as descriptions is BBCode as Nexus stores it, unless `--plain` is given
([[Concepts|Concepts#bbcode-and-plain-text]]).

## Exit codes

| Code | Meaning |
|---|---|
| `0` | ok |
| `1` | the request failed (the reason is on stderr); with `--list`, at least one item failed |
| `2` | bad arguments: an unknown command or option, a missing value, an option that doesn't apply to the command |
| `3` | rate limited, by Nexus Mods or Cloudflare. The error says which and how long to wait |
| `4` | only from `check-updates`: a source mod has a file newer than the patch (`updates_found: true`) |

Running with no command prints the help and exits with 2.

## Failures that still print JSON

- **A rate limit** prints `error`, `rate_limited_by` and `retry_after` as JSON on stdout, as well as the message on
  stderr.
- **`upload-file`** when a step after the upload failed: the JSON says how far it got (`uploaded`), so it isn't run
  again by mistake ([[Uploading Files|Uploading-Files#if-a-step-fails]]).
- **`check-updates`** when a pair couldn't be checked: the full result, with `ok: false` and `error` on that pair
  ([[check-updates]]).

## Per command

| Command | Notes |
|---|---|
| `--list` runs | 0 every item worked, 1 some failed (the others still ran), 2 a bad option or an empty file, 3 stopped at a rate limit ([[List Mode|List-Mode]]) |
| `mods --list` | 1 when the file had values that aren't mod ids (they are listed under `invalid`; the rest were looked up) |
| `mods` | `not_found` ids don't change the exit code |
| `check-updates` | 0 nothing newer, 4 something newer, 1 a pair couldn't be checked (wins over 4) ([[check-updates]]) |
| `updated-since`, `search-files` | 0 also when nothing matched or `--max-results` cut the list |
| `dl-file` | 0 also when the file was skipped |
| `set-desc`, `upload-file`, `desc-push` | 0 also for `--dry-run` |

## In a script

```powershell
$json = nexus-api-tool check-updates 123456
switch ($LASTEXITCODE) {
    0 { "up to date" }
    4 { "a source has a newer file" }
    3 { "rate limited: " + ($json | ConvertFrom-Json).retry_after + " s" }
    default { "failed" }
}
```

## See also
- [[Scripting with JSON|Scripting-with-JSON]]
- [[Rate Limits and Usage|Rate-Limits-and-Usage]]
- More tasks: [[I want to ...|I-Want-To]]
