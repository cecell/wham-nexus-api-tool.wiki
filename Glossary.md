# Glossary

Short definitions of the words these pages use.

## What it does

| Word | Means |
|---|---|
| **API key** | your personal key from nexusmods.com > Site preferences > API Keys, in `NEXUS_API_KEY`. v1 and v3 need it. [[Installation]] |
| **archived file** | a file moved to the page's archive; `archived-files` lists it. `upload-file --replaces` archives the old file |
| **BBCode** | the markup Nexus stores pages in: `[b]bold[/b]`, `[url=...]link[/url]`. [[Concepts|Concepts#bbcode-and-plain-text]] |
| **category** | the group a file is in on the page: `main`, `update`, `optional`, `miscellaneous`, `old`, `archived`, `removed` |
| **Cloudflare** | the network service in front of Nexus Mods. It has its own limits, separate from the API key's |
| **content index** | Nexus's index of the files inside every uploaded archive. `contents` and `search-files` read it; archives it hasn't indexed yet aren't in it |
| **content preview** | the list of files inside an archive that Nexus makes for every upload; `contents` falls back to it |
| **dependent** | a mod that lists this mod as a requirement. [[reqs and dependents|reqs-and-dependents]] |
| **description project** | a mod's description kept as one BBCode file per section, with page.json. [[Description Projects|Description-Projects]] |
| **domain** (game) | a game's word in Nexus addresses: `skyrimspecialedition`, `skyrim`. [[Concepts|Concepts#games]] |
| **file number** (`file_id`) | one file of a mod page, as `files` prints it |
| **GraphQL** | Nexus's v2 API. No key, no published limit |
| **JSON Lines** | one JSON object per line; what `--list` prints |
| **marker** | `[url=#nat-s-<id>][/url]`, an empty link that starts a section of a description project |
| **mod id** | the number in a mod page's address |
| **pacing** | the tool's own gaps between requests: queries 3 s, downloads 4 s, uploads 31 s |
| **pair** | a source mod and a patch, for `check-updates` |
| **partial** | a reusable BBCode block, `{{> name}}`, in a description project |
| **Premium** | the Nexus membership that `dl-file` needs |
| **removed file** | a file the author removed; `archived-files` lists it; `check-updates` ignores it |
| **requirement** | a Nexus mod, external link or DLC a mod lists as needed. [[reqs and dependents|reqs-and-dependents]] |
| **updated** (`updatedAt`) | when Nexus last saw a change to a mod: a new file, an edited page or a changed status. `updated-since` lists by it |
| **v1, v3** | Nexus's REST APIs: v1 reads, v3 changes pages. 2,000 requests an hour and 20,000 a day each |

## See also
- [[Concepts]]
- More tasks: [[I want to ...|I-Want-To]]
