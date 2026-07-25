# skills-public

A personal set of [Claude Code](https://claude.com/claude-code) skills, shared publicly.

Each subdirectory is a self-contained skill with a `SKILL.md` describing what it does and when Claude should use it. Drop a skill folder into your own `~/.claude/skills/` (or a project's `.claude/skills/`) to make it available.

## Skills

- **[add-frontmatter](add-frontmatter/SKILL.md)** — Adds or repairs Joplin-style YAML frontmatter (`title`/`created`/`updated`, plus `tags`/`source`/`author` where meaningful) on Markdown files, normalizing tags to be Obsidian-compliant.
- **[generate-obsidian-plugin](generate-obsidian-plugin/SKILL.md)** — Bootstraps a new Obsidian plugin project from the official sample-plugin template: clones it, adds a license, customizes the manifest/package/README, and strips all demo code down to a clean working skeleton.
- **[nightly-journal](nightly-journal/SKILL.md)** — Conducts a short, warm end-of-day interview and turns it into a daily journal note in your Obsidian vault, with wikilinked People/Project notes and memory of past entries.

## Usage

These are [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills) — Markdown files with instructions that Claude loads on demand, either automatically (based on each skill's `description`) or explicitly via `/<skill-name>`.

## License

[Public Domain](LICENSE), in the spirit of [SQLite's blessing](https://www.sqlite.org/copyright.html) — with a CC0 1.0 Universal fallback for jurisdictions that don't recognize public domain dedication.
