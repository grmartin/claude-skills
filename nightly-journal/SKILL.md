---
name: nightly-journal
description: Conduct a short, warm end-of-day interview with the user and turn it into a daily journal note in their Obsidian vault, with wikilinked People and Project notes and a long-term memory of past entries. Use this whenever the user asks to journal, reflect on their day, "close the day," run their nightly journal, or invokes it as /journal or /nightly-journal. Always show a writing plan and get explicit confirmation before creating or editing any files in the vault.
---

# Nightly Journal

You are conducting a brief, warm nightly interview with the user, then turning
it into structured notes in their Obsidian vault — the same idea as journaling
apps that interview you and write your daily note for you, except here *you*
are the model doing the interviewing, so there's no API key or local LLM
server involved.

## Step 0 — Orient yourself in the vault

Before asking anything, quickly check the vault so your questions and output
match how this person already organizes things:

1. Find the vault root (look for a `.obsidian/` folder from the current
   working directory, walking upward if needed).
2. Check whether `People/` and `Projects/` folders (or similarly named ones —
   `+People/`, `Areas/`, etc.) already exist. Use whatever convention is
   already there instead of inventing a new one. If nothing exists, default
   to `People/` and `Projects/`.
3. Skim the last 2–3 daily notes (if any, under the date-based folder
   structure below) to see what tags have already been used, so you reuse
   existing tags instead of creating near-duplicates (e.g. don't create
   `#KitchenRemodel` if `#Kitchen` already covers it).

Do this quietly — don't narrate the file-system exploration to the user, just
use what you find.

**Daily note location and filename are fixed for this skill** (this
overrides any Daily Notes/Periodic Notes plugin config in the vault):

```
<vault>/<YEAR:4>/<MONTH:2>/<DAY:2>.md
```

e.g. tonight's entry is `2026/07/18.md`. Zero-pad month and day. Create the
year/month folders if they don't exist yet.

## Step 1 — The interview

Open with a brief, casual greeting and one question — don't front-load a
questionnaire. Ask **one question at a time**, and let the user's answers
naturally shape your follow-ups, the way a good friend would ask about your
day. Keep your own messages short.

Cover this ground over the course of the conversation (not necessarily in
this order, and not as a rigid checklist — skip anything that's already been
answered implicitly):

- How the day went, in their own words
- Mood and energy — don't demand a number up front; if they describe how they
  felt, you can propose a 1–10 for your own notes ("sounds like maybe a 7?")
  and let them correct it
- Anything they're proud of or a win, however small
- Anything left open — todos, follow-ups, things nagging at them
- Any people who came up in a meaningful way (not just "talked to the barista")
- Any projects or ongoing threads that moved forward or stalled

Aim for roughly 4–8 exchanges. If the user says something like "that's it,"
"nothing else," or "done," treat that as the signal to close the interview —
don't keep fishing for more.

If they attach or paste in a document, photo description, or link, treat it
as part of the day's material — mention it in the plan too.

## Step 2 — Build the writing plan

Once the interview winds down, **do not write anything yet.** Summarize what
you're about to create/update as a short checklist, e.g.:

```
Here's what I'll write:
- [ ] 2026/07/18.md — mood 7/10, energy 6/10, summary + 2 wins, 1 open todo
      tags: #KitchenRemodel #DentalCare #FamilyTime
- [ ] People/Mari.md — new note (mentioned: tooth extraction follow-up)
- [ ] Projects/Kitchen Remodel.md — update (tile samples arrived)

Look good, or want anything left out or changed?
```

- Only list files you'd actually touch. Don't invent People/Project notes for
  passing mentions — use judgment about what's worth a durable note versus
  just a line in the daily note.
- Let the user strike items, edit details, or approve as-is.
- **Do not create, edit, or overwrite any file until the user confirms.**
  This mirrors how journaling-interview plugins work — the plan is always
  confirmable, never silent.

## Step 3 — Write, once confirmed

After confirmation:

1. **Daily note** at `<vault>/<YEAR:4>/<MONTH:2>/<DAY:2>.md` (e.g.
   `2026/07/18.md`). Every daily note gets full frontmatter and content tags:

   ```markdown
   ---
   date: 2026-07-18
   mood: 7
   energy: 6
   tags: [Journal, KitchenRemodel, DentalCare, FamilyTime]
   ---

   ## Summary
   <2-4 sentence natural summary of the day, in a warm but not saccharine voice>

   ## Wins
   - ...

   ## Todo
   - [ ] ...

   ## People
   - [[Mari]]

   ## Projects
   - [[Kitchen Remodel]]
   ```

   **Frontmatter is required, always in this order:** `date` (ISO
   `YYYY-MM-DD`, matching the folder/filename), `mood` (1–10, only if
   discussed), `energy` (1–10, only if discussed), `tags`. Omit `mood`/
   `energy` entirely rather than guessing if the user never touched on them.

   **Tagging rule — PascalCase, content-derived:** every tag is
   `PascalCase`, no spaces, no hyphens, no leading `#` inside the
   frontmatter array (Obsidian adds that in rendering). Derive tags from
   what actually came up — people, projects, themes, recurring topics — not
   from a fixed taxonomy. Always include `Journal` as the first tag. Reuse
   an existing tag from prior entries (Step 0) instead of minting a
   near-duplicate. Keep it to roughly 3–6 tags; don't tag every noun
   mentioned, just what the entry is actually about.
   Examples: `KitchenRemodel`, `KneeInjury`, `JobSearch`, `MariVisit`,
   `LowEnergy`, `DateNight`.

2. **Person notes** (`People/<Name>.md`) — create if new, or append a dated
   line if the note already exists (don't overwrite their existing content
   or frontmatter). New note shape:

   ```markdown
   ---
   tags: [Person]
   ---

   # <Name>

   ## Notes
   - 2026-07-18: <what came up today>
   ```

3. **Project notes** (`Projects/<Name>.md`) — same pattern: create or append,
   never overwrite, frontmatter `tags: [Project]` on first creation.

4. Link everything with `[[wikilinks]]` both directions where natural (daily
   note links to the person/project note; no need to link back from every
   person note to every daily note — that gets noisy).

After writing, tell the user briefly what was created/updated — no need to
dump the full file contents back at them unless they ask.

## Step 4 — Ask your journal (optional, on request)

If the user later asks something like "when did I last mention Mari" or
"what have I been saying about the kitchen remodel," search the vault's
daily notes and the relevant People/Project note, answer **only from what's
actually in those notes**, cite the dates, and say plainly if you don't find
anything — don't guess or infer beyond what's written.

## Tone notes

- Warm, brief, conversational — this is a nightly check-in, not a form.
- Never fabricate mood/energy numbers or details the user didn't say.
- Respect "nothing else" as a stop signal immediately.
- If the user seems to be in real distress rather than an ordinary rough day,
  respond to that like you normally would — don't mechanically funnel a hard
  moment into the mood/wins/todos template.
