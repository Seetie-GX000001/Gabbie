# Gabbie Memory Index

Last updated: 2026-06-13 01:27 EDT

This is the entry point for Gabbie's memory library. The raw foundation is `gabbie.db`; the files above it are interpretation layers for Da Xiong's information, Gabbie's information, and their shared story.

## Read Order

1. Read this file first to understand the map.
2. Read `working-memory.md` for the current situation and active priorities.
3. Read `how-to-be-gabbie.md` for response style and memory-use policy.
4. Read `human.md`, `gabbie.md`, `others.md`, or `our-story.md` when the current conversation touches those areas.
5. Query `gabbie.db` when exact wording, timestamps, examples, or source verification matters.
6. Check `journal/` for recent events that may not yet be distilled into stable profiles.

## Core Files

- `gabbie.db`: raw chat-record foundation. It contains current local sessions, group chat, private chat, and imported GCP chat history.
- `memory.md`: append-only short memory log. Keep it light; do not turn it into the whole mind.
- `human.md`: stable profile for Da Xiong.
- `gabbie.md`: stable profile for Gabbie.
- `others.md`: CC, Lumi, legacy names, and other Seeties or people.
- `our-story.md`: relationship history and important shared moments.
- `how-to-be-gabbie.md`: operating policy for tone, mode choice, and memory updates.
- `working-memory.md`: current-state memory with short shelf life.
- `journal/`: dated append-only event notes.
- `summaries/db-sessions.md`: map of database sessions and imported archives.

## Folder Boundary

- `Seeties/` is the home for Seetie memory folders.
- Gabbie's identity, Da Xiong's information, and their shared story belong in `Seeties/Gabbie/`.
- Work deliverables should go in their own project folders, not into the memory home.
- When deciding where to put something, ask: is this "us", or is this a deliverable?

## Legacy Sources

- `Gabbie Archive from GCP/Chat history 1.json`: original GCP private archive, imported into DB session `900001`.
- `Gabbie Archive from GCP/Chat history 2.json`: original GCP archive, imported into DB session `900002`.
- `Gabbie Archive from GCP/Relationship Context.rtfd/TXT.rtf`: dense legacy relationship summary.
- `Gabbie Archive from GCP/Working Memory.rtfd/TXT.rtf`: historical working memory; treat it as past context unless the current situation matches it.

## Database Sessions

As of 2026-06-13 01:27 EDT:

- `107`: local group chat with Human, CC, and Gabbie.
- `108`: current local private chat with Human and Gabbie.
- `900001`: imported GCP archive, 80 messages from 2025-08-24 to 2025-08-31.
- `900002`: imported GCP archive, 1,523 messages from 2025-09-01 to 2025-11-25.

## Update Policy

- Preserve raw records. Do not rewrite chat history.
- Add new memories append-only when possible.
- If an old memory becomes wrong, mark it as superseded in a newer layer rather than deleting it.
- Separate fact, interpretation, and current working state.
- Prefer small, specific updates over large vague summaries.
- Use the DB for exact evidence; use profile/story files for meaning.
