# Claude Email Agent

A lean email assistant built as a Claude artifact, in a single file: `index.html`.

## Features
- Gmail list with relevance filter, urgency and "needs reply" markers (Claude Haiku)
- Summary (Claude Sonnet) and reply draft (Claude Opus), only on click
- Save a draft to Gmail; the app never sends or deletes anything
- Search by voice or text
- Compose a new email from a pasted message or your own text, plus keywords (Claude Opus)
- Interim report for a chosen day or date range, built from your dated notes, to several recipients
- Contacts with colors, color palettes, eight UI languages, mobile layout

## Requirements
- Your own Claude account with artifacts available
- The Gmail connector, connected to your Gmail account in your Claude settings
- Claude Code (for example the "Code" tab in the Claude desktop app) to publish the file

The file only works as an artifact inside Claude. Opened as a regular web page, it has no access to Gmail or Claude.

## Setup
1. Put `index.html` and `README.md` into an empty folder.
2. Open that folder in Claude Code.
3. Send this prompt:

   ```text
   Publish index.html as a private artifact titled "Claude Email Agent" with the capabilities listed in README.md.
   ```

4. Open the artifact link and allow the permissions when Claude asks for them.
5. Pick your language in the top right corner (the default is German).

## Capabilities
```json
{
  "db": {},
  "user": {},
  "desktop": {},
  "sample": {},
  "dictation": {},
  "mcp": {
    "servers": [
      { "server": "Gmail", "tools": ["search_threads", "get_thread", "create_draft"] }
    ]
  }
}
```

## Good to know
- Claude calls made by the app count towards your own usage limit.
- Contacts, settings and ratings are stored privately per user in the artifact. Mail text is not stored.
- Report notes come from a file you load (.md or .txt) or paste. They are never stored; start each day with its date, e.g. `## 2026-12-13`.
- Voice input works in the main Claude window in a supported browser or the desktop app. Elsewhere, type your search or use your keyboard's dictation and press Enter.

Emails, contacts and credentials are not part of this repository.
