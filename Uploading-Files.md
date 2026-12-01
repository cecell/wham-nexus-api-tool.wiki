# Uploading Files

Add an archive to a mod page as a new file, or as a new version of an existing file.

## What it does

`upload-file <mod> --file <path> --name <label> --file-version <v>` uploads an archive under 100 MiB through the v3 API
(it needs your API key). **The file shows on the mod page right away**, so try it with `--dry-run` first.

- Without `--replaces` the archive becomes a new file.
- With `--replaces <file#>` it becomes a new version of that file, and the old one is archived. The file number comes
  from `files`.

Everything the API would refuse is checked before anything is sent, so a bad name never costs an upload.

## Quick examples

```powershell
nexus-api-tool upload-file 12345 --file "My Mod 1.2.7z" --name "My Mod" --file-version 1.2 --dry-run
nexus-api-tool upload-file 12345 --file "My Mod 1.3.7z" --name "My Mod" --file-version 1.3 --replaces 67890 --changelog "Fixed a thing"
```

## Options

| Option | Meaning |
|---|---|
| `--file <path>` | required: the archive, under 100 MiB, not empty. Its file name must be plain ASCII with no quotes |
| `--name <label>` | required: the file's name on the page. Letters, digits, spaces and `_ ' ( ) . -`, up to 50 characters |
| `--file-version <v>` | required: letters, digits and `. -`, up to 50 characters |
| `--replaces <file#>` | upload as a new version of that file; the old one is archived |
| `--category main\|optional\|miscellaneous` | the category. Default `main`; with `--replaces`, the replaced file's category (`optional` or `miscellaneous`, else `main`) |
| `--note <text>` | the file's description |
| `--changelog <text>` | a changelog entry for this version, added to the mod's changelog |
| `--set-mod-version` | also set the mod's version to `--file-version` |
| `--dry-run` | check everything and upload nothing |
| `--allow-html` | allow HTML tags and entities in `--note` and `--changelog` (Nexus shows them as literal text) |

`upload-file` doesn't run from `--list`. An option that takes a value refuses an empty value and a value that starts
with `--`, so a forgotten value can't swallow the next option, such as `--dry-run`, and make the change for real. For a
value that really starts with `--`, write `--note=--value`.

## Output

`--dry-run`:

```json
{
  "mod_id": 12345,
  "game": "skyrimspecialedition",
  "mod_name": "...",
  "file": "My Mod 1.2.7z",
  "bytes": 1048576,
  "label": "My Mod",
  "version": "1.2",
  "category": "main",
  "replaces": null,
  "dry_run": true,
  "message": "checked; nothing was uploaded"
}
```

A real upload has `uploaded: true`, `result` (the new file as Nexus describes it) and, with `--changelog`,
`changelog_added: true`.

## How it uploads

About six v3 calls: it reads the mod, starts an upload, sends the archive to Nexus's storage, finalises it, waits for
Nexus to process it (checking every 2 seconds, up to about 3 minutes), creates the file or the new version, and adds the
changelog. Uploads are paced 1 per 31 seconds, because Cloudflare limits them: once its upload limit is tripped it may
allow as few as 4 an hour ([[Rate Limits and Usage|Rate-Limits-and-Usage]]).

## If a step fails

- **After the file was created** (the changelog failed, or a rate limit): stdout still has the JSON with
  `"uploaded": true`, the file's `result` and the `error`, and stderr says the file WAS uploaded. **Don't run the
  command again then**: that uploads a second copy (and, with `--replaces`, archives this one). Add a missing
  changelog on the mod page.
- **After the archive was sent but before a file was created**: `"uploaded": false` and the `upload_id`. Check the
  mod's files before trying again.

A rate limit during an upload is exit code 3, with `rate_limited_by` and `retry_after` in that JSON.

## Exit codes

0 ok (also for a dry run); 1 a check or a step failed (see `uploaded`); 2 bad arguments; 3 rate limited.

## See also
- [[files and contents|files-and-contents]]: find the file number for `--replaces`
- [[Changing a Description|Changing-a-Description]]
- More tasks: [[I want to ...|I-Want-To]]
