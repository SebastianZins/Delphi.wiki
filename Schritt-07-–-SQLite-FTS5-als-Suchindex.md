[Zur Projektübersicht](Delphi)

**Zugehörige Issues:**

- [#14](https://github.com/SebastianZins/Delphi/issues/14)

> Aufgaben und Status werden in den Issues gepflegt. Dieses Wiki hält Ziel, Kontext und Abnahmekriterien fest.

## Ziel und Vorgehen

**Ziel:** Die Volltextsuche bei wachsendem Vault beschleunigen, ohne Markdown als Datenquelle abzulösen.

Aufgaben:
- SQLite und FTS5 integrieren.
- Indexierte Dateien und Metadaten verwalten.
- Änderungen an Markdown-Dateien zuverlässig erkennen und indexieren.
- Initialen und vollständigen Neuaufbau des Index ermöglichen.
- Fehler und veraltete Indexeinträge behandeln.
- Suchservice so erweitern, dass die Schnittstelle für REST und MCP gleich bleibt.

**Abnahmekriterien:**
- Die Volltextsuche nutzt SQLite FTS5.
- Der Index kann nach einem Verlust aus dem Vault neu aufgebaut werden.
- Markdown-Dateien bleiben maßgeblich.
- Änderungen werden zeitnah erkannt oder über einen klar definierten Synchronisierungsschritt übernommen.
