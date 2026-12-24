# Dictamind for Claude

Dictamind turns quick voice notes into memory your AI can use. Tap your Apple Watch or your iPhone, speak, and the note is transcribed on your iPhone and filed into a brain: Personal, Work, or any area of your life you create.

This plugin connects Claude to your Dictamind notes. Ask things like:

- "What did I note about the Northwind client?"
- "Summarise my notes from this week."
- "Save a note: send the Q1 roadmap to Sam on Friday."

Claude searches your notes and gives the dates of the notes it used.

## What it includes

- The Dictamind connector (remote MCP server at `https://mcp.dictamind.fr`, OAuth sign-in): search notes, list recent notes, read a note, describe a brain, add a note.
- A `recall-notes` skill that tells Claude how to search, cite dates and only add a note when you ask.

## Privacy and access

During sign-in you choose what Claude can read: one brain, or all your brains. Connect only Work and your personal notes stay private. Claude can read notes and add a note when you ask; it cannot edit or delete notes or create brains. You can revoke the connection from the Dictamind app at any time and it stops immediately. Audio never leaves your iPhone; only the text is stored, in the European Union.

## Requirements

- The Dictamind app for iPhone (Apple Watch optional): https://apps.apple.com/app/id6849642985
- A Dictamind account (free plan: 1 brain and 30 notes per month).

## Install in Claude Code

```
/plugin marketplace add Devilmaydante/dictamind-claude-plugin
/plugin install dictamind@dictamind
```

Then run `/mcp` and sign in to Dictamind when asked.

## Links

- Website: https://dictamind.fr/en/
- Support: https://dictamind.fr/en/support/
- Privacy policy: https://dictamind.fr/en/privacy/
- Terms: https://dictamind.fr/en/terms/
