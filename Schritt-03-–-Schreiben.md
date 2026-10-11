[Zur Projektübersicht](Delphi)

**Zugehörige Issues:**

- [#7](https://github.com/SebastianZins/Delphi/issues/7)

> Aufgaben und Status werden in den Issues gepflegt. Dieses Wiki hält Ziel, Kontext und Abnahmekriterien fest.

## Ziel und Vorgehen

**Ziel:** Die beiden Schreibfunktionen aus dem bisherigen Python-Dienst ersetzen.

Aufgaben:
- Neue Markdown-Dateien erstellen.
- Vorhandene Dateien um Inhalte ergänzen.
- Keine bestehende Datei stillschweigend überschreiben, wenn eine neue Datei erstellt werden soll.
- Eingaben und Zielpfade validieren.
- Ergebnisse mit Pfad und Status zurückgeben.
- Schreiboperationen nach Möglichkeit atomar ausführen.
- Nach kritischen Schreibvorgängen den gespeicherten Inhalt erneut lesen und überprüfen.

**Abnahmekriterien:**
- Neue Dateien und Ergänzungen funktionieren über REST und MCP.
- Ein erneutes Lesen bestätigt den tatsächlich gespeicherten Inhalt.
- Fehler werden als Fehler gemeldet; Delphi behauptet keinen erfolgreichen Schreibvorgang, wenn dieser nicht stattgefunden hat.
- Ein vorhandener Dateiname führt beim Erstellen nicht zu einem unbemerkten Überschreiben.
