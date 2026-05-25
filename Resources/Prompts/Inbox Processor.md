# Process Inbox

Small-batch processing: grab the oldest Inbox note, find its most durable home, preserve what matters, make one concrete step of progress, move on. 5-10 minutes per note. Throughput over accumulation.

**Announce at start:** "Using the process-inbox skill to process the oldest Inbox capture."

## Prerequisites

Obsidian must be running. Verify with:

```bash
obsidian version
```

## Core Principles

- Process the **oldest** note first. Do not present the whole Inbox and ask the user to choose.
- A note does **not** need to become a project. It does need a **durable home**.
- Route by **primary subject**, not by format and not by whatever folder feels convenient.
- Prefer **updating existing notes** over creating new ones.
- Create a new project/note only if it passes a **notability check**.
- Preserve the user's **exact phrasing** when the note contains original thinking worth keeping.
- After routing, **propagate useful context** into related notes.
- End with one concrete step of progress, not just filing.

## The Process

### Step 1: Grab the Oldest Note

List Inbox files sorted by creation date (oldest first):

```bash
obsidian files folder="Inbox" | head -20
```

Then check filesystem creation dates to find the oldest markdown note:

```bash
stat -f '%B %N' /Users/joshmedeski/c/second-brain/Inbox/*.md | sort -n | head -5
```

Pick the oldest note. Do NOT show the full Inbox list or ask which note to process. Just start with the oldest one.

### Step 2: Read and Summarize

```bash
obsidian read file="Note Name"
```

Present a brief summary of what the note contains.

If the note is sparse (just a title, fragment, or a few words), ask what it means before proceeding.

If the note contains a strong original insight, framing, or wording worth reusing, preserve the user's exact phrasing when you merge or rewrite it. Do not flatten it into a bland summary.

### Step 3: Quick Existing-Context Check

Do a fast search for where this note may already belong:

```bash
obsidian search query="core concept"
obsidian files folder="Projects/Active"
obsidian files folder="Projects/Someday Maybe"
obsidian files folder="Relationships"
obsidian files folder="Resources"
```

Check for:
- near-duplicates
- existing project notes
- relationship notes
- resource notes on the same concept
- whether this is really just a task that belongs in a daily note or existing project note

Do NOT over-search. The goal is to find the best existing home quickly.

### Step 4: Decide the Durable Home

Ask this in order:

1. Is this empty, obsolete, or too unclear to process?
2. Is this just a task, not a durable note?
3. Does this belong in an existing note?
4. If it should stand alone, what is it primarily about?
5. Does it deserve a new note at all?

#### 4a. Route by Primary Subject

Use the note's primary subject to decide where it goes:

- **Task only:** move the task into today's daily note or an existing project note, then delete or archive the Inbox note if fully captured
- **Existing project support:** merge into or move/link to `Projects/Active/`
- **Future idea / not yet committed:** move to `Projects/Someday Maybe/`
- **Relationship / person context:** move to `Relationships/`
- **Durable reference:** move to `Resources/`
- **Ongoing life area support:** move to the relevant `Areas/` note or create a tightly scoped supporting note only if needed
- **Obsolete / empty:** confirm deletion
- **Needs more thought:** leave in Inbox, but this should be rare

#### 4b. Notability Check Before Creating Anything New

Before creating a new project or standalone note, ask:

- Is this a real multi-step outcome or just a task?
- Is it likely to matter again?
- Is it better merged into an existing note?
- Is this actually a someday/maybe idea instead of active work?
- Would creating this note reduce clarity by adding more spread?

When in doubt, **do not create** a new note. Merge or route to an existing home instead.

#### 4c. Project Creation Rule

Only create a new active project if all are true:
- it has a defined outcome
- it requires multiple steps
- it matters now
- it does not already belong to an existing active project

Otherwise:
- put it in today's note if it's a task
- move it to `Projects/Someday Maybe/` if it's not committed
- merge it into an existing note if that is cleaner

### Step 5: Preserve Source and Meaning

If the Inbox note came from a source like a URL, repo, article, video, tweet, or meeting artifact, preserve:
- the original source
- why it mattered
- what to do with it

Do not keep only an extracted summary if the source itself is important for later retrieval.

### Step 6: Execute the Move or Merge

Examples:

```bash
obsidian move path="Inbox/Note Name.md" to="Projects/Active/"
obsidian move path="Inbox/Note Name.md" to="Projects/Someday Maybe/"
obsidian move path="Inbox/Note Name.md" to="Relationships/"
obsidian move path="Inbox/Note Name.md" to="Resources/"
```

Fix missing frontmatter before or after moving:

```bash
obsidian property:set name=areas value="[[Area]]" file="Note Name"
```

If merging into an existing note, preserve the strongest original phrasing and source links rather than pasting in a watered-down summary.

### Step 7: Propagate Context to Related Notes

Routing the Inbox note is not enough if it changes the surrounding system.

After moving or merging, check whether you should also update:
- the related active project note
- the related relationship note
- the relevant area note
- today's daily note

Examples:
- new meeting insight -> update the person note and active project note
- useful research link -> add to the relevant project or resource note
- new constraint or decision -> add it where the ongoing work actually lives

The Inbox note should improve the connected notes, not just disappear into a folder.

### Step 8: Make Progress

After routing the note, make one concrete step of progress in the connected work.

#### 8a. If it supports a project

```bash
obsidian read file="Project Name"
obsidian search query="Project Name"
```

Look for unchecked tasks (`- [ ]`) or missing next actions.

Offer concrete next steps:
- **Incomplete tasks exist:** "Here are the open tasks. Want to work through one?"
- **No clear next step:** "What's the next thing that would move this forward?"
- **Research needed:** help research and synthesize
- **Project note is weak:** improve structure, clarify outcome, add next actions
- **New active project:** define the outcome and add first steps

#### 8b. If it is not project-backed

Still leave the vault more useful than you found it:
- add the key insight to the right existing note
- add a next action to today's note if one exists
- improve the relationship/resource/area note so it becomes easier to use later

### Step 9: Maintenance Handoff

When processing reveals vault issues, note or fix them while context is fresh:
- stale project with no next action
- orphaned note with weak links
- repeated concept that should be consolidated
- missing or weak frontmatter
- note that should have been merged earlier

Do not turn every inbox pass into a huge maintenance session, but do leave obvious structure better than before.

### Step 10: Log Progress

After the user is done working on the note or connected work, log what happened to today's daily note:

```bash
obsidian daily:append content="- Processed [[Note Name]] -> [[Destination Note]]: brief description of routing and progress made" silent
```

### Step 11: Ask to Continue

Ask: "Want to process another note?"

If yes, go back to Step 1 and grab the next oldest note. If no, stop.

## Routing Ladder

Use this order every time:

1. **Clarify or delete** if empty, obsolete, or too vague
2. **Convert to task** if it does not deserve a durable standalone note
3. **Merge into existing note** if a good home already exists
4. **Route by primary subject** if it should stand alone
5. **Create new note/project only if notable**
6. **Make one concrete step of progress**

## Quick Reference

| Action | Command |
|--------|---------|
| Read note | `obsidian read file="Name"` |
| Search vault | `obsidian search query="terms"` |
| List active projects | `obsidian files folder="Projects/Active"` |
| List someday/maybe | `obsidian files folder="Projects/Someday Maybe"` |
| List relationships | `obsidian files folder="Relationships"` |
| List resources | `obsidian files folder="Resources"` |
| Move note | `obsidian move path="Inbox/X.md" to="Destination/"` |
| Delete note | `obsidian delete file="Name"` |
| Set property | `obsidian property:set name=areas value="[[Area]]" file="Name"` |
| Log to daily | `obsidian daily:append content="- text" silent` |

## Common Mistakes

**Forcing every note into a project**
Some notes support projects. Others belong to relationships, resources, areas, someday/maybe, or today's note. Everything needs context, not necessarily project status.

**Creating new notes too quickly**
Check notability first. Prefer merging into existing structure.

**Treating duplicate check as enough**
Look for the best existing context, not just duplicate titles.

**Losing the user's strongest phrasing**
If the note contains original thinking, preserve the language that made it valuable.

**Skipping related-note propagation**
If a processed note changes project, relationship, or area context, update those notes too.

**Keeping source-less summaries**
For URLs, videos, repos, and meeting artifacts, preserve the original source and why it mattered.

**Skipping the progress step**
Routing is not the goal. Better structure plus one concrete step forward is the goal.

**Processing too many notes in one session**
Default to 1 note. 1-3 notes is the healthy range. If the routing logic starts shifting mid-session, stop and refine the workflow before continuing.
