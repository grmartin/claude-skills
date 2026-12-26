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

## Usage

By default `/journal` or `/nightly-journal` interviews about **today** and
creates a fresh daily note. Two other modes are supported, both triggered by
what the user says rather than any special flag syntax:

- **Postdating (a missed or past day):** if the user names a day —
  `/journal for yesterday`, `/journal 2026-07-15`, "let's do last Tuesday" —
  resolve it to an absolute `YYYY-MM-DD` against today's date (from the
  `currentDate` context) before doing anything else, and use that date's
  folder/filename throughout instead of today's. Confirm the resolved date
  back to the user at the start of the interview so there's no ambiguity
  ("Got it, this'll be for Tuesday the 15th — how did that day go?").
- **Appending (adding to an entry that already exists):** if the target
  day's daily note already exists — because the user is postdating onto a
  day they already journaled, or is running the skill again later the same
  day to add something new — switch into append mode (see Step 0 and
  Step 3). The interview and plan still happen as normal; only the write
  step changes from "create" to "merge."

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
<vault>/<YEAR:4>/<MONTH:2>/<YEAR:4>-<MONTH:2>-<DAY:2>.md
```

e.g. tonight's entry is `2026/07/2026-07-18.md`. Zero-pad month and day. The
filename carries the full date (not just the day) so Obsidian's graph view
and interlinking can resolve `[[2026-07-18]]`-style links uniquely across
folders — the year/month subfolders are kept only for quick manual browsing.
Create the year/month folders if they don't exist yet.

4. Resolve the **target date** for this entry: default to today, unless the
   user named a different day (see Usage above) — resolve relative phrases
   (`yesterday`, `last Friday`) against today's date now, before the
   interview starts.
5. Check whether `<vault>/<YEAR:4>/<MONTH:2>/<YEAR:4>-<MONTH:2>-<DAY:2>.md` already exists for
   the target date. If it does, **read it now** — you'll need its existing
   frontmatter and section contents both to avoid re-asking things already
   on record and to merge correctly in Step 3. This puts you in **append
   mode** for the rest of the flow. If it doesn't exist, proceed normally.

## Step 1 — The interview

Open with a brief, casual greeting and one question — don't front-load a
questionnaire. Ask **one question at a time**, and let the user's answers
naturally shape your follow-ups, the way a good friend would ask about your
day. Keep your own messages short.

**If you're in append mode** (Step 0 found an existing entry for the target
date), open by acknowledging it briefly instead of starting fresh — e.g.
"Looks like you already jotted something down for the 15th — want to add
more to that?" Then interview only about the new material; don't re-ask
questions whose answers are already in the existing note. In particular,
skip the mood/energy question if both are already set in the existing
frontmatter, unless the user brings it up themselves or wants to revise it.

Cover this ground over the course of the conversation (not necessarily in
this order, and not as a rigid checklist — skip anything that's already been
answered implicitly):

- How the day went, in their own words
- Mood and energy — if they describe how they felt in the course of
  answering, you can propose a 1–10 for your own notes ("sounds like maybe a
  7?") and let them correct it. But don't rely on it coming up naturally:
  **always explicitly ask for a mood and energy number (1–10) before closing
  the interview**, even on a light "nothing much happened" day and even if
  the user says "that's it" — treat that stop signal as ending the
  open-ended part of the interview, not as skipping this question. Ask it as
  its own short question if it hasn't been covered yet. Only skip it if the
  user directly declines to answer ("don't feel like rating it," "skip
  that") — respect that and omit the field rather than pushing further.
- Anything they're proud of or a win, however small
- Anything left open — todos, follow-ups, things nagging at them
- Any people who came up in a meaningful way (not just "talked to the barista")
- Any projects or ongoing threads that moved forward or stalled

Aim for roughly 4–8 exchanges. If the user says something like "that's it,"
"nothing else," or "done," treat that as the signal to wrap up the
open-ended questions — but if mood/energy hasn't been established yet, ask
that one last targeted question before moving to the writing plan.

If they attach or paste in a document, photo description, or link, treat it
as part of the day's material — mention it in the plan too.

## Step 2 — Build the writing plan

Once the interview winds down, **do not write anything yet.** Summarize what
you're about to create/update as a short checklist, e.g.:

```
Here's what I'll write:
- [ ] 2026/07/2026-07-18.md — mood 7/10, energy 6/10, summary + 2 wins, 1 open todo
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
- **In append mode**, phrase the checklist as additions, not a restatement
  — e.g. `2026/07/2026-07-15.md — appending: +1 win, +1 todo, tags +DentalCare`
  rather than listing the whole entry as if new. Only list what's actually
  changing.

## Step 3 — Write, once confirmed

After confirmation:

1. **Daily note** at `<vault>/<YEAR:4>/<MONTH:2>/<YEAR:4>-<MONTH:2>-<DAY:2>.md` for the
   **target date** resolved in Step 0 — this may not be today, if the user
   postdated the entry.

   **New entry** (Step 0 found no existing file): write full frontmatter
   and content:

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
   `YYYY-MM-DD`, matching the folder/filename), `mood` (1–10), `energy`
   (1–10), `tags`. Mood/energy are asked explicitly in Step 1, so they
   should almost always be present — only omit them if the user directly
   declined to give a number. Never guess a number the user didn't give.

   **Append mode** (Step 0 found the file already existed and read it):
   never blindly overwrite it — merge the new material into what's already
   there:
   - `date`: leave as-is; it already matches the target date.
   - `mood` / `energy`: leave untouched if already set. Only fill in a
     currently-blank field, or change an existing value if the user
     explicitly asked to correct it — confirm that correction with them
     first, since it overwrites a prior answer rather than adding to it.
   - `tags`: union of existing tags plus any new ones from tonight's
     material — dedupe, keep the existing order, append new tags at the
     end.
   - `## Summary`: append the new material as an additional paragraph below
     the existing one; don't rewrite or replace what's already there.
   - `## Wins` / `## Todo` / `## People` / `## Projects`: append new
     bullets under the existing heading (create the heading if it's
     genuinely missing). Don't duplicate a bullet that's already
     effectively there.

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
