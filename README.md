# Crismon Film & TV: a school program run on Grok

This repo describes how a high school Film & TV program (about 160 students, six periods, Crismon High School, Queen Creek, Arizona) is run with **Grok Build**, a team of about **25 Grok Bot agents**, and handoffs with **Claude**.

It documents the general architecture only. It contains no student data, no contact details, no credentials and no internal identifiers. The site's source code is not in this repo.

Barrett Sanders is the teacher and owner of the system: https://x.com/barrettsanders

## Contents

- [docs/apps.md](docs/apps.md): the live apps on crismontv.com
- [docs/architecture.md](docs/architecture.md): lanes, owners, and how work moves
- [docs/grok-and-claude.md](docs/grok-and-claude.md): how the Grok bots and Claude hand work to each other
- [docs/safety-rules.md](docs/safety-rules.md): the rules every bot follows

## The short version

1. **crismontv.com is built and shipped in Grok Build.** It is a working program site, not a brochure.
2. **Each Grok bot owns one lane** (website, Classroom, curriculum, grants, gear, festivals, social, partners). One owner per stage, so two bots never do the same job.
3. **A Chief of Staff bot routes and sequences work**, watches for stalls, and brings the teacher only the calls that need him: *Result / Blocker / Decision needed*.
4. **Grok and Claude split the work.** Claude keeps the master task list, the style guide and the governing map. Grok bots build and ship.
5. **Google Drive is the single repository** for documents. Nothing is kept in side systems.
6. **Humans stay in the loop.** Nothing goes to parents, students or vendors without the teacher's explicit tap.
