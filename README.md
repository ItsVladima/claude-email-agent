# Claude Email Agent

Schlanker E-Mail-Assistent als Claude-Artifact, eine einzige Datei: `index.html`.

## Funktionen
- Gmail-Liste mit Relevanzfilter, Dringlichkeit und „Antwort nötig“ (Claude Haiku)
- Zusammenfassung (Claude Sonnet) und Antwortentwurf (Claude Opus), nur auf Klick
- Entwurf in Gmail speichern; die App sendet und löscht nichts
- Suche per Sprache oder Text
- Kontakte mit Farben, Farbpaletten, acht Sprachen, Handy-Ansicht

## Nutzung
Die Datei läuft nur als Artifact in Claude mit diesen Berechtigungen:
`db`, `user`, `desktop`, `sample`, `dictation` und `mcp` (Gmail: `search_threads`, `get_thread`, `create_draft`).
Als normale Webseite geöffnet, hat sie keinen Zugriff auf Gmail oder Claude.

E-Mails, Kontakte und Zugangsdaten sind nicht Teil dieses Repositorys.
