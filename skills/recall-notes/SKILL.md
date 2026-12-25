---
name: recall-notes
description: Answer questions about what the user noted in Dictamind, the voice notes they capture on Apple Watch and iPhone. Use when the user asks what they noted, wrote down or said about a person, project or topic, asks for a summary of recent notes, asks to save a note to Dictamind, or says something is done, outdated or no longer needed.
---

# Recall notes from Dictamind

1. For a question about a topic, person or project, call `search_notes` with the key words (names, places, project names). Try a second search with synonyms if the first one returns nothing.
2. For "what's new" or a summary, call `list_recent` (use `since` with an ISO 8601 date when the user gives a period).
3. Answer only from the notes returned, and give the date of each note you rely on.
4. If nothing is found, say so. The connection only sees the brains the user chose when connecting (one brain, or all of them). With several brains, call `list_brains` and pass the brain name when it matters.
5. Call `add_note` only when the user explicitly asks to save something.
6. When the user says something is done, kept, outdated or no longer relevant, find the note first, then call `set_note_state` (done, kept, dropped, superseded). For news about a note, call `add_note_update` instead of adding a separate note.
7. Never rewrite a note. To correct one, call `replace_note`: it archives the old note and writes a new version. Call `trash_note` only when the user explicitly asks to delete; tell them it can be restored for 30 days.
