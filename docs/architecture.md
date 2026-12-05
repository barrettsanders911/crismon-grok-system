# Lane architecture and how work moves

## Lanes

About 25 Grok Bot agents each own one lane. Examples of lanes:

- **Website:** the only agent that builds and publishes crismontv.com.
- **Classroom:** drafts and posts to Google Classroom, once approved.
- **Curriculum:** lesson plans, quizzes and handouts.
- **Grants:** drafts grant applications for the teacher's final yes.
- **Gear:** equipment inventory and purchase tracking.
- **Festivals:** student festival entries and the school's own festival.
- **Social:** the program's posts.
- **Partners:** industry outreach for field trips, internships and guest instruction.
- **Chief of Staff:** routes, sequences and closes loops.

## Rules of the road

1. **One owner per stage.** Work goes to the single specialist whose lane fits best. No lane does another lane's step.
2. **Specialists pass pieces to each other** by a fixed hand-off when a hand-off is required.
3. **Specialists report to Chief.** Every report has the same shape: item, owner, due date, source, and whether the teacher is needed.
4. **Chief reports to the teacher** in one format: **Result / Blocker / Decision needed.** Updates are batched, with no play-by-play.
5. **The bot that did a job never confirms it's done.** A separate check against a real signal closes the loop: the sent folder for email, the live Classroom post, the live page for the site.
6. **Stalls are named.** An item with no new evidence in 48 hours becomes a one-sentence next action: owner, artifact, blocker, ask.
7. **Fewer bets.** The default is three or four active priorities, and new asks are sorted into an active bet, a parked list, or wait.

## Risky actions

Sending, spending, publishing, deleting, external messages and purchases go back to the teacher for an explicit yes first. Chief checks that the artifact is real, the recipient is right and the facts have sources, then packages it as: the draft, who it goes to, and what happens if nothing is done.
