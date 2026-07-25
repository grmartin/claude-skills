---
name: generate-obsidian-plugin
description: Bootstrap a brand-new Obsidian plugin project from the official sample-plugin template — clones obsidianmd/obsidian-sample-plugin, adds a LICENSE, customizes manifest.json/package.json/README.md with the plugin's real name/purpose/author, strips all demo/sample code down to a clean working skeleton, and verifies it builds and lints. Use when the user asks to "create a new Obsidian plugin", "scaffold an Obsidian plugin", "generate new obsidian plugin", "start a new Obsidian plugin project", or "bootstrap an Obsidian plugin".
---

# Generate New Obsidian Plugin

Bootstraps a new Obsidian plugin project directory into a clean, working,
de-sample-ified starting point — re-runnable for any new plugin idea, in any
target directory (an existing empty folder or one to be created).

This captures a workflow validated in a real session (the "TOC Block" plugin)
— follow it faithfully rather than improvising a different bootstrap
approach.

## Before starting: gather inputs

If not already given in the user's request, ask for:

1. **Plugin name** (e.g. "TOC Block") — used for `manifest.json` `name`,
   README title, and derived class names.
2. **Purpose** — a one- or two-sentence description of what the plugin does.
   Used verbatim (or lightly trimmed) as the `manifest.json`/`package.json`
   `description` and the README's opening line.
3. **Target directory** — defaults to the current working directory if it
   looks like an empty/new project folder; otherwise ask.
4. **License** — default to **MIT** unless the user says otherwise or their
   memory/CLAUDE.md records a different standing preference. Check
   `~/.claude/CLAUDE.md` for a stated license preference before assuming MIT.

Derive from the plugin name:
- `kebab-id`: kebab-case version (e.g. "TOC Block" → `toc-block`), used for
  `manifest.json` `id` and `package.json` `name`.
- `PascalName`: PascalCase version (e.g. "TOC Block" → `TocBlock`), used to
  build class names like `TocBlockPlugin`, `TocBlockSettings`,
  `TocBlockSettingTab`.

Never guess or fabricate `authorUrl`, `fundingUrl`, or repo URLs. Only set
fields you actually have real values for — omit them rather than invent
placeholders.

## Steps

### 1. Confirm/prepare the target repo

- If the target directory doesn't exist, create it.
- If it has no `.git`, run `git init`. **Do not** re-init or touch an
  existing `.git` — this must layer onto any existing repo state without
  destroying history.
- Get the author identity from `git config --global user.name` (and
  `user.email` if needed) — this is the "global author name" to use
  everywhere below. Don't ask the user to retype it if git already has it.

### 2. Add LICENSE

Write a `LICENSE` file at the repo root using the chosen license (MIT unless
told otherwise), with the git global `user.name` as copyright holder and the
current year. Standard MIT boilerplate text, e.g.:

```
MIT License

Copyright (c) <year> <author>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

If the chosen license isn't MIT, use the correct standard text for that
license instead, still with the real author name and year.

### 3. Clone the sample plugin and merge it in

The official template is the spec-adjacent starting point — always use it
rather than hand-rolling plugin boilerplate:

```bash
git clone --depth 1 https://github.com/obsidianmd/obsidian-sample-plugin.git <scratch-dir>
rsync -av --exclude='.git' --exclude='LICENSE' <scratch-dir>/ <target-dir>/
rm -rf <scratch-dir>
```

- Clone to a scratch/temp directory (use the session's scratchpad if one is
  configured), never directly into the target — a direct `git clone` will
  fail or clobber the target's own `.git`.
- **Always exclude `.git` and `LICENSE`** from the copy — the target repo
  keeps its own git history, and its own LICENSE (from step 2) must not be
  overwritten by the template's (it ships 0BSD).

### 4. Install deps and clear vulnerabilities

```bash
npm install
npm audit fix
```

Run `npm audit` first if you want to report what was found/fixed. Only use
`npm audit fix --force` if the plain fix doesn't clear everything AND the
resulting version bumps are dev-only tooling (eslint/build deps) — check
before forcing anything that could be a breaking change, and tell the user
what changed.

### 5. Customize `manifest.json`

Set:
- `id`: `<kebab-id>`
- `name`: `<plugin name as given>`
- `description`: the purpose, as a clean single sentence
- `author`: git global `user.name`
- leave `version`/`minAppVersion`/`isDesktopOnly` as the template defaults
  (`1.0.0`, `1.0.0`, `false`) unless told otherwise
- **omit** `authorUrl` and `fundingUrl` entirely rather than reuse the
  template's Obsidian-owned placeholder URLs

### 6. Customize `package.json`

Set:
- `name`: `<kebab-id>` (match the manifest `id`)
- `description`: same as manifest
- `author`: git global `user.name`
- `license`: matching whatever was chosen in step 2 (e.g. `"MIT"`) — the
  template ships `"0-BSD"`, which must be changed to match the real LICENSE
  file, not left mismatched
- `keywords`: a few relevant terms (e.g. `"obsidian"`, `"obsidian-plugin"`,
  plus 1-2 terms specific to what the plugin does)

### 7. Rewrite `README.md`

Replace the sample's generic content with:
- `# <plugin name>` title
- One-line purpose description (from the gathered purpose)
- A **Status** section: early development, bootstrapped from the official
  sample plugin, not yet functional/published
- Keep and lightly trim the template's genuinely reusable boilerplate:
  Development (`npm i`, `npm run dev`, `npm run build`, `npm run lint`),
  Testing-in-a-vault (copy/symlink into
  `VaultFolder/.obsidian/plugins/<kebab-id>/`), and Releasing sections
- Drop the "First time developing plugins?" and "Adding your plugin to the
  community plugin list" filler aimed at template newcomers
- `## License` section linking `[<License>](LICENSE)`

### 8. Clean-slate the source

This is the step most tempting to skip or half-do — don't. The goal is a
plugin skeleton with **zero** sample/demo behavior left in it, ready for real
feature work.

In `src/settings.ts`:
- Rename `MyPluginSettings` → `<PascalName>Settings`
- Rename `SampleSettingTab` → `<PascalName>SettingTab`
- Don't invent placeholder settings fields. Default to an **empty** settings
  type: `export type <PascalName>Settings = Record<string, never>;` with
  `DEFAULT_SETTINGS = {}`, and have `display()` render a simple
  `containerEl.createEl('p', { text: 'No settings yet.' })` rather than a
  fake "Settings #1 / It's a secret" example field. Use sentence case for any
  UI text (the `obsidianmd/ui/sentence-case` lint rule enforces this) — avoid
  starting the string with the plugin's own capitalized name if that trips
  the rule; reword instead of fighting the linter.

In `src/main.ts`:
- Rename `MyPlugin` → `<PascalName>Plugin`
- Update imports to match the renamed settings exports
- **Strip all sample/demo code**: the ribbon icon + click Notice, the status
  bar item, all three demo commands (`open-modal-simple`,
  `replace-selected`, `open-modal-complex`), the `SampleModal` class, the
  global DOM click listener, and the `registerInterval` console logger.
- `onload()` should end up reduced to just:
  ```ts
  async onload() {
  	await this.loadSettings();
  	this.addSettingTab(new <PascalName>SettingTab(this.app, this));
  }
  ```
- Keep `onunload()`, `loadSettings()`, `saveSettings()` as-is (unchanged
  logic from the template, just retyped to the renamed settings type).
- Do not add the actual feature logic (the real plugin behavior) unless the
  user has separately asked for it — this step produces a clean, empty
  skeleton, not a first feature.

### 9. Verify

```bash
npm run build   # tsc typecheck + esbuild production bundle
npm run lint     # eslint, including eslint-plugin-obsidianmd rules
```

- Fix cheap, obvious lint warnings yourself (e.g. sentence-case text) by
  rewording — re-run lint after to confirm clean.
- Don't over-engineer fixes for structural/API-level suggestions that need
  real configuration to make sense (e.g. a lint hint to adopt a newer
  declarative settings API when there are no settings yet). Note these as
  known follow-ups in your summary instead of implementing them speculatively.
- If `npm run build` fails, fix the actual TypeScript error — don't loosen
  `tsconfig.json` or add `any` casts to make it pass.

### 10. Report, don't commit

Summarize what was created/changed (LICENSE, manifest/package/README
customization, renamed classes, stripped demo code, build+lint status).
**Do not run `git add`/`git commit`** — leave staging and committing to the
user's explicit instruction, per standard git safety practice.

## Non-negotiables (things to not regress on)

- Never fabricate `authorUrl`/`fundingUrl`/repo URLs.
- Never overwrite an existing `.git` or an already-chosen LICENSE with the
  template's own `.git`/0BSD `LICENSE`.
- Never leave `package.json`'s `license` field mismatched against the actual
  `LICENSE` file.
- Never leave sample/demo code (ribbon icon, demo commands, SampleModal,
  interval logger) in place after the "clean slate" step — it must be fully
  gone, not just renamed.
- Never invent placeholder settings fields "for later" — start empty and let
  real settings get added when the feature that needs them exists.
- Never auto-commit at the end of this flow.
