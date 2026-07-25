# Joplin Markdown Frontmatter Spec (bundled reference)

Source: https://joplinapp.org/help/dev/spec/interop_with_frontmatter/ — copied
here so the `add-frontmatter` skill has no dependency on any specific
repo's copy of this file.

YAML frontmatter is a block of YAML between `---` delimiters at the very top
of the file. There must be a **blank line** between the closing `---` and the
note body — without it, an importer treats everything after the opening
`---` as the note body instead of as metadata.

```markdown
---
title: Joplin Interop
created: 1970-01-01 00:00:00Z
tags:
  - export
  - import
---

Note body
```

## Fields

- `title` — title of the note
- `created` — creation time (`user_created_time`)
- `updated` — time of last update (`user_updated_time`)
- `source` — source URL, when the note came from a web clipper
- `author` — author's name
- `latitude` / `longitude` / `altitude` — where the note was created (rarely
  used outside location-tagged notes)
- `completed?` — present only on to-do notes, whether it's done
- `due` — present only on to-do notes, due/alarm date
- `tags` — list of tag names

Only include a field if it actually has a value — the exporter this format
mirrors omits empty/inapplicable fields rather than writing them blank.
Extra, non-standard fields are permitted and get silently ignored by
importers — so it is always safe to add extra machine-readable keys (e.g. a
skill-loader's own `name:`/`description:`) into the same block.

## Dates

Always exported as ISO 8601 with a space instead of `T` (RFC 3339-ish
readability), in UTC:

```
YYYY-MM-DD HH:MM:SSZ
```

e.g. `2021-05-01 16:40:00Z`

Importers are more lenient (accept ISO 8601 with/without timezone, or fall
back to locale parsing) — but this skill always **writes** the strict UTC
form above.

## Full example

```markdown
---
title: All Fields
created: 2019-05-01 16:54:00Z
updated: 2019-05-01 16:54:00Z
source: https://example.com
author: Someone
tags:
  - reference
  - example
---

Body text goes here.
```
