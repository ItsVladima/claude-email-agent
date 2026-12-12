# Claude Email Agent

A lean email assistant built as a Claude artifact, in a single file: `index.html`.

## Features
- Gmail list with relevance filter, urgency and "needs reply" markers (Claude Haiku)
- Summary (Claude Sonnet) and reply draft (Claude Opus), only on click
- Save a draft to Gmail; the app never sends or deletes anything
- Search by voice or text
- Contacts with colors, color palettes, eight UI languages, mobile layout

## Usage
The file only works as an artifact inside Claude with these capabilities:
`db`, `user`, `desktop`, `sample`, `dictation` and `mcp` (Gmail: `search_threads`, `get_thread`, `create_draft`).
Opened as a regular web page, it has no access to Gmail or Claude.

Emails, contacts and credentials are not part of this repository.
