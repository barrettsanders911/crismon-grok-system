# Grok and Claude: cross-model handoffs

The program uses two frontier models side by side, each in the role it is best at.

## Claude

- Keeps the **Open Items** task list: the teacher's real-world items, a list of yes/no decisions about the system, and Claude's own housekeeping.
- Owns the **style guide** for the website and records each newly approved pattern.
- Maintains the **Crismon AI Seed**, a single map in Google Drive of which document governs each kind of job and which lane card applies.
- Writes the work orders and replacement sheets that Grok bots read.

## Grok bots

- **Build** and ship the website in Grok Build.
- Own their lanes day to day: Classroom, curriculum, grants, gear, festivals, social, partners.
- Are **read-only** on the sheets Claude maintains. If a change is needed, they ask.
- Send their questions for the teacher only through Chief, who passes them on.

## How a handoff works

1. A request arrives and Chief routes it to one owner.
2. If the work is a website change, it becomes a written work order. Build works from the work order and nothing else.
3. Build reports what changed. Claude marks the sheet.
4. A separate check confirms the change is live before the item is marked done.

## Google Drive as the single repository

Organization files live in one admin folder. Lessons, quizzes, inventories and audits live in the matching curriculum folders. If something exists only in an older system, it is copied into Drive first, and work continues from the Drive copy.
