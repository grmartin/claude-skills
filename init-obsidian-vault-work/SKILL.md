---
name: init-obsidian-vault-work
description: Initialize a blank directory into this Obsidian vault's current working setup — folder structure, AGENTS.md, core/community plugin config, and the Terminal + Daily Work Log plugins pinned to the versions in use.
disable-model-invocation: true
---

# Init Obsidian Vault (Work)

Reproduces this vault's current setup — folder structure, `AGENTS.md`, `.obsidian` config, and installed plugins — into a target directory (blank or to-be-created). Pinned to specific versions so every run lands on the same known-good state.

## Pinned versions

- **Terminal** (`terminal`, polyipseity/obsidian-terminal): `3.27.1`
- **Daily Work Log** (`daily-work-log`, seongchan/DailyWorkLog): tag `0.4.1`

Bump these only when explicitly asked — check the two repos' releases/tags and update this section plus the version strings in Steps 5/6 before re-running.

## Before starting

Ask for the **target directory** if not already given — defaults to the current working directory if it's empty or new.

## Steps

### 1. Prepare the target directory

- Create it if it doesn't exist.
- If it isn't empty, stop and confirm with the user before writing into it — this skill assumes a blank vault.

### 2. Create folder structure

`mkdir` inside the target: `Conversations`, `Day Notes`, `Meetings`, `Notes`, `People`, `Prompts`, `SOP`.

### 3. Add AGENTS.md

Copy `assets/AGENTS.md` to `<target>/AGENTS.md` verbatim.

### 4. Initialize `.obsidian/` config

Create `<target>/.obsidian/` and copy in:

- `assets/app.json` → `.obsidian/app.json`
- `assets/appearance.json` → `.obsidian/appearance.json`
- `assets/core-plugins.json` → `.obsidian/core-plugins.json`
- `assets/community-plugins.json` → `.obsidian/community-plugins.json`

Do **not** create `workspace.json` — that's Obsidian's own UI-layout state (open tabs, pane sizes). It regenerates automatically the first time the vault is opened; shipping a copy would carry over stale window/tab IDs from this session.

### 5. Install Terminal (plain release install)

Standard community-plugin install, not a git checkout — this plugin only needs a git working copy if the user later asks to track its source.

```bash
mkdir -p <target>/.obsidian/plugins/terminal
cd <target>/.obsidian/plugins/terminal
curl -fsSL -o main.js       https://github.com/polyipseity/obsidian-terminal/releases/download/3.27.1/main.js
curl -fsSL -o manifest.json https://github.com/polyipseity/obsidian-terminal/releases/download/3.27.1/manifest.json
curl -fsSL -o styles.css    https://github.com/polyipseity/obsidian-terminal/releases/download/3.27.1/styles.css
```

Then copy `assets/terminal-data.json` → `.obsidian/plugins/terminal/data.json` (carries over the configured keymappings and shell profiles).

### 6. Install Daily Work Log (git working copy, pinned tag)

This one is intentionally a git clone, not a release drop — tracked at a specific revision so the source is inspectable and updatable in place.

```bash
cd <target>/.obsidian/plugins
git clone https://github.com/seongchan/DailyWorkLog.git daily-work-log
cd daily-work-log
git checkout 0.4.1
npm install
npm run build
cp dist/main.js ./main.js
```

The repo ships source only. `manifest.json` and `styles.css` are already tracked at the repo root — the build step produces `dist/main.js`, which gets copied up next to them so Obsidian finds all three at the plugin root. Verify all three exist before moving on.

Then copy `assets/daily-work-log-data.json` → `.obsidian/plugins/daily-work-log/data.json` (carries over the configured categories and the `Day Notes` daily-note folder).

### 7. Verify

- `find <target>/.obsidian/plugins -maxdepth 2` should show `terminal/{main.js,manifest.json,styles.css,data.json}` and `daily-work-log/{main.js,manifest.json,styles.css,data.json,...}` (plus its `.git`).
- `cat <target>/.obsidian/community-plugins.json` should list both plugin ids.
- Report the created structure to the user. Don't `git init` the vault root itself — this vault isn't git-tracked (only the `daily-work-log` plugin folder is, at its own remote).

## Non-negotiables

- Never invent plugin versions/repos — the two pins above are the only ones verified; if the user wants a different plugin added, look it up, don't guess a repo URL.
- Never write `workspace.json` — always let Obsidian generate it fresh.
- Terminal stays a plain release install (3 files + data.json); Daily Work Log stays a git working copy — don't swap these two installation methods.
- Stop and confirm before writing into a non-empty target directory.
