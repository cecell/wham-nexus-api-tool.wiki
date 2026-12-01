# check-updates

Is my patch out of date? Which source mods have a file newer than your patch, with each newer file's version and
changelog.

## What it does

For each pair of a source mod and a patch, `check-updates` finds the patch's newest file (or the file you name) and
lists the source's files uploaded after it, oldest first, with each one's `version`, `category`, `uploaded` and
`changelog`.

- **Removed files** count on neither side.
- **Archived files** count: a source version uploaded and then replaced after your patch still matters.

The sources are either the patch's own Nexus requirements (`check-updates <patch>`) or the pairs in a file
(`--pairs`). It uses GraphQL only and needs no API key: one request for the requirements (without `--pairs`), one per
50 mods for names and versions, and one file list per patch and per source.

## Quick examples

```powershell
nexus-api-tool check-updates 123456
nexus-api-tool check-updates 123456:987654
nexus-api-tool check-updates --pairs pairs.txt
```

The first takes the mods patch 123456 requires as the sources; the second does the same, compared with file 987654
of the patch.

## Options

| Option | Meaning |
|---|---|
| `<patch>` or `<patch>:<file#>` | the patch mod, and optionally the one file of it to compare with |
| `--pairs <file>` | the pairs from a file, instead of a patch |
| `--game <domain\|number>` | another game |

Give a patch or `--pairs`, not both. `check-updates` doesn't run from `--list`.

### The pairs file

One pair per line, `<source mod> <patch mod>` or `<source mod> <patch mod>:<file#>`; `#` starts a comment:

```text
# source  patch
266       123456
12604     123456:987654
```

A line that isn't a pair stops the run with exit code 2 before any request.

### Sources from the requirements

Without `--pairs`, the sources are the patch's own Nexus requirements, at most 200. External requirements and mods of
another game are listed under `skipped` with a `reason`; so is a note when the patch has more than 200.

## Output

```json
{
  "game": "skyrimspecialedition",
  "checked": 2,
  "newer": 1,
  "failed": 0,
  "updates_found": true,
  "sources_from_requirements_of": 123456,
  "pairs": [
    {
      "source_mod_id": 266, "source_name": "...", "patch_mod_id": 123456, "patch_name": "...",
      "patch_file_id": 987654, "patch_file_version": "1.0", "patch_uploaded": "...",
      "ok": true, "newer": true, "source_version": "...", "source_updated": "...",
      "newer_files": [
        {"file_id": 800977, "label": "...", "version": "...", "category": "main", "uploaded": "...",
         "changelog": ["...", "..."]}
      ]
    }
  ]
}
```

(A shape sketch.)

| Field | Meaning |
|---|---|
| `checked`, `newer`, `failed` | pairs checked, how many sources are newer, how many pairs couldn't be checked |
| `updates_found` | `true` when at least one source is newer (exit code 4) |
| `sources_from_requirements_of` | the patch, when the sources came from its requirements |
| `skipped` | requirements that weren't checked, with `reason` |
| `pairs[].patch_file_*`, `patch_uploaded` | the patch file compared with |
| `pairs[].newer_files` | the source's files uploaded after it, oldest first |
| `newer_files[].changelog` | the file's changelog lines, or `null` when the author gave none; the pair then has `changelog_missing: true` |

A pair that can't be checked (a mod GraphQL doesn't return is `not_found`, a patch file that doesn't exist) has
`ok: false` and `error`.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | no source is newer |
| 4 | at least one source is newer (`updates_found: true`) |
| 1 | a pair couldn't be checked; this wins over 4, and the JSON is still printed |
| 2 | bad arguments, or a bad line in the pairs file |
| 3 | rate limited |

In a script, 4 is not a failure: it is the answer "yes, something changed".

```powershell
nexus-api-tool check-updates 123456 > updates.json
if ($LASTEXITCODE -eq 4) { "a source has a newer file" }
```

## See also
- [[reqs and dependents|reqs-and-dependents]]: what the patch requires
- [[files and contents|files-and-contents]]: every file of a mod
- [[Exit Codes|Exit-Codes]]
- More tasks: [[I want to ...|I-Want-To]]
