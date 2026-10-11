[Zur Projektübersicht](Delphi)

**Zugehörige Issues:**

- [#16](https://github.com/SebastianZins/Delphi/issues/16)

> Aufgaben und Status werden in den Issues gepflegt. Dieses Wiki hält Ziel, Kontext und Abnahmekriterien fest.

## Ziel und Vorgehen

**Ziel:** Dateien kontrolliert entfernen oder aus dem aktiven Wissensbestand nehmen.

Die genaue Löschstrategie wird vor der Implementierung festgelegt. Permanentes Löschen und Archivieren sollen nicht stillschweigend gleichgesetzt werden.

Aufgaben:
- Verhalten für Löschen und optionales Archivieren festlegen.
- Pfad- und Existenzprüfung implementieren.
- Ergebnis und Fehler eindeutig zurückgeben.
- SQLite-Index und spätere Embeddings konsistent aktualisieren.
- Tests für nicht vorhandene Dateien und unzulässige Pfade ergänzen.

**Abnahmekriterien:**
- Löschoperationen betreffen ausschließlich erlaubte Dateien im Vault.
- Die API meldet den tatsächlichen Zustand.
- Der Suchindex enthält keine gelöschten Inhalte mehr.
