# dl-file

Download one file of a mod to your PC. Needs a Premium account.

## What it does

`dl-file <mod> <file#> --dest <path>` asks the v1 API for the file's details and a download link, then downloads the
file. That is two v1 requests plus the download. Nexus gives download links through the API only to Premium members;
without Premium the command stops with an error that says so.

The download is written to `<name>.part` and renamed once its size has been checked against the size Nexus gave. A
download that stops early, or fails, leaves no `.part` file behind.

## Quick examples

```powershell
nexus-api-tool dl-file 266 800977 --dest D:\Downloads\
nexus-api-tool dl-file 266 800977 --dest "D:\Downloads\USSEP.7z" --force
nexus-api-tool dl-file --list files.txt --dest D:\Downloads\ --skip-existing --max-size 200MB
```

## Options

| Option | Meaning |
|---|---|
| `<mod> <file#>` | the mod id and a file number from `files` |
| `--dest <path>` | required. A folder (it must exist, or end in `\`) or a file name. In a folder the file gets Nexus's name for it. Missing parent folders are created |
| `--force` | replace a file that is already there |
| `--skip-existing` | leave a file that is already there, and report the item as skipped |
| `--max-size <size>` | skip bigger files before anything is downloaded: bytes, or with `KB`, `MB`, `GB` (`500KB`, `200MB`, `2GB`) |
| `--list <file>` | one download per line, each line `<mod id> <file#>` ([[List Mode|List-Mode]]) |

Without `--force` or `--skip-existing`, a file that is already there is an error and nothing is downloaded.

## Output

```json
{
  "mod_id": 266,
  "game": "skyrimspecialedition",
  "file_id": 800977,
  "file_name": "<Nexus's name for the file>",
  "saved_as": "<the name it was saved under>",
  "path": "D:\\Downloads\\<the name it was saved under>",
  "size_bytes": 182332270,
  "skipped": false,
  "bytes": 182332270
}
```

| Field | Meaning |
|---|---|
| `file_name` | Nexus's name for the file, also when `files` shows `file_name: null` |
| `saved_as`, `path` | the name and full path it was saved under |
| `size_bytes` | the size Nexus gave |
| `skipped` | `true` with `reason` when `--skip-existing` or `--max-size` skipped it (then only one v1 request was made) |
| `bytes` | what was written |

## More examples

### Download a list, skipping what you have and anything over 200 MB

```powershell
nexus-api-tool dl-file --list files.txt --dest D:\Downloads\ --skip-existing --max-size 200MB
```

A bad `--max-size` (say `5XB`) applies to every line, so it stops the run with exit code 2 before anything is
downloaded. A rate limit stops the run at that line, exit code 3 ([[List Mode|List-Mode]]).

## Exit codes

0 ok (also when skipped); 1 the request or the download failed (no Premium, the file exists, the download stopped
early); 2 bad arguments; 3 rate limited.

## See also
- [[files and contents|files-and-contents]]: find the file numbers, and see what is inside an archive before downloading
- [[Rate Limits and Usage|Rate-Limits-and-Usage]]: downloads are paced 1 per 4 seconds
- More tasks: [[I want to ...|I-Want-To]]
