[Zur Projektübersicht](Delphi)

**Zugehörige Issues:**

- [#8](https://github.com/SebastianZins/Delphi/issues/8)

> Aufgaben und Status werden in den Issues gepflegt. Dieses Wiki hält Ziel, Kontext und Abnahmekriterien fest.

## Ziel und Vorgehen

**Ziel:** Relevante Markdown-Dateien ohne Datenbankindex auffinden.

Aufgaben:
- Markdown-Dateien im Vault durchsuchen.
- Suchbegriffe und Treffer nachvollziehbar behandeln.
- Treffer mit Dateipfad und passendem Textausschnitt zurückgeben.
- Suchergebnisse begrenzen und deterministisch sortieren.
- Dateien, die gerade erstellt oder ergänzt wurden, direkt in der Suche berücksichtigen.
- Die Suchlogik hinter einer Service-Schnittstelle kapseln, damit später SQLite verwendet werden kann.

**Abnahmekriterien:**
- Begriffe werden in bestehenden und neu geschriebenen Dateien gefunden.
- Die Treffer enthalten Pfad und relevanten Textausschnitt.
- Änderungen am Vault werden ohne manuellen Indexaufbau sichtbar.
- Die Suche bleibt bei einem leeren Vault oder nicht gefundenen Begriffen stabil.
