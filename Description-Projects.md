# Description Projects

Keep a mod's description as a folder of BBCode files, one per section, and build the page from there: change one
section without touching the rest, reuse blocks across mods, start new pages from templates.

## What it does

A project is `<projects root>\<game>\<mod id>\`: a `page.json` and one `.bbcode` file per part. The `desc-` commands
start a project from the live page or a template, change one part, build the page, compare it with the site, take in
changes made on the site, and push it.

| Command | Does | API |
|---|---|---|
| `settings [--projects-root <folder>]` | show or set the folder the projects live in | local |
| `desc-templates` | list the templates in `<projects root>\templates` | local |
| `desc-init <mod> [--from-file <f>]` | start a project from the page (or a saved page), split at its section markers | v3 |
| `desc-new <mod> --template <name>` | start a project from a template | v3 (none with `--offline`) |
| `desc-set <mod> <part> --file <f>` | replace one part's text (or `--text <text>`) | local |
| `desc-build <mod> [--out <file>]` | assemble the page and check it | local |
| `desc-diff <mod>` | which parts differ between the project and the page | v3 |
| `desc-pull <mod> [--write]` | what changed on the page; `--write` takes it in | v3 |
| `desc-push <mod> [--dry-run]` | build and **replace** the page, backed up first | v3 |
| `desc-split --file <f>` | show how a saved page splits into parts | local |

Every `desc-` command takes `--root <folder>` instead of the projects folder from the settings. None of them run from
`--list`.

## Quick examples

```powershell
nexus-api-tool settings --projects-root D:\Modding\Descriptions
nexus-api-tool desc-init 12345
nexus-api-tool desc-new 12345 --template standard
nexus-api-tool desc-set 12345 intro.install --file install.bbcode
nexus-api-tool desc-build 12345
nexus-api-tool desc-diff 12345
nexus-api-tool desc-push 12345 --dry-run
nexus-api-tool desc-push 12345
```

## Where they live

Set the projects folder once (it is created if it doesn't exist):

```powershell
nexus-api-tool settings --projects-root D:\Modding\Descriptions
nexus-api-tool settings
```

```json
{"settings_file": "C:\\tools\\nexus-api-tool\\nexus-api-tool-settings.json", "projects_root": "D:\\Modding\\Descriptions"}
```

It's stored in `nexus-api-tool-settings.json` beside the exe. Without a projects folder (and without `--root`), the
`desc-` commands stop with an error that says how to set one.

## Section markers

Each section's heading line starts with an empty link to an anchor:

```text
[url=#nat-s-install][/url][size=5][b]Installation[/b][/size]
[url=#nat-ss-install-manual][/url][size=4][b]Manual install[/b][/size]
```

`nat-s-<section>` starts a section, `nat-ss-<section>-<subsection>` a subsection of it. Ids are 1-40 characters of
a-z, 0-9 and `_`. The marker shows nothing on the page, carries the id, and stays in place when the page is edited on
the site (other empty tags are removed by the site's editor; unknown tags show as text). Text before the first marker
is the `preamble`, so `preamble` can't be a section id.

A part is named `preamble`, `<section>` or `<section>.<subsection>` (`intro.install`). A subsection marker must follow
its own section, and an id can appear only once.

## page.json

```json
{
  "mod_id": 12345, "game": "skyrimspecialedition", "template": "standard",
  "vars": {"name": "My Mod", "author": "me"},
  "heading": {"section": "[size=5][b]{{title}}[/b][/size]", "subsection": "[size=4][b]{{title}}[/b][/size]"},
  "preamble": "preamble.bbcode",
  "sections": [
    {"id": "intro", "title": "About {{name}}", "file": "intro.bbcode",
     "subsections": [{"id": "install", "title": "Installation", "file": "intro.install.bbcode"}]},
    {"id": "credits", "title": "Credits", "file": "credits.bbcode"}
  ]
}
```

A section's heading is built from the `heading` style and its `title`; a section with its own `"heading"` keeps that
text exactly (`desc-init` and `desc-pull` write headings that way, so a page reads back unchanged). Without `file`, a
part's file is `<section>.bbcode` or `<section>.<subsection>.bbcode`. The default heading styles are the ones above.

## Templates

`<projects root>\templates\<name>\` has the same layout as a project, plus an optional `"description"` in its
page.json and a `partials\` folder. `<projects root>\templates\_shared\` holds partials for every template. In any
section file, heading or title:

- `{{name}}` is a variable from `"vars"`; `{{mod_id}}` and `{{game}}` are always there. `desc-new` fills `name`,
  `summary`, `version` and `author` from the mod page when the template leaves them empty (not with `--offline`).
- `{{> credits}}` inserts the partial `credits.bbcode`: the project's `partials\` first, then the template's, then
  `_shared\`. Partials can include partials, up to 10 deep.
- `\{{` is a literal `{{`.

A variable or partial that isn't there stops the build and is named in the error, so nothing goes out with a
placeholder left in it. Text taken from the live page (`desc-init`, `desc-pull`) gets its `{{` escaped, so it stays
literal.

`desc-templates` lists each template's `name`, `description` and section ids (or `problem: "no page.json"`).

## The commands

### desc-init

Starts a project from the live page (one v3 request), or from a saved page with `--from-file <file>` (no request),
split at its markers. `--force` replaces a project that is already there. Output: `project` (the folder) and `parts`
(each `part` and its `chars`). A page with no markers becomes one preamble, and the output's `note` says so: split it
into sections in page.json, or start a marked page with `desc-new`.

### desc-new

Copies the template into the project folder, sets `template`, `mod_id` and `game`, and fills the empty variables from
the mod page (`--offline` skips that). `--force` replaces a project that is already there. Output: `project`,
`template`, `vars_from_the_mod_page` (the variables it filled) and `next`.

### desc-set

Replaces one part's text from `--file <f>` or `--text <text>` (one of them). An unknown part is an error that lists
the parts there are. Output: `part`, `file`, `chars`.

### desc-build

Fills in the template expressions, puts the markers in, and writes `build\description.bbcode` in the project (or
`--out <file>`). It checks that there is no HTML (`--allow-html` overrides), that the result is UTF-8, warns about
BBCode tags that don't pair up, and checks that the built page splits back into the same parts. Output: `built`,
`chars`, `parts`, `round_trip: true`, and `warnings` when there are any.

### desc-diff

Builds the page and compares it with the live page: `same`, and `parts` with `changed`, `only_on_the_page` and
`only_in_the_project`.

### desc-pull

Shows what changed on the site (`parts`, as for `desc-diff`). With `--write` it takes the site's version of the
parts that changed there into the project:

- only those files and their page.json entries are written; every other part keeps its file, title and template
  expressions;
- what is overwritten is copied to `backups\pull-<time>\` first (output: `written`, `dropped_from_page_json`,
  `backup`);
- a changed part whose file, title or heading uses template expressions is not overwritten, since taking the page's
  text would remove them: the command stops, names those parts, and writes nothing. Copy the change into the file by
  hand, or add `--force` to take the page's text anyway.

### desc-push

Builds the page and replaces the live one through `set-desc`: the check, a backup (in the project's `backups`
folder), the change and the read-back ([[Changing a Description|Changing-a-Description]]). `--dry-run` backs up and
checks and sends nothing. Output: `push` (the `set-desc` result), `parts` and `warnings`.

`desc-push` keeps a copy of what it pushed (`.nat\last_pushed.bbcode` in the project). If the page has been edited on
the site since, the push is refused and lists the changed parts: take them with `desc-pull --write`, or use `--force`
to replace the site's edits. A project that was never pushed or pulled is refused too when the page has text that
isn't in it. The copy is written as soon as the site accepts the new text, so a failed read-back afterwards doesn't
block the next push.

### desc-split

`desc-split --file <saved page>` shows how a saved page splits: `file`, and `parts` with each `part`, its `heading` and
its `chars`. No request.

## A workflow

```powershell
nexus-api-tool save-desc 12345 --dest D:\Pages\
nexus-api-tool desc-split --file D:\Pages\12345-description.bbcode
nexus-api-tool desc-init 12345
nexus-api-tool desc-set 12345 credits --file credits.bbcode
nexus-api-tool desc-build 12345
nexus-api-tool desc-diff 12345
nexus-api-tool desc-push 12345 --dry-run
nexus-api-tool desc-push 12345
```

## Exit codes

0 ok; 1 a check, a build, a refusal (page changed on the site) or a request failed, with the reason; 2 bad arguments;
3 rate limited.

## See also
- [[Changing a Description|Changing-a-Description]]: `save-desc` and `set-desc`
- More tasks: [[I want to ...|I-Want-To]]
