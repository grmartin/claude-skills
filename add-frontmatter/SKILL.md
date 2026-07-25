---
name: add-frontmatter
description: Add or repair Joplin-style YAML frontmatter (title/created/updated, plus tags/source/author where meaningful) on one or more Markdown files, normalizing tags to be Obsidian-compliant (PascalCase, no spaces — hyphens and underscores are fine). Use when the user asks to "add frontmatter", "add front matter to X", runs "/add-frontmatter", asks to fix a file missing frontmatter, or wants existing frontmatter made Obsidian-compatible.
---

# Add Frontmatter

Adds or repairs a Joplin-style YAML frontmatter block on Markdown files,
while also satisfying Obsidian's stricter tag rules (no literal spaces in a
tag). The full field/format spec this skill implements is bundled at
[`reference/joplin-frontmatter-spec.md`](reference/joplin-frontmatter-spec.md)
in this skill's own directory — read it once at the start of a run if you
need the exact field list or date format; nothing else outside this skill
folder is required for it to work.

This skill is project-agnostic. Before assuming defaults, check whether the
current project defines its **own** frontmatter convention (e.g. a
`CLAUDE.md`, `CONTRIBUTING.md`, `README`, or an existing frontmatter-audit
script/CI check) and follow that project's rule if one exists — the bundled
spec is the fallback when no project-specific convention is found.

## Scope resolution

`args` is a list of paths (files and/or directories):

- **File(s)** — operate on exactly those files.
- **Directory** — recurse for `*.md`/`*.MD`. Skip `.git`, `node_modules`,
  and any directory that is clearly a vendored/third-party tree (its own
  `.git`, listed in `.gitmodules`, or named like `vendor/`) by default —
  mass-editing third-party or pre-existing content wasn't requested. If the
  project's own docs (see above) name additional directories that predate
  or are exempt from its frontmatter rule, skip those too. Mention any
  skipped files/directories in your final report so the user can opt in
  explicitly.
- **No args** — ask the user which file(s) they mean rather than guessing.

## Per-file procedure

1. **Read the file.** Check whether it already starts with a `---` line
   followed by a closing `---` line (an existing frontmatter block).

2. **Determine `title`.**
   - Prefer the file's first `# H1` heading text.
   - Otherwise derive from the filename: strip the extension, replace `-`/`_`
     with spaces.
   - If a frontmatter block already exists with a `title:`, keep it as-is —
     don't overwrite a human-chosen title.

3. **Determine `created` / `updated`.** Format is always
   `YYYY-MM-DD HH:MM:SSZ` (UTC — see the bundled spec for why).
   - If the file is tracked in git, use its history:
     ```
     git log --follow --format=%aI -- <file>
     ```
     The **last** line (oldest) → `created`; the **first** line (newest) →
     `updated`. Convert each ISO timestamp to UTC and reformat.
   - If the file is untracked (new), not in a git repo at all, or git has no
     history for it, use the current UTC date/time for both.
   - If a frontmatter block already exists:
     - Keep its `created` unchanged (creation date shouldn't drift).
     - Refresh `updated` only if you're actually changing the file's body in
       this same pass — don't bump `updated` on a no-op run.

4. **Determine `tags`** (optional field — only include it if tags are
   warranted).
   - If a frontmatter block already exists with `tags:`, keep the same set of
     tags but **normalize each one** per the Obsidian rule below.
   - If there is no existing `tags:` and the right tags aren't obvious from
     the file's heading/content/directory, don't invent them — ask the user,
     or omit the field (mirrors the Joplin exporter, which only writes `tags`
     when the note has some).

   **Obsidian tag normalization** (applies to every tag, new or existing):
   - Split the raw tag on whitespace, `-`, and `_` into words.
   - Capitalize each word's first letter (PascalCase) and re-join.
   - If the original tag used a `-` or `_` separator between words, you may
     preserve that separator (e.g. `sci-fi` → `Sci-Fi`); when there was no
     separator (plain multi-word phrase), join with no separator at all
     (e.g. `speech patterns` → `SpeechPatterns`).
   - Never leave a literal space in a tag — that's the one hard rule
     (Obsidian splits tags on whitespace, silently breaking anything with a
     space in it).
   - Examples: `joplin` → `Joplin`, `character research` → `CharacterResearch`,
     `speech_style` → `SpeechStyle` or `Speech_Style` (either is valid — pick
     the form closest to the original), `NSFW` stays `NSFW` (already
     acceptable — don't mangle existing all-caps acronyms into `Nsfw`).

5. **Determine `source` / `author`** — only add these when they're actually
   meaningful for the file (e.g. `source:` for content clipped from a URL,
   `author:` when a specific person or AI service authored the text). Don't
   pad the block with empty or guessed values.

6. **Write the block.**
   - New block: insert at the very top of the file, delimited by `---`
     lines, with a **blank line** between the closing `---` and the body
     (required by the spec — without it, importers treat the whole rest of
     the file as frontmatter).
   - Existing block: edit fields in place; don't create a second block or
     duplicate keys. Extra, non-standard keys already in the block (e.g. a
     skill-loader's own `name:`/`description:`) are fine to leave untouched —
     the spec permits and importers ignore extra fields.
   - Field order: `title`, `created`, `updated`, `tags`, then `source`/
     `author` if present (see the full example in the bundled spec file).

7. **Verify.** Re-read the written file and confirm: it starts with `---`,
   has a closing `---`, a blank line follows it, and `title`/`created`/
   `updated` are all present. If the project has its own automated
   frontmatter checker (referenced in its `CLAUDE.md`, a `package.json`
   script, or a pre-commit/CI hook you noticed earlier), run that too as a
   second check.

## Report back

List each file touched, whether frontmatter was newly added vs. repaired,
and any tags that were normalized (old → new form) so the user can catch a
normalization they disagree with. List any files skipped due to the
directory exemptions above.
