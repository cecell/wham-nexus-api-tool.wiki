# List Mode (--list)

Run a read or download command once for every line of a file, with one JSON object per line.

## What it does

`<command> --list <file> [options]` runs the command once per line. Each line holds what the command takes: a mod id, a
mod id and a file number, or a user name. Options on the command line (`--dest`, `--plain`, `--limit`...) apply to
every line.

It works with the read and download commands: `desc`, `changelog`, `files`, `archived-files`, `file-note`, `contents`,
`dl-file`, `reqs`, `dependents`, `list-mods` and `save-desc`. `mods --list` is one batched run instead, with one object
for the whole file ([[mods|mods#a-list-file]]). `check-updates` (it has `--pairs`), `updated-since`, `search-files`,
`set-desc`, `upload-file`, `settings` and the `desc-` commands don't run from `--list`.

## Quick examples

```powershell
nexus-api-tool reqs --list mods.txt
nexus-api-tool files --list mods.txt > files.jsonl
nexus-api-tool dl-file --list files.txt --dest D:\Downloads\ --skip-existing --max-size 200MB
nexus-api-tool save-desc --list mods.txt --dest D:\Pages\
```

With `--list`, give only the command: the items come from the file.

## The file

```text
# mods.txt: one item per line
266
12604
"3863"
```

```text
# files.txt: a mod id and a file number per line
266 800977
266, 800978
```

- Values on a line are separated by spaces, tabs, commas, semicolons or `|`.
- Quotes around values are ignored, so a CSV with `"123","456"` reads too.
- `#` starts a comment; blank lines and comments are skipped.
- Any other line is an item. So a header line (`mod_id file_id`) or a line with a wrong value shows as a failed item
  with its `error`, and the run goes on.

## Output

One compact JSON object per line on stdout (JSON Lines), written as each item finishes:

```json
{"line":2,"args":["266"],"ok":true,"result":{"mod_id":266,"game":"skyrimspecialedition", ...}}
{"line":3,"args":["12604"],"ok":false,"error":"..."}
```

| Field | Meaning |
|---|---|
| `line` | the line of the file |
| `args` | the values read from it |
| `ok` | whether it worked |
| `result` | the command's normal output, when `ok` |
| `error` | the reason, when not |

## Failures and rate limits

- **A failed item doesn't stop the others.** At the end stderr says how many failed, and the exit code is 1.
- **A rate limit stops the run** at that line, so it can be resumed from there: the last object has `ok: false`,
  `error`, `rate_limited_by` and `retry_after`, stderr says `Stopped at line N (item i of n)`, and the exit code is 3.
  To resume, run again after `retry_after` seconds with a file that starts at that line.
- **A bad option applies to every line** (say `--max-size 5XB`), so it stops the run with exit code 2.

## Pacing

Every item is paced like a single run: queries 1 per 3 seconds, downloads 1 per 4 seconds. A list of 600 mods with
`desc` (one request each) takes about half an hour and uses 600 of your 2,000 v1 requests an hour
([[Rate Limits and Usage|Rate-Limits-and-Usage]]). For names, versions and summaries, `mods --list` does 600 mods in 12
requests.

## More examples

### Read the results in PowerShell

```powershell
Get-Content files.jsonl | ForEach-Object { $_ | ConvertFrom-Json } | Where-Object { -not $_.ok } | Select-Object line, error
```

## Exit codes

0 every item worked; 1 at least one item failed; 2 a bad option, or the file has no items; 3 stopped by a rate limit.

## See also
- [[mods]]: many mods in one request per 50
- [[Scripting with JSON|Scripting-with-JSON]]
- More tasks: [[I want to ...|I-Want-To]]
