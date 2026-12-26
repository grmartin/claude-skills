# AGENTS.md

This directory is an **Obsidian vault** (see `.obsidian/`), not a code project. Treat contents as Markdown notes with wikilinks and YAML frontmatter, not source code.

## Structure

- `Conversations/`
- `Day Notes/` — daily notes, tracked by the Daily Work Log plugin (`dailyNoteFolder`)
- `Meetings/`
- `Notes/`
- `People/`
- `Prompts/`
- `SOP/`

## Conventions

- Use Obsidian-flavored Markdown: `[[wikilinks]]` for internal references, YAML frontmatter for metadata (title/created/updated/tags).
- Tags should be Obsidian-compliant: PascalCase, no spaces (hyphens/underscores are fine).
- Prefer editing/adding `.md` notes over introducing non-vault file types unless asked.

## Community plugins

- **Terminal** (`terminal`, polyipseity) — integrated shell/console in Obsidian.
- **Daily Work Log** (`daily-work-log`, seongchan/DailyWorkLog) — installed as a git working copy under `.obsidian/plugins/daily-work-log/` (not a plain release drop), pinned to a release tag, and built locally (`npm install && npm run build`, built `dist/main.js` copied to the plugin root). Update by fetching a newer tag and rebuilding, not by replacing the folder.
