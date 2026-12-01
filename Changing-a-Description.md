# Changing a Description

Save a mod's description page as a BBCode file, edit it, and send it back with `set-desc`, with a backup of the page
first.

## What it does

- `save-desc <mod> --dest <path>` saves the description page as a BBCode text file (one v3 request).
- `set-desc <mod> --file <path>` **replaces** the description page with a BBCode text file. It changes the page
  straight away, so try it with `--dry-run` first.

Both use the v3 API and need your API key. The page's summary isn't touched. For a page kept as separate sections with templates, see [[Description Projects|Description-Projects]].

## Quick examples

```powershell
nexus-api-tool save-desc 12345 --dest page.bbcode
nexus-api-tool set-desc 12345 --file page.bbcode --dry-run
nexus-api-tool set-desc 12345 --file page.bbcode
```

## save-desc

| Option | Meaning |
|---|---|
| `--dest <path>` | required. A file name, or a folder (it exists, or ends in `\`), where the file is `<mod id>-description.bbcode` |
| `--force` | replace a file that is already there |
| `--list <file>` | one page per line of mod ids ([[List Mode|List-Mode]]) |

```json
{"mod_id": 12345, "game": "skyrimspecialedition", "name": "...", "path": "D:\\Pages\\page.bbcode", "chars": 5120}
```

The file is the BBCode as Nexus stores it, with the API's `<br />` line breaks and HTML entities turned back into
ordinary characters, ready to edit and give back to `set-desc`.

## set-desc

The text file is plain BBCode in UTF-8, with ordinary line breaks. `set-desc`:

1. **Checks the file.** It must be UTF-8 and not empty. HTML tags and entities such as `<br />` or `&amp;` are refused,
   because Nexus escapes what it is sent and they would show on the page as literal text. `--allow-html` overrides
   this when they really are meant to be shown.
2. **Backs up the current page.** If the backup can't be written, nothing is changed. `<id>-<time>-description.bbcode`
   can be given back to `set-desc` to restore the page; `<id>-<time>-description.raw.txt` is the text exactly as Nexus
   stored it. They go in `nexus-api-tool-backups` next to your file, or in `--backup-dir`.
3. **Replaces the page** and reads it back to confirm it matches.

If the page already holds this text, nothing is sent. `--dry-run` does the check and the backup and stops.

| Option | Meaning |
|---|---|
| `--file <path>` | required: the BBCode file |
| `--backup-dir <folder>` | where the backups go, instead of `nexus-api-tool-backups` next to the file |
| `--dry-run` | check and back up; send nothing |
| `--allow-html` | send HTML tags and entities anyway (they will show as literal text) |

`set-desc` doesn't run from `--list`.

### Output

```json
{
  "mod_id": 12345,
  "game": "skyrimspecialedition",
  "name": "...",
  "backup": {
    "bbcode": "D:\\Pages\\nexus-api-tool-backups\\12345-20261129-142502-description.bbcode",
    "as_stored": "D:\\Pages\\nexus-api-tool-backups\\12345-20261129-142502-description.raw.txt"
  },
  "chars": 5120,
  "changed": true,
  "verified": true
}
```

| Field | Meaning |
|---|---|
| `backup` | the two backup files |
| `changed` | whether the page was replaced |
| `dry_run`, `message` | with `--dry-run`, or when the page already had this text ("nothing was sent") |
| `verified` | the page read back the same as the file |

If the page was changed but reads back differently, the command fails (exit code 1) and names the backup that holds
the old text.

## More examples

### Restore a page from its backup

```powershell
nexus-api-tool set-desc 12345 --file "D:\Pages\nexus-api-tool-backups\12345-20261129-142502-description.bbcode"
```

### Save the pages of all your mods

```powershell
nexus-api-tool save-desc --list my_mods.txt --dest D:\Pages\
```

## Exit codes

0 ok (also for a dry run, or when nothing needed sending); 1 the check, the backup, the change or the read-back failed;
2 bad arguments; 3 rate limited.

## See also
- [[Description Projects|Description-Projects]]: a page kept as sections, built and pushed
- [[desc and changelog|desc-and-changelog]]: read a description as JSON
- More tasks: [[I want to ...|I-Want-To]]
