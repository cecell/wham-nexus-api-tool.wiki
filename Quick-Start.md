# Quick Start

Ten minutes from zero: set your key, list a mod's files, see what is inside one, read the description, find what it
requires and what requires it, run a list, search all of Nexus, and check your usage.

## What it does

Each step is one command. The examples use the Unofficial Skyrim Special Edition Patch (mod 266) because everybody
has heard of it; use any mod id. The tool is assumed to be in `C:\tools\nexus-api-tool` and on PATH
([[Installation]]). Output is trimmed (`...`).

## 1. Set your API key

```powershell
setx NEXUS_API_KEY "your key"
```

From nexusmods.com > Site preferences > API Keys. Steps 2, 3 and 5 don't need it; step 4 does.

## 2. A mod's files

```powershell
nexus-api-tool files 266
```

```json
{
  "mod_id": 266,
  "game": "skyrimspecialedition",
  "count": 1,
  "categories": {
    "main": [
      {
        "file_id": 800977,
        "label": "Unofficial Skyrim Special Edition Patch",
        "version": "4.3.9c",
        "category": "main",
        "uploaded": "2026-09-05T22:22:09.000+00:00",
        ...
```

More: [[files and contents|files-and-contents]]. `archived-files 266` lists the archived and removed ones.

## 3. What is inside one file

```powershell
nexus-api-tool contents 266 800977
```

```json
{
  "mod_id": 266,
  "game": "skyrimspecialedition",
  "file_id": 800977,
  "source": "graphql",
  "count": 8,
  "plugin_count": 1,
  "single_plugin": true,
  "plugins": [
    "unofficial skyrim special edition patch.esp"
  ],
  ...
```

## 4. The description, as readable text

```powershell
nexus-api-tool desc 266 --plain
```

```json
{
  "mod_id": 266,
  "game": "skyrimspecialedition",
  "name": "Unofficial Skyrim Special Edition Patch - USSEP",
  "author": "The Unofficial Patch Project Team",
  "uploader": "Arthmoor",
  "version": "4.3.9c",
  "status": "published",
  ...
```

Without `--plain` you get the BBCode as stored. More: [[desc and changelog|desc-and-changelog]].

## 5. What it requires, and what requires it

```powershell
nexus-api-tool reqs 266
nexus-api-tool dependents 266 --limit 2
```

```json
{
  "mod_id": 266,
  "game": "skyrimspecialedition",
  "name": "Unofficial Skyrim Special Edition Patch - USSEP",
  "total": 2536,
  "offset": 0,
  "returned": 2,
  "next_offset": 2,
  "dependents": [
    ...
```

`next_offset` is where the next page starts: `--offset 2`. More: [[reqs and dependents|reqs-and-dependents]].

## 6. Many mods from a file

```text
# mods.txt
266
12604
```

```powershell
nexus-api-tool files --list mods.txt
nexus-api-tool mods --list mods.txt
```

The first prints one JSON object per line ([[List Mode|List-Mode]]); the second one object with every mod's name,
author and version, in one request ([[mods]]).

## 7. Across all of Nexus

```powershell
nexus-api-tool updated-since 2026-11-30T00:00:00 --until 2026-11-30T01:00:00
nexus-api-tool search-files --name Telengard.esp
```

The first lists every mod updated in that hour ([[updated-since]]); the second every archive on Nexus that holds a
file called `Telengard.esp` ([[search-files]]). Both need no key. `--name` takes the whole file name: wildcards
don't work.

## 8. How much of your limit is left

```powershell
nexus-api-tool --usage
```

```json
{
  "window": "last hour",
  ...
  "summary": [
    "In the last hour: 8 requests (1 v1, 7 GraphQL, 0 v3), 0 downloads and 0 uploads.",
    ...
```

The tool paces itself (one query every 3 seconds) and stops with exit code 3 if Nexus or Cloudflare refuses a request
([[Rate Limits and Usage|Rate-Limits-and-Usage]]).

## Next

- Change a page: [[Changing a Description|Changing-a-Description]], [[Uploading Files|Uploading-Files]]
- Every task in one line each: [[I want to ...|I-Want-To]]
