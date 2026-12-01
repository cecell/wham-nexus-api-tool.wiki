# Rate Limits and Usage

The API limits, how the tool paces itself, what happens when a limit is hit, and the usage report.

## What it does

- **The limits.** The Nexus Mods API allows 2,000 requests an hour and 20,000 a day per API key; v1 and v3 are counted
  separately. That is 0.56 a second, 33.3 a minute, 2,000 an hour, or 48,000 a day at the hourly rate, so the daily
  limit comes first. GraphQL has no published limit and reports none.
- **Pacing.** The tool spaces its requests out by itself: queries 1 per 3 seconds, downloads 1 per 4 seconds, uploads
  1 per 31 seconds. It remembers the last request of each kind, so the pacing holds across separate runs and between
  copies running at the same time.
- **A refusal** stops the command with exit code 3, says whether Nexus Mods or Cloudflare refused it, and gives
  `retry_after` in seconds.
- **The usage log.** Every request is logged; `--usage` reports the last hour by API and what Nexus Mods last said is
  left of the limits.

## Quick examples

```powershell
nexus-api-tool --usage
nexus-api-tool --usage --verbose --per d
nexus-api-tool --help --verbose
nexus-api-tool files --list mods.txt --interval 5
```

## Options

| Option | Meaning |
|---|---|
| `--usage` | the usage report. Also `--rate`, `--rates`, `--limits`, or `--limit` with no command. It runs on its own, without a command |
| `--verbose` | with `--usage`: a breakdown by command. With `--help`: the calls each command makes |
| `--per s\|m\|h\|d` | the report's window (also `sec`, `second`, `min`, `minute`, `hr`, `hour`, `day`); default hour |
| `--interval <s>` | seconds between two requests of the same kind for this run, 0 to 3600, instead of the built-in gaps (`0` = no pause). Applies to every kind this run makes |

## The usage report

`--usage`, trimmed:

```json
{
  "window": "last hour",
  "since": "2026-11-29T14:25:02Z",
  "usage_file": "C:\\tools\\nexus-api-tool\\nexus-api-tool-usage.jsonl",
  "requests": 29,
  "by_api": {"graphql": 29, "v1": 0, "v3": 0},
  "downloads": 0,
  "remaining": {
    "v1": {
      "this_hour": 2000, "hourly_limit": 2000, "hour_resets": null,
      "today": 17321, "daily_limit": 20000, "day_resets": "2026-11-30T00:00:00Z",
      "as_of": "2026-11-29T13:57:09Z", "made_by_this_tool_last_hour": 0
    },
    "v3": {"this_hour": null, "note": "no request to this API recorded yet, so Nexus Mods hasn't reported the limits"},
    "graphql": "Nexus Mods publishes no limit for GraphQL and reports none."
  },
  "uploads": {"in_window": 0, "note": "Upload limits are handled by Cloudflare.", "last_cloudflare_limit": null},
  "summary": [
    "In the last hour: 29 requests (0 v1, 29 GraphQL, 0 v3), 0 downloads and 0 uploads.",
    "v1 API: 2,000 of 2,000 requests left this hour (the hour has reset since the last request); 17,321 of 20,000 left today. ...",
    "v3 API: no request recorded yet, so the remaining count isn't known. ..."
  ]
}
```

| Field | Meaning |
|---|---|
| `requests`, `by_api`, `downloads` | what this tool sent in the window |
| `remaining.v1`, `remaining.v3` | what Nexus Mods last reported: left `this_hour` and `today`, the limits, when they reset (`null` once a reset has passed), and `as_of` |
| `uploads` | uploads in the window and the last time Cloudflare refused one. Upload limits are handled by Cloudflare |
| `summary` | the same in sentences |
| `by_command` | with `--verbose`: requests per command and API |

The remaining counts are only what Nexus reported on the last v1 or v3 response; requests made with the same key by
other programs count against the limit too.

## Calls per command

`--help --verbose` prints, for each command, the requests one run makes and the most runs a minute, an hour and a day
that the pacing and the API limits allow:

| Command | v1 | GraphQL | v3 | Downloads | Per min | Per hour | Per day | Note |
|---|---|---|---|---|---|---|---|---|
| `desc`, `changelog` | 1 | 0 | 0 | 0 | 20 | 1,200 | 20,000 | |
| `files`, `archived-files`, `file-note` | 0 | 1 | 0 | 0 | 20 | 1,200 | 28,800 | +1 GraphQL for a game other than Skyrim Special Edition |
| `contents` | 0 | 2 | 0 | 0 | 10 | 600 | 14,400 | +1 GraphQL per 80 files; +1 v1 and a preview if GraphQL hasn't indexed the file |
| `dl-file` | 2 | 0 | 0 | 1 | 10 | 600 | 10,000 | 1 v1 and no download when `--skip-existing` or `--max-size` skips the file |
| `reqs`, `dependents` | 0 | 1 | 0 | 0 | 20 | 1,200 | 28,800 | +1 GraphQL per 50 entries |
| `list-mods` | 0 | 2 | 0 | 0 | 10 | 600 | 14,400 | +1 GraphQL per 50 mods |
| `mods` | 0 | 1 | 0 | 0 | 20 | 1,200 | 28,800 | +1 GraphQL per 50 mods |
| `search-files` | 0 | 2 | 0 | 0 | 10 | 600 | 14,400 | +1 GraphQL per 80 results, +1 per range split over 10,000 results |
| `updated-since` | 0 | 2 | 0 | 0 | 10 | 600 | 14,400 | +1 GraphQL per 80 mods |
| `check-updates` | 0 | 4 | 0 | 0 | 5.0 | 300 | 7,200 | for one source: +1 GraphQL per further source or patch, +1 per 50 mods; `--pairs` saves 1 |
| `save-desc` | 0 | 0 | 1 | 0 | 20 | 1,200 | 20,000 | |
| `set-desc` | 0 | 0 | 3 | 0 | 6.7 | 400 | 6,666 | 1 with `--dry-run` |
| `desc-init` | 0 | 0 | 1 | 0 | 20 | 1,200 | 20,000 | 0 with `--from-file` |
| `desc-new` | 0 | 0 | 1 | 0 | 20 | 1,200 | 20,000 | 0 with `--offline` |
| `desc-diff`, `desc-pull` | 0 | 0 | 1 | 0 | 20 | 1,200 | 20,000 | |
| `desc-push` | 0 | 0 | 4 | 0 | 5.0 | 300 | 5,000 | 2 with `--dry-run` |
| `upload-file` | 0 | 0 | 6 | 0 | 1.9 | 116 | 2,787 | about 6 v3 calls and 1 upload; more while Nexus processes a big file; Cloudflare limits the upload |

## When a limit is hit

| Who refused | What you see | What to do |
|---|---|---|
| Nexus Mods (the API key's limit) | exit code 3, `rate_limited_by: "Nexus Mods"`, how many requests are left this hour and today, and when it resets | wait until the reset. Until then the tool refuses v1 or v3 requests itself, without sending them, from the limits Nexus last reported |
| Cloudflare (HTTP 429, error 1015) | exit code 3, `rate_limited_by: "Cloudflare"`, `retry_after` (from Cloudflare, else 30 seconds). This is not your API limit | wait `retry_after` seconds |

A rate limit prints `error`, `rate_limited_by` and `retry_after` as JSON on stdout, and the message on stderr. In
`--list` mode it stops the run at that line ([[List Mode|List-Mode]]).

**Uploads.** Cloudflare's upload limit is inconsistent with their stated instructions, e.g. "retry_after: 30". Once this
limit is tripped Cloudflare may impose a limit of 4 an hour. That is why uploads are paced 1 per 31 seconds.

## Staying within the limits

- **GraphQL has no published limit**, so the GraphQL commands are the cheap ones: `files`, `archived-files`,
  `file-note`, `contents`, `reqs`, `dependents`, `list-mods`, `mods`, `updated-since`, `search-files` and
  `check-updates` don't touch the 2,000-an-hour budget. They are still paced at 1 per 3 seconds.
- **Use `mods` instead of `desc` for many mods.** `desc` is one v1 request per mod; `mods` gets names, authors,
  versions, status and summaries for 50 mods in one GraphQL request ([[mods]]).
- **Use `updated-since` to refresh a local copy** instead of asking about every mod again ([[updated-since]]).
- **v1 is spent by** `desc`, `changelog` and `dl-file` (2 per file); **v3 by** `save-desc` and the commands that
  change a page. `--help --verbose` gives the count for each command ([Calls per command](#calls-per-command)).
- **Don't run copies in parallel to go faster.** They share the pacing through `nexus-api-tool.lock`, so they take
  turns.
- **Be careful with `--interval 0` on long v1 runs.** It removes the pause between requests, so a long list can spend
  the hour's 2,000 v1 requests in minutes.
- **Check before a big run:** `nexus-api-tool --usage` shows what is left this hour and today.

## The files behind it

`nexus-api-tool-usage.jsonl` (every request: time, command, API, kind, method, address without its query string,
status, and the limits Nexus reported) and `nexus-api-tool-state.json` (the time of the last request of each kind, the
last reported limits, the last Cloudflare refusal). They live beside the exe, or in `%LOCALAPPDATA%\nexus-api-tool`
when that folder can't be written; `NEXUS_API_TOOL_DATA_DIR` names another folder. Once the log passes 8 MB it keeps
the last 8 days, at most the newest 4 MB of them.

Several copies of the tool can run at once: they share the pacing through `nexus-api-tool.lock`. A copy that can't get
the lock for two minutes stops with an error naming the file.

## See also
- [[List Mode|List-Mode]]: many items per run, and how a rate limit stops it
- [[Exit Codes|Exit-Codes]]
- More tasks: [[I want to ...|I-Want-To]]
