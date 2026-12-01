# Scripting with JSON

Call nexus-api-tool from PowerShell, Git Bash or Python and read its JSON.

## What it does

Every command prints one JSON object on stdout, in UTF-8, indented by two spaces. `--list` prints one compact object
per line (JSON Lines) instead, as each item finishes. Errors go to stderr, so stdout always parses. The exit code says
what happened ([[Output and Exit Codes|Exit-Codes]]).

## PowerShell

```powershell
$files = nexus-api-tool files 266 | ConvertFrom-Json
$files.categories.main | Select-Object file_id, label, version, uploaded

$deps = nexus-api-tool dependents 266 --limit 200 | ConvertFrom-Json
$deps.dependents | Export-Csv dependents.csv -NoTypeInformation
```

JSON Lines from `--list`:

```powershell
nexus-api-tool reqs --list mods.txt |
    ForEach-Object { $_ | ConvertFrom-Json } |
    Where-Object { $_.ok -and $_.result.has_requirements } |
    ForEach-Object { $_.result.name }
```

### Accented text in PowerShell

The output is always UTF-8. In Windows PowerShell 5.1 a script that reads it (`| ConvertFrom-Json`) may show accented
letters wrongly; set the console to UTF-8 first:

```powershell
[Console]::OutputEncoding = [Text.Encoding]::UTF8
```

## Git Bash with jq

```bash
nexus-api-tool files 266 | jq '.categories.main[] | {file_id, version}'
nexus-api-tool files --list mods.txt | jq -c 'select(.ok) | .result.count'
```

## Python

```python
import json, subprocess

r = subprocess.run(["nexus-api-tool", "reqs", "266"], capture_output=True)
if r.returncode == 0:
    reqs = json.loads(r.stdout.decode("utf-8"))
    print(reqs["has_requirements"], [m["name"] for m in reqs["nexus"]])
elif r.returncode == 3:
    print("rate limited, wait", json.loads(r.stdout)["retry_after"], "seconds")
else:
    print(r.stderr.decode("utf-8"))
```

## Tips

- **Don't loop over `desc` for many mods.** `mods 1,2,3...` gives names, authors, versions and summaries in one
  request per 50 ([[mods]]).
- **Don't run copies in parallel to go faster.** They share the pacing, so they take turns
  ([[Rate Limits and Usage|Rate-Limits-and-Usage]]).
- **Refresh a local copy with `updated-since`** instead of asking about every mod again ([[updated-since]]).
- **Page long lists** with `--offset <next_offset>` until it is `null` ([[reqs and dependents|reqs-and-dependents]]).
- **Treat exit code 4** from `check-updates` as an answer, not a failure.
- **Check exit code 3** and wait `retry_after` seconds before going on.

## See also
- [[Exit Codes|Exit-Codes]] · [[List Mode|List-Mode]]
- More tasks: [[I want to ...|I-Want-To]]
